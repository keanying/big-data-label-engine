# 统一指标平台 / 指标中台 / 语义层（Metrics & Semantic Layer）调研笔记

> 调研时间：2026-12-08。来源以官方文档、官方博客与新闻稿为主；第三方博客/聚合站已注明。未能核实的信息放在各节「Gaps」。
> 用途：为大数据 SaaS 产品「统一指标」模块及「定义→发布→API 服务化」流程提供事实依据。

---

## 一、海外产品如何建模指标、如何对外提供服务（dbt / MetricFlow / OSI、Cube、AtScale、Looker、Snowflake、Databricks、Malloy）

### Takeaway
到 2026 年，海外语义层已经形成相对统一的建模范式：「语义模型/逻辑表 + 实体/关系 + 维度（含时间维与粒度） + 度量/事实 + 多类指标（simple/ratio/cumulative/derived/conversion）」。服务方式有两条路线：一是独立语义层（dbt、Cube、AtScale），通过 JDBC/Arrow Flight SQL、GraphQL、REST、Postgres 协议等多种接口出数，并配合缓存和预聚合；二是数仓原生对象（Snowflake Semantic Views、Databricks Metric Views），直接用 SQL 查询，并接入引擎自带的物化改写。OSI（2026 年已进入 Apache 孵化，名为 Apache Ossie）正在推动这些指标定义在不同厂商之间互通。

### Cited Findings

**dbt Semantic Layer / MetricFlow**
- dbt 的指标分 5 类，各有必填参数：
  - Simple：须有 `agg`，可选 `expr`、`percentile`、`non_additive_dimension`、`agg_time_dimension`、`join_to_timespine`、`fill_nulls_with`；
  - Ratio：须有 `numerator`/`denominator`，filter 可同时作用于分子和分母，也可分别设置；
  - Cumulative：须有 `input_metric`，可选 `window`、`grain_to_date`、`period_agg`，不指定窗口时累计全部历史；
  - Derived：须有 `expr` + `input_metrics`，例如 `revenue - cost`；
  - Conversion：须有 `entity`、`calculation`（`conversion_rate`/`conversions`）、`base_metric`、`conversion_metric`，可选 `window`、`constant_properties`。
  — [dbt Docs: Metrics overview](https://docs.getdbt.com/docs/build/metrics-overview)
- 时间粒度在时间维度列上用 `granularity` 声明（hour/day/month 等）。查询时只能上卷到不细于原生粒度的级别。指标继承模型级 `agg_time_dimension`，也可以逐个覆盖。Filter 是 Jinja 字符串，可以引用 `Entity()`、`Dimension()`、`TimeDimension()`、`Metric()`。 — [dbt Docs: Metrics overview](https://docs.getdbt.com/docs/build/metrics-overview)
- 只用到单个语义模型维度的指标定义在 `semantic_model -> metrics` 下；高级指标放在顶层 `metrics` 键下（Simple 指标不能放顶层）。 — [dbt Docs: Metrics overview](https://docs.getdbt.com/docs/build/metrics-overview)
- 服务接口：
  - JDBC API 基于开源 JDBC 驱动和 **Arrow Flight SQL** 协议，DataGrip 等通用 JDBC 客户端可以直连；
  - GraphQL API 用来探索和查询指标、维度，多租户北美端点为 `https://semantic-layer.cloud.getdbt.com/api/graphql`；
  - 鉴权用带「Semantic Layer Only」与「Metadata Only」权限的 service token，或个人访问令牌；
  - 缓存、多凭证等能力只在 Enterprise/Enterprise+ 提供。
  — [dbt Docs: JDBC](https://docs.getdbt.com/docs/dbt-apis/sl-jdbc)；[dbt Docs: GraphQL](https://docs.getdbt.com/docs/dbt-apis/sl-graphql.md)；[dbt pricing docs](https://docs.getdbt.com/docs/platform/billing/how-pricing-works)
- dbt Semantic Layer 于 2023 年 10 月 GA（旧信息）。 — [dbt release note Oct-2023](https://docs.getdbt.com/docs/dbt-versions/release-notes/Oct-2023/sl-ga)

**OSI（Open Semantic Interchange）/ Apache Ossie**
- dbt Labs 在 Coalesce 2025 上宣布开源 MetricFlow 并加入 OSI。2026-01-29 的博客称首版 OSI 规范已发布，仓库采用 Apache 2.0 许可，覆盖 datasets、metrics、dimensions、relationships、context 五类构件，目标是让不同工具、平台和 AI 应用对语义的解释保持一致。 — [dbt Labs: The OSI spec updates (2026-01-29)](https://www.getdbt.com/blog/the-osi-spec-updates)
- Tableau 称该版本为 v0.1，已在 GitHub 发布；工作组成员还包括 Databricks、AtScale 等语义层厂商。 — [Tableau blog](https://www.tableau.com/blog/ending-semantic-drift-unified-business-logic-foundation)
- 项目已进入 Apache Incubator，更名为 **Apache Ossie (incubating)**，规范、社区和使命不变。 — [ossie.apache.org updates](https://ossie.apache.org/updates/)；[What the OSI spec means for metrics](https://ossie.apache.org/updates/what-the-osi-spec-means-for-metrics-semantics-and-ai/)
- 来源冲突：搜索摘要称 MetricFlow 以 Apache 2.0 开源并作为 OSI 参考实现，但 dbt 博客全文只说明 OSI 规范仓库采用 Apache 2.0，没有写 MetricFlow 的许可证。 — [dbt Labs blog](https://www.getdbt.com/blog/the-osi-spec-updates)

**Cube（Cube Cloud；D3 已并入）**
- REST API 端点（默认前缀 `/cubejs-api`）：
  - `/v1/load`：执行查询；
  - `/v1/meta`：查看模型元数据；
  - `/v1/sql`：返回生成的 SQL；
  - `/v1/cubesql`：SQL API；
  - `/graphql`：GraphQL API；
  - `/v1/pre-aggregations/jobs`：预聚合任务。
  — [Cube Docs: REST API](https://docs.cube.dev/reference/core-data-apis/rest-api)
- 查询 JSON 由 `measures`、`dimensions`、`filters`（member/operator/values）、`timeDimensions`（dimension/dateRange[/granularity]）、`limit` 组成。 — [Cube Docs: REST API](https://docs.cube.dev/reference/core-data-apis/rest-api)
- 鉴权与访问控制：
  - `Authorization` 头里放 JWT，JWT 中的 security context 用于 `queryRewrite`，实现行级权限/多租户；
  - API scope 分 meta/data/graphql/sql/jobs，可以在全局或单个请求上收窄。
  — [Cube Docs: REST API](https://docs.cube.dev/reference/core-data-apis/rest-api)
- 长查询处理：慢查询会先返回 HTTP 200 + `{"error":"Continue wait"}`，客户端重复发送同一请求直到拿到结果，即长轮询。也支持 WebSocket 订阅。 — [Cube Docs: REST API](https://docs.cube.dev/reference/core-data-apis/rest-api)
- 缓存与预聚合：有 `stale-if-slow`、`stale-while-revalidate`、`must-revalidate`、`no-cache` 四种缓存策略，用 refresh key 判断数据新鲜度。预聚合存放在 Cube Store。 — [Cube Docs: REST API](https://docs.cube.dev/reference/core-data-apis/rest-api)
- Cube 于 2025-06-02 推出 D3（agentic analytics），2025-10-29 正式发布时去掉了 D3 品牌，定位为「基于通用语义层的 agentic analytics 平台」（第三方整理）。 — [Latent Space wiki: Cube](https://latent.space/wiki/cube-dev-7bf24b86/)

**AtScale**
- AtScale 2024-06 推出基于消耗量的灵活定价和免费试用（旧信息）。 — [BusinessWire 2024-06-06](https://www.businesswire.com/news/home/20240606134196/en/)
- 入选 GigaOm 2025 Semantic Layer Radar 的 Leader / Fast Mover（厂商自述；据搜索摘要，未打开原文核实）。 — [搜索结果汇总，见 AtScale 新闻](https://snowflake.atscale.com/?p=28366)

**Looker / LookML**
- Google 于 2024-08 发布 Looker **Open SQL Interface** 和通用 JDBC 驱动，把 LookML 模型以数据库 schema 的形式暴露给 Tableau、ThoughtSpot、Mode 等工具。查询语法为 GoogleSQL，度量必须包在 `AGGREGATE()` 函数里；不支持窗口函数和子查询。连接器只支持基于 BigQuery 的 LookML 模型。 — [Google Cloud blog: Opening up the Looker semantic layer](https://cloud.google.com/blog/products/business-intelligence/opening-up-the-looker-semantic-layer)；[Looker Docs: SQL interface](https://docs.cloud.google.com/looker/docs/sql-interface?hl=en)

**Snowflake Semantic Views**
- 语义视图是 schema 级对象，由以下部分组成：
  - logical tables：对应业务实体；
  - relationships：逻辑表之间的连接；
  - facts：行级属性；
  - metrics：聚合指标；
  - dimensions：分组和过滤属性。
  — [Snowflake Docs: Semantic views overview](https://docs.snowflake.com/en/user-guide/views-semantic/overview)
- 创建方式有 Semantic Studio、Semantic View Autopilot（可导入 YAML、Tableau、Power BI 文件）、`CREATE SEMANTIC VIEW` SQL 和 Snowsight 向导。Cortex Analyst REST API 在请求中指定语义视图，Cortex Agents 也可以把语义视图当工具用于自然语言问数。 — [Snowflake Docs: Semantic views overview](https://docs.snowflake.com/en/user-guide/views-semantic/overview)
- 用标准 SQL SELECT 子句查询语义视图于 **2026-03-02 GA**；语义视图变量于 **2026-06-26 GA**；verified queries 相关发布见 2026-04-05 release note。 — [Snowflake release note 2026-03-02](https://docs.snowflake.com/en/release-notes/2026/other/2026-03-02-semantic-views-standard-sql)；[Snowflake release note 2026-06-26](https://docs.snowflake.com/release-notes/2026/other/2026-06-26-semantic-views-variables)；[2026-04-05 verified queries](https://docs.snowflake.com/En/release-notes/2026/other/2026-04-05-semantic-views-verified-queries)
- Semantic View Autopilot 于 2026-02-03 GA（第三方 Atlan 指南，未经官方核实）。 — [Atlan guide](https://atlan.com/know/snowflake/snowflake-semantic-views/)

**Databricks Unity Catalog Metric Views**
- 2026-04-02 官方博客：Unity Catalog Business Semantics（含 Metric Views）**GA**。UI 编辑器处于 Public Preview。**Materialization 仍是 Preview**，提供自动预聚合、增量刷新、自动选择最优物化的查询改写，路由对用户透明。 — [Databricks blog 2026-04-02](https://www.databricks.com/blog/redefining-semantics-data-layer-future-bi-and-ai)
- Metric View 核心实现正在开源到 Apache Spark（SPARK-54119）；Databricks 已加入 Apache Ossie。 — [Databricks blog](https://www.databricks.com/blog/redefining-semantics-data-layer-future-bi-and-ai)
- 建模能力：用 YAML 或 SQL DDL 定义 source/fields/measures/filters，支持星型和雪花模型的多级 join；window measures 支持移动平均、同环比、累计；可以用参数在查询时绑定值；有 agent metadata（同义词、显示名、格式）；metric view 之间的 relationships 处于 Beta。指标「定义一次」，引擎按任意分组自动生成计算。 — [Databricks Docs: Metric views](https://docs.databricks.com/gcp/metric-views)
- 消费端：AI/BI Dashboards、Genie、Notebook、SQL，以及 Sigma（实时查询）、Omni/Collibra（双向同步）；Tableau（2026 年末）和 ThoughtSpot 已宣布计划支持。 — [Databricks blog](https://www.databricks.com/blog/redefining-semantics-data-layer-future-bi-and-ai)
- 第三方观点：Snowflake 语义视图和 Databricks 指标视图不能互相查询（Colrows 博客，属厂商评论）。 — [Colrows comparison](https://colrows.com/blogs/snowflake-semantic-views-vs-databricks-metric-views/)

### Inferences（【假设/推断】以下为基于上方引用的推理，非直接来源事实，需验证）
- 跨厂商的最小公共建模集合是：数据集/逻辑表、实体/关系（join 路径）、维度（含时间维与原生粒度）、度量/事实，以及指标类型（简单、比率、累计/窗口、派生/表达式、转化）。我们的「统一指标」元模型可以直接对齐 OSI 的五类构件（datasets / metrics / dimensions / relationships / context），以便将来导入导出，兼容 dbt、Snowflake、Databricks。
- 「动态查询 API」的主流协议形态有三种：结构化 JSON（Cube `/v1/load` 风格：measures + dimensions + timeDimensions + filters）、GraphQL、类 SQL（JDBC/Arrow Flight SQL/Postgres wire，度量用 `MEASURE()`/`AGGREGATE()` 包装）。SaaS 产品建议优先做 JSON REST，再加 SQL/JDBC 方便 BI 接入。
- Cube 的「Continue wait」长轮询和 Databricks 的「物化 + 透明改写」，分别对应「异步查询」和「自动加速」两个关键设计点。前者在 API 层解决超时，后者在引擎层解决成本和延迟。
- 数仓原生语义对象（Snowflake、Databricks）正在挤压独立语义层的空间；独立厂商（dbt、Cube、AtScale）转向「跨引擎 + AI agent / MCP + 开放标准」作为差异化。

### Gaps
- Malloy 的最新状态（2026 年）没有搜到资料，未纳入。
- Looker Modeler 独立产品的现状、定价没有找到。
- Snowflake `SEMANTIC_VIEW()` 子句语法细节、Databricks `MEASURE()` 函数细节没有在抓取页中出现（据已知常识二者存在，但本次未取证）。
- AtScale 的建模细节（SML、MDX/DAX 接口）本次没有抓取官方文档。
- OSI v1.0 是否已经发布没有确认；搜索结果最新的是 2026 年初的 v0.1。

---

## 二、国内指标平台：概念体系（原子/派生/复合、业务限定、统计周期、口径、血缘）与主要产品

### Takeaway
国内指标平台大体沿用阿里 OneData 体系：「派生指标 = 原子指标 + 业务限定 + 统计周期 + 统计粒度」，复合（衍生）指标再由派生指标经四则运算或比率得到。新一代产品（Aloudata CAN、Kyligence Zen、数势）把这套定义从「建模设计规范」变成「可直接查询的语义层」：定义即开发、创建时自动判重，并提供指标查询 API；同时叠加大模型问数（ChatBI/Agent）作为卖点。

### Cited Findings

**阿里 Dataphin（OneData 方法论）**
- 指标体系由原子指标、业务限定、统计周期和统计粒度组成。
  - 原子指标是「对指标统计口径和计算逻辑的抽象」，例如支付金额，体现「设计即开发」；
  - 业务限定类似 SQL `where` 条件，不含时间区间；
  - **派生指标 = 原子指标 + 业务限定 + 统计周期 + 统计粒度**，其中统计粒度和时间周期必选，业务限定可选；
  - 派生指标唯一归属于一个原子指标，并继承它的主题域；
  - 衍生指标在派生指标基础上组合计算，例如由「最近 30 天到店人数」和「最近 30 天购买人数」算出购买转化率。
  — [Dataphin 新建派生指标](https://help.aliyun.com/zh/dataphin/semimanaged-v4/user-guide/new-derived-indicator)；[Dataphin 创建派生/衍生指标](https://help.aliyun.com/zh/dataphin/semimanaged-v4/user-guide/create-a-logical-summary-table)；[Dataphin 核心概念](https://help.aliyun.com/zh/dataphin/product-overview/core-concepts)；[Dataphin 统计指标入门](https://help.aliyun.com/zh/dataphin/fullmanaged/getting-started/the-statistical-index)
- Dataphin 3.3 起术语调整：维度改称业务对象，业务过程改称业务活动，数据域改称主题域，业务板块改称数据板块。 — [Dataphin 文档（同上搜索结果）](https://help.aliyun.com/zh/dataphin/product-overview/core-concepts)
- Dataphin 有 OpenAPI 限流等级与版本要求的说明（可作为限流分级设计参考）。 — [Dataphin OpenAPI 限流等级](https://help.aliyun.com/zh/dataphin/fullmanaged/user-guide/api-current-limit-level-and-version-requirements)

**Aloudata CAN（大应科技，NoETL 指标平台）**
- 官方文档把指标分为三类：
  - 基础指标（basic metric）：直接来自源数据的度量，如销售额、订单数、PV；
  - 派生指标：在基础指标上通过三种方式定义——**业务限定**（按业务规则过滤）、**时间限定**（时间范围 + 粒度，可做 max/avg/sum/min 统计）、**衍生方法**（占比、同比/环比、排名）；
  - 复合指标：由一个或多个基础/派生指标经四则运算组合，例如利润率、净增长、加权指数。
  — [Aloudata CAN Docs: Metric overview](https://docs.can.aloudata.com/en/user-guide/metric-definition/metrics/metric-overview.html)
- 「指标定义」覆盖定义、开发、发布、变更管理、下线的完整生命周期，对象包括数据集、维度和指标。 — [Aloudata CAN Docs: Metric definition overview](https://docs.can.aloudata.com/en/user-guide/metric-definition/overview.html)
- 查询 API 支持时间限定的快捷写法（近 N 日、本日至今、当前、本年至今），也支持通用写法：在 `metricDefinitions` 中用 `refMetric` 加 `period` 引用基础指标、设定时间范围。这意味着可以在 API 调用时临时组合出派生指标。 — [Aloudata CAN: API 时间限定语法说明](https://docs.can.aloudata.com/API-%E6%97%B6%E9%97%B4%E9%99%90%E5%AE%9A%E8%AF%AD%E6%B3%95%E8%AF%B4%E6%98%8E.html)
- 定义新指标时配置基础度量、业务限定和统计周期，系统在创建时**自动判重**，保证全平台口径唯一（来自搜索摘要中某篇阿里云开发者社区文章的片段；抓取 1752346 号文章（2026-07-31）时正文未加载，无法逐字核实，引用强度：弱）。 — [阿里云开发者社区：为什么说指标定义的过程本身就是治理过程](https://developer.aliyun.com/article/1752346)
- 指标加速（物化）模块是需要单独开通的附加模块（据搜索摘要转述，原文为英文「The metric acceleration module is an add-on module. Contact Aloudata staff to enable it.」；具体页面未打开核实）。 — [Aloudata CAN Docs（搜索摘要）](https://docs.can.aloudata.com/en/user-guide/metric-definition/overview.html)
- 厂商宣传数据：「减少 70% 以上指标开发维护成本」「TCO 节约可达 50%」「释放超过 1/3 服务器资源」。来自 2026-02-02 社区文章，正文未能抓取，无法确认是否专指 CAN，属于营销口径。 — [阿里云开发者社区 2026-02-02](https://developer.aliyun.com/article/1710005)
- 获奖：DataFun 2025 年度「技术领先企业」，以及 Aloudata Agent 的 Data+AI 创新奖。 — [阿里云开发者社区](https://developer.aliyun.com/article/1711423)

**Kyligence（Kyligence Zen / 指标平台）**
- 由 Apache Kylin 创始团队于 2016 年创立，产品线包括 Kyligence Enterprise（OLAP 引擎）和 Kyligence Zen（一站式低代码指标平台，覆盖指标定义、采集、分析，并提供开放 API 对接 BI/SaaS）。 — [Kyligence brochure (2023)](https://siteprod-s3-cdn.kyligence.io/2023/03/1678951527-Kyligence_brochure.pdf)；[TrustRadius](https://www.trustradius.com/products/kyligence/details)

**数势科技（SwiftMetrics / 指标平台 3.0 / SwiftAgent）**
- 2024 年 3 月发布大模型增强的指标平台 3.0，定位「自动化指标工厂」，覆盖指标定义、开发、管理、查询和应用，配套智能分析助手 SwiftAgent。 — [投资界 2024-03-29](https://news.pedaily.cn/20240329/82984.shtml)
- 融资：数亿元 Pre-A 轮，深创投领投、大湾区基金跟投（报道未给出明确日期）。 — [投资界 2022-10](https://news.pedaily.cn/202210/502026.shtml)
- 客户：上海银行「智能问数平台」（2025-03 至 2025-09），永辉超市（2020-11，统一指标口径）。 — [数智化案例展：上海银行](https://datayuan.substack.com/p/182)；[钛媒体](https://www.tmtpost.com/6042030.html)

**腾讯云**
- 腾讯云有 `QueryMetric` API：业务系统传入指标、维度和过滤条件获取指标计算结果，超时 30 秒。 — [腾讯云文档](https://cloud.tencent.com/document/product/1267/126123)

### Inferences（【假设/推断】以下为基于上方引用的推理，非直接来源事实，需验证）
- 国内客户普遍熟悉「原子 / 派生 / 复合（衍生）」术语，产品界面建议沿用：原子指标（=基础度量，绑定数据集字段 + 聚合方式）→ 派生指标（+ 业务限定 + 时间周期 + 粒度/维度）→ 复合指标（表达式），再加上同环比、占比、排名等「衍生方法」模板。
- Aloudata 的 `refMetric + period` 说明「查询时临时派生」可行。动态查询 API 可以支持两种形态：已发布指标的直接查询，以及基于原子指标即席组合的派生查询；后者需要权限和成本控制。
- 「创建时判重」是解决口径不一的关键治理点：用原子指标 + 限定条件 + 周期的结构化签名做唯一性校验，比靠人工审核命名更可靠。
- 国内产品明显把「指标平台 + 大模型问数 Agent」打包（Aloudata Agent、SwiftAgent、Kyligence AI Copilot），指标语义层被当作 ChatBI 的防幻觉基础。

### Gaps
- 网易有数 EasyMetrics、火山 DataLeap 指标、衡石 HENGSHI 指标、Dataphin 指标 API 的具体文档和定价，本次没有搜到可引用的一手资料。
- 字节、美团、快手内部指标平台的公开分享（DataFun / InfoQ）本次没有取到，建议后续专门检索。
- Aloudata 近期（2024–2026）融资：只查到 2021 年天使轮（数千万元）和 Pre-A（红杉中国关联主体持股）。 — [36氪 PitchHub](https://pitchhub.36kr.com/project/2316509184395526)；[CB Insights](https://www.cbinsights.com/company/aloudata/)。没有找到 2025 年轮次。
- 指标血缘、版本管理的具体实现细节（各产品）没有抓到文档。

---

## 三、「指标/数据集即 API」：数据服务产品的 API 生成、参数、鉴权、限流、SLA、缓存、版本，以及「固定快照 ID」与「实时动态查询」

### Takeaway
国内「数据服务」类产品（以 DataWorks 数据服务为代表）的模式是：选数据源和表（向导模式）或写 SQL（脚本模式，支持 MyBatis 动态标签）→ 配置请求/返回参数、分页、超时和条数上限 → 测试 → 提交版本 → 审批发布到 API 网关，由网关负责鉴权和流控。语义层产品（Cube、dbt）则不为每个查询单独生成 API，而是提供一个通用查询端点，靠语义模型和 JWT/token 做权限。我们的产品可以同时支持两种形态：「动态指标查询 API」（通用端点）和「固化数据集 API / 快照 ID」（按配置生成的专用端点或数据集）。

### Cited Findings

**阿里 DataWorks 数据服务**
- 生成方式有向导模式和脚本模式。
  - 向导模式：在界面选数据源和表，仅支持同一数据源内的多表关联；
  - 脚本模式：自写 SQL，支持多表关联、复杂查询和聚合；又分基础 SQL 和高级 SQL，高级 SQL 支持 MyBatis 标签（if/choose/when/otherwise/trim/foreach/where），可做可选参数的动态 SQL。
  — [DataWorks：通过脚本模式生成 API](https://help.aliyun.com/zh/dataworks/user-guide/create-an-api-by-using-the-code-editor)；[DataWorks：通过数据源生成 API](https://help.aliyun.com/document_detail/73272.html)
- 请求参数配置：
  - 名称以英文开头，不超过 64 字符；
  - 类型可选 STRING/INT/LONG/FLOAT/Double/Boolean；
  - 位置为 QUERY 或 Body（GET 只支持 QUERY；Body 支持 json/xml/form）；
  - 可设必填、示例值、默认值；
  - 返回只支持 JSON。
  — [DataWorks 脚本模式](https://help.aliyun.com/zh/dataworks/user-guide/create-an-api-by-using-the-code-editor)
- 分页与上限：
  - 不开分页时默认最多返回 2000 条；
  - 开分页后自动增加 `pageNum`/`pageSize`/`returnTotalNum` 和 `totalNum`，此时 SQL 中的 limit 失效；
  - 每页上限：公共资源组 2000 条，独享资源组 10000 条；
  - 无请求参数的 API 必须开分页。
  — [DataWorks 脚本模式](https://help.aliyun.com/zh/dataworks/user-guide/create-an-api-by-using-the-code-editor)
- 超时：API 网关共享实例不超过 30000ms；专享实例配合独享数据服务资源组最长 90000ms。资源组可配置内存、超时和单次返回条数上限。 — [DataWorks 脚本模式](https://help.aliyun.com/zh/dataworks/user-guide/create-an-api-by-using-the-code-editor)
- 过滤器：可配前置过滤器（处理请求参数）和后置过滤器（处理结果），支持 Aviator 函数或 Python 函数（后者需专业版及以上）。适合做脱敏、参数校验和结果改写。 — [DataWorks 脚本模式](https://help.aliyun.com/zh/dataworks/user-guide/create-an-api-by-using-the-code-editor)
- 协议与可见范围：支持 HTTP/HTTPS（HTTPS 需在 API 网关绑定独立域名和证书）；可见范围分工作空间和私有（私有 API 暂不支持授权）；MaxCompute 数据源可用 DataWorks 加速服务或 MCQA 加速。 — [DataWorks 脚本模式](https://help.aliyun.com/zh/dataworks/user-guide/create-an-api-by-using-the-code-editor)
- 版本与发布：测试 → 提交生成新版本 → 状态为「可发布」时申请发布 → 有审批流的工作空间需经审批。发布后 API 进入 API 网关并上架 API 市场，生成在线调用地址；授权和调用另见「授权 API」「调用 API」文档。 — [DataWorks 脚本模式](https://help.aliyun.com/zh/dataworks/user-guide/create-an-api-by-using-the-code-editor)；[DataWorks：消费数据（示例）](https://help.aliyun.com/zh/dataworks/user-guide/consumption-data)
- 示例配置：超时 30000ms、单次最多 2000 条、`dt` 分区字段作为请求参数、ADS 表全字段作为返回参数。这是典型的「固定数据集表 + 分区参数」用法。 — [DataWorks：消费数据](https://help.aliyun.com/zh/dataworks/user-guide/consumption-data)
- Hologres 等引擎可以作为 DataWorks 数据服务的高并发低延迟查询底座。 — [Hologres：DataWorks 数据服务](https://help.aliyun.com/zh/hologres/user-guide/dataworks-dataservice-studio)

**火山引擎 DataLeap / 其他**
- 火山 DataSail 数据上报 API 用 Access Key，并按火山签名方案计算 Authentication，由 TOP 网关鉴权，Service 固定为 `dataleap`。可作为火山系 AK/SK 鉴权的参考。 — [火山引擎文档 6984/1133391](https://www.volcengine.com/docs/6984/1133391?lang=zh)
- 火山其他数据面 API 同时支持 API Key（`Authorization: Bearer`）和 Access Key 两种方式。 — [火山引擎文档 85296/1544950](https://www.volcengine.com/docs/85296/1544950)
- DataLeap 数据服务提供可视化、低代码的 API 编排（第三方转载，未经官方核实）。 — [besthub.dev](https://besthub.dev/articles/how-volcano-engine-s-dataleap-platform-transforms-data-service-management-c9cec333463e)

**语义层的通用 API 形态（对比）**
- Cube：单一 `/v1/load` 端点接受结构化查询；JWT 携带 security context 做行级过滤和多租户；按 API scope 做粗粒度权限；有四种缓存策略、Cube Store 预聚合，以及「Continue wait」长轮询处理慢查询。 — [Cube Docs: REST API](https://docs.cube.dev/reference/core-data-apis/rest-api)
- dbt：每个渲染或执行 SQL 的成功请求至少计 1 个 queried metric，即使没有返回数据；元数据请求不计费。这是「按 API 调用计量」的直接先例。 — [dbt Docs: How pricing works](https://docs.getdbt.com/docs/platform/billing/how-pricing-works)
- Cube 定价页把「Compute request limit（daily）」作为套餐限额：Free 1,000/日，Starter 10K（共享）/50K（专享），Premium 及以上不限。Premium 提供 99.95% SLA，Enterprise 提供 99.99% SLA。 — [Cube pricing](https://cube.dev/pricing)

### Inferences（【假设/推断】以下为基于上方引用的推理，非直接来源事实，需验证）
- **两种交付形态的设计建议：**
  - **动态查询 API**（Cube/dbt/Aloudata 模式）：一个通用端点 `POST /metrics/query`，body 包含 metrics[]、dimensions[]、time（grain + range 或快捷周期）、filters[]、order/limit/分页。好处是不必为每个需求生成 API，缺点是成本不可控，需要配额、并发限制、超时转异步（类似 Continue wait 或 job_id 轮询），以及查询缓存/物化命中。
  - **固定数据集 ID**（DataWorks 模式的延伸）：用户在界面选好指标、维度、周期和过滤后「发布」为数据集，生成 `dataset_id` 和版本号。可选两种刷新策略：定时物化生成快照（`snapshot_id`/分区，如 `dt`），或每次实时计算但查询逻辑固定。调用 `GET /datasets/{id}?version=&snapshot=&pageNum=&pageSize=`。好处是口径冻结、可缓存、可计费、可设 SLA，适合下游系统对接。
- 从 DataWorks 可以直接借鉴的工程参数：每页条数上限（2000/10000）、超时分档（30s/90s）、无参数 API 强制分页、前置/后置过滤器（脱敏）、版本提交 → 审批 → 发布、发布到网关后统一鉴权和流控。
- 鉴权建议同时支持 AppKey/AppSecret（HMAC 签名，适合服务端）和 Bearer API Key/JWT（JWT 可以像 Cube 一样携带租户/行级权限上下文）。限流按应用×API 两级配额（QPS + 日调用量），与计费的套餐额度挂钩（参考 Cube 的 daily request limit 和 dbt 的 queried metrics）。
- 版本管理：已发布的指标或数据集 API 应采用「不可变版本 + 别名（latest/prod）」。口径变更要生成新版本，并通知订阅方（基于血缘找到下游 API 调用方）。

### Gaps
- DataWorks 数据服务的具体鉴权方式（AppKey/AppSecret 签名、AppCode 简单认证、无认证）和 API 网关流控策略，本次抓取的页面没有直接说明，需查「授权 API」「调用 API」及 API 网关流控文档。
- 腾讯 WeData 数据服务、火山 DataLeap 数据服务的官方 API 生成、限流和 SLA 文档没有取到。
- Hasura/PostgREST 风格自动 REST，以及 Snowflake SQL API、Databricks Statement Execution API 的异步、结果分块机制，本次没有取证（属于已知产品但未引用）。
- 没有找到任何产品明确用「快照数据集 ID」作为一等公民对外的公开文档案例，这可能是产品差异化机会，但需要进一步验证。

---

## 四、定价、打包与市场/融资

### Takeaway
海外以「开发者/用户席位 + 用量（查询次数、计算单元、部署时长）」的混合计价为主：Cube 按开发者席位 $40–$80/月，加部署和缓存按小时计费；dbt 按 queried metrics 计量；AtScale 采用消耗量定价。国内多为私有化或项目制报价，公开价目很少。资本层面，Snowflake 与 Databricks 分别投资 AtScale 和 Cube，显示数仓巨头在押注语义层。

### Cited Findings
- **Cube Cloud 定价（2026 年页面）：**
  - Free：最多 5 个 workbook，每日 1,000 次计算请求，含 MCP server；
  - Starter：$40/开发者/月，专享部署 $0.60/小时，额外 API 实例 $0.15/小时，Cube Store 缓存 $0.15/小时/worker，每日 10K/50K 次请求；
  - Premium：开发者 $80、Explorer $40、Viewer $20/用户/月，专享部署 $1.20/小时，请求数不限，99.95% SLA，含嵌入式分析；
  - Enterprise：定制价格，99.99% SLA，提供 BYOC、BYOLLM、SAML SSO/SCIM、审计日志、PrivateLink。
  — [Cube pricing](https://cube.dev/pricing)
- Cube 计价模式的演变：第三方称 2025-10 后对直接使用者改为席位制，嵌入式分析保留按算力计费；Dealroom 则记录为 CCU（Cube Consumption Units）消耗计费，可能是旧信息。 — [Latent Space wiki](https://latent.space/wiki/cube-dev-7bf24b86/)；[Dealroom](https://dealroom.co/companies/cube-dev/)
- **Cube 融资：** 2024-06 获 2500 万美元，由 Databricks Ventures 领投，累计 4800 万美元（旧信息）。 — [Cube blog](https://cube.dev/blog/cubes-raises-25-million)；[TechCrunch 2024-06-06](https://techcrunch.com/2024/06/06/cube-is-building-a-semantic-layer-for-company-data/)；[SiliconANGLE](https://siliconangle.com/2024/06/06/cube-reels-25m-semantic-layer-platform/)
- **dbt Semantic Layer 计费：**
  - 按「distinct Queried Metrics」计量：每个渲染或执行 SQL 的成功请求至少计 1，元数据请求不计；
  - 开通范围：Starter / Enterprise / Enterprise+；缓存仅 Enterprise 及以上。
  — [dbt Docs: How pricing works](https://docs.getdbt.com/docs/platform/billing/how-pricing-works)；[dbt SL FAQs](https://docs.getdbt.com/docs/use-dbt-semantic-layer/sl-faqs)
  - 第三方数据（未经官方核实）：Starter 约 $100/用户/月，含 5,000 queried metrics/月；Enterprise 含 20,000；有文章称超额约 $0.075/queried metric，但与其他来源冲突。 — [Colrows: dbt SL pricing 2026](https://colrows.com/blogs/dbt-semantic-layer-pricing/)
- **AtScale：**
  - 2025-12-18 宣布由 Snowflake Ventures 领投的融资，为其「迄今最大一笔股权融资」，金额未公开；
  - 累计融资各聚合源不一致：$157M（Multiples）、$157.78M（CB Insights）、$172.8M（ZoomInfo）；
  - 定价为消耗量计费（2024-06 公布）。
  — [BusinessWire 2025-12-18](https://www.businesswire.com/news/home/20251218641296/en/atscale-announces-equity-financing-led-by-snowflake)；[SiliconANGLE 2025-12-18](https://siliconangle.com/2025/12/18/atscale-raises-funding-round-led-snowflake-ventures/)；[Multiples](https://multiples.vc/private-comps/atscale)；[BusinessWire 2024-06](https://www.businesswire.com/news/home/20240606134196/en/)
- **Kyligence Zen：** 第三方软件目录显示按用户计费，Standard $59/用户/月，Premium 标注 $49（5 用户起，表述存在歧义）；Enterprise 需询价。AWS Marketplace 上为按用量计费。有第三方称 Standard 包含 100,000 次 API 调用/月，未经官方核实。是否有免费版，各来源说法冲突。 — [Capterra](https://www.capterra.com/p/10006707/Kyligence-Zen/)；[G2 pricing](https://www.g2.com/products/kyligence-zen/pricing)；[AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-ypw2otipvxhlc)；[GetApp](https://www.getapp.com/business-intelligence-analytics-software/a/kyligence-zen)
- **数势科技：** 数亿元 Pre-A，深创投领投。 — [投资界](https://news.pedaily.cn/202210/502026.shtml)
- **Aloudata：** 2021 年天使轮（数千万元）和 Pre-A；红杉中国关联主体（深圳红杉瑞辰）持股 15%（36氪资料，可能未更新）。 — [36氪 PitchHub](https://pitchhub.36kr.com/project/2316509184395526)

### Inferences（【假设/推断】以下为基于上方引用的推理，非直接来源事实，需验证）
- 适合我们 SaaS 的打包思路：平台费（工作空间/租户）+ 角色席位（开发者/分析师/只读）+ 用量（API 调用次数或 queried metrics、计算单元、物化存储）+ 高阶能力档位（SLA 99.95%/99.99%、SSO/审计、私有网络、专享资源组）。「按指标数」计费在调研中没有出现，市场上主流是按查询次数或算力计费。
- 「固定数据集 ID」的成本可预测（物化一次、多次读取），可以设计为低单价、高并发档；「动态查询」按调用和算力计费，并设每日配额（参考 Cube Free 1,000/日、Starter 10K/50K/日）。
- Snowflake 投 AtScale、Databricks 投 Cube，说明语义层是数仓厂商争夺 BI/AI 入口的战略位置。独立 SaaS 需要跨引擎能力，或绑定特定数据底座来构建护城河。

### Gaps
- dbt 官方定价页的当期价格和超额单价没有直接抓取验证。
- Aloudata、网易有数、衡石、DataLeap 指标、Dataphin 的公开定价没有找到，国内多为询价或私有化交付。
- 国内指标平台市场规模（IDC/Gartner）没有找到可引用的报告。

---

## 五、常见失败模式（口径不一、治理负担、物化成本）与 NoETL / 虚拟化 + 自动物化的应对

### Takeaway
传统做法（逐需求开发 ETL 宽表和 ADS 表，再为每张表生成 API）会导致同名不同义、表和任务膨胀、重复计算。新范式是「在明细或轻度汇总层上建语义层，指标只定义一次；查询时动态生成 SQL；由系统按查询热度自动物化（预聚合）并透明改写」。Databricks（物化 + 查询改写）、Cube（预聚合 + Cube Store）和 Aloudata（NoETL + 指标加速模块）都走这条路，但自动物化在 Databricks 仍是 Preview，在 Aloudata 是付费附加模块，说明这部分实现难度和成本都不低。

### Cited Findings
- Databricks 指出，传统视图在创建时就把聚合固定了；Metric View「定义一次」，由引擎按任意分组生成计算，从而避免为每种分组建一张表。 — [Databricks Docs: Metric views](https://docs.databricks.com/gcp/metric-views)
- Databricks 物化（Preview）提供自动预聚合、增量刷新、自动选最优物化的查询改写，路由对用户透明。 — [Databricks blog 2026-04-02](https://www.databricks.com/blog/redefining-semantics-data-layer-future-bi-and-ai)
- Cube 推荐用预聚合（Cube Store）降低查询时间，配合 refresh key 和 stale-while-revalidate 等缓存策略；并发打满或重查询时用「Continue wait」长轮询兜底。 — [Cube Docs: REST API](https://docs.cube.dev/reference/core-data-apis/rest-api)
- Aloudata：指标创建时自动判重，保证口径唯一，即「指标定义过程本身就是治理过程」；指标加速（物化）是需要开通的附加模块；宣传口径为减少 70%+ 指标开发维护成本、TCO 节约最高 50%（营销数据）。 — [阿里云开发者社区 1752346](https://developer.aliyun.com/article/1752346)；[阿里云开发者社区 1710005](https://developer.aliyun.com/article/1710005)；[Aloudata CAN Docs](https://docs.can.aloudata.com/en/user-guide/metric-definition/overview.html)
- OSI / Ossie 的出发点是「semantic drift（语义漂移）」：同一指标在不同 BI、AI 工具中定义不一致。解法是建立厂商中立的统一定义交换格式。 — [Tableau blog](https://www.tableau.com/blog/ending-semantic-drift-unified-business-logic-foundation)；[dbt Labs blog](https://www.getdbt.com/blog/the-osi-spec-updates)
- 数仓原生语义对象之间互不可查询（Colrows 观点），意味着多云或多引擎企业仍可能出现口径分裂。 — [Colrows](https://colrows.com/blogs/snowflake-semantic-views-vs-databricks-metric-views/)
- Dataphin 的「设计即开发」和派生指标唯一归属原子指标的约束，体现了用强约束元模型防止口径分叉的治理思路；代价是需要先做数据域、业务过程等规范建模，治理前置成本较高。 — [Dataphin 文档](https://help.aliyun.com/zh/dataphin/semimanaged-v4/user-guide/new-derived-indicator)

### Inferences（【假设/推断】以下为基于上方引用的推理，非直接来源事实，需验证）
- 我们产品的「统一指标」模块应内置以下治理机制：
  1. 结构化定义（原子 + 限定 + 周期 + 粒度）并做签名判重；
  2. 指标负责人、审批、版本和下线流程；
  3. 指标到数据集到 API 调用方的血缘，用于变更影响分析和通知；
  4. 「已认证（certified）」标记，用于区分 AI 问数可用的指标。
- 成本控制建议分三层：语义层动态 SQL（零物化，适合低频）→ 按热度自动物化 / 预聚合 + 透明改写（高频）→ 固定数据集快照（对外 SLA 承诺）。这样把「动态 API」和「固定数据集 ID」统一为同一指标定义的不同物化级别，而不是两套口径。
- 风险点：自动物化在头部厂商仍是 Preview 或付费模块，自研成本高。MVP 可以先做「用户可见的物化策略配置（定时刷新 / 实时）」，再逐步做自动化。
- 对外 API 的 SLA 只能对「固定数据集 / 物化命中」的查询承诺低延迟。动态查询应声明超时上限（参考 DataWorks 的 30s/90s 档）和异步模式。

### Gaps
- 没有找到第三方独立研究量化「口径不一」造成的损失，或语义层带来的 ROI，现有数据均为厂商自述。
- 字节、美团、快手指标平台公开演讲中关于物化策略（如按热度构建 cube、ROI 评估）的细节本次没有取到。
- Gartner 关于语义层或指标平台的公开观点没有找到可引用来源。

---

## 六、专家做法与设计取舍（按功能/能力拆解：共识设计、分歧点、取舍维度、踩坑提醒）

> 规则：每条事实都附来源。未找到来源的判断统一标注为【假设】，放在 Inferences 或 Gaps。「取舍维度」用缩写标注：性能 / 成本 / 一致性 / 权限 / 合规 / 易用性。

### Takeaway
领先产品在以下几点上已有共识：
1. 指标只定义一次，按查询动态组合维度；
2. 在引擎或语义层内部解决 join 扇出导致的重复计算；
3. 时间维度声明原生粒度，只允许向上卷；
4. 区分可加和不可加度量，以决定能否命中预聚合；
5. 物化对用户透明（自动路由和改写）；
6. API 层统一鉴权、分页、超时和配额。

主要分歧有四处：
- join 路径在定义时固定，还是在查询时选择；
- 接口以 SQL 为主，还是以结构化 JSON 或 GraphQL 为主；
- 治理是强流程（审批制），还是「核心指标集中、长尾自助」；
- 物化是用户配置，还是系统自动。

从业者反复提醒的坑：扇出或深坑导致的重复计数；不可加指标（去重计数、均值、比率）被错误二次聚合；口径变更后下游不同步；流程过重导致业务绕开平台；共享凭证无法追责；预聚合覆盖不全时查询失败或结果陈旧。

### Cited Findings

**1. 指标元模型：分层定义（原子 → 派生 → 复合）**
- 共识：
  - 国内采用「派生 = 原子 + 业务限定 + 统计周期 + 统计粒度」，派生指标唯一归属一个原子指标；— [Dataphin](https://help.aliyun.com/zh/dataphin/semimanaged-v4/user-guide/new-derived-indicator)
  - Aloudata 采用「基础 → 派生（业务限定/时间限定/衍生方法）→ 复合」；— [Aloudata CAN Docs](https://docs.can.aloudata.com/en/user-guide/metric-definition/metrics/metric-overview.html)
  - dbt 用 simple/ratio/cumulative/derived/conversion 五类，用 `input_metrics`/`input_metric` 建立依赖。— [dbt Docs](https://docs.getdbt.com/docs/build/metrics-overview)
- 专家建议：命名按「原子指标 + 业务限定 + 统计维度」规则，并由系统强制执行；每个指标绑定模型、字段和计算逻辑。 — [人人都是产品经理，数据干饭人，2021-06-21](https://www.woshipm.com/data-analysis/4735783.html)
- 分歧（组合方式）：Databricks 主张「组合而非复制」，metric view 可以作为其他 metric view 的构件，度量能在表达式中组合（如 tickets per sale），也能跨独立治理的视图在查询时 join。 — [Databricks: Design principles for composable metrics, 2026-12-03](https://databricks.com/blog/beyond-semantic-model-composable-metrics-ai-agents)
- 取舍（一致性 vs 易用性）：分层越严格，口径越统一，但新增需求的上线流程越长。见第 7 点。

**2. Join 安全：扇出（fan trap）与深坑（chasm trap）**
- 问题定义：
  - 一对多 join 会在聚合前复制行，使可加度量被悄悄放大；— [MiniML docs: Fan-out caveat](https://unpkg.com/miniml@1.0.19/documentation/fanout.md)
  - Chasm trap 是同一父表下两条一对多分支相乘，例如某商品 3 笔销售和 2 笔退货 join 后得到 6 行。— [Coginiti glossary](https://coginiti.co/glossary/fan-chasm-traps/)
- 各家解法（分歧）：
  - Looker：symmetric aggregates，要求每个被 join 的 view 有主键，并按主键哈希去重；— [MiniML comparison](https://app.unpkg.com/miniml@1.0.19/files/documentation/fanout.md)
  - Databricks：度量携带「源行身份」，每个源行在每个分组中最多贡献一次，对一对多、多对一、多对多都成立；— [Databricks 2026-12-03](https://databricks.com/blog/beyond-semantic-model-composable-metrics-ai-agents)
  - Coginiti：声明基数，各事实先在自身粒度聚合再合并；— [Coginiti](https://coginiti.co/glossary/fan-chasm-traps/)
  - Cube：社区实践是把风险指标放进 bridge cube。— [Substack: The bridge of Puppini](https://davidsj.substack.com/p/the-bridge-of-puppini)
- 踩坑：并非所有实现都覆盖这些场景。有一份 Snowflake 语义视图草案把扇出/深坑安全和多对多遍历留作后续工作；学术界（Columbia）也把 join 引起的「聚合一致性问题」列为语义层的系统性错误。 — [Google Doc spec draft](https://docs.google.com/document/d/1bEuIb2eUpwesi6cIZ5FOkXMQDh7KAPIjZsWchmLgOAk/export?format=pdf)；[Huang et al.](https://typeset.io/pdf/aggregation-consistency-errors-in-semantic-layers-and-how-to-1wbvptxq.pdf)
- 取舍（定义时 join vs 查询时 join，一致性 vs 灵活性）：
  - 在 YAML 中定义 join 会固定唯一路径，适合只有一种关联方式的场景；
  - 关系约束（relationship constraints）只描述可能的 join，在查询时选择，适合角色扮演维度或多路径场景；
  - 但关系约束目前对角色扮演维度和路径歧义处理不佳，处于 Beta。
  — [Databricks 2026-12-03](https://databricks.com/blog/beyond-semantic-model-composable-metrics-ai-agents)

**3. 时间语义：粒度、累计与窗口**
- 共识：
  - 时间维度声明原生 `granularity`，查询只能上卷到更粗或相同的粒度；累计指标用 `window`/`grain_to_date`；— [dbt Docs](https://docs.getdbt.com/docs/build/metrics-overview)
  - Databricks window measures 支持移动平均、同环比、累计；— [Databricks Docs](https://docs.databricks.com/gcp/metric-views)
  - Aloudata 的 API 支持「近 N 日、本年至今」等快捷时间限定，以及 `refMetric + period` 通用写法。— [Aloudata API 时间限定语法](https://docs.can.aloudata.com/API-%E6%97%B6%E9%97%B4%E9%99%90%E5%AE%9A%E8%AF%AD%E6%B3%95%E8%AF%B4%E6%98%8E.html)
- 踩坑：Databricks 把 window 度量和半可加（semi-additive）度量的进一步支持列为未来工作，说明这类指标在头部产品中也仍不完善。 — [Databricks 2026-12-03](https://databricks.com/blog/beyond-semantic-model-composable-metrics-ai-agents)
- 相关参数：dbt 提供 `non_additive_dimension`（用于余额、库存等半可加场景）和 `join_to_timespine`/`fill_nulls_with`（补齐无数据日期）。 — [dbt Docs](https://docs.getdbt.com/docs/build/metrics-overview)

**4. 查询接口形态**
- 分歧：
  - Databricks 主张以 SQL 为共享接口：防重复的逻辑放在 SQL 引擎里，任何生成 SQL 的工具（包括 Agent）都能获得同样的度量语义；— [Databricks 2026-12-03](https://databricks.com/blog/beyond-semantic-model-composable-metrics-ai-agents)
  - Cube 同时提供 JSON REST（`/v1/load`）、GraphQL（`/graphql`）和 SQL API（`/v1/cubesql`）；— [Cube Docs](https://docs.cube.dev/reference/core-data-apis/rest-api)
  - dbt 提供 JDBC（Arrow Flight SQL）和 GraphQL；— [dbt JDBC](https://docs.getdbt.com/docs/dbt-apis/sl-jdbc)
  - Looker Open SQL Interface 用 JDBC 暴露 LookML，但限制较多：度量要用 `AGGREGATE()` 包裹，不支持窗口函数和子查询。— [Looker Docs](https://docs.cloud.google.com/looker/docs/sql-interface?hl=en)
- 取舍（易用性/生态 vs 可控性）：SQL 接口便于 BI 和 Agent 接入，但需要额外限制 SQL 子集（参见 Looker 的限制）；结构化 JSON 便于做参数校验、权限注入和计费，但 BI 工具需要专门适配。

**5. 物化、预聚合与缓存**
- 共识：物化对用户透明，系统自动匹配和改写。
  - Databricks：自动预聚合、增量刷新、查询改写，处于 Preview；— [Databricks 2026-04-02](https://www.databricks.com/blog/redefining-semantics-data-layer-future-bi-and-ai)
  - Cube：查询匹配到最新的预聚合就用它，否则回源。— [Cube Docs: Using pre-aggregations](https://docs.cube.dev/docs/pre-aggregations/using-pre-aggregations)
- 可加性决定能否复用（关键设计约束）：
  - sum、count、min、max、`countDistinctApprox` 可以二次聚合；
  - avg 和精确 `countDistinct` 不能从部分汇总结果重算，永远不会使用聚合索引。
  — [Cube Docs](https://docs.cube.dev/docs/pre-aggregations/using-pre-aggregations)
- 增量刷新：
  - `partition_granularity` 按时间分区；`incremental: true` 加 `update_window` 只重建近期分区；
  - 默认 refresh key 是 `every: 1 hour`，也可以用 SQL 结果变化触发重建；
  - 建议用较少、较大的分区，因为分区过多会导致构建排队，索引数量还会成倍放大分区数。
  — [Cube Docs](https://docs.cube.dev/docs/pre-aggregations/using-pre-aggregations)
- 取舍（性能 vs 成本 vs 新鲜度）：
  - 预聚合换来更快的查询和更低的数仓负载，代价是构建时间、存储，以及两次刷新之间的数据陈旧；
  - 每加一个索引或分区都会增加构建成本；
  - 新版本在 compaction 完成前可能更慢。
  — [Cube Docs](https://docs.cube.dev/docs/pre-aggregations/using-pre-aggregations)
- 踩坑：rollup-only 模式下，如果预聚合覆盖不全，查询会直接报错；单节点部署中未命中的查询会失败。 — [Cube Docs](https://docs.cube.dev/docs/pre-aggregations/using-pre-aggregations)
- 缓存策略：有 `stale-if-slow`、`stale-while-revalidate`、`must-revalidate`、`no-cache` 四档，本质是在新鲜度与延迟之间按请求选择。 — [Cube REST API](https://docs.cube.dev/reference/core-data-apis/rest-api)
- 商业化信号：Aloudata 把指标加速作为需要开通的附加模块（据搜索摘要），Databricks 的物化仍是 Preview，说明自动物化通常是高阶或付费能力。 — [Aloudata Docs（搜索摘要）](https://docs.can.aloudata.com/en/user-guide/metric-definition/overview.html)；[Databricks](https://www.databricks.com/blog/redefining-semantics-data-layer-future-bi-and-ai)

**6. API 服务化（发布为数据 API）**
- 共识流程（DataWorks）：
  - 生成：向导模式或脚本模式（MyBatis 动态 SQL）；
  - 配置参数：类型、位置、必填、默认值；
  - 分页：默认上限 2000，独享资源组每页最多 10000；
  - 超时：30s，独享资源组加专享网关时 90s；
  - 前置/后置过滤器；
  - 测试 → 提交版本 → 审批 → 发布到 API 网关。
  — [DataWorks 脚本模式](https://help.aliyun.com/zh/dataworks/user-guide/create-an-api-by-using-the-code-editor)
- 长查询：Cube 用 HTTP 200 + 「Continue wait」长轮询，客户端重试同一查询。官方提醒 `continueWaitTimeout` 只是缓解，应优先解决根因（重查询或并发上限）；不再重试的查询会被标记为 orphaned。 — [Cube REST API](https://docs.cube.dev/reference/core-data-apis/rest-api)
- 踩坑：DataWorks 中无请求参数的 API 必须开分页；开分页后 SQL 里的 limit 失效（容易误以为 limit 生效）；私有可见范围的 API 不能授权给他人。 — [DataWorks 脚本模式](https://help.aliyun.com/zh/dataworks/user-guide/create-an-api-by-using-the-code-editor)

**7. 鉴权与权限**
- DataWorks 数据服务支持两种认证：
  - 简单身份认证（AppCode），明文传输，官方要求必须用 HTTPS；
  - 签名认证（AppKey + AppSecret），对请求要素做哈希签名，计算复杂，官方建议用 SDK。
  — [DataWorks: 调用 API](https://help.aliyun.com/zh/dataworks/user-guide/call-an-api)；[API 网关: AppCode 简单认证](https://help.aliyun.com/en/api-gateway/traditional-api-gateway/user-guide/call-an-api-operation-by-using-an-appcode)；[GetDataServiceApplication](https://help.aliyun.com/zh/dataworks/api-getdataserviceapplication)
- 踩坑（权限/合规）：发布 API 时系统会自动创建与工作空间同名的 App，工作空间成员共享同一组 AppKey/AppSecret/AppCode。这样配置简单，但无法区分调用人，凭证泄露会影响整个工作空间。 — [DataWorks: Call an API（英文）](https://help.aliyun.com/en/dataworks/user-guide/call-an-api)
- 语义层做法：Cube 用 JWT 携带 security context，在 `queryRewrite` 中注入行级过滤，并用 API scope 区分 meta/data/sql/graphql/jobs；dbt 使用限定权限的 service token（Semantic Layer Only / Metadata Only）。 — [Cube REST API](https://docs.cube.dev/reference/core-data-apis/rest-api)；[dbt GraphQL](https://docs.getdbt.com/docs/dbt-apis/sl-graphql.md)
- 取舍（易用性 vs 安全/合规）：AppCode 集成最简单，但安全性最低；AK/SK 签名安全，但接入复杂；JWT 能携带租户和行级上下文，适合嵌入式与多租户 SaaS。

**8. 计量与配额**
- dbt：每个渲染或执行 SQL 的成功请求至少计 1 个 queried metric，即使没有返回数据；元数据请求不计。 — [dbt pricing docs](https://docs.getdbt.com/docs/platform/billing/how-pricing-works)
- Cube：按套餐设每日计算请求上限（Free 1,000；Starter 10K/50K；Premium 不限），席位分 Developer/Explorer/Viewer 三种角色，SLA 分 99.95%/99.99% 两档。 — [Cube pricing](https://cube.dev/pricing)
- 取舍（成本可预测 vs 使用积极性）：按调用计量让成本透明，但可能抑制探索性使用；按席位计费可预测，但与算力成本脱钩。Cube 的做法是「席位 + 部署/缓存按小时」的混合模式。 — [Cube pricing](https://cube.dev/pricing)

**9. 治理流程：集中管控 vs 自助效率**
- 从业者观点：
  - 指标管理平台是统一口径的「有效工具」，但代价是「流程的冗长和效率问题」；
  - 规范化与自助 BI 存在冲突，强规范会损害时效；
  - 价值依赖长期积累，见效慢。
  — [人人都是产品经理 2021-06-21](https://www.woshipm.com/data-analysis/4735783.html)
- 口径不一的根因：同名不同义、同义不同名、定义模糊或循环、逻辑不准（例如各平台 UV 去重键不同：UnionID/DeviceID/loginkey）、溯源只能翻代码。 — [人人都是产品经理](https://www.woshipm.com/data-analysis/4735783.html)
- 建议做法：
  - 公共、跨业务的指标集中管理，临时或长尾需求走自助 BI 或 SQL；
  - 指标字典线上化、可搜索；
  - 复用公司统一的血缘能力，不单独再建一套。
  — [人人都是产品经理](https://www.woshipm.com/data-analysis/4735783.html)
- 踩坑：
  - 把每个临时活动指标都强制走完整流程；
  - 把标准化当作一次性工程；
  - 指望平台本身解决口径争议，而没有明确的 owner。
  — [人人都是产品经理](https://www.woshipm.com/data-analysis/4735783.html)
- 传统指标目录只是静态元数据（只记录来源字段），业务逻辑变化后引用方不会同步更新；快手按业务线划分数据域，由「数据管家」负责口径审批和授权。 — [搜索摘要转述：besthub.dev 快手指标中台（2024-10-26，正文需登录，未逐字核实）](https://www.besthub.dev/articles/kuaishou-metric-middle-platform-design-architecture-and-practices-9146ec874230)；[帆软博客（厂商）](https://www.fanruan.com/blog/article/1787308/)
- Databricks 的新主张：「治理与分析范围分离」——建模者只定义指标和关系，Agent/BI 在查询时自选组合，建模者不必预料所有组合；传统语义模型面对 Agent 时会走向「模型过大」或「大量重叠模型」两种极端。 — [Databricks 2026-12-03](https://databricks.com/blog/beyond-semantic-model-composable-metrics-ai-agents)

**10. 开放标准与互操作**
- OSI / Apache Ossie 的目标是消除跨工具「语义漂移」；首版规范在 2026 年初发布（v0.1，Apache 2.0）。 — [dbt Labs 2026-01-29](https://www.getdbt.com/blog/the-osi-spec-updates)；[Tableau](https://www.tableau.com/blog/ending-semantic-drift-unified-business-logic-foundation)；[Apache Ossie](https://ossie.apache.org/updates/)
- 踩坑：数仓原生语义对象之间不能互查（厂商评论）。 — [Colrows](https://colrows.com/blogs/snowflake-semantic-views-vs-databricks-metric-views/)

### Inferences（【假设/推断】以下为基于上方引用的推理，非直接来源事实，需验证）
- 【假设】对我们产品，「动态查询 API」应只开放可加度量的任意维度组合；不可加指标（精确去重、均值、比率）要么在查询时按分子和分母分别聚合再相除，要么限制只在预定义粒度可查。依据是 Cube 关于不可加度量不能复用预聚合的说明，以及 dbt 的 ratio 类型把分子分母分开定义。
- 【假设】「固定数据集 ID」可以看作「对一个查询定义的物化 + 版本冻结」，复用预聚合的分区、增量刷新和 refresh key 机制（参照 Cube），并对外暴露 `snapshot`（分区）参数（参照 DataWorks 用 `dt` 作为请求参数）。
- 【假设】默认不要像 DataWorks 那样让工作空间共享一组凭证，应按「调用方应用」签发独立凭证，以便审计和限流到人或应用，这是针对已知踩坑的规避。
- 【假设】join 安全（扇出防护）应作为 MVP 必备而非高阶功能，否则动态查询 API 会在多表场景下静默返回错误数字，直接破坏「统一口径」的产品承诺。
- 【假设】治理可以分两层：「认证指标」走审批、版本和血缘通知，并允许对外 API 发布；「个人/草稿指标」只能在工作空间内查询，不能发布为对外 API。这对应专家「公共指标集中、长尾自助」的建议。

### Gaps
- 没有找到字节、美团、快手指标平台公开演讲的正文（快手文章正文需登录），无法引用其物化选择、路由、QPS 等一手数字。
- Snowflake 工程博客「Why we need semantic views」返回 403，未能取证其列出的具体计算错误类型。
- 没有找到对「按指标数计费」或「按 API 调用计费」客户接受度的独立调研。
- 没有找到 Cube lambda pre-aggregation（实时 + 批）机制的详细文档。
- 国内数据服务产品（WeData、DataLeap）的限流阈值、SLA 条款没有取得一手文档。
