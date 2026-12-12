# Hacknight Beijing 的规则与 Connectors 接入数据

来源：Elastic 中国社区官方博客的四篇文章。来自读文档，未实测。文中【文档N】对应下列来源。

- 文档 1：[Hacknight Beijing：基于阿里云与 Elastic 构建 AI Agents](https://blog.csdn.net/ubuntutouch/article/details/161516826)
- 文档 2：[如何使用 Connectors 接入数据到 Elastic Agent builder 里进行企业搜索](https://blog.csdn.net/ubuntutouch/article/details/170858748)
- 文档 3：[Elastic 开源社区行为准则](https://elasticstack.blog.csdn.net/article/details/161146045)
- 文档 4：[Elastic：开发者上手指南](https://elasticstack.blog.csdn.net/article/details/102728604)

## A. 文章 1：Hacknight Beijing

**活动形式与规则**
- 时间 7/11（周六）11:00–17:30，地点北京朝阳阿里巴巴朝阳科技园 B 区访客中心；4 小时、结果导向的实战开发，非教学性质，无基础教程，现场配导师答疑【文档1】
- 平台三选一：阿里云 Elasticsearch 9.3（官方推荐，预配置 + 专属 Token）；Elastic Cloud Serverless（14 天免费试用，无需信用卡）；自部署集群（建议最新稳定版、含 Skills 功能）【文档1】
- 限额 70 人先到先得；可个人或组队；可从零构建或扩展现有项目；唯一硬性规则是结束前交付可演示成果【文档1】
- 可用技术栈：AI 编程助手（Claude、Cursor、Codex、Copilot、Kiro 等，自备订阅）；Elastic 组件（ES、Kibana、Agent Builder、Workflows、Open Crawler、Semantic Search、Knowledge Base、EIS/Jina Embeddings、ELSER、ES|QL、Beats、Logstash、Elastic Agent）；阿里云与通义千问；开源库与公共 API（须守速率限制与服务条款）【文档1】
- 知识产权归参赛者，第三方代码/数据的许可合规由参赛者自负；须遵守 Elastic 社区行为准则【文档1】

**评分标准**
- 总分 100 分、评审团多维度综合评分；具体维度与分值只以图片形式呈现，文字不可读，各维度及权重「文档未说明」；奖项设置「文档未说明」（文中称近期公示）【文档1】

**参赛项目**
- 本文是赛前活动预告，发布于活动之前，未提及任何实际参赛项目「文档未说明」【文档1】

**主办方建议**
- 强烈建议赛前完成集群环境搭建，把现场时间留给业务逻辑开发【文档1】
- 无 ES 经验者提前阅读《Elastic：开发者上手指南》；参考 GitHub Sample Projects【文档1】
- 携带笔记本、电源适配器；仅在有明确参赛意向时报名并准时出席【文档1】

## B. 文章 2：Connectors 接入数据到 Agent Builder

- 性质说明：Kibana 内置 90+ 连接器，供 Agent 在推理时直接调用外部数据源，无需写集成代码；本文是操作截图教程，连接器是让 workflow 实时拉取数据，并未演示把数据索引进 ES 做全文检索【文档2】
- 步骤 1：在 GitHub Settings 申请个人 API token【文档2】
- 步骤 2：在 Kibana 创建 GitHub 连接器，示例 ID 为 `my-github1`【文档2】
- 步骤 3：编写 workflow（YAML，manual 触发）：`github.searchIssues` 按 repo 拉取全部 issues（示例 perPage 100、仅 page 1）→ `foreach` 逐条 `github.callTool`（`issue_read`/`get_comments`）取评论 → `ai.prompt` 生成解决方案 → `data.set` 输出【文档2】
- 步骤 4：基于 workflow 封装 tool（示例 `github_issue_analyzer1`）【文档2】
- 步骤 5：创建 skill，写明 Description（何时用/不用）与 Instructions；skill 内通过 `platform.core.execute_workflow` 调用，参数 `attachmentId` + `inputs`【文档2】
- 步骤 6：创建 agent，依次添加 tool 与 skill，然后在对话中提问使用【文档2】
- 支持的连接器：文中列出 Gmail、谷歌云端硬盘、谷歌日历、Slack、GitHub、Confluence、PagerDuty、Jira、Salesforce、Datadog、Snowflake，其余以截图呈现「文档未说明」【文档2】
- 注意事项：仓库 owner/name 写死在 workflow 的 `consts` 中，skill 明确不支持创建/更新 issue，也不支持按单个 issue 编号分析；文中未给出权限范围、速率限制、数据同步/索引方式等说明「文档未说明」【文档2】

## C. 文章 3、4

**文档 3《Elastic 开源社区行为准则》**
- 承诺不分年龄、性别、种族、宗教等背景，为所有成员提供积极体验，不容忍任何形式的骚扰与歧视【文档3】
- 适用于所有线上社区空间、成员间私信，以及全部线下活动（含 meetup、培训、workshop）的参与者、演讲者、赞助商与志愿者【文档3】
- 提倡体贴、耐心、尊重、友善、有效沟通、尽早提问；违者可被临时封禁或永久驱逐且不退款，可通过 community@elastic.co 举报【文档3】

**文档 4《Elastic：开发者上手指南》**
- 是什么：刘晓国（Elastic 首席布道师）维护的博客文章总索引，为初学者规划 Elastic Stack 学习路径，自述覆盖面超过一两本书，并持续更新【文档4】
- 主题板块（38 个）：简介与核心概念；安装；存储与索引结构；基础知识（mapping/查询/评分/分片/runtime fields/集群管理）；培训视频；Core Stack（Kibana/Beats/Logstash）；分词器；Aggregations；Painless；Ingest pipeline；安全；Solutions（可观测性/SIEM/Enterprise Search/APM/指标）；通知告警；跨集群与备份；Maps；机器学习；数据丰富与 lookup；监控管理；多语言日志导入；ILM；Canvas；SQL/ES|QL；Graph；数据库同步；认证；许可；Stack 架构（数据管道）；Transforms；初学者 Crash Course；NLP/向量搜索/AI；插件；进阶与集群部署；多语言客户端开发【文档4】
- 与向量搜索 / RAG / Agent Builder / 数据导入直接相关的条目标题（节选）【文档4】：
  - 「Elasticsearch：向量搜索的快速介绍 - 第一部分」「如何在 Elasticsearch 中设置向量搜索 - 第二部分」「Elasticsearch 混合搜索 - Hybrid Search - 第三部分」
  - 「Elasticsearch：dense vector 数据类型及标量量化」「Elasticsearch：使用 semantic_text 简化语义搜索」「Elasticsearch：使用 ELSER v2 进行语义搜索」
  - 「Elasticsearch：什么是检索增强生成 (RAG)？」「Elasticsearch：使用 Elasticsearch 向量搜索及 RAG 来实现 Chatbot」「Playground：在几分钟内使用 Elasticsearch 进行 RAG应用程序实验」
  - 「Elastic AI agent builder 介绍（一）～（五）」「Agent Builder 现已正式发布：在几分钟内发布上下文驱动的 agents」「Elasticsearch：交易搜索 - MCP, AI agent builder，Index search tool」「Elastic MCP 服务器：向任何 AI agent 暴露 Agent Builder 工具」「Elasticsearch：使用 Elastic Workflows 构建自动化」
  - 「Elasticsearch：Connector API 教程 - PG 和 ES 的同步」「Enterprise：如何将自定义数据导入 Elastic Workplace Search - 一个简单的CSV示例」「如何通过 LlamaIndex 将数据导入 Elasticsearch」「Logstash：把 MySQL 数据导入到 Elasticsearch 中」「使用 Node.js Elasticsearch 客户端索引大型 CSV 文件」「Elasticsearch：使用 Open Crawler 和 semantic text 进行语义搜索」

**补充提示**：文档 1 的评分维度和文档 2 的完整连接器清单都在图片里，纯文本抓取读不到，需要看原文截图才能确认。
