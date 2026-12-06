---
author: komo
pubDatetime: 2026-06-26T11:07:42+08:00
modDatetime: 2026-06-26T14:51:23+08:00
title: Building Effective Agents：Anthropic 的 agent 设计范式
featured: false
draft: false
tags:
  - agent-engineer
description: 拆解 Anthropic 的 Building Effective Agents：区分 Workflow 与 Agent，梳理常见编排模式与工程实践建议。
---

## Table of contents

## Intro
Anthropic 这篇文章写的很清晰，在我的认知中，应该是最早的系统地说明了workflow 和 agent 区别，在后面学习了很多agent engineering 东西之后，再回头看这篇文章，知识的整体性更强了，
感谢 Erik S. and Barry Zhang 两位作者。

## 智能体系统及其使用时机
智能体系统（agentic system）可以分为两种：工作流（workflow） 和 智能体（agent)。前者是工作流程全部预定义好的一套系统，后者是能够独立操作、在较长时间内使用各种工具完成复杂任务的完全自主系统。核心区别就是工作流程的驱动不同，在面对同一个复杂的任务时，workflow是由开发者驱动的LLM和工具等步骤都写好的固定流程，而agent是由llm驱动的，基于任务的要求，分析生成的一套动态工作流程，如果执行过程中某个步骤执行失败了，还能调整工作流程，直至任务被完成。

其实，当目前系统已足以完成目标任务时，无需新构建一个LLM智能系统，如果不得不构建，也要考虑LLM调用的时延和成本；对于上述的两种模式，并非所有的智能体系统都应该用agent这种模式，当处于简单的确定性的任务时，workflow反而更加合适，它的可预测行和一致性会更好；当任务的完成需要灵活性和LLM驱动时，才应该采用agent这种模式。
## 框架的选择

各大LLM厂商都提供了自己的开发框架，比如 claude sdk ，openai sdk，这些sdk好处是通过简化通用的标准的底层能力实现，比如调用LLM、定义和解析工具，以及链式调用，使入门开发变得非常简单，但通常也会增加额外的抽象层，掩盖底层的提示和响应，使调试变得更困难。所以一些sdk的使用时常是不必要的。

对于刚开始做agentic system的开发者，可以直接使用LLM API，Anthropic也提供了一些简单模式的案例[cookbook](https://platform.claude.com/cookbook/patterns-agents-basic-workflows)，几行代码就能实现，值得参考学习。

## 构建block,workflow和agent

### block
智能体系统的基座模块是增强后的LLM：具有检索信息、工具调用以及记忆管理的能力，它们能辅助LLM工作时生成所需的搜索查询、选择合适的工具，并决定保留哪些信息。

![Building Block Diagram](https://www.anthropic.com/_next/image?url=https%3A%2F%2Fwww-cdn.anthropic.com%2Fimages%2F4zrzovbb%2Fwebsite%2Fd3083d3f40bb2b6f477901cc9a240738d3dd1371-2401x1000.png&w=3840&q=75)
所以，基座模块开发重点应该放到两个方面：对于特定需求和任务，对 retrieval、Tool 以及 Memory做定制化开发，适配需求去设计；其次得有清楚的文档和接口，LLM才能够理解外界给它哪些额外能力去使用。对于第二点，Anthropic打了自己的广告，介绍了MCP协议([Model Context Protocol](https://www.anthropic.com/news/model-context-protocol))，给第三方工具系统的开发调用制定了一个规范。

但随着MCP工具系统的不断复杂，说明工具所需的提示词不断增大，消耗的上下文很多，后面逐渐被SKILL这种按需加载到上下文的模式取代。

### workflow
工作流模式有很多，常见的有：Prompt chaining、Routing、Parallelization、Orchestrator-workers和Evaluator-optimizer，每种模式适合场景不同，开发者应该按照需求场景设计和组合。

#### Prompt chaining
链式提示词模式。该模式将任务分解为一系列步骤，每个步骤可以理解为一个子任务，当前步骤输入依赖上个步骤输出，也可在中间步骤间加上检查节点，以确保工作流稳定。
![The prompt chaining workflow](https://www.anthropic.com/_next/image?url=https%3A%2F%2Fwww-cdn.anthropic.com%2Fimages%2F4zrzovbb%2Fwebsite%2F7418719e3dab222dccb379b8879e1dc08ad34c78-2401x1000.png&w=3840&q=75)
这个工作流适合目标任务可以清楚地分解为固定子任务的场景。每次LLM调用处理的都是更简单的任务，以延迟为代价换取更高的准确性。

案例：
- 生成营销文案，然后将其翻译成另一种语言
- 撰写文档的大纲，检查大纲是否符合某些标准，然后根据大纲撰写文档

#### Routing
路由模式。该模式是目标任务经由一个LLM 路由节点，被投递至下游处理任务的LLM节点，下游的每个LLM节点角色都是不同的，用于处理特定任务，也是以延迟为代价换取更高的准确度。
![The routing workflow](https://www.anthropic.com/_next/image?url=https%3A%2F%2Fwww-cdn.anthropic.com%2Fimages%2F4zrzovbb%2Fwebsite%2F5c0c0e9fe4def0b584c04d37849941da55e5e71c-2401x1000.png&w=3840&q=75)
此工作流适合类别明显、适合分类处理的复杂任务，其中任务分类投递的节点LLM和传统的分类模型或算法都能做，核心要求就是分类效果好，准确性高。

案例：
- 将客服系统中的查询问题（一般问题、退款请求、技术支持）引导到不同的下游流程、提示和工具
- code agent中 将简单问题路由到更小、成本更低的模型，如 Claude Haiku 4.5，将困难问题路由到更强大模型，如 Claude Sonnet 4.5，以优化最佳性能

#### Parallelization
并行模式。多个LLM节点同时处理同一个任务, 然后把不同处理结果聚合起来，作为最终结果。主要有两种工作流程：
- 分而治之：将一个任务拆分成多个独立的子任务，并让这些子任务同时运行
- 投票方式：通过多次执行初始的相同任务来获得多样的结果。
![The parallelization workflow](https://www.anthropic.com/_next/image?url=https%3A%2F%2Fwww-cdn.anthropic.com%2Fimages%2F4zrzovbb%2Fwebsite%2F406bb032ca007fd1624f261af717d70e6ca86286-2401x1000.png&w=3840&q=75)

由此可见，并发模式适合的场景是：任务分解后的子任务可以并行处理来提升执行速度和原始任务需要从多个角度解答来获取更可靠的结果。对于复杂任务，如果任务中的每个子任务能都通过单独的LLM来处理，这样的效率会更高。

案例：
- agentic system “防护机制”：其中一个模型实例负责处理用户的请求，另一个模型实例则负责检查这些请求中是否存在不当内容或违规行为。这种方式通常比让同一个LLM同时处理这些防护机制和核心响应功能表现得更好

#### Orchestrator-workers
协调者-工作者模式。此工作流是一个负责协调的核心LLM会动态地将任务分解为多个子任务，并将这些子任务分配给下游worker LLMs处理；处理结束后，协调节点综合所有工作节点的处理结果输出。
![The orchestrator-workers workflow](https://www.anthropic.com/_next/image?url=https%3A%2F%2Fwww-cdn.anthropic.com%2Fimages%2F4zrzovbb%2Fwebsite%2F8985fc683fae4780fb34eab1365ab78c7e51bc8e-2401x1000.png&w=3840&q=75)

这种工作流程非常适合处理复杂任务，尤其是目标任务无法预先确定所需的子任务（例如，在编程过程中，需要修改的文件数量以及每个文件的具体修改内容很可能取决于具体的任务要求）。虽然这种结构与Parallelization类似，但关键在于灵活性：子任务并不是预先定义好的，而是由LLM根据目标任务动态设计的。这是agent设计思想哇。

案例：
- code agent

#### Evaluator-optimizer
评估者-优化者模式。工作流程是一个LLM生成响应；而另一个LLM通过循环机制评估输出结果和反馈。
![The evaluator-optimizer workflow](https://www.anthropic.com/_next/image?url=https%3A%2F%2Fwww-cdn.anthropic.com%2Fimages%2F4zrzovbb%2Fwebsite%2F14f51e6406ccb29e695da48b17017e899a6119c7-2401x1000.png&w=3840&q=75)

如果任务评估标准很明确，多改几遍确实能大幅提升质量，且改错成本低于犯错的代价，那采用这种模式就特别合适。判断该工作流程是否有效的两个关键指标是：
- 人类提供反馈时，质量显著提升
	- 这验证的是 “这个任务本身适合迭代打磨” 。如果连人类专家给了反馈，LLM 重写后都提升不大（比如让它讲一个笑话，改来改去也未必更好笑），那说明迭代本身价值不高，用两个模型折腾也是白费。
- LLM 本身具备提供此类反馈的能力

案例：
- 文学翻译：翻译结果可能存在一些细微的差别，翻译的LLM可能无法立即捕捉到这些差别，但评估LLM可以提供有用的反馈或建议
- 复杂的搜索任务：任务需要经过多轮搜索和分析才能收集到全面的信息，而评估模型负责判断是否需要继续进行进一步的搜索

### agent
随着LLM 在关键能力方面不断完善（理解复杂输入、进行推理与规划、可靠地使用工具以及从错误中恢复），Agent逐渐被应用于实际生产场景中。Agent工作通常从接收人类用户的指令或与用户进行互动讨论开始；一旦任务目标明确后，它们便会自主地进行规划与执行，必要时也会向人类用户请求进一步的反馈或决策。在执行过程中，Agent需要从环境中获取实时信息（如工具调用结果或代码执行状况），以便随时了解自身的工作进度。在遇到问题或需要暂停操作时，代理可以及时请求人类用户的帮助。虽然任务通常在完成时会自动终止，但为了保持对整个流程的控制，系统也会设置一些停止条件（例如最大迭代次数等）。

Agent可以处理复杂的任务，但其实现过程通常比较简单。它们基本上都是LLM通过循环利用环境反馈来工作。因此，清晰而周密地设计工具集及其使用文档至关重要。附录2中详细介绍了工具开发的最佳实践。

![Autonomous agent](https://www.anthropic.com/_next/image?url=https%3A%2F%2Fwww-cdn.anthropic.com%2Fimages%2F4zrzovbb%2Fwebsite%2F58d9f10c985c4eb5d53798dea315f7bb5ab6249e-2401x1000.png&w=3840&q=75)

Agent可以用于那些无法预测所需操作步骤数量、也无法通过代码预先定义固定处理流程的开放性问题。LLM可能需要执行多次操作，因此用户必须对其决策能力有一定的信任。Agent自主性使其非常适合在可信赖的环境中执行大规模任务。然而，也意味着更高的运营成本，以及出现错误的风险。建议在隔离的测试环境中对Agent进行充分测试，并采取相应的安全防护措施（即“护栏机制”）。

案例
- code agent

![High-level flow of a coding agent](https://www.anthropic.com/_next/image?url=https%3A%2F%2Fwww-cdn.anthropic.com%2Fimages%2F4zrzovbb%2Fwebsite%2F4b9a1f4eb63d5962a6e1746ac26bbc857cf3474f-2400x1666.png&w=3840&q=75)

### 模式组合与定制
这些模式并不是死规定，更像是一些常见的设计“套路”。开发者完全可以根据自己的场景灵活变通、自由组合。和所有 LLM 的应用一样，想让它真正好用，关键还是要持续评估效果，并不断打磨实现方式。总之一句话：只要没那个必要，实现越简单越好。

### 总结
想在 LLM 这条路上做出成绩，不是看你把系统堆砌得多复杂，而是看它是不是真正贴合你的需求。不妨从最朴素的指令做起，靠扎实的评估来反复打磨。只有当简单的路子确实走不通了，再考虑引入多步推理的复杂系统。
在开发智能系统时，我们遵循以下三个核心原则：
1. 设计上，尽量保持简单。
2. 让系统的规划过程清晰透明，一眼就能看明白它在想什么。
3. 下功夫打磨好“人机交互界面”（Agent-Computer Interface，ACI），把工具文档写细、把测试做透

入门的时候，用一些现成的框架确实能帮你快速跑通，但真要上生产环境，建议你尽量减掉那些不必要的抽象层次，回归基础组件来搭。守住这些原则，你打造出来的系统就会既强大又可靠，维护起来轻松，用户也会真正信它。

## 附录一：智能体实践

- 客服系统
- code agent

## 附录二：工具的提示词工程

不管你要搭建什么样的智能体系统，工具几乎都是绕不开的一环。这些工具让 Claude 能跟外部服务和 API 打交道，来实际完成任务——说白了，就是你在 API 里把服务的结构和功能定义清楚。Claude 在回复时，如果打算用某个工具，会在回复里带上相关信息。所以，给工具下定义、写规格，这件事的重要性完全不亚于设计提示词本身。

同一个操作，往往可以有多种表达方式。比如修改文件，你既可以给一个 diff 报告，也可以干脆把整个文件重写一遍；想要结构化输出，既可以用 Markdown，也可以选 JSON。在软件工程里，这些格式上的差异大多是“表面”的，可以很轻松地无损互转。但对大模型来说，有些格式处理起来就要吃力得多：写 diff，得先弄清楚旧代码里哪些行变了，然后才能准确地插入新代码；而在 JSON 里写代码，又得额外应付换行符和引号的转义问题。

关于选格式，有几个实在的建议：
- 多给模型留点“思考”余地，别让它一不小心就卡死在那儿。
- 尽量选模型在互联网上见得最多的那种格式。
- 别自找麻烦，比如别让模型去数几千行代码的行号，也别要求它对生成的内容做额外的转义处理。

有一条经验很值得记：你在人机交互（HCI）上花多少心思去设计，就该在智能体与计算机的交互界面（ACI）上花同样的心思。具体可以这样做：
- 站在模型的角度琢磨一下：光看工具描述和参数，用起来是不是一目了然？如果是，那对模型来说也大概率是。好的工具定义，应该附上用法示例、边界情况、输入格式要求，以及它跟其他相似工具的清晰区别。
- 能不能把参数名或描述改得更直白？就当是在给你们组的新人写一份超详细的文档。尤其当你同时提供好几个相似工具的时候，这点格外重要。
- 实际测一测模型是怎么用这些工具的：在测试环境里喂给它各种样例，看看会出什么错，再根据反馈反复打磨。
- 用上“防错法”：直接调整工具的参数或实现方式，从根本上降低出错的概率。

Anthropic在实际打造用于 SWE-bench 的智能体系统时，花在打磨工具上的时间，比优化整体提示词还要多。举个例子：我们发现，当模型不在目录里面时，用相对文件路径会出错。于是我们干脆改了工具的要求，强制必须使用绝对路径——然后模型就再也没在这个地方栽过跟头。

## References
https://www.anthropic.com/engineering/building-effective-agents
https://platform.claude.com/cookbook/patterns-agents-basic-workflows