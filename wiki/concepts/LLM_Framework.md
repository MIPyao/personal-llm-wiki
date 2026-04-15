---
title: "LLM Framework"
type: concept
concepts: []
tags: [framework, architecture, design pattern]
sources: [raw/03-transcripts/Anthropic：模型在变、harness在变，Agent架构如何保持稳定.md, raw/03-transcripts/Karpathy's LLM Wiki - Full Beginner Setup Guide - YouTube.md]
last_updated: 2026-04-15
---

## 定义
LLM Framework 是指构建和部署大语言模型（LLM）应用的结构化方法，包括提示工程、上下文管理、工具集成和代理协调等组件。

## 核心组成

### 1. 提示工程层
- 提示模板管理
- 上下文构建策略
- 输出格式规范
- 约束条件定义

### 2. 上下文管理层
- 会话状态维护
- 历史记录存储
- 上下文窗口优化
- 记忆管理策略

### 3. 工具集成层
- MCP 工具集成
- API 调用协调
- 外部服务接入
- 执行能力抽象

### 4. 代理协调层
- 多智能体协作
- 任务分配策略
- 流程控制逻辑
- 错误处理机制

## 设计原则

### 模块化
- 组件可独立开发和测试
- 清晰的接口定义
- 低耦合高内聚

### 可扩展性
- 易于添加新功能
- 支持插件式架构
- 兼容现有系统

### 可维护性
- 代码结构清晰
- 文档完整
- 便于调试和监控

## 常见模式

### 管道模式
组件按顺序执行，数据流单向传递

### 循环模式
基于反馈的迭代执行，可动态调整路径

### 事件驱动模式
基于事件触发组件执行

## 评估指标
- 响应时间
- 准确率
- 可扩展性
- 稳定性
- 开发效率