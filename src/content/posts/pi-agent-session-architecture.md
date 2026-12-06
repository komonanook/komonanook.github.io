---
author: komo
pubDatetime: 2026-11-20T11:58:00+08:00
modDatetime: 2026-12-06T17:26:00+08:00
title: "Agent Infra 01.2｜拆解 pi 的 Agent 外壳：多轮会话管理与快照隔离"
featured: false
draft: false
tags:
  - agent-engineer
description: 拆解 pi-agent 的有状态外壳：如果 agent-loop 是无状态执行内核，多轮对话的历史由谁持有？深入剖析 Agent 类的上下文快照隔离、双队列人机交互缓冲池、事件驱动的状态 Reducer 与异常兜底机制。
---

## Table of contents

## 写在前面：为什么光有 agent-loop 还不够？

> [!NOTE] 系列坐标（Agent Infra 01 · Agent Runtime）
> 本文是 Agent Runtime 模块的第 2 篇（01.2），源码沿用 pi 的 [`edfe6b2` 快照](https://github.com/earendil-works/pi/tree/edfe6b2ef32283d31efc9e26db86fe48be19d3b2)。
> - 上一篇（01.1 · 无状态执行内核）：[拆解 pi 的 agent-loop：从 ReAct 到无状态执行内核](/posts/from-react-theory-to-pi-agent-loop/)
> - 下一篇（01.3 · 事件与呈现）：[拆解 pi 的事件体系：如何把执行过程流式呈现给用户](/posts/pi-agent-streaming-and-interaction/)
> - 延伸（02.1 · 上下文管理）：[拆解 pi 的上下文管理：长会话估算、压缩与重建](/posts/pi-context-management/)

上一篇拆解了 `agent-loop.ts` 如何通过双层 `while` 推进单次任务并按四类终止条件退出。在运行期间，底层循环会不断原地更新本次执行的消息数组，包括流式中的 assistant 消息与工具返回结果。

但把一个无状态循环放到真实的用户产品里，立刻会遇到几个绕不开的工程问题：
- 跨轮对话的长期历史（Transcript）由谁持有？
- 底层循环原地修改 `messages` 数组时，如何避免污染外层状态？
- 模型和工具正在运行的过程中，用户中途插话或追加任务，消息暂存在哪、什么时候注入？
- 同一个会话同时收到两次触发，如何防止状态竞态？

这就是 [`packages/agent/src/agent.ts`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent.ts) 中 `Agent` 类的全部职责：在无状态执行内核的外面，包一层**有状态的 Session 外壳**。

---

## 为什么无状态内核需要套一层有状态外壳？

在工程上，把核心循环抽成无状态函数能换来可测试性和可复用性；但面对多轮交互的真实会话，系统还需要承担四项内核刻意不做的职责：

1. **会话历史持有（Session Continuity）**：用户不是发一条指令就结束，而是连续多轮交互。每一轮产出的消息都需要一个稳定的宿主沉淀为长期历史。
2. **入参突变隔离（Snapshot Guard）**：`agent-loop` 内部会原地 `push` 工具结果并替换末尾的流式消息。外层在驱动循环前必须隔离自己的状态数组，避免运行中的半成品直接污染已提交的历史。
3. **异步输入缓冲（Message Buffering）**：大模型推理或执行耗时 Shell 命令可能持续几十秒，期间用户随时可能插话纠偏（*“刚才那个文件先别删”*）或顺手安排下一步任务，这些输入不能丢，也不能粗暴打断正在跑的工具。
4. **单会话并发互斥（Concurrency Lock）**：底层无状态函数支持多会话并行，但**同一个 Agent 实例（单个会话）内部**不能同时跑两个主提示词，否则共享的对话历史与流式状态机必然出现竞态。

pi 用经典的 **Core-Shell（内核-外壳）** 分层把职责切干净：内核只管单次 ReAct 推进，外壳 `Agent` 类承接所有会话状态与交互控制。整体数据流如下：

<figure style="text-align: center;">

![pi Agent 有状态外壳与事件流架构图](../../assets/images/pi-agent-shell-architecture.svg)

<figcaption><em>图 1：pi <code>Agent</code> 有状态外壳与底层无状态内核的数据流与边界</em></figcaption>

</figure>

---

## 状态容器与快照隔离：`createContextSnapshot`

### 1. 状态容器设计：`MutableAgentState`

> 📍 **源码定位**：[`packages/agent/src/agent.ts#L71-L112`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent.ts#L71-L112)

`Agent` 类内部维护了一个私有的核心状态对象 `this._state`，由工厂函数 `createMutableAgentState` 构建：

```typescript
function createMutableAgentState(initialState?: AgentInitialState): MutableAgentState {
    let tools = initialState?.tools?.slice() ?? [];
    let messages = initialState?.messages?.slice() ?? [];
    const initialMessage = createInitialSystemMessage(initialState?.systemPrompt, tools.map(toToolDeclaration));
    if (messages[0]?.role !== "system" && initialMessage) messages.unshift(initialMessage); // [!code highlight]

    return {
        get systemPrompt() {
            return getCurrentSystemPrompt(messages); // [!code highlight]
        },
        model: initialState?.model ?? DEFAULT_MODEL,
        thinkingLevel: initialState?.thinkingLevel ?? "off",
        get tools() {
            return tools;
        },
        set tools(nextTools: AgentTool<any>[]) {
            tools = nextTools.slice(); // [!code highlight]
        },
        get messages() {
            return messages;
        },
        set messages(nextMessages: AgentMessage[]) {
            messages = nextMessages.slice(); // [!code highlight]
        },
        isStreaming: false,
        streamingMessage: undefined,
        pendingToolCalls: new Set<string>(),
        errorMessage: undefined,
    };
}
```

这里有三个值得注意的工程取舍：

* **以 `messages` 作为系统提示词的单一事实来源（Single Source of Truth）**：  
  把 `systemPrompt` 和 `messages` 分开存储容易在多轮更新或序列化时不同步。在 `edfe6b2` 中，`AgentContext` 本身不再保留独立的 `systemPrompt` 字段；`createMutableAgentState` 在初始化时通过 `createInitialSystemMessage` 将系统提示词与初始工具声明封装成首部 System 消息写入 `messages[0]`，外层的 `systemPrompt` 则作为 Getter 通过 `getCurrentSystemPrompt(messages)` 动态解析，与底层 `normalizeContext` 的 Transcript 模型完全一致。持久化时只需保存一份 `messages` 即可。
* **赋值时的浅拷贝边界**：  
  在给 `tools` 或 `messages` 赋值时，Setter 会执行 `.slice()` 浅拷贝，避免外部赋值后再继续改动自己持有的原数组时波及内部状态。（注意 `get messages()` 返回的仍是内部数组引用，外层通过私有字段封装与只读约定约束访问。）
* **瞬态运行时标志与持久历史分离**：  
  `isStreaming`、`streamingMessage`（流式输出中的半成品消息）和 `pendingToolCalls`（正在执行的工具 ID 集合）只服务于 UI 与状态查询，绝不混进给模型的对话历史。

---

### 2. 为什么只做浅拷贝就能兜住底层 Mutation？

> 📍 **源码定位**：[`packages/agent/src/agent.ts#L469-L474: createContextSnapshot`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent.ts#L469-L474)

上一篇提到，`agent-loop` 内部会通过 `context.messages.push(...)` 追加消息，并用 `context.messages[last] = partialMessage` 替换流式中的末尾元素。`Agent` 类用一个只有六行的方法把这层突变挡在了外面：

```typescript
private createContextSnapshot(): AgentContext {
    return {
        messages: this._state.messages.slice(), // [!code highlight]
        tools: this._state.tools.slice(), // [!code highlight]
    };
}
```

每次驱动底层循环时（不管是新发起的 `runPromptMessages` 还是续跑的 `runContinuation`），传给下层的都不是 `this._state.messages` 本身，而是 `.slice()` 出来的浅拷贝快照。

#### 为什么不需要做深拷贝（Deep Clone）？
`.slice()` 只复制了数组外壳，里面的历史 Message 对象依然是同一批引用。这之所以安全，依赖一个清晰的不变式：**在 `agent-loop` 的整个执行过程中，被修改的只有“数组的长度与末尾索引的指向”，既有历史消息对象内部的属性不会被原地改写。**

* 下层 `push` 新的工具结果，改的是 snapshot 数组，`this._state.messages` 保持不变；
* 下层流式替换末尾的 `partialMessage`，改的也是 snapshot 最后一个槽位的引用指向。

**已提交的历史只读共享，运行中的增量全在快照里发生。** 这种“外壳浅拷贝 + 历史对象只读”的设计，既实现了数据隔离，又省去了长会话场景下反复深拷贝几十万 Token 文本的 CPU 与内存开销。

---

## 双队列交互缓冲池：Steering 与 Follow-up

当模型正在执行耗时命令时，用户在输入框发来了新消息。如果直接忽略会损失交互体验，如果立刻粗暴打断又可能浪费已经完成大半的推理或工具执行。

pi 把用户中途输入拆成了两种语义不同的异步队列：**插话纠偏（Steering）**与**追加待办（Follow-up）**。

### 1. 队列实现：`PendingMessageQueue`

> 📍 **源码定位**：[`packages/agent/src/agent.ts#L149-L180`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent.ts#L149-L180)

```typescript
class PendingMessageQueue {
    private messages: AgentMessage[] = [];
    public mode: QueueMode;

    constructor(mode: QueueMode) {
        this.mode = mode; // "one-at-a-time" | "all"
    }

    enqueue(message: AgentMessage): void {
        this.messages.push(message);
    }

    peek(): AgentMessage[] {
        if (this.mode === "all") return this.messages.slice();
        const first = this.messages[0];
        return first ? [first] : [];
    }

    drain(): AgentMessage[] {
        const drained = this.peek();
        this.messages = this.messages.slice(drained.length);
        return drained;
    }
}
```

队列支持两种出队模式（`QueueMode`）：
* **`one-at-a-time`（单条逐轮消费）**：用户连续输入多条消息时，每轮 Turn 结束后只取出队首一条喂给模型，避免多条指令混在一起稀释注意力或相互冲突；
* **`all`（整批取出）**：一次性将队列里积压的消息全部注入下一轮上下文。

---

### 2. 语义区分：Steering vs Follow-up

| 维度 | 插话纠偏（Steering） | 追加待办（Follow-up） |
| :--- | :--- | :--- |
| **外部 API** | `agent.steer(message)` | `agent.followUp(message)` |
| **优先级** | 高优先级（即时干预） | 低优先级（延后执行） |
| **拉取时机** | **当前 Turn 结束后**，由内层循环的 `getSteeringMessages` 立刻拉取 | **内层循环无新工具调用、准备停机时**，由外层循环的 `getFollowUpMessages` 唤醒 |
| **典型场景** | *“刚才找错目录了，改看 `/dist`”* | *“跑完测试后，顺手更新一下文档”* |
| **调度语义** | 修正当前任务的执行方向 | 当前任务收敛后，衔接下一阶段任务 |

外壳只需要持有这两条轻量队列，再在构造 `AgentLoopConfig` 时把 `() => this.steeringQueue.drain()` 和 `() => this.followUpQueue.drain()` 注入给底层，就把人机协同（Human-in-the-Loop）自然接进了双层 `while` 循环里。

---

## 全生命周期调度与事件驱动的状态 Reducer

`agent-loop` 在运行期间持续对外 `emit` 事件，但真正把这些事件折算成稳定会话状态的，是 `Agent` 类的两个核心方法：**`runWithLifecycle`** 与 **`processEvents`**。

### 1. 并发互斥与生命周期管理：`runWithLifecycle`

> 📍 **源码定位**：[`packages/agent/src/agent.ts#L517-L540`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent.ts#L517-L540)

```typescript
private async runWithLifecycle(executor: (signal: AbortSignal) => Promise<void>): Promise<void> {
    // 1. 单实例并发排他锁
    if (this.activeRun) { // [!code highlight]
        throw new Error("Agent is already processing. Use steer() or followUp() to queue messages, or wait for completion.");
    }

    // 2. 为本次执行创建独立的打断器与挂起 Promise
    const abortController = new AbortController();
    let resolvePromise = () => {};
    const promise = new Promise<void>((resolve) => {
        resolvePromise = resolve;
    });
    this.activeRun = { promise, resolve: resolvePromise, abortController }; // [!code highlight]

    // 3. 标记进入流式状态
    this._state.isStreaming = true;
    this._state.streamingMessage = undefined;
    this._state.errorMessage = undefined;

    try {
        await executor(abortController.signal);
    } catch (error) {
        // 4. 异常收敛兜底
        await this.handleRunFailure(error, abortController.signal.aborted); // [!code highlight]
    } finally {
        // 5. 释放运行锁，通知所有等待者
        this.finishRun(); // [!code highlight]
    }
}
```

这里封装了两个很实用的运行时保障：
1. **单实例排他锁**：检查 `this.activeRun`，禁止对同一个 `Agent` 实例并发调用两次 `prompt()`（不同会话实例之间互不影响）。正在运行时如果要追加输入，只能走 `steer()` 或 `followUp()`；
2. **`waitForIdle()` 等待原语**：把 Promise 的 `resolve` 存在 `this.activeRun` 上，直到 `finally` 里的 `finishRun()` 才触发完成。任何外部调用方 `await agent.waitForIdle()`，都能确保等到当前 Run 及其全部事件回调结算完再继续。

---

### 2. 真正的历史提交点：`processEvents`

> 📍 **源码定位**：[`packages/agent/src/agent.ts#L575-L620: processEvents`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent.ts#L575-L620)

容易误解的一点是：虽然 `agent-loop` 会在快照数组里 `push` 消息，但**真正把消息写入持久会话历史 `this._state.messages` 的，不是底层循环，而是外壳的 `processEvents` 监听器**：

```typescript
private async processEvents(event: AgentEvent): Promise<void> {
    switch (event.type) {
        case "message_start":
            this._state.streamingMessage = event.message;
            break;

        case "message_update":
            // 仅更新流式展示态，不写入持久历史
            this._state.streamingMessage = event.message; // [!code highlight]
            break;

        case "message_end":
            // 收到完整终态消息：清空瞬态，提交进会话历史
            this._state.streamingMessage = undefined; // [!code highlight]
            this._state.messages.push(event.message); // [!code highlight]
            break;

        case "tool_execution_start": {
            const pendingToolCalls = new Set(this._state.pendingToolCalls);
            pendingToolCalls.add(event.toolCallId);
            this._state.pendingToolCalls = pendingToolCalls;
            break;
        }

        case "tool_execution_end": {
            const pendingToolCalls = new Set(this._state.pendingToolCalls);
            pendingToolCalls.delete(event.toolCallId);
            this._state.pendingToolCalls = pendingToolCalls;
            break;
        }
    }

    // 顺序广播给外部订阅者
    for (const listener of this.listeners) {
        await listener(event, this.signal!);
    }
}
```

这套状态提交链路把“过程态”和“终态”分得很清：
* 在模型流式输出的几秒钟里，`message_update` 只更新 `_state.streamingMessage` 供前端渲染，不污染 `_state.messages`；
* **只有收到 `message_end` 时**，完整的消息才会被 `push` 进 `this._state.messages`；
* 工具执行期间，通过复制更新 `pendingToolCalls` 集合追踪在途工具，方便前端展示执行中状态。

这本质上是轻量的 **Event Sourcing / Reducer 模式**：底层只负责按顺序上报发生了什么事实（Event），外壳作为唯一的 Reducer，按确定规则把事件折叠成稳定的会话状态。

---

### 3. 异常兜底：为什么 `handleRunFailure` 能避免消费端悬挂？

> 📍 **源码定位**：[`packages/agent/src/agent.ts#L542-L559: handleRunFailure`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent.ts#L542-L559)

上一篇提到，如果外部调用的是 `agentLoop`（返回 `EventStream`、内部用 `void runAgentLoop(...)` 启动的包装），底层一旦抛未捕获异常，消费端可能永远等不到 `agent_end`。

**`Agent` 类之所以能兜住这个问题，关键在于它绕过了 `agentLoop` 的 `EventStream` 包装，在 `executor` 里直接 `await runAgentLoop(...)` / `await runAgentLoopContinue(...)`，并将 `(event) => this.processEvents(event)` 直接作为 `emit` 回调传入。** 因此，底层抛出的任何未捕获异常都会沿 Promise 链冒泡回 `runWithLifecycle` 的 `catch` 分支，交给 `handleRunFailure` 统一收口：

```typescript
private async handleRunFailure(error: unknown, aborted: boolean): Promise<void> {
    const failureMessage = {
        role: "assistant",
        content: [{ type: "text", text: "" }],
        api: this._state.model.api,
        provider: this._state.model.provider,
        model: this._state.model.id,
        usage: EMPTY_USAGE,
        stopReason: aborted ? "aborted" : "error",
        errorMessage: error instanceof Error ? error.message : String(error),
        timestamp: Date.now(),
    } satisfies AgentMessage;

    // 按协议顺序补齐完整终结事件链
    await this.processEvents({ type: "message_start", message: failureMessage }); // [!code highlight]
    await this.processEvents({ type: "message_end", message: failureMessage }); // [!code highlight]
    await this.processEvents({ type: "turn_end", message: failureMessage, toolResults: [] }); // [!code highlight]
    await this.processEvents({ type: "agent_end", messages: [failureMessage] }); // [!code highlight]
}
```

一旦底层执行抛出未预期异常：
1. `runWithLifecycle` 的 `catch` 捕获错误；
2. `handleRunFailure` 现场合成一条带 `errorMessage` 与 `stopReason` 的标准 `failureMessage`；
3. 按事件协议严格补发 `message_start → message_end → turn_end → agent_end`，让前端订阅者按正常收尾流程退出渲染；
4. `finally` 执行 `finishRun()`，重置 `isStreaming` 并唤醒所有 `waitForIdle()` 等待者。

这样一来，无论底层是网络断开、模型客户端崩溃还是钩子抛错，状态机都不会卡在“永久流式中”。

---

## 设计边界与工程权衡

`Agent` 外壳把单机交互所需的隔离、缓冲和异常收口都做得很利落，但如果放进更大的生产基础设施里看，仍有三条清晰的边界需要注意：

1. **状态仅驻留内存，未负责持久化**：  
   `this._state.messages` 只存在进程内存中，进程 OOM 或重启后历史即丢失。真正落盘（如 JSONL 日志、Checkpoint 或数据库持久化）交给了更上层的 Session 管理器（`packages/coding-agent`）。
2. **串行 `await` 监听器的背压风险**：  
   `processEvents` 末尾采用 barrier 语义逐个 `await listener(...)`，保证 UI 严格有序，但慢消费者会直接拖慢状态推进与下一轮调度（具体权衡与宿主解耦方式见 [01.3 事件体系](/posts/pi-agent-streaming-and-interaction/)）。
3. **单实例排他锁仅适配单机单会话模型**：  
   `this.activeRun` 依赖单进程内存变量互斥。在多 Worker 水平扩展的后端服务里，同一个会话的请求可能路由到不同节点，需要把互斥锁下沉到分布式租约（Lease）或任务队列分区里。

---

## 结语

把 01.1 和 01.2 合在一起看，pi 的 `Agent Runtime` 分层已经非常清楚：

| 层次 | 源码位置 | 核心职责 |
| :--- | :--- | :--- |
| **无状态内核（Core）** | `packages/agent/src/agent-loop.ts` | 双层 `while` 推进与四类终止条件、三阶段工具防御管线、错误转 Observation、流式事件折叠 |
| **有状态外壳（Shell）** | `packages/agent/src/agent.ts` | `MutableAgentState` 会话容器、`createContextSnapshot` 浅拷贝隔离、Steering / Follow-up 双队列、`processEvents` Reducer、单实例锁与异常事件链兜底 |

内核专注跑完每一次循环，外壳专注守住跨轮状态与人机交互边界。接下来我们可以从这条主线往两个方向继续深入：向上看上下文窗口撑爆后如何压缩与重建，或者横向看事件体系如何驱动宿主 UI。

> 上一篇：[Agent Infra 01.1｜拆解 pi 的 agent-loop：从 ReAct 到无状态执行内核](/posts/from-react-theory-to-pi-agent-loop/)

> 下一篇：[Agent Infra 01.3｜拆解 pi 的事件体系：如何把执行过程流式呈现给用户](/posts/pi-agent-streaming-and-interaction/)

> 延伸阅读：[Agent Infra 02.1｜拆解 pi 的上下文管理：长会话估算、压缩与重建](/posts/pi-context-management/)

---

## References

- [earendil-works/pi 官方开源仓库](https://github.com/earendil-works/pi)
- [pi 源码：packages/agent/src/agent.ts](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent.ts)
- [pi 源码：packages/agent/src/agent-loop.ts](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent-loop.ts)
- [Building effective agents - Anthropic](https://www.anthropic.com/engineering/building-effective-agents)
