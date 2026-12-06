---
author: komo
pubDatetime: 2026-08-25T11:19:06+08:00
modDatetime: 2026-12-06T17:26:00+08:00
title: "Agent Infra 01.1｜拆解 pi 的 agent-loop：从 ReAct 到无状态执行内核"
featured: false
draft: false
tags:
  - agent-engineer
description: 从学术界的 ReAct 范式到工业界的代码落地：探讨 Agent 循环如何解决大模型单次调用的局限、理论在现实中遭遇的收敛与副作用难题，并深度拆解 pi 的无状态内核、流式事件折叠与三阶段工具防御管线。
---

## Table of contents

## 写在前面：从单次对话到自主智能体
在很多人的直觉里，让大模型帮我们写代码、做运维，似乎只要写一段精心设计的 Prompt，调用一次 `client.chat.completions.create()` 就够了。

但只要你真正做过复杂任务（比如让模型自主定位并修复一个大型项目的 Bug），就会很快撞上一堵墙：**模型一次性给出的代码往往跑不通，缺少文件读写权限，无法验证执行结果，面对报错更无法自我调整。** 最终，人类依然要充当那个不知疲倦的“搬运工”——把报错复制回输入框，让模型再猜一次。

从普通的“对话模型（Chatbot）”跨越到自主执行的“智能体（Agent）”，分水岭从来不在于底层模型有多大，而在于**是否存在一个能够驱动模型“持续运转、感知环境、自主纠偏”的控制内核 —— Agent Loop**。

学术界最早在 ReAct 等论文中，将这种能力形式化为“思考（Reasoning）与行动（Acting）”的交替循环。然而，论文里的数学模型往往建立在理想世界的假设之上；当我们在工业界写下一行行代码时，面对的却是网络抖动、工具超时、上下文爆炸和不可逆的误操作。

开源项目 [pi-agent](https://github.com/earendil-works/pi)（以下简称 pi，本文源码解析锁定于提交快照 [`edfe6b2`](https://github.com/earendil-works/pi/tree/edfe6b2ef32283d31efc9e26db86fe48be19d3b2)）给出了一个非常克制的无状态内核实现。仓库自底向上分为三层：`packages/ai` 负责多模型流式适配，`packages/agent` 封装无状态循环内核（`agent-loop.ts`）与有状态会话外壳（`agent.ts`），`packages/coding-agent` 则是上层的编程产品与上下文压缩策略。

本文聚焦最底层的执行内核 `agent-loop.ts`，依次回答三个问题：
1. 学术界为了解决单次调用局限，提出了怎样的循环理论原型？
2. 这些理想假设在真实工程落地时，会碰到哪些绕不开的新难题？
3. pi 是如何把抽象公式落成兼顾流式、防御与干预的工程 Loop 的？

> [!NOTE] 系列坐标（Agent Infra 01 · Agent Runtime）
> 本文是 Agent Runtime 模块的第 1 篇（01.1），拆解无状态执行循环 `agent-loop.ts`。
> - 续篇（01.2 · 有状态会话壳）：[拆解 pi 的 Agent 外壳：多轮会话管理与快照隔离](/posts/pi-agent-session-architecture/)
> - 续篇（01.3 · 事件与呈现）：[拆解 pi 的事件体系：如何把执行过程流式呈现给用户](/posts/pi-agent-streaming-and-interaction/)
> - 延伸（02.1 · 上下文管理）：[拆解 pi 的上下文管理：长会话估算、压缩与重建](/posts/pi-context-management/)

## 理论原点：从单次调用到 ReAct

### 1. 单次调用的本质局限：模型摸不到真实环境

标准的自回归语言模型（Autoregressive LLM）本质上是一个**静态条件概率生成器**：给定初始 Prompt 和固化权重，一次前向生成就走完整个过程，中间没有外部反馈回路。面对真实工程任务时，这种模式有三个先天局限：

- **摸不到真实环境**：模型不知道当前目录有哪些文件、上一个测试用例的真实输出——知识停留在训练截止点，感知不到眼前的动态环境。
- **推理与行动脱节**：单次调用要求模型在一次生成里既规划好全局步骤，又凭空假设所有外部执行结果；只要中间任意一步与现实有偏差，后续推演就会整体失效。
- **无法自我修正**：人类靠“做一步、看一眼、错了重来”的试错循环解决问题；单次生成的模型没有反馈闭环，一旦偏离，只能一路滑向幻觉。

### 2. 学术界的破局：ReAct 范式

为了打破这一局限，普林斯顿与 Google 团队提出了 **ReAct（Reasoning and Acting）** 范式。核心思路很直接：**把“内在思考”和“外在行动”放进同一个交替循环里。**

- **思考（Thought）**：维护目标与进度，决定下一步行动；
- **行动（Action）**：跳出模型自身的黑盒，调用外部环境（搜索引擎、文件系统、API）获取客观事实；
- **观察（Observation）**：环境对行动的真实反馈，作为新上下文反哺下一次思考。

学术界将这一过程形式化为自然语言状态空间中的闭环推进。在时间步 $t$：

1. **生成思考与行动**：`[Thought, Action] = LLM(Context)`，其中 Context 是截止到当前的历史交互轨迹；
2. **环境反馈**：`Observation = Environment.execute(Action)`；
3. **状态转移**：`Next_Context = Context + [Thought, Action, Observation]`。

这个 **Thought → Action → Observation** 的闭环，就是 **Agent Loop 的理论原点**。模型不再需要在一轮对话里“算尽一切”，而是走一步看一步，在试错中自我修正直至任务收敛。

---

## 从论文到工程：理想假设的四个现实瓶颈

ReAct 论文在 HotpotQA 和 ALFWorld 等受控学术基准上取得了很好的效果。在这些理想环境里，工具返回是确定性的、上下文长度基本够用、环境也可以随时 `reset()` 重置。

但把这个学术循环搬进真实工程（让 Agent 在你的本地代码库读写文件、跑终端命令），理想模型立刻会碰上**四个现实瓶颈**：

### 1. 死循环

在自然语言空间中，**Agent 缺乏数学意义上的收敛保证**，实际极易陷入两种死循环：要么**重复无意义行动**——调用 `search_file("config.json")` 没找到，下一轮还是一模一样的调用；要么**自言自语死锁**——任务明明已完成，却因缺少退出信号，在“反思 → 总结 → 再次反思”里空转停不下来。

学术界可以用人工设定的最大步数（Max Steps）直接斩断评估，工业代码必须自己设计严密的**收敛控制与退出分支**。

### 2. 上下文爆炸

ReAct 的状态转移是纯累加的：$h_{t+1} = h_t \circ (c_t, a_t, o_t)$，每一条行动与环境输出都原封不动追加进历史。一条 `cat large_file.ts` 就能塞进几千行文本，三五个轮次上下文便飙到数万 Token。

费用与延迟只是表层，更致命的是已被证实的 **“Lost in the Middle（中途迷失）”现象**——上下文越长，模型对深处的系统提示词与初始目标的遵从度越低，开始遗忘任务。

### 3. 误操作

学术测试集无论跑崩多少次，只需一条 `env.reset()` 就能复原。但真实的操作系统和网络环境是**带有强烈状态和不可逆副作用**的：`rm -rf ./dist` 误删了核心源文件、API 触发了重复扣款、发出了真实的邮件——都没有撤销键。

**绝不能把模型当成完全可信的执行器**：它给出的 Action 存在格式残缺、字段越界甚至注入风险。这就要求 Agent Loop 在执行任何工具前，必须有一道极其严格的**前置防御与拦截管线**，绝不能像学术论文那样无脑 `Env.step(action)`。

### 4. 交互黑盒

论文视角里，循环一旦启动就是全封闭黑盒，跑完或超步数才停机。但真实的开发者体验中，复杂重构可能让 Agent 连跑两三分钟——界面若毫无回显，用户会以为程序卡死；更糟的是**无法干预**：眼看着模型往错误的路径写代码、执行死循环命令，用户却必须拥有**即时打断（Cancellation）**与**半路插话纠偏（Steering）**的控制权。

---

## 工程落地：pi 的 agent-loop

面对上面四个现实问题（死循环、上下文爆炸、误操作、交互黑盒），pi 给出的方案非常克制：**把核心执行逻辑收敛为一个无状态的函数内核 —— `agent-loop`。**

### 1. 源码总览：入口、契约与循环骨架

> 📍 **源码定位**：[`packages/agent/src/agent-loop.ts`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent-loop.ts)

在深入细节前，先建立一张“理论到代码”的概念映射表，这是理解后续所有代码的钥匙：

| 学术概念（ReAct） | pi 中的 TypeScript 类型 / 变量 | 工程职责与实现 |
| :--- | :--- | :--- |
| **思考（Thought）** | `AssistantMessage`（含 reasoning 块） | 模型的思维链输出，用于规划和任务分解 |
| **行动（Action）** | `AgentToolCall` | 模型输出的工具调用意图（名称、ID、JSON 参数） |
| **观察（Observation）**| `ToolResultMessage` | 宿主环境执行工具后的客观输出与状态码 |
| **交互轨迹（Trajectory）**| `currentContext.messages` | 随着轮次推进不断累加的历史消息数组 |
| **环境策略（Policy）** | `streamFn` + `config.model` | 外部注入的流式推理函数与大模型配置 |
| **停机判定（Terminate）**| `shouldStopAfterTurn` / `terminate` 标记 | 判断任务是继续进入下一轮还是收敛退出 |

#### 入口契约：五样输入、一个事件流

pi 的 `agent-loop` 是一个高阶函数，用函数参数实现了控制反转——模型怎么调、决策问谁、何时中止，全由调用方注入；循环自己不实现任何具体能力，只保留流程编排权：

```typescript
export function agentLoop(
    prompts: AgentMessage[],
    context: AgentContext,
    config: AgentLoopConfig,
    signal: AbortSignal | undefined,
    streamFn: StreamFn,
): EventStream<AgentEvent, AgentMessage[]> {
    // 创建一个事件流对象，用于异步迭代事件
    const stream = createAgentStream();

    void runAgentLoop(
        prompts,
        context,
        config,
        async (event) => {
            stream.push(event);
        },
        signal,
        streamFn,
    ).then((messages) => {
        stream.end(messages);
    });

    return stream;
}
```

它的输入非常纯粹，只有五样：
- **新消息 prompts**：用户本次输入的新任务提示词；
- **上下文 context**：`AgentContext` 快照，包含历史消息数组 `messages`（首部 `system` 消息承载系统提示词与初始工具声明）与本次可执行工具列表 `tools`；
- **运行配置 config**：一组**外部钩子函数（Hooks）**——上下文转换、拦截器、中断队列拉取等。循环内部需要向外部决策的事情，全部通过钩子向外询问；
- **中断信号 signal**：标准的 Web API `AbortSignal`，用于用户在命令行按 ESC 或前端点击取消时，立即向下打断；
- **流式函数 streamFn**：向 LLM 发起流式请求的具体实现。

它的输出不是一个简单的 `Promise`，而是一个**事件流（`EventStream`）**：
调用方拿到事件流后异步迭代、渲染 UI，不必 await 整个循环结束。在循环运行期间，无论是 LLM 流式输出了一个 Token，还是工具开始执行、执行完毕，都会立即 `emit` 出对应的事件，把原本黑盒式的长等待拆成了可实时消费的状态流。

---

#### 续跑入口：为什么还需要 `agentLoopContinue`？

> 📍 **源码定位**：[`packages/agent/src/agent-loop.ts#L80-L109`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent-loop.ts#L80-L109)

除了 `agentLoop`，pi 还设计了一个配套的入口函数 `agentLoopContinue`——参数完全一致，只是不再传入 `prompts`，直接基于现有上下文拉起循环，用于 **从断点继续执行（Retry / Resume）**：

```typescript
export function agentLoopContinue(
    context: AgentContext,
    config: AgentLoopConfig,
    signal: AbortSignal | undefined,
    streamFn: StreamFn,
): EventStream<AgentEvent, AgentMessage[]> {
    const lastMessage = context.messages[context.messages.length - 1];
    if (lastMessage && lastMessage.role === "assistant") {
        throw new Error("Cannot continue from assistant message.");
    }
    // ... 内部直接调用 runLoop，无需传入 prompts
}
```

这个入口是很多开发者容易忽略的**工业级细节**：
* **为什么不需要传 `prompts`？**  
  在实际开发中，经常遇到“工具执行报错但希望 Agent 换个方式再试一次”，或者“网络短暂超时后重试”。此时上下文中已经存在了完整的上一轮错误观测（`toolResultMessage`），不需要用户再打字输入 prompt，直接基于现有上下文拉起循环即可。
* **为什么最后一条消息不能是 `assistant`？**  
  主流大模型 API（如 OpenAI、Anthropic）有严格的状态机协议：如果历史末尾是一条带有工具调用的 `assistant` 消息，下一条**必须**是对应的 `tool` 结果，不能让模型连续对着自己的发言再次推理，否则 API 会直接返回 400 校验错误。

两个入口对照着看，“无状态”就非常具体了：**新对话从 prompt 开始，断点续跑从 context 重启，底层复用同一套核心循环。**

---

#### 启动准备：runAgentLoop

> 📍 **源码定位**：[`packages/agent/src/agent-loop.ts#L111-L135`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent-loop.ts#L111-L135)

真正跑在 `agentLoop` 主体内部的是 `runAgentLoop` 函数。它负责在进入核心循环前，做好上下文初始化与启动事件的广播：

```typescript
export async function runAgentLoop(
    prompts: AgentMessage[],
    context: AgentContext,
    config: AgentLoopConfig,
    emit: AgentEventSink,
    signal: AbortSignal | undefined,
    streamFn: StreamFn,
): Promise<AgentMessage[]> {
    // Add prompts to context and emit events for them
    const newMessages: AgentMessage[] = [...prompts];
    const currentContext: AgentContext = {
        ...context,
        messages: [...context.messages, ...prompts],
    };

    await emit({ type: "agent_start" });
    await emit({ type: "turn_start" });

    for (const prompt of prompts) {
        await emit({ type: "message_start", message: prompt });
        await emit({ type: "message_end", message: prompt });
    }
    await runLoop(currentContext, newMessages, config, signal, emit, streamFn ?? getDefaultStreamFn());

    return newMessages;
}
```

这里做了一件关键动作：把 prompt 追加进上下文（通过 `[...context.messages, ...prompts]` 浅拷贝出新数组，避免直接改动外部传入的 `context.messages` 外壳），然后发送 `agent_start` / `turn_start` 以及每条 prompt 的 `message_start` / `message_end` 事件，最后正式交接给核心循环 `runLoop`。

> 注意：`runLoop` 一旦启动，后续所有轮次都会原地操作这份 `currentContext.messages`（且 `agentLoopContinue` 等底层续跑路径若不先拷贝也会直接共享调用方数组），因此外层 `Agent` 类依然会统一做快照隔离，详见后文“流式状态折叠”与“架构反思”。

---

#### 循环骨架：双层 while 的精密分工

> 📍 **源码定位**：[`packages/agent/src/agent-loop.ts#L172-L330`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent-loop.ts#L172-L330)

先建立一个核心工程概念：**一个 Turn 就是一次 LLM 调用**。整个循环的全部逻辑，本质上就是在决定“还要不要、以及能不能发起下一个 Turn”。

`runLoop` 内部由两层精密嵌套的 `while` 循环构成：
- **内层循环（Inner Loop）**：负责单个连续任务的自洽推进——处理当前轮的模型推理、执行本轮产生的一批工具调用，以及拉取中途插入的干预消息（Steering Messages）；
- **外层循环（Outer Loop）**：负责跨阶段任务的生命周期衔接——当内层循环认为“当前任务已经全部做完准备停机”时，外层向外部询问是否有排队追加的新任务（Follow-up Messages）。

读 `runLoop` 源码前，还要拆掉最后一个阅读路障：循环里有三个跟“消息”有关的变量同时在流动，极易混淆。它们并非新面孔，而是上一节刚创建的那三样东西——`currentContext` 由输入的 `context` 拷贝而来，`newMessages` 最终汇成函数的返回值，`emit` 通向输出的那个事件流，各自领了一个岗位：

| 循环内变量 | 对应入口契约里的 | 岗位职责 | 发送给 LLM？ |
| :--- | :--- | :--- | :--- |
| **模型上下文** `currentContext.messages` | 输入 `context` | **Agent 的短期记忆**，即概念映射表里的交互轨迹：历史对话、本轮工具调用与结果都追加于此 | **是**（经转换后喂给模型） |
| **本次产出清单** `newMessages` | 返回值 `AgentMessage[]` | **本次循环的纯产出**：只列新增消息，循环结束时原样交还调用方，持久化交给外层 | **否** |
| **实时事件流** `emit(event)` | 输出 `EventStream` | **单向广播管道**：打字增量、工具进度从这里抛给 UI，发完即弃 | **否** |

一句话记住分工：**上下文决定模型看到什么，清单决定调用方拿回什么，事件流决定外界看见什么。** 先用一张全景图把双层循环、收尾钩子和四类终止条件锚定下来，再对照下面的代码看同一条工具结果如何流向三处：

<figure style="text-align: center;">

![pi runLoop 双层循环与终止条件架构图](../../assets/images/pi-agent-loop-architecture.svg)

<figcaption><em>图 1：pi <code>runLoop</code> 双层循环、收尾钩子与终止条件全景</em></figcaption>

</figure>

```typescript
// Outer loop: 当 Agent 即将停止时，检查是否有队列中追加的 follow-up 任务
while (true) {
    let hasMoreToolCalls = true;

    // Inner loop: 消费工具调用与 steering 消息
    while (hasMoreToolCalls || pendingMessages.length > 0) { // [!code highlight]
        if (!firstTurn) {
            await emit({ type: "turn_start" });
        } else {
            firstTurn = false;
        }

        // 1. 处理待处理消息（在下一次 Assistant 响应前注入）
        if (pendingMessages.length > 0) {
            for (const message of pendingMessages) {
                await emit({ type: "message_start", message });
                await emit({ type: "message_end", message });
                currentContext.messages.push(message);
                newMessages.push(message);
            }
            pendingMessages = [];
        }

        // 2. 流式请求大模型并折叠接收响应
        const message = await streamAssistantResponse(currentContext, config, signal, emit, streamFunction);
        newMessages.push(message);

        // 异常退出检查
        if (message.stopReason === "error" || message.stopReason === "aborted") { // [!code highlight]
            await emit({ type: "turn_end", message, toolResults: [] });
            await emit({ type: "agent_end", messages: newMessages });
            return;
        }

        // 3. 过滤并执行工具调用
        const toolCalls = message.content.filter((c) => c.type === "toolCall");

        const toolResults: ToolResultMessage[] = [];
        hasMoreToolCalls = false;
        if (toolCalls.length > 0) {
            const executedToolBatch =
                message.stopReason === "length" // [!code highlight]
                    ? await failToolCallsFromTruncatedMessage(toolCalls, emit)
                    : await executeToolCalls(currentContext, message, config, signal, emit);
            toolResults.push(...executedToolBatch.messages);
            hasMoreToolCalls = !executedToolBatch.terminate; // [!code highlight]

            for (const result of toolResults) {
                currentContext.messages.push(result);
                newMessages.push(result);
            }
        }

        await emit({ type: "turn_end", message, toolResults });

        // 4. 准备下一轮配置
        const nextTurnContext = {
            message,
            toolResults,
            context: currentContext,
            newMessages,
        };
        const nextTurnSnapshot = await config.prepareNextTurn?.(nextTurnContext); // [!code highlight]
        if (nextTurnSnapshot) {
            currentContext = nextTurnSnapshot.context ?? currentContext;
            config = {
                ...config,
                model: nextTurnSnapshot.model ?? config.model,
                reasoning:
                    nextTurnSnapshot.thinkingLevel === undefined
                        ? config.reasoning
                        : nextTurnSnapshot.thinkingLevel === "off"
                            ? undefined
                            : nextTurnSnapshot.thinkingLevel,
            };
        }

        // 5. 策略停机判断
        if (
            await config.shouldStopAfterTurn?.({ // [!code highlight]
                message,
                toolResults,
                context: currentContext,
                newMessages,
            })
        ) {
            await emit({ type: "agent_end", messages: newMessages });
            return;
        }

        // 6. 拉取中途干预消息
        pendingMessages = (await config.getSteeringMessages?.()) || []; // [!code highlight]
    }

    // Agent 本应就此停机，检查是否有排队的追加任务
    const followUpMessages = (await config.getFollowUpMessages?.()) || []; // [!code highlight]
    if (followUpMessages.length > 0) {
        pendingMessages = followUpMessages;
        continue;
    }

    // 彻底无新任务，退出主循环
    break;
}
```

> [!NOTE] 认知细节：`hasMoreToolCalls` 到底在控制什么？
> 初读这段代码极易产生误解：既然本轮工具已经执行完毕，为什么 `hasMoreToolCalls` 反而被赋值为 `true`？
> 
> 这里的核心逻辑在于：**工具执行完毕产生的新观测（Observation），必须由大模型在下一轮 Turn 中亲眼看到并做出反思**。因此：
> * **只要本轮调用了工具**：`hasMoreToolCalls` 就会被置为 `true`（`!executedToolBatch.terminate`），驱动内层循环再转一圈，将工具结果喂给模型继续推理；
> * **只有当模型输出纯文本、不再调用任何工具时**：`hasMoreToolCalls` 才会保持为 `false`，内层循环自然收敛退出。
> 
> 简而言之：**“调了工具就必须看结果（继续转），没调工具才代表任务交代完毕（准备停）”**。

turn 结束后的收尾，按固定顺序走三个关键钩子：

```
turn_end
→ prepareNextTurn      基于本轮结果调整下一轮的上下文、模型与推理等级
→ shouldStopAfterTurn  判断是否就此停止
→ getSteeringMessages  拉取中途插入的干预消息
→ 可能发起下一轮
```

职责边界非常明确：`prepareNextTurn` 管**“下一轮怎么跑”**（支持动态换小模型、调整 thinking 等级、改写上下文），`shouldStopAfterTurn` 管**“还要不要跑”**。

注意一个非常精妙的工程细节：如果大模型输出因为达到了 Token 上限被截断（`stopReason === "length"`），末尾返回的工具 JSON 参数往往是不完整的残缺字符串。虽然一些宽松的 JSON 容错库可能尽力修复解析它，但**盲目执行残缺参数具有严重的不可逆破坏风险**！因此 pi 在此处的处理极其保守果断：`failToolCallsFromTruncatedMessage` **直接将整批工具全部标记为失败**，并生成错误观测回喂给模型，提示其在下一轮重新完整发起。

---

### 2. 死循环怎么办？—— 收敛控制与终止条件

前面提到，学术模型最直接的工程风险之一就是**缺乏收敛保证，容易陷入死循环**。`runLoop` 通过明确的控制流边界，把循环的停机归结为 **四类终止条件（Termination Conditions）**：

#### 1. 正常收敛（Natural Completion）
* **判定条件**：模型在推理后认为目标已达成，输出纯文本总结，响应中不包含任何 `toolCall`。
* **执行流转**：`toolCalls.length === 0` → `hasMoreToolCalls = false` → 若无中途插话（`pendingMessages.length === 0`），内层循环自然结束；外层拉取 `getFollowUpMessages()` 确认无追加任务后命中末尾 `break`，循环正常退出。

#### 2. 工具显式终止（Explicit Tool Termination）
* **判定条件**：模型调用了带有终结语义的工具 —— 且**同批所有工具的执行结果都带 `terminate: true`**（`shouldTerminateToolBatch` 用 `every` 判断，详见下文“三阶段工具防御管线”一节）。
* **执行流转**：`shouldTerminateToolBatch` 返回 true，使得 `hasMoreToolCalls = !executedToolBatch.terminate` 变为 `false`，内层循环不再开启下一轮推理。
* **真实形态**：`terminate` 不是某个工具的名字，而是工具返回值上的一个标记（`AgentToolResult.terminate?: boolean`，注释原文是“Hint that the agent should stop after the current tool batch”）。pi 内置的 8 个工具（`read` / `bash` / `powershell` / `edit` / `write` / `grep` / `find` / `ls`）都不带它，这个钩子留给“退出类”工具和扩展工具：

  ```ts
  import { Type } from "@sinclair/typebox";

  const exitParams = Type.Object({
      reason: Type.String({ description: "退出原因" }),
  });

  const exitTool: AgentTool<typeof exitParams> = {
      name: "exit",
      label: "Exit",
      description: "任务目标已达成或确认无法继续时调用，结束本次 agent 循环。",
      parameters: exitParams,
      async execute(_toolCallId, { reason }) {
          return {
              content: [{ type: "text", text: `已结束：${reason}` }],
              details: undefined,
              terminate: true,   // ← 唯一的关键
          };
      },
  };
  ```

  把它换成普通 `read` 工具，返回的 `terminate` 是 `undefined`，循环就会带着工具结果再转一圈。业界同类工具即 `final_answer` / `submit` / `exit_plan_mode` 这类“交出结果即收工”的指令。
* **标记不止一个来源**：工具自己返回之外，`beforeToolCall` 钩子在拦下调用时可置 `result.terminate = true`（权限不足、命中黑名单时不必执行工具，直接终结循环）；`afterToolCall` 钩子可用 `terminate: afterResult.terminate ?? result.terminate` 覆盖或保留它 —— 钩子有最终决定权（详见下文“三阶段工具防御管线”一节）。

#### 3. 外部策略中止（Policy Termination）
* **判定条件**：外部注入的钩子 `shouldStopAfterTurn` 返回了 `true`。
* **工程场景**：这是防范“自言自语死锁”和 Token 预算失控的硬上限机制。外部 Harness 可以按累计 Turn 数（例如 30 轮上限）或累计 Token 成本做策略判断，一旦越界直接返回退出。

#### 4. 异常与取消中断（Error / Abort）
* **判定条件**：`message.stopReason === "error" || message.stopReason === "aborted"`。
* **工程场景**：用户触发 `AbortSignal`（底层 fetch 连接被取消，客户端把已生成的文本封包并标记 `stopReason: "aborted"`），或底层 API 鉴权/网络发生不可恢复错误。循环跳过后续工具执行，直接广播 `turn_end` 与 `agent_end` 并返回，及时释放资源。

### 3. 交互黑盒怎么办？—— LLM 调用边界与流式状态折叠

> 📍 **源码定位**：[`packages/agent/src/agent-loop.ts#L390-L479: streamAssistantResponse`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent-loop.ts#L390-L479)

学术界论文从不关心响应延迟，但在真实工程中，如果让用户面对黑盒等待几分钟，产品几乎不可用。`streamAssistantResponse` 负责解决两大核心问题：
1. 向大模型发起流式请求，并将 AgentMessage 转换为大模型识别的统一格式；
2. **事件折叠（Event Folding）**：将 LLM 底层的细粒度 Token 流，平滑转换为 UI 前端能实时消费的粗粒度消息事件。

进入函数后按顺序做六步：

1. **transformContext 钩子**：允许对消息列表做转换（如压缩、重写），返回新的消息列表；
2. **convertToLlm**：把 `AgentMessage[]` 转成 `pi-ai` 层面的 LLM 兼容消息 `Message[]`；
3. **normalizeContext 标准化上下文**：通过 `normalizeContext({ messages: llmMessages })` 生成统一的 `llmContext`（在 `edfe6b2` 这版中，`systemPrompt` 与工具声明统一保存在 Transcript 的 `system` 消息里，下游 provider 通过 `getCurrentSystemPrompt` / `getCurrentTools` 从消息流中解析）；
4. **getApiKey 钩子**：每次调用前解析 API key（处理会过期的 token）；
5. **流式消费**：遍历响应流中的每个事件，按内容类型 emit 不同的事件——`start` 发 `message_start`，各类 delta 发 `message_update`，`done` / `error` 收尾；
6. 拿到最终完整的响应消息，写回上下文并返回。

```typescript
async function streamAssistantResponse(
    context: AgentContext,
    config: AgentLoopConfig,
    signal: AbortSignal | undefined,
    emit: AgentEventSink,
    streamFunction: StreamFn,
): Promise<AssistantMessage> {
    // Apply context transform if configured (AgentMessage[] → AgentMessage[])
    let messages = context.messages;
    if (config.transformContext) {
        messages = await config.transformContext(messages, signal); // [!code highlight]
    }

    // Convert to LLM-compatible messages (AgentMessage[] → Message[])
    const llmMessages = await config.convertToLlm(messages); // [!code highlight]
    const llmContext = normalizeContext({ messages: llmMessages }); // [!code highlight]

    // Resolve API key (important for expiring tokens)
    const resolvedApiKey =
        (config.getApiKey ? await config.getApiKey(config.model.provider) : undefined) || config.apiKey;

    const response = await streamFunction(config.model, llmContext, {
        ...config,
        apiKey: resolvedApiKey,
        signal,
    });

    let partialMessage: AssistantMessage | null = null;
    let addedPartial = false;

    for await (const event of response) {
        switch (event.type) {
            case "start":
                partialMessage = event.partial;
                context.messages.push(partialMessage); // [!code highlight]
                addedPartial = true;
                await emit({ type: "message_start", message: { ...partialMessage } });
                break;

            case "text_start":
            case "text_delta":
            case "text_end":
            case "thinking_start":
            case "thinking_delta":
            case "thinking_end":
            case "toolcall_start":
            case "toolcall_delta":
            case "toolcall_end":
                if (partialMessage) {
                    partialMessage = event.partial;
                    context.messages[context.messages.length - 1] = partialMessage; // [!code highlight]
                    await emit({
                        type: "message_update",
                        assistantMessageEvent: event,
                        message: { ...partialMessage },
                    });
                }
                break;

            case "done":
            case "error": {
                const finalMessage = await response.result();
                if (addedPartial) {
                    context.messages[context.messages.length - 1] = finalMessage; // [!code highlight]
                } else {
                    context.messages.push(finalMessage);
                }
                if (!addedPartial) {
                    await emit({ type: "message_start", message: { ...finalMessage } });
                }
                await emit({ type: "message_end", message: finalMessage });
                return finalMessage;
            }
        }
    }

    // 兜底：for await 正常退出但没收到 done/error（理论上不该发生），仍需收尾。
    const finalMessage = await response.result();
    if (addedPartial) {
        context.messages[context.messages.length - 1] = finalMessage;
    } else {
        context.messages.push(finalMessage);
        await emit({ type: "message_start", message: { ...finalMessage } });
    }
    await emit({ type: "message_end", message: finalMessage });
    return finalMessage;
}
```

流式消费这段值得细看。两套事件粒度不同：LLM 侧是细粒度的内容块事件（text / thinking / toolcall 各自的 start / delta / end），agent 侧需要的是粗粒度的消息事件（`message_start → message_update* → message_end`）。这里用一个 `partialMessage` 变量做“折叠”：每个 delta 都用 LLM 侧累积好的 partial 整体替换，同时**原地替换 `context.messages` 的最后一条**——这样对话历史里始终有一条“进行中”的 assistant 消息，UI 可以实时渲染流式输出；`done` 时再用完整的 finalMessage 替换它。

`addedPartial` 标志处理一个异常分支：如果 start 事件没来流就结束了，就没有 partial 可替换，此时 push finalMessage 并补发 `message_start`。

这里已经能看到“无状态”契约的真实边界：`streamAssistantResponse` 和 `runLoop` 会直接**原地 mutate 传入的 `context.messages`**（push、替换末尾元素）。虽然顶层 `runAgentLoop` 在入口处浅拷贝了一层数组外壳，但循环内部流转给各钩子（`prepareNextTurn` / `shouldStopAfterTurn` 等）的仍是这份可变数组，直接续跑或单独调用底层函数时也没有这层拷贝保护——所以外层 `Agent` 类在每次启动循环前仍要显式做快照浅拷贝。这个设计代价，后面单独一节展开。

### 4. 误操作怎么办？—— 三阶段工具防御管线与错误自纠闭环

> 📍 **源码定位**：[`packages/agent/src/agent-loop.ts#L518-L660: executeToolCalls`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent-loop.ts#L518-L660)

学术论文里的工具调用通常只是一行抽象的 `Env.step(action)`。但在真实的软件系统里，模型输出的 Action 存在格式残缺、字段越界甚至高危命令破坏风险。

#### 执行策略：保守的串行防御机制
当模型在一次响应中返回多个工具调用时，代码首先在 `executeToolCalls` 中决策执行模式：

```typescript
async function executeToolCalls(
    currentContext: AgentContext,
    assistantMessage: AssistantMessage,
    config: AgentLoopConfig,
    signal: AbortSignal | undefined,
    emit: AgentEventSink,
): Promise<ExecutedToolCallBatch> {
    const toolCalls = assistantMessage.content.filter((c) => c.type === "toolCall");
    const hasSequentialToolCall = toolCalls.some(
        (tc) => currentContext.tools?.find((t) => t.name === tc.name)?.executionMode === "sequential",
    );
    if (config.toolExecution === "sequential" || hasSequentialToolCall) {
        return executeToolCallsSequential(currentContext, assistantMessage, toolCalls, config, signal, emit);
    }
    return executeToolCallsParallel(currentContext, assistantMessage, toolCalls, config, signal, emit);
}
```

规则很直接：**只要批里有任意一个工具声明了 `executionMode === "sequential"`，或者全局配置 `toolExecution === "sequential"`，整批都顺序执行**；否则并发。

顺序执行适合有副作用依赖的工具（比如先写文件再读文件）。保守策略的代价是：10 个工具里 1 个要求 sequential，其余 9 个也被迫排队。但在代码工程场景下，模型经常在同一个 Turn 里先调用 `writeFile` 写入代码，再调用 `runTest` 执行测试。如果并发执行，测试工具极大概率读到未写完的脏文件。这种保守的串行策略虽然牺牲了并发速度，却彻底规避了真实文件系统的竞态冲突。

#### 三阶段管线：prepare → execute → finalize
针对每一个具体的工具调用，pi 建立了一条严密的防御纵深管线：

```
[AgentToolCall]
      ↓
1. prepareToolCall   (存在性检查、参数校验、beforeToolCall 权限拦截)
      ↓
2. executeToolCall   (沙箱运行、流式捕获输出、异常安全兜底)
      ↓
3. finalizeToolCall  (afterToolCall 结果重写、记录执行耗时)
      ↓
[ToolResultMessage]
```

拆开看每个阶段的职责：

* **prepare（`prepareToolCall`）** —— 执行前的四道防御关卡，任何一道不过就返回 `immediate` 错误结果，根本不进 execute：
  1. 工具没找到 → `Tool xxx not found`；
  2. 参数预处理（工具可选的 `prepareArguments` 钩子，做默认值填充、类型转换）+ 参数校验，失败即报错；
  3. `beforeToolCall` 钩子 —— 外部拦截点，返回 `{ block: true, reason }` 可以直接**拦下这次调用**（比如权限不足、命中敏感操作黑名单）；
  4. abort 检查：`beforeToolCall` 是 await 的，执行期间可能被用户打断，所以前后各查一次 `signal`。
* **execute（`executePreparedToolCall`）** —— 真正调用 `tool.execute(id, args, signal, onPartialResult)`。`onPartialResult` 回调把工具的流式中间结果转成 `tool_execution_update` 事件；成功返回结果，抛错转成错误结果，`isError` 标记在结果外层。
* **finalize（`finalizeExecutedToolCall`）** —— 执行后的拦截点：`afterToolCall` 钩子可以修改结果（content、details、usage、terminate、isError）。注意它是 `??` 合并，只能覆盖字段不能清空；钩子抛错会用错误结果替换真实结果 —— **钩子有最终决定权**，工具执行成功但钩子失败时，LLM 看到的是钩子的错误。

最后 `shouldTerminateToolBatch` 判断是否终止整个 agent 循环：只有**本批每个工具的 `result.terminate` 都是 true** 才终止。这是给“退出”这类工具用的。选“全部”而非“任一”的工程逻辑在于：并行执行的一批工具各自产生了模型尚未消费的新观测（Observation），单独放行某个终止工具就停机，会把这些观测白白丢掉、打断 ReAct 自纠闭环——宁可再转一圈，让模型看完所有结果后自己决定收工。

#### 核心认知：工具报错为什么不崩溃？—— 转化为 Observation 的自纠错闭环
在普通程序中，底层工具报错往往意味着抛出异常或终止流程。**但在 Agent Loop 里，可预期的工具报错不是系统故障，而是环境返回的一条真实观测（Observation）。**

看 pi 在管线内部的处理逻辑：即使工具抛出运行时错误（如文件找不到、命令返回退出码 1）：
1. 循环不抛错退出，而是通过 `createErrorToolResult(error.message)` 将其包装为标准的 `ToolResultMessage`，打上 `isError: true` 标记；
2. 将错误结果照常 push 进 `currentContext.messages`；
3. 当前 Turn 正常闭合，进入下一轮 LLM 调用。

**这就是 ReAct 架构能够自我纠错的机制所在**：
大模型在下一轮收到的上下文末尾，能直接看到 `[ToolResult] Error: file 'src/app.ts' not found`，进而调整策略——比如先调用 `find` 定位实际路径再读取。只要错误被结构化地送回上下文，失败本身就成了下一轮决策的输入，而不是流程的终点。

### 5. 上下文爆炸怎么办？—— 内核留口子，外层做减法

> 📍 **源码定位**：[`packages/coding-agent/src/core/compaction/compaction.ts`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/coding-agent/src/core/compaction/compaction.ts) · [Compaction 文档](https://github.com/earendil-works/pi/blob/edfe6b2/packages/coding-agent/docs/compaction.md)

前文“四个现实瓶颈”一节提到的第二个问题——上下文膨胀与 Lost in the Middle——在 pi 里有个容易误解的地方：**`agent-loop` 内核自己不做任何压缩**。`agent.ts` 的注释写得很直白：默认实现不压缩，长对话会直接撑爆窗口，压缩责任完全甩给 `transformContext`。内核只保证一件事：每次调模型前把消息过一遍 `transformContext` 钩子（上一节 `streamAssistantResponse` 的第 1 步），再 `convertToLlm` 瘦身。钩子给不给、怎么给，是外层的事。

真正压住膨胀的，是三层不同位置的设计：

| 层 | 位置 | 做法 | 对付什么 |
| :--- | :--- | :--- | :--- |
| 源头 | 工具执行层 | 输出截断到 2000 行 / 50KB，全量写临时文件，上下文只留路径 | 单条观测撑爆窗口 |
| 请求边界 | `normalizeContext` + `pi-ai` Provider | 内部以首部 `system` 消息统一保存，发请求时由 `getCurrentSystemPrompt` 提取为模型顶层系统指令 | 压缩后仍保住核心目标与约束 |
| 会话层 | `agent-session.ts` | 超阈值后摘要旧消息、保留近期切片 | 跨轮累积膨胀 |

中间那一行值得单独说：虽然 `edfe6b2` 在内部 Transcript 中将 `systemPrompt` 统一存在 `messages[0]`（保证序列化时的单一事实来源，详见 [01.2](/posts/pi-agent-session-architecture/)），但在穿过 `normalizeContext` 进入各厂商 Provider 时，底层会通过 `getCurrentSystemPrompt` 将其稳定提取为各模型 API 的顶层系统指令；同时会话压缩只会裁剪和摘要历史对话，从不动系统提示词。这意味着无论对话压过多少轮，任务约束始终留在模型最显眼的位置，不会沉进“中间”。

会话层的阈值是 `contextTokens > contextWindow - reserveTokens`（默认保留 16384），切点从新往旧回退、累积到 `keepRecentTokens`（默认 20k）为止，且只落在用户/助手消息边界上，绝不从 `toolResult` 中间下刀，避免把工具调用和结果拆散。旧消息不是删掉，而是由模型生成一份结构化摘要（Goal / Constraints / Progress / Next Steps / Critical Context），连同保留边界写进 `CompactionEntry`，重建上下文时“摘要 + 近期”一起给模型。

这套机制的边界也要说清楚：摘要本身要花一次模型调用，而且会丢细节；反复压缩后，早期的文件路径、失败尝试可能一路流失。所以“没超窗口”不等于“模型还记得”。真正关键且易丢的约束，放项目文档或持久化配置里，比指望聊天摘要更可靠。会话层的完整拆解，见 [02.1 拆解 pi 的上下文管理](/posts/pi-context-management/)。

---

## 架构反思与“无状态”的设计代价

pi 的设计非常克制：把状态尽量推到函数参数和外部钩子之外，换来的是**可测试性、可组合性，以及轻量单机运行时的透明度**。

但这种“无状态契约”在工程上同样有明确边界与代价：

### 1. 源码层面的工程妥协

* **“不持状态”不等于“数据不可变”（In-place Mutation）**：  
  `streamAssistantResponse` 直接 `push` 并原地替换 `context.messages` 数组末尾，`runLoop` 里也是直接原地 push 工具结果。顶层 `runAgentLoop` 虽然先做了一层数组浅拷贝，但循环内部传给各钩子（`prepareNextTurn` / `shouldStopAfterTurn` 等）的仍是同一份可变数组，续跑路径或直接调底层函数时也依赖调用方自行做快照隔离——“无状态”在这里指内核不持有跨调用的实例字段，而不是不可变数据结构（Immutability）。
* **串行 `await emit(event)` 的背压约束**：  
  内核中每一次事件广播都会 `await emit(event)`，确保事件严格有序；这也意味着如果外层监听器执行重 I/O，会直接阻塞循环推进（关于宿主侧 barrier 语义与异步解耦，详见 [01.3 事件体系](/posts/pi-agent-streaming-and-interaction/)）。
* **Fire-and-forget 的潜在悬挂**：  
  在顶层入口 `agentLoop` 中，执行函数是 `void runAgentLoop(...)` 异步启动的。如果中间发生未捕获的严重运行时异常，错误可能会被底层直接抛给全局未捕获事件，事件流未能正常发送 `agent_end`，导致消费端永久挂起。
* **参数校验吞掉原始堆栈**：  
  `prepareToolCall` 里在校验工具参数时，若 `validateToolArguments` 抛错，代码只保留了 `error.message` 文本，原始的调用堆栈丢失，在复杂长任务调试排查时定位较为费劲。

---

### 2. 走向工业级 Runtime 的演进思考

如果目标是生产级、多租户或长时运行的 Agent 基础设施，pi 的单机极简循环是一个很干净的起点，但还需要往四个方向继续演进：

1. **从 In-place Mutation 演进为不可变 State Reducer**：  
   在需要支持**多分支推演（Tree-of-Thoughts / MCTS）**或**错误回滚重试（Rollback & Retry）**的高阶场景下，循环内部不应突变共享引用，而应采用 Reducer 范式：每轮输入不可变的 $State_t$，输出 $State_{t+1}$ 与状态差量（Delta）。
2. **从被动轮询演进为抢占式调度（Preemptive Steering）**：  
   pi 的干预消息是在每轮 Turn 结束后被动拉取的。在真实生产中，若模型在流式输出第 2 秒就已经发生严重幻觉或执行死循环命令，系统需要具备“立即向模型注入打断信号，并强制转向”的抢占式控制能力。
3. **从单机内存运转演进为持久执行（Durable Execution）**：  
   pi 的崩溃恢复依赖外部传入 context。但若后台 Worker 在执行耗时工具中途断电或 OOM，未落盘的内存状态便会彻底丢失。工业级系统需要在每次 LLM 响应后、工具执行前后记录严格的 **预写日志（WAL）与 Checkpoint**，实现毫秒级的断点无损重放（Replay & Resume）。
4. **工具调用的并发控制与幂等代理（Idempotency）**：  
   在并行工具执行时，需要引入信号量（Semaphore）限制并发上限，并在调度层记录每个 `tool_call_id` 的幂等缓存，防范网络重试带来的“重复扣款、重复创建外部资源”等不可逆破坏。

---

## 结语

回到最初的问题：**为什么我们要给大模型写一个循环？**

从学术界的 ReAct 范式，到工程界不到千行的 TypeScript 源码，Agent Loop 的本质就是**用确定性的状态机，去约束非确定性的大模型**：
* 用双层 `while` 锚定单轮推进与追加任务的节奏；
* 用三阶段工具防御管线兜住真实环境的不可逆副作用；
* 用事件折叠拆掉漫长等待的黑盒；
* 把可预期的工具报错转成下一轮推理的真实观测。

看清无状态内核 `agent-loop` 之后，下一篇我们继续往上走一层——拆解有状态的 **`Agent` 会话外壳（`packages/agent/src/agent.ts`）**，看它是如何用上下文快照隔离原地突变、用双队列承接用户中途插话的。

> 下一篇：[Agent Infra 01.2｜拆解 pi 的 Agent 外壳：多轮会话管理与快照隔离](/posts/pi-agent-session-architecture/)

> 延伸阅读：[Agent Infra 01.3｜拆解 pi 的事件体系：如何把执行过程流式呈现给用户](/posts/pi-agent-streaming-and-interaction/) · [Agent Infra 02.1｜拆解 pi 的上下文管理：长会话估算、压缩与重建](/posts/pi-context-management/)

---

## References

- [earendil-works/pi 官方开源仓库](https://github.com/earendil-works/pi)
- Yao, S., et al. (2022). *ReAct: Synergizing Reasoning and Acting in Language Models*. ICLR 2023.
- [Building effective agents - Anthropic](https://www.anthropic.com/engineering/building-effective-agents)
- [Patterns for agents and basic workflows - Claude Cookbook](https://platform.claude.com/cookbook/patterns-agents-basic-workflows)
