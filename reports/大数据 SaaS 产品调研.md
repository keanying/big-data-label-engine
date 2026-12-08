# 以统一语义底座把四种数据能力卖出去

**结论先行：** 能商业化的组合不是把四个模块拼在一起。核心应该是"统一指标/标签语义层"：一个指标或标签只定义一次，就能编译成五种交付物，分别是动态查询 API、带版本的快照数据集 ID、人群包 ID、ChatBI 答案和 MCP 工具。即席查询负责执行语义层编译出的 SQL，也是语义层覆盖不到时的兜底入口。数据地图是上下文与治理的底座，不单独收费。

这个判断有三组证据。

第一，语义层是目前提升 AI 问数准确率最可靠的手段。一项独立对照实验只给大模型加了一份 4KB 的语义说明，三个前沿模型的准确率就从 **45.5%–50.5% 升到 67.7%–68.7%**（[arXiv 2604.25149](https://arxiv.org/abs/2604.25149)）。dbt 的自测中，语义层范围内的问题准确率达到 **98%–100%**，同条件下 Text-to-SQL 为 84%–90%（[dbt](https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026)）。

第二，数据目录作为独立品类正在被平台吞并。Salesforce 以超过 80 亿美元收购 Informatica，并把它的目录与治理能力并入 Agentforce 360（[Salesforce](https://www.salesforce.com/news/press-releases/2025/11/18/salesforce-completes-acquisition-of-informatica/)）。DataWorks 把血缘分析设为标准版及以上才有的功能（[DataWorks](https://help.aliyun.com/zh/dataworks/user-guide/overview-datamap)）。

第三，中国应用层软件预算小、增长慢。BI 市场 2024 年为 **10.7 亿美元，同比 +8.1%**（[搜狐转引 IDC](https://www.sohu.com/a/900045072_100109029)）。大数据平台底座 2025 年为 **267.9 亿元，同比 +27.8%**，但阿里云一家就占公有云子市场的 **48.7%**（[阿里云/IDC](https://www.aliyun.com/analyst-reports/idc-bdp-2025)）。

由此得出的打法：主卖点放在"指标/标签 + AI"；与云厂商做生态伙伴，不正面竞争；首批行业选金融、零售消费、运营商和政企；定价用"平台费或创作者席位 + 用量/AI Credits"的混合模式；部署同时支持 SaaS、BYOC 和私有化。

最大的三个不确定性都要在 MVP 阶段验证：中国客户是否愿意为标准化 SaaS 付费；"快照数据集 ID"这个差异点是否有真实需求（本次调研没找到任何公开产品把它做成一等对象）；私有化部署下生成式 AI 的合规边界在哪里。

> **阅读约定。** 正文中附链接的陈述都来自研究笔记里的公开来源。笔记中凡没有来源 URL 的内容，在本文一律标为 **【假设/待验证】**，不当作事实使用。准确率、ROI 一类数字大多是厂商自测，文中标为"厂商自述"。每个模块的"我们的方案"属于设计决策：如果某项决策依赖的前提没有来源，同样标【假设/待验证】。

---

## 一、市场与竞品格局：底座高速增长，应用层小而慢

### 中国：钱在底座，应用层是几十亿元的小池子

中国的数据预算明显集中在底座层。IDC 口径下，2025 年中国大数据平台市场 **267.9 亿元，同比 +27.8%**。其中公有云部分约 117.1 亿元，同比约 +39%。阿里云在公有云子市场占 48.7%，"超过第二至第四名之和"（[阿里云/IDC](https://www.aliyun.com/analyst-reports/idc-bdp-2025)）。

应用层的规模小得多，增长也慢：

| 细分市场 | 规模 | 增速 | 来源 |
|---|---|---|---|
| BI | 2024 年 10.7 亿美元（不到 80 亿元人民币） | +8.1%。IDC 2020 年曾预测 2025 年达 13.3 亿美元，实际明显偏低 | [搜狐转引 IDC](https://www.sohu.com/a/900045072_100109029)；[ChinaByte](https://m.chinabyte.com/cloud/115/725770615.shtml) |
| 数据治理 | 2023 年 30.8 亿元 | +7.8% | [新浪科技](https://finance.sina.com.cn/tech/roll/2025-08-04/doc-infivmiv1809656.shtml) |
| CDP | 2025 年下半年约 1.34 亿美元；预计 2030 年 5.41 亿美元 | +18.5%；2026–2030 年 CAGR 18.7% | [腾讯云转载 IDC](https://cloud.tencent.com/document/product/1293/139070) |
| 可信数据空间 | 2025 年预测 30.4 亿元 | — | [智通财经](https://cn.investing.com/news/stock-market-news/article-2775090) |

CDP 市场中，腾讯企点营销云以 **21.5%** 的份额排第一（[腾讯云转载 IDC](https://cloud.tencent.com/document/product/1293/139070)）。

把 BI、治理和部分平台层加总，本产品在中国可触达的软件 TAM 大约是 100–150 亿元，而且会被云厂商捆绑销售压缩。**【假设/待验证：这是粗略加总，没有来源核实】**

厂商的经营数据印证了"应用层天花板低"。明略科技 2022–2024 年收入在 12.69 亿到 14.62 亿元之间徘徊，2025 年为 14.26 亿元，同比 +3.2%（[新浪](https://finance.sina.com.cn/tech/csj/2025-06-10/doc-inezrhrx9960544.shtml)；[新浪财经头条](https://cj.sina.com.cn/articles/view/1650111241/625ab30902001h5ru)）。BI 龙头帆软 2024 年销售额约 15.7 亿元，这是百度百科口径，不是审计数据（[百度百科](https://baike.baidu.com/item/%E5%B8%86%E8%BD%AF%E8%BD%AF%E4%BB%B6%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8/68125301)）。观远最后一次公开融资是 2022 年的 2.8 亿元 C 轮（[观远](https://www.guandata.com/blogdetail/20220222)），Kyligence 的最后公开大额融资是 2021 年 D 轮（[PitchBook](https://pitchbook.com/profiles/company/102119-14)）。

数据中台厂商也在集体改换叙事。袋鼠云 2025 年秋转向"多模态数据中台"（[知乎](https://zhuanlan.zhihu.com/p/1966178935726375007)）。Aloudata 没有与阿里云正面竞争，而是与瓴羊 Quick BI 结成战略合作（[新浪](https://finance.sina.com.cn/jjxw/2025-03-25/doc-ineqvzsq5860357.shtml)）。

### 全球：消费计费的平台高速增长，点工具被并购或捆绑

全球对照的特点是平台层高增长、高留存：

| 厂商 | 规模与增速 | 留存 | 来源 |
|---|---|---|---|
| Databricks | 2026 年 2 月 run-rate 超过 54 亿美元，同比 +65%；同年 7 月底超过 70 亿美元 | 净留存超过 140% | [Databricks](https://databricks.com/company/newsroom/press-releases/databricks-grows-65-yoy-surpasses-5-4-billion-revenue-run-rate)；[Constellation](https://www.constellationr.com/insights/news/databricks-hits-7-billion-revenue-run-rate-q2-190-billion-valuation) |
| Snowflake | FY2026 产品收入 44.7 亿美元 | NRR 125% | [SEC](https://www.sec.gov/Archives/edgar/data/1640147/000164014726000023/snowflake2026ars.pdf) |

与此同时，数据栈正在"再捆绑"：

- Fivetran 与 dbt Labs 合并，合并后 ARR 接近 6 亿美元（[BusinessWire](https://www.businesswire.com/news/home/20251013172495/en/Fivetran-and-dbt-Labs-Unite-to-Set-the-Standard-for-Open-Data-Infrastructure)）。
- Fivetran 收购 Census，以 Activations 的名义提供反向 ETL（[TechCrunch](https://techcrunch.com/2025/05/01/fivetran-acquires-census-to-become-end-to-end-data-movement-platform/)）。
- Databricks 约 10 亿美元收购 Neon（[TechTarget](https://www.techtarget.com/data-technologies/news/366623864/Databricks-adds-Postgres-database-with-1B-Neon-acquisition)）。
- Salesforce 收购 Informatica。

数仓巨头也在押注语义层。Databricks Ventures 领投了 Cube 的 2500 万美元融资（[Cube](https://cube.dev/blog/cubes-raises-25-million)），Snowflake Ventures 领投了 AtScale 迄今最大一笔股权融资（[BusinessWire](https://www.businesswire.com/news/home/20251218641296/en/atscale-announces-equity-financing-led-by-snowflake)）。

全球数据目录市场的估算口径差异很大，2025 年从 13.22 亿美元（[IMARC](https://www.imarcgroup.com/data-catalog-market-statistics)）到 36.7 亿美元（[Mordor](https://www.mordorintelligence.com/industry-reports/data-catalog-market)）不等，本文只给区间。

### 四种能力的竞品地图

| 能力 | 中国代表产品 | 全球代表产品 | 可引用的价格锚点 |
|---|---|---|---|
| 即席查询 / OLAP | DataWorks 数据分析、Hologres、EMR Serverless StarRocks、DataWind + ByteHouse、FineBI | Snowflake、BigQuery、Databricks SQL、ClickHouse Cloud、MotherDuck、Hex | BigQuery 按需 $6.25/TiB（[GCP](https://cloud.google.com/bigquery/pricing)）；Snowflake $2/$3/$4 每 credit（[Snowflake](https://snowflake.com/pricing/pricing-guide)）；VeloDB SaaS $0.134–0.174/vCPU·时（[VeloDB](https://docs.velodb.io/cloud/management-guide/billing/)） |
| 统一指标 / 语义层 | Dataphin（OneData）、Aloudata CAN、Kyligence Zen、数势 SwiftMetrics、腾讯云 QueryMetric | dbt Semantic Layer、Cube、AtScale、Looker、Snowflake Semantic Views、Databricks Metric Views | Cube Starter $40/开发者/月，Premium $80（[Cube](https://cube.dev/pricing)）；Kyligence Zen Standard $59/用户/月（第三方，[Capterra](https://www.capterra.com/p/10006707/Kyligence-Zen/)） |
| 标签 / 人群 / CDP | 火山 VeCDP、神策、阿里 Quick Audience、腾讯企点 | Segment、Hightouch、Fivetran Activations、Adobe RT-CDP | Segment 约 $120/月对应 1 万 MTU（第三方，[usehardal](https://usehardal.com/blog/segment-pricing)）；Hightouch 不限席位和 MTU，按用量询价（[Hightouch](https://hightouch.com/pricing)） |
| 数据地图 | DataWorks 数据地图、火山 DataLeap、WeData / DataArts（未复核） | DataHub、OpenMetadata、Atlan、Collibra、Alation、Unity Catalog | Collibra 约 $170k/年（竞品口径，[Atlan](https://atlan.com/collibra/pricing)）；Vendr 统计 Collibra/Alation 年度花费中位数约 $197k（[CostBench](https://www.costbench.com/compare/alation-vs-collibra/)） |
| AI 分析 | Quick BI 智能小Q、DataWorks Data Agent、数势 SwiftAgent、Aloudata Agent、火山 DataAgent | Snowflake Cortex Analyst、Databricks Genie、ThoughtSpot Spotter | DataWorks Data Agent ¥69–¥1,490/席位/月，¥0.05/Credit（[阿里云](https://help.aliyun.com/zh/dataworks/dataworks-data-agent-agent-billing)）；BytePlus DataWind 基础服务 $23,000/年，知识增值服务 $80,000/年（[BytePlus](https://docs.byteplus.com/ko/docs/DataWind/Billing_for_BytePlus_Product_and_Service)） |

这张地图说明了一个结构性空白。国内指标平台厂商只有指标，CDP 厂商只有标签和人群，BI 厂商只有数据集，云厂商什么都有，但每块都绑定自家引擎。把"指标 + 标签 + 目录"打通成统一语义底座，再叠加 AI，目前没有中立厂商完整做到。**【假设/待验证：基于本次调研覆盖范围的推断。网易有数、火山 DataLeap 指标、衡石等产品的完整能力本次没有取得一手文档】**

---

## 二、目标客户与场景：先打金融、零售消费、运营商和政企

### 付费意愿集中在四类行业

现有证据都指向同四类行业，但本次没有找到量化的行业付费意愿（WTP）数据：

- 金融：Aloudata CAN 的公开客户有平安证券（[新浪](https://finance.sina.com.cn/jjxw/2025-03-25/doc-ineqvzsq5860357.shtml)）；数势科技主打金融，案例包括上海银行"智能问数平台"（[数智化案例展](https://datayuan.substack.com/p/182)）和贷款异常秒级归因（[环球金融网](http://solution.yktchina.com/static/2025/0807/082025_89488.html)）。
- 零售消费与航空：Aloudata 的公开客户还有麦当劳中国和南方航空。
- 运营商：2025 年 A 股数据资源入表中，三大运营商占金额的 **55% 以上**（[第一财经](https://www.yicai.com/news/103244802.html)）。
- 政企：IDC 判断本地部署仍是金融、政企大客户 CDP 采购的核心盘，SaaS 是主要增量，预计 2030 年 SaaS 占比超过 50%（[腾讯云转载 IDC](https://cloud.tencent.com/document/product/1293/139070)）。

互联网头部公司大多自建数据平台，付费意愿低。**【假设/待验证：没有来源】**

### 买方三角：经济决策者、使用者、把关人

| 角色 | 典型人选 | 关注点 |
|---|---|---|
| 经济决策者 | CDO/CIO（金融、国企），或数字化/增长负责人（零售） | 口径统一、取数时效、营销转化 |
| 使用者 | 数据分析师、BI 开发、业务运营 | 好不好用、快不快 |
| 把关人 | 信息安全/合规 | 等保、分类分级、导出审计 |

**【假设/待验证：没有访谈数据，需要客户访谈验证】**

### 核心场景与模块映射

| 场景 | 主要模块 | 交付物 | 依据 |
|---|---|---|---|
| 管理驾驶舱、经营分析、监管报送口径统一 | 统一指标 + 即席查询 | 指标动态 API、快照数据集 ID | 国内指标平台把"统一口径"作为核心卖点（[woshipm](https://www.woshipm.com/data-analysis/4735783.html)）；用例清单本身【假设/待验证】 |
| 会员分群推送到营销自动化、广告 DMP、企微 SCRM | 标签与人群 | 人群包 ID、增量同步、广告平台连接器 | Quick Audience 支持推送到达摩盘、巨量引擎、腾讯广告等（[阿里云](https://www.alibabacloud.com/help/zh/quick-audience/latest/user-marketing-overview-2)） |
| 银行/保险营销名单下发到外呼、APP 推送，风控名单同步 | 标签与人群 | 人群 ID + 单用户命中判定 API | VeCDP 提供 `GetUserSegmentV2` 命中判定（[火山引擎](https://docs.volcengine.com/docs/7139/1310444)）；行业用例【假设/待验证】 |
| 业务人员自然语言问数、自动归因、洞察报告 | AI 层 + 指标 | ChatBI 答案、报告 | 国内厂商把"问数 → 归因 → 报告"作为 2026 年主卖点（[瓴羊](https://guide.lydaasai.com/ByDKSczr/)） |
| 资产盘点、分类分级、入表准备、DCMM 材料 | 数据地图 | 资产台账、分级报告 | 2025 年 136 家 A 股公司披露入表 37.86 亿元（[第一财经](https://www.yicai.com/news/103244802.html)）；"产品可产出合规材料"的需求【假设/待验证】 |
| 外部 AI Agent（Dify、Coze、Claude 等）调用企业口径 | AI 层（MCP） | MCP 工具 | Snowflake、DataHub、dbt 均已提供 MCP（[Snowflake](https://docs.snowflake.com/release-notes/2025/other/2025-10-02-mcp-server)；[DataHub](https://docs.datahub.com/docs/features/feature-guides/mcp)） |

---

## 三、产品定位与差异化：卖"一次定义、多处可信交付"，不卖"中台"

**一句话定位：** 面向中大型企业的 AI 原生数据服务平台。指标和标签在这里一次定义，就能以 API、数据集 ID、人群 ID、自然语言问答和 MCP 工具的形式，被业务系统和 AI Agent 稳定、可审计地消费。

这个定位有意避开"数据中台"叙事。从业者对数据中台失败的共识是：中台被当成技术工程或 IT 项目来做，脱离了业务战略和组织（[知乎 马晓东](https://zhuanlan.zhihu.com/p/368577392)），还被迫让业务系统围绕中台改造。信通院也指出，为大型客户定制虽然客单价高，但研发成本高，难以靠标准化形成规模（[信通院](https://www.caict.ac.cn/kxyj/qwfb/ztbg/202408/P020240815374016912879.pdf)）。

差异化落在五个点，每一点都对应调研中发现的行业空白或坑。

**第一，统一语义底座。** 指标、标签、目录共用一套元模型和一张血缘图。AI 问数、指标 API 和人群圈选引用的是同一份口径。证据是"语义层比换模型更重要"（[arXiv 2604.25149](https://arxiv.org/abs/2604.25149)），以及 Gartner 2026 BI 成熟度曲线把"semantics at the core"列为三大趋势之一（[Gartner](https://www.gartner.com/en/documents/8089065)）。

**第二，快照数据集 ID 做成一等对象。** 一个已发布的查询定义加上冻结的版本和物化快照，下游系统可以用 `dataset_id + version + snapshot` 稳定取数。调研没有找到任何公开产品把"快照数据集 ID"作为一等对象对外提供，这可能是机会，也可能说明需求不强。**【假设/待验证】**

**第三，权限穿透到 AI 和 API。** 生成的查询以调用者身份执行，行列权限和脱敏同样作用于问数结果和 API 结果。这是对 Snowflake 语义视图权限语义文档前后冲突（[Snowflake](https://docs.snowflake.com/en/user-guide/views-semantic/best-practices-dev)）和 DataWorks API 通道绕过查询管控（[DataWorks](https://help.aliyun.com/zh/dataworks/user-guide/use-the-data-query-and-analysis-control-feature)）这两个问题的直接回应。

**第四，交付可验证的准确率。** 产品内置客户专属评测集，不用公开榜单分数做宣传。原因是公开基准有 52.8%–62.8% 的标注错误（[arXiv 2601.08778](https://arxiv.org/abs/2601.08778)）。

**第五，同一产品支持三种部署形态。** SaaS、BYOC/云托管、私有化用同一套代码交付，与国内云厂商做生态，借助云市场和渠道。参照的是 Aloudata 与瓴羊的合作模式。

---

## 四、整体产品架构：语义层居中，地图托底，AI 在上

整体分为六层，统一的租户、权限与审计贯穿所有层：

```
┌───────────────────────── 消费层 ─────────────────────────┐
│  Web 工作台 │ ChatBI/Agent │ 指标&数据集 API │ 人群 API/连接器 │ MCP Server │ JDBC/SQL │
├───────────────────────── AI 层 ──────────────────────────┤
│  意图路由 → 权限过滤的元数据 RAG → 生成 MQL/标签 DSL（SQL 兜底）→ 校验/成本预估 → 解释&确认 → 反馈沉淀  │
├────────────────── 服务层（API 网关 + 作业）──────────────────┤
│  鉴权/配额/计量 │ 异步作业 & 长轮询 │ 快照数据集服务 │ 人群版本 & 增量 │ 在线判定 KV │ 导出/推送审批  │
├─────────────────────── 语义层 ─────────────────────────────┤
│  指标元模型（原子/派生/复合，OSI 对齐）│ 标签元模型 & 圈选 DSL │ 编译器（join 安全/可加性）│ 物化策略  │
├─────────────────────── 计算层 ─────────────────────────────┤
│  即席查询：OLAP 加速引擎（StarRocks/Doris）+ 联邦长尾 │ Bitmap/BSI 圈选 │ 资源组/排队/成本护栏    │
├──────────────────── 元数据 & 数据地图 ─────────────────────────┤
│  实体-切面元模型 │ 采集（Push+Pull）│ 字段级血缘（运行时+静态）│ 分类分级 │ 热度/质量/冷表 │ 元数据 MCP │
└─────────── 数据面：客户湖仓（Iceberg/Paimon/Hive）、数仓、业务库；部署于 SaaS / BYOC / 私有化 ───────────┘
```

模块之间有五条关键数据流。

1. **查询日志 → 数据地图。** 即席查询、指标 API、问数生成的每一条 SQL 都回流到数据地图，算出热度和字段级血缘。这样能补上 DataWorks"临时查询往往不进血缘、T+1 更新"的短板（[阿里云社区](https://developer.aliyun.com/ask/500630)）。
2. **数据地图 → 语义层。** 表、字段、敏感等级和 Owner 为指标和标签的定义提供候选与约束。
3. **语义层 → 计算层。** 编译器把指标 DSL 和标签 DSL 编译为 SQL 或位图运算，交给 OLAP 引擎执行，并命中物化结果。
4. **语义层 → AI 层。** 认证过的指标、标签和术语，是 AI 问数与 AI 圈人的首选上下文。
5. **服务层 → 数据地图。** API 调用方、人群下游渠道也作为血缘节点登记。口径变更时，系统能沿血缘找到受影响的调用方并通知它们。

最后一条是参照 DataWorks 影响分析与邮件通知做的延伸（[DataWorks](https://help.aliyun.com/zh/dataworks/user-guide/view-lineages)）。**【假设/待验证：把 API 调用方纳入血缘的做法本次没有找到公开先例】**

---

## 五、各模块功能设计

### 5.1 即席查询：默认开启治理，是语义层的执行器和兜底入口

#### 行业专家/头部产品怎么做

**引擎形态。** 即席查询引擎已经收敛为两类。

一类是托管数仓/湖仓：BigQuery、Snowflake、Databricks SQL。

另一类是开源 MPP 实时 OLAP。它们用"外部 Catalog + 块级 Data Cache + 异步物化视图"三层结构直接加速湖数据。StarRocks 官方给出的性能层级是 **Data Cache ≤ 物化视图 = 内表**，基于 Hive、Iceberg、Paimon 的物化视图可以按分区增量刷新（[StarRocks](https://docs.starrocks.io/docs/using_starrocks/async_mv/use_cases/data_lake_query_acceleration_with_materialized_views/)）。阿里云已把 StarRocks 做成托管产品，并给出"物化视图加速湖查询"的官方实践（[阿里云](https://help.aliyun.com/zh/emr/emr-serverless-starrocks/use-materialized-views-to-accelerate-data-lake-queries)）。

**成本护栏。** BigQuery 支持 dry run 预估扫描量。设置 `maximum_bytes_billed` 后，预估超限的查询**在执行前失败，且不收费**；还可以按项目或按用户设置每日配额（[BigQuery](https://docs.cloud.google.com/bigquery/docs/best-practices-costs)）。Snowflake 的做法是语句超时、排队超时，加上 Resource Monitor 在额度用尽时挂起 warehouse（[Snowflake](https://docs.snowflake.com/en/user-guide/cost-controlling-controls)）。

**并发治理。** Trino 资源组提供 `hardConcurrencyLimit`、`maxQueued`、`softMemoryLimit` 等参数，可以按用户、来源、查询类型路由查询（[Trino](https://trino.io/docs/current/admin/resource-groups.html)）。StarRocks Query Queue v2 在 4.1 起默认启用，改为按估算的逻辑 slot 排队（[StarRocks](https://docs.starrocks.io/docs/administration/management/resource_management/query_queues/)）。

**国内的查询管控。** DataWorks 的规则如下（[DataWorks](https://help.aliyun.com/zh/dataworks/user-guide/use-the-data-query-and-analysis-control-feature)）：

- 结果展示上限 10,000 行。
- 复制默认 100 行，最多 10,000 行。
- 全量下载上限按版本分档：基础版 0、标准版 20 万、专业版 200 万、企业版 500 万行。实际上限取版本、策略、数据源三者中的最小值。
- 命中风险规则的下载需要审批。
- 数据源访问身份分"登录者身份"和"指定身份"两种。

**降低 SQL 门槛。** MotherDuck 的 SQL Assistant 按次计量，SQL 报错自动修复功能 FixIt 免费（[MotherDuck](https://motherduck.com/product/pricing/)）。

#### 设计取舍

| 取舍点 | 一方 | 另一方 |
|---|---|---|
| 计费口径 | 按扫描量计费，单查询成本易预估，但成本与扫描量强相关 | 按算力时长计费，更可控，但单查询成本难以事前精确预估（[BigQuery](https://cloud.google.com/bigquery/pricing)；[ClickHouse](https://clickhouse.com/pricing)） |
| 硬上限还是告警 | 预估值是上界，在聚簇表上可能误拦，用一定的可用性换安全 | 只告警挡不住失控成本（[BigQuery](https://docs.cloud.google.com/bigquery/docs/best-practices-costs)） |
| 准入控制还是运行时控制 | Trino 资源组只作用于准入，"不会让运行中的查询失败"，用户体验稳定 | 已在跑的大查询仍可能吃满资源（[Trino](https://trino.io/docs/current/admin/resource-groups.html)） |
| 隔离方式 | 物理隔离：独立 warehouse 或计算组 | 逻辑隔离：资源组。Hologres 另有一种做法，把大 SQL 溢出到 Serverless 资源池（[Hologres](https://help.aliyun.com/zh/hologres/user-guide/product-pricing)） |

**权限与加速的冲突。** Snowflake 不允许在带行访问策略的表上建物化视图（[Snowflake](https://docs.snowflake.com/en/user-guide/security-row-intro)）。

#### 我们的方案与理由

**引擎。** 以 StarRocks 或 Doris 作为湖上加速层，Iceberg 与 Paimon 并重，Hudi 只做存量兼容。依据是两家近期版本的更新集中在 Iceberg 和 Paimon（[Doris 4.0.3](https://doris.apache.org/releases/v4.0/release-4.0.3/)；[StarRocks 4.0](https://docs.starrocks.io/releasenotes/release-4.0/)）。长尾的跨源联邦查询用 Trino 或 Spark 承接。**【假设/待验证：Trino 作为联邦查询事实标准这一点本次没有来源，需要 PoC 对比】**

**三层成本护栏默认开启。**

- 执行前：预估扫描量或成本，超出上限直接拦截，并且不计费。
- 运行中：语句超时、排队超时、单查询内存上限，用来弥补准入控制管不到运行中查询的缺口。
- 运行后：按用户、项目统计成本，设预算告警和硬上限。

这一设计组合了 BigQuery 的"执行前失败不计费"和 Snowflake 的"超时 + 监控挂起"。

**结果缓存。** 命中键由三部分组成：规范化后的 SQL、数据版本、权限上下文。这一设计参照 Snowflake 结果复用的条件：SQL 文本完全一致、底层数据未变、当前角色对相关表有权限（[Snowflake](https://docs.snowflake.com/en/user-guide/querying-persisted-results)）。

**物化视图。** 允许按业务配置陈旧容忍度，对应 BigQuery 的 `max_staleness`（[BigQuery](https://cloud.google.com/bigquery/docs/materialized-views-intro)），同时限制物化视图的数量。

**行列权限。** 统一在引擎层实现，用"策略对象 + 运行时改写"，BI 层只负责展示。数据源访问默认采用"登录者身份"，因为 DataWorks 文档说明这种方式无需额外授权，权限跟人走。

**导出管控。** 覆盖 SQL 查询、API、BI 下载、开发模块全部出口。下载行数上限直接复用 DataWorks 式的分档，作为版本付费墙。

**新手友好的卖点。** "失败查询不计费"参照 Hologres Serverless 只对执行成功的 SQL 计费（[Hologres](https://help.aliyun.com/zh/hologres/user-guide/product-pricing)）；"SQL 修复免费"参照 MotherDuck FixIt。

#### 已知坑与规避

- **LIMIT 不省钱。** 在非聚簇表上，`LIMIT` 不会减少读取量（[BigQuery](https://docs.cloud.google.com/bigquery/docs/best-practices-costs)）。规避：产品对 LIMIT 给出成本提示，并提供免费的表预览。
- **没设护栏的计算资源。** Snowflake 官方专门提供 SQL 查出未挂 Resource Monitor 的 warehouse，称它们"易受失控成本影响"。规避：新建计算组时强制绑定预算。
- **StarRocks 内存准入不预留内存。** 一个节点超过阈值，所有新查询都会被挡住。官方建议 `query_queue_mem_used_pct_limit` 设为 0.75–0.85，并且必须同时设置 `query_mem_limit`（[StarRocks](https://docs.starrocks.io/docs/administration/management/resource_management/query_queues/)）。规避：把这些写进默认参数模板。
- **物化视图失效与选择变慢。** 基表频繁更新会让物化视图频繁失效；物化视图越多，透明改写的选择越慢（[Doris](https://doris.apache.org/docs/4.x/query-acceleration/materialized-view/async-materialized-view/use-guide/)）。规避：给每张基表设物化视图配额，并做物化视图命中率看板。
- **API 通道绕过查询管控。** DataWorks 的查询管控策略不覆盖数据服务 API，后者有独立的 2,000 行上限。规避：所有出口共用一套策略引擎。
- **行级安全表的 dry run 返回 0 字节。** BigQuery 这样做是为了防侧信道（[BigQuery](https://docs.cloud.google.com/bigquery/docs/best-practices-costs)）。规避：成本预估在这类表上降级为基于元数据的估算，并告知用户。

### 5.2 统一指标平台：同一定义，三级物化，两种交付

#### 行业专家/头部产品怎么做

**国内建模范式：OneData。** 阿里 Dataphin 的定义是"**派生指标 = 原子指标 + 业务限定 + 统计周期 + 统计粒度**"。派生指标唯一归属于一个原子指标；衍生（复合）指标在派生指标基础上组合计算（[Dataphin](https://help.aliyun.com/zh/dataphin/semimanaged-v4/user-guide/new-derived-indicator)）。

Aloudata CAN 把指标分为基础、派生、复合三类，派生方式有业务限定、时间限定和衍生方法（占比、同环比、排名）（[Aloudata](https://docs.can.aloudata.com/en/user-guide/metric-definition/metrics/metric-overview.html)）。它的查询 API 可以用 `refMetric + period` 在调用时临时派生指标（[Aloudata API](https://docs.can.aloudata.com/API-%E6%97%B6%E9%97%B4%E9%99%90%E5%AE%9A%E8%AF%AD%E6%B3%95%E8%AF%B4%E6%98%8E.html)）。

**海外建模范式。** dbt 把指标分为 simple、ratio、cumulative、derived、conversion 五类，时间维度声明原生粒度，查询只能向上卷（[dbt](https://docs.getdbt.com/docs/build/metrics-overview)）。

数仓也在把语义层做成原生对象：

- Snowflake Semantic Views 由 logical tables、relationships、facts、metrics、dimensions 组成，用标准 SQL 查询于 2026-03-02 GA（[Snowflake](https://docs.snowflake.com/en/release-notes/2026/other/2026-03-02-semantic-views-standard-sql)）。
- Databricks Metric Views 于 2026-04-02 GA，但物化仍是 Preview（[Databricks](https://www.databricks.com/blog/redefining-semantics-data-layer-future-bi-and-ai)）。

**开放标准。** OSI 首版规范 v0.1 覆盖 datasets、metrics、dimensions、relationships、context 五类构件，已进入 Apache 孵化，更名为 Apache Ossie（[dbt](https://www.getdbt.com/blog/the-osi-spec-updates)；[Apache Ossie](https://ossie.apache.org/updates/)）。

**服务化的两条路线。**

一条是 DataWorks 式的"一个需求一个 API"：向导或脚本（MyBatis 动态 SQL）生成 → 配置参数 → 测试 → 提交版本 → 审批 → 发布到网关。默认最多返回 2,000 条，独享资源组每页最多 10,000 条；网关超时 30s，专享实例最长 90s（[DataWorks](https://help.aliyun.com/zh/dataworks/user-guide/create-an-api-by-using-the-code-editor)）。

另一条是语义层式的"一个通用端点"。Cube 的 `/v1/load` 接收 measures、dimensions、timeDimensions、filters；JWT 中的 security context 用于行级过滤；慢查询返回 `Continue wait`，由客户端长轮询（[Cube](https://docs.cube.dev/reference/core-data-apis/rest-api)）。

**治理。** Aloudata 在创建指标时自动判重，保证口径唯一。这一条来自搜索摘要，正文没能逐字核实，引用强度弱（[阿里云社区](https://developer.aliyun.com/article/1752346)）。

#### 设计取舍

**join 路径：定义时固定还是查询时选择。** 在 YAML 中定义 join 能固定唯一路径。关系约束允许查询时选择路径，但对角色扮演维度和路径歧义处理不佳，目前是 Beta（[Databricks](https://databricks.com/blog/beyond-semantic-model-composable-metrics-ai-agents)）。

**接口：SQL 还是结构化 JSON。** Databricks 主张以 SQL 作为共享接口，任何生成 SQL 的工具（包括 Agent）都能获得同样的度量语义。结构化 JSON 便于参数校验、权限注入和计费。Looker 的 SQL 接口则限制较多：度量必须包在 `AGGREGATE()` 里，不支持窗口函数和子查询（[Looker](https://docs.cloud.google.com/looker/docs/sql-interface?hl=en)）。

**治理流程：强审批还是分层。** 从业者指出，指标平台的代价是"流程冗长和效率问题"。建议公共、跨业务的指标集中管理，长尾需求走自助（[woshipm](https://www.woshipm.com/data-analysis/4735783.html)）。

**物化：用户配置还是系统自动。** 自动物化在 Databricks 仍是 Preview，在 Aloudata 是需要单独开通的附加模块（据搜索摘要），说明它实现难、成本高。

#### 我们的方案与理由

**元模型。** 界面沿用国内熟悉的"原子 / 派生 / 复合"术语，派生方式模板化（同环比、占比、排名、累计窗口）。内部结构与 OSI 的五类构件对齐，以便将来与 dbt、Snowflake、Databricks 导入导出。

**签名判重。** 派生指标的签名由"原子指标 + 业务限定 + 周期 + 粒度"结构化组成，创建时据此判重，比人工审核命名更可靠。

**两级治理。** "认证指标"走审批、版本管理和血缘通知，才能发布为对外 API，也才能被 AI 优先使用。"个人/草稿指标"只能在工作空间内查询。这对应专家"公共指标集中、长尾自助"的建议。

**join 安全做进 MVP。** 采用 Databricks 式的"度量携带源行身份"或 Coginiti 式的"各事实先在自身粒度聚合再合并"，从根上防止扇出（fan trap）和深坑（chasm trap）重复计数（[Coginiti](https://coginiti.co/glossary/fan-chasm-traps/)）。理由：没有 join 安全，动态 API 会在多表场景下静默返回错数，直接打破"统一口径"的承诺。**【假设/待验证：MVP 投入可行性】**

**按可加性处理指标。** sum、count、min、max 和近似去重可以命中预聚合并任意上卷；avg 和精确去重不能从部分汇总结果重算（[Cube](https://docs.cube.dev/docs/pre-aggregations/using-pre-aggregations)）。比率指标按 dbt ratio 的做法，分子分母分开聚合后再相除。

**三级物化，统一口径。** 三个级别都来自同一份指标定义，不维护两套口径：

1. 语义层动态 SQL，不做物化，适合低频查询。
2. 按查询热度物化、透明改写，适合高频查询。
3. 快照数据集，用于对外承诺 SLA。

MVP 先做"用户可见的物化策略配置"（定时刷新或实时），V2 再做自动物化。理由是头部厂商的自动物化仍处在 Preview 或付费附加阶段。

**接口顺序。** MVP 提供 JSON REST，模式参照 Cube `/v1/load`；V1 增加基于 Arrow Flight SQL 的 JDBC，供 BI 直连，参照 dbt 的做法（[dbt JDBC](https://docs.getdbt.com/docs/dbt-apis/sl-jdbc)）。

#### 已知坑与规避

**不可加指标被二次聚合、半可加指标处理不全。** Databricks 也把 window 和半可加度量的进一步支持列为未来工作（[Databricks](https://databricks.com/blog/beyond-semantic-model-composable-metrics-ai-agents)）。规避：编译器按可加性做强校验；余额、库存这类指标必须声明 `non_additive_dimension`，参照 dbt。

**预聚合覆盖不全。** 在 rollup-only 模式下，预聚合覆盖不全的查询会直接报错。分区过多会导致构建排队，索引数量还会成倍放大（[Cube](https://docs.cube.dev/docs/pre-aggregations/using-pre-aggregations)）。规避：未命中时回源，不报错；默认采用较少、较大的分区。

**DataWorks 数据服务的三个细节坑。** 开启分页后 SQL 里的 limit 失效；无请求参数的 API 必须分页；私有 API 不能授权给他人。规避：把这些规则内置到发布校验里。

**治理流程过重或没有 owner。** 从业者列出的坑是：每个临时指标都强制走完整流程、把标准化当作一次性工程、指望平台本身解决口径争议而没有明确的 owner（[woshipm](https://www.woshipm.com/data-analysis/4735783.html)）。规避：每个认证指标必须有 owner；草稿指标免审批。

### 5.3 标签与人群：用一套 DSL、带版本的人群和在线开关把成本与收费点挂钩

#### 行业专家/头部产品怎么做

**标签类型。** 火山 VeCDP 支持三类标签：

- 基于明细或行为的规则标签：聚合（计数、去重、求和、均值、最值）加阈值。
- 日期类标签，如"距今天数"（[BytePlus](https://docs.byteplus.com/docs/cdp/Rule_Tags)）。
- 用大模型算子从评论、社媒中提取的智能标签（[BytePlus](https://docs.byteplus.com/docs/dataagent/Overview_of_Unstructured_Data_Labeling)）。

**人群对象与接口。** VeCDP 的人群有三种来源（`segType`）：条件圈选、上传、SQL 导出。运行结果用 `taskResults` 和 `lastSuccessTaskResults` 区分本次运行和最近一次成功，任务类型分 FileTask 和 BitmapTask。OpenAPI 涵盖：

- 人群预估：`PreviewAsset`
- 单用户命中判定：`GetUserSegmentV2`
- 按依赖批量重跑：`batchRefreshSegs`
- 在线服务开关：`segmentOnlineServiceEnable`

鉴权采用 HMAC-SHA256 签名（[火山引擎](https://docs.volcengine.com/docs/7139/1310444)）。

**实时标签与在线取值。** 神策的实时标签有配额查询接口（remain/use），说明它按配额售卖。在线取值接口是 `express-attribute-online/get` 和 `batch-get`，鉴权需带 `api-key`、`X-Organization-Id`、`sensorsdata-project` 三个头（[神策](https://manual.sensorsdata.cn/sf/docs/openapi_realtime_tag_integration)）。

**推送广告平台。** 阿里 Quick Audience 推送到巨量引擎等平台时，ID 需要用户自行 AES 加密，平台不提供加密；推送到 Kafka 时单次少于 1,000 万个 ID（[阿里云](https://help.aliyun.com/zh/document_detail/420382.html)）。

**圈选计算的工程共识。**

- 只有可枚举、值数量有限的标签适合转成 Bitmap（[CSDN](https://blog.csdn.net/xingyuelhb/article/details/141361713)）。
- B 站：离散标签用 Bitmap，连续值用 BSI。人群画像耗时从约 2 小时降到分钟级（[知乎 B 站](https://zhuanlan.zhihu.com/p/25160914727)）。
- 网易云信：降级链路为 Bitmap → ClickHouse 宽表 SQL → Hive 兜底（[网易云信](https://mctalk.yunxin.163.com/details/81)）。
- 斗鱼：改用连续稠密 ID 后，Bitmap 生成提速约 70%；用 Flink 实时写入 Doris 后，标签时效从 T+1 缩短到分钟级（[SelectDB](https://selectdb.com/blog/214)）。

**在线判定的性能参照。**

- Feast：Redis online store 的目标是 2ms 以内，单行取 250 个特征 p99 约 3.9ms（[Feast](https://docs.feast.dev/how-to-guides/online-server-performance-tuning)）。
- Adobe：一次压测中，10 万 QPS 持续 35 分钟，p95 小于 70ms（单次压测，不是 SLA）（[Adobe](https://business.adobe.com/blog/inside-the-architecture-of-adobe-real-time-cdp)）。

**标签生命周期。** 易观方舟把标签分为下线、生效、失效、删除四种状态，用分级处理避免直接删除的风险（[易观](https://arkdocs.analysys.cn/features/user/user-profile/taglifecycle)）。Quick Audience 用"热度"和覆盖率历史管理标签膨胀（[阿里云](https://www.alibabacloud.com/help/zh/quick-audience/latest/manage-tags)）。

#### 设计取舍

**打包式 CDP 还是数仓原生。** 双方论据都带厂商立场：

- 打包式阵营：Blueshift 称"数仓 + 反向 ETL"通常增加 15–60 分钟以上延迟（[Blueshift](https://blueshift.com/blog/the-warehouse-first-vs-purpose-built-cdp-a-technical-deep-dive/)）；Rokt 称从日更改为 5 分钟同步，成本至少增加 50 倍（[Rokt](https://www.rokt.com/blog/the-hidden-cost-of-warehouse-native)）。
- 数仓原生阵营：Hightouch 称打包式 CDP 把数仓成本藏在了报价里（[Hightouch](https://hightouch.com/blog/common-composable-objections)）。
- 折中方案：Tealium 主张"数仓预计算人群归属 + 薄实时层"（[Tealium](https://tealium.com/resource/ebook/composable-or-hybrid-cdp/)）。

**身份解析：确定性还是概率匹配。** 概率匹配的主要风险是"过度拼接"（[Tealium](https://tealium.com/blog/data-strategy/how-the-new-merkury-integration-resolves-the-identity-resolution-debate/)）。mParticle 认为概率匹配适合付费广告，但会伤害客服、会员等场景（[mParticle](https://mparticle.com/blog/identity-resolution-trap)）。Hightouch 批评传统 CDP"没有 unmerge 按钮"（[Hightouch](https://hightouch.com/blog/identity-resolution-why-cdps-fall-short)）。

**圈选：Bitmap 预计算还是宽表 SQL。** Bitmap 快，但存储和预计算成本高，而且只覆盖可枚举标签；宽表 SQL 灵活，但慢、贵。

#### 我们的方案与理由

**标签按计算方式四分：**

1. 规则/统计标签
2. SQL 自定义标签
3. 模型/大模型标签
4. 实时标签：流计算，单独设配额售卖，参照神策。

同时按来源再分一维：导入标签和计算标签。

**一套 JSON DSL。** 人群规则用 JSON AST 表达，UI、API、AI 圈人三者共用。圈选请求进入任务队列并受并发控制。这是吸取 B 站早期"即时提交、无并发管控"的教训，后来它不得不重新定义 DSL（[知乎 B 站](https://zhuanlan.zhihu.com/p/684018161)）。

**规则编译器自动选执行路径。** 按条件类型在 Bitmap、BSI、宽表 SQL 之间选择，人群预估接口与正式计算共用同一个编译器，避免预估与实际数量偏差过大。**【假设/待验证：VeCDP 等产品的预估精度（精确值还是 HLL）本次没有找到说明】**

**ID 字典服务为 MVP 必备。** 把字符串 ID、设备 ID 编码成稠密的 uint32/uint64，并按 ID 范围给 Bitmap 分片。这是斗鱼的稠密 ID 经验加百度的按 uid 范围分片经验（[CSDN 百度](https://blog.csdn.net/SunnyYoona/article/details/130024514)）。

**人群版本与增量。** 每次运行生成不可变的 `segment_version`。分页拉取、导出、广告推送都绑定版本号，增量通过 `bitmap(v_n) ANDNOT bitmap(v_{n-1})` 计算。这一机制是对 VeCDP `taskResults/lastSuccessTaskResults` 轻量快照的强化。

**在线服务按人群开关。** 只有打开在线服务的人群才同步到 KV，供命中判定使用，参照 VeCDP。这样能把最贵的资源（流计算、在线 KV）直接对应到收费点。

**部署架构采用混合模式。** 默认在客户的 OLAP 或数仓上圈选，只回写结果（数仓原生）；需要实时触达的场景叠加薄实时层（Flink + Kafka，按用户 ID 分区，参照[腾讯云](https://cloud.tencent.com.cn/developer/news/896312)的做法）。

**OneID 策略。** 默认只做确定性合并，每次合并留痕，支持 unmerge 和重放。概率匹配只在广告类导出中可选开启，并标注置信度。

#### 已知坑与规避

| 坑 | 来源 | 规避 |
|---|---|---|
| 稀疏 ID 让 Bitmap 变慢 | SelectDB 斗鱼 | 必须经过字典服务编码 |
| 单个 Bitmap 过大 | 百度 Doris 实践 | 按 ID 范围分片 |
| 圈选没有并发控制 | B 站 | 任务队列，按租户配额 |
| 标签膨胀；使用统计口径不全（受众自动更新不计入筛选次数） | [阿里云 QA](https://www.alibabacloud.com/help/zh/quick-audience/latest/manage-tags) | 热度统计计入所有引用路径（人群更新、API 调用），按热度和覆盖率给出下线建议 |
| "标签不存在"成功但不返回值，"用户不存在"报错，调用方容易误判 | [神策](https://manual.sensorsdata.cn/sf/docs/openapi_realtime_tag_integration) | 统一错误码，并显式返回 `found=false` 与 `evaluated_at` |
| 推送广告平台时 ID 未加密或超出上限 | [阿里云 QA](https://help.aliyun.com/zh/document_detail/420382.html) | 导出时选择 MD5/SHA256/AES 格式，连接器内置各渠道上限 |
| 把去标识化当作匿名化 | [secrss](https://www.secrss.com/articles/88176) | 见第八章：哈希 ID 仍按个人信息管理 |

### 5.4 数据地图：不单独收费，嵌入工作流，以运行时血缘为主

#### 行业专家/头部产品怎么做

**国内基准功能集。** DataWorks 数据地图包括全局检索、元数据详情、数据预览、数据血缘和数据类目，代码搜索与血缘分析仅标准版及以上提供（[DataWorks](https://help.aliyun.com/zh/dataworks/user-guide/overview-datamap)）。影响分析可以导出下游表列表或发邮件通知（[DataWorks](https://help.aliyun.com/zh/dataworks/user-guide/view-lineages)）。火山 DataLeap 提供"数据专辑"和分区级血缘（[BytePlus](https://docs.byteplus.com/zh-CN/docs/dataleap/data-catalog-overview)）。

**元数据采集：推拉结合。** DataHub 同时支持 Pull（Python 采集框架定时爬取）和 Push（Airflow、Spark 等主动发出 Metadata Change Proposal）。官方称 Push 适合低延迟集成（[DataHub](https://docs.datahub.com/docs/architecture/metadata-ingestion)）。

**SQL 解析血缘。** DataHub 基于 sqlglot 增强，称 **97%–99%** 的查询能产出血缘，但这是覆盖率，不是正确率。字段级血缘覆盖 SELECT、CTAS、INSERT、UPDATE、VIEW；DELETE 和 MERGE 只到表级。每条血缘带 0–1 的 `confidence_score`（[DataHub](https://docs.datahub.com/docs/lineage/sql_parsing)）。

**引擎原生血缘与权限。** Unity Catalog 由引擎原生采集血缘，UDF 只到表级。血缘图复用目录权限：用户对表没有权限时不能探索它的血缘，跨工作区的对象会显示节点但遮蔽细节（[Databricks](https://docs.databricks.com/aws/en/data-governance/unity-catalog/data-lineage)）。

**MCP 已成标配。** DataHub 的 MCP 默认只读，写入要显式开启（`TOOLS_IS_MUTATION_ENABLED=true`），并沿用已有访问策略（[DataHub MCP](https://docs.datahub.com/docs/features/feature-guides/mcp)）。Gartner 2026 把元数据定位为"AI Agent 的可信上下文层"，并警示"元数据锁定"，强调 Iceberg REST、OpenLineage、OSI 等开放标准（经 [Atlan](https://atlan.com/gartner-magic-quadrant-metadata-management-solutions-2026.md) 转引）。

**中国的政策需求。** 2025 年度共有 136 家 A 股公司披露数据资源入表，金额 37.86 亿元，同比增长 74.95%（[第一财经](https://www.yicai.com/news/103244802.html)）。"数据要素×"三年行动计划的收官年是 2026 年（[网信办](https://www.cac.gov.cn/2024-01/05/c_1706119078060945.htm)；[新华网](https://www.news.cn/tech/20260625/e6cdca4a3bc440048bde14ba10c7611a/c.html)）。

#### 设计取舍

**静态解析还是运行时血缘。** 静态解析能覆盖尚未运行的模型；运行时事件反映真实执行，但只覆盖已完成的作业。AWS Glue 从执行计划推导血缘，遇到部分 UDF 只能得到部分血缘（[AWS](https://docs.aws.amazon.com/glue/latest/dg/catalog-lineage-column.html)）。

**敏感标签传播的默认值。** Microsoft Fabric 默认沿血缘向下游继承（[Microsoft Learn](https://learn.microsoft.com/en-gb/training/modules/fabric-govern-analytics-data/2-classify-protect)）；Atlan 默认关闭，按标签单独开启（[Atlan](https://atlan.com/know/ai-agent/data-for-ai/data-classification-and-tag-management-for-ai/)）。默认传播的合规覆盖更全，代价是误报沿血缘放大。**【假设/待验证：误报放大本次没有实证】**

**可见性与安全。** 按权限裁剪血缘会让影响分析"看不全"。

**独立售卖还是内置。** 独立目录年费常在 5 万到 20 万美元以上，但正被云平台的内置目录挤压（[CostBench](https://www.costbench.com/compare/alation-vs-collibra/)）。

#### 我们的方案与理由

**不独立售卖。** 数据地图作为即席查询、指标、标签的公共底座，按版本分级解锁（例如血缘图、影响通知、合规视图）。理由是独立目录已被吞并或捆绑，而 DataWorks 用血缘作为版本门槛的做法证明了它带动升级的价值。

**血缘以运行时为主、静态解析为补。** 本产品自己拥有查询引擎、编译器和 API 网关，能拿到"完整 SQL + 执行计划 + 查询日志"。因此以引擎侧运行时血缘为主，静态解析覆盖尚未运行的任务和视图，每条边标注来源和置信度（参照 DataHub 的 `confidence_score`）。血缘一路延伸到指标、标签、人群、API 调用方和下游渠道。**【假设/待验证：运行时为主的准确率优势本次没有定量对比】**

**采集以 DDL 事件 Push 为主，定时 Pull 兜底。** 原因是字段血缘依赖 schema 的新鲜度。

**分级配置敏感标签传播。** 高敏等级默认沿血缘传播，但需要人工确认；低敏等级不传播。

**AI 只出草稿。** AI 生成描述和术语推荐，由 owner 认证后才生效。PII 识别用专门的规则加模型，不复用生成描述的模型，依据是 Databricks 官方的明确建议（[Databricks](https://docs.databricks.com/aws/en/comments/ai-comments)）。

**中国合规视图。** 提供分类分级报告、资产台账（入表准备）、DCMM 证据材料导出。**【假设/待验证：客户愿为此付费、以及报告格式要求，需要访谈确认】**

**冷表与成本治理作为最易量化的 ROI。** 判定冷表的阈值（例如 N 天无访问且无下游）没有行业标准公式，由客户配置。**【假设/待验证】**

**对外接口。** 提供元数据 OpenAPI 和元数据 MCP，并兼容 OpenLineage 事件的接收与 Iceberg REST Catalog。湖仓运行时 Catalog 不自研，兼容 Gravitino 或 Polaris 即可。两者分别于 2025-06 和 2026-02 成为 Apache 顶级项目（[Gravitino](https://gravitino.apache.org/blog/gravitino-top-level-project)；[Polaris](https://polaris.apache.org/blog/2026/02/19/apache-polaris-graduates-to-top-level-project/)）。

#### 已知坑与规避

**目录变成"空城"（ghost town）。** 没有描述和元数据就没人来看（[TDS](https://towardsdatascience.com/top-2-reasons-why-data-catalogs-fail-615edacec1c0/)）；项目不是一下子失败，而是逐渐停滞（[Dataedo](https://dataedo.com/blog/why-data-catalog-projects-fail)）；目录如果被当作治理的"执法部门"，会引发用户反感（[Dataversity](https://www.dataversity.net/articles/data-catalogs-havent-failed-you-just-implemented-them-like-its-2019/)）。规避：

- 地图能力以悬浮卡和侧栏的形式嵌入查询编辑器、指标详情和标签详情，不让用户另开门户。
- 冷启动阶段由 AI 补全描述。
- 不做强制填写的考核。

**SQL 解析的盲区。** schema 过期会导致字段血缘出错。以下情况不支持：动态 SQL（如 `identifier()`）、多语句脚本、多表 INSERT。WHERE、JOIN 中的列不产生血缘（[DataHub](https://docs.datahub.com/docs/lineage/sql_parsing)）。存储过程被称为血缘的"最后堡垒"（[阿里云社区](https://developer.aliyun.com/article/1728040)）。规避：

- 在 UI 上标注置信度和"不完整"。
- 对存储过程提供人工补录入口。
- 另加一层"过滤依赖"血缘（超出 DataHub 的覆盖范围），用于影响分析。**【假设/待验证：实现难度】**

**临时查询不进血缘、T+1 延迟。** 规避：即席查询日志实时回流到数据地图。

### 5.5 AI 能力：语义层优先、受控兜底、权限穿透、可评测

#### 行业专家/头部产品怎么做

**技术水平：学术榜单与企业场景差距很大。**

| 基准 | 成绩 | 来源 |
|---|---|---|
| BIRD | 2026-10 最高 **83.40%** EX；人类 92.96% | [BIRD](https://bird-bench.github.io/) |
| Spider 2.0-Lite（企业级工作流） | 最高 76.23，由腾讯"天穹 Data Agent + GLM 5.2"取得 | [Spider 2.0](https://spider2-sql.github.io/) |
| BIRD-Interact（多轮交互） | GPT-5 只完成 8.67%（按协议对话）和 17.00%（自主规划） | [arXiv 2510.05318](https://arxiv.org/abs/2510.05318v2) |

榜单本身也不可靠：专家审核发现，BIRD Mini-Dev 的标注错误率为 52.8%，Spider 2.0-Snow 为 62.8%（[arXiv 2601.08778](https://arxiv.org/abs/2601.08778)）。

**语义层的作用。** 独立实验中，语义层带来 **+17 到 +23pp** 的提升，三个模型之间没有显著差异（[arXiv 2604.25149](https://arxiv.org/abs/2604.25149)）。dbt 自测中，语义层在问题超出范围时直接报错，不会返回"看似合理但错误"的数字。但需要多跳实体关联的问题，语义层得 0%。dbt 建议的路由顺序是：先判断语义层能否回答 → 再看小改模型能否补上 → 最后才回落到 Text-to-SQL（[dbt](https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026)）。

**Databricks Genie 的三个机制**（[Genie](https://docs.databricks.com/aws/en/genie/concepts)；[Genie benchmarks](https://docs.databricks.com/aws/en/genie/benchmarks)）：

- Knowledge store：在 Agent 级别配置描述、同义词、join、SQL 表达式，不修改中心元数据。
- Trusted：回答精确复用了参数化示例 SQL 时，标记为 "Trusted"。
- Benchmarks：作者为题目提供标准 SQL，按结果集比对打分，每个问题准备 2–4 种问法。

**Snowflake Cortex Analyst 的两个注意点。** 生成的 SQL 遵守既有 RBAC。但自动建议的 verified queries 来自创建者能看到的查询历史，可能越权暴露数据（[Snowflake](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-analyst?lang=ja)）。

**国内厂商。** 数势 SwiftAgent、Aloudata Agent 走 NL2MQL2SQL 路线，宣称准确率 95% 到"100%"，均为厂商自述。其中"100%"只指 MQL→SQL 的编译环节（[Aloudata](https://developer.aliyun.com/article/1691340)）。

**AI 圈人。** BytePlus DataAgent 的智能圈选支持用业务语言描述人群，例如"近 90 天交易 >15 次、资产 >20 万的 25–45 岁个人投资者"（[BytePlus](https://docs.byteplus.com/docs/dataagent/Overview_of_Smart_Segementation)）。

**AI 治理。** Unity Catalog 用 Agentic 分类功能识别 PII，后续更新使扫描成本最多降低 75%（[Databricks](https://www.databricks.com/blog/find-sensitive-data-scale-data-classification-unity-catalog)）。

**Agent 编排趋势：做减法。** Vercel 删掉约 80% 的工具；OpenAI 内部 data agent 收窄范围、增加固定步骤。这两条均经 [Bytebase](https://www.bytebase.com/blog/enterprise-text-to-sql/) 二手汇总。

#### 设计取舍

**语义层做多重。** 重建模派（dbt 补建模型、Aloudata 认为重建模反而最省钱）与轻量派（4KB markdown 就有效）存在分歧。

**Agent 的开放度。** 通用 Agent 在 BIRD-Interact 上的成绩反而高于按协议对话（17.00% 对 8.67%），但两者的绝对值都很低。

**语义层的权限按谁的身份执行。** owner's rights 体验好；调用者身份执行更安全。Snowflake 文档两种说法都有（[Snowflake](https://docs.snowflake.com/en/user-guide/views-semantic/best-practices-dev)）。

**AI 是否单独计费。** 53% 的软件公司把 AI 并入核心产品；单独售卖时溢价通常只有平均售价的 20–25%（[Tremont 2025](https://cdn.prod.website-files.com/66f3d5c51c51d8e744b8d529/682e259fa19323cc4ecda6be_60d3fca97de926e1eff89042d5a068a2_2025%20State%20of%20Monetization%20Report_Tremont_2025.pdf)）。另一方面，LLM 成本随用量线性增长。

**推理强度。** 在语义层场景下，xhigh 推理每次查询要 20 秒以上，high 约 8 秒，准确率没有差别（[dbt](https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026)）。

#### 我们的方案与理由

**ChatBI / Text2SQL / 语义层采用七步流水线：**

1. 意图路由：分为指标问数、标签圈人、目录问答、即席 SQL 四类。
2. 权限过滤的元数据 RAG：检索前先按用户权限过滤元数据，用户看不到的表和指标不进入上下文。
3. 生成：优先生成 MQL 或标签 DSL；生成不了才回落到受控的 Text-to-SQL，限定在可见表内，带 join 白名单，只读。
4. 校验：静态检查、EXPLAIN、成本预估与上限。
5. 执行：以调用者身份执行，行列权限和脱敏同样生效。
6. 解释：执行前展示口径解释和可编辑的 DSL/SQL。
7. 反馈：用户确认的问答沉淀为 verified 示例和评测题。

结果按"认证口径 / 示例复用 / 探索生成"三档标识，借鉴 Genie 的 Trusted 机制。默认使用低推理强度，SQL 生成可以交给私有化的小模型。可选的开源权重有 OmniSQL 系列：7B 在 Spider test 上 87.9%，但只支持 SQLite 方言（[OmniSQL](https://arxiv.org/html/2503.02240v2)）。**【假设/待验证：小模型在客户方言上的效果需要 PoC】**

**Agent 与 MCP。** 把指标、标签、目录封装成一个 MCP Server，提供 `search_metadata`、`query_metric`、`estimate_segment`、`create_segment(dsl)`、`explain_lineage` 等工具，既服务自家 Agent，也接入客户的 Agent。参照 DataHub 和 Snowflake，MCP 默认只读，受 RBAC 和 OAuth 约束；建标签、建人群、改描述等写操作默认关闭，开启后也必须经过审批流。Agent 采用"少工具、多固定步骤"的受控编排。首批场景 Agent 为异常归因和周报生成。**【假设/待验证：哪些场景 Agent 客户愿意付费】**

**AI 圈人。** 自然语言只输出标签 DSL 规则树，交给标签引擎执行，不直接生成 SQL。"高价值流失风险"这类模糊词映射到已有标签或模型分，映射不到就发起澄清，并附实时人数预估供人确认。

**AI 治理。** 优先级排序为：自动描述和术语推荐（低风险、高价值）> 血缘问答 > PII 分类（专门模型加人工复核）。全量扫描做增量化和采样，以控制成本。

**模型网关。** 支持 DeepSeek、Qwen、GLM 等国产模型可替换。依据是国产模型已用于企业级 Text-to-SQL：腾讯用 GLM 5.2 登顶 Spider 2.0-Lite，Quick BI 基于通义千问微调（[阿里云](https://developer.aliyun.com/article/1707391)）。

#### 已知坑与规避

**"执行准确 ≠ 语义准确"。** SQL 能跑通，但漏掉了退款或未确认订单。这一条来自 [woshipm](https://www.woshipm.com/ai/6349595.html)，原文未能打开核实。规避：以语义层为主路径，Text-to-SQL 结果一律标为"探索生成"。

**用公开榜单做宣传。** 规避：交付客户专属评测集。

**Agent 跑在权限过大的服务账号下**（[Educative](https://www.educative.io/courses/forward-deployed-engineer/bigquery-and-text-to-sql)）。规避：以调用者身份执行，服务账号只用于元数据读取。

**verified queries 越权。** 规避：示例 SQL 沉淀时做字面量脱敏，并按可见范围授权。

**AI 生成的描述空泛甚至错误。** 规避：AI 只出草稿，owner 认证后才进入 AI 上下文，参照 Atlan 的"certified context"。

**线上没有参考答案，准确率下降无从发现。** 规避：线上采用无标准答案的评估方法（参考 STEF，[arXiv 2604.28049](https://arxiv.org/pdf/2604.28049)），另加用户修改率监控。

---

## 六、关键对象与 API 设计：动态查询与快照交付共用一份定义

### 对象模型

| 对象 | ID 形态 | 不可变性 | 关键属性 | 行业参照 |
|---|---|---|---|---|
| 指标 Metric | `met_xxx` + `version` | 已发布版本不可变；用别名 `prod`/`latest` 指向某个版本 | 类型（原子/派生/复合）、签名、owner、认证状态、可加性、血缘 | Dataphin、dbt、OSI |
| 数据集 Dataset | `ds_xxx` + `version` + `snapshot` | 定义版本冻结；快照按分区（如 `dt`）生成 | 绑定的指标、维度、过滤、刷新策略、SLA 档 | DataWorks 用 `dt` 作为请求参数（[DataWorks](https://help.aliyun.com/zh/dataworks/user-guide/consumption-data)）；"快照 ID 为一等对象"【假设/待验证】 |
| 标签 Tag | `tag_xxx` + `version` | 定义版本化；状态为下线/生效/失效/删除 | 类型、计算方式、敏感等级、热度、覆盖率 | VeCDP、易观 |
| 人群 Segment | `seg_xxx` + `segment_version` | 每次运行生成不可变版本 | 来源（条件/上传/SQL）、DSL、调度、count、在线开关、ID 类型、用途与合法性基础 | VeCDP `getSegment` |
| 查询作业 Job | `job_xxx` | — | 状态、预估成本、结果位置、过期时间 | Cube 的 Continue wait |
| 应用凭证 App | `app_xxx` | 可轮换 | 调用方、授权范围（API/人群/数据集）、配额 | 规避 DataWorks 共享 App 的坑 |

### 动态查询 API 与快照数据集的分工

| 维度 | 动态查询 API | 快照数据集 / 人群 ID |
|---|---|---|
| 适用 | 分析、探索、AI 问数、嵌入式看板 | 下游系统对接、对外承诺 SLA、广告/营销推送、监管报送 |
| 口径 | 调用时按指标定义编译，允许在原子指标上临时派生（参照 Aloudata `refMetric + period`），需要配额控制 | 发布时冻结定义版本，结果物化为快照 |
| 成本 | 按调用和算力计量，成本难预测 | 物化一次、读取多次，成本可预测，适合低单价、高并发档 |
| 一致性 | 数据随源变化；返回 `data_as_of` | 同一 `snapshot` 多次读取结果相同，分页稳定 |
| 延迟承诺 | 只声明超时上限（参照 DataWorks 30s/90s 分档），超时转异步 | 可承诺低延迟和可用性 |

### 端点草案

| 方法与路径 | 用途 | 参照 |
|---|---|---|
| `POST /v1/metrics:query` | 动态查询，body 含 metrics[]、dimensions[]、time{grain, range 或快捷周期}、filters[]、order、limit、cursor | Cube `/v1/load` |
| `GET /v1/metrics/{id}?version=` | 指标元数据与口径说明 | dbt GraphQL |
| `POST /v1/datasets` / `POST /v1/datasets/{id}:publish` | 定义与发布数据集，生成 version | DataWorks 发布流 |
| `GET /v1/datasets/{id}/versions/{v}/snapshots/{s}/rows?cursor=` | 稳定拉取快照，游标分页 | DataWorks 分页 |
| `POST /v1/segments:estimate` | 人群预估，同步返回，可以是近似值 | VeCDP `PreviewAsset` |
| `POST /v1/segments` / `POST /v1/segments/{id}:refresh` | 用 DSL 创建人群、触发重算 | VeCDP `RefreshSeg` |
| `GET /v1/segments/{id}/versions/{v}/members?cursor=` | 绑定版本拉取成员 | 【假设/待验证】 |
| `GET /v1/segments/{id}/diff?from=&to=` | 版本间新增和移除 | 【假设/待验证】 |
| `POST /v1/segments/{id}/exports` | 异步导出文件，返回签名 URL，可选 MD5/SHA256/AES 格式 | VeCDP FileTask；QA 的 AES 要求 |
| `POST /v1/membership:check` | 批量单用户命中判定，返回 found、segment_version、evaluated_at | VeCDP `GetUserSegmentV2`；神策 batch-get |
| `GET /v1/jobs/{id}` | 查询异步作业状态 | Cube Continue wait |
| Webhook：`segment.version_created`、`export.completed`、`metric.version_changed` | 推送通知 | 【假设/待验证】 |

### 鉴权、配额、计量与版本

**鉴权支持两种方式。**

- **AppKey/AppSecret HMAC 签名**：给服务端集成用，参照 VeCDP 的 HMAC-SHA256。
- **Bearer API Key / JWT**：JWT 可以携带租户和行级上下文，适合嵌入式与多租户，参照 Cube 的 security context。

不提供明文 AppCode。DataWorks 的 AppCode 是明文传输，官方要求必须走 HTTPS（[DataWorks](https://help.aliyun.com/zh/dataworks/user-guide/call-an-api)）。

DataWorks 有一个已知的坑：发布 API 时自动创建与工作空间同名的 App，成员共享同一组凭证，无法区分调用人，凭证一旦泄露会影响整个工作空间（[DataWorks](https://help.aliyun.com/en/dataworks/user-guide/call-an-api)）。因此我们按"调用方应用"签发独立凭证，每个凭证绑定授权范围（哪些 API、人群、数据集）。

**配额按"应用 × API"两级设置**，包括 QPS 和日调用量，并与套餐额度挂钩。参照 Cube 按套餐设每日计算请求上限（Free 1,000/日，Starter 10K/50K）（[Cube](https://cube.dev/pricing)）。

**计量方式**：每个执行了查询的成功请求至少计 1 次，元数据请求不计。参照 dbt 的 queried metrics（[dbt](https://docs.getdbt.com/docs/platform/billing/how-pricing-works)）。

**版本策略**：不可变版本加别名。口径变更必须生成新版本；旧版本保留一个弃用窗口，期间通过血缘找到订阅方并通知。**【假设/待验证：弃用窗口时长】**

---

## 七、技术架构要点

### 引擎选型：OLAP 加速层加联邦长尾

即席查询和指标执行以 StarRocks 或 Doris 为主引擎。理由有三条，都有来源支撑：

1. 两者都具备"外部 Catalog + Data Cache + 异步物化视图透明改写"的湖上加速三件套（[StarRocks](https://docs.starrocks.io/docs/using_starrocks/async_mv/use_cases/data_lake_query_acceleration_with_materialized_views/)；[Doris](https://doris.apache.org/releases/v4.0/release-4.0.3/)）。
2. 两者都有 Roaring Bitmap 类型，能顺带承担人群圈选（[镜舟](https://www.mirrorship.cn/zh-CN/blog/d/120325)；[CSDN](https://bbs.csdn.net/weixin_42526415/article/details/100302792)）。
3. 国内云厂商已有托管版本，便于 BYOC 和云市场合作。VeloDB 同时提供 SaaS 和 BYOC 两种部署（[VeloDB](https://docs.velodb.io/cloud/management-guide/warehouse-management/)）。

两者之间二选一，或者做双引擎适配，需要用客户真实负载做 PoC 决定。**【假设/待验证】** ClickHouse 的 Bitmap 圈选实践很多（B 站、网易云信），可以作为人群专用引擎的备选。

在价格上，引擎层按秒计量、空闲可缩容到零，单价约 $0.1–0.2/vCPU·时。例如 ClickHouse 每单元（2 vCPU）$0.218–0.390（[ClickHouse](https://clickhouse.com/pricing)），VeloDB SaaS $0.134–0.174（[VeloDB](https://docs.velodb.io/cloud/management-guide/billing/)）。我们的算力计费以此为锚。

### Bitmap 人群：字典、分片、BSI、降级、队列五件套

人群引擎的固定配置是：

- ID 字典服务把各类 ID 编码为稠密整数。
- 标签值 → Roaring Bitmap，按 ID 范围分片。
- 连续值用 BSI（B 站），无法 Bitmap 化的条件回退宽表 SQL，引擎异常时用离线引擎兜底（网易云信）。
- 圈选请求走任务队列（B 站）。

人群结果按 `segment_id + version` 另存一份 Bitmap 快照，供分页、导出和增量计算使用。

在线判定把 `oneid → {tags, segment_ids}` 放进 KV，一次请求合并读取，参照 Feast 的 Redis pipeline 设计。目标 p99 小于 20ms。**【假设/待验证：SLA 数值是对 Feast（2–4ms）和 Adobe（p95 70ms）的折中，需要压测确认】**

行为序列圈选（如"先 A 后 B，间隔 N 天"）的高效实现，本次没有找到一手资料。V1 前需要专项调研 `windowFunnel` 一类函数。**【假设/待验证】**

### 语义层编译器：OSI 对齐、join 安全、可加性、物化路由

编译器有四个职责：

1. 把指标 DSL、标签 DSL 解析为逻辑计划。
2. 按声明的基数做 join 安全改写。
3. 按可加性判断能否命中预聚合或物化视图。
4. 生成目标引擎方言的 SQL。

物化路由对用户透明，这是 Databricks 物化和 Cube 预聚合的共同做法。缓存策略可以按请求选择，参照 Cube 的 `stale-if-slow` 和 `stale-while-revalidate`。

元模型导出为 OSI/Ossie 格式，目的是降低客户对"元数据锁定"的顾虑（Gartner 警示）。OSI 目前只有 v0.1，v1.0 是否发布尚未确认，兼容层要能随规范演进。

### 多租户、BYOC 与私有化：一套代码三种形态

| 形态 | 控制面 | 数据面 / 计算 | 隔离 | 行业参照 |
|---|---|---|---|---|
| 公有云 SaaS | 我方托管、多租户共享 | 每个租户独立计算组；大查询溢出到 Serverless 资源池；租户内用资源组隔离 | 租户间物理隔离，租户内逻辑隔离 | ClickHouse Scale 的计算组分离；Hologres 的 Serverless 溢出 |
| BYOC / 云托管 | 我方托管 | 客户云账号内的计算组，云资源由云厂商直接计费，我方只收服务费 | 客户 VPC 内 | VeloDB BYOC 服务费 $0.11 对 SaaS $0.134，约便宜 18%；DataWind 托管在客户自有的 ByteHouse 上，要求同地域（[BytePlus](https://docs.byteplus.com/zh-CN/docs/DataWind/SaaS_Cloud-Hosted_Version_Usage_Process)） |
| 私有化 / 信创 | 客户内网 | 客户内网 | 物理隔离 | 金融、政企的本地部署是核心盘（IDC）；信创适配清单【假设/待验证】 |

权限模型采用"租户 → 工作空间 → 角色/成员"三级，开发与生产环境分开管控。这参照 DataWorks 的"租户 × 地域"策略粒度（[DataWorks](https://help.aliyun.com/zh/dataworks/user-guide/use-the-data-query-and-analysis-control-feature)）。

信创方面，国内常见的组合要求是：鲲鹏/海光/飞腾 CPU、麒麟/统信 OS、达梦/人大金仓/OceanBase/GaussDB 元数据库，招标时需要互认证书。**【假设/待验证：本次没有取得任何厂商的官方适配清单】**

---

## 八、安全合规：人群 ID 仍是个人信息，AI 应用要登记

### 个人信息保护法（PIPL）

PIPL 第 73 条区分了两个概念（[安全内参](https://www.secrss.com/articles/88176)）：

- **去标识化**：结合额外信息后仍可能重新识别，**仍然属于个人信息**。
- **匿名化**：无法识别，且**不能复原**。

所以，哈希或加密后的人群包 ID 一般仍按个人信息处理。2025 年的《个人信息匿名化指南（征求意见稿）》拟把匿名化标准表述为"难以复原"，但这是征求意见稿，不应据此放松设计。

产品层面的对应措施：

- 租户数据隔离，字段级敏感分级。
- ID 默认以哈希或加密形式输出。
- 每个人群标注用途和合法性基础。
- 导出和推送需要审批，并留审计记录。
- 人群包设有效期，到期自动销毁。
- 健康、金融账户、行踪、未成年人等敏感标签禁止使用或单独审批。

**【假设/待验证：以上属于设计建议，需要法务按条文确认】**

PIPL 的以下条款本次没有取得原文，需要到全国人大或网信办官网核实，**【假设/待验证】**：

- 第 24 条：自动化决策、个性化推送需提供不针对个人特征的选项和便捷的拒绝方式。
- 第 13–14 条：处理个人信息的合法性基础与告知同意。
- 第 21 条：委托处理。
- 第 38–40 条：跨境提供，以及 2024 年《促进和规范数据跨境流动规定》的豁免。

在角色定位上，SaaS 模式下我方通常是受托处理者，客户是个人信息处理者。**【假设/待验证】**

跨主体的人群匹配（如品牌与媒体之间）走数据清洁室。清洁室的设计目的是不暴露原始数据也能做分析，由数据提供方决定允许哪些操作，例如人群重叠分析和 lookalike（[Snowflake](https://www.snowflake.com/en/blog/data-clean-rooms-privacy-collaboration/)；[LiveRamp](https://liveramp.com/blog/data-clean-rooms-vs-cdps-how-they-work-together)）。IAPP 提醒，这一场景中各方责任容易互相推诿（[IAPP](https://iapp.org/news/a/data-clean-rooms-an-adtech-privacy-solution)）。

### 数据安全法与分类分级

数据分类分级的依据是《数据安全法》和 GB/T 43697-2024《数据安全技术 数据分类分级规则》。数据地图的"分级分类报告"应对齐这项标准。**【假设/待验证：以上来自研究员已有知识，条款没有复核】**

产品侧有来源可依的能力有三项：

1. 敏感识别与分类，参照 Unity Catalog 的 Agentic 分类。
2. 分类结果与保护策略分离，参照 Purview：分类不一定触发敏感度标签（[Purview](https://learn.microsoft.com/en-au/purview/data-map-sensitivity-labels)）。
3. 导出全出口管控，参照 DataWorks。

### 生成式 AI 备案与登记

规则分工如下（[简神律所](https://jianshenlaw.com/articles/generative-ai-filing-data-2026-jul-aug/)）：

- 自研模型对外提供服务，向国家网信办申请"**备案**"。
- 通过 API 等方式调用已备案模型能力形成的应用，向地方网信办申请"**登记**"。
- 已上线的应用要在显著位置公示所用模型名称和备案号。

截至 2026-08-31，全国累计备案 **1,112 款**，登记 **731 款**（[中证报](https://jnzstatic.cs.com.cn/zzb/htmlInfo/133252.html)）。

由此，SaaS 版的 ChatBI/Agent 调用已备案的国产大模型 API 时，应用本身需要做地方登记，并在产品界面公示模型信息。模型网关切换模型时，公示信息要同步更新。

私有化部署且只在企业内部使用（不"向公众提供服务"）的情况下，是否需要备案或登记，本次没有找到权威解读。**【假设/待验证：需要法务给出结论】**

### 等保、认证与信创

以下认证均为**【假设/待验证：行业常识，本次没有取得官方文件或招标文件作为证据】**：

- 国内：等保 2.0 三级（GB/T 22239-2019）常见于金融、政务、运营商招标；此外有 ISO 27001、DSMM（GB/T 37988-2019）、信创适配认证。
- 出海：SOC 2 Type II、ISO 27001、GDPR。

建议 MVP 阶段先完成 SaaS 环境的等保三级测评，并在 V1 前取得 ISO 27001。

---

## 九、商业化方案：混合定价、生态渠道、标准化交付

### 定价与套餐

定价有三条可引用的共识。

**第一，混合定价是主流。** 2025 年有 41% 的软件公司以混合定价为主要模型，一年前是 27%；纯席位制从 21% 降到 15%。ICONIQ 的样本给出的结果是混合 38%、席位 36%，说明"席位已死"并非共识（二手，[racetoscale](https://www.racetoscale.com/guides/saas-pricing-models)）。

**第二，AI 多被并入核心产品。** 单独售卖时溢价约 20–25%（[Tremont 2025](https://cdn.prod.website-files.com/66f3d5c51c51d8e744b8d529/682e259fa19323cc4ecda6be_60d3fca97de926e1eff89042d5a068a2_2025%20State%20of%20Monetization%20Report_Tremont_2025.pdf)）。

**第三，ACV 越高，价格越不公开。** ACV 超过 1 万美元后，公开价格是例外；ACV 在 10 万美元以上时，68% 的厂商完全不公开价格（同上）。

国内可以直接对标的结构有三个：

- DataWorks Data Agent：Credits 单价 ¥0.05，团队版 ¥149/席位/月，额度当月清零（[阿里云](https://help.aliyun.com/zh/dataworks/dataworks-data-agent-agent-billing)）。
- Quick BI：按用户数购买，100 用户起，问数作为增值模块另购（[瓴羊](https://guide.lydaasai.com/ByDKSczr/)）。
- DataWorks 查询管控：下载行数按版本分档。

| 套餐 | 目标客户 | 计费结构 | 主要内容 | 价格（人民币） |
|---|---|---|---|---|
| 免费/体验版 | 个人、POC | 限额 | 即席查询（不可下载）、少量 AI Credits、1 个工作空间 | 免费，参照 DataWorks 体验版 100 Credits/月 |
| 团队版（SaaS，PLG 入口） | 中型团队、业务分析 | 创作者席位 + AI Credits；查看者免费 | 即席查询、ChatBI、指标草稿、数据地图基础、下载上限 20 万行 | ¥199–399/创作者/月 **【假设/待验证】**；锚点为 DataWorks 团队版 ¥149 和 Hex $36/$75（[Hex](https://hex.tech/pricing/)） |
| 企业版（SaaS / BYOC） | 中大型企业 | 平台费 + 创作者席位 + 用量（API 调用、算力 CU·时、在线判定、实时标签配额） | 认证指标与动态 API、快照数据集、标签与人群（含 OneID）、血缘与影响通知、SSO/审计、下载 200 万行、99.9% SLA | 年费 30–100 万元起 **【假设/待验证】**；BYOC 服务费比 SaaS 低约 15–20%，参照 VeloDB 约 18% |
| 旗舰/私有化（信创） | 金融、政企、运营商 | 一次性授权 + 年度维保 + 限定实施人天包 | 全功能、私有化模型网关、合规视图（分类分级/入表台账）、99.95%/99.99% SLA 档 | 维保比例 15%–20% **【假设/待验证：没有来源】** |
| 增值包 | 各档可选 | 单独计价 | 知识/语义建设服务、广告平台连接器、清洁室 | 参照火山将知识类增值服务单独标价 $80k/年 |

定价有三条原则。

第一，席位只向"创作者"收费，包括建模、定义指标、做分析的人；查看者和 API 调用按用量计费。这样能避免席位数限制平台在企业内的扩散，同时获得用量带来的扩张型 NRR。参照 Cube 的 Developer/Explorer/Viewer 三档席位，以及 Snowflake、Databricks 125%–140% 的 NRR。

第二，最贵的资源单独计价：实时标签、在线判定 KV、自动物化。参照神策的实时标签配额、VeCDP 的在线服务开关、Aloudata 把指标加速作为附加模块。

第三，SSO、审计、CMEK、私有网络、高下载上限和高 SLA 放到高版本。ClickHouse 把 SSO/SCIM/CMEK 只放在 Enterprise 档，就是这种付费墙设计（[ClickHouse](https://clickhouse.com/pricing)）。

### GTM：与云厂商合作，以渠道进政企，用可量化结果成交

**生态优先。** 公有云大数据市场由阿里云主导（48.7%），正面竞争底座不现实。可借鉴 Aloudata 与瓴羊 Quick BI 的合作模式：上架阿里云、火山引擎、腾讯云的云市场，做它们湖仓与 OLAP 产品之上的语义层和 AI 层。VeloDB 支持直接付费和云市场付费两种渠道（[VeloDB](https://docs.velodb.io/cloud/management-guide/billing/)）。

**政企走渠道。** 公共数据授权运营、可信数据空间这类预算，以项目制和私有化为主。应通过集成商和运营商渠道，以"产品授权 + 实施"的方式参与，不走直销订阅。**【假设/待验证】**

**拒绝源码级定制。** 这是对数据中台教训和信通院"定制难复用"结论的直接回应。私有化只提供标准产品，加上严格限定的实施人天包。

**用可量化结果成交。** 不卖"建中台"，而是承诺指标口径一致率、取数时效、人群从圈选到触达的周期、冷表下线节省的存储费。**【假设/待验证：哪些结果指标最能促成成交，需要销售实验】**

**出海。** 海外市场的锚点是"免费 → 约 $40 → 约 $80 每创作者每月 → 企业定制"（参照 Hex、Cube）。要避开虎嗅指出的陷阱：只服务中资海外分支，客户结构、定价和交付方式始终不变（[虎嗅](https://www.huxiu.com/article/4875976.html)）。

### 阶段路线图

| 阶段 | 时间 | 范围 | 退出标准 |
|---|---|---|---|
| **MVP** | 0–6 个月 **【假设/待验证】** | 即席查询（StarRocks/Doris 加速 + 三层成本护栏 + 查询管控 + 结果缓存）；指标（原子/派生/复合、签名判重、认证两级、join 安全、JSON 动态 API、用户配置物化、快照数据集 ID）；标签与人群（规则/SQL 标签、JSON DSL、Bitmap + 字典、人群预估、人群版本与游标拉取、文件导出）；数据地图（检索、详情、运行时字段血缘、即席日志热度）；AI（语义层优先问数 + 受控 SQL 兜底 + 结果三档标识 + 客户评测集）；SaaS 与 BYOC；应用级凭证与配额 | 3–5 家设计合作客户上线；客户评测集上认证口径问题的准确率与覆盖率达到客户验收线 |
| **V1** | 6–12 个月 | 指标 JDBC/Arrow Flight SQL；热度驱动的自动物化建议；OneID（确定性、可 unmerge）；在线判定 API 与 KV；实时标签（配额）；广告平台连接器与增量 diff/Webhook；敏感识别与分级传播；元数据 MCP（只读）；AI 圈人；私有化版本与信创适配首批；等保三级 | 首批私有化签约；企业版 NRR 和扩容数据可观测 |
| **V2** | 12–24 个月 | 自动物化与透明改写；大模型标签；场景 Agent（归因、周报）；MCP 写操作（审批流）；合规视图（分类分级报告、入表台账、DCMM 材料）；OSI 导入导出；数据清洁室；出海版 | 用量收入占比、渠道收入占比达到目标 |

---

## 十、风险与待验证假设

| # | 假设 / 风险 | 为什么关键 | 验证方式 |
|---|---|---|---|
| 1 | 中国中大型客户愿意为标准化 SaaS 或 BYOC 订阅付费，而不是只买私有化项目 | 信通院称仅约 10% 的企业级 SaaS 部署在自建设施上，但这是全体 SaaS 的口径。数据类软件的私有化比例没有来源，IDC 称金融、政企的本地部署是核心盘 | 10–20 家目标客户访谈；BYOC 试点签约率 |
| 2 | "快照数据集 ID"是真实需求 | 调研没有找到任何公开先例 | 设计合作客户的下游对接案例数；API 调用中快照与动态的比例 |
| 3 | 统一语义底座（指标 + 标签 + 目录）能带来客户可感知的溢价 | 竞品各自只占一块 | 定价测试中捆绑与单品的支付意愿对比 |
| 4 | join 安全与可加性校验可以在 MVP 周期内做对 | 头部厂商仍有 Beta 或未来工作项 | 用 fan trap / chasm trap 回归测试集验收 |
| 5 | StarRocks 与 Doris 的选择（或双引擎） | 影响 BYOC 合作对象和人群性能 | 用客户真实负载做 PoC |
| 6 | 私有化、企业内部使用的 AI 是否需要备案或登记 | 影响私有化交付周期 | 法务意见；地方网信办咨询 |
| 7 | 等保、信创认证是否是首批客户的硬门槛 | 影响 MVP 合规投入 | 收集目标行业的招标文件 |
| 8 | 定价区间（团队版 ¥199–399，企业版年费 30–100 万元） | 没有来源 | 价格敏感度测试；对比政府采购网的中标金额 |
| 9 | 自研 Text-to-SQL 兜底在客户方言和大 schema 上的可用性 | 企业基准最高约 76%，多轮交互只有 9%–17% | 每个客户建评测集；没过线就只开放语义层问数 |
| 10 | 云厂商自己捆绑同类功能（DataWorks、Dataphin、Quick BI 已覆盖相近能力），挤压空间 | 阿里云份额高 | 跟踪云厂商路线图；争取成为生态伙伴 |
| 11 | 中国应用层 TAM 只有百亿元级，增速个位数到 15% | 影响融资和估值叙事 | 以利润和留存为经营目标；把出海作为第二曲线 |
| 12 | 敏感标签沿血缘传播的误报放大 | 没有实证 | 设计合作客户上做 A/B 灰度 |

---

## 十一、关键指标

下面的指标体系中，"指标的选取"本身属于设计建议，各项具体目标值都要在 MVP 阶段校准。**【假设/待验证】**

**北极星指标：** 每周被下游消费的"认证口径调用数"。统计范围包括指标 API、快照数据集拉取、人群交付、问数中"认证口径"档的回答。这个指标同时反映语义层的覆盖程度和业务使用程度，避免只看登录活跃。

**各模块指标：**

| 模块 | 指标 |
|---|---|
| 即席查询 | P95 延迟；被成本护栏拦截的查询占比与误拦率（BigQuery 提示过预估上界会误拦）；结果缓存和物化命中率；每用户月均算力成本 |
| 指标 | 认证指标数；判重拦截次数；API 调用中动态与快照的比例；口径变更后下游通知的完成率 |
| 标签与人群 | 圈选 P95 耗时；预估与实际人数的偏差；在线判定 p99 与可用性；标签热度分布与下线率 |
| 数据地图 | 有描述资产占比（AI 草稿被认证的比例）；字段级血缘覆盖率和低置信边占比；嵌入式入口的周活 |

**AI 层指标：** 客户评测集准确率、语义层覆盖率（能用 DSL 回答的问题占比）、澄清率、用户修改率、单次问答成本、P95 延迟。只看准确率不够，这一点与 Genie、Cortex 用客户自有评测集的做法一致。

**商业指标：** NRR、用量收入占比、ACV、实施人天与合同额之比（衡量定制化风险）、渠道收入占比、私有化与 SaaS 的毛利对比。

---

## 结论

这次调研最重要的认识转变是：**AI 没有让指标平台过时，反而让它第一次有了明确的商业价值**。过去，统一口径被当作治理成本，从业者抱怨它流程冗长、见效慢。到 2026 年，多项独立和厂商实验表明，语义层是让大模型给出可信数字的前提，而且语义层的作用比换更强的模型还大。这让"统一指标/标签平台"从中台时代的成本中心，转变为 AI 时代决定准确率的组件，也让数据地图找到了明确用途：作为 AI 的可信上下文，而不是一个没人访问的门户。

对产品而言，竞争焦点不在引擎性能，也不在目录功能是否齐全，而在三件事：一份定义能否可靠地编译成多种交付物（动态 API、快照 ID、人群 ID、问数、MCP）；权限和合规能否穿透到每一种交付物；能否用客户自己的评测集证明准确率。

中国市场应用层规模小、增长慢，又有云厂商主导。因此商业上要选"生态伙伴 + 标准化产品 + 混合计费"的路线，不走"大客户定制 + 项目制"。最先要验证的是第十章的假设 1 和假设 2：中国客户为订阅制付费的意愿，以及快照数据集 ID 是否有真实需求。它们决定这个产品是可规模化的 SaaS，还是又一个数据中台项目。
