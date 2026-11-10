---
author: komo
pubDatetime: 2026-08-25 11:19:06
modDatetime: 2026-10-27 16:40:00
title: pi-agent 架构解析（一）：无状态 agent-loop 的设计与代价
featured: false
draft: false
tags:
  - agent-engineer
description: 拆解 pi-agent 的 agent-loop：五样输入、双层 while 循环、一个事件流，以及「无状态」契约背后的代价。
---

## Table of contents

## Intro
pi-agent 最近很火，主要是它简单的设计理论收到了很多同学追捧。pi 的核心理论是构建一个能稳定运行的 agent，具有很强的从崩溃中复原的能力——其实这也是所有 agent 所追求的一个核心目标：稳定地运行完一个用户任务。

pi-agent 是一个 code agent，业务场景是 code，由 pi-ai、harness 和 code agent、UI 层组成。本篇文章学习 harness 中的核心组件 agent-loop：它要解决什么问题、设计理念是什么、怎么实现的、又存在哪些隐患。

## agent-loop 要解决什么问题

简单说，agent-loop 以用户的任务为目标，向 LLM 提供环境中的工具，采用「思考 → 行动 → 观测」的逻辑循环执行，直到任务完成。这就是 ReAct 的设计模式。

## 核心设计：无状态纯函数

pi 基于 TS 开发，agent-loop 就是作为一个函数实现的。输入有五样：

- **上下文 context**：与 LLM 对话的历史，包括注册的工具和消息列表，这是最核心的输入；
- **新消息 prompts**：用户本次输入的提示词；
- **运行配置 config**：一组**钩子函数**——上下文转换、LLM 消息转换、工具执行前后的拦截、中途消息队列的拉取、是否停止的判断等等，循环内部需要"问外部"的事情全通过钩子问；
- **abort 信号**：任务跑到一半，用户按 ESC 打断、重新写提示词，靠它终止；
- **流式函数 streamFn**：向 LLM 发起流式请求的函数，输入是 model、context 和 options，返回 LLM 响应事件流。

输出是一个**事件流**：agent 启动、turn 启动、消息开始/更新/结束、工具调用开始/结束……这些动作都要让用户感知到，所以每次发生时循环都会 emit 一个事件，调用方消费事件流渲染到 UI 上。

注意一个关键点：**agent-loop 自己不持有任何状态**。上下文是传进来的，队列是钩子拉出来的，事件是回调发出去的，跑完把新增消息返回给调用方。这意味着它可独立测试，也能被不同的有状态外壳（如 Agent 类）复用——这正是 pi "从崩溃中复原"能力的来源：状态都在外面，给它 context 就能接着跑。

agent-loop 的入口代码如下：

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

先创建一个事件流，再调用实际的执行函数 `runAgentLoop`。`runAgentLoop` 比 `agentLoop` 多一个 `emit` 参数（`AgentEventSink`），负责接收循环中抛出的每个事件——这里实现为把事件 push 进事件流。调用方拿到事件流后异步迭代、渲染 UI，不必 await 整个循环结束。

这里还有一个对称的入口 `agentLoopContinue`，用于 **retry 场景**：上下文里已经有 user 消息或 toolResult（比如上一轮工具执行失败，想换个方式接着跑），不需要再追加 prompt，直接从现有上下文继续。它会对最后一条消息做校验（不能是 assistant，否则 LLM 会拒绝），然后走同一套 `runLoop`。两个入口对照着看，"无状态"就很具体了：**新对话从 prompt 开始，续跑从 context 开始，内核是同一个。**

实际的执行函数是：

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

先把 prompt 追加进上下文（注意是浅拷贝出新数组，不污染传入的 context），发 `agent_start` / `turn_start` 和每条 prompt 的 `message_start` / `message_end`，然后交给核心循环 `runLoop`。

## 循环的骨架：双层 while

先建立一个核心概念：**一个 turn 就是一次 LLM 调用**。循环的全部逻辑，就是决定"还要不要再发起下一个 turn"。

`runLoop` 的参数和之前一样，内部是两层循环：

- **内层循环**：处理工具调用和 steering message（中途插入的干预消息）；
- **外层循环**：处理 follow-up message（追加任务的消息）。

```typescript
// Outer loop: continues when queued follow-up messages arrive after agent would stop
while (true) {
    let hasMoreToolCalls = true;

    // Inner loop: process tool calls and steering messages
    while (hasMoreToolCalls || pendingMessages.length > 0) {
        if (!firstTurn) {
            await emit({ type: "turn_start" });
        } else {
            firstTurn = false;
        }

        // Process pending messages (inject before next assistant response)
        if (pendingMessages.length > 0) {
            for (const message of pendingMessages) {
                await emit({ type: "message_start", message });
                await emit({ type: "message_end", message });
                currentContext.messages.push(message);
                newMessages.push(message);
            }
            pendingMessages = [];
        }

        // Stream assistant response
        const message = await streamAssistantResponse(currentContext, config, signal, emit, streamFunction);
        newMessages.push(message);

        if (message.stopReason === "error" || message.stopReason === "aborted") {
            await emit({ type: "turn_end", message, toolResults: [] });
            await emit({ type: "agent_end", messages: newMessages });
            return;
        }

        // Check for tool calls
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

        pendingMessages = (await config.getSteeringMessages?.()) || [];
    }

    // Agent would stop here. Check for follow-up messages.
    const followUpMessages = (await config.getFollowUpMessages?.()) || [];
    if (followUpMessages.length > 0) {
        // Set as pending so inner loop processes them
        pendingMessages = followUpMessages;
        continue;
    }

    // No more messages, exit
    break;
}
```

拆开看每一层：

**外层**是默认的死循环。内层退出后（没有工具调用、没有待处理消息），通过 `getFollowUpMessages` 钩子拉取追加任务消息：有就设为 pending 继续内层，没有就 `break` 退出。

**内层**的继续条件是 `hasMoreToolCalls || pendingMessages.length > 0`——要么还有工具要调，要么有待处理消息要处理。一轮内层的执行顺序是：

1. 有待处理消息（steering/follow-up 注入的）就先入上下文并 emit，然后清空；
2. `streamAssistantResponse` 发起一次 LLM 调用，拿到响应消息加入 `newMessages`（注意 `newMessages` 是 harness 自己用来记账的，不会发给 LLM）；
3. 响应是 `error` 或 `aborted`，直接退出两层循环；
4. 从响应中过滤出 toolCall，有就执行，结果消息入上下文和 `newMessages`；
5. emit `turn_end`，一次 turn 结束。

turn 结束后的收尾，按固定顺序走三个钩子：

```
turn_end
→ prepareNextTurn    基于本轮结果调整下一轮的上下文、模型、推理等级
→ shouldStopAfterTurn  判断是否就此停止
→ getSteeringMessages 拉取中途插入的消息
→ 可能发起下一轮
```

两个钩子职责要分清：`prepareNextTurn` 管"**下一轮怎么跑**"（可以换模型、换 thinking 等级、替换上下文），`shouldStopAfterTurn` 管"**还要不要跑**"。另外注意 `getSteeringMessages` 的拉取时机：只在每轮 turn 结束后，所以 assistant 正在流式生成时用户输入的内容，要等当前 turn 结束才能注入——它能"插队"，但不能"打断"。

还有一处细节：如果 LLM 响应被 token 上限截断（`stopReason === "length"`），这批 toolCall 的参数可能是不完整的 JSON 却被尽力解析通过了，执行"看起来合法但实际残缺"的参数是危险的，所以这里**全部标记为失败**并提示模型重新发起，而不是执行。

## LLM 调用边界：streamAssistantResponse

下面看怎么流式和 LLM 交互。`streamAssistantResponse` 负责两件事：把 agent 层的消息转成 LLM 认识的格式并发出请求；把 LLM 的流式事件转成 UI 可以实时渲染的消息事件。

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

## 工具执行：executeToolCalls

LLM 一次响应可能带多个 toolCall，要决定这批工具是**顺序执行**还是**并发执行**。判断依据和 LLM 返回的调用结构无关，而是两个配置：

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

顺序执行适合有副作用依赖的工具（比如先写文件再读文件）。保守策略的代价是：10 个工具里 1 个要求 sequential，其余 9 个也被迫排队。但混合执行的语义太复杂（顺序工具是否依赖前序结果？并行工具之间是否独立？），保守是合理的。

```typescript
async function executeToolCallsSequential(
    currentContext: AgentContext,
    assistantMessage: AssistantMessage,
    toolCalls: AgentToolCall[],
    config: AgentLoopConfig,
    signal: AbortSignal | undefined,
    emit: AgentEventSink,
): Promise<ExecutedToolCallBatch> {
    const finalizedCalls: FinalizedToolCallOutcome[] = [];
    const messages: ToolResultMessage[] = [];

    for (const toolCall of toolCalls) {
        await emit({
            type: "tool_execution_start",
            toolCallId: toolCall.id,
            toolName: toolCall.name,
            args: toolCall.arguments,
        });

        const preparation = await prepareToolCall(currentContext, assistantMessage, toolCall, config, signal);
        let finalized: FinalizedToolCallOutcome;
        if (preparation.kind === "immediate") {
            finalized = {
                toolCall,
                result: preparation.result,
                isError: preparation.isError,
            };
        } else {
            const executed = await executePreparedToolCall(preparation, signal, emit);
            finalized = await finalizeExecutedToolCall(
                currentContext,
                assistantMessage,
                preparation,
                executed,
                config,
                signal,
            );
        }

        await emitToolExecutionEnd(finalized, emit);
        const toolResultMessage = createToolResultMessage(finalized);
        await emitToolResultMessage(toolResultMessage, emit);
        finalizedCalls.push(finalized);
        messages.push(toolResultMessage);

        if (signal?.aborted) {
            break;
        }
    }

    return {
        messages,
        terminate: shouldTerminateToolBatch(finalizedCalls),
    };
}
```

顺序执行就是 for 循环逐个跑，每个走 prepare → execute → finalize 管线（下面细讲），结果立即 push；`signal` 被 abort 后 break，已执行的结果保留。

并发执行 `executeToolCallsParallel` 是**两阶段**的：

```typescript
// 阶段一：串行 prepare（发事件 + 校验 + hook）
for (const toolCall of toolCalls) {
    await emit({ type: "tool_execution_start", ... });
    const preparation = await prepareToolCall(...);
    // immediate（prepare 阶段就失败）直接 finalize 记结果
    // prepared 的，把 execute+finalize 包成闭包攒起来
    finalizedCalls.push(async () => { ... });
}

// 阶段二：Promise.all 并行执行所有闭包
const orderedFinalizedCalls = await Promise.all(
    finalizedCalls.map((entry) => (typeof entry === "function" ? entry() : Promise.resolve(entry))),
);
```

阶段一故意保持串行：`tool_execution_start` 事件要按顺序发给 UI，`beforeToolCall` 钩子也可能修改上下文，串行保证顺序一致；阶段二才 `Promise.all` 并行真正执行。结果按入队顺序收集，与 toolCall 顺序一一对应。

### 三阶段管线：prepare → execute → finalize

上面两个执行函数里反复出现的管线，拆开看：

**prepare（`prepareToolCall`）**——执行前的四道检查，任何一道不过就返回 `immediate` 错误结果，根本不进 execute：

1. 工具没找到 → `Tool xxx not found`；
2. 参数预处理（工具可选的 `prepareArguments` 钩子，做默认值填充、类型转换）+ 参数校验，失败即报错；
3. `beforeToolCall` 钩子——外部拦截点，返回 `{ block: true, reason }` 可以直接**拦下这次调用**（比如权限不足、命中敏感操作黑名单）；
4. abort 检查：`beforeToolCall` 是 await 的，执行期间可能被 abort，所以前后各查一次 `signal`。

**execute（`executePreparedToolCall`）**——真正调用 `tool.execute(id, args, signal, onPartialResult)`。`onPartialResult` 回调把工具的流式中间结果转成 `tool_execution_update` 事件（先攒进数组，execute 结束后统一 await，保证时序）；成功返回结果，抛错转成错误结果，`isError` 标记在结果外层。

**finalize（`finalizeExecutedToolCall`）**——执行后的拦截点：`afterToolCall` 钩子可以修改结果（content、details、usage、terminate、isError）。注意它是 `??` 合并，只能覆盖字段不能清空；钩子抛错会用错误结果替换真实结果——**钩子有最终决定权**，工具执行成功但钩子失败时，LLM 看到的是钩子的错误。

最后 `shouldTerminateToolBatch` 判断是否终止整个 agent 循环：只有**本批每个工具的 `result.terminate` 都是 true** 才终止。这是给"退出"这类工具用的，而且刻意选"全部"而非"任一"，避免一个终止工具被其他工具"否决"的语义混乱。

## "无状态"的代价

把状态都推到参数和钩子外面，换来的是可测试、可复用、崩溃后拿 context 就能续跑。但这个契约是有代价的，读源码时值得留意：

- **传入的 context 会被 mutate**。`streamAssistantResponse` 直接 `push` / 原地替换 `context.messages`（流式期间那条 partial 消息），`runLoop` 里工具结果也是直接 push 进去的。"无状态"是"不持有跨调用状态"，不是"不改参数"。调用方必须自己做隔离——pi 的 Agent 类用 `createContextSnapshot` 浅拷贝来兜。如果你直接把自己的状态数组传进去，流式过程中它会被原地改写。
- **emit 是串行 await 的**。每个事件都 `await`，慢的 listener 会阻塞整个循环，listener 抛错还会中断循环——但此时已经 push 进上下文的消息不会回滚，状态可能不一致。
- **`void runAgentLoop(...)` 的错误会被吞**。`agentLoop` 里执行函数是 fire-and-forget 的，Promise 如果 reject（比如 `streamAssistantResponse` 里 `response.result()` 抛错），错误不会进事件流，事件流可能永远收不到 `agent_end`，迭代方会永久等待。
- **参数校验错误被 catch 吞掉**。`prepareToolCall` 里 `validateToolArguments` 抛错只保留 `error.message`，原始堆栈丢失，调试时定位会比较费劲。

这些都是典型的"契约式无状态"：函数自己干净，但把隔离的责任推给了调用方。理解这一点，才算真正理解 pi 的 agent-loop。

## 小结 + 预告下一篇

回到 agent-loop 这个函数：输入是 context、prompts、config、signal、streamFn，输出是事件流加新增消息；内核是双层 while——内层消费工具调用和 steering，外层消费 follow-up；每个 turn 一次 LLM 调用，工具走 prepare → execute → finalize 三阶段管线。

而 config 这个"钩子袋"才是 harness 和内核之间真正的接口，它决定了 agent 的行为边界。下一篇逐个拆解这些字段：

| 钩子 | 时机 | 职责 |
| --- | --- | --- |
| `transformContext` | 每次 LLM 调用前 | 转换消息列表（压缩、重写） |
| `convertToLlm` | 每次 LLM 调用前 | AgentMessage → LLM 兼容消息 |
| `getApiKey` | 每次 LLM 调用前 | 解析/刷新 API key |
| `getSteeringMessages` | 循环开始 + 每轮 turn 后 | 拉取中途插入的干预消息 |
| `getFollowUpMessages` | 内层循环退出后 | 拉取追加任务消息 |
| `beforeToolCall` | 工具执行前 | 拦截调用（block + reason） |
| `afterToolCall` | 工具执行后 | 修改工具结果 |
| `prepareNextTurn` | 每轮 turn 结束 | 调整下一轮的上下文、模型、推理等级 |
| `shouldStopAfterTurn` | 每轮 turn 结束 | 决定是否停止整个 agent |
| `toolExecution` | 工具批执行时 | 全局顺序/并发策略 |

## References

- pi-agent 源码：`packages/agent/src/agent-loop.ts`（pi 仓库）
- [Building effective agents - Anthropic](https://www.anthropic.com/engineering/building-effective-agents)
- [Patterns for agents and basic workflows - Claude Cookbook](https://platform.claude.com/cookbook/patterns-agents-basic-workflows)
