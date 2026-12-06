---
author: komo
pubDatetime: 2026-12-04 11:02:00
title: "Agent Infra 02｜上下文与状态管理：上下文越来越长，状态如何保留？"
featured: false
draft: true
tags:
  - agent-engineer
  - agent-infra-roadmap
description: 上下文与状态管理学习路线：选择、裁剪、压缩、任务状态、Checkpoint 和记忆。
---

## Table of contents

> 《从源码学 Agent Infra》专题 02／12。本文是学习路线草稿，具体源码分析后续补充。

## 要解决的问题

长任务的历史可能超出模型窗口，而系统还要记住任务进度和重要约束。模型看到的上下文、持久化的任务状态和长期记忆分别承担什么责任？

## 学习路线

1. 区分完整会话记录、模型输入、任务状态和长期记忆的生命周期。
2. 比较消息选择、截断与摘要压缩，研究触发时机、信息损失和工具消息配对。
3. 设计任务状态及 Checkpoint 的内容与版本；明确其与模型上下文的关系。
4. 研究记忆的写入、检索和更新，分析错误信息被长期保留的风险。

## 动手与完成标准

对一段长会话分别尝试截断和摘要，检查原始目标、近期工具结果和失败记录是否保留。画出会话记录、压缩摘要、模型请求和任务 Checkpoint 的数据流，并说明各自丢失后的影响。

## 已有文章

- 草稿：[pi 如何处理越来越长的会话？](/posts/pi-context-management/)
- 关联：[pi 如何管理多轮会话和 Agent 状态？](/posts/pi-agent-session-architecture/)

本专题介绍 Checkpoint 保存什么；中断后怎样恢复留给专题 05。
