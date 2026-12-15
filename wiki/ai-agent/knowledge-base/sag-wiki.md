---
title: SAG-Wiki：本地知识库与 Agent 接入
description: Zleap AI 的开源本地知识库，以 SAG2 为核心检索——原文件保留、SQLite 存位置与索引、文件监听增量更新、CLI 与桌面共享本机服务，并通过 Skill 接入 Claude Code / Codex / OpenCode；与 LLM Wiki、向量 RAG 的分工
aliases: [SAG-Wiki, SAG Wiki, SAG知识库]
tags: [ai-agent, tool, practice]
sources: [2026/12/15/SAG-Wiki-README-CN.md, 2026/12/15/SAG-Wiki-架构设计.md, 2026/12/15/SAG2-Embedding-Free-Multi-Hop-Retrieval-with-BM25-and-Decision-Models.html, 2026/12/15/SAG2-Benchmark-README-CN.md]
created: 2026-12-15
updated: 2026-12-15
---

# SAG-Wiki：本地知识库与 Agent 接入

SAG-Wiki 是 Zleap AI 的开源本地文件知识库，面向个人与 Agent；核心检索方案是 [[sag2|SAG2]]。它把“本地文件可搜、可引用、可被 Agent 使用”作为产品目标：添加一个文件夹即可建立索引，快速搜索不需要模型，需要语义检索时再配置决策模型，问答时再配置回答模型。

## 产品能力

- 本地文件夹接入；快速搜索、引用问答、Markdown 编辑、HTML 预览、文档关联探索；终端也能搜索。
- PDF、Office、EPUB、CHM 等内置转换；图片识别与音视频转写是按需组件；Office 可选“仅提取文字”。
- 导入聊天和笔记：Claude Code、Codex、Evernote、Google Keep、Apple Notes（macOS）；在线来源包括飞书、Notion、语雀、GitHub、GitLab、钉钉文档、腾讯 ima、RSS/Atom；Apify 可按需导入网页或结构化结果。
- CLI（npm 包 `@zleap-ai/sag`）与桌面端；桌面端和随附 CLI 的发布产物不要求安装 Node.js、Python 或 Rust（通过 npm 安装 CLI 需要 Node.js 18+）；通过 Skill 接入 Claude Code、Codex、OpenCode。
- 原文件保留在用户目录；索引、文件监听、检索缓存和模型客户端由本机服务统一管理。SAG-Wiki 开源（MIT），外部模型服务费用取决于所选服务商。

## 本地存储与索引

架构文档给出的关键设计：

- **原文件不动**：添加目录后，原文件仍在原位置；删除目录只清理索引与接入关系。
- **SQLite 存元数据与位置**：路径、文件名、修改时间、大小、哈希；切片的标题、字节范围、行列位置。
- **全文检索不存正文副本**：FTS5 使用 `content=''` 保存词项与索引；检索命中后按位置回读原文件并校验哈希。文件变化时提示重新索引，避免旧位置指向新正文。
- **增量与监听**：未变化的文件跳过处理；文件监听把后续变更合并为增量任务；索引版本变化使相关缓存失效。
- **文档转换**：Markdown、文本、RTF、Office、表格、EPUB、CHM、文本型 PDF 默认进入索引；代码/配置文件按类型设置；OCR 与不支持的格式可安装 Docling 等组件，转换结果放在 `.sag-converted`。
- **默认切片**：正文约 512 字符，保留完整句子；代码保留完整行；相邻片段约 80 字符重叠；保留标题路径。切片长度可在检索设置中调整。

## 检索与 Agent 使用

- **快速搜索**：本地 FTS5 BM25，按文件合并命中并分页；每页 20 个文件；不调用模型。
- **SAG2 语义检索**：BM25 召回 → Jev 判断证据 → 词项扩展 → 后续检索；每轮按相关性分数排序。候选超出单次模型预算时分批处理。桌面端最多展示 100 个文件。
- **引用问答**：回答模型按需调用内置 `search`、`list`、`read`、`grep` 或外部 MCP 工具；工具结果带稳定来源编号，答案引用对应原文。
- **Agent 接入**：CLI 可作为独立工具使用，也可与桌面端共用知识库；安装 Skill 后，Agent 可在当前项目添加文件夹、检查索引、检索和核对来源。

## 与 LLM Wiki、向量 RAG 的分工

官方文档把 SAG-Wiki、LLM Wiki、典型向量 RAG 放在同一张对比表里：

| 维度 | SAG-Wiki | LLM Wiki | 典型向量 RAG |
|---|---|---|---|
| 开始使用 | 添加本地文件夹 | 让 Agent 阅读资料并维护 Wiki 页面 | 导入文档、切片并建向量索引 |
| 建库依赖 | 不调用 LLM，无需 Embedding | LLM 生成/维护摘要、页面与链接 | Embedding 模型生成文档向量 |
| 检索内容 | 原始文档，保留段落位置 | 模型整理后的 Wiki 页面 | 已建索引的文档切片 |
| 文件更新 | 监听本地文件，增量更新索引 | 让 Agent 更新相关页面 | 更新受影响的切片与向量 |
| 查找信息 | SAG2 跨文件精准检索 | 阅读和查询已整理的页面与链接 | 向量相似度召回，可配合重排 |
| 日常使用 | 桌面搜索、引用问答、文档编辑、关联探索 | Agent 工作流与 Markdown 编辑器 | 取决于具体应用 |
| Agent 接入 | CLI 与可安装 Skill | 通过指令维护和读取 Wiki | 应用特定的工具或 API |

工程上可以把两者组合为“冷热分层”（工程判断，不是 SAG2 论文结论）：

- **冷记忆 / 事实底座**：SAG2 / SAG-Wiki 负责原始文件、代码、PDF、笔记、聊天记录的全量索引；建库不调用模型、随文件变化增量更新、检索结果可回原文。
- **热记忆 / 认知层**：[[llm-wiki-concept|LLM Wiki]] 负责摘要、概念页、项目全景、双链、别名与常见结论；它的全局视角与同义词处理，可以补 SAG2 的首轮词法盲区。
- **路由**：先查 Wiki 理解全局；需要证据或长尾资料时下钻 SAG2；把 Wiki 的别名、术语、项目代号带进检索；用 2–3 组中英文关键词做受限查询扩展，减少首轮 BM25 漏召（实践建议，不是 SAG2 的功能）。
- **回写**：SAG2 返回的证据如果沉淀出高频结论，再由 Agent 蒸馏进 Wiki；不要把全部原文搬进 Wiki，避免为不常用文件支付编译成本。

这条分工与 [[rag-vs-llm-wiki|编译时产物 vs 运行时手段]] 的口径一致：Wiki 是编译时产物，SAG2 是运行时证据检索。

## 成本、隐私与边界

- **语义检索依赖决策模型**：默认 Jev 是托管服务，权重未公开；SAG-Wiki 可选择“自定义”并填写本地决策模型地址与鉴权方式。全本地部署需要本地决策模型及相应硬件/工程投入。
- **数据流**：原文件保留在本机；深入检索与问答会把所需的问题、文档片段或上下文发送给用户配置的服务。要求“数据不出域”时，需要把相关模型也部署在本地。
- **索引速度口径**：“百万字约 200 ms”指文字索引，不含文档转换、OCR 和表格识别；整份 PDF 的完成时间取决于前置处理。
- **召回边界**：SAG2 依赖词法桥，跨语言/同义改写/纯概念关联可能漏召；SAG2 的局限（查询成本累积、词法桥失败等）见 [[sag2|SAG2]]。
- **问答不是检索的全部**：检索给出证据；答案质量取决于回答模型、context 组装与引用核对。

## 相关页面

- [[sag2]] — 核心检索方法：隐式超图、查询时决策模型与多跳扩展
- [[llm-wiki-concept]] — 编译式知识库
- [[rag-vs-llm-wiki]] — 编译时产物 vs 运行时手段
- [[knowledge-retrieval-paradigms]] — RAG / GraphRAG / LLM Wiki 三代范式
- [[graphrag]] — 预建图对照
- [[super-agent]] — Personal Agent 的持续在线形态
- [[ai-agent/knowledge-base/index|知识库与 RAG]]
