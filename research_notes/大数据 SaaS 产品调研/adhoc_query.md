# 即席查询（Ad-hoc Query / 交互式 OLAP / 自助 SQL 探索）产品与技术调研

> 调研时间：2026-12-08。本轮共约 25 次检索/抓取，价格数据大多来自官方定价页或官方文档；第三方来源会单独标注。凡标注【假设】的内容均无来源支撑（来自研究者既有知识或推断），写报告时不得作为事实引用，须先核实。

## Q1. 主流即席查询引擎：架构、湖仓格式支持、性能与缓存

### Takeaway
即席查询引擎已收敛为两类。一类是云数仓/湖仓上的托管 SQL：Snowflake、BigQuery、Databricks SQL，按 credit、TiB 或 DBU 计费，存算分离、弹性伸缩。另一类是开源 MPP 实时 OLAP：StarRocks、Doris/VeloDB、ClickHouse，靠"本地缓存 + 异步物化视图 + 外表 Catalog"直接加速 Iceberg/Paimon/Hive 湖数据。国内 SaaS 的即席查询模块通常选后者作为加速层，用 Trino/Spark 做长尾联邦查询。

### Cited Findings
**StarRocks**
- StarRocks 4.0.0 于 2025-10-17 发布。主要变化：简化 Data Cache 配置；新增 Hive/Iceberg 元数据内存上限参数；`enable_materialized_view_agg_pushdown_rewrite` 默认开启，即物化视图改写的聚合下推默认生效。 — [StarRocks 4.0 Release Notes](https://docs.starrocks.io/releasenotes/release-4.0/)
- StarRocks 4.0 为 Iceberg REST Catalog 引入基于 JWT 的 Session Catalog 集成，并支持多云临时凭证。4.0 的重点之一是 Iceberg 的治理与写入。 — [StarRocks 4.0 blog](https://www.starrocks.io/blog/starrocks-4.0-now-available); [Release 4.0](https://docs.starrocks.io/zh/releasenotes/release-4.0/)
- 4.0.x 在 2026 年仍持续发补丁，例如 4.0.11 于 2026-06-05 发布。后续补丁增加了 Paimon 元数据缓存开关。 — [StarRocks Release 4.0](https://docs.starrocks.io/releasenotes/release-4.0/); [newreleases 4.0.14](https://newreleases.io/project/github/StarRocks/starrocks/release/4.0.14)
- 官方文档说明，基于 Hive、Iceberg、Paimon 等外部 Catalog 的异步物化视图能感知数据变化，并按分区增量刷新。
- 同一文档给出三种加速方式的性能层级：Data Cache ≤ 物化视图 = 内表。Data Cache 是块级 LRU 缓存，不缓存计算结果；物化视图存的是预计算结果。 — [Data lake query acceleration with MVs](https://docs.starrocks.io/docs/using_starrocks/async_mv/use_cases/data_lake_query_acceleration_with_materialized_views/)
- 阿里云把 StarRocks 做成托管产品 EMR Serverless StarRocks，并提供"使用物化视图加速数据湖查询"的官方实践。说明国内云厂商已将 StarRocks 作为湖上即席查询的标准加速层。 — [阿里云 EMR Serverless StarRocks：物化视图加速湖查询](https://help.aliyun.com/zh/emr/emr-serverless-starrocks/use-materialized-views-to-accelerate-data-lake-queries)

**Apache Doris / VeloDB（原 SelectDB）**
- Doris 4.0.3 中与湖仓相关的改动：
  - Iceberg：新增 manifest 级缓存。
  - Paimon：支持 DLF Catalog + OSS-HDFS 存储。
  - 凭证：Catalog 凭证支持通过 AwsCredentialsProviderChain 加载。
  - Hudi：修复读取 Hudi Parquet 导致 BE 崩溃的问题。
  - 物化视图：修复改写和 CBO 选择问题；视图、物化视图、生成列可持久化 session 变量。
  - 检索：倒排索引 normalizer、类 Elasticsearch 的 boolean 查询、BM25。 — [Doris 4.0.3 Release](https://doris.apache.org/releases/v4.0/release-4.0.3/)
- VeloDB Cloud 提供两种部署模型：SaaS（全托管）和 BYOC（部署在客户云账号内）。 — [VeloDB Deployment Models](https://docs.velodb.io/cloud/management-guide/warehouse-management/)

**ClickHouse Cloud**
- 计算按 compute unit 计费，1 单元 = 8 GiB 内存 + 2 vCPU。空闲时可缩容到 0。
- Scale 及以上档位支持 compute-compute separation（多 warehouse 共享存储），以及纵向和横向自动伸缩。 — [ClickHouse Pricing](https://clickhouse.com/pricing)

**托管数仓/湖仓**
- BigQuery 的计算有两种计费模型：
  - on-demand：按扫描量计费。
  - capacity：按 slot-hour 计费，分 Standard、Enterprise、Enterprise Plus 三个版本。按秒计费，最少 1 分钟。 — [BigQuery pricing](https://cloud.google.com/bigquery/pricing)
- BigQuery 单个查询最长执行 6 小时，超时即失败。配额默认按 project 生效。 — [BigQuery Quotas](https://docs.cloud.google.com/bigquery/quotas)
- Databricks SQL 有三种 warehouse：SQL Classic、SQL Pro、SQL Serverless。Serverless 的价格已包含云主机成本。 — [Databricks workload types](https://docs.databricks.com/administration-guide/account-settings/workload-types.html)

**Hologres（阿里云）**
- Hologres 提供独享实例（包年包月或按量）。另有 Serverless Computing，专门把大 SQL 作业（CPU 或内存开销大的作业）卸载到共享 Serverless 资源池，以 CU·H 计量。 — [Hologres Serverless Computing 用量与计费](https://help.aliyun.com/zh/hologres/user-guide/product-pricing)

**ByteHouse（火山引擎）**
- 火山引擎 DataWind 的 SaaS 云托管版把数据存储与计算放在客户自有的 ByteHouse 云数仓版（CDW）上。在 ByteHouse 中按"计算组"配置角色。两个产品需在同一地域。 — [DataWind SaaS 云托管版使用流程](https://docs.byteplus.com/zh-CN/docs/DataWind/SaaS_Cloud-Hosted_Version_Usage_Process)

**Impala（存量）**
- 网易大数据平台"猛犸"以 Impala 作为 OLAP 查询引擎，支撑交互式查询与自助分析（BI 报表、自助数据分析）。主要优势是 MPP 架构、兼容 Hive 元数据、支持 Parquet/ORC。注意该文章年代较早。 — [腾讯云开发者社区转载：网易 Impala 实践](https://cloud.tencent.com/developer/news/713653)

### Inferences
- 湖上加速的标准做法分三层。底层是外部 Catalog，直接查 Iceberg/Paimon/Hive。中间是块级 Data Cache。上层是异步物化视图，按分区增量刷新并透明改写查询。StarRocks 与 Doris 都已具备这三层，我们的即席查询模块可以围绕这三层设计"加速建议/自动物化"功能。
- 中国市场的湖格式优先级可以排为 Paimon（阿里系、实时湖）和 Iceberg 并重，Hudi 存量维持，Delta 主要见于 Databricks 生态。依据是 Doris 和 StarRocks 的近期更新集中在 Iceberg 与 Paimon，Hudi 只做修复，Delta 在 4.0.3 中未出现。
- 【假设】以下内容无本轮来源支撑：
  - Trino/Presto 是联邦查询的事实标准（connector 架构、无存储）。
  - DuckDB/MotherDuck 代表"单机向量化 + 云端混合执行"路线。
  - Dremio 主打 Iceberg + Reflections（物化加速）。
  - Databend 是 Rust 编写、基于对象存储的云原生数仓。
  - ClickHouse 在 ClickBench 中长期处于前列，但其榜单由 ClickHouse 公司维护。
  
  引用以上内容前需要核实。

### Gaps
- 未取得 2026 年各引擎最新的 ClickBench / TPC-DS 排名和延迟、并发官方数据。需要直接查看 benchmark.clickhouse.com 和各厂商博客。
- Trino/Starburst、Dremio、Databend、DuckDB、Hologres 引擎层的架构细节，本轮均未检索。
- 腾讯云 WeData 的即席查询能力未检索到。

## Q2. 终端用户即席查询产品形态与关键功能

### Takeaway
产品形态分三类：
- 云厂商开发平台内嵌的 SQL 查询，如 DataWorks 数据分析。
- BI 平台的拖拽式自助分析，如 FineBI、DataWind、网易有数。
- 新一代 SQL/Notebook 协作工具，如 Hex、Sigma、Metabase、Mode、Superset SQL Lab。

国内产品的差异化重点在"数据查询管控"：按身份访问数据源、按版本限制结果的展示/复制/下载/分享行数、下载审批。海外产品则更强调协作、类电子表格交互和 AI 助手。

### Cited Findings
**阿里云 DataWorks 数据分析（SQL 查询）**
- 新版 SQL 查询默认采用查询模式（LIMIT 10000）。 — [SQL查询与分析(新版)](https://help.aliyun.com/zh/dataworks/user-guide/data-analysis-in-new-data-analysis/); [数据分析概述](https://help.aliyun.com/zh/dataworks/user-guide/overview-of-data-analysis)
- 数据查询管控的身份与授权：
  - 管理员可以给成员或角色授予某个数据源的查询权限，用户以该数据源的访问身份（RAM 用户、RAM 角色或用户名/密码）发起查询。
  - 以"指定身份"访问需要经过安全中心授权；以"登录者身份"访问则无需授权。
  - 标准模式工作空间的开发环境和生产环境分开管控。 — [数据查询管控](https://help.aliyun.com/zh/dataworks/user-guide/use-the-data-query-and-analysis-control-feature)
- 数据查询管控的结果限制：
  - 默认所有用户都能展示、复制、下载、分享查询结果，管理员可以收紧。
  - 展示上限默认且最大为 10,000 行。复制默认 100 行，最大 10,000 行。
  - 策略在租户的当前地域全局生效，只有租户管理员或租户安全管理员可以配置。 — 同上
- 全量下载的行数上限按 DataWorks 版本区分。实际上限取版本、策略、数据源三者中的最小值。

| 版本 | 下载行数上限 | 其他限制 |
|---|---|---|
| 基础版 | 0 | 不可下载 |
| 标准版 | 20 万行 | 超过 1 GB 截断 |
| 专业版 | 200 万行 | 未说明 |
| 企业版 | 500 万行 | 未说明 |

  — 同上
- 下载审批：文档只在风险识别规则中提到。命中"下载审批规则"的文件下载（挂载目录、"我的文件"）需要先审批。旧版文档提到企业版可配置风险识别规则，默认为"免审批下载"。 — 同上; [SQL查询与分析(旧版)](https://help.aliyun.com/zh/dataworks/user-guide/sql-query)
- 数据服务 API 的结果不受上述策略约束，由其自身行数上限控制（默认 2,000 行）。 — [数据查询管控](https://help.aliyun.com/zh/dataworks/user-guide/use-the-data-query-and-analysis-control-feature)

**火山引擎 DataWind**
- 定位为支持千亿级数据自助分析的一站式数据分析与协作平台，覆盖数据门户、数字大屏、管理驾驶舱。
- 提供 SaaS 云托管版，计算与存储落在客户自有的 ByteHouse 上，权限通过 IAM 子用户和 ByteHouse 计算组角色配置。 — [DataWind SaaS 云托管版](https://docs.byteplus.com/zh-CN/docs/DataWind/SaaS_Cloud-Hosted_Version_Usage_Process)
- DataWind 支持 Impala 等数据源。 — [DataWind Impala 数据源](https://docs.byteplus.com/zh-CN/docs/DataWind/Impala)

**帆软 FineBI**
- 官方定位为自助式 BI，覆盖数据准备、处理、可视化分析与共享的全流程。 — [What is FineBI](https://help.fanruan.com/finebi-en/doc-view-2097.html)
- Apache Doris 官方集成文档把 FineBI 的能力列为数据处理、即席分析、多维看板，适用场景包括"即席多维分析"，要求 FineBI 5.0 及以上。 — [Doris × FineBI](https://doris.apache.org/docs/4.x/connection-integration/data-integration/finebi/)
- Hologres 官方文档也提供 FineBI 对接指南，说明国内 BI 通常通过 JDBC 直连 OLAP 引擎做即席分析。 — [Hologres FineBI](https://help.aliyun.com/en/hologres/user-guide/finebi)
- 帆软官方博客称，自助数据建模支持拖拽字段、设置关联关系来定义口径，并能合并多个系统的数据、处理异常值和缺失值。 — [帆软博客](https://www.fanruan.com/blog/article/1785440/)

**海外工具**
- Metabase 的计费口径是：任何登录 Metabase 的人（直接登录或通过 SSO）都计为一个用户。该定价参考文件日期为 2026-05-06。 — [Metabase Pricing Reference](https://www.metabase.com/pricing.md)
- Hex 按 editor 席位收费，另收计算和 AI credits。 — [Basedash（第三方）](https://www.basedash.com/blog/best-bi-tools-with-usage-based-pricing-2026)
- MotherDuck 把 AI 功能做成计量项：SQL Assistant 每 160 次调用消耗 1 个 AI Unit，"FixIt"（SQL 报错自动修复）免费。说明 AI 写 SQL / 修 SQL 已成为即席查询的标配功能。 — [MotherDuck Pricing](https://motherduck.com/product/pricing/)

### Inferences
- 已有充分证据的"表配"（table stakes）功能：
  - 数据源级授权，区分以登录者身份还是以指定账号访问。
  - 结果展示、复制、下载、分享的行数与权限控制，并按版本分层。
  - 下载审批。
  - 开发环境与生产环境隔离。
  - 查询历史。
  - AI 写 SQL / 修 SQL。
- 行级与列级权限：本轮未拿到 DataWind 或 FineBI 的官方文档。【假设】两者都支持行列权限，需核实。
- 水印：DataWorks 文档未提及。根据经验，水印通常是 BI 层（如 FineBI、网易有数）或安全产品的功能，本轮未核实。
- 可借鉴的差异化方向：
  - 把"下载上限"做成版本门槛（DataWorks 的 0 / 20 万 / 200 万 / 500 万阶梯，是一种很好的付费墙设计）。
  - 拖拽分析与 SQL 双模式。
  - 支持客户自有计算（类似 DataWind 托管在客户 ByteHouse 上的模式）。

### Gaps
- 以下产品的功能清单未检索：网易有数（及其信创适配）、观远、腾讯云 WeData、Sigma、Mode、Superset SQL Lab。
- 各产品的 SQL 模板/参数化、查询结果缓存、kill/排队的产品化实现，未取得官方文档。

## Q3. 定价模型与具体价格

### Takeaway
即席查询的计费主要有五种模式：
1. 按扫描量：BigQuery $6.25/TiB。
2. 按 credit 或计算单元：Snowflake 每 credit $2/$3/$4；ClickHouse 约 $0.18–0.52/单元·小时。
3. 按 vCPU-小时：VeloDB SaaS $0.134–0.174。
4. 按 DBU：Databricks SQL Serverless $0.70/DBU。
5. 按席位：Metabase、Hex、Sigma。

另一种常见组合是"组织月费 + 用量"，例如 MotherDuck Business 每月 $250 + 用量。

### Cited Findings
**BigQuery**
- on-demand：每月首 1 TiB 免费，此后 $6.25/TiB。 — [BigQuery pricing](https://cloud.google.com/bigquery/pricing)
- capacity：页面中出现了 pay-as-you-go $0.04/slot-hour、1 年承诺 $0.036、3 年承诺 $0.032 的数字，但检索摘要没有标明对应哪个版本。
- 只有 Enterprise 和 Enterprise Plus 可以做 1 年或 3 年 slot 承诺。 — [BigQuery pricing](https://cloud.google.com/bigquery/pricing)
- 【假设】Standard 约 $0.04、Enterprise 约 $0.06、Enterprise Plus 约 $0.10 每 slot-hour。

**Snowflake**
- 在 AWS US East（Ohio）和 US West（Oregon），on-demand 每 credit 的价格为 Standard $2.00、Enterprise $3.00、Business Critical $4.00。 — [Snowflake Pricing Guide](https://snowflake.com/pricing/pricing-guide)
- 其他地域更贵，例如 Business Critical 在 AWS Canada 为 $4.50，EU Ireland/Frankfurt 为 $5.20，EU London 为 $5.40。Virtual Private Snowflake（VPS）不公开报价。 — [Snowflake Pricing Guide](https://snowflake.com/pricing/pricing-guide)
- Orb 于 2026-09-18 抓取的定价与上述一致。 — [Orb Pricing Atlas](https://www.withorb.com/pricing-atlas/snowflake)
- 自 2026-04-01 起，Cortex AI 改用 AI Credit 计费：global routing 统一 $2.00/AI Credit，与版本无关。 — [Snowflake AI pricing](https://docs.snowflake.com/user-guide/snowflake-cortex/pricing)

**Databricks SQL**
- 每 DBU 价格：SQL Serverless $0.70（已含云主机成本），SQL Pro $0.55，SQL Classic $0.22。 — [Databricks workload types](https://docs.databricks.com/administration-guide/account-settings/workload-types.html)
- Pro 和 Classic 的价格还要另付云主机费用。各地域价格不同，第三方来源引用 Azure East US 2026-11 的数据，与上述一致。 — [Data Studios（第三方）](https://www.datastudios.org/post/azure-databricks-pricing-dbu-rates-serverless-sql-warehouse-sizes)

**MotherDuck**
- 套餐：

| 套餐 | 价格 | 主要限制 |
|---|---|---|
| Lite | $0 | ≤3 个内部活跃用户，含 10 GB 存储和每月 10 小时 Pulse 计算 |
| Business | $250/组织/月 + 用量 | ≤10 个用户 |
| Enterprise | 定制 | 固定容量价格 |

- 计算价格：

| 实例 | 价格 | 计费方式 |
|---|---|---|
| Pulse | $0.60/CU·小时 | 按查询计量，最少 1 CU·秒 |
| Standard | $2.40/小时 | 按秒计费 |
| Jumbo | $4.80/小时 | 按秒计费 |
| Mega | $12.00/小时 | 按秒计费 |
| Giga | $24.00/小时 | 按秒计费 |

- 存储 $0.04/GB·月。AI 功能另计 $1/AI Unit。 — [MotherDuck Pricing](https://motherduck.com/product/pricing/)

**ClickHouse Cloud**
- 计算单价（每单元·小时）：

| 档位 | 全球区间 | AWS us-east-1 |
|---|---|---|
| Basic | $0.183–0.290 | $0.218 |
| Scale | $0.250–0.397 | $0.298 |
| Enterprise | $0.327–0.519 | $0.390 |

- 存储 $22–27.5/TB·月（各档位相同）。入流量免费，公网出流量 $0.10–0.19/GB。
- 无月度最低消费，新用户 30 天内赠 $300 试用额度。
- Basic 档最多 1 TB 存储、8–12 GiB 内存、单副本。SSO/SCIM/CMEK 仅在 Enterprise 档提供。
- BYOC 支持 AWS/GCP/Azure，需要找销售询价，不能自助开通。 — [ClickHouse Pricing](https://clickhouse.com/pricing)

**VeloDB Cloud**
- 当前文档中的价格：

| 部署方式 | Standard | Premium | 备注 |
|---|---|---|---|
| SaaS | $0.134/vCPU·小时 | $0.174/vCPU·小时 | 存储 $0.00004/GB·小时（约 $29/TB·月） |
| BYOC（示例价） | $0.11/vCPU·小时 | $0.143/vCPU·小时 | 只收服务费，云资源由云厂商直接计费 |

  — [VeloDB Billing Docs](https://docs.velodb.io/cloud/management-guide/billing/)
- 旧营销页写的是"起价 $0.063/vCPU/小时"，与现行文档冲突，可能已过时。 — [velodb.io SaaS price](https://velodb.io/price/cloud/saas)
- VeloDB 可以直接付费，也可以通过云市场付费。 — [VeloDB Billing Docs](https://docs.velodb.io/cloud/management-guide/billing/)

**阿里云 Hologres**
- 独享实例分包年包月和按量付费。按量付费的计算费用按规格 × 时长收取，存储按量收取，按小时结算。 — [Hologres 计费概述](https://help.aliyun.com/zh/hologres/product-overview/billing-overview)
- 包年包月文档列出华东1（杭州）和华东2（上海）的 CU 单价为 170 元，但检索摘要没有给出计费周期（推测为每 CU 每月，需核实）。 — [Hologres 包年包月](https://help.aliyun.com/zh/hologres/product-overview/subscription)
- Serverless Computing 的计费规则：
  - 按 CU·H 计量，每小时汇总一次。
  - 只有执行成功的 SQL 计费。
  - 2024-07-01 起正式收费。
  - 北京、杭州、深圳、上海地域可以用计算抵扣包抵扣。 — [Serverless Computing 计费](https://help.aliyun.com/zh/hologres/user-guide/product-pricing)

**按席位计费的 BI 工具**
- 以下价格均来自第三方，未在官方页核实：
  - Hex：Professional $36/editor/月，Team $75/editor/月，另有免费 Community 版。 — [Basedash](https://www.basedash.com/blog/best-bi-tools-with-usage-based-pricing-2026)
  - Metabase：加购许可证约 $15/用户/月起；企业版定制，Vendr 统计的中位合同约 $39k/年。 — [G2](https://www.g2.com/products/metabase/pricing); [Coefficient](https://coefficient.io/metabase-pricing)
  - Sigma：不公开定价。SpendHound 样本（160 个团队）显示平均合同 SMB 约 $56.8k/年，企业约 $230.7k/年。 — [SpendHound](https://www.spendhound.com/marketplace/sigma-computing-pricing)

### Inferences
- 引擎层计费已普遍按秒计量、空闲缩容到 0，单价落在约 $0.1–0.2/vCPU·小时。ClickHouse 每单元 2 vCPU 约 $0.22–0.39，折合每 vCPU 约 $0.11–0.20，与 VeloDB 的 $0.134–0.174 区间相当。我们的定价可以以此为锚。
- BYOC 普遍采用"只收软件服务费，比 SaaS 便宜约 18%（VeloDB：0.11 对 0.134）"或"找销售询价"（ClickHouse）的方式。
- 计费单位对比：按扫描量计费（BigQuery）对用户最直观，但成本容易失控；按计算时长计费更可控，但用户需要理解"集群规格"。
- 建议采用组合方案："基础版席位 + CU·时用量 + 按版本分层的治理功能（下载上限、审批、SSO、CMEK）"。这种组合同时出现在 DataWorks、ClickHouse、MotherDuck 的定价中。

### Gaps
- 以下价格本轮未取得：StarRocks / CelerData Cloud、Hologres 按量 CU·时单价、ByteHouse、腾讯云、Databend Cloud、Dremio Cloud、Starburst Galaxy。
- BigQuery 各版本 slot-hour 的准确单价需要在官方页核实。

## Q4. 多租户 SaaS 架构模式与中国企业预期（私有化、信创）

### Takeaway
国际 SaaS 的主流部署是"全托管 SaaS + BYOC + 私有连接"三选。国内云厂商则常用"计算资源落在客户云账号或实例上，分析平台按 SaaS 交付"的模式，例如 DataWind 托管在客户的 ByteHouse 上。国内大客户仍普遍要求私有化部署，并愿意为此承担更高成本。信创适配是招投标的硬门槛，但本轮未取得厂商的官方适配清单。

### Cited Findings
- ClickHouse Cloud 的租户隔离与部署形态：
  - Basic 档为单副本的小规格服务。
  - Scale 档提供 compute-compute 分离（多个 warehouse 读写同一份数据、相互隔离）和私有连接（PrivateLink / PSC / Private Link）。
  - Enterprise 档增加 CMEK、SAML SSO、SCIM，以及可预约升级窗口的发布通道。
  - BYOC 部署在客户 VPC 内运行。 — [ClickHouse Pricing](https://clickhouse.com/pricing)
- VeloDB Cloud：
  - SaaS 和 BYOC 两种模型并存。BYOC 按集群运行期间的 vCPU·小时计量服务费，基础设施由客户的云厂商直接计费。
  - 套餐在组织级别生效，适用于组织下所有集群。 — [VeloDB Deployment Models](https://docs.velodb.io/cloud/management-guide/warehouse-management/); [VeloDB Plans](https://docs.velodb.io/cloud/management-guide/billing/plans)
- Hologres 的工作负载隔离：把"大 SQL"卸载到 Serverless Computing 共享资源池，避免拖垮独享实例上的交互式查询。这是一种"独享 + Serverless 溢出"的混合隔离模式。 — [Hologres Serverless Computing](https://help.aliyun.com/zh/hologres/user-guide/product-pricing)
- DataWind 云托管版："SaaS 应用 + 客户自有 ByteHouse 计算组"，通过 IAM 子用户授权，要求同地域。 — [DataWind SaaS 云托管版](https://docs.byteplus.com/zh-CN/docs/DataWind/SaaS_Cloud-Hosted_Version_Usage_Process)
- DataWorks 把查询管控策略做到"租户 × 地域"粒度，开发与生产分离，由租户安全管理员统一配置。体现了国内多租户产品的"租户 → 工作空间 → 角色/成员"三级权限模型。 — [DataWorks 数据查询管控](https://help.aliyun.com/zh/dataworks/user-guide/use-the-data-query-and-analysis-control-feature)
- 私有化部署：私有云部署适合数据敏感的大型企业，能完全掌控数据生命周期，但前期投入和运维成本较高。该说法来自资讯类评测，属于观点。 — [凤凰科技 BI 对比](https://tech.ifeng.com/c/8rFFU6b2qb5)
- 帆软博客讨论了 BI 的国产化替代场景，但没有给出具体的芯片、OS、数据库适配清单。 — [帆软博客：国产大数据平台能否全面替代](https://www.fanruan.com/blog/article/1810129/)

### Inferences
- 建议把部署形态做成三档：
  - 公有云 SaaS：共享控制面，每个租户独立计算组或 warehouse，Serverless 资源池承接大查询。
  - BYOC / 云托管：计算在客户账号内，我方只收服务费。
  - 私有化：可交付安装包，需完成信创适配。
- 工作负载隔离要同时覆盖三个层次：租户间物理隔离（独立计算组）、租户内按队列或资源组隔离（如 Doris Workload Group、StarRocks 资源组，见下方"专家做法与设计取舍"中的出处）、大查询溢出到 Serverless。
- 【假设】国内信创常见的组合要求是鲲鹏/海光/飞腾 CPU + 麒麟/统信 OS + 达梦/人大金仓/OceanBase/GaussDB 元数据库，招标时通常需要互认证书。

### Gaps
- 以下信创适配资料本轮未检索到：网易有数、FineBI、StarRocks、Doris 的官方互认证书或适配清单。
- 未取得 IDC 中国 / Gartner 对国内 BI 和数据分析市场份额的公开数据。

## Q5. 用户痛点与产品应对

### Takeaway
即席查询的四大痛点是：慢查询、成本失控、权限复杂、SQL 门槛（这四项是任务给定的痛点框架，本轮未取得量化用户调研数据支撑其排序）。各家的应对思路一致：
- 慢查询：缓存、物化视图、Serverless 溢出。
- 成本失控：超时与排队超时、资源监控、预算告警或硬上限。
- 权限复杂：集中化的查询管控策略、身份映射。
- SQL 门槛：拖拽自助分析、AI 写 SQL / 修错。

### Cited Findings
**成本失控**
- Snowflake 提供多层成本防线：
  - `STATEMENT_TIMEOUT_IN_SECONDS` 限制单条语句的最长运行时间，可在账户、用户、会话、warehouse 级别设置。
  - `STATEMENT_QUEUED_TIMEOUT_IN_SECONDS` 取消排队过久的语句。官方理由是：过期查询最终执行时已不再有用，只会浪费 credit。
  - Resource Monitor 可以覆盖多个 warehouse 或整个账户，达到额度时挂起 warehouse。
  - 官方还提供 SQL 查出未挂 monitor 的 warehouse，因为这些 warehouse "易受失控成本影响"。 — [Snowflake Cost controls for warehouses](https://docs.snowflake.com/en/user-guide/cost-controlling-controls)
- BigQuery 的内置配额主要用于公平使用和系统保护，不是按查询的消费上限。官方建议把美元阈值换算成扫描字节数来设告警（例如约 $100），但这只是告警，不是硬上限。
- BigQuery 的计费字节与实际扫描字节可能不同：计费有向上取整，每次查询有最低计费量。 — [BigQuery monitoring dashboard](https://docs.cloud.google.com/bigquery/docs/monitoring-dashboard); [BigQuery Quotas](https://docs.cloud.google.com/bigquery/quotas)
- Hologres Serverless Computing 只对执行成功的 SQL 计费，失败的不收费。这是对"试错型即席查询"友好的计费设计。 — [Hologres Serverless Computing 计费](https://help.aliyun.com/zh/hologres/user-guide/product-pricing)

**慢查询**
- StarRocks 官方给出湖上加速路径：Data Cache（块缓存）→ 异步物化视图（分区增量刷新 + 透明改写），后者性能可达内表水平。 — [StarRocks MV for data lake](https://docs.starrocks.io/docs/using_starrocks/async_mv/use_cases/data_lake_query_acceleration_with_materialized_views/)

**权限与数据外泄**
- DataWorks 的做法：
  - 默认放开展示、复制、下载、分享，管理员按需收紧。
  - 展示和复制设行数上限，下载上限按版本分层。
  - 命中风险规则的下载需要审批。 — [DataWorks 数据查询管控](https://help.aliyun.com/zh/dataworks/user-guide/use-the-data-query-and-analysis-control-feature)

**SQL 门槛**
- MotherDuck 内置 SQL Assistant（计量收费）和 FixIt（免费的 SQL 报错修复）。 — [MotherDuck Pricing](https://motherduck.com/product/pricing/)
- FineBI 等产品用拖拽式自助建模降低门槛。 — [帆软博客](https://www.fanruan.com/blog/article/1785440/)

### Inferences
- 即席查询模块应把"治理"做成默认开启：
  - 运行前：扫描量或成本预估。
  - 运行中：语句超时、排队超时、并发上限、手动或自动 kill。
  - 运行后：按用户、项目统计成本，设预算告警和硬上限。
  
  对标 Snowflake 的 timeout + resource monitor，补齐 BigQuery 只有告警、没有硬上限的不足。
- "失败不计费"和"免费修 SQL"适合作为对新手友好的差异化卖点。

### Gaps
- 未取得系统性的用户调研或问卷数据（如 G2 评论聚合、InfoQ 中国调研）来量化各痛点的占比。
- 已核实：BigQuery `maximum_bytes_billed` 超限时查询在执行前失败且不计费，详见"专家做法与设计取舍"。

## 专家做法与设计取舍

> 本节按功能点组织，每个功能点包含五部分：共识做法、分歧、取舍、踩坑、【假设】。
> - 共识做法：领先产品普遍采用的设计。
> - 分歧：各家路线不一致的地方。
> - 取舍：围绕性能、成本、一致性、权限、合规、易用性的权衡。
> - 踩坑：官方文档或实践者明确警示的问题。
> - 【假设】：无来源支撑的推断，不得当作事实引用。

### Takeaway
领先产品在即席查询上的共识可以归结为四条：
1. 成本控制要在执行前拦截，不能只靠事后告警。
2. 资源治理放在准入阶段（排队），不在运行中杀查询。
3. 缓存分两层：结果缓存（零计算、强一致失效）和物化视图（可容忍有界陈旧）。
4. 行列权限在查询运行时由引擎动态改写。

主要分歧在三点：
- 按扫描量还是按算力计费。
- 硬上限还是告警。
- 物化视图是严格新鲜还是允许有界陈旧。

### Cited Findings

#### 1. 成本护栏（执行前预估 / 硬上限 / 超时）

**共识做法**
- 执行前预估加硬上限。BigQuery 支持 dry run 预估扫描字节；设置 `maximum_bytes_billed` 后，预估超限的查询在执行前失败且不收费。 — [BigQuery cost best practices](https://docs.cloud.google.com/bigquery/docs/best-practices-costs)
- 按天配额。BigQuery 可以按项目或按用户设置每日处理量自定义配额，达到后在配额重置前无法再查询，相当于硬上限。 — [BigQuery cost best practices](https://docs.cloud.google.com/bigquery/docs/best-practices-costs)
- 运行时与排队超时。Snowflake 提供 `STATEMENT_TIMEOUT_IN_SECONDS` 和 `STATEMENT_QUEUED_TIMEOUT_IN_SECONDS`，Resource Monitor 达到额度时挂起 warehouse。 — [Snowflake cost controls](https://docs.snowflake.com/en/user-guide/cost-controlling-controls)

**取舍**
- 预估值是上界，可能高于实际计费字节。在聚簇表上，查询可能因上界预估被误拦，即使实际计费会低于上限。安全换来了一定的可用性损失。 — [BigQuery cost best practices](https://docs.cloud.google.com/bigquery/docs/best-practices-costs)
- 启用行级安全的表，dry run 一律返回 0 字节，目的是防止侧信道攻击。权限安全的优先级高于成本预估的准确性。 — 同上

**踩坑**
- 在非聚簇表上，`LIMIT` 不会减少读取的数据量。新手常以为加 LIMIT 就能省钱。
- 官方建议探索数据时用表预览（控制台 Preview、`bq head`、`tabledata.list`），预览免费且不占配额。 — [BigQuery cost best practices](https://docs.cloud.google.com/bigquery/docs/best-practices-costs)
- Snowflake 官方专门提供 SQL 查出未挂 Resource Monitor 的 warehouse，并称这些 warehouse "易受失控成本影响"。默认不设护栏是常见事故来源。 — [Snowflake cost controls](https://docs.snowflake.com/en/user-guide/cost-controlling-controls)
- BigQuery 的监控告警只是告警，不是上限，需要和配额、`maximum_bytes_billed` 配合使用。 — [BigQuery monitoring dashboard](https://docs.cloud.google.com/bigquery/docs/monitoring-dashboard)

**分歧**
- 按扫描量计费（BigQuery on-demand）便于给出单查询美元预估，但成本与扫描量强相关。
- 按算力时长计费（Snowflake、ClickHouse、VeloDB、MotherDuck）的成本取决于集群规格和运行时长，单查询成本难以事前精确预估，更依赖超时和预算监控。 — [BigQuery pricing](https://cloud.google.com/bigquery/pricing); [ClickHouse pricing](https://clickhouse.com/pricing); [Snowflake cost controls](https://docs.snowflake.com/en/user-guide/cost-controlling-controls)

#### 2. 并发治理（排队 / 资源组 / 大查询隔离）

**共识做法**
- 按用户、来源、查询类型把查询路由到资源组，组上设并发上限、排队上限和内存软上限。
- Trino 的资源组参数：`hardConcurrencyLimit`、`maxQueued`（排满后新查询被拒绝）、`softMemoryLimit`。
- Trino 的选择器可按 user、userGroup、source、queryType、clientTags 匹配。调度策略可选 fair、weighted_fair、weighted、query_priority。 — [Trino Resource Groups](https://trino.io/docs/current/admin/resource-groups.html)

**取舍**
- Trino 的资源组限制只作用于准入，不影响运行中的查询："does not cause running queries to fail; instead new queries become queued"。好处是用户体验稳定、不会中途失败；代价是已经在跑的大查询仍可能吃满资源，需要另配单查询内存或超时上限。 — [Trino Resource Groups](https://trino.io/docs/current/admin/resource-groups.html)
- StarRocks 的两代排队机制：
  - Query Queue v1 按并发、内存、CPU 阈值触发排队。
  - v2（3.3 引入，4.1 起默认启用）改为估算每个查询所需的逻辑 slot 再排队。v2 下 `max_cpu_cores` 失效；超出 `concurrency_limit` 时直接报 "Exceed concurrency limit"，除非开启组级排队。 — [StarRocks Query Queues](https://docs.starrocks.io/docs/administration/management/resource_management/query_queues/)

**踩坑**
- StarRocks 的内存准入不预留内存，同时放行的多个查询可能一起超限。只要一个节点超阈值，所有新查询都会被挡住，即使其他节点仍有空闲内存。
- 官方建议 `query_queue_mem_used_pct_limit` 设在 0.75–0.85，并且必须同时设置 `query_mem_limit`。
- 排队超时 `query_queue_pending_timeout_second` 默认 300 秒。 — [StarRocks Query Queues](https://docs.starrocks.io/docs/administration/management/resource_management/query_queues/)

**分歧（隔离粒度）**
- Snowflake、ClickHouse Scale 用独立 warehouse 或计算组做物理隔离。 — [ClickHouse pricing](https://clickhouse.com/pricing)
- Hologres 把大 SQL 溢出到 Serverless 共享池。 — [Hologres Serverless](https://help.aliyun.com/zh/hologres/user-guide/product-pricing)
- Trino、StarRocks 在同一集群内用资源组做逻辑隔离。
- 物理隔离更稳但成本高；逻辑隔离更省但存在"吵闹邻居"风险。【假设】这一成本与稳定性的权衡是行业常识，本轮未取得量化来源。

#### 3. 结果缓存 vs 物化视图 vs 数据缓存

**共识做法**
- 三层加速的定位不同：
  - 结果缓存：命中即跳过执行，数据一变即失效。
  - 数据缓存：块级缓存，不缓存计算结果。
  - 物化视图：保存预计算结果，可增量刷新并透明改写查询。 — [StarRocks MV for data lake](https://docs.starrocks.io/docs/using_starrocks/async_mv/use_cases/data_lake_query_acceleration_with_materialized_views/); [Snowflake persisted results](https://docs.snowflake.com/en/user-guide/querying-persisted-results)

**结果缓存的规则与坑（以 Snowflake 为例）**
- 结果保留 24 小时，每次复用重置计时，最长保留到首次执行后 31 天。 — [Snowflake persisted results](https://docs.snowflake.com/en/user-guide/querying-persisted-results)
- 复用需要同时满足以下条件，即使全部满足也"不保证"复用：
  - SQL 文本完全一致，大小写或表别名不同都无法命中。
  - 不含 RANDOM、UUID_STRING 等非确定性函数或外部函数。
  - 底层数据未变，包括重聚簇引起的 micro-partition 变化。
  - 当前角色对所有相关表都有权限。 — 同上
- 设计含义有两点：
  - 结果缓存的命中判断必须纳入权限校验，否则会导致越权读取。
  - 拖拽式 BI 生成的 SQL 需要规范化（固定大小写和别名），否则命中率低。【假设】第二点是根据"文本完全一致"规则推出的建议。

**物化视图的取舍**
- BigQuery 允许在"永不陈旧"和"有界陈旧"（`max_staleness`）之间选择，用可控的新鲜度换取稳定的性能和可控的成本。 — [BigQuery MV intro](https://cloud.google.com/bigquery/docs/materialized-views-intro)
- Snowflake 物化视图在基表变化后，可以对未变部分用物化结果、对变化部分读基表。结果缓存则必须数据未变且函数确定。 — [Snowflake MV](https://docs.snowflake.com/en/user-guide/views-materialized)

**物化视图的踩坑（Doris 官方最佳实践）**
- 基表频繁更新会让物化视图频繁失效，无法用于透明改写。
- 物化视图越多，透明改写的选择耗时越长。
- 部分分区失效时，可以用"有效分区 UNION ALL 基表"的方式继续改写。 — [Doris Async MV Best Practices](https://doris.apache.org/docs/4.x/query-acceleration/materialized-view/async-materialized-view/use-guide/)

**其他限制**
- Snowflake 中，带行访问策略的表上不能创建物化视图；已有物化视图的表也不能再加行访问策略。权限与加速存在冲突，选型时需要验证。 — [Snowflake Row Access Policies](https://docs.snowflake.com/en/user-guide/security-row-intro)

#### 4. 行级 / 列级权限

**共识做法**
- 在查询运行时由引擎动态改写，而不是由 BI 层拼 WHERE 条件。
- Snowflake 把受保护的表或视图包进动态 secure view，在运行时求值。可见性通常取决于 `CURRENT_ROLE()`、`IS_ROLE_IN_SESSION()` 或映射表查询。
- 行策略（过滤哪些行）与列脱敏策略（改写哪些值）分开。两者同时存在时先求值行策略，同一列不能同时出现在两类策略的签名中。 — [Snowflake Row Access Policies](https://docs.snowflake.com/en/user-guide/security-row-intro)
- 国内做法：DataWorks 在数据源访问层做身份映射，分"指定身份"和"登录者身份"两种；结果展示、复制、下载、分享由租户安全管理员统一管控。 — [DataWorks 数据查询管控](https://help.aliyun.com/zh/dataworks/user-guide/use-the-data-query-and-analysis-control-feature)

**取舍（权限 vs 性能）**
- 策略参数越少越快，因为绑定列即使查询未引用也会被扫描。
- 简单的 CASE 表达式比映射表查询快。
- 受保护的表无法再用元数据捷径（如 `COUNT(*)`、`MAX()`），这类查询会明显变慢。
- 大表建议按策略过滤列做聚簇。 — [Snowflake Row Access Policies](https://docs.snowflake.com/en/user-guide/security-row-intro)

**踩坑**
- 行策略不阻止插入，也不阻止对可见行的更新和删除。
- 映射表不受 Time Travel 版本控制，策略始终读映射表的当前内容。
- 数据共享场景下，消费方账户的 `CURRENT_ROLE()` 和 `CURRENT_USER()` 返回 NULL。
- 行访问策略需要 Enterprise 版及以上，属于付费分层功能。 — [Snowflake Row Access Policies](https://docs.snowflake.com/en/user-guide/security-row-intro)

**身份模式的分歧（DataWorks）**
- "登录者身份"无需额外授权，权限跟人走、审计清晰。
- "指定身份"（共享账号）需要经过安全中心授权，用起来方便，但多人共用一个数据库账号时审计粒度会变粗。 — [DataWorks 数据查询管控](https://help.aliyun.com/zh/dataworks/user-guide/use-the-data-query-and-analysis-control-feature)
- 【假设】"指定身份导致审计粒度变粗"是推断，DataWorks 文档未明确这样表述。

#### 5. 结果导出 / 下载合规

**共识做法（国内）**
- 默认放开，由管理员收紧。展示、复制设行数上限（10,000 / 100–10,000）。
- 下载上限按版本分层：0、20 万、200 万、500 万行，实际取版本、策略、数据源三者的最小值。
- 命中风险规则的下载需要审批。 — [DataWorks 数据查询管控](https://help.aliyun.com/zh/dataworks/user-guide/use-the-data-query-and-analysis-control-feature)

**踩坑**
- 查询管控策略不覆盖数据服务 API 的结果，后者有独立上限（默认 2,000 行）。如果只在 SQL 查询入口设防，API 通道会成为绕过路径。
- 数据开发模块的导出策略需要另行配置。 — 同上

**未取得来源的部分**
- 水印、导出脱敏、外发审计的领先实践，本轮没有官方来源，见 Gaps。

#### 6. 降低 SQL 门槛（AI / 自助）

**共识做法**
- AI 写 SQL 和自动修错已经产品化。MotherDuck 的 SQL Assistant 计量收费（每 160 次调用 1 个 AI Unit），FixIt 免费。
- Snowflake 自 2026-04-01 起把 AI 用量单独以 AI Credit 计价（$2/AI Credit）。
- 业界在 AI 功能上的分歧是：将其作为免费引流功能，还是单独计量。 — [MotherDuck Pricing](https://motherduck.com/product/pricing/); [Snowflake AI pricing](https://docs.snowflake.com/user-guide/snowflake-cortex/pricing)

### Inferences
以下是基于上述出处的设计建议：
- 成本护栏必须做到执行前预估加硬拦截，覆盖单查询、每用户每天、每项目预算三层；超时和排队超时默认开启。仅告警不足以防止失控，BigQuery 和 Snowflake 的文档都把未设护栏视为风险。
- 资源治理采用"资源组准入排队 + 单查询内存或超时上限"组合，以弥补准入控制管不到运行中查询的缺陷（Trino、StarRocks 文档都提示了这一点）。
- 结果缓存的命中键必须包含规范化后的 SQL、数据版本和权限上下文。物化视图要允许按业务配置陈旧容忍度，并控制物化视图的数量。
- 行列权限应在引擎层统一实现（策略对象 + 运行时改写），在 BI 层只做展示。还需提前验证与物化视图、结果缓存、元数据捷径之间的冲突。
- 导出管控要覆盖所有出口：SQL 查询、开发模块、API、BI 下载，避免出现旁路。

### Gaps
- 下载水印、导出审批流的领先产品官方实践未检索到。DataWorks 文档未提及水印。
- 没有找到关于"即席查询痛点占比"的独立量化调研（G2 评论聚合、IDC 或信通院调研等）。
- StarRocks 的 `big_query_cpu_second_limit`、`big_query_scan_rows_limit` 在所抓取的页面上未说明，需查看资源组文档。
- BigQuery 缓存结果是否免费，在所抓取的页面上未明确说明。【假设】缓存命中不计费，需核实。
