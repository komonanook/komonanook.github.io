---
author: komo
pubDatetime: 2026-12-04 11:05:00
title: "Agent Infra 05｜Durable Execution：任务中断后如何继续？"
featured: false
draft: true
tags:
  - agent-engineer
  - agent-infra-roadmap
description: 持久化执行学习路线：Checkpoint、Replay、Resume 和外部副作用的恢复边界。
---

## Table of contents

> 《从源码学 Agent Infra》专题 05／12。本文是学习路线草稿，具体实现机制需要结合选定项目验证。

## 要解决的问题

任务运行到一半进程退出，重新启动后如何恢复进度，而不是丢失上下文或无条件重做已经完成的动作？

## 学习路线

1. 区分 Checkpoint 保存状态、Replay 重建过程和 Resume 继续执行。
2. 分析持久化边界：何时记录输入、步骤结果、任务状态和外部调用结果。
3. 研究非确定性模型调用与外部副作用对回放的影响。
4. 设计版本升级、损坏状态和恢复失败的处理方式。

## 动手与完成标准

做一个包含模型调用和模拟外部写入的多步骤任务，在各步骤前后分别模拟进程退出。验证恢复后的状态和外部操作次数，并说明哪些故障窗口仍可能产生重复执行。

前置：专题 02 的状态与 Checkpoint。重复执行的保护策略见专题 06。
