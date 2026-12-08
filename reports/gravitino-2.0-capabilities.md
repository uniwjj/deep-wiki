---
title: Apache Gravitino 2.0：从元数据目录到语义与治理底座
description: 新增对象类型最多的是业务语义层：五类对象与 Ossie；访问规则改为标签驱动，表维护是 alpha，另有七项默认值与缺口
date: 2026-12-08
version: 2.0.0
thesis: 从元数据目录，到语义与治理底座
model: metadata-catalog
---

# Apache Gravitino 2.0：从元数据目录到语义与治理底座

> 2026-12-07 发布 2.0.0。本文回答三个问题：这版多了什么，现在哪块能用，升级要安排什么。取证以 2.0.0 官方文档、`branch-2.0` 源码与 Iceberg、Ossie 规范为准，抓取日期 2026-12-08。

## 摘要

Gravitino 2.0 从统一元数据目录，走向语义与治理底座。它在目录里加入业务定义和表维护，并把访问规则从对象绑定改为标签驱动；另有 Secret、Iceberg V3、引擎和 MCP 的更新。新增对象类型最多的是业务语义层：五类对象从 wiki、BI 工具和人员经验中纳入目录，人和 Agent 查到表就查到定义，定义和表共用同一套所有权与授权机制，定义权不等于数据权。

其次是访问规则：策略从绑对象改成绑标签，打一次沿目录树生效；行过滤和列脱敏还是实验性的，只支持 Iceberg。表维护 1.3 已有 optimizer CLI，2.0 做成 server 内的常驻服务，仍是 alpha；另有七项默认值与缺口，标签授权和幂等写都要在上线前处理。

升级要迁数据库、迁策略绑定、重置密码。先用业务定义和标签做试点，行级权限只做 PoC，KMS 只当接口。

## 全局视图：从元数据目录到语义与治理底座

2.0 从统一元数据目录，走向语义与治理底座。

它没有变成查询引擎，执行和存储仍在引擎与客户端。1.3 已有对象级 RBAC、tag 和直接绑对象的 policy；2.0 把策略改为经标签选择，并加入业务定义和表维护。如果你熟悉 Hive Metastore，可以把它理解成跨引擎、跨 catalog 的 Metastore，外加业务语义层。

### 变更与状态

| 变更 | 1.3 → 2.0 | 状态 | 谁使用 | 还差什么 |
|---|---|---|---|---|
| 业务语义层 | 1.3 无 → 业务域、术语、文章、语义模型、本体；可按 Ossie 导入导出 | 四类对象未标实验性，本体与映射 experimental | 人、Agent、BI（目前主要 REST/SDK） | 只管理定义，不执行查询；模型会静默过期；Ossie 版本不一致 |
| 访问规则 | 对象级 RBAC、直接绑对象的 policy → 策略挂标签，打一次沿目录树生效 | 核心机制正式；行过滤与列脱敏 experimental | 人、Agent、引擎 | 行过滤或列脱敏依赖实验构建和 fork 客户端，只覆盖 Iceberg；没有内建 PUBLIC 角色 |
| 表维护 | optimizer CLI → server 内常驻服务，四类 Iceberg 作业 | alpha | 运维 | 无 sort/cluster；不自带 Iceberg runtime；Kubernetes 只有 Operator 0.9.x |
| 其他更新 | 连接密码、版本兼容、Agent 接入分别管理 → Secret、V3、REST 幂等与联邦、MCP | 混合 | 引擎、Agent | 七项默认值与缺口；KMS 只有接口 |

三条判断标准：文档是否标 experimental 或 alpha；能力是否默认开启；实现是否要求替换官方依赖。行过滤三条都满足，只能做 PoC；业务语义层的四类对象三条都不中，可以试点。

### 公共前提：标签继承

一条标签同时决定三件事：业务域成员（无值才算成员）、策略命中（最近赋值生效）、维护策略下发（表就近覆盖 schema，schema 覆盖 catalog）。一套 ownership 同时管定义和数据。这是「底座」的具体含义，后三章只回指这条前提。

它不做什么：

- 不存数据，不执行查询。
- 不编译指标，不替代数据权限。
- 不行使行过滤，只由 Iceberg REST 下发，reader 执行。
- 维护是 alpha，KMS 只有接口。

## 业务语义层：定义纳入元数据目录

口径能纳入目录，能授权、能导出，但它只存定义，不执行计算。

业务语义层回答的是数据表示什么。比如财务分析师要查「净收入」，过去要问不同团队；现在他在目录里找到对应的表，定义挂在表旁边。

### 五类对象与生命周期

五类对象各自归属不同，生命周期也不一样；只有语义模型按 revision 发布。

| 对象 | 归属 | 状态与生命周期 | 唯一性 |
|---|---|---|---|
| 业务域（Domain） | metalake，顶层租户，可挂一层子域 | DRAFT、PUBLISHED | 全 metalake 唯一，含子域 |
| 术语（Glossary term） | metalake 加一个归属域 | DRAFT、APPROVED、DEPRECATED | 全 metalake 唯一，空白与大小写归一后 |
| 知识库文章 | metalake 加一个归属域 | DRAFT、PUBLISHED、DEPRECATED | 名称由服务端生成，不可变 |
| 语义模型 | 关系型 catalog 的 schema | 按 revision 发布，默认保留 100 个修订 | schema 内唯一 |
| 本体与映射 | 本体属 metalake，映射属某个模型 | 文档未定义状态字段 | 一个模型对一个本体至多一份映射 |

几个需要注意的细节。每个 metalake 自带一个已发布的 `General` 域，不能改名或删除。子域只有一层，域名不超过 64 个字符，`*` 和 `system` 是保留名。术语层级单条路径最多 20 条边，并拒绝成环；同义词最多 20 个，每个不超过 128 个字符。知识库文章正文上限 1 MiB，只保留当前正文，覆盖写会用 `expectedRevision` 做并发校验。

语义模型的「状态」不是实体状态，而是当前 revision 的状态。默认每次保存即发布，也可以配置延迟发布；显式发布过的 revision 在模型存续期内可读。文档没有给改名之外的归档动作，这一点和业务域的两态、术语与文章的三态模型不同。

### 业务域：成员由标签派生

业务域的成员由 backing tag 派生，没有 add-member 或 remove-member API。一个域绑定一个标签，一个标签最多支撑一个域；成员判定与继承规则见「公共前提：标签继承」。

| 关系 | 含义 | 何时出现 |
|---|---|---|
| direct | 对象自身携带 backing tag | 默认查询 |
| inherited | 从最近的 catalog 或 schema 继承 | 只有 `expand=true` |
| via_subdomain | 由某个子域的成员关系贡献 | 顶层域查询子域成员 |

摘掉叶子上的标签不等于退出继承，要退出必须去改赋值源头。成员查询没有分页，也没有总数；外部 catalog 的空结果不能证明外部对象不存在，因为服务不会去爬后端。

### Ossie 互通：版本与规范状态

2.0 原生支持 Apache Ossie，一套供不同工具交换语义定义的开放规范。语义模型、本体与映射都可以按 Ossie 文档导入导出。模型导入走 `POST /catalogs/{catalog}/schemas/{schema}/semantic-models/ossie`，导出加 `?format=json|yaml`；本体和映射各有对应的 `/ossie` 端点。导入会新建对象，重名返回冲突。导出不是无损往返。原生读取响应不是 Ossie 导入文档，字段命名也不同：`primaryKey` 对应 `primary_key`；Gravitino 自有属性走根级 `GRAVITINO_PROPERTIES`，其 `data` 是字符串编码的 JSON。

真正的问题是版本。语义模型的 `ossie-version` 默认 `0.2.0.dev0`，本体与映射默认 `0.3.0.dev0`。Ossie 规范已经写明没有 0.2.0 发布，声明 `0.2.0.dev0` 的文档必须改成 `0.3.0.dev0`。而 dbt 的 Ossie 支持只接受 `0.1.0` 和 `0.1.1`。三个工具的版本号不一致，默认值不能拿来互通。跨工具交换前必须显式设置 `ossie-version`，并在消费端做一次导入验证。更根本的是，Ossie 0.3.0 本身还是 draft，规范原文说不要在生产依赖；Gravitino 的 schema 固定在 revision 3719487，规范一改就要跟。

### 边界：只存定义，不执行查询

文档把责任边界写得很清楚：Gravitino 管理定义，查询编译、执行、物化和发布引擎侧语义对象由消费方负责。Web UI 目前没有语义模型流程，Domain 变更只能走 REST 或 SDK；MCP 的 domain 工具只读。成本主要是建模和审核人力，原文没有给出官方工作量数据。它不执行指标表达式，也不因为你能加载语义模型就给你源数据的读权限。反过来，源表被改列或删列后，加载、导出、改名、改注释都不会重新校验，模型会静默过期。老模型没有索引绑定，也没有自动回填；源改名保留关联但不重写 `Dataset.source`，删掉重建同名源会换 ID；指标改名等于换身份，必须显式重新绑定。

权限上复用同一套所有权与访问控制。`USE_DOMAIN` 和 `MANAGE_DOMAIN` 只负责发现与管理，不授予 catalog、schema、表或任何后端数据权限。语义模型有 `CREATE_SEMANTIC_MODEL`、`USE_SEMANTIC_MODEL`、`MODIFY_SEMANTIC_MODEL`，删除只认 ownership，单有修改权限不够。本体与映射的 `CREATE_ONTOLOGY` 等权限只出现在本体文档里，没有进访问控制汇总表，实际是否生效需要实测。

## 访问控制：对象绑定与标签策略

权限可以不再逐表配置，打一次标签沿目录树生效；行级和列级还要实验构建。

访问控制回答的是谁能访问哪些行和列。比如新入职的分析师只能看华东区域，过去要逐表配置；现在给华东标签配一次策略。

### 标签模型与策略匹配

标签是 metalake 级命名对象，可以挂在十类元数据对象上，包括列，但 metalake 本身不能挂。名称在一个 metalake 内唯一，不超过 128 个字符，不能含点号，不能以 `gravitino_hidden_` 开头，这个前缀保留给内部策略标签。值可以是无值、任意值或枚举值，值约束创建后不能改。

策略匹配用的是生效赋值。catalog 上是 `data_domain=finance`，表上是 `data_domain=risk`，表只显示 `risk`；`TAG_VALUE("finance")` 不命中这张表，`ALL_VALUES` 仍命中。迁移工具用无值的隐藏标签加 `ALL_VALUES`，就是为了避开这个交互。

### 策略路径：从对象绑定到标签

内建策略有七种，加一种自定义策略。

| 策略类型 | 内容 | 消费方 |
|---|---|---|
| `system_iceberg_compaction` | 压缩阈值与调度 | 表维护服务 |
| `system_iceberg_rewrite_manifests` | manifest 阈值与目标 spec | 表维护服务 |
| `system_iceberg_snapshot_expiration` | 快照保留时长与数量 | 表维护服务 |
| `system_iceberg_orphan_file_removal` | 孤儿文件清理选项 | 表维护服务 |
| `system_row_filter` | 行过滤表达式 | 实验性 Iceberg REST |
| `system_column_mask` | 列脱敏表达式 | 实验性 Iceberg REST |
| `system_access_control` | 权限与适用角色 | 内建授权器，需显式开启 |
| `custom` | 自定义内容 | 调用方自己实现 |

策略与标签的关联带一个 selector。`ALL_VALUES` 只看标签是否存在，标签无值也算存在；`TAG_VALUE` 要求某个生效赋值精确等于给定值，大小写敏感；值约束为 `NO_VALUE` 的标签拒绝 `TAG_VALUE`，`ALLOWED_VALUES` 只接受精确匹配。selector 属于关联本身，不能就地修改，要改只能删了重加。

对象策略查询是只读派生结果。禁用策略后，标签关联还在，但对象查询不再返回它。1.3 里「禁用策略」只是建议性的，2.0 会真正剔除，升级前需要盘点一遍。

### 标签授权：只增不减

`system_access_control` 把权限授予「活跃角色命中 `applicableRoles`」的调用者。这是加法，叠在对象级 RBAC 之上。RBAC 的显式 DENY 仍然胜出，包括被活跃角色排除掉的角色里的 DENY。要让它真正生效，`gravitino.authorization.enable` 和 `gravitino.authorization.tagBasedAuthorization.enabled` 两个开关都要打开；后者默认是 false。关着时策略可以建、关联可以加，但不产生任何权限。这一版没有内建 PUBLIC 角色，未显式授予的权限不生效。

| 能授予 | 不能授予 |
|---|---|
| 12 种数据操作权限，如 `SELECT_TABLE`、`MODIFY_TABLE`、`READ_FILESET`、`USE_MODEL`、`USE_SEMANTIC_MODEL`、`USE_ONTOLOGY` | ownership、`MANAGE_GRANTS` 等管理权限、`USE_CATALOG` 与 `USE_SCHEMA` 等遍历权限 |

所以只给一张表授 `SELECT_TABLE` 还不够，调用者仍需要 catalog 和 schema 的使用权。列上的标签不会给它的表授予权限。这套边界决定了标签授权只能做「在已能到达的范围内加权限」，不能拿它当访问边界。把 access-control 策略关联到一个已经存在的 tag，会一次性覆盖当前所有命中该 tag 的对象；敏感 tag 应由管理员持有 ownership，并用 `DENY_APPLY_TAG` 收紧。

活跃角色收窄通过 `X-Gravitino-Active-Roles` 请求头实现，值可以是角色列表、`ALL` 或 `NONE`，缺省是 `ALL`。规则有四条：只做减法，不能借此提权；DENY 仍然是全局的；ownership 不受影响；请求内所有判定都按收窄后的角色计算。限制在于 Spark 和 Trino 只能按 catalog 静态配置这个头，做不到按会话区分；Java 客户端可以在实例上按请求带 header。另外，配了 `authorization-provider=ranger` 或 `chain` 的 catalog 把鉴权下推给外部系统，这个头根本不进那条链路，收窄不会生效。

### 行过滤与列脱敏：实验性能力

行过滤和列脱敏使用一套叫 `restricted-sql-v1` 的闭集表达式语言。表达式要先声明参数和返回类型，再写 SQL 体。行过滤返回 BOOLEAN，列脱敏恰好一个入参。所谓「按用户、按用户组」不是策略字段，而是表达式里的 `CURRENT_USER()` 和 `is_group_member('group')`。组信息来自认证器，Gravitino 不会因为开启授权就填充组，`simple` 认证下组相关分支会走非成员路径。嵌套组不支持。

支持的类型和算子有限。注释、多语句、CAST、算术、子查询、限定名、嵌套字段都被拒绝。资源上限写得很细：整段定义 16 KiB，表达式节点 1024，嵌套深度 16，`IN` 元素 1000，参数 256。脱敏函数是九个闭集函数，包括 `mask_alphanum`、`show_first_4`、`show_last_4`、`truncate_to_year`、`sha256_global`、`sha256_query_local`、`mask_to_fixed_value` 固定值替换等。

执行链是这条能力最关键的地方：

1. 管理面把 `system_row_filter` 或 `system_column_mask` 策略关联到标签，再把标签赋给表或列。
2. 读路径由 Iceberg REST 辅助服务在 `loadTable` 时解析表与所有顶层列的有效标签，匹配启用的策略。
3. 服务端用请求身份和表结构绑定参数，做类型检查，把表达式转成闭集的 Iceberg 读限制，写入 `loadTable` 响应的 `read-restrictions` 字段。
4. 客户端 reader 执行过滤与投影。

限制同样明确。只有 Iceberg 表；只有辅助模式，standalone 不支持访问控制；要开 `gravitino.authorization.enable=true`，没有授权时带策略分发器的服务会启动失败；要用 `-PincludeExperimentalIceberg=true` 自建实验包；要把 Iceberg runtime 换成 `com.datastrato` 的 fork，版本固定为 `experimental-1.13.1`。多个不同的行过滤，或同一列多个不同的脱敏，会让 `loadTable` 直接失败，不做合并。启用 loader 后，名字里含点号的对象一律返回 400，即使没有策略命中。每次 `loadTable` 还会绕过原来的 304 快路径，完整解析一次，官方没有给性能基准。

还有一个尚未证实的问题。设计文档写了客户端能力协商，`X-Gravitino-Client-Capabilities`，不支持时返回 406。在 `branch-2.0` HEAD（2.0.1-SNAPSHOT）中没有找到这个实现，未逐 tag 比对 v2.0.0。普通 Iceberg 客户端读到带 `read-restrictions` 的响应，是忽略还是报错，取决于客户端实现。这直接决定当前版本是否 fail-open，上线前必须用目标客户端实测。

### Lance：共用身份与权限

Lance 数据集和 Iceberg 表共用同一套用户、角色、权限和所有权。辅助模式下，Spark 等引擎把调用者身份和活跃角色透传给 Lance REST 服务，服务逐个请求交给 Gravitino 鉴权；只有匿名请求才回落到服务账号 `lance-rest-server`。standalone 模式不按用户鉴权，官方不推荐。

边界也要写清楚：Lance 不发放按用户收窄的存储凭证，per-user 的临时凭证发放不在支持范围内。这意味着底层存储的隔离仍要靠存储权限，目录里的权限只解决「能不能看到这个数据集」。

与 Ranger、Unity Catalog、OPA 的逐项对照见[附录「同类方案对照」](#appendix-comparison)。最值得记住的一条是 Unity Catalog 基本不支持通过 Iceberg REST 访问带行过滤或列脱敏的表，例外是跨引擎 ABAC 的外部引擎读；Gravitino 选择在 Iceberg REST 的 `read-restrictions` 上实现。

## 表维护：从 optimizer CLI 到常驻服务

表维护能交给它，但它是 alpha，只有四类 Iceberg 作业。

表维护回答的是表是否需要整理。比如一张 Iceberg 表持续写入，小文件累积后，运维要运行脚本合并。

### 服务、optimizer 与作业执行器

三者是三种职责，不是三个独立产品。

| 组件 | 是什么 | 部署 |
|---|---|---|
| 表维护服务 | Gravitino server 内的进程内插件，负责取最近策略、调度、提交 | 与 server 同 JVM，靠 `extensionPackages` 加载 |
| optimizer | 独立 CLI，做采集、评估、提交、观察四步 | 独立进程，`bin/gravitino-optimizer.sh` |
| 作业执行器 | 真正运行 Spark 的组件，分 local 与 k8s | server 模块加外部集群 |

`optimizer` 是历史名字，配置键和脚本名都保留，不是第二个产品。服务本身不打包 Iceberg runtime，`gravitino-jobs` 的模板 `jars` 为空。需要把匹配 Spark、Scala、Iceberg 版本的 `iceberg-spark-runtime` 放进 `SPARK_HOME/jars`；测试基线是 Spark 3.5.x 加 Iceberg 1.11.0。

最小配置是 `gravitino.job.executor=k8s` 和 `gravitino.maintenance.jobSubmitter=<user>`。模板在 `gravitino-jobs` 里。要触发 compaction，必须先成功执行过 `builtin-iceberg-update-stats`；manifest 重写另需 manifest 统计。`gravitino.job.executor` 默认是 `local`，Spark 会运行在 server 主机上，生产建议改用 k8s。开鉴权时配 `gravitino.maintenance.jobSubmitter`，并给该身份 `RUN_JOB` 和 `USE_JOB_TEMPLATE`。

### 四类作业与 alpha 边界

内建四类 Iceberg 作业，都有策略处理器和直连 `runJob` 模板。

| 作业 | 关键默认值 | 触发条件 |
|---|---|---|
| 合并数据文件 | `minDataFileMse` 默认 405323966463344，按 128 MiB 目标文件大小推导 | 统计满足阈值 |
| 重写 manifest | `manifest_count_threshold` 默认 100 | manifest 数超阈值 |
| 快照过期 | `olderThanDays` 默认 5，`retainLast` 默认 1 | 按时间与保留数 |
| 清理孤儿文件 | `olderThanDays` 默认 3，显式 cutoff 至少 24 小时 | 只能 cron 触发 |

「compaction 只支持 identity 分区」这句话在官方文档里找不到原文。原文的 alpha 内置范围写的是「includes ... on identity-partitioned tables」。CLI 参考写的是「prefer identity-partitioned tables for the policy/strategy path」。同一页又明确策略路径会为非 identity 分区生成 `catalog.system.*` 谓词。代码里没有 identity-only 守卫；真正的失败点是 Spark filter 翻译，需要匹配的 Iceberg runtime 1.4 以上。更准确的说法是：alpha 推荐 identity 分区，非 identity 有代码路径，但在 Spark filter 翻译不匹配时会失败。官方给的回退是直连加空 `where_clause` 做全表重写。

sort 和 cluster 维护没有内建，需要自定义策略；非 Iceberg 表格式也没有内建，框架可以扩展，但默认不提供。内置模板只覆盖四类作业的部分参数，不能替代原生 Iceberg CALL 的全部选项。

### 触发、策略与指标

触发只有三种。`timeTrigger` 是六段 Quartz cron，秒级；`commitTrigger` 在 Iceberg REST 表更新成功后按 compaction、manifest 重写、快照过期的固定顺序链式执行；它需要配置 `PostCommitMaintenanceListener`，没有 listener 时只有 `timeTrigger` 会运行。手动触发走 CLI 或 `POST .../jobs/runs`。orphan 清理只支持 cron。`minIntervalMs` 只在提交触发下有效，默认 1 小时，cron 路径只靠 in-flight 检查防重。

策略经标签下发，取最近一层。表标签覆盖 schema 标签，schema 覆盖 catalog。同一对象同类型有两个策略算冲突，这张表会被跳过，不会在两个策略中择一。这个行为在排障时很容易被忽略。

指标常见的错误是混用两套存储。维护的前后指标写进 Gravitino 元数据库的 `table_snapshot_metrics`，由作业内的三个内部回调写入。服务端 Prometheus 端点没有 maintenance 指标源。CLI 路径的指标另存到 `gravitino.optimizer.jdbcMetrics.*` 指向的 JDBC 库，和 TMS（表维护服务）存储是否互通，文档没有说明。

local 执行器在 server 主机上起 Spark 子进程，状态只在内存，重启后旧作业最终变成 FAILED，多 server 需要共享 staging 目录，适合测试。k8s 执行器提交 `SparkApplication`，状态在集群里，重启可继续，但没有队列和并发上限，突发会直接打到集群。状态拉取默认 5 分钟一轮，REST 里看到的状态最多滞后一个状态拉取周期。资源成本是每次维护作业一组 Spark executor；原文没有给出单次作业的资源量级。

与 Iceberg procedures、Databricks 预测优化、Snowflake 自动聚类的对照见[附录「同类方案对照」](#appendix-comparison)。

## 默认值与缺口：上线前要处理的七项

2.0 有七项默认值与缺口。

四项默认关闭：幂等写、标签授权、联邦鉴权、MCP 服务身份回退。一项未实现：KMS。一项只有文档实现：Secret 的 memory provider。一项需要显式指定：Iceberg V3 的 format-version。

比如幂等写没开，客户端超时重试时，同一个请求会重复执行。

### 默认值清单：关闭、未鉴权、仅接口

| 能力 | 默认值或状态 | 上线前的动作 |
|---|---|---|
| 幂等写 | 默认关闭；不比较请求体；in-memory 多副本不去重 | 要开就配 JDBC，共享库，时钟同步 |
| 标签授权 | `tagBasedAuthorization.enabled` 默认 false，策略可建但不生效 | 两个开关都开，再验证一条策略 |
| 远程 REST 联邦 | `disable-rest-authz` 默认 true | 改成 false，或确认 IRC2 自己鉴权 |
| MCP server（Agent 调工具的接口） | 配了 token 后，不带 Authorization 会落到服务身份 | 多调用方加 `--no-service-identity-fallback` |
| Secret | 文档点名的 provider 只有 memory，Base64 不是加密 | 生产自己实现 `SecretProvider` |
| KMS（密钥管理服务） | 只有 `getKeyProperties` 接口，无实现 | 不要当加密能力 |
| Iceberg V3 | `format-version` 默认 2，V3 必须 3 | 建表显式指定，连接器侧实测 |

### 其他更新：V3、引擎版本、扫描规划

Iceberg V3 的类型映射已在 API 层支持 `variant`、`geometry`、`geography` 和纳秒时间戳；连接器侧只有发布说明一处表述，分册没有细则，上线前要在目标引擎建表验证。

引擎侧新增 Spark 4.0/4.1、Flink 2.1/2.2、Trino 479 到 483；Spark 3.3/3.4 和 Trino 435–439 停止支持。Flink 2.x 没有 Hive catalog；Spark 4 要求 JDK 17；Trino 连接器能读写视图，但只支持 Hive 或 Iceberg。引擎矩阵还有三处口径冲突，扫描规划的端点覆盖未文档化，细节见[附录「同类方案对照」](#appendix-comparison)和[附录「默认值与版本口径」](#appendix-defaults)。

## 升级：停机安排与验证清单

升级要停机、要迁移策略、要重置密码，不是换一个 jar。

比如升级时漏执行 `bin/migrate-policy-bindings.sh`，新 server 起来后标签策略失效，对象级 RBAC 仍在，排查会误判成权限被清空。

### 五个必要动作与两个回滚点

1. 数据库升级脚本必须在新 server 启动前执行，先备份、停机。
2. 策略改为通过标签选择，直接绑定不再读写。停机执行 `bin/migrate-policy-bindings.sh`，工具成功退出也不代表全部迁移完成。
3. 内置 IdP 密码哈希从 10 万次改成 5000 次，旧哈希被拒绝，用户必须重置密码。
4. 外部 catalog 注册主键改为 `(entity_id, deleted_at)`，一个外部标识只能有一个活跃注册，冲突恢复要重新注册 catalog。
5. 审计客户端地址默认不信任 `X-Forwarded-For`，三处服务分别配 `trustedProxies`。

另外，Spark 3.3、3.4 和 Trino 435 到 439 停止支持，Kafka 客户端升到 3.9.2，`gravitino.bypass.config.providers*` 会被拒绝。

策略迁移和主键变更都需要回滚预案，先在快照环境演练。旧版和新版 server 不能在内部策略标签创建后并行运行，旧版不认识这个前缀，会暴露或修改这些标签。

还有四条会静默打断集成方。

| 集成类型 | 断点 | 怎么发现 |
|---|---|---|
| Ranger 下推 | 共享 owner role 改为带 ID 后缀，不会自动迁移 | 升级后检查 owner 是否还在 |
| 自建 `General` 域 | 开发库中用户自建的同名域需先改名，避免与新内置 `General` 冲突 | 升级前查一遍 `General` 域 |
| 策略 API 集成 | 写接口移除，Java 方法改名；Python 客户端没有 policy API | 执行一遍策略读写 |
| Python 客户端 | 拆成 extras；保留属性不再出现在 API 响应 | 装 extras，回归属性读取 |

### 上线前必须验证的八项

1. 行过滤在目标客户端上的行为。构造一个带 `read-restrictions` 的 `loadTable` 响应，确认客户端是拒绝、忽略还是报错。在 `branch-2.0` HEAD（2.0.1-SNAPSHOT）中没有找到能力协商实现，未逐 tag 比对 v2.0.0；这是 fail-open 风险的关键。
2. Ossie 版本互通。用真实消费端导入 Gravitino 导出的 YAML 或 JSON，确认版本号和字段命名都能被接受，不要依赖默认值。
3. Trino 的实际版本。440 到 468 没有官方表述，用目标版本做一次连接器冒烟测试。
4. 表维护指标的落点。确认 `table_snapshot_metrics` 与 CLI 的 JDBC 指标库是否都需要接，监控告警接哪个。
5. 服务端扫描规划的端点覆盖。抓 `/v1/config` 的 `endpoints`，确认客户端依赖的 `plan` 与 `tasks` 端点都在。
6. KMS 是否真有调用点。如果要用加密，先确认 2.0.0 是否提供了你需要的加密路径，不要把接口当能力。
7. 策略迁移演练。在快照库上执行一遍 `migrate-policy-bindings.sh`，核对 hidden tag、冲突处理和回滚路径。
8. MCP 的匿名回退。用不带 `Authorization` 的请求打一次 HTTP 端点，确认拒绝而不是拿到服务身份。

### 按场景排期

| 场景 | 建议 | 从哪读起 | 前置条件 | 主要风险 |
|---|---|---|---|---|
| 统一业务定义与指标口径 | 试点 | 业务语义 | 明确每个域的 owner 和术语审核流程；下游有语义编译或 BI 消费方 | 模型不执行，定义会静默过期；Ossie 版本要显式对齐 |
| 标签驱动的访问控制 | 新集群可采用 | 访问控制 | 先治理标签命名与值约束；升级集群要停机迁移策略绑定 | 标签值覆盖会改变策略命中；禁用策略不再返回 |
| 行过滤与列脱敏 | 只做 PoC | 访问控制 | 实验构建、fork 客户端、目标引擎实测 | fail-open 未验证；名字含点号直接 400；无性能基准 |
| Iceberg 表维护 | 试点 compaction 与 orphan | 表维护 | 自带匹配的 Iceberg runtime；先执行统计作业；k8s 评估 Operator 0.9.x | alpha；无 sort/cluster；指标不进 Prometheus |
| Secret 与 KMS | 观察 | 默认值 | 生产 provider 需自研；KMS 不能当加密能力 | memory provider 只适合测试；读明文缺权限返回空 map |
| MCP 接 Agent | 试点 | 默认值 | 多调用方必须关闭服务身份回退；逐请求头透传 | 无 audience 校验；审计主体只是凭据指纹 |
| 远程 REST 目录联邦 | 评估 | 默认值 | 改掉默认鉴权旁路；确认 IRC2 的鉴权能力 | `disable-rest-authz` 默认 true；`remote-signing` 不支持 |

如果目标是让 Agent 和人有同一份业务定义可查，2.0 的语义层值得现在就试点，但要接受它不执行查询，也不替代数据权限。如果目标是统一权限，标签化策略可以进新集群，行过滤与列脱敏先做 PoC，不要写进上线承诺。表维护适合先接 compaction 和孤儿文件清理，sort、cluster 和非 Iceberg 格式留到后续。Secret 和 KMS 按「接口已就位、实现待补」处理。升级则要按一次真正的迁移来排期，不是替换依赖版本。

## 结论

目录扩展，执行未变。

2.0 在目录里加入业务定义和表维护，把访问规则改为标签驱动，执行和存储仍由引擎与客户端承担。它没有变成查询引擎，执行仍在外面；能不能用，取决于你接不接受定义、规则和维护放在目录里，执行留在原处。

## 附录

### 同类方案对照

#### 语义层：Gravitino、Snowflake、dbt、Unity Catalog、DataHub

| 方案 | 语义对象 | 定义载体 | 互操作与权限 |
|---|---|---|---|
| Gravitino 2.0 | 域、术语、文章、语义模型、本体与映射 | REST/JSON 原生定义，Ossie YAML/JSON | 与数据共用 ownership 和 RBAC，定义权不等于数据权 |
| Snowflake 语义视图 | 语义视图 | SQL DDL 或 Snowflake 自有 YAML | 纳入 Snowflake RBAC，非 owner 需语义视图本身的 SELECT |
| dbt Semantic Layer | 语义模型、实体、维度、指标 | dbt 项目 YAML | 接受 Ossie，但只接受 0.1.0 与 0.1.1 |
| Databricks Unity Catalog | Metric View | YAML，经 `CREATE VIEW ... WITH METRICS` | 与 UC 同一层级权限模型，不新增权限类型 |
| DataHub | Domain、Glossary Term、Term Group | UI 表单或 YAML/CLI | 平台权限加 Metadata Policy，不承载指标执行 |

#### 行过滤：Gravitino、Ranger、Unity Catalog、OPA

| 维度 | Gravitino 2.0 | Apache Ranger | Databricks Unity Catalog | OPA |
|---|---|---|---|---|
| 规则挂载点 | 标签加 selector | 标签服务内的标签，策略项级行过滤与脱敏 | 表或列的 UDF 绑定，或 catalog/schema 的 ABAC 策略 | 任意输入，Rego 决策 |
| 行过滤表达 | `restricted-sql-v1` 闭集 | `filterExpr` 字符串 | 标量 SQL UDF，返回 BOOLEAN | 无内建行过滤或脱敏算子 |
| 列脱敏 | 九个闭集函数映射成 Iceberg action | `dataMaskType` 加表达式 | 列级 SQL UDF，每列一个 | 无内建行过滤或脱敏算子 |
| 能否拒绝 | 不能，标签只 allow，RBAC 的 DENY 恒胜 | 能，有 deny 策略项 | 只加访问，不能撤销直接授权 | 由策略作者决定 |
| 执行位置 | Iceberg REST 下发，reader 执行 | 插件在数据路径执行 | 查询引擎执行 | 调用方执行 |

#### 表维护：Gravitino、Iceberg procedures、Databricks、Snowflake

| 维度 | Gravitino TMS | Iceberg Spark procedures | Databricks 预测优化 | Snowflake 自动聚类 |
|---|---|---|---|---|
| 形态 | server 内嵌服务加外部 Spark | 用户自己 CALL | 平台内置，默认开启 | 平台内置服务 |
| 规则载体 | 策略加标签，可挂 catalog、schema、表 | procedure 参数 | 账户、目录、schema、表级开关 | 表级 clustering key |
| 触发 | cron、提交后链式、手动 | 手动 | 平台每日评估 | 持续，按收益决定 |
| 覆盖类型 | 四类，无 sort/cluster | 全部 procedure | OPTIMIZE、VACUUM、ANALYZE | reclustering |
| 前后指标 | 有，写入元数据库 | 过程返回值 | 系统表与历史页 | 历史视图 |

Gravitino 的差异是「策略化、随标签走、能跨 catalog」，不是「维护算法更强」。它包装的仍然是 Iceberg 的那四个 procedure。

#### 引擎矩阵：文档与发布说明的冲突

| 引擎 | 2.0.0 文档 | 发布说明 |
|---|---|---|
| Spark | 3.5、4.0、4.1 | 4.0、4.1 加 3.5，3.3 与 3.4 停止支持 |
| Flink | 1.19、1.20、2.1、2.2 | 只提 2.1 与 2.2 新增 |
| Trino | 469 到 483 | 479 到 483 支持，435 到 439 停止支持 |

三处不一致要按文档执行，但要知道发布说明漏了什么。Flink 1.18 已经从文档里消失，发布说明没有声明；Flink 1.19 和 1.20 仍然支持，发布说明只提 2.x。Trino 的下界文档写 469，发布说明只提 479，440 到 468 的状态没有任何官方表述。升级前按目标版本查对应连接器文档，不要按发布说明的区间做兼容性判断。

### 默认值与版本口径核对

#### Secret 与 KMS

Secret 管理把密码和访问密钥从实体属性里挪出去。创建 catalog、schema、fileset 时可以传 `secretBindings` 或 `secretReferences`，元数据里只留一个 secret URN。读取对象时不再返回明文。读明文只有 `GET .../objects/{type}/{fullName}/secrets` 一条路。`GET …/secrets` 缺 `USE_SECRETS` 时返回 HTTP 200 加空 map，不返回 403，排障时会被误判成「没有配置」；`GET …/secrets/providers` 缺权限则返回 403。

本版唯一被文档点名的 provider 是 `memory`，文档自己写着「Base64, not encryption」，值在重启后丢失，只适合开发和测试。生产级的 Vault 或云 Secrets Manager 实现，文档没有给，需要自己实现 `SecretProvider`。

KMS 更靠前。发布说明的措辞是「为后续版本的加密能力打基础」，实际只有接口。`KmsClient` 只有一个方法 `getKeyProperties`；配置 `gravitino.kms.providers` 和对应 `className` 注册工厂。文档明确写「Gravitino does not ship AWS or Azure factories」，服务端默认没有任何 KMS 客户端。在文档与源码中没有找到 KMS 加密元数据或 secret 的调用路径。把它当加密能力会误判为可用。

#### Iceberg V3

V3 的类型映射覆盖 `variant`、`geometry`、`geography`、`timestamp_ns`，`Null` 映射到 V3 的 `unknown`。`format-version` 支持 1 到 4，默认 2，V3 类型必须用版本 3。发布说明说 API 和 Spark、Flink、Trino 连接器都支持，但三个连接器分册里都没有 V3 类型的细则，Iceberg REST 服务文档全文也没有 v3 字样。能确认的是 API 与类型映射，连接器侧只有发布说明一处表述，上线前要在目标引擎上建表验证。

列默认值只能读，不能通过 Gravitino API 写。`unknown` 必须是可空列，只能通过 schema evolution 提升为具体类型。`geometry` 和 `geography` 不能做 identifier field，因为 Iceberg 不定义它们的相等性。

#### REST 三项增强

服务端扫描规划在计划完成时返回结构化 `file-scan-tasks`，不再输出旧版 `plan-tasks`；哪些轮询端点已经实现，文档没有给出白名单。幂等写和联邦的机制见正文默认值一节，这里补充存储与鉴权细节。

幂等写最需要注意。请求身份只看方法、路径和查询参数，不比较请求体。同一个 key 配一个改过的请求体，会重放第一次的响应，不会执行新请求。默认的 in-memory 存储是节点本地的，多副本下不保证去重，重试会重复执行。要用 JDBC 存储，多副本必须共享同一个 MySQL 或 PostgreSQL，时钟同步，且 key 生命周期要大于最长请求时间加时钟偏差。

联邦的风险在安全默认值。REST backend 默认 `disable-rest-authz=true`，IRC1 只做代理，鉴权交给 IRC2。如果 IRC2 本身不鉴权，这条链路未启用鉴权。文档本身有警告。改用服务账号模式时，IRC1 会强制鉴权，不受这个开关影响。

#### MCP server

MCP 工具表从 1.3 的 34 个增加到 91 个。新增的主要是写工具，覆盖标签、catalog、schema、表、模型、topic、fileset，另有 view 和 partition 的读工具，以及语义层、域、术语、知识库文章的工具组。每个工具调用可以单独指定 metalake。

认证有三种。静态 token 适合 stdio；OAuth client credentials 提供服务身份；HTTP 模式下每个请求的 `Authorization` 头会原样转发给 Gravitino，鉴权由 Gravitino 做，MCP 服务自己不做访问决策。审计日志是一个 JSON Lines 文件，字段包括时间、主体、工具、结果、metalake、目标类型与名称、错误类型与分类。

发布公告说「新增认证、逐请求鉴权和审计日志」，这个表述包含了 1.3 已有的能力。1.3 已经有逐请求转发和审计日志，2.0 的增量是 OAuth 服务身份、拒绝服务身份回退的开关、审计字段扩充和写工具。

服务身份回退的风险见正文默认值一节。

从文档与实现看，MCP 侧没有 OAuth 资源服务器那一套，未发现 RFC 9728 元数据、`WWW-Authenticate` 声明或 token audience 校验。它把凭据透传给 Gravitino，鉴权完全下推。规范允许「不做授权方」，但这也意味着 MCP 层不能作为独立的安全边界。

### 取证方法与未决问题

#### 取证方法与口径

四个方向分别取证，再逐条回查官方文档与源码。源码基线为 `branch-2.0` HEAD `2bd16e1`（2.0.1-SNAPSHOT）；行为断言以 2.0.0 文档为准，代码只用于判断实现是否存在。业务语义层和访问规则部分以文档站 2.0.0 为准，表维护补充了 `design-docs` 与 `maintenance/` 源码，其他更新部分补充了 Iceberg REST OpenAPI 和 MCP 规范。三方口径冲突时保留冲突，并写清各自出处。竞品信息只取各自官方文档，搜索工具本次不可用，未覆盖到的能力一律标未证实。

#### 术语

| 术语 | 简要解释 |
|---|---|---|
| Gravitino | 跨引擎、跨 catalog 的元数据目录，2.0 加入语义与维护，权限改为标签驱动 |
| metalake | 顶层租户，下面挂 catalog、schema 和表 |
| 业务域（Domain） | 给数据资产分组的业务分类，成员由标签派生 |
| 归属域 | 术语或知识库文章所属的业务域 |
| Ossie | 跨工具交换语义定义的开放规范，仍是 draft |
| KMS | 密钥管理服务，这一版只有接口 |
| MCP | Agent 调用外部工具的协议，这里是 Gravitino 的 MCP server |
| TMS | 表维护服务 |
| IRC | Iceberg REST 服务，Gravitino 的 Iceberg REST 实现 |
| alpha / experimental | 官方成熟度标记，alpha 更早，experimental 更不稳定 |

#### 未决问题

- 行过滤的失败状态码与 fail-open 行为。文档只写「失败即失败」，源码抛 `IllegalStateException`，没有专门的 HTTP 映射。
- Ossie 的版本收敛。Gravitino 默认 0.2.0.dev0 与 0.3.0.dev0 并存，Ossie 规范判 0.2.0.dev0 非法，dbt 只接受 0.1.x。三方什么时候对齐，没有 roadmap。
- 扫描规划实现了哪些端点。文档只承诺 `completed` 返回 `file-scan-tasks`，没有端点白名单。
- KMS 的后续调用点。发布说明说为后续加密打基础，本次调研没有找到实际加密路径。
- 表维护指标与 CLI 指标是否合并。两套存储是否互通，文档没写。
- MCP gateway 与 MCP server 的关系。发布说明提到 gateway 页面，MCP 文档没有这个概念。
- Lance 是否支持标签化授权。共用授权器，架构上应生效，文档与集成测试没有覆盖。
- 行过滤与表维护的性能数据。两边都没有官方基准。

#### 来源

官方文档路径均相对于 `https://gravitino.apache.org/docs/2.0.0`。

官方文档（2.0.0）：

- 业务语义层：`/domains`、`/business-glossary`、`/knowledge-base-articles`、`/semantic-models`、`/ontologies-and-mappings`、`/manage-domains-in-gravitino`、`/manage-glossary-terms-in-gravitino`、`/manage-semantic-model-metadata-using-gravitino`、`/manage-ontologies-and-mappings-in-gravitino`
- 访问控制：`/tags`、`/policies`、`/manage-tags-in-gravitino`、`/manage-policies-in-gravitino`、`/security/access-control`、`/security/authorization-pushdown`、`/iceberg-rest-service`、`/lance-rest-service`
- 维护：`/table-maintenance-service/optimizer`、`/table-maintenance-service/service`、`/local-job-executor`、`/k8s-job-executor`、`/manage-jobs-in-gravitino`、`/metrics`
- 接口与其他：`/security/secret-manager`、`/gravitino-server-config`、`/lakehouse-iceberg-catalog`、`/gravitino-mcp-server`、`/spark-connector/spark-connector`、`/flink-connector/flink-connector`、`/trino-connector/requirements`、`/trino-connector/sql-support`、`/migration-guide`、`/how-to-upgrade`

规范与源码：

- Apache Ossie 规范：`https://github.com/apache/ossie/blob/main/core-spec/spec.md`、`https://github.com/apache/ossie/blob/main/ontology/ontology.md`
- Apache Iceberg 规范：`https://iceberg.apache.org/spec/`
- Iceberg REST OpenAPI：`https://github.com/apache/iceberg/blob/main/open-api/rest-catalog-open-api.yaml`
- Gravitino 源码：`https://github.com/apache/gravitino/tree/branch-2.0`（`maintenance/`、`iceberg/`、`lance/`、`core/`、`design-docs/`）
- 发布说明：`https://github.com/apache/gravitino/releases/tag/v2.0.0`
- MCP 授权规范：`https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization`

对照方：

- Snowflake 语义视图：`https://docs.snowflake.com/en/user-guide/views-semantic/overview`
- dbt Semantic Layer：`https://docs.getdbt.com/docs/build/semantic-models`、`https://docs.getdbt.com/docs/build/ossie-semantic-models`
- Databricks Metric View：`https://docs.databricks.com/aws/en/uc-semantics/metric-views`
- Databricks 行过滤与列脱敏：`https://docs.databricks.com/aws/en/data-governance/unity-catalog/filters-and-masks/`
- DataHub Domain：`https://docs.datahubproject.io/docs/domains/`；Glossary：`https://docs.datahubproject.io/docs/glossary/business-glossary/`
- Apache Ranger 策略模型：`https://ranger.apache.org/apidocs/json_RangerPolicy.html`
- OPA：`https://www.openpolicyagent.org/docs/latest/`

说明：本次调研 `web_search` 返回 402，竞品信息只从各家官方文档与 sitemap 直取，未覆盖到的能力标为未证实。
