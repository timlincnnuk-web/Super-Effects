# 往期获奖项目的技术复盘

来源：Elastic 中国社区官方博客的黑客松专栏文章。来自读文档，未实测。文中【文档N】对应下列来源。

- 文档 1：[用 RRF 融合检索，把矿物鉴定准确率从 36% 拉到 92%](https://blog.csdn.net/ubuntutouch/article/details/162875375)
- 文档 2：[景枢：基于 Elastic AI Agent Builder 的多景区购票智能运维中枢技术解析](https://blog.csdn.net/ubuntutouch/article/details/162874403)
- 文档 3：[Embodied3D-DataAgent：具身机器人 3D 资产全链路数据智能体](https://blog.csdn.net/ubuntutouch/article/details/162876175)
- 文档 4：[SRE Alert Copilot](https://blog.csdn.net/ubuntutouch/article/details/162876455)
- 文档 5：[Cal Hacks 12.0 中最优秀的 Elastic Agent Builder 项目及经验总结](https://blog.csdn.net/ubuntutouch/article/details/155256156)

## A. 文章 1–4 项目

**1. 矿物鉴定（RRF 融合检索）**
- 问题：凭照片与肉眼属性在 98 种矿物中鉴定，单模态检索不准。【文档1】
- ES 用法：一条 `rrf` retriever 融合 BM25、图像 kNN（jina-clip-v2）与硬度区间过滤；生成走 `_inference` 端点调 qwen-plus；检索、生成、评测全在 ES 内。写入方式及 Agent Builder/Workflows/MCP：文档未说明。【文档1】
- 效果：50 题准确率闭卷 36%、图像 48%、BM25 56%、RRF 92%；Top-1 命中 23.9%→53.3%。GitHub 开源可复现，获奖未说明。【文档1】

**2. 景枢**
- 问题：多景区购票平台约 176 万条脱敏 nginx/service 日志的告警与根因分析。【文档2】
- ES 用法：Ingest Pipeline 做脱敏、GeoIP、噪声标记（is_noise）、订单号一致性 hash；索引 nginx_logs、service_logs、runbook_kb（通义千问 text-embedding-v3 向量）；5 条 ES|QL 封装为 Tool；Agent Builder 建 4 个 Agent（技术诊断、业务洞察、风控、总管），模型为通义千问；Workflows 在 9.3 仍是预览，改由总管 Agent 自路由；MCP 暴露 6 个工具，A2A 暴露 Agent；配 Kibana Dashboard/Maps/Alerting。【文档2】
- 效果：定位 payOrder P99 约 6.8s 并给出 P0–P2 处置建议；获奖未说明。【文档2】

**3. Embodied3D-DataAgent**
- 问题：具身机器人 3D 资产分散、检索难、生成与业务数据割裂。【文档3】
- ES 用法：阿里云 ES 9.3 存结构化参数、交互日志、版本及 CLIP 图像/文本/场景向量；Agent Builder 建三个 Agent：混合检索（向量相似 + 结构化过滤）、无匹配时调 Meshy 生成 GLB 并自动取向量、抽参数写回 ES、分析仿真日志后生成新版并标记版本关系。【文档3】
- 所用 LLM、Workflows、MCP、效果数据、获奖：文档未说明。【文档3】

**4. SRE Alert Copilot**
- 问题：SRE 告警根因分析与人工审核闭环。【文档4】
- ES 用法：ES 存日志、指标、告警和向量知识库；Connector 为 Embedding + DeepSeek；Agent Builder 工具含 ES|QL 查询、索引搜索、知识库检索、Workflow 触发、Case 创建；Workflows 编排：告警触发 → 预处理（归一化、去重、拉前后 15 分钟日志）→ ai.agent → human-in-the-loop（approve/reject/correct），修正写回知识索引。MCP 文档未说明。【文档4】
- 效果：仅定义 MTTR、建议采纳率等指标，数值与获奖未说明。【文档4】

## B. 文章 5：Cal Hacks 12.0 复盘

文章是 Elastic（赞助方）官方复盘，没有独立的「评委建议」章节，以下取自「获奖项目」与「我们从开发者中学到的」。【文档5】

- 第一名 AgentOverflow：把「问题—解决方案」存为结构化 JSON，校验后索引到 ES；查找用混合搜索；通过 MCP 把 ES 作为结构化记忆层给 LLM 注入上下文。【文档5】
- 第二名 MarketMind：Yahoo Finance 数据写入多个索引；6 个专业 Agent 各读索引、算领域指标、输出带评分与推理的标准化 JSON；用了复杂 ES|QL；React/Next.js + Chart.js 可视化。【文档5】
- 共同特征（归纳）：切中真实具体痛点；ES 承担结构化数据/记忆层；多 Agent 分工、输出可解释；有可视化。【文档5】
- 建议：LLM 生成 kNN 查询可靠，生成 ES|QL 常混入 SQL，可把 ES|QL 文档以 markdown 提供给 LLM；留意文档中混入的 Serverless 尚不可用函数（FIRST/LAST）；LOOKUP JOIN 需 lookup 模式索引；多数团队导入数据后即可建出能操作数据的 Agent。【文档5】

## C. 可直接借鉴的做法

1. 一条 rrf retriever 融合关键词、向量与结构化过滤，并用闭卷/单路/融合消融对比量化收益。【文档1】
2. 生成走 ES `_inference` 端点，检索与生成同鉴权闭环；固定题集、temperature=0、开源可复现。【文档1】
3. 数据治理前置（脱敏、字段标准化、噪声标记、关联 hash、GeoIP），业务语义写进索引字段。【文档2】
4. 把 ES|QL 封装成小而稳的 Tool，不让模型临时生成查询。【文档2】【文档5】
5. 处置手册向量化并注册为 Tool，让输出从「哪里慢」升级为「怎么处理」。【文档2】【文档4】
6. 告警/Dashboard 作入口，多 Agent 分工后由总管汇总成结构化报告（现象、根因、证据、建议、置信度）。【文档2】【文档4】
7. Workflows 加人工审核节点，反馈写回知识库；不稳时改用总管 Agent 自路由。【文档4】【文档2】
8. MCP 暴露工具、A2A 暴露 Agent，供 Claude/Cursor 等外部客户端调用。【文档2】【文档5】
9. Agent 产出自动加工后写回 ES 并标记版本，形成数据闭环。【文档3】
10. 把 ES|QL 文档喂给 LLM，避免 ES|QL 与 SQL 混写。【文档5】
