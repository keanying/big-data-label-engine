# AI/LLM × 大数据分析产品调研（ChatBI / Text-to-SQL / Text-to-Metric / Data Agent / AI 治理）

> 调研时间：2026-12-08。目的：为覆盖“即席查询 + 统一指标/标签 + 数据目录”的商业大数据 SaaS 设计 AI 层。
> 说明：厂商准确率数字绝大多数为自测、口径不公开，文中逐条标注“厂商自述”。二手汇总来源也已标注。所有无来源内容均放在“Inferences（推断/假设）”或以【假设】标注。

---

## 1. Text-to-SQL 的技术水平：基准成绩、企业场景为何更低、主流技术

### Takeaway
在学术基准 BIRD 上，最好的系统 2026 年约 83% EX，仍低于人类 93%。在企业级、交互式基准上差距大得多：Spider 2.0-Lite 最高约 76%，dbt 项目任务约 66%，BIRD-Interact 上 GPT-5 只完成 9%–17%。而且这些基准本身有 50%–60% 的标注错误，排名只能当作方向参考。要让企业场景可用，靠的是 schema linking、元数据检索、多候选生成加选择、执行反馈修正、Agent 式探索和领域微调这几类技术的组合，单靠更强的基座模型不够。

### Cited Findings
**BIRD（单轮，跨域，带“外部知识”）**
- 截至 2026-10 的 BIRD 测试集 EX 前列：AskData（AT&T CDO-DSAIR，2026-10-22）83.40%，GrainSQL（Purdue）82.95%，DataGallery-Text2SQL（华为 2012 实验室）82.39%，SiriusAI-SQL（腾讯数据计算平台）82.28%，Agentar-Scale-SQL（蚂蚁，2025-09）81.67%，Sber 81.33%，小米 Text2SQL 80.83%，DeepEye（港科大广州）79.09%。人类（数据工程师+数据库学生）92.96%。中国厂商（华为、腾讯、蚂蚁、小米）在榜单前列很密集。— [BIRD Leaderboard](https://bird-bench.github.io/)
- BIRD 衍生基准：LiveSQLBench-Base-Lite（270 题，2025-05）最好成绩为 o3-mini 44.81%。LiveSQLBench-Base-Full-V1（600 题，2025-09）上 Gemini-2.5-pro 普通问法 35.67、口语化问法 28.67。可见问法越口语化，准确率越低。BIRD-Critic-SQLite（2026-03）收录了 500 个真实用户 SQL 问题（SQL 调试/修复），用来评测 SQL 诊断能力。— [BIRD 站点](https://bird-bench.github.io/)

**Spider 2.0（企业级工作流）**
- Spider 2.0 共 632 个真实企业工作流问题，数据库放在 BigQuery、Snowflake 等系统中，常有“1000+ 列”，部分环境超过 3000 列。分三个设定：Snow（547 题，全部在 Snowflake）、Lite（547 题，分布在 BigQuery、Snowflake、SQLite）、DBT（68 题，在 DuckDB 上的 code agent 任务）。— [Spider 2.0](https://spider2-sql.github.io/)
- 当前榜首：Spider 2.0-Snow 为 Genloop Sentinel Agent v2 Pro 96.70，其次 Native mini 96.53、QUVI-3+Gemini-3-pro 94.15。Spider 2.0-Lite 为腾讯“天穹 Data Agent + GLM 5.2” 76.23、DecisionX 74.95、Kaelio ktx 73.67。Spider 2.0-DBT 为 SignalPilot 65.6、JetBrains Databao 60.29。页面上的条目没有提交日期。— [Spider 2.0 Leaderboard](https://spider2-sql.github.io/)
- 二手汇总称：Spider 2.0-Snow 只有 120/547 题公开了标准答案，所以在子集上自报的分数不能和完整榜单比。— [blocksize.hr 汇总，2026](https://ai.blocksize.hr/blog/en/text-to-sql-ai-data-agents-benchmarks-2026)

**BIRD-Interact（多轮交互、含歧义澄清和状态变更，ICLR 2026）**
- 全量 600 题，最多 11,796 次交互；Lite 版 300 题。分两种设定：c-Interact（按协议对话）和 a-Interact（只给高层目标，由 Agent 自行规划）。GPT-5 只完成 8.67%（c-Interact）和 17.00%（a-Interact）。— [arXiv 2510.05318](https://arxiv.org/abs/2510.05318v2)；[bird-interact.github.io](https://bird-interact.github.io/)
- BIRD 站点 2025-08 的说明：全量任务上最好的 LLM 成功率为 16.33%。— [BIRD 站点](https://bird-bench.github.io/)

**基准本身的可靠性**
- arXiv 2601.08778（2026-01）请专家审核后发现，BIRD Mini-Dev 的标注错误率为 52.8%，Spider 2.0-Snow 为 62.8%。在修正后的 BIRD Dev 子集上重测 16 个开源 Agent，相对性能变化 -7% 到 +31%，排名变动 ±9 位。修正前后排名的相关性从 0.85 降到 0.32（p=0.23，不显著）。— [arXiv 2601.08778](https://arxiv.org/abs/2601.08778)
- Snowflake 工程博客（2024，较旧）指出：GPT-4o 在 Spider 上能到 90%+，但在 Snowflake 内部 150 题的 BI 场景评测上只有 51%。— [Snowflake Eng Blog](https://www.snowflake.com/engineering-blog/cortex-analyst-text-to-sql-accuracy-bi/)
- 跨域泛化差：Qwen2.5-Coder-7B 在 Spider/BIRD 上微调后，换到域外数据集 ScienceBenchmark 和 EHRSQL，EX 只有 43.8% 和 31.4%。— [OmniSQL 论文](https://arxiv.org/html/2503.02240v2)

**主流技术**
- XiYan-SQL（阿里，IEEE TKDE 版）分三段：Schema Filtering、多生成器生成多条 SQL 候选、选择模型挑出最终 SQL。BIRD 75.63%（发表时为 SOTA）。作者认为单靠 self-consistency 投票选出的结果不一定最优，所以专门训练了选择模型。— [arXiv 2507.04701](https://arxiv.org/html/2507.04701v1)
- OmniSQL（人大，VLDB 2025）：先合成 SynSQL-2.5M 数据集（250 万样本、1.6 万个合成库，带 CoT），再训练 7B/14B/32B 开源模型。7B 贪心解码在 Spider test 上 87.9%。32B 加多数投票在 BIRD dev 上 67.0%，与基于 GPT-4o 微调的 Distillery（67.2%）相当。局限是只支持 SQLite 方言。— [arXiv 2503.02240](https://arxiv.org/html/2503.02240v2)；[HF OmniSQL-32B](https://huggingface.co/seeklhy/OmniSQL-32B)
- CHASE-SQL（arXiv 2410.01943）：多路径推理生成候选，再用偏好优化训练的选择器挑选。本次只拿到引用，没有读到正文。— [XiYan-SQL Preview 的引用](https://arxiv.org/pdf/2411.08599)
- 面向超大 schema 的方向：
  - Agent 自主探索与扩展 schema：AutoLink — [arXiv 2511.17190](https://arxiv.org/pdf/2511.17190)
  - 自我修正、共识投票和列探索：ReFoRCE — [arXiv 2502.00675](https://arxiv.org/pdf/2502.00675)
  - 未知 schema 下的工具调用多轮强化学习：TRUST-SQL — [arXiv 2603.16448](https://arxiv.org/pdf/2603.16448)
  - 面向嵌套企业 schema、考虑成本的 Agent 架构，附新基准 — [arXiv 2609.04641](https://arxiv.org/pdf/2609.04641)
  - 以上只读到标题和摘要级信息。
- 综述把 LLM Text-to-SQL 拆成几个模块：预处理（schema linking、数据库内容检索）、生成、后处理（自修正、一致性选择），并给出了模块选型建议。— [Liu et al. 综述 arXiv 2408.05109](https://arxiv.org/html/2408.05109v6)；[Hong et al. 综述 arXiv 2406.08426](https://arxiv.org/pdf/2406.08426v7)

### Inferences（推断/假设：基于上方引用的推理，非来源直接结论）
- 企业场景准确率低，主要有四个原因：
  1. schema 规模大（上千列），列名含义不清；
  2. 业务口径（如“活跃”“GMV 是否含退款”）不在 schema 里；
  3. 问题本身有歧义，需要多轮澄清；
  4. 方言和工作流复杂（dbt 转换、嵌套类型）。
- 对 SaaS 产品的含义：即席查询保留 Text-to-SQL 作为兜底，但必须配齐五个组件：元数据 RAG / schema linking、历史 SQL few-shot、执行反馈自修正、多候选选择、澄清式多轮交互。
- 不要用公开榜单分数对外宣传，应该建客户自己的评测集（见第 5 节）。
- 国产开源或可私有化的选项：OmniSQL（开源权重）、XiYan 系列，以及腾讯在 Spider2-Lite 上使用的 GLM 5.2。它们可以作为私有化部署的 SQL 专用小模型，配合通用大模型做规划。

### Gaps
- BIRD-Interact 当前榜单的具体排名：页面抓取被截断，没有拿到。
- XiYan-SQL、OmniSQL 在 Spider 2.0 上的成绩：没有找到。
- Spider 2.0-Snow 96.7% 是否为全量 547 题的成绩、是否被独立复现：来源不明，而且该子集标注错误率高，需谨慎引用。

---

## 2. 语义层增强（Text-to-Metric / NL2Metric / NL2DSL / NL2MQL2SQL）：提升准确率的证据与全球产品实现

### Takeaway
多项 2026 年的对照实验一致表明，给 LLM 提供语义层（指标、维度、口径、关系）能明显提升准确率：
- 独立论文测得提升 17–23 个百分点；
- dbt 自测中，语义层内的问题准确率达到 98%–100%，而 Text-to-SQL 在 84%–90%；
- Databricks 自测从 32% 提升到 90%+。

语义层更重要的价值在于改变了失败的方式。问题超出语义层范围时，系统直接报错，而不是返回一个“看起来合理但错误”的数字。代价是只能回答已建模范围内的问题，所以语义层需要配合 Text-to-SQL 兜底，形成混合路由。Gartner 2026 BI 技术成熟度曲线也把“semantics at the core”列为关键趋势之一。

### Cited Findings
**对照实验证据**
- **arXiv 2604.25149（2026-04，独立学术研究）**
  - 设置：在 ClickHouse 的 Contoso Retail 数据集上出 100 道题，单轮作答，成对对照。条件 A 只给 schema；条件 B 给 schema 加一份 4KB 手写 markdown 语义说明（度量、约定、消歧规则）。
  - 结果：Claude Opus 4.7、Sonnet 4.6、GPT-5.4 三个模型，无语义层时 45.5%–50.5%，有语义层时 67.7%–68.7%，提升 +17 到 +23pp，全部 p<0.01。两组内部三个模型之间都没有显著差异，作者因此认为“语义层比换模型更重要”。
  - 来源：[arXiv 2604.25149](https://arxiv.org/abs/2604.25149)
- **dbt Labs 基准（2026-04-07，厂商自测，代码开源）**
  - 设置：ACME Insurance 数据集（data.world/Sequeda），11 道题，每题跑 20 次。
  - 原始 schema 上：Text-to-SQL 64.5%（2023 年 GPT-4 为 32.7%），语义层 72.7%；只看语义层能覆盖的问题，语义层为 100%（2023 年 83.1%）。需要多跳实体关联的问题，语义层得 0%。
  - 补充 3 个 dbt 模型后：Sonnet 4.6 的 Text-to-SQL 90.0%、语义层 98.2%；GPT-5.3 Codex 的 Text-to-SQL 84.1%、语义层 100%；GPT-5.2 的 Text-to-SQL 只有 68%。
  - 推理强度扫描：语义层 87.2%–100%，Text-to-SQL 50%–65%。推理强度几乎不影响结果，xhigh 每次查询要 20 秒以上，high 约 8 秒，准确率没有提升。
  - 注意：Text-to-SQL 组把整个 schema 都放进了上下文，大库上做不到，所以该组成绩偏乐观。
  - 结论建议：KPI、董事会报表、审计类场景走语义层；探索性分析走 Text-to-SQL。路由顺序为“先判断语义层能否回答 → 再看小改模型能否补上 → 最后才回落到 Text-to-SQL”。
  - 来源：[dbt blog](https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026)
- **Snowflake Cortex Analyst（厂商自测）**
  - Agent 加语义模型，在 150 题内部集上达到 90%+，约为 GPT-4o 单提示 SQL 的 2 倍。这是 2024 年的数据。— [Snowflake Eng Blog](https://www.snowflake.com/engineering-blog/cortex-analyst-text-to-sql-accuracy-bi/)
  - 二手称：在 BIRD 上加入语义模型后，准确率从 57% 升到 78%。没有找到一手来源。— [Atlan](https://atlan.com/know/snowflake/cortex-analyst-vs-text-to-sql.md)
- **Databricks AI/BI Genie（厂商自测，经二手汇总）**
  - 新技术把内部基准准确率从 32% 提升到 90% 以上。
  - 一个示例：补齐命名、关系、指标和规则之前，13 题全错（0%）；补齐之后全对（100%）。
  - 使用 Genie Ontology 后，在 28 题真实分析集上达到 84.5%（2026-06）。
  - 来源：[Querio 汇总](https://querio.ai/articles/ai-analytics-platforms-tested-on-real-warehouses)；[Databricks Genie One 博客](https://databricks.com/blog/genie-one-accuracy-why-curated-agents-need-governed-context)
  - 另有二手报道称：在与 Turing 合作的业务数据基准上，Genie+Ontology 通过 91%，两个未具名前沿 Agent 为 45% 和 58%。没有独立复现。— [Databricks 博客/二手](https://www.databricks.com/en/blog/introducing-genie-one-genie-ontology-and-genie-agents)

**全球产品机制（可借鉴的设计）**
- **Databricks Genie**
  - Knowledge store：在 Agent 级别配置表/列描述、同义词、join 关系、SQL 表达式，不修改 Unity Catalog 元数据。
  - Trusted assets：当回答精确复用了参数化示例 SQL 或 SQL 函数时，标记为 “Trusted”。
  - Benchmarks：作者为题目提供标准 SQL，按结果集比对打分；建议每个问题准备 2–4 种问法；没有 SQL 答案的题目人工评审。
  - 来源：[Genie concepts](https://docs.databricks.com/aws/en/genie/concepts)；[Genie benchmarks](https://docs.databricks.com/aws/en/genie/benchmarks)
- **Snowflake Cortex Analyst / Semantic Views**
  - Verified queries（问题加正确 SQL）用于引导 SQL 生成，本身不是权限层。
  - 自动建议的 verified queries 来自“创建语义模型的角色”能看到的查询历史，共享时要注意越权。
  - 来源：[Snowflake release note 2026-04-05](https://docs.snowflake.com/en/release-notes/2026/other/2026-04-05-semantic-views-verified-queries)；[Cortex Analyst docs](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-analyst?lang=ja)
  - 准确率按客户自己的 verified queries 执行比对计算，是“每个客户自己的指标”，不是跨厂商可比的数字。— [Cortex Analyst evaluations](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-analyst-evaluations)
  - 另有 “Semantic View Autopilot”，用 AI 自动生成语义模型。— [Snowflake blog](https://www.snowflake.com/en/blog/semantic-view-autopilot/?lang=de)
- **ThoughtSpot Spotter**：有清单引用厂商自测的 BIRD 82.8%，但 ThoughtSpot 官方没有公布 Spotter 准确率。ThoughtSpot 表示，要达到 90%+ 需要成熟、精心维护的 Worksheet。**Power BI Copilot**：依赖语义模型，需要付费 Fabric 容量，没有独立准确率数据。**Looker Conversational Analytics**：基于 LookML Explores，没有找到准确率数据。— [Querio 汇总（二手）](https://querio.ai/articles/ai-analytics-platforms-tested-on-real-warehouses)；[Basedash](https://www.basedash.com/blog/bi-ai-assistant-requirements-data-sources-models-and-plans-2026)
- **Gartner**
  - 《Hype Cycle for Analytics and BI, 2026》（2026-07-02）列出三大趋势：D&A 平台融合、semantics at the core、agentic analytics 进一步扩展。— [Gartner 摘要](https://www.gartner.com/en/documents/8089065)
  - Gartner 预测类材料认为，可规模化的 agentic analytics 需要语义层与 MCP 配合，来提供一致性和治理。— [CData 转载的 Gartner Predicts 2026](https://www.cdata.com/resources/predicts-2026-ai-agents-mcp-governance-transforming-analytics)
  - 《Hype Cycle for Agentic AI 2026》认为炒作快于实际进展。— [Gartner 文章](https://www.gartner.com/en/articles/hype-cycle-for-agentic-ai.html)

### Inferences（推断/假设：基于上方引用的推理，非来源直接结论）
- 对“统一指标/标签 + 即席查询”这样的 SaaS 来说，指标平台本身就是 AI 的护城河。推荐的主路径是 NL → 指标 DSL（MQL：指标 + 维度 + 过滤 + 时间粒度）→ 编译器生成 SQL。即席查询保留 Text-to-SQL 作为兜底，结果 UI 要明确标注“可信/已认证口径”和“探索性生成”两种状态。
- 语义层还能降低成本和延迟：dbt 数据显示，语义层不需要高推理强度，也不需要把整个 schema 塞进上下文。
- “准确率 100%”这类说法只覆盖 DSL→SQL 的编译环节。端到端准确率的瓶颈在意图到 DSL 的映射，以及语义层的覆盖率，产品需要能度量并提升这两项。

### Gaps
- Looker+Gemini、Tableau Pulse/Agent、Cube AI API、AtScale 的公开准确率：本轮没有检索到可靠数据。
- Snowflake 语义视图的权限语义：文档存在冲突（见第 5 节）。

---

## 3. 中国厂商产品：主张、定价、案例

### Takeaway
国内 ChatBI 和 Data Agent 已从“问数”演进到“问数 + 归因 + 报告 + 场景 Agent”。技术路线分成两类：
- **指标语义层路线（NL2MQL2SQL）**：数势 SwiftAgent、Aloudata Agent、衡石、Kyligence、帆软 FineChatBI（指标中心）。宣传准确率 90% 到“100%”，均为厂商口径。
- **NL2SQL / NL2DSL 混合路线**：阿里 Quick BI 智能小Q、DataWorks、腾讯云、网易有数等大厂。

公开定价很少。能查到的有：阿里 DataWorks Data Agent（Credits 制，¥69 至 ¥1,490/席位/月）、Quick BI（按用户数，100 用户起，智能问数为增值模块）、火山 DataWind 海外版（基础服务 2.3 万美元/年，知识类增值服务 8 万美元/年）。

### Cited Findings
**数势科技 SwiftAgent**
- 核心路线：用指标语义层替代直接 NL2SQL，即 NL2MQL2SQL。
- 宣传准确率：媒体称数据分析准确率 98%+，限定场景查询准确率 95%+，依托语义层“接近 100%”。获奖材料称在语义层上训练后准确率高于 99%。
- 某城商行案例验收：意图识别率 >98%，复杂任务规划准确率 >95%。
- 以上均为厂商自述，测试条件没有公开。
- 来源：[新浪科技 2024-07](https://finance.sina.com.cn/tech/roll/2024-07-31/doc-incfzpyz8960169.shtml)；[数势官网](https://digitforce.com/newsinfo/611/)；[城商行案例](https://www.eet-china.com/mp/a404009.html)；[InfoQ](https://www.infoq.cn/article/b7audwocgjrth7hbiuqj)

**Aloudata Agent**
- 基于 Aloudata CAN 指标平台的 NoETL 语义编织，走 NL2MQL2SQL 路线。宣称 SQL 生成准确率“100%”，把结果从“概率生成”变为“确定性构建”。注意这里的“100%”只指 MQL→SQL 环节。
- 中交一公局案例（厂商披露）：业务人员可自助完成约 80% 的查询需求，决策响应提速 90%，跨部门沟通成本降低 30%。
- 来源：[阿里云开发者社区 Aloudata 系列文章](https://developer.aliyun.com/article/1691340)；[语义编织](https://developer.aliyun.com/article/1692084)；[Agent 升级](https://developer.aliyun.com/article/1731591)
- 厂商还发文论证：重语义建模反而是最省钱的选择（降低 token 消耗和返工），以及敏感数据防护方案。— [隐形账单](https://developer.aliyun.com/article/1696146)；[敏感数据防护](https://developer.aliyun.com/article/1706311)

**阿里云 Quick BI 智能小Q（瓴羊）**
- 功能：智能问数、智能搭建、智能洞察，支持多轮问答，取数过程可验证。问数是增值模块，需另购。英文国际站文档称，目前问数模块只在中国香港、马来西亚、新加坡站点支持（国内站情况需另查）。— [Quick BI 文档](https://help.aliyun.com/zh/quick-bi/product-overview/intelligentq)
- 架构从 NL2DSL 演进到 NL2SQL2DSL，再到混合模型。底层基于通义千问微调，宣称在 Spider/BIRD 达到 SOTA（没有给出具体分数）。是首批通过信通院“大模型驱动的智能分析工具”评测的产品之一。— [阿里云开发者 2026 BI 盘点](https://developer.aliyun.com/article/1707391)；[阿里云开发者](https://developer.aliyun.com/article/1667372)
- 定价：按实际使用用户数购买，100 用户起，可按需增购；AIPro 首月赠送 12.5 万 Credits。— [瓴羊知识站](https://guide.lydaasai.com/ByDKSczr/)

**阿里云 DataWorks Data Agent / Copilot**
- 按量付费为必选项：模型按输入/输出 token 计费，沙箱按分钟，联网搜索 ¥0.012/次。统一折算为 Credits，单价 ¥0.05/Credit。
- Credit Plan 档位：

  | 档位 | 价格 | 每月 Credits |
  |---|---|---|
  | 体验版 | 免费 | 100 |
  | 个人版 | ¥69/月 | 1,500 |
  | 团队版 | ¥149/席位/月 | 3,500 |
  | 团队高级版 | ¥1,490/席位/月 | 35,000 |

- 额度当月清零。模型访问控制、企业级知识库、操作审计只在标准版及以上提供。自 2026-09-18 起，功能范围由 DataWorks 版本决定，席位只用来分配 Credits。
- 来源：[DataWorks Data Agent 计费](https://help.aliyun.com/zh/dataworks/dataworks-data-agent-agent-billing)

**火山引擎 DataAgent / DataWind（BytePlus 海外版）**
- DataAgent 包含智能分析 Agent、智能营销 Agent、用户研究 Agent 等。数据查询 Agent 可以单独购买，也可以与 DataWind 集成。— [BytePlus DataAgent](https://docs.byteplus.com/en/docs/dataagent/What_is_the_DataAgent_Solution)；[火山引擎计费目录](https://www.volcengine.com/docs/85637/1795138)
- BytePlus DataWind 定价（2026-06-03 生效，美元）：基础服务（数据探查 SaaS）$23,000/年或 $1,916.67/月；知识类增值服务 $80,000/年或 $6,666.67/月；基础服务共有 5 个版本。国内人民币价格没有查到。— [BytePlus DataWind Billing](https://docs.byteplus.com/ko/docs/DataWind/Billing_for_BytePlus_Product_and_Service)
- “智能圈选”（Smart Segmentation）支持用业务语言描述人群，例如“近 90 天交易 >15 次、资产 >20 万的 25–45 岁个人投资者”。— [BytePlus Smart Segmentation](https://docs.byteplus.com/docs/dataagent/Overview_of_Smart_Segementation)

**其他厂商**
- **帆软 FineChatBI**：基于指标中心加大模型，依托帆软的报表体系。有横评认为它属于“NL2SQL + 语义层增强”，准确率天花板约 85%。这是单篇营销博客的说法，未经核实。— [cnblogs 横评](https://www.cnblogs.com/keji-jiaodian/p/22795874)
- **观远**：零售行业模板丰富。— [同上](https://www.cnblogs.com/keji-jiaodian/p/22795874)
- **衡石 HENGSHI SENSE 5.3（2024-11）**：优化了 ChatBI，走指标语义层路线，强调私有化。CEO 称在业务域相对闭合的场景中，准确率可达约 90%。— [衡石](https://www.bilibili.com/read/cv39781041)；[新浪：四条技术路线](https://cj.sina.com.cn/articles/view/7761307018/1ce9c258a00101m4wp)
- **网易有数 ChatBI**：嵌入数据中台，在行列级权限、脱敏、血缘方面有特色。— [36Kr 实测（2023）](https://www.36kr.com/p/2448810827636611)；[新浪](https://cj.sina.com.cn/articles/view/7761307018/1ce9c258a00101m4wp)
- **Kyligence**：较早推出基于 ChatGPT 的 Kyligence Copilot。Kyligence Zen 是建在语义层上的 AI 增强指标平台。— [36Kr（2023）](https://www.36kr.com/p/2448810827636611)
- **腾讯云 ChatBI**：可接入多种模型，过程代码可查看，支持本地化部署。腾讯在 Spider 2.0-Lite 以“天穹 Data Agent + GLM 5.2”排名第一（76.23）。— [腾讯云开发者](https://cloud.tencent.com/developer/article/2595366)；[Spider 2.0](https://spider2-sql.github.io/)
- **百度 Sugar BI**：智能问数可以私有部署到企业局域网。— [新浪](https://cj.sina.com.cn/articles/view/7761307018/1ce9c258a00101m4wp)
- 行业观点：单纯“ChatBI 问数”是伪需求，业务要的是从问数到归因、决策的闭环；2026 年的选型强调可信、端到端闭环、场景助手三项能力。— [Aloudata：ChatBI 是个伪需求](https://developer.aliyun.com/article/1731593)；[Data Agent 选型指南](https://developer.aliyun.com/article/1691340)；[瓴羊：从智能问数到自动归因](https://guide.lydaasai.com/ByDKSczr/)

### Inferences（推断/假设：基于上方引用的推理，非来源直接结论）
- 国内 To B 的主流叙事是“指标语义层 + NL2MQL + 场景 Agent”。差异化点：
  1. 指标、标签、目录三者打通形成统一语义底座（指标平台厂商只有指标，BI 厂商只有数据集）；
  2. 权限和脱敏能穿透到问数结果；
  3. 能交付可验证的准确率评测。
- 定价可参考阿里的“席位 + Credits 按量”混合模式。原因是 LLM 成本随用量线性增长，纯席位制有亏损风险。

### Gaps
- 公开标价和独立准确率测评没有找到的产品：数势、Aloudata、帆软、观远、网易有数、腾讯云 ChatBI、Kyligence、衡石、百度 Sugar BI。这些多为项目制或私有化报价。
- 火山引擎国内人民币定价：没有查到。
- 信通院“大模型驱动的智能分析工具”评测的具体指标：没有获取到。

---

## 4. Data Agent 与协议：MCP、Agentic Analytics、自然语言圈人、AI 目录治理

### Takeaway
MCP 已经成为数据平台向 Agent 开放能力的事实标准：
- Snowflake 托管 MCP（2025-10 预览，走 RBAC 和 OAuth）；
- DataHub MCP（托管版和自托管版，写操作需显式开启）；
- dbt MCP（开源，60+ 工具）。

目录侧的 AI 能力已经普遍化，包括自动生成描述、PII 分类、术语和标签起草。共识是“AI 出草稿，人工确认”。Databricks 明确说明，生成描述用的模型不应用于 PII 分类，PII 分类由专门的 Agentic 分类功能承担。

### Cited Findings
**MCP**
- Snowflake-managed MCP server 于 2025-10-02 进入预览。Agent 可以在不另行部署基础设施的情况下访问 Snowflake 数据，MCP server 和其中的工具都受 RBAC 控制，支持 OAuth 2.0。— [Snowflake release note](https://docs.snowflake.com/release-notes/2025/other/2025-10-02-mcp-server)；[Snowflake blog](https://snowflake.com/en/blog/managed-mcp-servers-secure-data-agents/)；[文档](https://docs.snowflake.com/user-guide/snowflake-cortex/cortex-agents-mcp)
- DataHub MCP Server 让 Agent 直接访问元数据，有 DataHub Cloud 托管版和 Core 自托管版。写操作工具需要设置 `TOOLS_IS_MUTATION_ENABLED=true` 才开启（mcp-server-datahub v0.5.0+）。DataHub 还发布了 “Context Platform”。— [DataHub MCP 文档](https://docs.datahub.com/docs/features/feature-guides/mcp)；[DataHub Context Platform](https://datahub.com/?p=14496)
- dbt-labs/dbt-mcp（Apache 2.0）有 60+ 工具。这是二手数据，以仓库为准。— [dev.to 汇总](https://dev.to/grove_chatforest/data-pipeline-etl-mcp-servers-airflow-dbt-kafka-snowflake-databricks-airbyte-and-more-8g8)

**AI for Catalog / 治理**
- Databricks Unity Catalog 的 AI-generated comments 由 LLM 生成。官方强烈建议人工审核，并明确说明该模型不应用于 PII 列识别等数据分类任务。— [Databricks AI comments](https://docs.databricks.com/aws/en/comments/ai-comments)
- Unity Catalog Data Classification 用 Agentic AI 规模化识别并标记 PII，新建的表和列会自动覆盖。后续更新使扫描成本最多降低 75%。— [Databricks blog](https://www.databricks.com/blog/find-sensitive-data-scale-data-classification-unity-catalog)
- Databricks 内部 LogSentinel（2026-03）用 LLM 做列级分类，给 PII 和敏感数据打标，标签漂移时自动开修复工单。— [Databricks LogSentinel](https://www.databricks.com/blog/logsentinel-how-databricks-uses-databricks-llm-powered-pii-detection-and-governance)
- Atlan：Agent 结合 schema、样本数据模式和血缘上下文，对资产按领域、敏感度、类型、用途分类，输出作为草稿；Context Agents 起草描述、术语和分类。这是厂商宣传。— [Atlan AI agents for catalog](https://atlan.com/know/ai-agents-for-data-catalog/)；[Atlan AI data catalog](https://atlan.com/ai-data-catalog/)

**自然语言圈人 / 标签**
- 火山 BytePlus DataAgent 智能圈选支持用业务语言描述人群条件（年龄、交易次数、资产、时间窗）。— [BytePlus Smart Segmentation](https://docs.byteplus.com/docs/dataagent/Overview_of_Smart_Segementation)
- 学术研究：把营销人员的自然语言需求转换成带 AND/OR 逻辑的结构化定向条件。— [arXiv 2401.04319](https://arxiv.org/pdf/2401.04319v2.pdf)
- Adobe Experience Platform AI Assistant 支持用自然语言估算受众规模和查询倾向分。— [Adobe Experience League](https://experienceleague.adobe.com/zh-hans/docs/experience-platform/ai-assistant/new-features/natural-language)

**Agentic analytics**
- 国内厂商把“智能问数 → 自动归因 → 洞察报告”作为 2026 年的主卖点。— [瓴羊](https://guide.lydaasai.com/ByDKSczr/)；[阿里云开发者 2026 盘点](https://developer.aliyun.com/article/1707391)
- Databricks 推出 Genie Agents 和 Genie One，强调 curated Agent 加受治理的上下文。— [Databricks](https://www.databricks.com/en/blog/introducing-genie-one-genie-ontology-and-genie-agents)
- Spider 2.0-DBT 的 code agent 任务最高 65.6%，说明 AI 自动做数据转换和建模仍不成熟。— [Spider 2.0](https://spider2-sql.github.io/)

### Inferences（推断/假设：基于上方引用的推理，非来源直接结论）
- 产品设计建议：
  - 把“统一指标/标签/目录”封装成一个 MCP server，提供 `search_metadata`、`query_metric`、`create_segment(dsl)`、`explain_lineage` 等工具。这样既能服务自家 Agent，也能接入客户自己的 Agent（Claude、Dify、Coze 等）。
  - 写操作（建标签、建人群、改描述）默认关闭，必须经过审批流。
- 自然语言圈人应输出结构化标签 DSL（标签 + 规则 + 时间窗），再交给标签引擎执行，而不是让 LLM 直接生成 SQL。像“高价值流失风险”这类模糊词，应映射到已有标签或模型分，映射不到就发起澄清，并在 UI 上展示规则树供人确认。
- AI 目录能力优先级建议：自动描述和术语推荐（低风险、高价值）> 血缘问答 > PII 分类（需要专门的规则加模型，并且要有人工复核）。

### Gaps
- AI SQL 优化（改写、索引建议）的产品化证据：本轮只找到 BIRD-Critic 这一个评测基准，没有找到商用产品数据。
- 神策等国内 CDP 的大模型圈人能力：没有检索到。
- 多步归因和异常检测 Agent 的准确率评测：没有找到公开数据。

---

## 5. 架构与风险：幻觉控制、权限感知、评测、人机确认、成本、国内私有化与备案

### Takeaway
企业级 ChatBI 的可信性主要取决于五件事：
1. 语义层或可信资产约束生成；
2. 生成的查询以“用户身份”执行，使行列权限和脱敏生效；
3. 维护客户专属评测集，并持续回归；
4. 展示生成逻辑供人确认；
5. 成本分层，控制推理强度和上下文长度。

国内对外提供生成式 AI 服务时，自研模型要做“备案”，调用已备案模型 API 的应用要做“登记”，并需公示模型名称和备案号。截至 2026-08-31，全国已备案 1,112 款，已登记 731 款。

### Cited Findings
**幻觉控制与失败方式**
- 语义层在问题超出范围时报错，不返回无效数据；Text-to-SQL 则可能返回看起来合理但错误的数字。— [dbt](https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026)
- 语义层压制了 Text-to-SQL 的主要错误类型，原因是改变了让模型做的任务，而不是让模型变得更强。— [arXiv 2604.25149](https://arxiv.org/abs/2604.25149)
- Databricks Genie 对复用参数化示例 SQL 的回答标记 “Trusted”，用于区分可信回答和自由生成。— [Genie concepts](https://docs.databricks.com/aws/en/genie/concepts)

**权限感知**
- Cortex Analyst 与 Snowflake RBAC 完全集成，生成并执行的 SQL 遵守既有访问控制。底层表可以挂行访问策略和动态脱敏。— [Cortex Analyst docs](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-analyst?lang=ja)；[Semantic view best practices](https://docs.snowflake.com/en/user-guide/views-semantic/best-practices-dev)
- 文档之间存在冲突：一处说语义视图使用 owner's rights，用户无需底层表权限；另一处说 Cortex Analyst 执行查询的角色需要同时拥有语义视图和底层表的 SELECT 权限。说明“语义层 + 权限”的语义很容易设计得含糊。— 同上两份文档
- 自动建议的 verified queries 来自创建者角色能看到的查询历史，可能把创建者可见的数据（例如 SQL 里写死的字面量）泄露给其他用户。— [Snowflake docs](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-analyst?lang=ja)
- 网易有数 ChatBI 的卖点之一是行列级权限、脱敏和血缘。— [新浪](https://cj.sina.com.cn/articles/view/7761307018/1ce9c258a00101m4wp)
- DataWorks 只在标准版及以上提供模型访问控制、企业知识库和操作审计。— [DataWorks 计费](https://help.aliyun.com/zh/dataworks/dataworks-data-agent-agent-billing)

**评测**
- Genie benchmarks：作者为题目提供标准 SQL 并按结果集比对，每个问题准备 2–4 种问法。— [Genie benchmarks](https://docs.databricks.com/aws/en/genie/benchmarks)
- Cortex Analyst evaluations：执行生成的 SQL，与 verified queries 的结果对比。— [Snowflake](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-analyst-evaluations)
- 公开基准有 50%–60% 标注错误，排名不稳定。— [arXiv 2601.08778](https://arxiv.org/abs/2601.08778)
- 用 SMT 形式化验证来评估 Text-to-SQL 评测本身的可靠性：SpotIt。— [arXiv 2510.26840](https://arxiv.org/pdf/2510.26840)

**成本与延迟**
- dbt 测试中，GPT 的 xhigh 推理平均每次查询 20 秒以上，high 约 8 秒，准确率无明显差别。全 schema 塞进上下文的做法在大库上不可行。— [dbt](https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026)
- 阿里 DataWorks 按 token 和沙箱分钟折算 Credits（¥0.05/Credit），可以作为 SaaS 计价参照。— [DataWorks 计费](https://help.aliyun.com/zh/dataworks/dataworks-data-agent-agent-billing)
- Databricks 数据分类更新后扫描成本最多降 75%，说明对全量资产跑 LLM 的成本需要专门优化。— [Databricks](https://www.databricks.com/blog/find-sensitive-data-scale-data-classification-unity-catalog)
- 有论文提出面向嵌套企业 schema、考虑成本的 NL2SQL Agent 架构。— [arXiv 2609.04641](https://arxiv.org/pdf/2609.04641)

**国内私有化模型与合规**
- 备案数量：2026 年 7–8 月新增备案 124 款、登记 133 款。截至 2026-08-31，累计备案 1,112 款，登记 731 款。截至 2026-02-28 为备案 796 款、登记 481 款。— [网信办 2026-01/02 公告](https://www.cac.gov.cn/2026-03/17/c_1775482074695536.htm)；[新浪：7–8 月公告](https://finance.sina.com.cn/roll/2026-09-14/doc-iniruxuu7262663.shtml)；[中证报：1112 款](https://jnzstatic.cs.com.cn/zzb/htmlInfo/133252.html)
- 分工：自研模型对外提供服务的走国家网信办“备案”；通过 API 等方式直接调用已备案模型能力形成应用的，由地方网信办“登记”。已上线的应用要在显著位置公示所用模型名称、备案号或上线编号。— [简神律所解读](https://jianshenlaw.com/articles/generative-ai-filing-data-2026-jul-aug/)；[极欧互联](https://www.jiougeo.com/news/239)
- 地方数据：北京累计备案 319 款（2026-09-24）。— [腾讯云汇总](https://cloud.tencent.com/developer/article/2753585?policyId=1004)
- 国产模型已用于企业级 Text-to-SQL：腾讯以 GLM 5.2 登顶 Spider 2.0-Lite；Quick BI 基于通义千问微调；OmniSQL 开源权重基于 Qwen 系列。— [Spider 2.0](https://spider2-sql.github.io/)；[阿里云开发者](https://developer.aliyun.com/article/1707391)；[OmniSQL](https://huggingface.co/seeklhy/OmniSQL-32B)

### Inferences（推断/假设：基于上方引用的推理，非来源直接结论）
- **参考架构（建议）**
  1. 意图路由：分到指标问数、标签圈人、目录问答、即席 SQL 四类。
  2. 语义检索：在指标、标签、表、列、术语、历史 SQL 上做 RAG，检索前先按用户权限过滤元数据，让用户看不到的表和指标不进入上下文。
  3. 生成：优先生成 MQL 或标签 DSL，生成不了再回落到 SQL。
  4. 校验：做静态检查、试运行或 EXPLAIN，并控制成本上限。
  5. 执行：用终端用户身份执行，下推行列权限和脱敏。
  6. 解释：用自然语言解释口径，同时展示 DSL/SQL，让用户确认或修改。
  7. 反馈：用户确认的问答沉淀为 verified queries 或 few-shot，并加入评测集。
- **SaaS 版与私有化版的差异**
  - SaaS 版可以调用已备案的大模型 API，但应用本身要做地方登记并公示模型信息。
  - 私有化版交付时，模型和数据都在客户内网，客户内部使用场景是否需要备案，要视是否“向公众提供服务”而定。本轮没有找到权威结论，需要法务确认。
  - 两种部署都应支持 DeepSeek、Qwen、GLM 等可替换的模型网关。
- **成本控制**：语义层路线可以减少上下文长度和推理强度；小模型（如 OmniSQL 7B/32B 的同类模型）负责 SQL 生成，大模型负责规划和解释；按 Credits 计量计费。

### Gaps
- 企业内部私有化部署（不面向公众）是否需要生成式 AI 备案或登记：本轮没有找到权威法规解读。
- DeepSeek、Qwen、GLM 在 Text-to-SQL 上的直接对比成绩：没有找到。
- 权限感知 RAG 的公开最佳实践或论文：没有专门检索到，只有 Snowflake 的文档证据。
- 人机确认（HITL）对准确率和采用率影响的量化数据：没有找到。

---

## 6. 专家做法与设计取舍（按能力拆解：共识、分歧、取舍、坑点）

### Takeaway
领先产品和资深实践者有一个共识：可信度要靠受治理的上下文（语义层、可信示例、受控 join 路径）来保证，并且要“少工具、多固定步骤”。单靠更强的模型、更开放的 Agent 达不到。分歧主要在三点：语义层要做多重（重建模派 vs 轻量 markdown 或宽表派），Text-to-SQL 兜底放得多开，以及语义层的权限按谁的身份执行。实践者反复警告的头号坑是：SQL 能跑通、结果看似合理，但答案是错的（执行准确 ≠ 语义准确）。

### Cited Findings

**6.1 问数主路径：语义层优先 vs Text-to-SQL**
- 共识：问题落在语义层范围内时走语义层，否则回落 Text-to-SQL。路由顺序为“先看语义层能否答 → 再看小改模型能否补上 → 最后用 Text-to-SQL”。KPI、董事会、审计类问题只走语义层。— [dbt 2026](https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026)
- 国内路线划分：“语义层/指标体系”路线在既有指标范围内回答相对稳健，以门禁校验抑制幻觉，并能自动派生同环比，代价是前期要建指标体系，适合口径争议已影响决策的中大型企业。“云上数据栈”路线见效快，但问题范围容易被数据集或宽表框住，例如字节 Data Agent 的能力边界取决于宽表覆盖度。“NL2SQL/Data Agent”路线可直连数仓，跨数据源。— [新浪财经：智能问数四条技术路线](https://cj.sina.com.cn/articles/view/7761307018/1ce9c258a00101m4wp)
- 分歧：语义层要做多重？
  - 重建模派：dbt 用 MetricFlow 建模，补了 3 个模型才覆盖所有问题。Aloudata 认为重语义建模反而最省钱。— [dbt](https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026)；[Aloudata](https://developer.aliyun.com/article/1696146)
  - 轻量派：只用 4KB markdown 语义说明就提升 17–23pp。— [arXiv 2604.25149](https://arxiv.org/abs/2604.25149)
  - Genie：用 Agent 级 knowledge store（描述、同义词、join、SQL 表达式），不改中心元数据。— [Genie concepts](https://docs.databricks.com/aws/en/genie/concepts)
- 取舍：语义层带来一致性、可溯源和较低的推理成本，代价是覆盖率和建模工作量。多跳问题在 MetricFlow 上得 0%，需要追加建模。— [dbt](https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026)
- 坑点：“100% 准确”只是 MQL→SQL 编译环节的准确，端到端还取决于意图映射。— [Aloudata 文章](https://developer.aliyun.com/article/1691340)（厂商自述）
- 坑点：同一指标必须在 ChatBI、驾驶舱、报表、订阅邮件里给出同一个数字，口径应集中定义在一处。— 来源为一篇 ChatBI 实践文章，出自同一批搜索结果（候选：[woshipm](https://www.woshipm.com/ai/6349595.html)、[CSDN](https://gitcode.csdn.net/6a15016f10ee7a33f2751f0c.html)）。具体是哪一篇未核实，原文未能打开

**6.2 上下文与元数据接入（Grounding）**
- 共识：不要只喂原始 DDL。要显式提供表关系和允许的 join 路径、列提示，以及反映真实用法的示例查询，并预先选出相关表。— [Google Cloud 技术博客（经 Bytebase 汇总）](https://cloud.google.com/blog/products/databases/techniques-for-improving-text-to-sql)；[Bytebase](https://www.bytebase.com/blog/enterprise-text-to-sql/)
- LinkedIn 的做法：把 schema、文档、查询日志、公司黑话构建成知识图谱，并用一个 researcher agent 修正表名和列名幻觉。— [arXiv 2507.14372](https://arxiv.org/html/2507.14372v1)
- 坑点：原始数据里常见同义字段重复、注释质量不稳定、同一指标在不同链路口径不一，会导致 SQL 漂移。— 来源为同一批搜索结果中的一篇 CSDN 实践文章，具体 URL 未核实（候选：[CSDN](https://damodev.csdn.net/6a5d9d93662f9a54cb910619.html)）。另见 [woshipm](https://www.woshipm.com/ai/6349595.html)，该文主张“执行准确 ≠ 语义准确”，例如 SQL 能跑通，但漏掉了退款或未确认订单
- 坑点：全 schema 塞进上下文在大库上不可行。— [dbt](https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026)
- 取舍：Agent 自主探索 schema（AutoLink、ReFoRCE）适合未知的大 schema，但步数多、成本高、行为难预测；预置知识则需要维护成本。— [AutoLink](https://arxiv.org/pdf/2511.17190)；[ReFoRCE](https://arxiv.org/pdf/2502.00675)；[OpenAI 内部 data agent](https://openai.com/index/inside-our-in-house-data-agent/)（经 Bytebase 汇总）

**6.3 Agent 编排：开放 vs 受控**
- 共识趋势：做减法。Vercel 删掉约 80% 的 Agent 工具，换来更低的灵活性和更好的可推理性。OpenAI 内部 data agent 收窄范围、减少路径、增加固定步骤，因为路径多会导致不可预测、难调试，相似问题生成不同 SQL。— [Vercel](https://vercel.com/blog/we-removed-80-percent-of-our-agents-tools)；[OpenAI](https://openai.com/index/inside-our-in-house-data-agent/)（均经 [Bytebase](https://www.bytebase.com/blog/enterprise-text-to-sql/) 汇总，原文未直接阅读）
- Databricks 也强调 curated Genie Agents 加受治理的上下文，而不是通用 Agent 面对全库。— [Databricks Genie One](https://databricks.com/blog/genie-one-accuracy-why-curated-agents-need-governed-context)
- 分歧：通用 Agent（a-Interact 式自主规划）在 BIRD-Interact 上成绩反而高于按协议对话（GPT-5：17.00% vs 8.67%），说明自主性有价值，但两者绝对值都很低。— [BIRD-Interact](https://arxiv.org/abs/2510.05318v2)
- 坑点：单轮问答价值有限。长期价值在于拆解复杂问题、跨域归因、沉淀分析经验。— [新浪财经](https://cj.sina.com.cn/articles/view/7761307018/1ce9c258a00101m4wp)

**6.4 歧义处理与人机确认（HITL）**
- 共识：要把歧义当成一等问题处理，常见来源是聚合规则、过滤范围、指标定义。Oracle 的 SOMA-SQL 通过向数据库发定向探测查询，在多种 SQL 解释之间做选择。— [Oracle OCI 博客](https://blogs.oracle.com/cloud-infrastructure/oci-gen-ai-tops-spider-2-lite)（经搜索摘要）
- 研究证据：系统通常能发现“有歧义”，但难以定位并解决 schema 层面的具体歧义来源；单个问题往往同时含有多个交互的歧义源（列和取值），多数基准没有覆盖这一点（CLARITY，ACL 2026 Industry）。— [ACL 2026 industry.86](https://aclanthology.org/2026.acl-industry.86.pdf)
- 透明度共识：用户需要看到生成的 SQL，理解结果是怎么来的。“看起来合理但略有偏差”的结果最伤分析师的信任。— [Hex](https://hex.tech/blog/bitter-lessons-building-ai-in-hex-product-management/)（经 Bytebase 汇总）
- 可信标记：Genie 对复用参数化示例 SQL 的回答标 “Trusted”。— [Genie](https://docs.databricks.com/aws/en/genie/concepts)
- 坑点：演示阶段看“答得快”，生产阶段看口径一致、权限可控、结果可溯。— [新浪财经](https://cj.sina.com.cn/articles/view/7761307018/1ce9c258a00101m4wp)

**6.5 权限与安全**
- 共识：生成的查询必须受既有访问控制约束。Cortex Analyst 与 RBAC 集成，底层表的行访问策略和动态脱敏照常生效。— [Snowflake](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-analyst?lang=ja)
- 共识：默认只读，限制可访问的表和列，对高风险操作加检查，记录“谁问了什么、执行了什么”。约束应内建在查询的构造方式里，不交给模型判断。— [Bytebase](https://www.bytebase.com/blog/enterprise-text-to-sql/)
- 共识：MCP 服务和工具同样受 RBAC 和 OAuth 控制，写操作默认关闭。— [Snowflake MCP](https://snowflake.com/en/blog/managed-mcp-servers-secure-data-agents/)；[DataHub MCP](https://docs.datahub.com/docs/features/feature-guides/mcp)
- 运营与使用分权：按主题划分角色。所有者可以改主题配置、知识库和权限；使用者只能在前台提问。角色映射到 AD 组或组织架构。— [CSDN 实践文章（搜索摘要）](https://aicoding.csdn.net/6a6875aa10ee7a33f29364e9.html)
- 分歧：语义视图按 owner's rights 执行（用户无需底层表权限，体验好、管理集中），还是要求执行角色同时拥有底层表权限（更安全、配置更重）？Snowflake 文档两种说法都有。— [Snowflake best practices](https://docs.snowflake.com/en/user-guide/views-semantic/best-practices-dev)
- 坑点：
  - Agent 跑在权限过大的服务账号下，返回用户本不应看到的数据。— [Educative/Google Cloud 课程（搜索摘要）](https://www.educative.io/courses/forward-deployed-engineer/bigquery-and-text-to-sql)
  - 自动建议的 verified queries 来自创建者可见的查询历史，存在越权暴露风险。— [Snowflake](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-analyst?lang=ja)

**6.6 评测与线上监控**
- 共识：
  - 每个客户或空间维护自己的“问题 + 标准 SQL/结果”评测集，按结果集比对，每题准备多种问法。— [Genie benchmarks](https://docs.databricks.com/aws/en/genie/benchmarks)；[Cortex Analyst evaluations](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-analyst-evaluations)
  - 不要把执行成功当作正确。要检查查询形态，留意缺失的过滤条件和可疑的 join。— [Bytebase](https://www.bytebase.com/blog/enterprise-text-to-sql/)
- 线上监控：推理时通常没有参考 SQL，需要无标准答案的评估方法（STEF）。否则部署后准确率下降无从发现。— [Bytebase 搜索摘要引 STEF](https://arxiv.org/pdf/2604.28049)
- 坑点：
  - 公开基准标注错误率在 50% 以上，排名可能偏移 ±9 位，不能作为选型依据。— [arXiv 2601.08778](https://arxiv.org/abs/2601.08778)
  - 团队没有已知答案的题集，无法衡量准确率。— [Educative](https://www.educative.io/courses/forward-deployed-engineer/bigquery-and-text-to-sql)

**6.7 成本与延迟**
- 共识：提高推理强度在语义层场景下收益很小。xhigh 每次 20 秒以上，high 约 8 秒，准确率无差别；Sonnet 4.6 在该任务上优于 Opus 4.6。— [dbt](https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026)
- 计费设计：阿里 DataWorks 用“按量 Credits（token、沙箱分钟、搜索次数）+ 席位包”，额度当月清零。— [DataWorks 计费](https://help.aliyun.com/zh/dataworks/dataworks-data-agent-agent-billing)
- 火山海外版把“知识类增值服务”单独定价（$80k/年），高于基础服务（$23k/年）。— [BytePlus DataWind](https://docs.byteplus.com/ko/docs/DataWind/Billing_for_BytePlus_Product_and_Service)
- 目录级 LLM 扫描的成本可能很高，Databricks 专门做了最多 75% 的扫描降本。— [Databricks](https://www.databricks.com/blog/find-sensitive-data-scale-data-classification-unity-catalog)

**6.8 AI 目录与分类**
- 共识：AI 出草稿，人工审核。生成描述用的模型不用于 PII 判定，PII 由专门的分类能力负责。— [Databricks AI comments](https://docs.databricks.com/aws/en/comments/ai-comments)；[Atlan](https://atlan.com/know/ai-agents-for-data-catalog/)
- 坑点：缺乏对具体数据资产的深入理解时，生成的描述往往空泛甚至错误。— 来源为一篇实践者文章，出自搜索摘要，具体出处未核实（同批结果含 [Databricks answers](https://answers.databricks.com/llm-automate-data-documentation)、[Atlan](https://atlan.com/ai-powered-data-catalog/)）

**6.9 部署与合规（中国）**
- SaaS 调用已备案模型的应用走地方“登记”，自研模型对外服务走“备案”，并需公示模型名和备案号。— [简神律所](https://jianshenlaw.com/articles/generative-ai-filing-data-2026-jul-aug/)
- 国内厂商普遍把私有化和信创作为卖点，例如百度 Sugar BI 局域网私有部署、腾讯云 ChatBI 本地化部署、北极九章强调信创。— [新浪财经](https://cj.sina.com.cn/articles/view/7761307018/1ce9c258a00101m4wp)

### Inferences（推断/假设：基于上方引用的推理，非来源直接结论）
- 【假设】对本 SaaS，推荐的默认设计取舍：
  - 指标和标签走 DSL（确定性编译）；即席查询走受控 Text-to-SQL（限定在可见表内，带 join 白名单，只读，有成本上限）。
  - 结果分三档展示：“认证口径 / 示例复用 / 探索生成”。
  - 必须在执行前展示口径解释和可编辑的 DSL/SQL。
  - 权限默认采用“调用者身份执行”。如果要支持 owner's rights 的共享语义视图，需显式配置并留审计记录。
- 【假设】AI 层的验收指标应包括：客户自有评测集准确率、语义层覆盖率（可用 DSL 回答的问题占比）、澄清率、用户修改率、单次问答成本和 P95 延迟。只看准确率不够。
- 【假设】“知识/语义建设服务”可以单独定价，参考火山把知识类增值服务单独标价的做法，同时也能覆盖实施成本。

### Gaps
- Uber、Pinterest、LinkedIn 等一手工程博客的准确率数字：本轮没有直接阅读原文。OpenAI、Vercel、Hex、Google 的细节来自 Bytebase 的二手汇总。
- DataFun 等国内一线实践分享：没有检索到具体演讲内容。
- 不同 HITL 设计（先确认后执行 vs 先执行后解释）对采用率的量化对比：没有找到。
