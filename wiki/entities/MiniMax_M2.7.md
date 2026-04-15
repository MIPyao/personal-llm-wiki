---
title: "MiniMax M2.7"
type: entity
tags: [大语言模型, 代码生成, MiniMax, AI模型]
sources: ["raw/03-transcripts/2026-04-15-OpenClaw+M2.7，10分钟做出1000美元高端动效网站！.md"]
last_updated: 2026-04-16
---

# MiniMax M2.7

## 身份定义

MiniMax M2.7 是 MiniMax 平台的最新一代大语言模型，具备强大的文本生成、代码编写和复杂任务推理能力，是 AI 网站生成工作流中的核心代码生成引擎。

## 核心能力

### 1. 代码生成能力
- 高质量前端代码生成
- 支持复杂交互和动效实现
- 可直接嵌入 OpenClaw 工作流

### 2. 推理与执行
- 复杂任务拆解
- 按步骤执行并验证结果
- Debug 和错误修复

### 3. 多模态协同
- 与 MiniMax 视频生成能力无缝配合
- 在同一对话中完成代码+素材的整合

## 与 TOKEN Plan 的关系

M2.7 的编程能力通过 **TOKEN Plan** 统一提供，配合 MiniMax Multi-Model Toolkit，可直接在 OpenClaw 中调用：

```
请使用 miniMax Multi-Model Toolkit
通过他的 TOKEN Plan 调用海螺2.3
生成一段高质量的3D渲染风格视频
```

## 技术特点

| 特性 | 说明 |
|------|------|
| **文本生成** | 高质量文案和说明 |
| **代码生成** | HTML/CSS/JS 前端代码 |
| **多模态调用** | 内置支持图片/视频生成 |
| **上下文理解** | 理解设计要求和布局规范 |

## 应用场景

在 [[OpenClaw]] + [[MiniMax]] 网站生成工作流中：
1. M2.7 负责生成网站骨架代码
2. M2.7 协调调用海螺视频生成
3. M2.7 将视频素材整合进网页

## 关联连接

- [[MiniMax]] — 所属平台
- [[OpenClaw]] — 调用框架
- [[AI_Website_Generation_Workflow]] — 网站生成工作流
- [[Claude]] — 类似大模型（可对比）
- [[摘要-openclaw-minimax-website]] — 来源摘要