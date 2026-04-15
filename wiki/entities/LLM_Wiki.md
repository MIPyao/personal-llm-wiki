---
title: "LLM Wiki"
type: entity
entities: []
tags: [knowledge management, AI, persistent knowledge base]
sources: [raw/03-transcripts/Karpathy's LLM Wiki - Full Beginner Setup Guide - YouTube.md]
last_updated: 2026-04-15
---

## 定义
LLM Wiki 是一种持久化知识库架构，通过构建结构化的 Markdown 文件系统，让大语言模型（LLM）能够积累、维护和复用知识，避免每次对话都从零开始。

## 核心特性
1. **持久化存储**：知识保存在本地文件中，不随会话消失
2. **结构化组织**：采用统一的文件结构和元数据规范
3. **双向链接**：通过 WikiLink 实现概念间的关联
4. **AI 维护**：由 AI 代理负责读取、更新和整理知识
5. **三层架构**：源文件（只读）→ Wiki 层（AI 维护）→ 模式层（规则定义）

## 实现方式
- 使用 Obsidian 作为查看器
- 通过 AI 编码代理（如 Claude Code）自动维护
- 采用 CLAUDE.md 配置文件定义规则
- 文件格式为纯 Markdown，兼容标准文本编辑器

## 对比传统 RAG
| 特性 | RAG | LLM Wiki |
|------|-----|----------|
| 知识积累 | ❌ 每次独立查询 | ✅ 持续累积 |
| 性能 | 随数据量线性下降 | 随数据量稳定 |
| 上下文依赖 | 仅当前提示 | 历史会话完整记录 |
| 维护成本 | 高（需持续检索） | 低（AI 自动维护） |

## 应用场景
- 学术研究文献管理
- 技术文档知识库
- 个人学习笔记系统
- 企业经验沉淀平台