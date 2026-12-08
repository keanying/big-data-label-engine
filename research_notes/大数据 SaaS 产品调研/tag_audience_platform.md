# 标签平台 / 用户画像 / 人群圈选 / CDP 调研笔记（截至 2026-12）

> 用途：为"用户选择/定义标签逻辑 → 生成带 ID 的人群包或数据集 → 通过稳定 API 拉取或判断归属"的大数据 SaaS 产品设计标签和人群模块提供依据。
> 说明：每条事实都附来源。社区技术博客（CSDN、知乎、dbaplus）属于二手或个人分享，已在文中注明。没有找到来源的内容放在"Gaps"里。

---

## 1. 国内产品能力：标签类型、生命周期、圈选 UI、人群预估、人群包导出

### Takeaway
国内主流 CDP 和标签平台的能力已基本一致：
- 规则标签：基于明细或行为，做聚合加阈值
- SQL 自定义标签
- 首次/末次、行为分布等统计类标签
- 模型（挖掘）标签：现在多用大模型从非结构化数据中打标
- 实时标签：需单独启用，有配额

人群支持条件圈选、上传和 SQL 导出三种来源，可配置调度周期，用 Bitmap 计算，并通过 OpenAPI 暴露。火山引擎 VeCDP 的 OpenAPI 最完整，接口包括人群详情、文件下载、刷新、在线服务开关、资产预估、单用户命中判断，可直接作为接口设计的参照。

### Cited Findings
**火山引擎 VeCDP（含私有化版本）**
- 规则标签可以基于明细数据配置，例如"消费水平"：订单明细表中近 7 天金额求和大于 8000。聚合方式支持计数、去重计数、求和、平均、最大、最小。也可以基于行为数据配置，例如"近 7 天核销优惠券次数大于 8"。另外支持日期类标签，比如"距今天数"。— [BytePlus CDP 文档 Rule Tags](https://docs.byteplus.com/docs/cdp/Rule_Tags)；[BytePlus CDP Product Introduction](https://docs.byteplus.com/en/docs/cdp/product_Introduction)
- 非结构化数据打标通过 VeCDP 可视化建模里的"大模型算子"输出智能标签，例如从评论或社媒中提取兴趣标签，结果存回 VeCDP 作为标签使用。这相当于新一代的"挖掘/模型标签"。— [BytePlus Overview of Unstructured Data Labeling](https://docs.byteplus.com/docs/dataagent/Overview_of_Unstructured_Data_Labeling)
- 人群包 OpenAPI `getSegment`（ApiVersion 2024-05-22）：GET 请求，使用 HMAC-SHA256 签名，参数为 `segId`。
  - 身份与规模字段：`count`（人群规模）、`exportAt`、`createTime`/`updateTime` 等。
  - 规则与调度字段：`condition`（规则，含目标 ID 类型、在线服务标志）、`taskConf`（`scheduleType`/`scheduleTime` 调度）。
  - 运行状态字段：`taskResults`，包含 `status`、`taskType`（`FileTask` 或 `BitmapTask`）、`count`、`elapseTime`、`errMsg`。
  - 类型与 ID 字段：`segType` 取值为 Conditional（条件圈选）、Uploaded（上传）或 SqlExport（SQL 导出）；另有 `idType` 和 `onlineServiceTaskId`。
  - 导出方式：`FileTask` 成功后返回 HDFS 上的 gzip 文件路径，再用 `DownloadSegFile` 下载。
  — [火山引擎 CDP 私有化 OpenAPI getSegment](https://docs.volcengine.com/docs/7139/1310444)
- 同一文档目录下的其他人群接口：
  - `getSegmentListV2`：人群列表
  - `DownloadSegFile`：下载人群包
  - `copySegment`：复制
  - `RefreshSeg`：更新单个人群
  - `batchRefreshSegs`：按依赖分群批量重跑
  - `modifySegUpdateStrategy`：设置更新周期
  - `ModifyUploadSegment`：编辑上传分群
  - `genExportSqlSeg`：生成导出人群
  - `segmentOnlineServiceEnable`：开关在线导入任务
  - `PreviewAsset`：资产预估，即人群预估
  - `GetUserSegmentV2`：查询用户是否命中分群，即 membership check

  — [火山引擎 CDP OpenAPI](https://docs.volcengine.com/docs/7139/1310444)
- VeCDP ID-Mapping 的工作方式：
  - 图来自接口配置，ID 类型是点，ID 关系是边。命中已有关系就复用 OneID，否则新建。
  - 官方明确说明没有直接使用传统连通图算法。
  - 实时更新能做到"亚秒级"生成 OneID，支持离线与实时融合，默认融合周期 7 天（可自定义）。
  - 有血缘视图，可以查看标签和人群的上下游关系。

  — [BytePlus CDP ID Mapping FAQ](https://docs.byteplus.com/id/docs/cdp/ID_Mapping_FAQ)；[ID Mapping Operations and Management](https://docs.byteplus.com/en/docs/cdp/ID_-_Mapping_Operations_and_Management)

**神策数据（Sensors Focus / SA / CDP）**
- 支持用 SQL 创建标签，例如"最近一次事件距今天数"或"最近 7 天某事件最大时间"。标签值有数值型和时间型，以基准时间为基础计算。— [神策文档 create_trait_by_sql](https://docs.sensorsdata.com/sa/docs/create_trait_by_sql)
- 标签 API 的规则可以嵌套，分属性规则和事件规则，用 and/or 组合。— [神策 User Tag API](https://manual.sensorsdata.cn/sa/docs/Uer_Tag_API/v0204)
- 实时标签生命周期（OpenAPI）：
  - 创建：通过 iframe（`/sf/h5/iframe-app/sf/realtime-tag`）创建，成功后 postMessage `CREATE_SUCCESS`。
  - 启停与删除：`POST /api/v3/focus/v1/real-time-tag/start|stop|delete`。
  - 查询：`GET .../real-time-tag/get` 返回 `status`（如 STOPPED）和 `rule`。
  - 配额：`.../quota/query` 返回 remain/use，说明实时标签按配额售卖。
  - 单用户在线取标签值：`POST /api/v3/focus/v1/express-attribute-online/get`，参数为 entity_name、audience_entity_id（distinct_id 映射或 entity_id）和 attribute_names。
  - 批量取值：`.../batch-get`。用户不存在时报错；标签不存在时成功但不返回值。
  - 鉴权：每次调用带 `api-key`、`X-Organization-Id`、`sensorsdata-project` 头。

  — [神策实时标签 OpenAPI 接入](https://manual.sensorsdata.cn/sf/docs/openapi_realtime_tag_integration)
- 神策白皮书讲了基于行为和状态的客户生命周期模型，用于挖掘价值用户、防流失和召回。— [神策数据标签画像体系应用及建设（PDF）](https://sensorsdata.cn/uploads/c701d0d0ef3b9716fd641ad8947730c3/%E7%A5%9E%E7%AD%96%E6%95%B0%E6%8D%AE%E6%A0%87%E7%AD%BE%E7%94%BB%E5%83%8F%E4%BD%93%E7%B3%BB%E5%BA%94%E7%94%A8%E5%8F%8A%E5%BB%BA%E8%AE%BE.pdf)

**阿里云 Quick Audience / Quick Tracking**
- Quick Tracking 标签体系里有两类统计标签：
  - 首次/末次行为标签：统计用户首次或末次完成某行为的日期或距今天数，再按数值分组。
  - 行为分布标签：统计某行为在指定时段内的天数或小时数分布。

  — [阿里云 Quick Tracking 标签文档](https://help.aliyun.com/zh/document_detail/471998.html)
- Quick Audience 广告营销可以把受众推送到品牌数据银行、达摩盘，以及天攻智投、巨量引擎、腾讯广告、百度信息流、趣媒体等平台。推送后要在对应广告平台建订单投放，QA 负责效果分析。— [阿里云 QA 用户营销概述](https://www.alibabacloud.com/help/zh/quick-audience/latest/user-marketing-overview-2)
- 推送到巨量引擎等渠道时，需要选择 ID 是否已做 AES 加密。QA 不提供加密，需要用户自定义函数加密。人群可以 CSV 形式推送到数据银行、达摩盘、Kafka；推 Kafka 时单次少于 1000 万个 ID。— [阿里云 QA 文档](https://help.aliyun.com/zh/document_detail/420382.html)；[QA 数据银行推送快速入门](https://www.alibabacloud.com/help/zh/quick-audience/latest/quick-start-for-data-bank-push-1)

**数数科技 ThinkingData（作参照）**
- TA 提供用户分群和标签的 Open API，可以按分群 ID 或名称查询分群详情。文档中没有看到"判断用户是否属于分群"的接口。— [ThinkingData user cluster api](https://docs.thinkingdata.cn/ta-manual/v3.7/technical_document/open_api/user_cluster_api.html)

**腾讯（画像平台实践）**
- 腾讯云开发者社区有文章介绍画像平台的"规则人群创建"方式。— [腾讯云开发者社区：画像平台人群创建方式-规则人群创建](https://cloud.tencent.com/developer/article/2346298)

**B 站（DMP / 标签系统，2024 前后）**
- 早期请求一进来就立即提交 ClickHouse 计算任务，缺乏并发管控。后续版本引入任务队列调度，并重新定义了圈选 DSL。— [B 站标签系统落地实践（知乎）](https://zhuanlan.zhihu.com/p/684018161)

### Inferences（【假设/推断】以下均为基于上方来源的推断或设计建议，非直接引用的事实）
- 标签类型可以按"计算方式"做四分法，供产品沿用：
  1. 规则/统计标签：聚合加阈值、首次末次、分布。
  2. SQL 自定义标签。
  3. 模型/挖掘标签：传统机器学习或大模型算子。
  4. 实时标签：流式计算，按配额计费。

  同时可以按"来源"再分一维：导入标签和计算标签。
- 人群来源至少支持三种：条件圈选、文件/ID 上传、SQL 导出。VeCDP 的 `segType` 就是这样设计的。
- 人群对象建议包含这些属性：版本/运行记录（taskResults）、调度策略、依赖关系（用于批量重跑）、在线服务开关、ID 类型。
- 人群预估（PreviewAsset）和单用户命中（GetUserSegmentV2）应作为一等 API 提供。
- 在线服务应作为可选开关，例如 VeCDP 的 `segmentOnlineServiceEnable`：只有打开在线服务的人群才同步到 KV。这样可以控制成本，也可以作为付费点。
- 实时标签单独设配额，神策按 quota 售卖，这是可复用的商业化抓手。

### Gaps
- 以下厂商的标签和人群功能本轮没有检索到官方一手文档：GrowingIO CDP、网易有数标签、易观、个推（个推的核心是第三方画像，可能涉及数据合规问题）、明略、Convertlab、数说故事、腾讯有数/企点的具体界面，以及阿里 Dataphin 标签。
- VeCDP 的"统计标签"名称和人群预估的精度说明（是精确值还是 HLL 估算）没有找到。
- 各家对标签质量监控和下线流程（覆盖率、波动告警、引用检查）的公开说明没有找到。
- 行为序列圈选（如"先 A 后 B，间隔 N 天"）的 UI 和实现细节，本轮没有找到一手资料。

---

## 2. 海外：Segment、mParticle、Amperity、Adobe RT-CDP、Salesforce Data Cloud、Braze、可组合 CDP 与反向 ETL、特征库

### Takeaway
海外市场分成两派：
- 打包式 CDP：Segment、Adobe 等，自带 Profile 存储，按 MTU 或 Profile 计费。
- 数仓原生/可组合 CDP：Hightouch，以及已并入 Fivetran 的 Census。它们不复制数据，在客户数仓上圈人并同步到 200 多个目的地，按用量计费、不限席位。

Fivetran 在 2025-05 宣布收购 Census，现在以"Fivetran Activations"的名义出现。Adobe 的"边缘分群"和 Feast 这类特征库展示了"实体属性在线查询"可以做到毫秒级。

### Cited Findings
- **Fivetran 收购 Census**
  - 2025-05-01 宣布，现金加股权，金额未披露。Census CEO Boris Jabes 加入 Fivetran，负责数据激活战略。
  - 收购动机：Fivetran 客户原本需要另买工具把数据回写到业务系统。
  - 现状：Census 已以 Fivetran Activations 形式提供。

  — [TechCrunch 2025-05-01](https://techcrunch.com/2025/05/01/fivetran-acquires-census-to-become-end-to-end-data-movement-platform/)；[Fivetran 博客](https://www.fivetran.com/blog/why-fivetran-and-census-are-joining-forces)；[TechTarget](https://www.techtarget.com/searchdatamanagement/news/366623554/Fivetran-adds-reverse-ETL-with-acquisition-of-Census)；[Rework 对比 2026](https://resources.rework.com/tools/customer-data/hightouch-vs-census)
- **Hightouch**
  - 仍然独立。产品路径是反向 ETL → 可组合 CDP → AI/Agentic 营销平台。直接读取客户已有的数仓或数据湖并推送到目的地，不需要第二份 CDP 存储。
  - Customer Studio 是面向营销人员的无代码人群构建器，2023 年推出。
  - 一篇第三方对比称 Hightouch 有 300 多个集成、Fivetran Activations 有 200 多个反向 ETL 目的地。这是厂商口径的数字。

  — [ZoomInfo Hightouch vs Census 2026](https://pipeline.zoominfo.com/sales/hightouch-vs-census)；[Sacra: Hightouch as Warehouse-Native CDP](https://sacra.com/chat/h/dbb529ce-819a-4e88-9cab-381a4823fc68/)；[cdp.com what is hightouch](https://cdp.com/articles/what-is-hightouch/)
- **Segment（Twilio）**
  - 计量基于 API 调用、MTU，部分计划还按吞吐量计。
  - Customer Data Platform 套餐把 Connections、Unify（身份解析与 Profile）和 Engage（人群与旅程）打包，只能联系销售购买。
  - Profile API 和 computed traits 位于 Unify/CDP 层。computed traits 是自动维护的计算属性，例如事件计数、聚合、最频繁值。
  - 官方文档举例：一个用户有 1 个 computed trait、在 1 个 audience 中、处于 1 个 journey step，共消耗 3 个 compute credit。

  — [Twilio Segment MTUs and throughput](https://www.twilio.com/docs/segment/guides/usage-and-billing/mtus-and-throughput)；[Twilio Customer Data pricing](https://www.twilio.com/en-us/pricing/customer-data)；[ZoomInfo Segment review 2026](https://pipeline.zoominfo.com/sales/segment-io-review)
- **Adobe Real-Time CDP**
  - 分群分三种：批量、流式、边缘。边缘分群在 Edge Network 上实时评估，可用于同页或下一页的个性化；边缘 profile store 存本地化的合规 profile，决策不必回到中心。
  - Adobe 工程博客的一次压测：`/interact` 接口 10 万 QPS 持续 35 分钟，p50 小于 50ms、p95 小于 70ms、p99 约 300ms。这是单次压测数据，不是 SLA。

  — [Adobe: Inside the architecture of Adobe Real-Time CDP](https://business.adobe.com/blog/inside-the-architecture-of-adobe-real-time-cdp)
- Adobe 的 B2C Prime/Ultimate 产品说明中，边缘分群支持入站事件上限为 1500 events/s。原文被截断，需要复核。— [Adobe RT-CDP B2C 产品说明](https://helpx.adobe.com/legal/product-descriptions/real-time-customer-data-platform-b2c-edition-prime-and-ultimate-packages.html)
- 社区帖子称：流式和边缘分群在流式事件到达时按 profile 重新评估，只有批量数据不会触发；所有分群每晚对全部 profile 重新评估一次。这是社区帖，不是官方文档。— [Adobe Experience League 社区](https://experienceleaguecommunities.adobe.com/t5/real-time-customer-data-platform/understanding-segment-timing-in-adobe-s-real-time-cdp/ba-p/585413)
- **Feast（特征库，可类比"实体属性在线服务"）**
  - Redis online store 重写了 `get_online_features()`：一次请求里所有 feature view 的读取走一个 pipeline 完成，同一实体的特征在 Redis 中放在一起，用 HMGET。
  - 官方调优文章的目标是 2ms 以内的在线服务。另有基准测试：单行取 250 个特征，p99 约 3.9ms。

  — [Feast online server performance tuning](https://docs.feast.dev/how-to-guides/online-server-performance-tuning)；[Feast blog: sub-2ms](https://feast.dev/blog/feast-online-server-performance-tuning)；[Feast Redis online store](https://docs.feast.dev/reference/online-stores/redis)

### Inferences（【假设/推断】以下均为基于上方来源的推断或设计建议，非直接引用的事实）
- 对"用户定义标签逻辑 → 人群 ID → API 取数"的 SaaS 来说，可以同时支持两种部署形态：
  - 托管存储（类 Segment）
  - 数仓原生：在客户的 Doris、StarRocks、ClickHouse、MaxCompute、Hologres 等上执行圈选，只回写结果（类 Hightouch）

  后者在国内金融、政企客户的合规要求下更容易落地，见第 5 节。
- 判断"用户 X 是否命中标签 Y 或人群 Z"的在线 API，可以参考 Feast 的设计：按实体 key 存储所有标签或人群成员资格，一次 pipeline 批量读取，目标 p99 小于 10ms。Adobe 的边缘数据说明，在 10 万 QPS 量级下 p95 小于 100ms 是业界可以达到的水平。

### Gaps
- mParticle、Amperity、Salesforce Data Cloud、Braze 的人群和标签功能及计费，本轮没有检索到一手资料。【假设，未核实】按记忆 Salesforce Data Cloud 按 credit 计费。mParticle 官网横幅写有"Rokt and mParticle Merge"（[mParticle 博客](https://mparticle.com/blog/identity-resolution-trap)），交易细节和时间未核实。
- Tecton 的在线服务细节和公司现状（【假设，未核实】按记忆可能已被 Databricks 收购），本轮未核实。
- Adobe Profile lookup API 的 rate limit 没有找到。

---

## 3. 技术实现：宽表与 KV、Bitmap 圈选、OneID、Flink 实时标签、在线服务、版本与增量

### Takeaway
国内业界的主流方案是混合架构：
- 离散、可枚举的标签预聚合成 RoaringBitmap，存在 ClickHouse、Doris 或 StarRocks 中，AND/OR/NOT 转成位运算的 and/or/andnot（xor）。
- 连续值用 BSI（Bit-Sliced Index），或者回退到宽表 SQL。
- Hive/Spark 作为兜底和离线产出。
- Flink 加 Kafka（按用户 ID 分区）负责实时标签。
- 稠密连续的 ID（字典编码）对 Bitmap 性能很关键。

B 站引入 ClickHouse Bitmap 后，人群画像耗时从约 2 小时降到分钟级。

### Cited Findings
- **Bitmap 圈选的基本做法**
  - 先按"标签值"把用户聚合成 Bitmap，再用交、并、差做筛选。表结构示例：`tag_key` 是 String 类型（如 `age#5`），用户集合列用 `groupBitmapState()` 生成的聚合类型。— [CSDN: Clickhouse+Bitmap 海量用户圈选](https://blog.csdn.net/xingyuelhb/article/details/141361713)
  - 只有值可以枚举且数量有限的标签才适合转成 Bitmap。— 同上
  - 某十亿级画像平台（网易云信 MCtalk）：用 Bitmap 后，标签的与或非组合变成 bitmap 的 and/or/xor，客群生成明显变快。
  - 同一平台的降级链路：优先 Bitmap 计算；不适合 Bitmap 的条件退回 ClickHouse 宽表 SQL；ClickHouse 异常时再兜底到 Hive。Bitmap 同时存在 OSS 和 Hive 表中。新版 ClickHouse 支持自定义 UDF，可以封装交并差逻辑。

  — [网易云信 MCtalk: ClickHouse 在十亿级用户画像平台的应用实践](https://mctalk.yunxin.163.com/details/81)
- **B 站商业化 DMP**
  - 离散标签用 Bitmap，连续值指标用 BSI（Bit-Sliced Index），并配合字典服务。
  - 早期用 Hive SQL 做人群画像，平均每个包约 2 小时；引入 ClickHouse Bitmap 后降到分钟级。

  — [知乎: ClickHouse BSI 与字典服务在 B 站商业化 DMP 中的应用实践](https://zhuanlan.zhihu.com/p/25160914727)
- dbaplus 有一篇 ClickHouse Bitmap 进阶用法实践。— [dbaplus](https://dbaplus.cn/news-73-6475-1.html)
- **StarRocks 与 Doris**
  - StarRocks 基于 Roaring Bitmap 提供 Bitmap 类型和集合函数。
  - Flink-CDC 配合主键模型，可以从 TP 库 binlog 实时同步 Upsert 和 Delete。

  — [StarRocks+Flink 实时数仓（镜舟博客，2022）](https://www.mirrorship.cn/zh-CN/blog/d/120325)
- **Doris 的工程实践**
  - 多标签交并运算可以下推到存储层。— [CSDN: DMP 标签系统选型与 Apache Doris Bitmap 圈人优化](https://bbs.csdn.net/weixin_42526415/article/details/100302792)
  - 百度：把标签二值化并按 uid 建倒排，存成 Bitmap，再按 uid 范围分片以缩小单个 Bitmap，实现秒级圈选。— [CSDN: 百度 Doris 在用户画像人群业务的应用](https://blog.csdn.net/SunnyYoona/article/details/130024514)
  - 用非连续的 user_id 生成 Bitmap 较慢，改用连续稠密 ID 后提速约 70%（社区转述）。— [斗鱼基于 Apache Doris 的应用实践（SelectDB）](https://selectdb.com/blog/214)
  - 斗鱼：原先 Spark 圈人效率低、实时标签时效差，改用 Flink 消费行为日志实时写入 Doris，标签时效从 T+1 缩短到分钟级。— [SelectDB 斗鱼实践](https://selectdb.com/blog/214)
- **腾讯云的 StarRocks 画像系统**
  - StarRocks 作为标签存储。实时标签按规范接入 Kafka，全流程按 cuid 做 Kafka 分区以保证顺序。

  — [腾讯云开发者社区: 基于 StarRocks 画像系统设计及优化](https://cloud.tencent.com.cn/developer/news/896312)
- **OneID**
  - 定义：同一用户或设备的唯一 ID，建立这种关联的过程叫 ID-Mapping。— [阿里云开发者社区: 数据中台之 OneID 核心架构设计](https://developer.aliyun.com/article/1408121)
  - VeCDP 用"点=ID 类型、边=关系"的增量匹配，不用传统连通图算法；可以亚秒级实时生成 OneID。— [BytePlus CDP ID Mapping FAQ](https://docs.byteplus.com/id/docs/cdp/ID_Mapping_FAQ)
- **人群运行记录**：VeCDP 的人群对象里，`taskResults` 和 `lastSuccessTaskResults` 区分"本次运行"和"最近成功版本"，taskType 有 FileTask 和 BitmapTask 两种，相当于轻量的快照/版本机制。— [火山引擎 getSegment](https://docs.volcengine.com/docs/7139/1310444)

### Inferences（【假设/推断】以下均为基于上方来源的推断或设计建议，非直接引用的事实）
- 推荐的存储分层：
  1. 离线明细和宽表在 Hive/Iceberg 或数仓。
  2. 标签 Bitmap 存在 OLAP 中（Doris、StarRocks 或 ClickHouse），格式为 `tag_key, tag_value → roaring bitmap`，按 ID 范围分片。
  3. 连续值标签用 BSI 或宽表。
  4. 在线 KV（Redis、HBase 或 Tair）按 `oneid → {tags, segment_ids}` 存储，供单用户查询。
  5. 人群结果另存一份 Bitmap 快照，按 `segment_id + version` 存，供分页拉取、导出和计算差量。
- 必须建立 ID 字典服务，把字符串 ID 或设备 ID 编码为稠密的 uint32/uint64，Bitmap 才能高效。这和 B 站、斗鱼的经验一致。
- 版本与增量：每次运行生成不可变的 `segment_version`。拉取 API 支持指定版本或 latest；增量 API 通过 `bitmap(v_n) ANDNOT bitmap(v_{n-1})` 计算新增和移除，用于向广告平台增量同步或 webhook 推送。
- 圈选请求要有队列和并发控制，避免 B 站早期"即时提交、无并发管控"的问题；对外暴露一个圈选 DSL（JSON AST），让 UI 和 API 共用同一套规则表达。

### Gaps
- 字节、美团在千亿或万亿规模下的公开数据（如 Bitmap 规模、圈选 P99）本轮没有检索到一手资料。
- Flink 实时标签写在线 KV 的公开 QPS 和延迟数据（国内大厂）没有找到。
- 行为序列（漏斗式）圈选的高效实现，例如 ClickHouse `windowFunnel`/`sequenceMatch` 或 Doris `window_funnel`，本轮没有找到专文，需要补充。

---

## 4. 交付机制：人群 ID → API 拉取、分页、文件、归属判断、推送广告平台、Webhook，以及 SLA 与新鲜度

### Takeaway
业界的交付方式有：
- 元数据与规模 API
- 异步文件导出（gzip 到 HDFS 或对象存储，再下载）
- 单用户命中判断 API
- 在线属性查询（单个或批量）
- 推送到 Kafka 或广告 DMP（ID 要预加密）

广告平台推送的限制和 ID 加密要求必须在产品中明确提示。实时与批量的新鲜度差别要通过人群的调度和"在线服务"开关来体现。

### Cited Findings
- **VeCDP**：文件导出是异步的，`FileTask` 产出 HDFS gzip 文件，再调 `DownloadSegFile` 下载；`GetUserSegmentV2` 判断用户是否命中分群；`segmentOnlineServiceEnable` 开关在线导入；`RefreshSeg`/`batchRefreshSegs` 触发重算；`modifySegUpdateStrategy` 设置更新周期。— [火山引擎 CDP OpenAPI](https://docs.volcengine.com/docs/7139/1310444)
- **神策**：在线单个或批量取用户标签值，接口为 `express-attribute-online/get` 和 `/batch-get`，用 api-key 鉴权。— [神策实时标签 OpenAPI](https://manual.sensorsdata.cn/sf/docs/openapi_realtime_tag_integration)
- **阿里云 QA**：支持推送到品牌数据银行、达摩盘、巨量引擎、腾讯广告、百度信息流等。推广告平台时 ID 需要 AES 加密（用户自行加密）；推 Kafka 单次少于 1000 万 ID；格式为 CSV。— [阿里云 QA 用户营销概述](https://www.alibabacloud.com/help/zh/quick-audience/latest/user-marketing-overview-2)；[QA 文档](https://help.aliyun.com/zh/document_detail/420382.html)
- **Hightouch 与 Fivetran Activations**：从数仓同步人群到 200 至 300 多个目的地（厂商口径）。— [ZoomInfo 2026](https://pipeline.zoominfo.com/sales/hightouch-vs-census)
- **Adobe**：流式和边缘分群在事件到达时评估；批量分群每晚运行（社区帖口径）。— [Experience League 社区](https://experienceleaguecommunities.adobe.com/t5/real-time-customer-data-platform/understanding-segment-timing-in-adobe-s-real-time-cdp/ba-p/585413)

### Inferences（【假设/推断】以下均为基于上方来源的推断或设计建议，非直接引用的事实）
建议的 API 面（供设计参考）：
1. `POST /audiences`：用 DSL 创建人群。
2. `POST /audiences:estimate`：人群预估，同步返回，可以是近似值。
3. `GET /audiences/{id}`：元数据，包括 count、status、version、freshness_at。
4. `GET /audiences/{id}/versions/{v}/members?cursor=`：游标分页，按 bitmap 有序迭代，基于固定版本，保证分页稳定。
5. `POST /audiences/{id}/exports`：异步导出文件，返回签名 URL，可选 hash 或加密格式（MD5、SHA256 或 AES，与广告平台对齐）。
6. `GET /audiences/{id}/members/{user_id}` 或批量 `POST /membership:check`：查在线 KV。
7. `GET /audiences/{id}/diff?from=&to=`：查询增量变化。
8. Webhook：在版本生成和导出完成时触发。
9. 广告平台连接器：巨量引擎、腾讯广告、阿里妈妈达摩盘等。

SLA 建议分档：
- 批量人群：T+1 或小时级
- 实时人群：分钟级
- 在线判定 API：p99 小于 20ms，可参考 Feast 的 2–4ms 和 Adobe 边缘 p95 70ms

### Gaps
- 巨量引擎、腾讯广告、阿里妈妈达摩盘的人群包上传 API 规格（ID 类型、加密要求、最小或最大量级、更新频率）本轮没有检索到一手文档。
- 国内厂商公开的人群 API SLA 或新鲜度承诺没有找到。

---

## 5. 中国合规：PIPL、数据安全法、去标识化、授权、跨境、隐私计算与数据清洁室

### Takeaway
PIPL 第 73 条区分两个概念：
- 去标识化：结合额外信息仍然可能重新识别，所以仍属于个人信息。
- 匿名化：无法识别且不能复原。

因此，哈希或加密后的人群包 ID 一般仍按个人信息处理。2025 年的《个人信息匿名化指南（征求意见稿）》拟把匿名化标准放宽为"难以复原"。CDP 处理内部第一方数据激活，数据清洁室处理跨主体协作；两者互补。

### Cited Findings
- **PIPL 第 73 条与去标识化**：去标识化信息在脱离额外信息时无法直接指向特定自然人，但结合额外信息后仍可能恢复识别。匿名化要求无法识别且不能复原，是不可逆的。— [安全内参（secrss）解读](https://www.secrss.com/articles/88176)
- **两者边界之争**：有学者认为两者本质上都是去除可识别性，只是程度不同，没有十分清楚的界限；第 73 条的要求很严，导致匿名化制度长期"存而不用"。— [林北征：个人信息匿名化概括式立法的困境与完善（爱思想）](https://www.aisixiang.com/data/159537.html)；[secrss](https://www.secrss.com/articles/88176)
- **2025 年征求意见稿**：《个人信息匿名化指南（征求意见稿）》把匿名化要求表述为"难以复原"，与法条中"不能复原"的表述不同。— [secrss](https://www.secrss.com/articles/88176)
- **CDP 与数据清洁室的分工**：CDP 负责内部激活，clean room 负责外部协作。clean room 的设计目的是不暴露原始数据但支持分析；数据提供方决定可访问的数据和允许的操作，例如人群重叠分析和 lookalike。— [LiveRamp](https://liveramp.com/blog/data-clean-rooms-vs-cdps-how-they-work-together)；[Snowflake 博客](https://www.snowflake.com/en/blog/data-clean-rooms-privacy-collaboration/)
- **IAPP 的提醒**：在数据清洁室场景中，跨站追踪方和数据持有方的责任容易互相推诿。— [IAPP](https://iapp.org/news/a/data-clean-rooms-an-adtech-privacy-solution)
- **IDC 观察**：本地部署仍是金融、政企大客户的核心盘，原因是合规要求强、集成复杂。— [腾讯云转载 IDC 2025H2 中国 CDP 报告](https://cloud.tencent.com/document/product/1293/139070)

### Inferences（【假设/推断】以下均为基于上方来源的推断或设计建议，非直接引用的事实）
- 产品默认应按"个人信息处理者 / 受托处理者"的定位设计：
  - 租户数据隔离、字段级敏感分级、ID 默认哈希或加密输出
  - 导出审批与审计日志、人群包有效期与自动销毁
  - 按用途授权：每个人群标注用途和合法性基础
- 敏感标签（健康、金融账户、行踪、未成年人等）应禁止或单独审批。
- 跨主体人群匹配（如品牌与媒体）应通过隐私计算或数据清洁室，只输出交集规模或加密 ID，不交换明文。
- 私有化或数仓原生部署是进入金融、政企市场的前提。

### Gaps
- 以下内容本轮没有拿到一手原文：PIPL 第 24 条（自动化决策、个性化推送需提供不针对个人特征的选项和便捷拒绝方式）、第 13–14 条授权、第 21 条委托处理、第 38–40 条跨境（含 2024 年《促进和规范数据跨境流动规定》的豁免），以及《数据安全法》的数据分类分级。上面的括号内容为【假设，凭记忆未核实】，需要查 npc.gov.cn 或网信办原文核实。
- 国内 CDP 厂商（如腾讯、火山、神策）的隐私计算或清洁室产品形态，例如火山引擎 Jeddak、腾讯云数据安全计算、阿里妈妈达摩盘隐私计算，本轮没有核实。
- GB/T 35273《个人信息安全规范》、GB/T 37964《去标识化指南》的具体条款没有核实。

---

## 6. 定价与市场：MTU、Profile、席位、平台费、私有化 license，中国 CDP 市场规模与厂商份额

### Takeaway
IDC 数据：2025H2 中国 CDP 市场约 1.34 亿美元，同比增长 18.5%；预计 2030 年达 5.41 亿美元，2026–2030 年 CAGR 为 18.7%。腾讯企点营销云 CDP 份额 21.5%，排名第一。SaaS 是主要增量，预计 2030 年占比超过 50%；本地部署仍是金融和政企的基本盘。

海外定价有两类：
- Segment：MTU 加 API 调用，Engage 和 Unify 要找销售报价，入门约 120 美元/月对应 1 万 MTU（第三方口径）。
- Hightouch：按用量计费，不限 MTU 和席位，套餐靠销售报价。

### Cited Findings
- **IDC 2025H2 中国 CDP 市场**
  - 规模约 1.34 亿美元，同比增长 18.5%；2030 年预计 5.41 亿美元，2026–2030 CAGR 18.7%。
  - 腾讯企点营销云 CDP 份额 21.5%，排名第一，同比增长 36.7%。
  - 历史数据覆盖 2023H1 至 2025H2；报告 2026 年 6 月发布。

  — [腾讯云文档转载 IDC](https://cloud.tencent.com/document/product/1293/139070)；[央广网 2026-06-30](https://tech.cnr.cn/techgd/20260630/t20260630_527684131.shtml)
- **IDC 的趋势判断**
  - 本地部署是金融、政企大客户的核心盘；SaaS 是主要增长引擎，预计 2030 年超过总份额的 50%。
  - 市场正从数据治理工具转向智能客户运营平台。Agentic AI 推动 CDP 从"洞察系统"变成"行动系统"。
  - 厂商差异化正转向 AI 原生能力和生态连接。

  — [腾讯云转载 IDC](https://cloud.tencent.com/document/product/1293/139070)
- **Segment**
  - 按 API 调用、MTU 计费，部分计划还按吞吐量计费。— [Twilio Segment MTUs and throughput](https://www.twilio.com/docs/segment/guides/usage-and-billing/mtus-and-throughput)
  - Connections 起价约 120 美元/月对应 1 万 MTU（第三方口径）。— [usehardal Segment pricing 2026](https://usehardal.com/blog/segment-pricing)
  - CDP 套餐（Connections + Unify + Engage）联系销售；Predictive 和 Generative AI 只在 CDP 套餐中提供。— [Twilio Customer Data pricing](https://www.twilio.com/en-us/pricing/customer-data)
  - computed trait、audience、journey step 都消耗 compute credit。— [Twilio 文档](https://www.twilio.com/docs/segment/guides/usage-and-billing/mtus-and-throughput)
  - Engage 与 Unify 的打包方式各来源说法不一，需要向销售确认。— [ZoomInfo Segment review](https://pipeline.zoominfo.com/sales/segment-io-review)
- **Hightouch**
  - 按"可组合、用量"计费；不限 MTU，也不限 source、destination 和席位数量；Composable CDP 靠销售演示报价。
  - 第三方称有免费档（2 个 active sync）、自助档和 Business 档。
  - 评论认为数据量大时价格上涨快。

  — [Hightouch pricing](https://hightouch.com/pricing)；[Hightouch: is hightouch expensive](https://hightouch.com/blog/is-hightouch-expensive)；[Integrate.io Hightouch pricing](https://www.integrate.io/blog/hightouch-pricing.md)
- **神策**：实时标签有配额查询接口（remain/use），说明实时标签是按量或配额售卖的单元。— [神策实时标签 OpenAPI](https://manual.sensorsdata.cn/sf/docs/openapi_realtime_tag_integration)

### Inferences（【假设/推断】以下均为基于上方来源的推断或设计建议，非直接引用的事实）
- 【假设】中国 CDP 市场规模较小，2025 年全年估计不到 3 亿美元（由 H2 1.34 亿美元粗略推算，IDC 未给出全年值）。纯 CDP 软件很难单独撑起大收入。商业化建议：
  - 采用"平台费 + 用量"的组合。用量维度可以是 Profile/OneID 数、标签数（尤其实时标签配额）、人群包数或导出次数、在线判定 API 调用量、广告平台连接器数量。
  - 金融和政企走私有化 license 加年维保。
  - 中小客户走 SaaS 订阅。
- 计量单位应尽量与成本挂钩，可借鉴 Segment 的 compute credit 思路：实时标签和在线服务成本最高，单独计价。

### Gaps
- IDC 报告中除腾讯以外的厂商份额（神策、火山、阿里等）本轮没有拿到。
- 国内厂商（神策、GrowingIO、火山、阿里 QA、Convertlab）的公开价目和私有化报价区间没有找到。
- Adobe RT-CDP、Salesforce Data Cloud、mParticle、Amperity、Braze 的公开定价本轮没有核实。
- 神策等国内厂商的最新营收或融资情况本轮没有检索到。

---

## 7. 专家做法与设计取舍

> 本节按能力点整理：行业共识做法、各家分歧、背后的取舍（性能、成本、一致性、权限、合规、易用性）、资深从业者提醒的坑。有来源的放在 Cited Findings；没有直接来源的设计判断一律放在 Inferences，并标注【假设】。

### Takeaway
领先产品在以下几点上做法基本一致：
- 圈选：离散标签用 Bitmap，连续值用 BSI 或宽表，并保留降级通道。
- 身份：以确定性 ID-Mapping 为主，概率匹配只在广告等低风险场景作补充。
- 治理：标签分"下线 / 失效 / 删除"多个状态，用热度、覆盖率、评分管理标签膨胀。
- 架构：越来越多走"数仓预计算 + 薄实时层"的混合方案。

分歧主要集中在两点：
- 打包式 CDP 与数仓原生在实时性和成本上的争论。双方都是厂商，各自的论据都带有立场。
- 能否撤销合并（unmerge）、身份配置能否修改。

### Cited Findings

**7.1 圈选计算：Bitmap、BSI 与宽表**
- 共识：只有可枚举、值数量有限的标签才适合 Bitmap。— [CSDN](https://blog.csdn.net/xingyuelhb/article/details/141361713)
- B 站：离散标签用 Bitmap，连续值指标用 BSI。— [知乎 B 站 DMP](https://zhuanlan.zhihu.com/p/25160914727)
- 降级链路：Bitmap → ClickHouse 宽表 SQL → Hive 兜底。— [网易云信 MCtalk](https://mctalk.yunxin.163.com/details/81)
- 坑 1：ID 稀疏会让 Bitmap 生成变慢，改成稠密连续 ID 后提速约 70%。— [SelectDB 斗鱼实践](https://selectdb.com/blog/214)
- 坑 2：单个 Bitmap 过大要按 uid 范围分片。— [百度 Doris 实践（CSDN）](https://blog.csdn.net/SunnyYoona/article/details/130024514)
- 坑 3：圈选请求即时提交、没有并发管控，后来不得不加任务队列，并重新定义 DSL。— [B 站标签系统实践](https://zhuanlan.zhihu.com/p/684018161)

**7.2 身份解析（OneID）**
- 确定性匹配是更保守的选择。mParticle 的做法是只有出现两个以上相同身份标识时才合并。— [mParticle: identity resolution trap](https://mparticle.com/blog/identity-resolution-trap)
- 概率匹配的主要风险是"过度拼接"（overstitching），即把不是同一个人的记录合在一起，而且拼接过程不透明、难以审计。Tealium 建议先建立确定性的基础，再按场景补充概率匹配。— [Tealium](https://tealium.com/blog/data-strategy/how-the-new-merkury-integration-resolves-the-identity-resolution-debate/)
- mParticle 认为概率匹配适合付费广告，但会伤害客服、交易邮件、会员等场景。— [mParticle](https://mparticle.com/blog/identity-resolution-trap)
- Amplitude 的观点：概率匹配更灵活，但不是 100% 准确。— [Amplitude identity resolution](https://www.amplitude.com/blog/identity-resolution)
- 分歧：Hightouch（数仓原生厂商）称传统 CDP 大多只做确定性解析，一旦有实时数据流过就不能再改身份配置，也"没有 unmerge 按钮"。— [Hightouch: identity resolution why CDPs fall short](https://hightouch.com/blog/identity-resolution-why-cdps-fall-short)
- 有文章专门比较了合并 profile 的三种方式。— [MarTech: 3 approaches to merging profiles](https://martech.org/3-approaches-to-merging-profiles-when-resolving-identities/)
- VeCDP 的做法：基于接口配置的点边关系做增量匹配，不用连通图算法；默认融合周期 7 天。— [BytePlus ID Mapping FAQ](https://docs.byteplus.com/id/docs/cdp/ID_Mapping_FAQ)

**7.3 架构：打包式 CDP、数仓原生与混合**
- 打包式阵营（Blueshift，有立场）称"数仓 + 反向 ETL"通常会增加 15–60 分钟以上延迟，而它自己的事件处理在 100ms 以内。— [Blueshift](https://blueshift.com/blog/the-warehouse-first-vs-purpose-built-cdp-a-technical-deep-dive/)
- Rokt/mParticle（有立场）称数仓原生方案很难真正做到 5 分钟同步，从日更改为 5 分钟同步，成本至少增加 50 倍。— [Rokt: hidden cost of warehouse-native](https://www.rokt.com/blog/the-hidden-cost-of-warehouse-native)
- 数仓原生阵营（Hightouch，有立场）称打包式 CDP 的数仓成本藏在报价里，在数仓内计算整体上可能更便宜。— [Hightouch: common composable objections](https://hightouch.com/blog/common-composable-objections)
- 中立媒体的观点：高速的流式个性化（如网站实时行为触发）需要打包式或流式层，因为查数仓会带来延迟；建议按"延迟分层"映射用例，并为营销专门建物化表。— [MarTech: warehouse-native vs standalone](https://martech.org/warehouse-native-cdps-vs-standalone-platforms-explained/)；[MarTech: balance data control and real-time](https://martech.org/how-to-balance-data-control-and-real-time-personalization/)
- 混合方案（Tealium）：数仓产出人群归属并预计算成缓存，再加一层薄的会话内实时层，随事件到达重新评估归属。— [Tealium: composable vs hybrid CDP](https://tealium.com/resource/ebook/composable-or-hybrid-cdp/)
- Oracle 的提醒：每次按需查数仓会同时提高延迟和成本。— [Oracle CX blog](https://blogs.oracle.com/cx/post/data-warehouse-cdp-or-both-a-new-opportunity-to-rethink-enterprise-customer-data-strategy)
- 合规角度：D·engage 称打包式 CDP 可能要几个小时后才"知道"用户退订，而可组合 CDP 在数仓更新时就能响应。— [D·engage](https://dengage.com/blog/comparing-packaged-vs-composable-cdp/)
- Segment 认为这场争论更多是术语之争，而不是非此即彼。— [Segment: warehouse dependent CDPs](https://segment.com/warehouse-dependent-in-a-composable-enterprise)
- Adobe 的三层分群：批量、流式、边缘。边缘层用本地 profile store 避免回中心，压测 p95 小于 70ms。— [Adobe RT-CDP architecture](https://business.adobe.com/blog/inside-the-architecture-of-adobe-real-time-cdp)

**7.4 标签治理与生命周期**
- 易观方舟把标签状态分为下线、生效、失效、删除：
  - 下线只对周期更新的标签有效，下线后停止更新。
  - 失效的标签在各应用场景都不可用。
  - 分级处理是为了避免直接删除带来的风险。

  — [易观方舟 标签生命周期管理](https://arkdocs.analysys.cn/features/user/user-profile/taglifecycle)
- 阿里云 Quick Audience：
  - 统计未使用标签数，用"热度"表示一段时间内的使用频次。
  - 支持查看标签值近 15 天到 3 个月的覆盖率历史。
  - 坑：筛选动作会计入筛选次数，但受众手动或自动更新时不计数，使用统计口径不完整。

  — [阿里云 QA 管理标签](https://www.alibabacloud.com/help/zh/quick-audience/latest/manage-tags)
- 袋鼠云系列文章：从使用度、关注度、质量、持续优化、安全度等维度给标签评分，用来判断标签值不值得占用计算和存储资源。核心问题是"业务收益能否覆盖数据成本"。— [人人都是产品经理：标签评分与治理](https://www.woshipm.com/pd/5623809.html)
- B 站：标签定义阶段需要业务和技术团队对齐用途和目标，也就是统一口径。— [B 站标签系统建设实践](https://www.bilibili.com/opus/998775751127859224)

**7.5 在线服务（判定 API）**
- Feast 的做法：
  - 同一实体的特征放在一起存储，一次 pipeline 完成多个 feature view 的读取。
  - 非 Redis 的 online store 每个 feature view 各读一次，读取的 feature view 越多延迟越高。

  — [Feast performance tuning](https://docs.feast.dev/how-to-guides/online-server-performance-tuning)
- 神策：标签不存在时调用成功但不返回值，用户不存在时报错。这是一个容易被调用方误判的语义差异。— [神策实时标签 OpenAPI](https://manual.sensorsdata.cn/sf/docs/openapi_realtime_tag_integration)
- VeCDP：把"在线服务"做成人群级别的开关（`segmentOnlineServiceEnable`），不是所有人群都同步到在线存储。— [火山引擎 CDP OpenAPI](https://docs.volcengine.com/docs/7139/1310444)

**7.6 投放与合规**
- 阿里云 QA 推送广告平台时要求 ID 预先做 AES 加密，平台自己不提供加密能力；推 Kafka 单次少于 1000 万 ID。— [阿里云 QA 文档](https://help.aliyun.com/zh/document_detail/420382.html)
- 去标识化数据仍可能被重新识别，不等于匿名化。— [secrss 解读 PIPL 第 73 条](https://www.secrss.com/articles/88176)
- 数据清洁室由数据提供方决定允许哪些操作（如人群重叠、lookalike）。— [Snowflake](https://www.snowflake.com/en/blog/data-clean-rooms-privacy-collaboration/)

### Inferences（【假设/推断】以下均为基于上方来源的设计取舍判断，非直接引用的事实）
- 【假设】圈选引擎的取舍：
  - Bitmap 预计算：圈选毫秒到秒级，但会增加存储和预计算成本，且只覆盖可枚举标签。
  - 宽表 SQL：灵活，但慢、贵。
  - 推荐用规则编译器自动选择执行路径（Bitmap、BSI 或宽表 SQL），并让预估接口与正式计算共用同一个编译器，避免预估与实际数量偏差过大（口径一致性）。
- 【假设】身份解析的取舍：
  - 默认只做确定性合并，每次合并留痕，支持 unmerge 和重放（回应 Hightouch 指出的"不可撤销"痛点）。
  - 概率匹配只在广告投放类的人群导出中可选开启，并标注置信度（回应 mParticle 和 Tealium 提到的过度拼接风险）。
- 【假设】一致性与版本：
  - 人群每次运行生成不可变版本。分页拉取、导出、广告推送都绑定版本号，避免分页过程中数据变动导致重复或遗漏。
  - 在线判定 API 返回 `segment_version` 和 `evaluated_at`，让调用方知道数据新鲜度。
  - 批量与实时双通道并存时，需要定义"以哪一层为准"。
- 【假设】权限与多租户：
  - 标签和人群分为项目级与租户级。
  - 敏感标签单独授权；导出和推送需要审批，并有审计。
  - API Key 绑定人群范围，并设置 QPS 配额。
  - 前三项可以参考神策的 api-key + organization + project 三元头设计；QPS 配额这一点没有找到来源，属于假设。
- 【假设】成本控制：
  - 依据热度和覆盖率自动建议下线标签，参考阿里 QA 和袋鼠云评分。
  - 在线服务按人群开关，参考 VeCDP。
  - 实时标签按配额，参考神策。
  - 好处是把最贵的资源（流计算、在线 KV）与收费点挂钩。
- 【假设】易用性：
  - UI 和 API 使用同一个 JSON DSL。
  - 圈选界面提供实时人数预估、条件级"漏斗式"人数衰减展示，以及标签说明或口径卡片。最后两项没有找到一手来源，属于常见实践的假设。
- 【假设】从业者常见的坑（汇总上面有来源的几条）：
  - 稀疏 ID 拖慢 Bitmap
  - 单个 Bitmap 过大
  - 圈选没有并发控制
  - 标签膨胀且使用统计口径不全
  - 身份过度拼接且不能回滚
  - 广告推送 ID 没加密或超过上限
  - 把去标识化当成匿名化

### Gaps
- 没有找到国内头部厂商（神策、火山、腾讯）关于"人群预估精度（精确还是 HLL）""行为序列圈选实现""unmerge 能力"的公开设计说明。
- 打包式与数仓原生之争的延迟和成本数据全部来自有立场的厂商，没有找到独立基准测试。
- 没有找到国内从业者对"在线判定 API 一致性和新鲜度"的公开踩坑文章。
