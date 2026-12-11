---
author: komo
pubDatetime: 2026-11-20T11:58:00+08:00
modDatetime: 2026-12-11T22:12:00+08:00
title: "Agent Infra 01.2｜拆解 pi 的 Agent 外壳：多轮会话管理与快照隔离"
featured: false
draft: false
tags:
  - agent-engineer
description: 拆解 pi-agent 的有状态外壳：梳理会话 Transcript 到大模型请求体的三层消息流转，并沿着读写闭环、并发与双队列交互、异常收口完整剖析 Agent 类的工程设计。
---

## Table of contents

## 写在前面：无状态内核之外，还缺什么？

> [!NOTE] 系列坐标（Agent Infra 01 · Agent Runtime）
> 本文是 Agent Runtime 模块的第 2 篇（01.2），源码沿用 pi 的 [`edfe6b2` 快照](https://github.com/earendil-works/pi/tree/edfe6b2ef32283d31efc9e26db86fe48be19d3b2)。
> - 上一篇（01.1 · 无状态执行内核）：[拆解 pi 的 agent-loop：从 ReAct 到无状态执行内核](/posts/from-react-theory-to-pi-agent-loop/)
> - 下一篇（01.3 · 事件与呈现）：[拆解 pi 的事件体系：如何把执行过程流式呈现给用户](/posts/pi-agent-streaming-and-interaction/)
> - 延伸（02.1 · 上下文管理）：[拆解 pi 的上下文管理：长会话估算、压缩与重建](/posts/pi-context-management/)

上一篇拆解了 `agent-loop.ts` 如何通过双层 `while` 推进单次任务。把核心循环抽成无状态函数能换来很好的可测试性与复用性，但一旦放进面向用户的多轮对话产品，内核刻意不做的四件事立刻会浮出水面：

1. **对话历史放哪**：上一轮聊完，下一轮还要接着聊。这些对话、工具结果以及中途改过的系统规则，得有一个稳定的容器存下来。
2. **怎么防改脏历史**：`agent-loop` 跑起来后会直接往传入的 `messages` 里 `push` 结果、原地覆盖流式输出到一半的句子——如果直接把正式历史交出去，中途一旦取消或报错，半成品就会把历史弄脏。
3. **正在跑的时候，用户又发消息怎么办**：同一个会话不能同时跑两个主任务；但模型和 Shell 命令动辄跑几十秒，用户中途插话（“刚才找错目录了”）或顺手交代下一个活，既不能丢，也不能直接把当前任务粗暴掐断。
4. **跑一半崩了怎么收场**：网络断开、接口报错或钩子抛异常时，不能让界面一直卡在“正在生成中…”，必须明确收到结束信号并把锁放出来。

pi 用经典的 **Core-Shell（内核-外壳）** 分层把边界切干净：内核 `agent-loop.ts` 只管单次 ReAct 运转，外壳 [`packages/agent/src/agent.ts`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent.ts) 中的 `Agent` 类承接全部会话状态与交互控制。

<figure style="text-align: center;">

![pi Agent 有状态外壳与事件流架构图](../../assets/images/pi-agent-shell-architecture.svg)

<figcaption><em>图 1：pi <code>Agent</code> 有状态外壳与底层无状态内核的数据流与边界</em></figcaption>

</figure>

下面我们不按源码文件顺序平铺，而是沿着一条清晰的因果线拆解 `Agent` 类：**状态存什么 → 怎么安全交给内核并写回 → 运行中怎么管并发与插话 → 崩了怎么收口**。

---

## 状态存什么：`MutableAgentState` 与三层消息模型

### 1. 状态容器设计：`MutableAgentState`

> 📍 **源码定位**：[`packages/agent/src/agent.ts#L71-L112`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent.ts#L71-L112)

`Agent` 内部通过工厂函数 `createMutableAgentState` 构建私有核心状态 `this._state`：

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

这段构造代码里藏着三个关键取舍：

* **以 `messages` 作为会话事实的单一来源（Single Source of Truth）**：  
  在 `edfe6b2` 中，`AgentContext` 不再保留独立的顶层 `systemPrompt` 字段。初始化时，`createInitialSystemMessage` 会把系统提示词与初始工具声明（`tools.map(toToolDeclaration)`，仅保留纯 JSON Schema，剥离本地 `execute` 函数）封装为首部 `SystemMessage` 写入 `messages[0]`；外层的 `systemPrompt` 则做成一个 Getter，通过 `getCurrentSystemPrompt(messages)` 顺序重放所有 `system` 消息，动态算出当前生效值。持久化时只需保存一份 `messages`。
* **赋值时的浅拷贝防线**：  
  外部给 `tools` 或 `messages` 赋值时，Setter 会执行 `.slice()` 浅拷贝，避免外部赋值后再修改原数组时波及内部状态。（注意 `get messages()` 返回的仍是内部数组引用，依靠私有字段封装与只读约定约束访问。）
* **瞬态运行时标志与持久历史分离**：  
  `isStreaming`、`streamingMessage`（流式半成品）和 `pendingToolCalls`（在途工具 ID 集合）只服务于 UI 与运行时查询，绝不混入给模型的历史消息。

---

### 2. 概念辨析：什么是 Transcript？三层 `messages` 如何流转？

看到上面 `messages[0]` 里同时放了 `systemPrompt` 和工具声明，很容易冒出两个直觉疑问：
1. **文章里反复提到的 Transcript 到底是什么？**
2. **把工具声明放进 `messages[0]`，最后发给 LLM 时不会和厂商 API 专门的 `tools` 字段冗余吗？**

答案是**不会冗余**。在 pi 里，**Transcript（完整会话记录）** 指的是 `Agent._state.messages` 这份面向宿主与持久化的原始全量记录；它不是直接发给大模型的 HTTP 请求体。消息从外壳流向大模型服务端，实际要穿过三层转换——其中第 2 层就在 `01.1` 的 `streamAssistantResponse` 交棒给 `packages/ai` 时充当**中立的中间表示（IR）**：

| 层次 | 代码位置 / 类型 | 里面装什么 | 面向谁 |
| :--- | :--- | :--- | :--- |
| **1. 会话 Transcript** | `Agent._state.messages`<br>（`AgentMessage[]`） | 完整会话记录：除对话外，还含 `SystemMessage`（带 `toolsAdded` / `toolsRemoved` 等变更记录）以及应用层自定义消息（UI 提示、压缩摘要、元数据） | **宿主 UI、持久化与回放**（单一事实来源） |
| **2. 中间层 IR** | `streamAssistantResponse` →<br>`llmContext.messages`（`Message[]`） | 经 `transformContext`（裁剪/压缩）+ `convertToLlm`（过滤掉模型看不懂的 UI/自定义消息）+ `normalizeContext` 后的标准消息流 | **`pi-ai` 厂商无关抽象层**（解耦上层应用与下层各家模型） |
| **3. 厂商 HTTP 请求体** | Provider 拆包后的 JSON Payload<br>（Anthropic / OpenAI 等） | 按厂商私有协议拆包：`SystemMessage` 文本抽去顶层 `system` / `instructions`，工具 Schema 抽去专门的 `tools` 字段，`messages` 里只剩纯对话与工具交互轮次 | **具体大模型服务端** |

把同一轮对话穿过三层时的数据形态摆在一起，边界一眼就清楚了：

```typescript
// 1. 会话 Transcript（Agent._state.messages: AgentMessage[]）
//    可混装 SystemMessage(含工具变更) + 对话 + 应用层自定义/UI消息
[
  { role: "system", content: "You are...", toolsAdded: [readSchema] },
  { role: "user", content: "看下 package.json" },
  { role: "custom", customType: "ui-notice", text: "已切换到只读模式" }, // 模型看不懂
]

// 2. 中间层 IR（streamAssistantResponse → llmContext.messages: Message[]）
//    经 transformContext + convertToLlm + normalizeContext 洗掉应用噪音，厂商无关
[
  { role: "system", content: "You are...", toolsAdded: [readSchema] },
  { role: "user", content: "看下 package.json" },
]

// 3. 厂商 HTTP 请求体（pi-ai Provider 拆包后，以 Anthropic API 为例）
//    SystemMessage 被拆进顶层 system 和 tools，messages 只留纯对话轮次
{
  system: "You are...",
  tools: [readSchema],
  messages: [{ role: "user", content: "看下 package.json" }],
}
```

这套三层分离同时解决了三个工程难题：
* **发送零冗余**：发 HTTP 请求前，Provider 用 `getCurrentSystemPrompt(messages)` 和 `getCurrentTools(messages)` 把系统提示词和工具 Schema 拆回厂商专用字段，UI 扩展消息也已在第 1 → 2 层被 `convertToLlm` 洗掉。
* **支持中途动态变更与精确回放**：如果会话跑到第 6 轮动态挂载了 MCP 工具或微调了某段规则，只需在 Transcript 里追加一条带 `sections`（按名称覆盖，传 `null` 即删除）或 `toolsAdded` / `toolsRemoved` 的增量 `SystemMessage`，无需把基础 Prompt 整份重写。`getCurrentSystemPrompt(messages)` 与 `getCurrentTools(messages)` 并非只取最后一条，而是从头顺序重放所有 `system` 补丁——事后回放任意历史轮次时，顺着 `messages[0..k]` 就能精确还原那一刻的系统指令与工具集合。
* **跨厂商无缝切换**：因为第 2 层是厂商无关的 IR，哪怕第 1~3 轮用 Claude、第 4 轮通过 `prepareNextTurn` 切到 GPT，只需更换最底层的 Provider 翻译即可，上面两层完全不动。

---

## 状态怎么读写闭环：快照读出 × 事件写回

理清了 `_state.messages` 里存什么之后，紧接着是一对成双成对的问题：**外壳怎么把历史安全交给会原地修改数组的 `agent-loop`？既然交出去的是副本，运行产生的新消息又是怎么写回 `_state.messages` 的？**

### 1. 读出隔离：为什么只做浅拷贝就能兜住 Mutation？

> 📍 **源码定位**：[`packages/agent/src/agent.ts#L469-L474: createContextSnapshot`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent.ts#L469-L474)

上一篇提到，`agent-loop` 内部会直接 `context.messages.push(...)` 追加消息，并用 `context.messages[last] = partialMessage` 替换流式中的末尾元素。`Agent` 在每次驱动底层循环前（无论是新发起的 `runPromptMessages` 还是续跑的 `runContinuation`），都先制作一份浅拷贝快照：

```typescript
private createContextSnapshot(): AgentContext {
    return {
        messages: this._state.messages.slice(), // [!code highlight]
        tools: this._state.tools.slice(), // [!code highlight]
    };
}
```

#### 为什么不需要深拷贝（Deep Clone）？
`.slice()` 只复制了数组外壳，里面的历史 Message 对象依然共享引用。这之所以安全，依赖一个明确的不变式：**在 `agent-loop` 的整个运行过程中，被修改的只有“数组的长度与末尾索引的指向”，既有历史消息对象内部的属性不会被原地改写。**

* 下层 `push` 新的工具结果，改的是 snapshot 数组，`this._state.messages` 保持不变；
* 下层流式替换末尾的 `partialMessage`，改的也是 snapshot 最后一个槽位的引用指向。

**已提交的历史只读共享，运行中的增量全在快照里发生。** 这种“外壳浅拷贝 + 历史对象只读”的做法，既挡住了状态污染，又省去了长会话场景下反复深拷贝几十万 Token 的 CPU 与内存开销。

---

### 2. 写回提交：`processEvents` 才是真正的状态 Reducer

> 📍 **源码定位**：[`packages/agent/src/agent.ts#L575-L620: processEvents`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent.ts#L575-L620)

既然底层循环改的全是快照，新产生的消息什么时候、由谁真正写入持久历史 `this._state.messages`？答案是外壳的 **`processEvents`**——底层每 `emit` 一个事件，都会流经这个中央 Reducer：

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

读写闭环到这里就完全扣上了：
* 模型流式输出期间，`message_update` 只更新瞬态字段 `_state.streamingMessage` 供 UI 渲染，绝不污染 `_state.messages`；
* **只有收到 `message_end` 时**，完整终态消息才被 `push` 进 `this._state.messages` 完成 Commit；
* 工具执行期间，通过替换 `pendingToolCalls` 集合追踪在途工具。

这本质上是轻量的 **Event Sourcing / Reducer 模式**：底层只负责按顺序上报发生了什么事实（Event），外壳作为唯一的写入点，按确定规则把事件折算成稳定状态。

---

## 运行中怎么管并发与插话：互斥锁与双队列缓冲池

解决了单次运行的“读写闭环”，接下来面对的是更真实的人机交互问题：**一次运行往往持续几十秒，期间如果有新的外部触发进来怎么办？**

### 1. 入口排他锁与等待原语：`runWithLifecycle`

> 📍 **源码定位**：[`packages/agent/src/agent.ts#L517-L540`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent.ts#L517-L540)

`Agent` 把所有会驱动循环的入口都收口进 `runWithLifecycle`，在最外层加了一把单实例排他锁：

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

这里封装了两项基础保障：
* **单实例排他锁**：通过 `this.activeRun` 禁止对同一个 `Agent` 实例并发调用两次 `prompt()`（不同会话实例之间互不影响），防止共享状态机竞态；
* **`waitForIdle()` 等待原语**：将 Promise 的 `resolve` 挂在 `this.activeRun` 上，直到 `finally` 里的 `finishRun()` 才结算释放，确保外部 `await agent.waitForIdle()` 一定等到当前 Run 及所有事件回调全部结束。

---

### 2. 运行中想插话怎么办？双队列缓冲池（Steering vs Follow-up）

> 📍 **源码定位**：[`packages/agent/src/agent.ts#L149-L180`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent.ts#L149-L180)

看 `runWithLifecycle` 报错里那句提示就能明白设计意图：`"Agent is already processing. Use steer() or followUp() to queue messages..."`。既然运行中不能直接重入 `prompt()`，用户中途输入就交给外壳维护的两条异步缓冲队列 `PendingMessageQueue`：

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

队列支持两种消费策略（`QueueMode`）：`one-at-a-time`（每轮只放一条，防止连续多条指令互相干扰）和 `all`（整批取出）。两条队列在语义和拉取时机上泾渭分明：

| 维度 | 插话纠偏（Steering） | 追加待办（Follow-up） |
| :--- | :--- | :--- |
| **外部 API** | `agent.steer(message)` | `agent.followUp(message)` |
| **优先级** | 高优先级（即时干预） | 低优先级（延后执行） |
| **拉取时机** | **当前 Turn 结束后**，由内层循环的 `getSteeringMessages` 立刻拉取 | **内层循环无新工具调用、准备停机时**，由外层循环的 `getFollowUpMessages` 唤醒 |
| **典型场景** | *“刚才找错目录了，改看 `/dist`”* | *“跑完测试后，顺手更新一下文档”* |
| **调度语义** | 修正当前任务的执行方向 | 当前任务收敛后，衔接下一阶段任务 |

外壳在构造 `AgentLoopConfig` 时，只需要把 `() => this.steeringQueue.drain()` 和 `() => this.followUpQueue.drain()` 注入给底层，就能把人机协同（Human-in-the-Loop）无侵入地接入双层 `while` 循环。

---

## 崩了怎么收口：`handleRunFailure` 与异常事件链

> 📍 **源码定位**：[`packages/agent/src/agent.ts#L542-L559: handleRunFailure`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent.ts#L542-L559)

最后回到 `runWithLifecycle` 的 `catch` 分支。在 `01.1` 中我们提到，如果外部调用的是 `agentLoop`（返回 `EventStream`、内部用 `void runAgentLoop(...)` 启动的包装），底层抛未捕获异常时消费端可能永远等不到 `agent_end`。

**`Agent` 外壳之所以能兜住这个问题，是因为它绕过了 `agentLoop` 的 `EventStream` 包装，在 `executor` 里直接 `await runAgentLoop(...)` / `await runAgentLoopContinue(...)`，并把 `(event) => this.processEvents(event)` 直接作为 `emit` 回调传入。** 因此，底层任何未捕获异常都会沿 Promise 链冒泡进 `runWithLifecycle` 的 `catch`，交由 `handleRunFailure` 统一收尾：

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

完整的故障收口分四步：
1. `runWithLifecycle` 的 `catch` 捕获未预期错误；
2. `handleRunFailure` 现场合成一条带 `errorMessage` 和 `stopReason` 的标准 `failureMessage`；
3. 按事件协议补发 `message_start → message_end → turn_end → agent_end`，让前端订阅者按常规路径退出渲染并记录错误消息；
4. `finally` 执行 `finishRun()`，重置 `isStreaming` 并唤醒所有 `waitForIdle()` 等待者。

无论底层是网络断开、模型客户端报错还是钩子抛异常，外壳状态机都不会悬死。

---

## 设计边界与工程权衡

`Agent` 外壳把单机多轮交互所需的隔离、缓冲与兜底做得很紧凑，但如果放进生产级分布式基础设施里，还有三条边界需要提前看清：

1. **状态仅驻留内存，未负责落盘**：  
   `this._state.messages` 只存在进程内存中，进程 OOM 或重启即丢失。持久化（如 JSONL 日志、Checkpoint 或数据库存储）交给了更上层的 Session 管理器（`packages/coding-agent`）。
2. **串行 `await` 监听器的背压风险**：  
   `processEvents` 末尾采用 barrier 语义逐个 `await listener(...)`，保证 UI 严格有序，但慢消费者会直接拖慢状态推进与下一轮调度（具体权衡与宿主解耦方式见 [01.3 事件体系](/posts/pi-agent-streaming-and-interaction/)）。
3. **单实例排他锁仅适配单机单会话模型**：  
   `this.activeRun` 依赖单进程内存变量互斥。在多 Worker 水平扩展的服务端架构里，同一会话的请求可能落到不同节点，需要把互斥锁下沉到分布式租约（Lease）或任务队列分区。

---

## 结语

把 01.1 和 01.2 合在一起看，pi 的 `Agent Runtime` 分层已经非常清楚：

| 层次 | 源码位置 | 核心职责 |
| :--- | :--- | :--- |
| **无状态内核（Core）** | `packages/agent/src/agent-loop.ts` | 双层 `while` 推进与四类终止条件、三阶段工具防御管线、错误转 Observation、流式事件折叠 |
| **有状态外壳（Shell）** | `packages/agent/src/agent.ts` | `MutableAgentState` Transcript 容器、`createContextSnapshot` 浅拷贝隔离、`processEvents` Reducer、单实例锁与双队列、异常事件链兜底 |

内核专注跑完每一次循环，外壳专注守住跨轮状态与人机交互边界。下一篇我们顺着 `processEvents` 往外再走一步，拆解 pi 的四层事件协议如何把运行过程实时呈现给终端和 Web 宿主。

> 上一篇：[Agent Infra 01.1｜拆解 pi 的 agent-loop：从 ReAct 到无状态执行内核](/posts/from-react-theory-to-pi-agent-loop/)

> 下一篇：[Agent Infra 01.3｜拆解 pi 的事件体系：如何把执行过程流式呈现给用户](/posts/pi-agent-streaming-and-interaction/)

> 延伸阅读：[Agent Infra 02.1｜拆解 pi 的上下文管理：长会话估算、压缩与重建](/posts/pi-context-management/)

---

## References

- [earendil-works/pi 官方开源仓库](https://github.com/earendil-works/pi)
- [pi 源码：packages/agent/src/agent.ts](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent.ts)
- [pi 源码：packages/agent/src/agent-loop.ts](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent-loop.ts)
- [Building effective agents - Anthropic](https://www.anthropic.com/engineering/building-effective-agents)
