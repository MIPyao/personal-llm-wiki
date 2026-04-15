---
title: "摘要-Codex App Server"
type: source
tags: [来源, 原始文件]
sources: [raw/09-archive/Codex App Server_介绍.md]
last_updated: 2026-04-15
---

## 核心摘要
本文介绍 Codex App Server：OpenAI 为 Codex 编程代理开发的标准化通信协议，将 AI 代理的「大脑」（核心逻辑）与「身体」（客户端界面）解耦。协议通过 JSON-RPC 2.0 规范实现跨平台通信，定义项（Item）、轮次（Turn）、线程（Thread）三大对话原语，并内置技能库、审批流、Git 工作树及沙箱安全等能力。旨在让不同客户端共享同一套处理逻辑，避免重复开发。

## 关联连接
- [[Codex_App_Server]]