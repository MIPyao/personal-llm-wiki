---
title: "摘要-Anthropic：模型在变、harness在变，Agent架构如何保持稳定"
type: source
tags: [来源, 原始文件, Anthropic, 代理架构, 系统设计]
sources: [raw/03-transcripts/Anthropic：模型在变、harness在变，Agent架构如何保持稳定.md]
last_updated: 2026-04-15
---

## 核心摘要
本文档深入分析了在模型和harness持续演变的背景下，如何构建稳定的Agent系统架构。核心观点是：应将系统稳定性的关注点从具体的实现细节转移到模块间的职责边界和接口设计上，通过分离"思考"（harness）与"执行"（sandbox/tools）两层，建立持久化的Session管理，从而实现能够适应技术变化但保持接口稳定的Agent系统。

## 关键架构原则

### 三层架构
1. **源文件层**：只读的原始数据，作为系统真相来源
2. **Wiki层**：AI维护的结构化知识库
3. **模式层**：稳定的接口和职责定义

### 职责分离
- **Session**：持久化任务真相（"发生了什么"）
- **Harness**：任务编排和上下文管理（"接下来做什么"）
- **Sandbox/Tools**：具体执行动作（"如何动手"）

## 核心概念
- **脑与手的分离**：类似操作系统的设计模式
- **事件溯源**：通过持久化事件流实现状态恢复
- **接口稳定性**：在变化中保持契约不变
- **故障隔离**：执行单元故障不影响整体任务

## 关联连接
- [[Three-Layer_Architecture]] — 三层架构理论
- [[Session_Management]] — 会话管理机制
- [[LLM_Wiki]] — 知识库构建方法