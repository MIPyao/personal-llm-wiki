---
title: "Three-Layer Architecture"
type: concept
concepts: []
tags: [architecture, system design]
sources: [raw/03-transcripts/Anthropic：模型在变、harness在变，Agent架构如何保持稳定.md, raw/03-transcripts/Karpathy's LLM Wiki - Full Beginner Setup Guide - YouTube.md]
last_updated: 2026-04-15
---

## 定义
三层架构是将 LLM Agent 系统解耦为三个独立层次：源文件层、Wiki 层和模式层，各层职责明确、接口稳定，支持独立演进。

## 层级结构

### 1. 源文件层（Source Layer）
- **特性**：只读、不可变
- **内容**：原始文档（PDF、文章、笔记等）
- **职责**：提供事实依据，作为系统真相来源
- **示例**：`raw/` 目录下的所有文件

### 2. Wiki 层（Knowledge Layer）
- **特性**：AI 维护、动态演化
- **内容**：结构化 Markdown 文件，包含概念、实体、摘要
- **职责**：知识组织、关联、合成与查询
- **示例**：`wiki/` 目录下的索引、实体页、概念页

### 3. 模式层（Schema Layer）
- **特性**：规则定义、接口契约
- **内容**：配置文件（如 CLAUDE.md），定义系统行为
- **职责**：指导 AI 如何处理新信息、遵循格式规范
- **示例**：`.obsidian/claude.md` 或项目根目录配置

## 设计原则

### 职责分离
- 每层专注单一责任
- 上层依赖下层服务，不侵入下层实现

### 接口稳定
- 层间接口（API）保持长期稳定
- 允许各层内部实现自由演进

### 可扩展性
- 新增功能时优先扩展内部实现
- 避免修改接口导致连锁修改

## 类比：操作系统
- **源文件层** ≈ 磁盘数据（持久存储）
- **Wiki 层** ≈ 文件系统（组织管理）
- **模式层** ≈ 系统调用接口（稳定契约）

## 实践价值
- **故障隔离**：单层问题不影响整体
- **技术迁移**：可替换实现而不改变契约
- **团队协作**：明确分工边界