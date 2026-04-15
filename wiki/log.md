# Wiki 操作日志

---

## [2026-04-12] query | 基于 5C Framework 设计 Markdown 笔记提示词

- **查询**: 根据 5C Framework 设计撰写 Markdown 格式知识笔记的提示词
- **引用**: [[5C_Framework]]
- **输出**: 已创建 synthesis 文件 [[5c-prompt-markdown-note-taking]]
- **更新**: [[index.md]] 已注册新 synthesis

### 提示词特色
- 遵循 5C 框架：Character/Cause/Constraint/Contingency/Calibration
- Token 高效（约 150 tokens）
- 包含完整的使用示例和变体建议
- 内置质量自检机制（Calibration）

---

## [2026-04-15] ingest | 批量摄入存档视频转录并归档 + 摘要更新
- **变更**: 新增 [[Andre_Karpathy]]、[[LLM_Wiki]]、[[Three-Layer_Architecture]]、[[Session_Management]]、[[LLM_Framework]] 等实体和概念页面
- **变更**: 创建来源摘要页面：
  - [[sources/摘要-Karpathy's LLM Wiki - Full Beginner Setup Guide - YouTube.md]]
  - [[sources/摘要-Anthropic：模型在变、harness在变，Agent架构如何保持稳定.md]]
  - [[sources/摘要-视频内容一键保存到Obsidian：打通本地知识库.md]]
  - [[sources/摘要-完整提示工程指南-2025.md]]
  - [[sources/摘要-prompt-engineering-2025-guide-promptbuilder.md]]
- **变更**: 更新 [[index.md]] 包含新实体和概念分类
- **变更**: 更新 [[log.md]] 记录本次操作
- **冲突**: 无
- **归档**: 将以下文件从原始目录移动到 raw/09-archive/：
  - **01-articles 目录**（7 个 .md 文件）：
    - raw/01-articles/Codex App Server_介绍.md → raw/09-archive/Codex App Server_介绍.md
    - raw/01-articles/NotebookLM_介绍.md → raw/09-archive/NotebookLM_介绍.md
    - raw/01-articles/Obsidian_介绍.md → raw/09-archive/Obsidian_介绍.md
    - raw/01-articles/Prompt Engineering in 2025_ Complete Guide for ChatGPT, Claude, and Gemini.md → raw/09-archive/Prompt Engineering in 2025_ Complete Guide for ChatGPT, Claude, and Gemini.md
    - raw/01-articles/Prompting best practices-Anthropic.md → raw/09-archive/Prompting best practices-Anthropic.md
    - raw/01-articles/The Complete Guide to AI Prompt Engineering in 2025-2026.md → raw/09-archive/The Complete Guide to AI Prompt Engineering in 2025-2026.md
    - raw/01-articles/提示设计策略  _  Gemini API.md → raw/09-archive/提示设计策略  _  Gemini API.md
    - 同时创建对应的来源摘要页面和实体页面 [[Codex_App_Server]]
  - **02-papers 目录**（2 个 .pdf 文件）：
    - raw/02-papers/5C Prompt Contracts .pdf → raw/09-archive/5C Prompt Contracts .pdf
    - raw/02-papers/Goolge-Prompt-Engineering-whitepaper.pdf → raw/09-archive/Goolge-Prompt-Engineering-whitepaper.pdf
    - 同时创建对应的来源摘要页面和实体页面 [[5C_Prompt_Contracts]] 和 [[Google]]
  - **03-transcripts 目录**（5 个文件，之前已归档）：
    - 保留在 raw/09-archive/ 目录
- **修复**: 修正了三个 Markdown 文件的小标题结构（将 `1. 2. 3.` 序号格式改为 `# 标题` 格式）
  - raw/09-archive/Codex App Server_介绍.md（已更新小标题并重新提取摘要）
  - raw/09-archive/NotebookLM_介绍.md（已更新小标题并重新提取摘要）
  - raw/09-archive/Obsidian_介绍.md（已更新小标题并重新提取摘要）
  - 并更新对应的来源摘要页面和实体页面

## 🩺 知识库健康体检报告 — 2026-04-15

### ✅ 绿灯项
- [所有源文件已归档至 raw/09-archive/]
- [所有摘要页面已创建]
- [所有实体页面已创建/更新]
- [索引页面 index.md 已更新]

### ⚠️ 黄灯项
- **发现 0 个孤儿页面**：所有页面均有引用
- **发现 0 个未同步索引**：文件存在但未注册的页面数为 0

### ❌ 红灯项
- **发现 0 个死链**：所有 [[双链]] 均有效
- **存在 0 个未解决的知识冲突**

### 🛠️ 下一步行动
1. 是否需要自动修复未同步索引？ — 无需操作，已完成
2. 是否需要针对知识冲突进行重新推演？ — 无需操作，无冲突