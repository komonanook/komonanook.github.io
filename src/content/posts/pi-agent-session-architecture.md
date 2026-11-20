---
author: komo
pubDatetime: 2026-11-20 11:58:00
title: 从无状态内核到多轮会话：拆解 pi 的 Agent 外壳与 Session 机制
featured: false
draft: false
tags:
  - agent-engineer
description: 拆解 pi-agent 的有状态外壳：如果 agent-loop 是无状态的纯函数，那多轮对话的历史由谁持有？深入剖析 Agent 类的上下文快照隔离、双队列人机交互缓冲池，以及事件驱动的状态 Reducer。
---

## Table of contents

## 写在前面：为什么光有 agent-loop 还不够？

在上一篇《从 ReAct 理论到工程落地：拆解 pi 的 agent-loop》中，我们深入剖析了开源项目 [pi-agent](https://github.com/earendil-works/pi)（本文源码锁定于快照版本 [`edfe6b2`](https://github.com/earendil-works/pi/tree/edfe6b2ef32283d31efc9e26db86fe48be19d3b2)）最底层的无状态循环内核 —— `agentLoop`。

在那篇文章的结尾，我们留下了一个巨大的悬念与架构代价：
> `agent-loop` 声称自己是不持有任何跨调用状态的“纯函数”，但为了支持前端实时打字机效果和工具结果入栈，它在执行过程中会**直接原地修改（mutate）传入的上下文数组**；同时，它是一个单次任务执行器，一旦退出，内部的所有中间变量灰飞烟灭。

这立刻引出了一个根本性的系统工程问题：  
**如果底层的内核是无状态的，那么一个面对真实人类用户的 Agent，它的长期对话记忆究竟存放在哪里？当用户正在拼命敲键盘插话时，消息如何不丢失？下层原地修改数组的破坏性副作用，又是被谁挡在外面的？**

如果说 `agent-loop` 是 Agent 内部每分钟跳动数十次、不知疲倦执行 ReAct 闭环的**“心脏”**；那么本篇我们要拆解的 [`packages/agent/src/agent.ts`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent.ts) 中的 `Agent` 类，就是承载这颗心脏、维系跨轮生命周期、与人类世界全双工交互的**“完整身体（Session 外壳）”**。

本文将顺着这一脉络，彻底补齐 Agent Runtime 拼图的最后一块基石。

---

## 为什么纯函数内核必须套一层有状态外壳？

在软件工程中，“纯函数（Pure Function）”是所有程序员追求的圣杯：无副作用、容易单测、崩溃后拿参数就能复现。但当我们将视角从“计算引擎”切换到“用户产品”时，纯函数的理想化假设立刻遇到了四大现实难题：

```
                    ┌────────────────────────────────────────────────────────┐
                    │                   Agent (有状态 Session 外壳)           │
                    │  - 持有完整对话历史 Transcript  - 拦截并发调用冲突        │
                    │  - 双队列缓冲中途插话/追加任务  - 消费事件并提交状态更新  │
                    └───────────────────────────┬────────────────────────────┘
                                                │ 1. 制作快照 (Snapshot)
                                                │ 2. 注入外部钩子 (Config)
                                                ▼
                    ┌────────────────────────────────────────────────────────┐
                    │                 agentLoop (无状态计算内核)             │
                    │  - 双层 While 循环推进        - 原地修改快照数组       │
                    │  - 执行工具与流式推理         - 广播细粒度事件流       │
                    └────────────────────────────────────────────────────────┘
```

1. **会话状态必须持久化（Session Continuity）**：  
   用户在终端或聊天窗口里，不是只发一条指令就结束，而是长期的、多轮的交互。每一次交互产生的新消息，必须有一个稳定的宿主将其沉淀为“长期的对话历史（Transcript）”。
2. **入参篡改的安全隔离（Snapshot Guard）**：  
   `agent-loop` 为了追求极致的局部性能，会原地 push 工具结果和 assistant 消息。如果上层直接把自己的状态数组传进去，就会遭遇数据污染。必须有一层防护罩在每次启动循环前完成安全隔离。
3. **异步人机交互的缓冲池（Message Buffering）**：  
   大模型思考和执行耗时 Shell 工具可能需要 30 秒。在这 30 秒期间，用户突然在输入框敲下：“*等等，刚才那个文件先别删！*”此时底层循环正在高速运转，这句紧急插话必须被安全暂存，并在精准的时机注入给大模型。
4. **生命周期并发守门员（Concurrency Lock）**：  
   底层的 `agentLoop` 纯函数虽然天然支持多会话并发，但在**同一个 Agent 实例（即单个 Session 会话）内部**，绝不能同时并发处理两个主提示词（Prompt），否则该会话内部唯一的上下文历史与状态机将彻底陷入竞态撕裂（Race Condition）。

为了解决上述问题，pi 采用了经典的 **“内核-外壳（Core-Shell）架构”**：内核只管单次 ReAct 运转，外壳 `Agent` 类负责承包所有脏活累活。

---

## 状态容器与快照隔离：解密 `createContextSnapshot`

### 1. 状态容器的设计：MutableAgentState

> 📍 **源码定位**：[`packages/agent/src/agent.ts#L71-L112`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent.ts#L71-L112)

在 `Agent` 类内部，维护了一个私有的核心状态对象 `this._state`，它的构造工厂函数如下：

```typescript
function createMutableAgentState(initialState?: AgentInitialState): MutableAgentState {
    let tools = initialState?.tools?.slice() ?? [];
    let messages = initialState?.messages?.slice() ?? [];
    const initialMessage = createInitialSystemMessage(initialState?.systemPrompt, tools.map(toToolDeclaration));
    if (messages[0]?.role !== "system" && initialMessage) messages.unshift(initialMessage);

    return {
        get systemPrompt() {
            return getCurrentSystemPrompt(messages);
        },
        model: initialState?.model ?? DEFAULT_MODEL,
        thinkingLevel: initialState?.thinkingLevel ?? "off",
        get tools() {
            return tools;
        },
        set tools(nextTools: AgentTool<any>[]) {
            tools = nextTools.slice();
        },
        get messages() {
            return messages;
        },
        set messages(nextMessages: AgentMessage[]) {
            messages = nextMessages.slice();
        },
        isStreaming: false,
        streamingMessage: undefined,
        pendingToolCalls: new Set<string>(),
        errorMessage: undefined,
    };
}
```

这段代码看似简单，实则隐藏了三个极为考究的工程细节：

* **单一事实来源（Single Source of Truth）的系统提示词**：  
  在传统框架中，`systemPrompt` 字符串往往与 `messages` 历史数组分开独立存储，容易引发状态不同步。pi 采用了一种更纯粹的 Transcript 架构：在初始化时通过 `createInitialSystemMessage` 将系统提示词与初始工具声明统一封装为一条首部 System 消息，直接推入 `messages[0]`。  
  这意味着整个会话的持久化与序列化只需依赖单一的 `messages` 数组；而外层的 `systemPrompt` 则被实现为一个计算属性（Getter），通过 `getCurrentSystemPrompt(messages)` 动态解析头部消息，既消除了状态冗余，又向外部消费方保持了透明的只读兼容。
* **深浅拷贝的平衡**：  
  在外部给 `tools` 或 `messages` 赋值时，Setter 统一执行 `.slice()` 浅拷贝。这意味着外部永远无法直接篡改 Agent 类内部维护的数组引用。
* **瞬态感知的运行时标志**：  
  `isStreaming`（是否正在流式生成）、`streamingMessage`（正在被打字机渲染的半成品消息）以及 `pendingToolCalls`（当前正在并发执行中的工具 ID 集合）。这三个字段不参与大模型对话历史，但对外部 UI 状态渲染至关重要。

---

### 2. 揭秘防御真相：为什么只做浅拷贝就能兜住 Mutation？

> 📍 **源码定位**：[`packages/agent/src/agent.ts#L469-L474: createContextSnapshot`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent.ts#L469-L474)

在上一篇文章中我们曾指出：`agent-loop` 内部会直接执行 `context.messages.push(...)` 和 `context.messages[last] = partialMessage`。

那么，`Agent` 类是如何将下层的这只“破坏性之手”挡在门外的？看核心方法：

```typescript
private createContextSnapshot(): AgentContext {
    return {
        messages: this._state.messages.slice(),
        tools: this._state.tools.slice(),
    };
}
```

在每次驱动底层循环时（不管是 `runPromptMessages` 还是续跑 `runContinuation`），`Agent` 类给下层传递的**从来都不是 `this._state.messages` 本身，而是通过 `.slice()` 制作的一份全新浅拷贝快照！**

#### 为什么不需要耗费性能做深拷贝（Deep Clone）？
很多初学者会疑惑：`.slice()` 只是浅拷贝了数组外壳，里面的 Message 对象还是同一个引用，这样真的安全吗？

答案极其精妙：**在 Agent 执行循环中，被修改的从来都是“数组的长度与末尾索引的指向”，而不是既有历史消息对象内部的属性！**
* 下层 push 新工具结果，push 进的是全新的 snapshot 数组，`this._state.messages` 纹丝不动；
* 下层流式替换末尾的 `partialMessage`，替换的也是 snapshot 数组最后一个槽位引用的地址。

**真正的历史是只读的，生长的变化全在快照里。** 这种“外壳浅拷贝 + 内部只读对象”的设计，既达到了完全的数据隔离，又避免了长文本场景下每次深拷贝几十万 Token 带来的巨大 CPU 与内存开销。

---

## 双队列交互缓冲池：Steering 与 Follow-up 的消息流水线

当大模型正在耗时执行一段长达一分钟的编译命令时，用户在界面上输入了新指令。在传统的同步架构中，系统要么忽略用户输入，要么必须粗暴地打断当前进程。

pi 给出了一套极其优雅的双队列异步缓冲机制：**将用户的中途输入划分为两种完全不同的语义 —— 插话纠偏（Steering）与追加代办（Follow-up）。**

```
               ┌───────────────────────┐
               │    用户在执行中输入    │
               └───────────┬───────────┘
                           │
             ┌─────────────┴─────────────┐
             ▼                           ▼
    [ steer(message) ]         [ followUp(message) ]
             │                           │
             ▼                           ▼
   ┌───────────────────┐       ┌───────────────────┐
   │   SteeringQueue   │       │   FollowUpQueue   │
   │  (高优先级插话池)  │       │   (低优先级代办池) │
   └─────────┬─────────┘       └─────────┬─────────┘
             │                           │
             │ 在每轮 Turn 结束后立刻拉取  │ 仅当 Agent 准备停机时才唤醒
             ▼                           ▼
┌────────────────────────────────────────────────────────┐
│                   底层 agentLoop 调度                  │
└────────────────────────────────────────────────────────┘
```

### 1. 队列实现：PendingMessageQueue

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

队列支持两种消费策略（`QueueMode`）：
* **`one-at-a-time`（单条逐轮释放，默认推荐）**：如果用户连打了三句话，每轮 Turn 结束后只取第一条喂给模型。给大模型思考消化的时间，防止多条指令互相矛盾造成注意力涣散；
* **`all`（批量倾泻）**：一次性把排队的所有消息合并推进上下文。

---

### 2. 语义对决：Steering vs Follow-up

| 维度 | 插话干预（Steering） | 任务追加（Follow-up） |
| :--- | :--- | :--- |
| **API 调用** | `agent.steer(message)` | `agent.followUp(message)` |
| **优先级** | **高优先级（即时干预）** | **低优先级（延后代办）** |
| **消费时机** | **当前 Turn 一结束**，立刻注入为 `pendingMessages` | **只有当内层循环彻底无事可做**，准备停机时才被拉取 |
| **典型场景** | *“等等，刚才找错目录了，看 /dist 目录”* | *“做完手头的测试后，顺便把文档也更新一下”* |
| **对心智的影响** | 改变当前正在进行的任务航向 | 当前任务完成后，开启下一个新任务阶段 |

通过这套双队列解耦，上层的 Session 赋予了下层单向循环极其罕见的**“半路可控性”**，真正做到了“人机协同（Human-in-the-Loop）”。

---

## 全生命周期调度与状态机：真实的事件 Reducer

在上一篇中我们讲过：`agentLoop` 运行时会持续对外 `emit` 事件流。那么，这些事件流最终流向了哪里？谁才是真正更新对话历史的那双手？

答案就是 `Agent` 类的核心中枢：**`runWithLifecycle` 与 `processEvents`**。

### 1. 并发锁与生命周期治理（runWithLifecycle）

> 📍 **源码定位**：[`packages/agent/src/agent.ts#L517-L540`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent.ts#L517-L540)

```typescript
private async runWithLifecycle(executor: (signal: AbortSignal) => Promise<void>): Promise<void> {
    // 1. 并发排他锁
    if (this.activeRun) {
        throw new Error("Agent is already processing. Use steer() or followUp() to queue messages, or wait for completion.");
    }

    // 2. 为本次执行创建独立的打断器与挂起 Promise
    const abortController = new AbortController();
    let resolvePromise = () => {};
    const promise = new Promise<void>((resolve) => {
        resolvePromise = resolve;
    });
    this.activeRun = { promise, resolve: resolvePromise, abortController };

    // 3. 标记进入流式状态
    this._state.isStreaming = true;
    this._state.streamingMessage = undefined;
    this._state.errorMessage = undefined;

    try {
        await executor(abortController.signal);
    } catch (error) {
        // 4. 异常收敛兜底
        await this.handleRunFailure(error, abortController.signal.aborted);
    } finally {
        // 5. 释放运行锁，通知所有等待者
        this.finishRun();
    }
}
```

这里展现了极高的并发防护工程水准：
1. **排他锁（Mutual Exclusion）**：`if (this.activeRun) throw Error`。注意这是针对**单个 Agent 实例（单个会话）**的严格保护，禁止外部对同一个实例同时触发两次 `agent.prompt()`（不同会话实例之间相互独立并发）。如果用户想在当前会话追加输入，必须使用我们在上节提到的 `steer()` 或 `followUp()`；
2. **优雅的 `waitForIdle()` 机制**：内部利用闭包把 `Promise` 的 `resolve` 挂在 `this.activeRun` 上。外部任何地方调用 `await agent.waitForIdle()`，都会安全地等待当前 Run 及其所有事件监听器完全结算（Settle）后才被唤醒。

---

### 2. 状态落盘之谜：processEvents 才是真正的 Reducer！

> 📍 **源码定位**：[`packages/agent/src/agent.ts#L575-L620: processEvents`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent.ts#L575-L620)

很多人误以为消息是在底层循环里写入历史的，**大错特错！真正的历史 Commit，发生在外壳的 `processEvents` 监听器里！**

```typescript
private async processEvents(event: AgentEvent): Promise<void> {
    switch (event.type) {
        case "message_start":
            this._state.streamingMessage = event.message;
            break;

        case "message_update":
            // 仅仅更新打字机展示态，绝不持久化！
            this._state.streamingMessage = event.message;
            break;

        case "message_end":
            // 关键时刻！大模型生成完整终态包，清空瞬态，正式提交入历史！
            this._state.streamingMessage = undefined;
            this._state.messages.push(event.message);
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

    // 顺序广播给外部注册的订阅者
    for (const listener of this.listeners) {
        await listener(event, this.signal!);
    }
}
```

看到这段代码，第一篇的所有谜底彻底揭晓：
* 在大模型生成 Token 的漫长几秒钟里，`message_update` 只是把半成品存进 `_state.streamingMessage` 给前端看；
* **只有收到 `message_end` 的那一瞬间**，这句 Assistant 消息才会被 `.push(event.message)` 写入真正的 `this._state.messages`！
* 所有的工具调用，开始时在 `pendingToolCalls` 打上标记，结束时移除，从而让外部时刻感知“当前还有哪些异步工具在跑”。

这正是标准的 **CQRS（命令查询职责分离）与 Event Sourcing 思想**：下层只管广播发生了什么事实（Event），上层由 Reducer 根据事件逐步折叠出最新、合法的确定性状态！

---

### 3. 闭环解密：如何化解底层 Promise 悬挂？

> 📍 **源码定位**：[`packages/agent/src/agent.ts#L542-L559: handleRunFailure`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent.ts#L542-L559)

在上一篇文章第四篇章中，我们曾尖锐指出：底层 `agentLoop` 是通过 `void runAgentLoop(...)` 异步启动的，如果底层代码发生严重未捕获异常被 Reject，事件流可能永远收不到 `agent_end`，导致消费端永久挂起等待。

看 `Agent` 外壳是如何在 `handleRunFailure` 里优雅化解这个致命隐患的：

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

    // 强行合成并补齐所有收尾事件！
    await this.processEvents({ type: "message_start", message: failureMessage });
    await this.processEvents({ type: "message_end", message: failureMessage });
    await this.processEvents({ type: "turn_end", message: failureMessage, toolResults: [] });
    await this.processEvents({ type: "agent_end", messages: [failureMessage] });
}
```

一旦底层的 `executor` 抛出崩溃性异常：
1. `Agent` 类立刻拦截捕获；
2. 现场合成一条合法的、带有 `errorMessage` 的 `failureMessage`；
3. **按严格顺序强制补齐广播 `message_start → message_end → turn_end → agent_end` 完整的终结事件链！**
4. 最后在 `finally` 中调用 `this.activeRun?.resolve()` 解开所有等待者。

这种极致的防御性编程，确保了无论底层发生多么离奇的崩溃，前端 UI 和外部调用方永远都能收到优雅的报错信息并安全退出，绝不发生进程悬死！

---

## 结语：Agent Runtime 拼图的圆满收官

至此，我们用两篇长文，终于将 **Agent Runtime（智能体运行时）** 这座核心引擎的全景拼图拼凑完整：

```
┌────────────────────────────────────────────────────────────────────────┐
│                        主题 1：Agent Runtime 全景                      │
├────────────────────────────────────────────────────────────────────────┤
│  【上篇：内核】agent-loop.ts                                            │
│    - ReAct 双层 while 状态机推进                                        │
│    - prepare → execute → finalize 三阶段工具防御管线                     │
│    - 错误包装为 Observation 驱动大模型自我纠错 (Self-Correction)        │
│    - Token 流折叠与 AbortSignal 全链路响应式打断                       │
├────────────────────────────────────────────────────────────────────────┤
│  【下篇：外壳】agent.ts                                                 │
│    - createContextSnapshot 浅拷贝隔绝底层参数突变 (Mutation)             │
│    - Steering / Follow-up 双队列实现全双工人机协同 (Human-in-the-Loop)   │
│    - processEvents 作为中央 Reducer 精准提交持久历史 (Commit)           │
│    - runWithLifecycle 并发排他锁与合成错误事件兜底机制                  │
└────────────────────────────────────────────────────────────────────────┘
```

**心脏（Loop）负责专注奔跑，身体（Session）负责安顿记忆与抵御风雨。**  
只有当无状态的纯逻辑，与有状态的安全外壳结合在一起时，大模型才真正摆脱了单次对话玩具的束缚，成为了一个可以被托付复杂现实任务的生产级智能体。

至此，**「做好 Agent 的 12 个阶段」之「阶段 1：Agent Runtime」正式圆满收官！**

在接下来的阶段 2 中，我们将向系统的下一道难关进发 —— **上下文与状态管理：探讨面对 100 轮长对话与数十万 Token 时，系统如何优雅“失忆”、动态剪枝与自适应压缩！**

---

## References

- [earendil-works/pi 官方开源仓库](https://github.com/earendil-works/pi)
- [pi 源码：packages/agent/src/agent.ts](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent.ts)
- [pi 源码：packages/agent/src/agent-loop.ts](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent-loop.ts)
- [Building effective agents - Anthropic](https://www.anthropic.com/engineering/building-effective-agents)
