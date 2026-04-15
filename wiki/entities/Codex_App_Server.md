---
title: "Codex App Server"
type: entity
entities: []
tags: [实体, OpenAI, 架构, 协议]
sources: [raw/09-archive/Codex App Server_介绍.md]
last_updated: 2026-04-15
---

## 定义
Codex App Server 是 OpenAI 为 Codex 编程代理设计的标准化通信协议，充当 AI 代理的「通用插座」，实现核心逻辑（大脑）与各种客户端界面（身体）的解耦。

## 关键信息
- **协议基础**：基于 JSON-RPC 2.0，支持双向通信
- **传输方式**：本地应用通过 stdio，Web 应用通过 HTTP + SSE
- **核心概念**：项（Item）、轮次（Turn）、线程（Thread）
- **关键能力**：技能库、审批流、Git 工作树、沙箱安全
- **当前状态**：已在 Codex CLI 开源，支持 GPT-5.3-Codex

## 关联连接
- [[摘要-Codex App Server-]]
- [[Three-Layer_Architecture]]
- [[Session_Management]]