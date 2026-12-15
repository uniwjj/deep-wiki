---
title: 知识库与 RAG
description: LLM Wiki 概念、开源实现、RAG 对比、SAG2 无嵌入检索——AI 驱动的个人/团队知识库方案
aliases: [knowledge-base, 知识库索引]
tags: [ai-agent, meta, summary]
sources: [2026/05/10/lint-stub.md]
created: 2026-05-18
updated: 2026-12-15
---

# 知识库与 RAG

AI 驱动的知识库方案与 RAG 技术，共 34 篇。

## 范式总览

- [[knowledge-retrieval-paradigms]] — 知识检索三代范式（RAG/GraphRAG/LLM Wiki）
- [[rag-vs-llm-wiki]] — RAG vs LLM Wiki 对比（Karpathy 五代演进视角）
- [[sag2]] — SAG2：Embedding-Free 多跳检索（SQLite FTS5 + 查询时决策模型；不建向量/图）
- [[sag-wiki]] — SAG-Wiki：本地文件知识库与 Agent 接入（SAG2 核心检索；CLI/Skill）
- [[legacy-business-knowledge-foundation]] — 存量业务的知识底座：知识五分类、权威事实来源锚定、三个坎（2026-09 天猫技术团队观点文章）
- [[software-as-crystallized-knowledge]] — 软件是被固化的知识：TBox/ABox 视角下软件与知识底座的关系（2026-09 同源文章）

## 本体与语义层

- [[open-semantic-interchange]] — OSI 开放指标标准：语义层作为 Agent 契约语言（2026-08 论坛）
- [[nvidia-auto-ontology]] — NVIDIA Auto-Ontology：开源语义层框架，Generate/Certify/Answer 三段式与三条路线对位（2026-11 内部竞品调研）
- [[ontology-driven-knowledge-engineering]] — 本体驱动知识工程：企业智能办公 Agent 的地基（2026-08 论坛）
- [[finance-testing-ontology]] — 金融测试本体工程：测试工艺 × 分层本体与 Test IR 编译式案例生成（杨冬瑞，DACon 2026）
- [[ontology-five-routes]] — 知识建模的五条路线：Palantir / Semantic View / Ossie / Genie / Agent Memory 的七维对比与"保证换自由"轴（关涛，DACon 2026）
- [[data-to-knowledge-engineering]] — 从数据工程到知识工程：概念地图与五条公理、五种表达形态、两个蒸馏案例与四条架构共识（关涛，云器科技，DACon 2026）
- [[data-to-knowledge-guide]] — 同一演讲的白话导读：为什么读不进去、因果链、术语对照、五条路线怎么选起点、15 分钟重看路线
- [[knowledge-eco-loop]] — Eco-loop：知识在使用中被持续生产（Trace → 蒸馏 → 评估 → 认证 → 服务）

## 文档解析与知识供给

- [[unstructured-document-parsing]] — 非结构化文档解析与样式还原：从 RAG 知识供给到 PDF→Docx（360 常鸿宇，DACon 2026）
- [[qcc-document-parsing]] — 企查查智能文档解析：表格识别、VLM 幻觉修正与解析加速（陈汝龙，DACon 2026）

## LLM Wiki 体系

- [[llm-wiki-concept]] — LLM Wiki 核心概念
- [[llm-wiki-six-layer]] — 六层架构设计
- [[llm-wiki-implementations]] — 开源实现对比
- [[taobao-live-data-llm-wiki]] — 直播数据 LLM Wiki 实践：数仓知识的编译流水线、8 节点关系图与三步检索栈（大淘宝技术，2026-11）
- [[livex-wiki]] — LiveX Wiki：面向 Coding Agent 的业务知识库——域/场景/共享知识建模、层次索引 + Agentic Search、Git 治理（大淘宝直播互动，2026-11）
- [[openviking]] — OpenViking 工程级知识操作系统
- [[llm-wiki-applications]] — 应用场景
- [[llm-wiki]] — LLM Wiki 总览

## GraphRAG 与记忆

- [[graphrag]] — 第二代 GraphRAG / LightRAG
- [[storm]] — STORM 主动研究模式
- [[mem0]] — 记忆层
- [[paozi-ai-knowledge-memory]] — 狍子AI 记忆工程与知识工程：结构化数仓四步流水线与图谱治理（2026-08 论坛）

## Karpathy 实践

- [[knowledge-base-karpathy-guide]] — Karpathy 知识库指南
- [[knowledge-base-karpathy-practice]] — 实践篇
- [[karpathy-agent-obsidian-os]] — Agent + Obsidian 操作系统

## Obsidian 生态

- [[obsidian-claudian]] — Obsidian Claudian 插件
- [[obsidian-second-brain]] — Obsidian 第二大脑

## 综合对比

- [[ai-knowledge-base]] — AI 知识库方案对比

## 相关页面

- [[ai-agent/index]]
- [[ai-agent/context-eng/index]]
