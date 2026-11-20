---
author: komo
pubDatetime: 2026-08-25 11:19:06
modDatetime: 2026-11-19 19:20:56
title: 从 ReAct 理论到工程落地：拆解 pi 的 agent-loop
featured: false
draft: false
tags:
  - agent-engineer
description: 从学术界的 ReAct 范式到工业界的代码落地：探讨 Agent 循环如何解决大模型单次调用的局限、理论在现实中遭遇的收敛与副作用难题，并深度拆解 pi 的无状态内核、流式事件折叠与三阶段工具防御管线。
---

## Table of contents

## 写在前面：从单次对话到自主智能体的鸿沟
在很多人的直觉里，让大模型帮我们写代码、做运维，似乎只要写一段精心设计的 Prompt，调用一次 `client.chat.completions.create()` 就够了。

但只要你真正做过复杂任务（比如让模型自主定位并修复一个大型项目的 Bug），就会很快撞上一堵墙：**模型一次性给出的代码往往跑不通，缺少文件读写权限，无法验证执行结果，面对报错更无法自我调整。** 最终，人类依然要充当那个不知疲倦的“搬运工”——把报错复制回输入框，让模型再猜一次。

从普通的“对话模型（Chatbot）”跨越到自主执行的“智能体（Agent）”，分水岭从来不在于底层模型有多大，而在于**是否存在一个能够驱动模型“持续运转、感知环境、自主纠偏”的控制内核 —— Agent Loop**。

学术界最早在 ReAct 等论文中，将这种能力形式化为“思考（Reasoning）与行动（Acting）”的交替循环。然而，论文里的数学模型往往建立在理想世界的假设之上；当我们在工业界写下一行行 TypeScript 或 Python 代码时，面对的却是网络抖动、工具超时、上下文爆炸和破坏性副作用。

开源项目 [pi-agent](https://github.com/earendil-works/pi)（以下简称 pi，本文源码解析锁定于提交快照 [`edfe6b2`](https://github.com/earendil-works/pi/tree/edfe6b2ef32283d31efc9e26db86fe48be19d3b2)）凭借其干净、极简的无状态架构引起了广泛关注。本文将以此为切入点，完成一次**从学术理论到工程落地的全景穿透**：

1. 学术界为了解决单次调用局限，究竟提出了怎样的循环理论原型？
2. 这些学术假设在真实工程落地时，引入了哪些致命的新难题？
3. 工业界的代码（以 pi 为例）是如何将抽象公式转化为兼顾流式、防御与干预的高可用 Loop 的？

## 理论原点：从单次调用到 ReAct

### 1. 单次调用的本质局限：缺乏「接地能力（Grounding）」

在学术视角下，标准的自回归语言模型（Autoregressive LLM）本质上是一个**静态条件概率生成器**：它就像发出一枚**没有制导系统的炮弹**——所有推理全凭初始的一小段 Prompt 和固化的模型权重。一旦发射，弹道便无法更改。这种模式面对现实任务时，暴露出三大先天缺陷：

- **缺乏环境接地（Grounding）**：模型不知道当前目录到底有哪些文件，不知道当前系统的 Node.js 版本，更不知道上一个测试用例的真实执行输出。它的知识停留在训练截止点，无法感知动态环境。
- **推理与行动脱节**：单次调用要求模型在“一次性前向传播”中，既规划好全局步骤，又凭空盲猜出所有工具的正确执行结果。一旦其中某一步不符合现实，后续所有推演全盘崩溃。
- **不可自纠（No Self-Correction）**：人类在解决问题时，靠的是“做一步、看一眼、错了解释重来”的试错循环；而单次生成的模型就像闭着眼睛开车的司机，一旦偏离路线，就只能一路滑向幻觉深渊。

### 2. 学术界的破局：ReAct 范式（Yao et al., ICLR 2023）

为了打破这一僵局，普林斯顿与 Google 团队提出了著名的 **ReAct（Reasoning and Acting）** 范式。

ReAct 的核心洞察在于：**人类的认知过程，是“内在思考（Reasoning）”与“外在行动（Acting）”的高频交织。**

- **思考（Thought）** 帮助模型维护当前目标、跟踪进度、动态分解长任务，并决定下一步采取什么行动；
- **行动（Action）** 允许模型主动跳出自身权重的黑盒，通过调用外部环境（搜索引擎、文件系统、API）获取实时的客观事实；
- **观察（Observation）** 则是环境对行动的真实反馈，它作为全新的动态上下文，反哺给模型的下一次思考。

学术界将这一过程形式化为自然语言状态空间中的闭环推进。在时间步 $t$：

1. **生成思考与行动（Thought & Action）**：  
   模型基于当前历史上下文，生成语言思考并决定调用哪个工具：  
   `[Thought, Action] = LLM(Context)`  
   其中 Thought 负责维护当前目标与进度，Action 是向外部环境派发的具体工具调用，Context 是截止到当前的历史交互轨迹。

2. **环境反馈（Observation）**：  
   外部环境（终端、文件系统、API）执行工具，并捕获真实世界的客观输出：  
   `Observation = Environment.execute(Action)`

3. **状态转移与轨迹累加（State Update）**：  
   把本轮的思考、行动与观测结果完整追加回历史，构成下一轮的全新输入：  
   `Next_Context = Context + [Thought, Action, Observation]`

这个 `Thought → Action → Observation` 的闭环，就是 **Agent Loop（智能体循环）的理论原点**。模型不再需要在一轮对话里“算尽一切”，而是通过不断地观察环境反馈，走一步看一步，在试错中自我修正直至任务收敛。

---

## 现实困境：学术模型的四大硬伤

ReAct 论文在 HotpotQA（问答）和 ALFWorld（文字游戏）等受控学术基准上取得了惊艳的效果。在这些理想环境里，工具的返回是确定性的、上下文长度是足够的、环境是可以随时 `reset()` 重置的。

然而，当我们试图把这个学术循环搬进真实的软件工程场景（比如让 Agent 在你的本地代码库里读写文件、运行终端命令）时，理想的数学模型立刻遭遇了现实世界的**四大工程挑战**：

### 1. 缺乏收敛：死循环与失控

在传统强化学习中，智能体在连续或离散的数值空间通过梯度下降寻求最优策略；但在自然语言空间中，**Agent 缺乏数学意义上的收敛保证**。

在实际执行中，模型极易陷入两种典型的死循环：
* **重复无意义行动（Repeated Actions）**：比如模型调用 `search_file("config.json")` 未找到结果，下一轮思考后，依然生成一模一样的调用；或者在两个错误的假设之间来回反复横跳。
* **自言自语死锁（Conversational Deadlock）**：模型认为自己已经完成了任务，但由于缺少明确的退出信号，或者外部环境反馈了微小的格式告警，模型开始在“反思 → 总结 → 再次反思”中空转，无法主动停机。

学术界可以用人工设定的最大步数（Max Steps）直接斩断评估，但工业级工程必须在代码里设计极其严密的**收敛控制机制与退出分支**。

### 2. 状态膨胀与中途迷失

ReAct 的状态转移公式是纯累加的：$h_{t+1} = h_t \circ (c_t, a_t, o_t)$。每一次行动、每一条环境输出，都会被原封不动地追加进历史记录中。

然而在现实场景中：
* 一个 `cat large_file.ts` 或 `git diff` 命令，可能会一口气返回几千行文本。
* 仅仅跑过三五个轮次，上下文窗口就会迅速飙升到数万甚至数十万 Token。

这不仅会带来**高昂的 API 调用费用和漫长的首字延迟**，更致命的是学术界已被证实的 **“Lost in the Middle（中途迷失）”现象** —— 随着上下文急剧变长，模型对上下文深处的系统提示词（System Prompt）和初始目标的遵从度急剧下降，开始遗忘最初要干什么，甚至对近期的指令产生幻觉。

### 3. 真实世界的不可逆副作用

学术测试集无论跑崩多少次，只需一条 `env.reset()` 就能复原。但真实的操作系统和网络环境是**带有强烈状态和不可逆副作用的**：

* 如果模型生成了一个存在逻辑漏洞的参数 `rm -rf ./dist`，甚至误操作删除了核心源文件；
* 如果模型在调用 API 时触发了重复扣款、发出了真实的邮件；

在真实的工程中，**绝不能把模型当成完全可信的执行器**。模型给出的 Action，往往存在格式残缺、字段越界甚至恶意注入风险。这就要求 Agent Loop 在执行任何工具前，必须有一道极其严格的**前置防御与拦截管线**，绝不能像学术论文那样无脑 `Env.step(action)`。

### 4. 交互黑盒与无法干预

学术论文关注的是离线评测集上的“最终成功率（Pass@1）”，循环一旦启动，就是一个全封闭的黑盒，直到跑完或者超步数停机。

但在真实的开发者使用体验中：
* 复杂的代码重构可能需要 Agent 持续运行两三分钟。如果这期间界面完全静止、没有任何回显，用户会误以为程序卡死。
* 更严重的是**无法干预（No Human-in-the-Loop）**：如果用户在屏幕上看到模型正在往一个严重错误的文件路径里写代码，或者正在执行一个耗时的死循环命令，用户必须拥有**即时打断（Cancellation）**以及**半路插话纠偏（Steering）**的控制权。

---

## 工程落地：pi 的 agent-loop 内核实现

面对前文提到的四大现实挑战（死循环、上下文爆炸、不可逆副作用、交互黑盒），开源项目 pi 给出了一个极度克制、优雅且工程度极高的解答：**将整个复杂的 Agent 执行逻辑，收敛为一个无状态的纯函数内核 —— `agent-loop`。**

在深入双层循环的代码前，我们先建立一张“理论到代码”的概念映射表，这是理解后续所有代码的钥匙：

### 1. 理论到代码的概念映射（Rosetta Stone）

学术论文中的抽象符号，在 pi 的 TypeScript 代码中有着严谨的类型对应：

| 学术概念（ReAct） | pi 中的 TypeScript 类型 / 变量 | 工程职责与实现 |
| :--- | :--- | :--- |
| **思考（Thought）** | `AssistantMessage`（含 reasoning 块） | 模型的思维链输出，用于规划和任务分解 |
| **行动（Action）** | `AgentToolCall` | 模型输出的工具调用意图（名称、ID、JSON 参数） |
| **观察（Observation）**| `ToolResultMessage` | 宿主环境执行工具后的客观输出与状态码 |
| **交互轨迹（Trajectory）**| `currentContext.messages` | 随着轮次推进不断累加的历史消息数组 |
| **环境策略（Policy）** | `streamFn` + `config.model` | 外部注入的流式推理函数与大模型配置 |
| **停机判定（Terminate）**| `shouldStopAfterTurn` / `terminate` 标记 | 判断任务是继续进入下一轮还是收敛退出 |

---

### 2. 核心契约：五样输入、一个事件流

> 📍 **源码定位**：[`packages/agent/src/agent-loop.ts#L47-L70`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent-loop.ts#L47-L70)

pi 的 `agent-loop` 是作为一个高阶函数实现的。它的函数签名体现了极致的**控制反转**思想：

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
- **上下文 context**：与大模型对话的历史（系统提示词、注册的工具列表、历史消息数组）；
- **运行配置 config**：一组**外部钩子函数（Hooks）**——上下文转换、拦截器、中断队列拉取等。循环内部需要向外部决策的事情，全部通过钩子向外询问；
- **中断信号 signal**：标准的 Web API `AbortSignal`，用于用户在命令行按 ESC 或前端点击取消时，立即向下打断；
- **流式函数 streamFn**：向 LLM 发起流式请求的具体实现。

它的输出不是一个简单的 `Promise`，而是一个**事件流（`EventStream`）**：
调用方拿到事件流后异步迭代、渲染 UI，不必 await 整个循环结束。在循环运行期间，无论是 LLM 流式输出了一个 Token，还是工具开始执行、执行完毕，都会立即 `emit` 出对应的事件，**彻底打破了学术模型的黑盒等待**。

---

### 3. 厘清：循环中穿插的三套消息容器

在阅读后续代码时，很多初学者极易混淆代码中同时存在的三个关于“消息”的变量，必须先厘清它们的职责边界：

| 消息容器 | 代码中的体现 | 核心职责 | 会不会发送给 LLM？ |
| :--- | :--- | :--- | :--- |
| **模型上下文** | `currentContext.messages` | **Agent 的短期记忆**。包含历史对话、当前轮工具调用及工具返回的结果。 | **是**（经转换后全量或增量喂给模型） |
| **本次产出账本** | `newMessages` | **本次 Loop 的纯产出**。Harness 内部的账本，仅记录本次循环期间新增的消息，作为函数最终的返回值。 | **否**（内部记账与外部持久化使用） |
| **实时事件流** | `emit(event)` | **外部观察者管道**。抛给 UI 渲染的事件流（包括打字的 partial 增量片段），循环结束后即可销毁。 | **否**（仅向外单向广播） |

---

### 4. 对称入口：为什么还需要 `agentLoopContinue`？

> 📍 **源码定位**：[`packages/agent/src/agent-loop.ts#L80-L109`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent-loop.ts#L80-L109)

除了 `agentLoop`，pi 还导出了一个对称的入口函数 `agentLoopContinue`，用于 **从断点继续执行（Retry / Resume）**：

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

两个入口对照着看，"无状态"就非常具体了：**新对话从 prompt 开始，断点续跑从 context 重启，底层复用同一套核心循环。**

---

### 5. 调度执行中枢：runAgentLoop

> 📍 **源码定位**：[`packages/agent/src/agent-loop.ts#L111-L135`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent-loop.ts#L111-L135)

实际承载任务调度的是 `runAgentLoop` 函数。它负责在进入核心循环前，做好上下文初始化与启动事件的广播：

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

这里做了一件关键动作：把 prompt 追加进上下文（注意是浅拷贝出新数组，避免直接污染外部传入的 context 对象引用），然后发送 `agent_start` / `turn_start` 以及每条 prompt 的 `message_start` / `message_end` 事件，最后正式交接给核心循环 `runLoop`。

---

### 6. 循环骨架：双层 while 的精密分工

> 📍 **源码定位**：[`packages/agent/src/agent-loop.ts#L172-L330`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent-loop.ts#L172-L330)

先建立一个核心工程概念：**一个 Turn 就是一次 LLM 调用**。整个循环的全部逻辑，本质上就是在决定“还要不要、以及能不能发起下一个 Turn”。

`runLoop` 内部由两层精密嵌套的 `while` 循环构成：
- **内层循环（Inner Loop）**：负责单个连续任务的自洽推进——处理当前轮的模型推理、执行本轮产生的一批工具调用，以及拉取中途插入的干预消息（Steering Messages）；
- **外层循环（Outer Loop）**：负责跨阶段任务的生命周期衔接——当内层循环认为“当前任务已经全部做完准备停机”时，外层向外部询问是否有排队追加的新任务（Follow-up Messages）。

```typescript
// Outer loop: 当 Agent 即将停止时，检查是否有队列中追加的 follow-up 任务
while (true) {
    let hasMoreToolCalls = true;

    // Inner loop: 消费工具调用与 steering 消息
    while (hasMoreToolCalls || pendingMessages.length > 0) {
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
        if (message.stopReason === "error" || message.stopReason === "aborted") {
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
                message.stopReason === "length"
                    ? await failToolCallsFromTruncatedMessage(toolCalls, emit)
                    : await executeToolCalls(currentContext, message, config, signal, emit);
            toolResults.push(...executedToolBatch.messages);
            hasMoreToolCalls = !executedToolBatch.terminate;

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
        const nextTurnSnapshot = await config.prepareNextTurn?.(nextTurnContext);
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
            await config.shouldStopAfterTurn?.({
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
        pendingMessages = (await config.getSteeringMessages?.()) || [];
    }

    // Agent 本应就此停机，检查是否有排队的追加任务
    const followUpMessages = (await config.getFollowUpMessages?.()) || [];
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

### 7. 循环何时终止？—— 四大退出路径的精确判定

前面我们在第二篇章提到，学术模型最致命的缺陷之一就是**缺乏数学收敛保证，极易死循环**。在 pi 的这套双层 while 中，它究竟设计了怎样的收敛控制与停机分支？

梳理整段循环逻辑，可以清晰提炼出 **四大停机分支**：

#### 路径 A：自然收敛退出（任务圆满完成）
* **判定条件**：模型在思考后认为目标已达成，输出纯文本总结，响应中不包含任何 `toolCall`。
* **执行流转**：`toolCalls.length === 0` $\rightarrow$ `hasMoreToolCalls = false` $\rightarrow$ 此时若无中途插话（`pendingMessages.length === 0`），内层循环自然退出；随后外层拉取 `getFollowUpMessages()` 发现没有追加任务，命中末尾的 `break`，整个循环圆满退出。

#### 路径 B：特定工具显式终结（主动自决退出）
* **判定条件**：模型调用了带有任务终结语义的工具（比如声明了 `terminate: true` 的退出指令）。
* **执行流转**：`shouldTerminateToolBatch` 返回 true，使得 `hasMoreToolCalls = !executedToolBatch.terminate` 变为 `false`，内层循环收工退出。

#### 路径 C：策略规则熔断（外部安全阀）
* **判定条件**：外部注入的钩子 `shouldStopAfterTurn` 返回了 `true`。
* **工程场景**：这是防范模型“自言自语死锁”和“Token 费用失控”的最强安全屏障。外部 Harness 可以统计当前累计的 Turn 轮数（例如到达 30 轮上限）或者统计累计消耗的 Token 预算，一旦超标直接勒马停机。

#### 路径 D：不可恢复异常与打断（紧急刹车）
* **判定条件**：`message.stopReason === "error" || message.stopReason === "aborted"`。
* **工程场景**：用户按下 ESC 触发了 `AbortSignal`（底层 fetch 的 TCP 连接被立即掐断，模型客户端捕获后将已有文本封包并打上 `stopReason: "aborted"` 标记），或者底层 API 鉴权彻底失效。循环不执行任何未决的工具，直接发送 `turn_end` 和 `agent_end` 释放资源，安全退出。

### 8. LLM 调用边界与流式状态折叠

> 📍 **源码定位**：[`packages/agent/src/agent-loop.ts#L390-L479: streamAssistantResponse`](https://github.com/earendil-works/pi/blob/edfe6b2/packages/agent/src/agent-loop.ts#L390-L479)

学术界论文从不关心响应延迟，但在真实工程中，如果让用户面对黑盒等待几分钟，产品几乎不可用。`streamAssistantResponse` 负责解决两大核心问题：
1. 向大模型发起流式请求，并将 AgentMessage 转换为大模型识别的统一格式；
2. **事件折叠（Event Folding）**：将 LLM 底层的细粒度 Token 流，平滑转换为 UI 前端能实时消费的粗粒度消息事件。

进入函数后按顺序做六步：

1. **transformContext 钩子**：允许对消息列表做转换（如压缩、重写），返回新的消息列表；
2. **convertToLlm**：把 AgentMessage 转成 pi-ai 层面的 LLM 兼容消息；
3. **组装完整的 LLM context**：系统提示词、消息列表、工具；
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
        messages = await config.transformContext(messages, signal);
    }

    // Convert to LLM-compatible messages (AgentMessage[] → Message[])
    const llmMessages = await config.convertToLlm(messages);

    // Build LLM context
    const llmContext: Context = {
        systemPrompt: context.systemPrompt,
        messages: llmMessages,
        tools: context.tools,
    };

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
                context.messages.push(partialMessage);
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
                    context.messages[context.messages.length - 1] = partialMessage;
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
                    context.messages[context.messages.length - 1] = finalMessage;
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

流式消费这段值得细看。两套事件粒度不同：LLM 侧是细粒度的内容块事件（text / thinking / toolcall 各自的 start / delta / end），agent 侧需要的是粗粒度的消息事件（`message_start → message_update* → message_end`）。这里用一个 `partialMessage` 变量做"折叠"：每个 delta 都用 LLM 侧累积好的 partial 整体替换，同时**原地替换 `context.messages` 的最后一条**——这样对话历史里始终有一条"进行中"的 assistant 消息，UI 可以实时渲染流式输出；`done` 时再用完整的 finalMessage 替换它。

`addedPartial` 标志处理一个异常分支：如果 start 事件没来流就结束了，就没有 partial 可替换，此时 push finalMessage 并补发 `message_start`。

这里已经能看到"无状态"契约的第一道裂缝：`context.messages` 是被**直接 mutate** 的（push、原地替换）。所谓无状态，是"不持有跨调用的状态"，而不是"不改传入的参数"——调用方必须自己做隔离（pi 的 Agent 类用快照浅拷贝来隔离）。这个设计代价，后面单独一节说。

### 9. 三阶段工具防御管线与错误自纠闭环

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
  1. 工具没找到 $\rightarrow$ `Tool xxx not found`；
  2. 参数预处理（工具可选的 `prepareArguments` 钩子，做默认值填充、类型转换）+ 参数校验，失败即报错；
  3. `beforeToolCall` 钩子 —— 外部拦截点，返回 `{ block: true, reason }` 可以直接**拦下这次调用**（比如权限不足、命中敏感操作黑名单）；
  4. abort 检查：`beforeToolCall` 是 await 的，执行期间可能被用户打断，所以前后各查一次 `signal`。
* **execute（`executePreparedToolCall`）** —— 真正调用 `tool.execute(id, args, signal, onPartialResult)`。`onPartialResult` 回调把工具的流式中间结果转成 `tool_execution_update` 事件；成功返回结果，抛错转成错误结果，`isError` 标记在结果外层。
* **finalize（`finalizeExecutedToolCall`）** —— 执行后的拦截点：`afterToolCall` 钩子可以修改结果（content、details、usage、terminate、isError）。注意它是 `??` 合并，只能覆盖字段不能清空；钩子抛错会用错误结果替换真实结果 —— **钩子有最终决定权**，工具执行成功但钩子失败时，LLM 看到的是钩子的错误。

最后 `shouldTerminateToolBatch` 判断是否终止整个 agent 循环：只有**本批每个工具的 `result.terminate` 都是 true** 才终止。这是给"退出"这类工具用的，而且刻意选"全部"而非"任一"，避免一个终止工具被其他工具"否决"的语义混乱。

#### 核心认知：工具报错为什么不崩溃？—— 转化为 Observation 的自纠错闭环
在普通程序中，底层工具报错往往会导致抛出异常或流程中断。**但在 Agent Loop 中，工具报错不仅不是异常，反而是环境给予 Agent 最宝贵的真实观测（Observation）！**

看 pi 在管线内部的处理逻辑：即使工具抛出运行时错误（如文件找不到、命令返回退出码 1）：
1. 循环绝不抛错退出，而是通过 `createErrorToolResult(error.message)` 将其包装为标准的 `ToolResultMessage`，打上 `isError: true` 标记；
2. 将错误结果依然 push 进 `currentContext.messages`；
3. 当前 Turn 顺利闭合，进入下一轮 LLM 调用！

**这就是 ReAct 架构能够“自我纠错（Self-Correction）”的终极秘密**：
大模型在下一轮收到的上下文末尾，清晰地记录着：`[ToolResult] Error: file 'src/app.ts' not found`。模型在阅读了自己的错误后，会自动反思并调整策略：“*刚才写错路径了，我应该先调用 find 命令定位实际的文件位置*”。错误不再是系统的终点，而是驱使智能体自愈并最终收敛的推进剂！

---

## 第四篇章：架构反思与“无状态”的设计代价

pi 的设计哲学是极度克制的：把状态都推到函数参数和外部钩子之外，换来的是**极高的可测试性、可组合性，以及轻量单机运行时的透明度**。

但天下没有免费的午餐，这种“无状态契约”在工程落地中也必然伴随着妥协与代价：

### 1. 源码层面的工程妥协

* **“伪无状态”与参数突变（In-place Mutation）**：  
  `streamAssistantResponse` 直接 `push` 并原地替换 `context.messages` 数组末尾，`runLoop` 里也是直接原地 push 工具结果。“无状态”在 pi 里指的是“内核不持有跨调用的全局状态”，而不是函数式编程中的“不可变数据（Immutability）”。调用方必须自行用快照克隆（如浅拷贝）来做状态隔离，否则外部的数据源会被直接污染。
* **串行 await 广播的级联阻塞**：  
  每一个事件都通过 `await emit(event)` 广播。如果有某个外部监听器（如慢速日志或未缓冲的前端 WebSocket）执行缓慢，会直接阻塞内部循环的主流程；若监听器抛错中断，已入栈的消息无法自动回滚。
* **Fire-and-forget 的潜在悬挂**：  
  在顶层入口 `agentLoop` 中，执行函数是 `void runAgentLoop(...)` 异步启动的。如果中间发生未捕获的严重运行时异常，错误可能会被底层直接抛给全局未捕获事件，事件流未能正常发送 `agent_end`，导致消费端永久挂起。
* **参数校验吞掉原始堆栈**：  
  `prepareToolCall` 里在校验工具参数时，若 `validateToolArguments` 抛错，代码只保留了 `error.message` 文本，原始的调用堆栈丢失，在复杂长任务调试排查时定位较为费劲。

---

### 2. 走向工业级 Runtime 的演进思考

如果以构建生产级、企业级的 Agent 基础设施为目标，pi 的这套单机极简循环为我们展示了一个干净优雅的起点，同时也为我们指明了系统级进化的方向：

1. **从 In-place Mutation 演进为不可变 State Reducer**：  
   在需要支持**多分支推演（Tree-of-Thoughts / MCTS）**或**错误回滚重试（Rollback & Retry）**的高阶场景下，循环内部不应突变外部引用，而应采用 Reducer 范式：每轮输入不可变的 `State_t`，输出 `State_{t+1}` 与状态差量（Delta）。
2. **从被动轮询演进为抢占式调度（Preemptive Steering）**：  
   pi 的干预消息是在每轮 Turn 结束后被动拉取的。在真实生产中，若模型在流式输出第 2 秒就已经发生严重幻觉或执行死循环命令，系统需要具备“立即向模型注入打断信号，并强制转向”的抢占式控制能力。
3. **从单机内存运转演进为持久执行（Durable Execution）**：  
   pi 的崩溃恢复依赖外部传入 context。但若后台 Worker 在执行耗时工具中途断电或 OOM，未落盘的内存状态便会彻底丢失。工业级系统需要在每次 LLM 响应后、工具执行前后记录严格的 **预写日志（WAL）与 Checkpoint**，实现毫秒级的断点无损重放（Replay & Resume）。
4. **工具调用的并发控制与幂等代理（Idempotency）**：  
   在并行工具执行时，需要引入信号量（Semaphore）限制并发上限，并在调度层记录每个 `tool_call_id` 的幂等缓存，防范网络重试带来的“重复扣款、重复创建外部资源”等不可逆破坏。

---

## 结语

回到最初的命题：**为什么我们要给大模型写一个循环？**

从学术界的 ReAct 范式，到工程界的 800 行 TypeScript 源码，Agent Loop 的本质就是**用确定性的状态机，去驯服非确定性的大模型**：
* 它用双层 `while` 锚定了任务推进与多轮追加的节奏；
* 它用三阶段工具防御管线兜住了真实环境的不可逆破坏；
* 它用事件折叠打破了漫长等待的黑盒；
* 它将每一个冰冷的报错，化作了推动大模型自我纠偏的崭新视野。

理解了 `agent-loop`，才算真正推开了 Agent 架构的大门。在下一篇中，我们将揭开这个无状态内核的外层全貌 —— 深入拆解有状态的 **Session 会话管理器与 Agent 外壳（`packages/agent/src/agent.ts`）**，看系统是如何用上下文快照（Snapshot）兜住参数突变、如何维系跨轮对话生命周期，彻底完成对 **Agent Runtime** 的全景拼图。

---

## References

- [earendil-works/pi 官方开源仓库](https://github.com/earendil-works/pi)
- Yao, S., et al. (2022). *ReAct: Synergizing Reasoning and Acting in Language Models*. ICLR 2023.
- Shinn, N., et al. (2023). *Reflexion: Language Agents with Verbal Reinforcement Learning*. NeurIPS 2023.
- [Building effective agents - Anthropic](https://www.anthropic.com/engineering/building-effective-agents)
- [Patterns for agents and basic workflows - Claude Cookbook](https://platform.claude.com/cookbook/patterns-agents-basic-workflows)
