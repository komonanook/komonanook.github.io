---
author: komo
pubDatetime: 2026-06-26T11:07:42+08:00
modDatetime: 2026-06-26T14:51:23+08:00
title: Building effective agents-Anthopic
slug: dynamic-og-image-generation-in-astropaper-blog-posts
featured: false
draft: false
tags:
  - agent-engineer
description: 考古A社24年提出的 agentic system
---

## Table of contents

## Intro
Anthopic 这篇文章写的很清晰，在我的认知中，应该是最早的系统的说明workflow 和 agent 区别的文章，当后面学习了很多关于 agent engineer 东西之后，再回头看这篇文章，有点恍然大悟之感。


## 智能体系统及其使用时机
智能体系统（agentic system）可以分为两种：工作流（workflow） 和 智能体（agent)。前者是工作流程全部预定义好的一套系统，后者是能够独立操作、在较长时间内使用各种工具完成复杂任务的完全自主系统。核心区别就是工作流程的驱动不同，在面对同一个复杂的任务时，workflow是由开发者驱动的，llm和工具等步骤都用程序写好的固定流程，而agent是由llm驱动的，基于任务的要求，分析生成的一套动态工作流程，然后基于这个流程去执行，如果中间某个步骤执行失败了，还能调整工作流程，直至任务最后被完成。

当目前的系统已足以完成目标任务时，就不需要再构建一个llm智能系统了，如果不得不构建一个llm应用，也要考虑llm调用的时延和成本；对于上述的两种智能体系统，并非所有的llm应用都应该用agent这种模式，当处于简单的确定性的任务时，workflow反而更加合适，它的可预测行和一致性会更好，当任务的完成需要灵活性和llm驱动时，才应该采用agent这种模式。
## 框架的选择

各大llm厂商都提供了自己的开发框架，比如 claude sdk ，openai sdk，这些sdk好处通过简化标准的底层任务，比如调用LLM、定义和解析工具，以及串联调用，使入门变得非常简单，然而通常也会增加额外的抽象层，掩盖底层的提示和响应，使调试变得更困难。所以有的时候sdk的使用可能是不必要的。
对于刚开始做agentic system的开发者，可以直接使用LLM API，Anthopic也提供了一些简单工作模式的案例[cookbook](https://platform.claude.com/cookbook/patterns-agents-basic-workflows)，许多模式几行代码就能实现，值得参考学习。

## 构建block,workflow和agent

### block
智能体系统的基座模块是增强版的LLM：具有检索信息、工具调用以及记忆管理的能力。当开发者构建一个agentic system 时，想要让LLM更好的工作，应该构建检索、工具以及记忆系统，它们辅助LLM工作生成自己的搜索查询、选择合适的工具，并决定保留哪些信息。

![Building Block Diagram](https://www.anthropic.com/_next/image?url=https%3A%2F%2Fwww-cdn.anthropic.com%2Fimages%2F4zrzovbb%2Fwebsite%2Fd3083d3f40bb2b6f477901cc9a240738d3dd1371-2401x1000.png&w=3840&q=75)
基座模块的开发重点应该放到两个方面：对于特定需求和任务，retrieval、Tool 以及 Memory做定制化开发，适配自己的任务去使用；其次就是有清楚的文档和接口，LLM能够理解外界给了它哪些额外的能力去使用。对于第二点，Anthopic打起来自己的广告，介绍了MCP协议([Model Context Protocol](https://www.anthropic.com/news/model-context-protocol))，确实在当时给第三方工具系统的开发和使用  制定了一个规范，但是随着MCP工具系统的不断复杂，说明工具消耗的上下文很大，后面逐渐被SKILL这种按需加载到上下文的模式取代，没有以前那样火爆了。

### workflow
工作流模式的类型有很多，常见的是：Prompt chaining、Routing、Parallelization、Orchestrator-workers和Evaluator-optimizer，每种模式适合的场景是不同的，开发者可以按照需求场景自己的设计和组合。

#### Prompt chaining
链式提示词模式。该模式将任务分解为一系列步骤，每个步骤可以理解为一个子任务，LLM调用都会处理前一次的输出，即上个步骤模型的输出作为当前模型的输入，可以在任何中间步骤上加上一个检查节点，以确保工作流程的稳定性。
![The prompt chaining workflow](https://www.anthropic.com/_next/image?url=https%3A%2F%2Fwww-cdn.anthropic.com%2Fimages%2F4zrzovbb%2Fwebsite%2F7418719e3dab222dccb379b8879e1dc08ad34c78-2401x1000.png&w=3840&q=75)
这个工作流程适合目前任务可以容易且清晰地分解为固定子任务的场景。主要目标是每次LLM调用处理的都是更简单的任务，以延迟为代价换取更高的准确性。

案例：
- 生成营销文案，然后将其翻译成另一种语言
- 撰写文档的大纲，检查大纲是否符合某些标准，然后根据大纲撰写文档

#### Routing
路由模式

#### Parallelization
并行模式

#### Orchestrator-workers
协调者-工作者模式

#### Evaluator-optimizer
评测优化者模式

### agent



## References
https://www.anthropic.com/engineering/building-effective-agents
https://platform.claude.com/cookbook/patterns-agents-basic-workflows