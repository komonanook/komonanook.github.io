---
author: komo
pubDatetime: 2026-12-04T10:00:00+08:00
title: "Agent Infra 02.1｜拆解 pi 的上下文管理：长会话估算、压缩与重建"
featured: false
draft: false
tags:
  - agent-engineer
description: 从 agent-loop 的上下文转换入口出发，分析 pi 如何估算上下文、压缩旧消息并重建模型可见的会话。
---

## Table of contents

> 本文属于《从源码学 Agent Infra》的 pi 专题，主要对应上下文与状态管理中的上下文压缩。

## 问题：循环越久，消息越多

一次代码任务可能需要反复读取文件、运行命令和检查结果。每一轮模型输出与工具结果都可能进入后续请求：Agent 因此能根据新观察调整行动，但发送给模型的上下文也会随之增长。

窗口有限只是问题的一面。即使请求尚未超限，大量历史也可能增加费用和延迟；模型能否有效使用长上下文中的信息，也取决于模型与任务。工程上需要回答：哪些历史必须继续带给模型，哪些可以用更短的表示替代？

本文区分两个层次：`agent-loop` 提供消息转换入口；pi 的 coding-agent 在会话层实现压缩和上下文重建。**它们不是同一个机制。**

> 源码范围：本文参考 2026 年 12 月 4 日可访问的 pi `main` 分支及其文档。系列中的 Agent Loop 文章使用的 `edfe6b2` 快照目前无法核验，不能据此假定两者实现完全一致。`main` 会随项目更新而变化。

## 一、模型调用前的转换入口

在 [`agent-loop.ts`](https://github.com/earendil-works/pi/blob/main/packages/agent/src/agent-loop.ts) 的 `streamAssistantResponse` 中，消息先经过可选的 `transformContext`，再经过 `convertToLlm`，随后组成模型请求。可以将这一段理解为：

```text
Agent 消息 → 可选 transformContext → convertToLlm → 模型请求
```

`transformContext` 给调用方一个调整消息的机会，例如过滤或替换部分内容；`convertToLlm` 则处理 Agent 消息到模型消息的转换。**提供钩子并不意味着默认执行摘要**，更不意味着这个底层循环自行决定压缩阈值。

此外，模型看到的消息与会话中保存的记录不是同一个概念：前者是一次请求的输入，后者还要支持持久化与会话恢复。分析压缩时需要分别追踪。

## 二、会话层什么时候压缩？

pi 的 [compaction 文档](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/compaction.md) 描述了自动压缩的阈值：

```text
contextTokens > contextWindow - reserveTokens
```

其中 `contextWindow` 是模型上下文窗口；`reserveTokens` 控制距离窗口上限还有多少余量时触发压缩。文档还提供 `/compact [instructions]` 手动压缩命令，以及 `compaction.enabled`、`reserveTokens` 和 `keepRecentTokens` 设置。这里的 token 数可能涉及估算，不应当把它当作对下次请求大小的绝对保证。

自动触发的时机和溢出后的处理可能随版本演进。实际部署时，应当对照所用版本的 [`agent-session.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/agent-session.ts) 和配置，而不是仅依赖阈值公式推断所有边界行为。

## 三、压缩不是简单删除历史

根据官方文档和 [`compaction.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/compaction/compaction.ts)，压缩流程可以概括为：

1. 从较新的会话消息向前查找切分点，尽量保留约 `keepRecentTokens` 对应的近期内容。
2. 收集需要压缩的旧内容，调用模型生成摘要；如果已有摘要，也会将它纳入后续摘要过程。
3. 写入包含摘要和保留边界的压缩记录。
4. 重建后续模型可见的上下文，使用摘要加上保留下来的近期消息。

```text
压缩前：旧消息 A、旧消息 B、近期消息 C、近期消息 D
压缩后：摘要(A + B)、近期消息 C、近期消息 D
```

这只是示意，不代表实际按固定消息数量切分。工具调用和工具结果之间有结构关系，不能随意把配对消息拆开；单次用户任务特别长时，也需要处理切分点落在任务内部的情况。会话条目与模型上下文的重建逻辑可继续对照 [`session-manager.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/session-manager.ts)。

## 四、收益和代价

摘要让模型在有限窗口内继续工作，同时保留近期细节；但压缩本身需要模型调用，也可能遗漏约束、文件路径或失败经验。反复压缩后，早期细节还可能进一步流失。因此，不能把“没有超出窗口”理解为“模型完整记住了所有内容”。

设计自己的 Agent 时，除了选择压缩阈值，还要考虑摘要质量、工具调用的结构完整性，以及重要信息能否从文件或持久化记录中重新获取。对特别重要的约束，将其放在适当的持久化配置或项目文档中，通常比只依赖聊天摘要更可靠。

## 参考资料

- [上一篇：拆解 pi 的 agent-loop](/posts/from-react-theory-to-pi-agent-loop/)
- [pi agent-loop 源码](https://github.com/earendil-works/pi/blob/main/packages/agent/src/agent-loop.ts)
- [pi Compaction 文档](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/compaction.md)
- [pi 上下文压缩源码](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/compaction/compaction.ts)
