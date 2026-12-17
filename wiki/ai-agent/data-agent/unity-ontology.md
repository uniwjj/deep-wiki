---
title: Unity Ontology
description: Databricks 2026-12-16 发布的企业本体——Learned/Modeled 双轨知识、五种 MCP 读写工具与 Unity Catalog 权限继承；首版随 Unity Catalog OSS 开源，Genie 在联合评测中 91% 通过率
aliases: [Unity Ontology, Databricks Unity Ontology, Unity Catalog Ontology, Unity Ontology MCP]
tags: [ai-agent, big-data, concept, tool]
sources: [2026/12/17/Databricks开源企业本体，让不同Agent共享一套业务知识！.html]
created: 2026-12-17
updated: 2026-12-17
---

# Unity Ontology

Unity Ontology 是 Databricks 于 2026-12-16 发布的**企业本体（enterprise ontology）**：把业务定义、指标口径、计算规则和相关知识组织为一份可被不同 Agent 共享的上下文。它延续了 [[genie-ontology|Genie Ontology]] 的「自动学习 + 人工建模」双轨设计，并把本体放进 Unity Catalog 内治理。**同日，首版实现纳入 Unity Catalog OSS 开源，Ontology Manager 正式 GA；Databricks 还宣布获得 40 亿美元战略融资，重点投入 Genie 和 Unity Ontology。**

## 要解决的问题：Context 孤岛

财务、营销、运营部门各自维护 Prompt、Skill 和 Memory：同一个指标被反复定义，同一条业务规则被反复学习。原文举例——同一家企业里，财务 Agent 与营销 Agent 都能访问数仓、都能正确生成 SQL，但对「活跃客户」的理解可能完全不同：财务关注实际发生交易的客户，营销关注近期产生互动的客户。**一个部门修正了指标定义，其他部门的 Agent 未必能同步获得这一变化。**

Databricks 在发布中援引其 AI Index 数据：**75% 的企业使用两种及以上 AI 模型或 Agent Harness，50% 使用三种及以上**。该指数基于使用 Unity Gateway 的企业数据。原文称，多模型、多 Agent 的部署方式会加重知识重复建设、业务口径冲突和权限管理的复杂度。

## 评测：Genie + Genie Ontology vs 两个 Frontier Agent

2026-11-11，Databricks 与 Turing 联合公布了企业 Data Agent 评测：模拟一家英国能源供应商的数据环境，包含数百张数据表（最大的表约 1.2 亿行），保留 Notebook、Dashboard、历史 SQL、文档以及不同版本的分析资产；三个 Agent 在同一个 Databricks 工作空间中，针对每项任务分别运行 5 次。

| 系统 | 任务通过率 | 平均耗时 | 平均 Token 消耗 |
|---|---:|---:|---:|
| Genie + Genie Ontology | 91% | 100.3 秒 | 431,829 |
| Frontier Agent A | 45% | 434.6 秒 | 889,019 |
| Frontier Agent B | 58% | 306.5 秒 | 1,051,070 |

- 原文解释：Genie 可以直接利用本体中已经沉淀的业务定义和计算规则；另外两个 Agent 使用的工具集不包含 Genie MCP，需要在执行过程中重新发现相关业务知识。Genie 的 Token 消耗不到另外两个 Agent 的一半。
- **原文明确限制**：这项实验比较的是完整 Agent 系统，而非单独改变本体配置的消融实验，不能将全部性能差异归因于 Ontology。

## 两类知识：Learned + Modeled

Unity Ontology「延续了 Genie Ontology 的设计」，将企业知识分为两类：

| 轨道 | 来源 | 如何沉淀 |
|---|---|---|
| **Learned Knowledge**（自动学习的知识） | 历史 SQL 里的退款排除规则、Dashboard 里正式收入指标的计算逻辑、Notebook 中的清洗与关联方式等日常数据资产 | 组织为可复用的 **Ontology Snippets**，并保留与原始资产之间的联系 |
| **Modeled Knowledge**（人工建模的知识） | 业务专家与数据工程师 | **Domains**、**Pages**、**Metric Views** |

- **Domains**：按财务、营销、供应链等业务领域组织知识与数据资产，并划分维护责任。
- **Pages**：记录业务术语、指标含义、流程规则和经过审核的专业知识。
- **Metric Views**：把指标定义与计算逻辑封装为可复用的语义模型。
- 例：财务团队用 Page 记录收入确认规则，用 Metric View 定义指标的具体计算方式，再把相关知识与资产归入财务 Domain。

原文提醒：**自动提取的知识并不天然正确**——被废弃的 Dashboard、一段临时分析 SQL，都可能包含失效或不准确的业务规则。因此还需要上述三个组件管理人工建模的知识。

当自动学习的知识与人工定义冲突时，**OntoRank** 排序机制会综合考虑**知识来源、资产认证状态、贡献者的专业性、使用情况和时效性**等信号，在选择相关上下文时优先考虑经过治理的业务定义。这与单纯依赖语义相似度检索文档有明显区别：Agent 不仅要找到相关信息，还要判断哪条信息在当前业务场景下更值得信任。

> 图4（Genie Ontology 整体架构）的层次：上层是 Genie（ONE / AGENTS / CODE）、Agent Bricks、Any Agent/Client/App（经 Genie MCP）；中层是 Genie Ontology 的 Learned knowledge 与 Modeled knowledge，由 **Authority / Relevance / Permissions** 三个维度连接 OntoRank，下接 Genie Search（AI Enterprise Search）；底层是 Unity Catalog 与 Unity Gateway；数据来源分四类——Lakehouse Data、Federated Data、Workspace Assets、Business Apps and Knowledge Systems。

## MCP：五种工具，Agent 既能读也能回写

此前，外部 Agent 已经可以通过 Genie MCP 利用 Genie Ontology 中的企业上下文。Unity Ontology 的变化，是用专门的 MCP 工具开放**本体自身的检索与知识贡献能力**——企业不必为所有 Agent 采用相同的底层模型或 Harness。

| MCP 工具 | 核心作用 |
|---|---|
| `ontology_search` | 检索相关业务知识 |
| `ontology_get_asset_info` | 获取 Page 或数据资产的详细信息 |
| `ontology_list_domains` | 查询有权访问的业务领域 |
| `ontology_submit_feedback` | 提交知识使用情况与有效性反馈 |
| `ontology_create_page` | 创建待审核的知识草稿 |

前三种工具负责获取知识，后两种让 Agent 参与知识的持续维护。

- **示例**：分析师要 Agent 计算上一季度 EMEA 地区的净收入留存率（NRR）。Agent 先检索 Unity Ontology，找到财务部门认可的 NRR 定义、对应的 Metric View 和区域过滤规则。其中「EMEA 的划分依据是客户账单所在国家，而非销售人员所属区域」这类业务规则，通常无法只凭数据库 Schema 推断出来。
- 图5 的四步流程：用户提问 → Agent 经 MCP 调 Unity Ontology（`ontology_search("NRR in EMEA")`，结果按 OntoRank 排序）→ 用户得到符合财务口径的答案 → Agent 用 `ontology_create_page` 与 `ontology_submit_feedback` 回写。配图列出的三条返回结果：Page「NRR excludes one-time services revenue」、Snippet「Board-reported NRR is sourced from finance.metrics.nrr metric view」、Snippet「EMEA means billing_country, not sales_territory」；示例答案为 EMEA NRR 112%（图中示例数据）。
- **回写路径**：Agent 通过反馈接口记录哪些知识被实际采用、是否有帮助；分析师补充的新规则（如「第二季度之后的比较排除已剥离的比荷卢地区业务实体」）可以保存为 Page 草稿，由财务领域负责人审核发布，之后其他有相应权限的 Agent 可以复用。
- **回写边界**：创建草稿需要目标 Domain 的相应权限，正式发布仍由具备权限的管理人员负责；如果 MCP 被配置为只读模式，反馈提交与草稿创建工具都不可用。原文的表述是：无需将知识权威性交由模型自行决定。

## 权限：在 Unity Catalog 内建，继承源资产权限

- 业务知识本身也可能包含敏感信息：一名员工没有权限查看财务预测表，却可能通过 Agent 获得从该表提取的未公开收入预测——即使源数据有访问控制，敏感信息仍可能通过 Context 泄露。
- 独立建设 Context 系统，要在数据平台之外维护另一套知识访问规则；一旦源资产权限变化，两套系统就存在权限不一致的风险。
- Unity Ontology **直接构建在 Unity Catalog 内部**：自动生成的 Ontology Snippets 继承源资产权限；人工创建的 Pages、Domains 和 Metric Views 同样纳入 Unity Catalog 的治理范围；每次知识检索均按照调用用户或服务主体的权限执行。当用户失去某项源资产的访问权限，其 Agent 也无法继续通过本体检索从该资产提取的受限知识。

三类能力的分工：

| 能力 | 职责 |
|---|---|
| Unity Ontology | 提供业务定义、规则和相关知识 |
| Unity Search | 索引企业原始内容，帮助 Agent 查找文档、知识库和工单 |
| Unity Gateway | 管理 Agent 与模型的连接、运行时策略、审计和成本 |

**Ontology Manager**（2026-12-16 正式 GA）是本体建设与持续治理的管理控制面：业务专家可以查看各个 Domain 中的知识片段与人工定义，追溯知识来源，审核 Agent 提交的草稿，并监测知识在真实业务会话中的使用情况。原文举例：某领域的知识被频繁检索、却很少出现在最终答案的引用中，可能意味着该领域上下文不够充分，或现有知识资产需要重新整理；Ontology Manager 会结合知识使用情况提出建设建议，帮助团队确定治理优先级。

Databricks 还提供 **Ontology Management API**：企业可以把业务定义保存在代码仓库中，通过版本控制、Pull Request 审核和部署流水线更新本体内容——**Ontology as Code**。

> 图6/图7（Ontology Manager 界面截图）展示：总览含本工作区 1.1M 会话/月、766.1K 会话/月需要本体、442.2K 会话/月引用了 snippet/asset/page，以及各 Domain 的查询量分布与 Top contributors；领域视图含采用与参与度、Review queue 9、Knowledge curation 5，以及该领域 17 pages、154 snippets、1 metric view、2 agents、6 certified assets 等。**这些是界面截图中的示例数据，原文没有说明统计口径或时间范围。**

## 开源边界

- Databricks 没有把 Unity Ontology 作为独立开源项目发布，而是把**首版实现纳入 Unity Catalog OSS 的分支**。
- 首批开放内容：核心本体数据模型；Domains 与 Pages 管理接口；简化的 Ontology Snippets 模型；批量知识接入 API；Ontology MCP 工具；轻量版 Ontology Manager 界面。
- 为什么放进数据目录：如果业务知识与它所描述的数据资产分处两套系统，就要额外解决权限同步、知识来源追踪和数据变更后的知识维护问题。将本体纳入目录，可以在已有治理体系之上管理衍生业务知识，也允许企业与合作伙伴开发新的知识连接器，接入其他 SaaS 系统、文档平台及业务应用。
- **尚未开放**（原文）：Ontology Manager 中基于交互式图形界面的关系与 Action 建模，以及 RDF、OWL、OKF 和 Ossie 等开放格式的导入导出，仍属于后续建设方向。
- 原文强调：**当前开源实现仍处于初始阶段，并不等于完整商业版本的所有能力都已开放。**

## 三层职责与能力边界

Unity Ontology 所代表的技术路线，把企业 AI 的职责分为三层：

- **Data 层**：提供原始数据与业务记录
- **Context / Ontology 层**：管理业务含义、指标定义、关系和规则
- **Agent / Harness 层**：负责模型调用、任务编排、工具执行与结果验证

原文的限制：本体能够提供可信的业务上下文，但不能代替 Harness 完成任务执行，也无法保证模型一定正确理解相关规则；企业仍然需要独立的权限控制、执行验证和人工审批机制。自动提取知识只能降低初期建设成本，不能消除业务定义本身的复杂性。

它主张的价值，是让知识建设**不再绑定于某个具体 Agent**：当企业更换模型、升级 Harness 或引入新的 Agent 时，原有业务定义、指标口径和分析经验能继续使用。文末写道：「企业为理解自身业务所付出的成本，不应该在每一次技术栈更换时重新发生。」

## 口径与边界

- 本文来源为 DataFunTalk 公众号（作者 DataFun，2026-12-17 11:30 发布），是对 Databricks 2026-12-16 发布的转述。文末列出的原始资料：Databricks《Introducing Unity Ontology》《Introducing Ontology Manager》（2026-12-16）、《Genie Ontology 正式 GA》（2026-11-11）、《Genie Ontology 企业 Benchmark 评测》《Unity Ontology MCP 技术文档》。
- 评测数字（91% / 100.3 秒 / 431,829 tokens 等）来自 Databricks 与 Turing 的联合评测；原文未给评分细节、任务数、模型版本与统计区间，也没有给出消融结果。
- 「40 亿美元战略融资」「75% / 50%」等为原文口径；AI Index 基于使用 Unity Gateway 的企业数据。
- 图6/图7 的界面数字只是截图示例，原文未说明统计口径与时间范围。
- 「[[ontology-five-routes|Genie 路线]] 补齐人工建模 / 回写 / 权限继承，但『排序不等于验证』未变」是 wiki 的整理视角，不是原文结论。

## 相关页面

- [[genie-ontology]] — 上一代：Learned + Modeled 双轨、OntoRank 与 84.5% 首问命中率
- [[databricks-genie]] — Genie 企业级 Data Agent；此前可经 Genie MCP 使用 Genie Ontology
- [[databricks-agent-control-plane]] — 控制面战略：Genie Ontology / Unity Catalog 所在的语义层
- [[databricks-2026-summit]] — 2026 年 6 月峰会四层架构，Genie Ontology 的语境
- [[ontology-five-routes]] — 五条知识建模路线，Genie 路线与「排序不等于验证」
- [[ontological-semantic-layer]] — 本体化语义层的理论框架
- [[open-data-stack-evolution]] — 目录层向上吸收语义：Unity Catalog OSS 的 2026-12 落点
- [[apache-ossie]] — Ossie 导入导出被列为后续方向
- [[gravitino-2-0]] — 同期「目录层内建语义」的另一条路线
- [[taobao-flash-ontology-platform]] — 国内相近实践：本体平台 + 变更治理
