---
title: "OpenClaw"
type: entity
tags: [AI Agent, 网站生成, 开发框架, Claude相关]
sources: ["raw/03-transcripts/2026-04-15-OpenClaw+M2.7，10分钟做出1000美元高端动效网站！.md"]
last_updated: 2026-04-16
---

# OpenClaw

## 身份定义

OpenClaw 是一款 AI Agent 调度框架，能够协调多个 AI 能力（代码生成、多模态生成、设计规则）完成复杂任务，如在 10 分钟内生成高端动效网站。

## 核心功能

### 1. 整体调度能力
- 作为中央协调器，统一调度 Super Powers、Taste Skill、大模型和多模态工具
- 支持通过自然语言指令调用各类 Skills 和工具

### 2. 多模型集成
- 支持 MiniMax M2.7 文本生成模型
- 支持 MiniMax 多模态能力（图片、语音、视频生成）
- 通过 `/model` 命令切换不同模型

### 3. Skill 生态
- **Super Powers**：软件开发工作流
- **Taste Skill**：设计水平提升
- **MiniMax Multi-Model Toolkit**：多模态生成能力

### 4. 部署能力
- 支持项目直接部署，方便实时查看效果

## 配置流程

1. 在 MiniMax API 平台注册，获取 TOKEN Plan 的 API Key
2. 在 OpenClaw 中使用 `/onboard` 命令重新配置
3. 选择 MiniMax 模型和接入方式（国内版选 CN，国际版选 Global）
4. 填入 API Key 完成配置

## 与 Claude Code 的对比

| 特性 | OpenClaw | Claude Code |
|------|----------|-------------|
| **定位** | 多工具调度框架 | AI 编码代理 |
| **多模态** | 内置集成 MiniMax | 通过工具扩展 |
| **设计能力** | 通过 Taste Skill | 通过提示词引导 |
| **工作流** | Super Powers 规范 | 内置开发流程 |

## 应用场景

- 高端动效网站快速生成
- 设计与代码一体化开发
- AI 原生网站构建

## 关联连接

- [[Super_Powers]] — Agent 开发工作流 Skill
- [[Taste_Skill]] — 设计水平提升 Skill
- [[MiniMax]] — 多模态 AI 平台
- [[MiniMax_M2.7]] — 代码生成模型
- [[Claude_Code]] — 类似工具对比
- [[AI_Website_Generation_Workflow]] — 基于 OpenClaw 的网站生成流程
- [[摘要-openclaw-minimax-website]] — 来源摘要