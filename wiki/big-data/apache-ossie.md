---
title: Apache Ossie
description: Apache Ossie 语义层——用 YAML 将数据字段映射到业务概念，定义指标口径与同义词，让 AI Agent 和 BI 工具理解"数据是什么意思"
aliases: [Ossie, Apache Ossie, 语义层, Semantic Layer, 数据语义层]
tags: [big-data, tool, concept]
sources: [2026/07/26/从 Arrow 到 Iceberg 到 Polaris 到 Ossie：语义标准化的最后一块拼图.html, 2026/10/29/2026DACon北京站/企业语义层建设/王小军-Apache+Ossie+语义层在蚂蚁的落地实践.pdf, 2026/10/29/2026DACon北京站/关涛-从数据工程到知识工程：AI时代知识与本体的演进与思考.pdf, 2026/12/08/Apache Gravitino 2.0 正式发布：跨引擎、跨 catalog，语义和数据共用一套权限.html, 2026/12/17/Databricks开源企业本体，让不同Agent共享一套业务知识！.html]
created: 2026-07-27
updated: 2026-12-17
---

# Apache Ossie

Apache Ossie 是 2026 年 7 月进入 Apache 的开源**语义层（Semantic Layer）**项目，也是 [[open-data-stack-evolution|开放数据标准栈]] 五层架构的最新一块——继 [[apache-parquet|Parquet]]（文件）、[[apache-arrow|Arrow]]（内存）、[[iceberg|Iceberg]]（表）、[[apache-polaris|Polaris]]（目录）之后，Ossie 吃掉的是**语义层**。

## 解决的问题

Polaris 管好了"数据在哪"，但没管"数据是什么意思"。

假设 BI 工具或 AI Agent 读到一张 Iceberg 表 `sales.orders`，字段 `o_sts_cd = 3`。Polaris 能告诉你：这张表在哪个 bucket、最新快照号、谁有读权限。但它不能告诉你：`o_sts_cd=3` 就是"已完成"，"已完成"的定义是"已发货 + 已签收 + 已入账"三个条件同时成立。

Ossie 补的就是这个窟窿——给企业里的所有数据表加一份**"翻译说明书"**，用 YAML 把字段映射到业务概念，定义指标怎么算，标注同义词。

## 与 Polaris 的关系

| 层 | 项目 | 回答的问题 |
|----|------|-----------|
| 目录层 | Polaris | "订单表在 S3 的 bucket-xyz，最新快照是 snapshot-456" |
| 语义层 | Ossie | "`o_sts_cd=3` 叫'已完成'，定义是发货+签收+入账，等价词：OrderComplete、订单完成、状态3" |

两个东西工作在同一张表的不同维度上——Polaris 负责**定位**，Ossie 负责**理解**。

## 为什么 2026 年才出现

语义层不是新概念，但之前一直做不成标准。两个因素在 2026 年形成合力：

### AI Agent 倒逼

以前 BI 工具查数据，出错人还能纠——分析师看"客单价 3000"觉得不对劲会去查 SQL。但 AI Agent 不同：Agent 直接根据查询结果**做决策**，如果口径错了没有人检查。当没有人"复核"的时候，"含义"就变成必须标准化的硬问题，不能再靠人工兜底。

### 生态成熟

2025 年之前，Iceberg 的表格式标准还没稳、Polaris 的目录协议还在讨论。下层不稳，没人敢在上面盖语义层。现在 Parquet、Iceberg、Polaris 三层都稳了，行业可以抬头看上一层。

## 五层之间依赖关系

从下往上，每层的开放标准让上一层的问题变得**清晰可见**。不是谁先见之明——是问题一层一层暴露，行业一层一层摊牌。

- 没有 Parquet 统一文件格式 → Iceberg 抽象无法建立（需同时支持 ORC、Avro、CSV，复杂度爆炸）
- 没有 Iceberg 统一表格式 → Polaris 目录无统一口径（管表还是文件？物化视图还是快照？）
- 没有 Polaris 统一目录 → Ossie 语义模型不知道该挂在哪（字段定义跟表走还是跟目录走？）

## 行业现状

Ossie 目前已有 50+ 家公司签署支持，但**尚未进入大规模生产环境**。长期能不能维持共识，取决于第一个重大分歧出现时社区如何处理——这也是开放标准能否成立的第四个关键步骤（"竞品认了"）。

**平台侧落点（2026-12）**：Apache Gravitino 2.0.0 原生支持 Apache Ossie (incubating)——语义模型可导出为 YAML 或 JSON 格式的 Ossie 文档、也能从这两种格式导入，本体与映射同样按该规范导入导出；在一个工具里写好的定义可以放进 Gravitino 统一管理，再交给任何支持 Ossie 的工具。这使 Ossie 进入元数据平台的原生能力列表，而不只是一个独立的语义层项目。详见 [[gravitino-2-0]]。

**另一落点（2026-12）**：Databricks 在 2026-12-16 发布的 [[unity-ontology|Unity Ontology]] 中，把 RDF、OWL、OKF 和 Ossie 等开放格式的导入导出列为「后续建设方向」——当前开源实现仍处于初始阶段，不含这部分。Ossie 的跨工具语义交换价值被大厂路线图提及，但还不是已交付能力。

## 架构师建议

- 暂时不需要把 Ossie 推到生产环境——工具链和生态仍在早期。
- 可以先**把本体模型转成 Ossie 格式**，放到仓库里跟着表结构一起维护。相当于先写好"语义源码"，等生态成熟后编译即可使用。
- 当前管理数据含义的手段（dbt docs 注释、Excel 记口径）都是过渡方案，语义层标准化是大势所趋。

## 蚂蚁落地实践

2026-10-29 DACon 北京站，蚂蚁语义层平台负责人王小军分享了 Apache Ossie 在蚂蚁的落地实践。要点：

- **定位**：语义层不是“字段说明”，而是人、AI 与系统共同遵循的语义契约；协议标准回答“能表达什么”，质量标准回答“什么叫可信”，再通过供给、治理、消费三大能力让契约持续生效。
- **规模**：250+ 语义模型、15000+ 业务指标、1500+ 数据集，覆盖 30+ 业务域；语义层上下文服务周调用量 2500。
- **架构**：1+3+N——1 个契约核心（Apache Ossie + Ant-OSI 企业扩展）、3 层能力（语义供给、语义治理、语义消费）、N 个消费场景（DataAgent、BI、自助分析、数据研发、数据治理等）。
- **协议扩展**：Ant-OSI 在 Ossie 上补关联路径（`multiplicity` / `join_path`）、粒度声明（FIXED / ROLLUP）、窗口与可加性、AI 上下文（`instructions` / `synonyms` / `pitfalls`）、模块复用（`imports` / `Metric Refs`）、证据溯源（`explainability`）；并向 Ossie 社区提交 Shared Filters、Shared Dimensions、Metric References 三项提案（`github.com/apache/ossie/discussions/342`）。
- **质量与保鲜**：六维质量标准 Q1–Q6（结构正确性、建模语义正确性、业务语义正确性、业务语义完整性、业务语义确定性、治理与追溯性）+ G1–G4 发布门禁 + 场景验收；持续保鲜依靠变更感知、自动巡检、Owner 审核、回归测试与受控下线。
- **效果**：内部评测生成 SQL 正确率从 60%（仅元数据）→ 81%（+语义模型）→ 88%（+业务知识），距 95% 业务目标差 7pp；“退卡率”研发周期从约 1 个工作日缩短到约 1 小时。
- **边界**：符合协议 ≠ 业务可信；模型质量决定 NL2SQL 的可达上限；没有质量保障体系的语义模型“上线即负债”。

完整拆解见 [[apache-ossie-ant-practice]]。

## 本体层与核心语义层（2026-10 DACon 视角）

2026-10 DACon 北京站，云器科技关涛把 Ossie 的最新规范概括为**把本体层与核心语义层分开**——"目前看得到的、从结构化语义向本体延伸的一条路径"。要点：

- **两层结构**：本体层偏业务定义（EntityType / ValueType · 关系 + 角色 · 规则 requires / derived_by / identify_by / extends），以**事实（关系陈述）**建模、没有"属性"；核心语义层偏数据定义（Dataset / Field · Relationship · Metric / Dimension），仍是属性式，与 Semantic View 同构。
- **映射层**是两层之间的桥：`ontology_ref` + `semantic_model_ref`；Object mapping → 字段 SQL 表达式，Link mapping → 连接树。
- **查询接口（MCP）**分三类，两层都向 Agent 和 BI 暴露：维度式接口（结构化查询对象，Agent 无法自造 join）、关系式接口（SQL + `MEASURE()`，治理过的指标）、本体（业务概念与含义，在指标之上）；Agent 通过 MCP 调用，带类型化错误。
- **定位判断**：同样是 Schema / SQL 编译，口径确定、结果准确，且是厂商中立的开放标准，一次编写、各处查询、不绑定引擎；但**仍限结构化范畴，本体层刚起步，没有运行时**——它不是查询引擎，也不是语义运行时。
- **在五条路线中的位置**：处在"强保证 ↔ 高灵活"轴的中间——开放接口、跨工具交换、不绑定引擎，是企业的"另一个起点"（对照 Palantir 的强保证与 Agent Memory 的高灵活）。详见 [[ontology-five-routes]]。

## 相关页面

- [[open-data-stack-evolution]] — 五层开放数据标准栈的十年演进全景
- [[gravitino-2-0]] — Gravitino 2.0 原生支持 Ossie：语义模型与本体映射的 YAML / JSON 互转
- [[apache-polaris]] — 目录 & 治理层，Ossie 的下层依赖
- [[iceberg]] — 表格式层，Ossie 的底层基础
- [[open-semantic-interchange]] — OSI 开放指标标准（2026-08 论坛演讲），Ossie 0.2.0 Ontology Preview 与 OSI 规范的 Agent 视角
- [[agentic-data-cloud]] — Google 跨云 Lakehouse 中语义层的角色
- [[databricks-2026-summit]] — Databricks 2026 峰会对语义层的布局
- [[apache-ossie-ant-practice]] — 蚂蚁基于 Ossie + Ant-OSI 的 1+3+N 可信语义层落地实践（2026-10-29 DACon）
- [[ontology-five-routes]] — 知识建模的五条路线：Ossie 在"强保证 ↔ 高灵活"轴上的位置
- [[nvidia-auto-ontology]] — 支持 Ossie YAML 导入导出的开源语义层框架（NVIDIA，2026-11）
- [[unity-ontology]] — Databricks 2026-12-16 的企业本体发布：把 Ossie 导入导出列为后续方向
