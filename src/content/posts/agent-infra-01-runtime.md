---
author: komo
pubDatetime: 2026-12-04 11:01:00
title: "Agent Infra 01｜Agent Runtime：如何驱动一次任务？"
featured: false
draft: true
tags:
  - agent-engineer
  - agent-infra-roadmap
description: Agent Runtime 学习路线：从模型调用、工具执行和循环退出，到事件流和会话状态。
---

## Table of contents

> 《从源码学 Agent Infra》专题 01／12。这是一篇学习路线草稿，列出后续需要研究和撰写的内容，具体实现结论应以对应版本的源码验证为准。

## 要解决的问题

用户输入一个任务后，系统如何反复调用模型、执行工具、接收结果，并在适当的时候结束？这一专题建立后续学习所需的执行模型。

## 学习路线

1. 梳理一次运行的入口、上下文、模型响应和最终输出。
2. 追踪工具调用从模型响应进入执行器，再将结果送回模型的过程。
3. 区分轮次结束、任务结束、用户取消和错误退出；分析步数与预算由谁控制。
4. 观察流式事件如何驱动界面，以及会话状态如何跨轮保留。

## 动手与完成标准

实现一个最小循环：支持一个只读工具、工具错误回传和最大轮次限制；分别验证正常结束、错误和取消。完成后画出一次运行的时序图，并指出哪些状态由循环持有、哪些由外层持有。

## 已有文章

- [从 ReAct 理论到工程落地：拆解 pi 的 agent-loop](/posts/from-react-theory-to-pi-agent-loop/)
- [pi 如何管理多轮会话和 Agent 状态？](/posts/pi-agent-session-architecture/)
- 草稿：[pi 如何让用户查看和干预执行？](/posts/pi-agent-streaming-and-interaction/)

接下来进入专题 02，研究有限上下文中应该保留哪些信息。
