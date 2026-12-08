# 数据地图 / 数据目录 / 元数据管理 / 数据血缘 / 数据资产 产品调研（截至 2026-12）

> 说明：
> - 【本次核实】：本次调研中通过搜索或抓取核对过。
> - 【训练知识，未复核】：一律视为**假设（assumption）**。这类条目来自研究员截至 2026 年中的知识，附的是官方入口 URL，但本次没有抓取验证，使用前必须抽查。
> - 各节的 “Inferences” 是研究员的推断，**不是来源结论**，也应视为假设。
> - 市场规模类数字分歧很大，均注明来源机构。
> - 第 6 节“专家做法与设计取舍”应用户追加要求而新增。

---

## 1. 开源产品：元数据模型、采集、血缘、搜索、质量、API（DataHub / OpenMetadata / Amundsen / Atlas / Marquez-OpenLineage / Unity Catalog OSS / Polaris / Gravitino）

### Takeaway
开源格局已分成两层。一层是“发现+治理型目录”：DataHub、OpenMetadata 仍活跃，Amundsen、Atlas 基本停滞。另一层是“湖仓运行时 Catalog”：Unity Catalog OSS、Apache Polaris、Apache Gravitino 负责 Iceberg REST、权限和多引擎访问。血缘的事实标准是 OpenLineage 事件加 SQL 解析（sqlglot/sqllineage），可以做到字段级。2025 年起，DataHub、OpenMetadata 等都在给元数据加 MCP Server，让 AI Agent 能读写元数据。SaaS 产品的数据地图可以借鉴 DataHub/OpenMetadata 的实体-切面（aspect）模型，在运行时层兼容 Iceberg REST 和 OpenLineage。

### Cited Findings
**DataHub（LinkedIn 开源 → Acryl Data → 现品牌 DataHub / DataHub Cloud）**
- DataHub 官方提供 MCP Server，让 AI Agent 直接读取 DataHub 元数据。它把整个数据栈的元数据建模成语义图，再通过 MCP 接口暴露。DataHub Cloud v0.3.12+ 有托管版，DataHub Core 可自托管。MCP 默认只读；写入（mutation）工具要设置 `TOOLS_IS_MUTATION_ENABLED=true`，需要 mcp-server-datahub v0.5.0+ 或 DataHub Cloud v0.3.17+。MCP 遵循 DataHub 已有的访问控制策略。【本次核实】— [DataHub MCP 文档](https://docs.datahub.com/docs/features/feature-guides/mcp)；[PyPI mcp-server-datahub](https://pypi.org/project/mcp-server-datahub/)
- DataHub 2025 年 6 月 Town Hall 公布了托管与自托管 MCP 的分布。第三方页面称托管 MCP 于 2025 年 7 月可用，之后 DataHub Cloud v1.1.0 又推出 “Context Curator”。第三方信息还没有被官方页面完全证实。【本次核实（部分）】— [DataHub June 2025 Town Hall](https://datahub.com/?p=5219)；[Atlan 关于 DataHub Context Platform 的页面](https://atlan.com/know/ai-agent/context-layer/datahub-context-platform-context-curator/)
- DataHub Cloud 有 v2.1 版本发布博客，说明商业版持续迭代，品牌从 Acryl 改成 DataHub。【本次核实（标题）】— [Introducing DataHub Cloud v2.1](https://datahub.com/blog/datahub-cloud-2-1/)
- 架构【训练知识，未复核】：元数据模型叫 “Entity + Aspect”，用 PDL/Avro 定义 schema；变更以 Metadata Change Proposal/Log（MCP/MCL）事件写入 Kafka；底层存储为 MySQL/Postgres，检索用 Elasticsearch/OpenSearch，图查询用 ES 或 Neo4j；对外提供 GraphQL 和 OpenAPI。采集框架 `acryl-datahub` 是 Python，有 50+ 个 source；血缘可到字段级，SQL 解析基于 sqlglot（DataHub 自带 `sqlglot_lineage`）。另有 Assertions（数据质量断言）、Incidents、Data Contracts、Business Glossary、Domains、Data Products。— [GitHub datahub-project/datahub](https://github.com/datahub-project/datahub)；[DataHub docs](https://docs.datahub.com/)

**OpenMetadata（商业公司 Collate）**
- Collate 于 2025-07-15 宣布完成 1000 万美元 A 轮，由 Venrock 领投，Unusual Ventures、Karman Ventures 跟投。公司把定位改成 “agentic data discovery, observability, and governance”，并称社区成员超过 9,800 人。【本次核实】— [Collate 新闻稿](https://www.getcollate.io/blog/pr-collate-raises-10m-series-a-to-solve-the-data-intelligence-challenges-for-enterprise-customers)；[BigDataWire 2025-07-21](https://www.bigdatawire.com/2025/07/21/collate-focuses-on-metadata-readiness-with-10m-series-a-funding)
- 架构【训练知识，未复核】：元数据模型是 JSON Schema 定义的统一 “Metadata Standards”；存储用 MySQL/Postgres，检索用 Elasticsearch/OpenSearch；采集框架用 Python，调度通过 Airflow 或 Collate SaaS；内置 Data Quality（测试用例、Profiler）、Data Insights、Glossary、Tag/分类、Data Contracts、字段级血缘（SQL 解析使用 collate-sqllineage，即 sqllineage 的分支，底层是 sqlglot/sqlparse）；对外为 REST API。OpenMetadata 1.x 后期也提供 MCP Server。宣称连接器有 80–90+ 个。— [GitHub open-metadata/OpenMetadata](https://github.com/open-metadata/OpenMetadata)；[OpenMetadata docs](https://docs.open-metadata.org/)

**Amundsen / Apache Atlas**
- 【训练知识，未复核】Amundsen 由 Lyft 开源，组成是 Neo4j 加 Elasticsearch 加 databuilder；定位“像 Google 一样搜数据”，PageRank 式的热度排序是它的特色。2022 年后社区活跃度明显下降，核心维护者转到其他项目，新项目一般不建议选它。— [GitHub amundsen-io/amundsen](https://github.com/amundsen-io/amundsen)
- 【训练知识，未复核】Apache Atlas 来自 Hortonworks/Hadoop 生态，依赖 JanusGraph+HBase+Solr 和 Kafka hook，通过 Hive/Spark/Sqoop hook 采集血缘，并与 Ranger 做基于标签的访问控制。国内很多老一代数据治理产品（包括一些私有化交付的厂商）底层用的是它。它现在的问题是更新慢，云原生和湖仓支持弱。— [Apache Atlas](https://atlas.apache.org/)

**Marquez / OpenLineage（LF AI & Data）**
- 【训练知识，未复核】OpenLineage 是一套运行时血缘事件规范，核心对象有 RunEvent、Job、Run、Dataset，可以通过 facet 扩展字段级血缘（columnLineage facet）、schema、数据质量等信息。已有集成覆盖 Spark、Airflow、dbt、Flink、Trino 等。Marquez 是它的参考实现，负责存储和展示。DataHub、OpenMetadata、Atlan、Microsoft Purview、Google Dataplex 都能接收 OpenLineage 事件。— [openlineage.io](https://openlineage.io/)；[Marquez](https://marquezproject.ai/)
- 【训练知识，未复核】SQL 解析常用库：sqlglot（纯 Python，支持 20+ 方言，有列级 lineage 模块）和 sqllineage（基于 sqlparse/sqlfluff）。国内也有基于 Calcite、Druid SQL Parser 的方案。— [sqlglot GitHub](https://github.com/tobymao/sqlglot)；[sqllineage GitHub](https://github.com/reata/sqllineage)

**湖仓运行时 Catalog：Unity Catalog OSS / Apache Polaris / Apache Gravitino**
- Apache Gravitino 于 2025-06-03 毕业成为 Apache 顶级项目。它主打统一元数据管理，开箱支持 Iceberg、Hive、Kafka、MySQL、PostgreSQL 等，Pinterest 大数据平台负责人称它是“第一个开源 Iceberg REST Catalog”。项目源自 Datastrato，创始团队为华人。【本次核实】— [Gravitino TLP 博客](https://gravitino.apache.org/blog/gravitino-top-level-project)；[Gravitino 2025 年度总结](https://gravitino.apache.org/blog/2025-summary)
- Apache Polaris 于 2026 年 2 月毕业为 Apache 顶级项目，日期有两种说法：ASF incubator 页写 2026-02-15，社区文章写 2026-02-18。它是厂商中立的 Iceberg REST Catalog 实现，只管 Iceberg 元数据；计算交给引擎，数据留在对象存储。Polaris 最初由 Snowflake 捐赠，Snowflake Open Catalog 是它的托管版。【本次核实】— [Polaris 官方博客](https://polaris.apache.org/blog/2026/02/19/apache-polaris-graduates-to-top-level-project/)；[ASF Incubator Polaris](https://incubator.apache.org/projects/polaris.html)
- Unity Catalog OSS 由 Databricks 在 2024-06 开源，捐给 LF AI & Data。它支持 Delta/Iceberg（UniForm）、Volumes、Functions、AI Models，以 Iceberg REST 方式开放。【训练知识，未复核】— [GitHub unitycatalog/unitycatalog](https://github.com/unitycatalog/unitycatalog)

### Inferences
- 对 SaaS 产品来说，“数据地图”最好拆成三层：元数据存储和模型（参考 DataHub 的实体/切面模型）、采集和血缘（连接器 + SQL 解析 + OpenLineage 接收端）、体验层（搜索、详情、血缘图、AI）。运行时 Catalog（Iceberg REST/权限）可以兼容 Gravitino 或 Polaris，不必自研。
- 字段级血缘已是基础能力。差异点在于：对即席查询 SQL 也做解析（DataWorks 社区反馈临时查询往往不进血缘，见第 3 节）、血缘时效（实时还是 T+1），以及把血缘延伸到指标、标签、报表等下游资产。
- MCP Server 已经是 2025–2026 年目录产品的标配。新产品应在设计期就规划“元数据 MCP”，覆盖搜索、取 schema、取血缘、取指标口径、取标签定义，让智能问数/ChatBI Agent 能用。

### Gaps
- DataHub、OpenMetadata 当前的 GitHub star 数、连接器准确数量、最新版本号本次没有抓取核实。
- Unity Catalog OSS 2025–2026 年的进展（版本、社区采用）本次检索没有结果。
- Amundsen 和 Atlas 2025–2026 年是否仍有正式版本发布未核实。

---

## 2. 全球商业产品：定位、定价、“主动元数据”、AI 功能（Atlan / Collibra / Alation / Informatica CDGC / Select Star / Secoda / Coalesce Catalog / Purview / Dataplex / SageMaker Catalog / Snowflake Horizon / Unity Catalog）

### Takeaway
商业市场正在两极分化。一极是独立治理目录（Atlan、Collibra、Alation、Informatica），客单价每年 6 万到 20 万美元以上，主打企业治理和 AI 上下文层。另一极是云平台内置目录（Unity Catalog、Snowflake Horizon、Dataplex、Purview、SageMaker Catalog），作为平台附带能力，近乎免费或按用量计费，正在挤压独立目录的中低端空间。2025–2026 年的叙事已从 “active metadata” 转为 “metadata as context layer for AI agents”：MCP、语义层和指标定义都被纳入目录。

### Cited Findings
**Gartner 评估（2025–2026）**
- Gartner 2025 版《Magic Quadrant for Data and Analytics Governance Platforms》于 2026-01-06/07 发布，IBM 是 Leader，入选厂商包括 Alation、Collibra、Informatica、Microsoft、ServiceNow 等。2026 版于 2026-11-12 发布，入选名单加入 Actian、Anjana Data、Salesforce (Informatica)，说明 Salesforce 已完成对 Informatica 的收购。【本次核实（摘要层面）】— [IBM 2025 MQ 页面](https://www.ibm.com/us-en/forms/mkt-54249)；[Gartner 摘要](https://www.gartner.com/en/documents/7315430)
- Gartner 2025 版《Magic Quadrant for Metadata Management Solutions》于 2025-11-03 发布，Atlan 为 Leader。2026 版于 2026-11-23 发布，Atlan 再次为 Leader，Completeness of Vision 最远；Atlan 在 2026 版 D&A Governance Platforms MQ 中也是 Leader，Ability to Execute 最高。以上均为 Atlan 自述。【本次核实（厂商来源）】— [Atlan 2025 MQ](https://atlan.com/gartner-magic-quadrant-metadata-management-solutions-2025.md)；[Atlan 2026 MQ](https://atlan.com/gartner-magic-quadrant-metadata-management-solutions-2026.md)；[BusinessWire 2025-11-24](https://www.businesswire.com/news/home/20251124723002/en)
- Atlan 引用 Gartner 2026 MQ 的观点：“Metadata is emerging as the trusted context layer for AI agents”。Gartner 认为厂商锁定正在“from data lock-in to metadata lock-in”，并强调 Iceberg REST、OpenLineage 和 Open Semantic Interchange（据该页称已更名 Apache Ossie）等开放标准。【本次核实（经 Atlan 转引）】— [Atlan 2026 MQ 页面](https://atlan.com/gartner-magic-quadrant-metadata-management-solutions-2026.md)

**Atlan**
- 2024-05 完成 1.05 亿美元 C 轮，由 GIC、Meritech 领投，估值 7.5 亿美元，累计融资约 2.06 亿美元（另一说 2.01 亿）。2022-03 的 B 轮为 5000 万美元，估值 4.5 亿美元。【本次核实】— [Atlan 融资公告](https://atlan.com/atlan-raises-105m-funding/)；[BusinessWire 2022 B 轮](https://www.businesswire.com/news/home/20220309005103/en/Atlan-Raises-$50M-Series-B-at-$450M-valuation-to-Build-a-Collaboration-Hub-for-Data-Teams)
- 定位是 “metadata lakehouse”：把技术、业务、运营元数据统一成主动层，供 AI 使用；它的 MCP Server 向 AI Agent 提供“certified context”。厂商自述案例：Mastercard 两周内补全 3 万多个资产，节省 6,200 个 steward 工时；CME Group 首年编目 1,800 万多个资产、1,300 多条术语。【本次核实（厂商自述）】— [BusinessWire 2025-11-24](https://www.businesswire.com/news/home/20251124723002/en)；[Atlan 2026 MQ 页面](https://atlan.com/gartner-magic-quadrant-metadata-management-solutions-2026.md)
- “Active metadata”最早由 Gartner 在 2021 年前后提出，取代原来的 Metadata Management MQ 叙事。Atlan 是这一概念最积极的推广者，含义是元数据不只是被动的目录，而是双向流动、驱动自动化的信号，例如根据血缘自动传播敏感标签、依据使用量提示下线、把告警推送到 Slack。【训练知识，未复核】— [Atlan: active metadata](https://atlan.com/active-metadata-101/)

**定价（均为非官方，差异大）**
- Collibra：竞争对手 Atlan 称 AWS Marketplace 标价约 17 万美元/年。Alation：据 Dawiso，云市场起价约 6 万美元/年。Atlan：据 Dawiso，云市场约 12 万美元/年（5 admin + 5 member）。三家都不公开官方价格。【本次核实（第三方）】— [Atlan: Collibra pricing](https://atlan.com/collibra/pricing)；[Dawiso: data catalog pricing](https://www.dawiso.com/glossary/data-catalog-pricing)
- CostBench 引用 Vendr 数据（25 席位场景）：Collibra 与 Alation 年度花费中位数约 19.7 万美元，Atlan 约 5 万美元（n=6，样本少）。【本次核实（第三方）】— [CostBench Alation vs Collibra](https://www.costbench.com/compare/alation-vs-collibra/)；[CostBench Atlan vs Collibra](https://www.costbench.com/compare/atlan-vs-collibra/)

**其他商业产品（训练知识，未复核）**
- Alation：最早做“行为分析”（query log 驱动热度和 top users），提供 Alation AI Agent SDK/MCP，近年转向 “Agentic Platform”。— [alation.com](https://www.alation.com/)
- Collibra：重治理流程（workflow、stewardship、policy），客户偏金融和受监管行业；2024 年收购 Raito（数据访问治理），推出 Collibra AI Governance。— [collibra.com](https://www.collibra.com/)
- Informatica CDGC（Cloud Data Governance & Catalog）：用 CLAIRE AI 做自动分类和描述，按 IPU（Informatica Processing Unit）计费；Salesforce 于 2025 年宣布以约 80 亿美元收购 Informatica。Gartner 2026 名单中写作 “Salesforce (Informatica)”，与此相符。— [Informatica CDGC](https://www.informatica.com/products/data-catalog/cloud-data-governance-and-catalog.html)
- Select Star、Secoda、CastorDoc（2024 年被 Coalesce 收购，改名 Coalesce Catalog）：面向中型企业和现代数据栈，有公开或半公开的按席位定价，主打自动血缘、热度、AI 问答。Secoda 有 MCP 和 AI 助手。— [selectstar.com](https://www.selectstar.com/)；[secoda.co](https://www.secoda.co/)；[coalesce.io catalog](https://coalesce.io/product/catalog/)
- 云平台内置目录：Microsoft Purview Unified Catalog（2024 年改版，按治理资产数量和数据质量用量计费）；Google Dataplex Universal Catalog（2025 年由 Dataplex Catalog 更名，含 Gemini 生成描述和自然语言搜索）；AWS SageMaker Catalog（2024-12 re:Invent 将 DataZone 并入 SageMaker Unified Studio）；Snowflake Horizon Catalog（权限、分类、血缘、Trust Center，可联邦 Iceberg）；Databricks Unity Catalog（字段级血缘自动采集、AI 生成注释、Metrics/业务语义、ABAC）。— [Purview](https://learn.microsoft.com/purview/)；[Dataplex](https://cloud.google.com/dataplex)；[SageMaker Catalog](https://aws.amazon.com/sagemaker/catalog/)；[Snowflake Horizon](https://www.snowflake.com/en/data-cloud/horizon/)；[Unity Catalog](https://www.databricks.com/product/unity-catalog)

**AI 功能共性**
- 主流功能清单：AI 自动生成表和字段描述；自然语言搜索/问答；PII 和敏感数据自动分类；术语自动关联；SQL 生成；MCP Server 向 Agent 暴露元数据。DataHub 与 Atlan 的 MCP 已在上文核实，Alation、Secoda、OpenMetadata、Unity Catalog 等也推出了 MCP 或 Agent 接口（后几者为训练知识）。— [DataHub MCP 文档](https://docs.datahub.com/docs/features/feature-guides/mcp)；[Atlan BusinessWire](https://www.businesswire.com/news/home/20251124723002/en)

### Inferences
- 独立目录产品要靠“跨平台中立加治理流程深度”才卖得上价。只有自家引擎的 SaaS（类似 DataWorks 模式）更适合把数据地图作为平台内置模块，不单独收费，用来提升粘性和带动高版本（如 DataWorks 标准版以上才有血缘，见第 3 节）。
- “AI 上下文层”是当前最强的价值叙事：数据地图的元数据（口径、血缘、标签、质量分）是智能问数准确率的基础，这正好把数据地图和即席查询、指标、标签三个模块串起来。

### Gaps
- Gartner 2025/2026 两份 MQ 的完整 Leader 名单无法获取（付费墙），目前只核实到 IBM（2025 D&A Gov）和 Atlan（2026 两份）。
- Forrester Wave（Data Governance Solutions 2025 等）的排名本次没有检索。
- 各家官方价格都不公开，第三方数据样本小，存在竞争者偏差，比如 Atlan 写的 Collibra 价格。

---

## 3. 中国市场：DataWorks / Dataphin / DataLeap / WeData / 网易数帆 / 数澜 / 袋鼠云 / 亿信华辰 / 普元 / 华为 DataArts，以及政策驱动

### Takeaway
国内数据地图几乎都嵌在一站式数据开发治理平台里，例如 DataWorks、DataLeap、WeData、DataArts Studio、数栈，很少单独售卖。核心功能高度同质：全局检索、表详情、预览、表/字段级血缘、影响分析、类目、热度、资产盘点。政策是这一市场最大的需求来源：数据资产入表（2024-01-01 起施行）、“数据要素×”三年行动计划（2024–2026）、DCMM 贯标、数据分类分级（数据安全法、GB/T 43697-2024）。它们推动“资产盘点、分级分类、资产登记、价值评估”等功能从治理工具走向合规刚需。

### Cited Findings
**阿里云 DataWorks 数据地图 / Dataphin**
- DataWorks 数据地图定义为“在元数据基础上提供的企业数据目录管理模块”，包括全局数据检索、元数据详情、数据预览、数据血缘和数据类目管理。代码搜索和数据血缘分析仅标准版及以上支持。【本次核实】— [DataWorks 数据地图概述](https://help.aliyun.com/zh/dataworks/user-guide/overview-datamap)
- DataWorks 血缘页签支持表级和字段级血缘，以及影响分析：可获取下游表列表，下载为本地文件，或通过邮件发出变更通知。【本次核实】— [DataWorks 查看血缘](https://help.aliyun.com/zh/dataworks/user-guide/view-lineages)
- 社区问答（非官方）反馈：血缘主要来自调度作业和数据同步，临时查询和手动 SQL 往往不解析，更新机制通常为 T+1。Hologres 元数据采集器配置约 1 小时后才看到血缘。【本次核实（社区来源）】— [阿里云开发者社区问答](https://developer.aliyun.com/ask/500630)；[Hologres 数据血缘](https://help.aliyun.com/zh/hologres/user-guide/data-lineage)
- Dataphin（阿里云）走“资产”路线：资产目录、资产盘点、资产质量分、资产上架，面向私有化和央国企，强调 OneData 方法论。【训练知识，未复核】— [Dataphin 文档](https://help.aliyun.com/zh/dataphin/)

**火山引擎 DataLeap**
- DataLeap 数据地图（Data Catalog）提供图形化的全链路数据表管理，支持字段级和分区级血缘，接入 LAS、EMR Hive、ByteHouse 等元数据，提供数据专辑、血缘图、元数据接入、表管理。血缘图可在表视图、字段视图、分区视图（表随时间周期的上下游）之间切换，用于影响范围分析和任务依赖调度。【本次核实（BytePlus 国际站文档）】— [BytePlus DataLeap Data Catalog 概述](https://docs.byteplus.com/zh-CN/docs/dataleap/data-catalog-overview)；[BytePlus DataLeap 血缘应用](https://docs.byteplus.com/zh-CN/docs/dataleap/Lineage_Application)

**其他厂商（训练知识，未复核）**
- 腾讯云 WeData：数据地图、资产目录、血缘、数据质量和数据安全一体，多数能力跟随腾讯云 EMR/TCHouse。— [WeData](https://cloud.tencent.com/product/wedata)
- 华为 DataArts Studio：“数据目录”模块（元数据采集、血缘、数据资产总览），与“数据架构”（主题、标准、指标）、“数据质量”、“数据安全”联动，政企项目中常见。— [DataArts Studio](https://www.huaweicloud.com/product/dayu.html)
- 网易数帆 EasyData（有数）、袋鼠云数栈、数澜、亿信华辰（睿治，主打数据治理一体化和 DCMM 咨询）、普元（元数据管理 + 数据资产，私有化交付见长）多以私有化项目交付，“数据资产平台/数据治理平台”是标准招投标品类。— 厂商官网：[网易数帆](https://sf.163.com/)、[袋鼠云](https://www.dtstack.com/)、[亿信华辰](https://www.esensoft.com/)、[普元](https://www.primeton.com/)

**政策驱动**
- 财政部《企业数据资源相关会计处理暂行规定》（财会〔2023〕11 号）于 2023-08 印发，2024-01-01 起施行，允许把符合条件的数据资源确认为无形资产或存货（即“数据资产入表”）。【训练知识，未复核】— [财政部会计司](https://kjs.mof.gov.cn/zhengcefabu/202308/t20230821_3903354.htm)
- 入表规模：上海交大高金统计，截至 2026-04-30 共有 136 家 A 股上市公司披露 2025 年度数据资源入表，金额 37.86 亿元，家数和金额较 2024 年分别增长 36% 和 74.95%；其中 128 家计入无形资产，金额 31.20 亿元（占 82.42%）。三大运营商合计 21.00 亿元，占 55.46%；主板 107 家；北京 30 家、广东 21 家、浙江 17 家。2025 半年报口径为 109 家、26.40 亿元。【本次核实（媒体转引）】— [第一财经](https://www.yicai.com/news/103244802.html)；[新浪财经 2026-06-24](https://finance.sina.cn/2026-06-24/detail-inienttv8337185.d.html?vt=4)；[同花顺 2025-11-06](https://stock.10jqka.com.cn/20251106/c672277548.shtml)
- 《“数据要素×”三年行动计划（2024—2026 年）》（国数政策〔2023〕11 号）由国家数据局等 17 部门于 2023-12-31 印发，覆盖工业制造、现代农业、商贸流通、交通运输、金融服务、科技创新、文化旅游、医疗健康、应急管理、气象服务、城市治理、绿色低碳 12 个领域。据新华网 2026-06 报道，国家数据局累计发布 417 个典型案例，以及 11 个行业领域的 760 个典型场景指引，提前超额完成“300 个以上场景”目标；2026 年是收官年。【本次核实】— [网信办转载原文](https://www.cac.gov.cn/2024-01/05/c_1706119078060945.htm)；[新华网 2026-06-25](https://www.news.cn/tech/20260625/e6cdca4a3bc440048bde14ba10c7611a/c.html)；[东方财富 2026-06-11](https://finance.eastmoney.com/a/202606113768667261.html)
- IDC 公开新闻稿只有相邻市场的数字：2024 年中国数据安全管理平台 7.91 亿元（+14.8%），数据库安全审计 12.4 亿元（+3.6%），公共数据授权运营平台 6.9 亿元（华为、浪潮云、联通前三）。IDC 预测中国大数据市场增速放缓，但生成式 AI 会带动底层数据基础设施重建。【本次核实（经搜索摘要）】— [IDC 数据要素市场新闻稿 2025-07-17](https://www.idc.com/?p=104504)；[IDC FutureScape 2025 中国数据与分析](https://www.idc.com/resource-center/press-releases/idc-futurescape%ef%bc%9a2025%e5%b9%b4%e4%b8%ad%e5%9b%bd%e6%95%b0%e6%8d%ae%e5%92%8c%e5%88%86%e6%9e%90%e5%b8%82%e5%9c%ba%e5%8d%81%e5%a4%a7%e9%a2%84%e6%b5%8b/)；[IDC 中国大数据市场 2028 预测](https://www.idc.com/resource-center/press-releases/idc-predicts-that-the-overall-market-size-of-chinas-big-data-will-exceed-62-1-billion-in-2028/)
- DCMM（GB/T 36073-2018《数据管理能力成熟度评估模型》）有 8 个能力域：数据战略、数据治理、数据架构、数据应用、数据安全、数据质量、数据标准、数据生存周期；分 5 级。多地对通过贯标的企业给予补贴，因此带动了元数据、标准、质量平台的采购。数据分类分级依据《数据安全法》和 GB/T 43697-2024《数据安全技术 数据分类分级规则》。【训练知识，未复核】— [国家标准全文公开系统](https://openstd.samr.gov.cn/)；[DCMM 官网](https://www.dcmm.org.cn/)

### Inferences
- 政策带来的需求集中在央国企、金融、运营商、地方城投/数据集团。它们要的是“可审计、可出报告”的资产盘点、分类分级、资产登记、价值评估材料。数据地图模块可以加“资产台账导出（入表准备）”“分类分级报告”“DCMM 证据材料”等合规视图，作为国内版的差异化功能。
- 入表金额集中在少数大企业（运营商占 55%），说明真正入表的企业很少，但“为入表/登记做准备的资产盘点”需求面更广。产品更应卖“盘点、治理、合规”，而不是卖“入表”本身。
- 国内 SaaS 想单独售卖数据地图很难，大厂都把它作为平台内置模块（DataWorks 标准版以上解锁血缘）。新产品的数据地图最好作为“即席查询 + 指标 + 标签”平台的公共底座，按版本分级解锁，不单独计价。

### Gaps
- 没有找到 IDC 或其他机构公开的“中国数据治理/元数据管理”专项市场规模和份额数据（IDC 报告付费）。
- DataWorks 数据地图“热度/使用统计”功能的官方说明本次没有检索到；腾讯 WeData、华为 DataArts、网易数帆、数澜、袋鼠云、亿信华辰、普元的最新功能和价格没有逐一核实。
- 数据资产登记的国家级统一规则（国家数据局层面）本次未检索到具体文件，目前登记主要由各地数据交易所和登记中心开展。

---

## 4. 用户最看重的功能（搜索发现、术语、资产目录、Owner、热度、质量分、敏感识别/分级分类、影响分析、冷表治理）

### Takeaway
功能价值可以分三级。第一级是基础：搜得到、看得懂（表/字段描述、术语、Owner）。第二级是信任：血缘与影响分析、质量分、热度、认证标识。第三级是治理闭环：敏感识别和分级分类、冷表与成本治理、变更通知。真正决定活跃度的是第一、二级，以及与日常工作流（查询编辑器、BI、Slack/IM）的嵌入。

### Cited Findings
- DataWorks 把“全局检索、详情、预览、血缘、类目”定为数据地图主体，把影响分析加邮件通知作为血缘的延伸，这是国内的基准功能集。【本次核实】— [DataWorks 数据地图概述](https://help.aliyun.com/zh/dataworks/user-guide/overview-datamap)；[DataWorks 血缘](https://help.aliyun.com/zh/dataworks/user-guide/view-lineages)
- DataLeap 提供“数据专辑”（按业务主题人工策展资产集合）和分区级血缘，用于时间维度的影响分析。【本次核实】— [BytePlus DataLeap](https://docs.byteplus.com/zh-CN/docs/dataleap/data-catalog-overview)
- Atlan 自述的活跃度数据：AI-ready 的客户浏览的不同资产数是其他客户的 7 倍；新用户首月提问后，一个月后仍活跃的概率翻倍。这说明 AI 问答能提升目录留存（厂商自述）。【本次核实（厂商自述）】— [Atlan 2026 MQ 页面](https://atlan.com/gartner-magic-quadrant-metadata-management-solutions-2026.md)
- DataHub 内置 Assertions、Incidents、Data Contracts，把质量状态显示在资产页；OpenMetadata 内置 Profiler 和测试用例。【训练知识，未复核】— [DataHub docs](https://docs.datahub.com/)；[OpenMetadata docs](https://docs.open-metadata.org/)
- 热度和使用统计的来源通常是查询日志（Snowflake ACCESS_HISTORY、BigQuery INFORMATION_SCHEMA.JOBS、Hive/Spark 审计日志）。Alation 最早用 query log 驱动“Top users / popularity”。【训练知识，未复核】— [Alation](https://www.alation.com/)

### Inferences
- 建议的数据地图 MVP 功能清单：
  - 全局搜索：支持表、字段、指标、标签、看板和自然语言搜索。
  - 资产详情：schema、描述（AI 生成后人工认证）、Owner、分区/存储、预览（带权限和脱敏）、样例 SQL。
  - 字段级血缘：解析调度 SQL、即席查询 SQL 和 OpenLineage 事件，并延伸到指标、标签、报表。
  - 影响分析与变更通知。
  - 热度：基于即席查询日志统计查询次数、用户数、最近访问时间。
  - 质量分：可按完整性、及时性、规则通过率、文档完备度组合计算。
  - 敏感字段识别与分级分类。
  - 冷表、无下游表、存储成本识别（下线建议）。
  - 业务术语表与资产类目/专辑。
  - 元数据 OpenAPI + MCP。
- 与其他模块的连接点：
  - 即席查询：作为热度来源，提供“在数据地图中查询”入口，查询结果字段级血缘回流。
  - 指标：指标作为一级资产，口径与物理表、字段血缘相连。
  - 标签：标签定义和来源表的血缘，标签作为资产可被搜索，标签产出的敏感等级可以继承。
- 冷表治理的 ROI 最容易量化（节省存储和计算费用），适合作为“买单理由”。

### Gaps
- 没有找到公开、可靠的“用户最常用目录功能”的定量调研（例如功能使用占比）；上面的排序基于产品文档和厂商自述推断。

---

## 5. 市场规模、趋势，以及目录产品难以独立售卖的原因

### Takeaway
全球数据目录市场 2025 年的规模估计在 13 亿到 39 亿美元之间，口径差异很大，CAGR 约 12% 到 24%。更宽口径的企业元数据管理约 131 亿美元（Mordor）。增长逻辑正从“治理合规”转向“AI 上下文层”。独立目录的主要难点有三：采用率低、ROI 难量化、被云平台内置目录挤压。

### Cited Findings
- Mordor Intelligence：数据目录市场 2025 年 36.7 亿美元，2026 年 43.9 亿美元，2031 年 107.5 亿美元，2026–2031 年 CAGR 19.62%。企业元数据管理市场 2025 年 131.1 亿美元，2026 年 158.6 亿美元，CAGR 20.95%。【本次核实（摘要）】— [Mordor 数据目录](https://www.mordorintelligence.com/industry-reports/data-catalog-market)；[Mordor 企业元数据管理](https://www.mordorintelligence.com/industry-reports/enterprise-metadata-management-market)
- IMARC：2025 年 13.22 亿美元，2026–2034 年 CAGR 17.38%，2033 年约 50.6 亿美元。Technavio：2025–2030 年增量 46.2 亿美元，CAGR 24.1%。MRFR 有两个口径：38.9 亿美元（CAGR 21.14%）和 12.68 亿美元（CAGR 24.33%）。GII：12.69 亿美元，CAGR 12.6%。【本次核实（摘要）】— [IMARC](https://www.imarcgroup.com/data-catalog-market-statistics)；[Technavio](https://www.technavio.com/report/data-catalog-market-industry-analysis)；[MRFR](https://www.marketresearchfuture.com/reports/data-catalog-market-6128)；[GII](https://www.giiresearch.com/report/pmrs1652685-data-catalog-market-global-industry-analysis-size.html)
- 趋势：Gartner 2026 把元数据定位为 AI Agent 的可信上下文层，警示“元数据锁定”，并强调开放标准（Iceberg REST、OpenLineage、开放语义交换）。【本次核实（经 Atlan 转引）】— [Atlan 2026 MQ 页面](https://atlan.com/gartner-magic-quadrant-metadata-management-solutions-2026.md)
- 并购和整合：Salesforce 收购 Informatica（Gartner 2026 名单写作 “Salesforce (Informatica)”）。【本次核实（名单）】— [Gartner 摘要（经搜索）](https://www.gartner.com/en/documents/7315430)。Coalesce 收购 CastorDoc，AWS 把 DataZone 并入 SageMaker，Dremio 页面显示 “Dremio is now part of SAP”。【Dremio 本次见于搜索结果标题；其余为训练知识】— [Dremio 博客](https://www.dremio.com/blog/apache-polaris-graduates-to-a-top-level-apache-project/)
- 定价压力：独立目录年费常在 5 万到 20 万美元以上（见第 2 节第三方数据），而云平台目录随平台附带，这是独立厂商面临的结构性价格压力。【本次核实（第三方定价）】— [CostBench](https://www.costbench.com/compare/alation-vs-collibra/)；[Dawiso](https://www.dawiso.com/glossary/data-catalog-pricing)
- Atlan 在 Collibra 定价页中以“Will It Deliver a Return on Investment?”为题，说明 ROI 质疑是这个品类的普遍销售障碍（竞争者视角）。【本次核实（标题）】— [Atlan: Collibra pricing](https://atlan.com/collibra/pricing)

### Inferences
- 独立售卖难的根本原因有四：
  1. 价值是间接的，表现为“找得快、少出错”，很难换算成金额。
  2. 冷启动成本高：描述、Owner、术语要靠人工补全，补不全就没人用，形成恶性循环。
  3. 用户在别的工具里工作（SQL 编辑器、BI、IM），不愿专门打开目录。
  4. 云厂商和数据平台把目录做成免费内置能力。
- 对策：
  - 把数据地图内嵌在即席查询、指标、标签的工作流里，不做独立入口。
  - 用 AI 自动补全描述、术语映射和敏感识别，降低冷启动成本。
  - 用冷表下线、存储节省、合规报告（分类分级、DCMM、入表盘点）提供可量化 ROI。
  - 通过 MCP 把元数据变成智能问数准确率的基础，借 AI 预算采购。
- 中国市场估算：政策驱动（2026 年为“数据要素×”收官年，入表规模年增约 75%）短期内仍会带来治理和资产类项目。但大数据整体增速放缓（IDC），所以更可能以平台打包和项目制交付，纯 SaaS 订阅的目录收入有限。这一点属于推断，没有专项数据支撑。

### Gaps
- 没有找到中国“数据治理/数据资产管理”市场的可靠公开规模数字（IDC、赛迪、信通院的专项报告大多付费，本次没有检索到公开摘要）。
- 各研究机构的全球数据目录市场口径不一致（13 亿到 39 亿美元），无法判断哪个更准确，建议在报告中给出区间并注明来源。
- 没有找到量化的目录项目失败率或采用率统计（例如“X% 的目录项目用户活跃度低”）。

---

## 6. 专家做法与设计取舍（按功能：共识设计 / 分歧 / 取舍 / 实践者警示的坑）

### Takeaway
领先产品在以下几点上已有共识：元数据推拉结合；字段级血缘静态 SQL 解析与运行时事件互补；血缘和目录复用同一套权限模型；敏感标签沿血缘传播但默认关闭或按标签开启；把目录嵌入工作流，避免做成独立门户。主要分歧在于血缘的来源（解析还是引擎）、标签传播的默认行为、元数据的实时性。实践者最常警告的问题有：目录成为“空城”（ghost town）、schema 过期导致字段血缘出错、动态 SQL/存储过程/UDF 解析不出血缘、把目录当作治理“执法工具”而引发用户抵触。

### Cited Findings

**6.1 元数据采集：Pull（定时爬取）还是 Push（事件推送）**
- 共识：两种都支持。Pull 用 Python 采集框架连接 BigQuery、Snowflake、Looker、Tableau 等系统；Push 由 Airflow、Spark、Great Expectations 等系统主动发出 Metadata Change Proposal，写入 Kafka 或调 REST。官方称 Push 适合与生态中“active”的组件做低延迟集成。Kafka 是异步、高吞吐的路径，HTTP 能同步返回成功或失败。【本次核实】— [DataHub 采集架构](https://docs.datahub.com/docs/architecture/metadata-ingestion)；[DataHub GitHub README](https://github.com/datahub-project/datahub/blob/master/metadata-ingestion/README.md)
- 取舍：Pull 实现简单，覆盖存量系统，但有延迟。例如 DataWorks 社区反馈血缘为 T+1；Hologres 采集器配置后约 1 小时才看到血缘。Push 实时，但要求引擎和调度侧埋点。【本次核实】— [阿里云社区问答](https://developer.aliyun.com/ask/500630)；[Hologres 数据血缘](https://help.aliyun.com/zh/hologres/user-guide/data-lineage)
- 坑：没有找到公开来源量化两种模式的端到端时延。

**6.2 字段级血缘：静态 SQL 解析还是运行时/执行计划**
- 共识：两者结合。静态解析能覆盖还没运行过的模型，给出完整的图；运行时事件（OpenLineage、执行计划）反映真实执行，但只覆盖已完成的作业。【本次核实（检索摘要综合，无单一来源做直接对比）】— [DataHub SQL 解析文档](https://docs.datahub.com/docs/lineage/sql_parsing)；[AWS Glue 字段级血缘](https://docs.aws.amazon.com/glue/latest/dg/catalog-lineage-column.html)
- DataHub 的做法：基于 sqlglot 增强，自称 97–99% 的查询能产出血缘。这是覆盖率，正确性另测。字段级覆盖 SELECT/CTAS/INSERT/UPDATE/CREATE VIEW，能处理子查询、CTE、UNION ALL；DELETE/MERGE 只到表级。`SELECT *` 依赖目录内已登记的 schema 展开。SDK 返回 0–1 的 `confidence_score`，并通过 `SqlParsingAggregator` 处理临时表和重命名。【本次核实】— [DataHub SQL 解析文档](https://docs.datahub.com/docs/lineage/sql_parsing)
- 运行时方案的局限：AWS Glue/EMR 从查询计划推导字段血缘，但部分 UDF 和复杂 DataFrame 操作只能得到部分血缘。dbt + OpenLineage 的事件在执行后才发出，运行中途失败时只有已完成的模型有事件。【本次核实（经检索摘要）】— [AWS Glue 字段级血缘](https://docs.aws.amazon.com/glue/latest/dg/catalog-lineage-column.html)；[dev.to dbt-ol 分析](https://dev.to/hantedyou_0106/dbt-openlineage-1-why-dbt-ol-is-a-post-processor-not-a-plugin-and-why-it-matters-897)
- Unity Catalog 的做法（引擎原生采集）：尽量采集到字段级，但 UDF 只到表级，Spark RDD 和 global temp view 不采集。血缘落在系统表 `system.access.table_lineage` / `system.access.column_lineage`，保留期说法不一（滚动 1 年 / 395 天）。【本次核实】— [Databricks Unity Catalog 血缘](https://docs.databricks.com/aws/en/data-governance/unity-catalog/data-lineage)；[血缘系统表](https://docs.databricks.com/aws/en/admin/system-tables/lineage)
- 坑（实践者与官方警示）：
  - schema 过期或错误会让字段血缘出错；大小写不敏感的系统需要模糊匹配；仅大小写不同的表不受支持。【本次核实】— [DataHub SQL 解析](https://docs.datahub.com/docs/lineage/sql_parsing)；[AWS 中国博客](https://aws.amazon.com/cn/blogs/china/automatic-generation-of-field-level-bloodlines-based-on-datahub-and-redshift)
  - 动态 SQL（如 Snowflake `identifier()`）、多语句脚本、`json_extract` 类函数、多表 INSERT 不支持；UNNEST、struct 子字段、MERGE 只能尽力而为；WHERE/JOIN/GROUP BY 中的列不产生血缘，也就是只有“值流向”，没有“过滤依赖”。【本次核实】— [DataHub SQL 解析](https://docs.datahub.com/docs/lineage/sql_parsing)
  - CTE 边界没有 schema 时血缘链会断。【本次核实（经检索摘要）】— [dev.to dbt-ol](https://dev.to/hantedyou_0106/dbt-openlineage-1-why-dbt-ol-is-a-post-processor-not-a-plugin-and-why-it-matters-897)
  - 存储过程（PL/SQL）被称为血缘的“最后堡垒”。有文章称传统解析器在复杂场景准确率不足 80%，但该数字来源未经验证。【本次核实（低可信度社区文章）】— [阿里云开发者社区](https://developer.aliyun.com/article/1728040)
  - 学术上也在研究 SQL 列血缘的提取：LINEAGEX。— [arXiv 2505.23133](https://arxiv.org/pdf/2505.23133)

**6.3 血缘与目录的权限模型**
- 共识（Unity Catalog）：血缘图复用目录权限。用户对表没有 BROWSE 或 SELECT 权限时不能探索它的血缘；notebook、job、dashboard 等工作区对象受工作区权限控制。跨工作区的血缘会聚合展示，但其他工作区对象的细节会被遮蔽。【本次核实】— [Databricks Unity Catalog 血缘](https://docs.databricks.com/aws/en/data-governance/unity-catalog/data-lineage)
- DataHub MCP 同样沿用 DataHub 已有的访问策略；写操作默认关闭，要显式开启。【本次核实】— [DataHub MCP 文档](https://docs.datahub.com/docs/features/feature-guides/mcp)
- 取舍：可见性与安全之间要权衡。按权限裁剪血缘会让影响分析“看不全”。Unity Catalog 用“展示节点但遮蔽细节”来折中。【本次核实（机制）；“看不全”的影响属推断/假设】

**6.4 敏感数据识别、分级分类与标签传播**
- 分歧（传播的默认行为）：
  - Microsoft Fabric/Power BI：语义模型默认继承上游源的敏感度标签，并传到下游报表；建议把打标工作集中在源头。【本次核实】— [Microsoft Learn: Fabric 分类与保护](https://learn.microsoft.com/en-gb/training/modules/fabric-govern-analytics-data/2-classify-protect)
  - Atlan：传播默认关闭，按标签单独开启；开启后列被打 PII，下游列也会自动打上。【本次核实】— [Atlan 数据分类与标签管理](https://atlan.com/know/ai-agent/data-for-ai/data-classification-and-tag-management-for-ai/)
- Purview 把“分类（classification，检测结果）”和“敏感度标签（label，保护策略）”分开。检测到分类不一定会触发标签，需要有匹配的 Sensitive Information Type。社区用户反馈（2026-08，非官方）：姓名、邮箱、出生日期等分类没有触发 PERSONAL DATA 标签。【本次核实（官方机制 + 社区轶事）】— [Purview Data Map 敏感度标签](https://learn.microsoft.com/en-au/purview/data-map-sensitivity-labels)；[Tech Community 讨论](https://techcommunity.microsoft.com/discussions/azurepurview/microsoft-purview-data-map-sensitivity-labelling/4543553)
- 取舍：默认传播合规覆盖更全，但误报会沿血缘放大，下游被过度管控，可用性下降。默认关闭更可控，但容易漏标。【机制已核实；“误报沿血缘放大”本次未找到来源，属假设】
- 坑：没有找到降低自动 PII 识别误报率的公开权威指南。

**6.5 采用率、搜索与发现（目录为何“没人用”）**
- 共识：失败多源于非技术因素。Gartner 称目录失败常被归咎于技术选型，但更多源于非技术问题。【本次核实（摘要）】— [Gartner 文档摘要](https://www.gartner.com/en/documents/6828634)
- 实践者列出的坑：
  - “ghost town”：没有描述和元数据，没人来看。【本次核实】— [TDS: Top 2 reasons why data catalogs fail](https://towardsdatascience.com/top-2-reasons-why-data-catalogs-fail-615edacec1c0/)
  - 文档分散在 Slack、wiki 和目录之间，要离开工作流去单独的应用查，摩擦太大（Atlan 观点）。【本次核实（厂商观点）】— [Atlan: Why traditional data catalogs fail](https://atlan.com/why-traditional-data-catalogs-fail/)
  - 多数目录只展示生产者视角，消费者需要的信息缺失（Metaphor/Pardhu Gunnam，基于 100+ 访谈）。【本次核实】— [Metaphor: Why can't I find the right data](https://medium.com/metaphor-data/why-cant-i-find-the-right-data-4d6f17f77a60)
  - 项目不是一下子失败，而是逐渐停滞和漂移。【本次核实】— [Dataedo](https://dataedo.com/blog/why-data-catalog-projects-fail)
  - 当成一次性迁移项目，而不是持续运营的产品，缺少 owner 和反馈回路；目录变成治理的“执法部门”，引发用户反感。【本次核实】— [Dataversity](https://www.dataversity.net/articles/data-catalogs-havent-failed-you-just-implemented-them-like-its-2019/)
  - 一个失败三次的团队总结：建立共享上下文是团队运动。【本次核实】— [TDS: 3 failures over 5 years](https://towardsdatascience.com/our-learnings-from-3-failures-over-5-years-to-set-up-a-data-catalog-fb9778e25d4e)
- 厂商（Atlan）声称 AI 问答能提升留存：首月提问的新用户留存率翻倍。这是厂商自述。【本次核实（厂商自述）】— [Atlan 2026 MQ 页面](https://atlan.com/gartner-magic-quadrant-metadata-management-solutions-2026.md)

**6.6 AI 描述与 MCP 暴露元数据**
- 共识：MCP 默认只读，继承目录权限，写入需要显式开启并有版本门槛（DataHub）。Atlan 强调向 Agent 提供“certified”（经认证的）上下文，而不是未经审核的元数据。【本次核实】— [DataHub MCP](https://docs.datahub.com/docs/features/feature-guides/mcp)；[Atlan BusinessWire](https://www.businesswire.com/news/home/20251124723002/en)
- 取舍：开放写入可以让 Agent 自动补全描述和标签，提升覆盖率；代价是产生错误元数据和越权写入的风险。常见做法是“AI 生成 + 人工认证”两态。【写入开关已核实；“两态”作为通用做法属假设，本次未找到多家来源】
- 风险：Gartner（经 Atlan 转引）警示“元数据锁定”，建议使用 Iceberg REST、OpenLineage 等开放标准。【本次核实（转引）】— [Atlan 2026 MQ 页面](https://atlan.com/gartner-magic-quadrant-metadata-management-solutions-2026.md)

**6.7 热度、质量分、冷表治理**
- 影响分析加变更通知（下游列表下载、邮件通知）是国内的基准做法（DataWorks）。【本次核实】— [DataWorks 血缘](https://help.aliyun.com/zh/dataworks/user-guide/view-lineages)
- 热度和使用统计依赖查询日志。DataHub 对其他数据库可通过 “SQL queries connector” 从查询日志构建血缘；AWS 方案读取 Redshift 查询历史系统表，同一目标表多次写入时取最新一条。【本次核实】— [DataHub SQL 解析](https://docs.datahub.com/docs/lineage/sql_parsing)；[AWS 中国博客](https://aws.amazon.com/cn/blogs/china/automatic-generation-of-field-level-bloodlines-based-on-datahub-and-redshift)
- 关于质量分的计算公式、冷表判定阈值（如 N 天无访问且无下游），本次没有找到权威公开来源；业内常见做法只能作为假设。【假设】

### Inferences（以下均为假设，供产品设计参考）
- 本产品同时拥有即席查询引擎、调度和指标/标签模块，能拿到“完整 SQL + 执行计划 + 查询日志”。因此建议以引擎侧运行时血缘为主、静态解析为补（覆盖未运行的任务和视图），并给每条血缘边标注来源和置信度（参考 DataHub `confidence_score`）。【假设】
- 字段血缘依赖 schema 新鲜度，所以元数据采集应以 DDL 事件 Push 为主、定时 Pull 兜底。【假设，基于 6.1/6.2 已核实机制推导】
- 敏感标签传播建议按分级配置：高敏级别默认沿血缘传播但需要人工确认，低敏级别不传播。这样可以兼顾合规覆盖和误报放大。【假设】
- 采用率设计：把数据地图嵌入即席查询编辑器（表名悬浮卡、血缘侧栏）、指标详情、标签详情，冷启动用 AI 生成描述再由 owner 认证，避免“ghost town”。【假设，基于 6.5 已核实的失败原因】

### Gaps
- 没有找到静态解析与运行时血缘准确率的定量对比。
- 没有找到美团、字节、网易等国内大厂血缘实践的可靠公开一手资料（本次检索只返回个人博客和聚合站）。
- 没有找到 PII 自动识别误报率的公开数据，也没有误报沿血缘传播放大的实证。
- 没有找到质量分、热度、冷表判定的业界标准公式。
