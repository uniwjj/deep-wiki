---
title: Genie Ontology
description: Databricks 推出的企业知识图谱构建机制——"人工定义＋自动生长"双轨制，借鉴 Google PageRank 思路通过权威性加权识别企业内最具权威的业务定义，将复杂业务首问命中率提升至 84.5%
aliases: [Genie Ontology, Databricks Ontology, 企业知识图谱, PageRank 语义排名]
tags: [ai-ml, big-data, ai-agent, concept]
sources: [2026/06/30/从Databricks产品发布会看数据平台的演进方向.html, 2026/06/30/Databricks Data + AI Summit 2026 深度回顾：Genie One、Lakebase 与 Agent 全家桶.html, 2026/06/30/Genie 之后，Databricks 真正想抢的是企业 Agent 入口.html, 2026/06/30/318| 企业级AGI：AI的真正战场.html, 2026/06/30/Databricks官方博客-Introducing Genie One Genie Ontology Genie Agents.md, 2026/10/30/《创业维艰》作者最新万字长文：AI让懂业务的人重新说了算.html, 2026/10/29/2026DACon北京站/关涛-从数据工程到知识工程：AI时代知识与本体的演进与思考.pdf, 2026/12/17/Databricks开源企业本体，让不同Agent共享一套业务知识！.html]
created: 2026-06-30
updated: 2026-12-17
---

# Genie Ontology

Genie Ontology 是 Databricks 在 2026 年 Data+AI Summit 上推出的企业知识图谱构建机制，作为其四层架构中**治理/语义层**的核心组件。它以"**人工定义＋自动生长**"双轨制构建企业知识图谱，解决 Agent 在企业数据中"确定真实来源业务知识"的难题。

## 解决的核心问题

[[databricks-genie|Databricks Genie]] 此前已指出 Data Agent 面临的三个独特挑战之一是：**确定"真实来源"业务知识**——多源信息（表元数据、公司文档、内部消息）往往过时、矛盾或被取代，Agent 必须判断最权威信息。

Genie Ontology 正是对这一挑战的产品化回应。它把散落在企业各处的业务定义、口径、术语汇聚成一张可被 Agent 查询、可被治理、可持续生长的知识图谱。

## 双轨制：人工定义 + 自动生长

| 轨道 | 职责 | 类比 |
|------|------|------|
| **人工定义** | 业务专家定义边界、审核口径、签署发布、处理争议 | 保证语义责任不丢 |
| **自动生长** | 模型负责加速候选生成、文档整理、差异发现、问题聚类 | 降低语义建模的体力成本 |

这与 [[ontological-semantic-layer|本体化语义层]] 落地路径中的判断一致：**AI 能降低语义建模的体力成本，但不能取消语义责任**。模型负责加速，人负责定义边界与审核。

## PageRank 式权威性排名

Genie Ontology 的排名机制借鉴 **Google PageRank** 思路——通过**权威性加权**识别企业内最具权威的业务定义。

PageRank 的核心思想是：一个网页的重要性取决于指向它的网页的重要性。映射到企业语义资产：一个业务定义的权威性，取决于引用/依赖它的其他业务定义、报表、流程的权威性。这使得系统能从大量相互矛盾、过时的定义中，自动浮现被企业高频引用、被核心流程依赖的"黄金定义"。

### 五大权威评分维度

Genie Ontology 从五个维度对数据源评分（authority ranking），Databricks 内部称该机制为 **OntoRank**（类 Google PageRank 的更复杂过滤器）：

| 维度 | 说明 | 权威性示例 |
|------|------|-----------|
| **来源系统权威性** | 数据定义来自何处 | Finance 部门认证的 Dashboard > 一条 Slack 消息 |
| **作者组织权威** | 谁定义了这项数据 | CFO 写的口径 > 实习生 |
| **使用频率** | 数据被查询和使用的频次 | 被广泛查询的 metric 更可信 |
| **认证资产接近度** | 是否接近已认证的数据资产 | 关联到"已认证资产" |
| **新鲜度** | 数据的更新时效 | 昨天的口径优先于半年前 |

## 数据源：从活的数据资产提取

Genie Ontology 是一个**自进化的动态知识图谱**，自动从以下来源提取和更新业务知识：

- 数据表结构（Schema）
- 仪表盘和查询历史
- 数据管道定义
- 企业应用（Jira、Slack、Google Drive、Confluence、SharePoint 等 **50+ 应用**）
- 业务术语和指标定义

传统企业 AI Agent 依赖文档嵌入（Embedding）检索上下文，但文档往往过时、不完整、与最新数据脱节。Genie Ontology 直接**从活的数据资产中提取上下文**，使 Agent 回答准确性大幅提升，同时 Token 消耗显著降低。Genie One 不是在猜测答案，而是从经过治理的企业数据中推导出答案。

> 官方表述（Databricks 博客，2026-06-16）：Genie Ontology 是"**无需人工策展或单独权限系统**"的自动上下文层——它从最高权重来源回答，并强制执行源原生权限，只显示用户有权访问的内容。官方将其定位为解决"当 AI 找不到所需信息时，它会用推断填补空白"这一核心问题。

## 关键数据

据 Databricks 官方公布数据（内部 28 题真实业务问题集基准，2026 年 6 月）：

- Genie Ontology 机制可将**复杂业务首问命中率提升至 84.5%**
- 作为对照，最强的通用编码 Agent 在企业数据问题上首次回答准确率仅为 **52.4%**，且 Genie One 响应速度快 2 倍

## 风险与局限（重要平衡视角）

Genie Ontology 是 [[databricks-agent-control-plane|Databricks Agent 控制面]]中最值得跟踪、也最需验证的产品假设。其优势是 Databricks 掌握数据工程、数据资产、MLflow、Unity Catalog 和 AI/BI 入口，能看到很多上下文来源。

但风险明显：**企业里真正麻烦的业务语义，很多并不天然存在于表、SQL、dashboard 和文档里，而是在流程、组织、审批、Excel、邮件、会议和行业规则里**。自动抽取可以加速起步，但能否长期维护一个可信 ontology，仍然要看企业愿不愿意把业务定义、认证资产、owner、质量规则和变更流程持续纳入 Databricks。

对 Genie Ontology 的判断要降一档：它已清楚表明 Databricks 要抢业务语义入口，但还不能证明它已解决企业语义治理。真正要看后续有没有更多产品文档、API 边界、客户案例和跨系统治理实践。详见 [[databricks-agent-control-plane]]。

## 成熟度评估：当前处于 5-6 级

SiliconANGLE 用 [[enterprise-agi-framework|本体成熟度模型（1-9级）]]评估 Genie Ontology 当前大致处于 **5 到 6 级**——从诊断智能（预测分析）向智能体协调（企业知识图谱）过渡。

- **当前优势是语义协调**（描述性本体）——帮助企业就不同用户、仪表板、指标和领域的数据含义达成一致。它通过将智能体植根于企业语义中来帮助它们**准确回答问题**。
- **尚未达到可执行本体**——完整的智能系统必须表示类型化对象、行动、前提条件、效果、工作流、实时状态和政策约束，才能让智能体不仅回答问题而是**自信地采取行动**。

**关键判断：从 5-6 级到 7 级（语义行动层）及以上的跳跃不能仅通过自下而上推断实现。** 自下而上推断适用于结构（实体、关系、词汇、常用指标），但无法可靠指定运营逻辑和权威规范。行为显示发生了什么，不能完全定义需要什么。要达到更高层级，必须结合明确教学、业务流程建模、治理和人在回路验证。详见 [[enterprise-agi-framework]]。

## 安全内嵌

通过 [[databricks-2026-summit|Unity Catalog]] 的**强制权限继承**，Genie Ontology 实现"安全内嵌"——语义资产的权限不是外挂的访问控制，而是随资产定义一并继承和约束。这与 [[ontological-semantic-layer]] 中"把权限从数据权限升级到语义权限"的方向一致：从"能看到哪些表/字段"升级到"能看到哪些对象、关系、指标、归因解释、行动建议"。

## 在四层架构中的位置

Genie Ontology 位于 Databricks 四层架构的**治理/语义层**，与 [[databricks-2026-summit|Unity AI Gateway]] 并列：

- **Unity Catalog** — 统一数据与 AI 资产目录（权限管理、分级分类、数据质量、版本管理）
- **Unity AI Gateway** — 运行时治理（策略执行、路由、安全防护、成本控制）
- **Genie Ontology** — 语义资产（业务术语、知识抽取、LLM 辅助生长）

三者共同构成"统一数据与 AI 资产目录与运行时控制"平面。

## 五层架构栈（DACon 2026 引用的官方分层）

关涛在 DACon 2026 北京站引用了一张 Genie Ontology 的架构栈图——"从原始数据到对话式答案，五个协作的层"：

| 层 | 内容 | 一句话 |
|----|------|--------|
| L5 Compound AI | Routing · SQL generation · Visualization · Clarification · Summarization | 每个子任务挑合适的模型，而不是一次巨型 LLM 调用 |
| L4 Genie Space | Topic scope · Instructions · Trusted assets · Benchmarks · Feedback loop | 一个有焦点、被评估的对话式产品 |
| L3 Business Semantics | Metric Views · Named entities · Relationships · Certified assets | 指标定义一次，BI 与 AI 复用 |
| L2 Unity Catalog | Schemas · Columns · Tags · AI descriptions · Lineage · Permissions | 面向所有下游消费者的统一治理 |
| L1 Data Platform（Lakehouse） | Delta tables · Storage · Lineage · Query history | 单一物理真相，无需搬迁数据 |

注脚是 "Each layer is independently useful — together they form the Genie Ontology"：**每层可单独用，合起来才是 Genie Ontology。**

## 在五条路线中的位置

关涛的横向对比把 Genie 归为**混合模型**（结构化 Semantic + 企业知识片段），并给出两条判断：**排序不等于验证**——难以表达非可加、基数等需要强契约的约束；**适合补齐长尾上下文，认证真值仍需语义内核**。它处在"强保证 ↔ 高灵活"轴上偏"高灵活"的一端。详见 [[ontology-five-routes]]。

## 行业意义

Genie Ontology 是"**语义资产正在取代数据资产成为核心**"这一趋势的典型实例——从"黄金记录"到"黄金上下文"的转变。高质量、可被自动理解与持续生长的语义资产，正在取代原始数据成为企业的差异化竞争壁垒。

## 2026-12：Unity Ontology

2026-12-16，Databricks 发布 [[unity-ontology|Unity Ontology]]，延续 Genie Ontology 的「人工定义 + 自动生长」双轨设计，并把两类知识命名为 **Modeled Knowledge / Learned Knowledge**：

- **人工建模组件**：Domains（业务领域与维护责任）、Pages（业务术语、指标含义、流程规则与已审核知识）、Metric Views（指标定义与计算逻辑）。
- **OntoRank 的五类信号**：知识来源、资产认证状态、贡献者专业性、使用情况、时效性（排序公式与权重原文未给）。
- **可读写的 MCP 工具**：`ontology_search` / `ontology_get_asset_info` / `ontology_list_domains` 负责读，`ontology_submit_feedback` / `ontology_create_page` 负责写；写只到「待审核草稿」，正式发布仍由有权限的人负责，MCP 只读模式下两个写工具不可用。
- **权限继承**：Ontology Snippets 继承 Unity Catalog 源资产权限，Pages / Domains / Metric Views 也纳入 Unity Catalog 治理；每次检索按调用用户或服务主体的权限执行。

同日 Ontology Manager 正式 GA；首版实现纳入 Unity Catalog OSS 开源（不含交互式关系 / Action 建模，RDF、OWL、OKF、Ossie 导入导出列为后续方向）。**2026-11-11 的 Databricks × Turing 联合评测**中，Genie + Genie Ontology 的任务通过率 91%、平均耗时 100.3 秒、平均 Token 431,829（Frontier Agent A：45% / 434.6 秒 / 889,019；Frontier Agent B：58% / 306.5 秒 / 1,051,070）——原文提醒这是完整 Agent 系统的比较，不是隔离本体变量的消融实验。详见 [[unity-ontology]]。

## 相关页面

- [[databricks-2026-summit]] — Databricks 2026 四层架构变革，Genie Ontology 所在的治理/语义层
- [[databricks-agent-control-plane]] — Databricks Agent 控制面战略，Genie Ontology 是语义中枢（含风险视角）
- [[databricks-genie]] — Databricks Genie，Genie Ontology 解决其"真实来源业务知识"挑战
- [[ontological-semantic-layer]] — 本体化语义层，Genie Ontology 的概念源头与理论框架
- [[ontology]] — 本体论五要素框架，知识图谱的理论基础
- [[enterprise-agi-framework]] — 企业级 AGI 框架，用本体成熟度模型评估 Genie Ontology 处于 5-6 级
- [[ai-governance]] — AI 治理，Unity Catalog 强制权限继承的治理框架
- [[dataagent-semantic-layer]] — DataWorks DataAgent 语义层的实物实现，同类产品对照
- [[sora-system-of-record-for-agents]] — SORA 四问中的"它意味着什么"，Genie Ontology 是这一问的答案
- [[ontology-five-routes]] — 知识建模的五条路线，Genie 在"保证 ↔ 自由"轴上的位置
- [[unity-ontology]] — 2026-12-16 的下一代：Modeled Knowledge 组件、五种 MCP 读写工具、Unity Catalog 权限继承与 Unity Catalog OSS 开源
