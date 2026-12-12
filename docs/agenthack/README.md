# AgentHack Shanghai 资料包

整理于 2026-12-12 上午（活动当天）。来源是活动公告及其引用的约 30 篇文档和页面，外加对两个活动资料包的阅读。

技术细节都来自读文档，没有实测。文中的「未说明」指文档里查不到，需要现场验证。

## 1. 活动速览

AgentHack Shanghai：基于阿里云 AI 搜索（Elasticsearch 9.4 / Agentic ES）和 Qoder 构建 AI Agent 应用。主办：Elastic 社区、阿里云、Qoder。任务是在 4 小时创作时段内做出可运行、可演示的智能体原型。

- 时间：2026-12-12（周六）10:30–18:00
- 地点：上海徐汇阿里巴巴徐汇滨江园区
- 名额：限额 70 人，个人或组队
- 日程、规则原文、评分和奖品：见 [01-event.md](01-event.md)

## 2. 硬性要求

- **编程工具**：AI Coding 只能用 Qoder（Qoder CN 账号）。其他开发框架、语言和常规调试工具可自选。活动提供 1 个月 Qoder CN 专业版会员。
- **演示站点**：用 Qoder Sites 构建，并提供可访问的网址。
- **交付**：评审开始前交出可演示的成果和访问 / 运行说明；基于已有项目的，要说明本次新增的内容。
- **模型与数据**：可用阿里云服务、通义千问（Qwen）及活动期间可用的其他模型；开源库、公共 API 和合规数据源可用，要遵守速率限制与服务条款。
- **知识产权**归参赛者；须遵守 Elastic 开源社区行为准则。
- 各组件按所选环境的版本、授权和兼容范围使用，不要求在一个作品里集齐所有能力。

## 3. 评分（总分 100）

| 评分维度 | 权重 | 评价重点 |
| --- | --- | --- |
| 技术应用 | 40% | 考察 Qoder 与 Agent 工具有效使用，以及搜索基础设施的实际应用。鼓励展示工具调用、数据写入与检索、上下文组织等完整链路，并说明技术如何改善结果。 |
| 场景价值与创新 | 30% | 合并实用性、创新性与可操作性：目标用户和问题是否明确，方案是否有新意，智能体的输出是否能够帮助用户完成实际任务。 |
| 完成度与演示 | 30% | 合并数据处理、演示叙事与美观度：数据是否可用，核心流程是否跑通，演示是否清楚，界面是否易读易用，作品能否稳定展示。 |

- 技术应用拆成两项：Qoder 与 Agent 工具有效应用 20 分，搜索基础设施有效应用 20 分。
- 使用赛前公布的推荐 Agent 工具并展示有效结果，可在对应技术项内加分；完成搜索接入并改善任务结果，也在对应项内计分。同一成果不重复计分。
- 仅安装工具、部署实例或列出技术名称不计有效应用。
- 三种部署路径按实际效果采用相同评分尺度，选官方推荐的平台本身不得分。
- 评审依据：现场运行效果、作品访问地址、关键调用或检索结果，以及作者对实现过程的说明。
- 奖品：一等奖 1 名、二等奖 2 名、三等奖 5 名；特别奖（限量）单独颁给善用企业上下文解决具体业务问题的作品。

## 4. 搜索基础设施（三选一）

| 方案 | 说明 | 能用到的能力 | 前提 |
| --- | --- | --- | --- |
| 一、阿里云 Elasticsearch 9.4 或 Agentic ES（官方推荐） | 活动提供预配置环境和接入凭据；地域、规格、额度、有效期以赛前环境指引为准 | 取决于拿到的是哪一种，见第 5 节的两条路线 | 赛前环境指引里的连接信息 |
| 二、Elastic Cloud Serverless 试用版 | 自行注册试用 | Agent Builder、Workflows 已正式发布 | Elastic Cloud 账号 |
| 三、自部署 Elasticsearch 9.4 | 自行部署；本地可用 start-local（需要 Docker） | 一个月试用许可证含全部功能，到期回落为 Basic | Docker 或一台服务器 |

活动公告特别说明：选择 Agentic ES 时，应按其 API 兼容范围接入，不默认包含全部 Agent Builder 或 Workflows 能力。

## 5. 两条技术路线

拿到凭据后先确认是哪一种环境，两条路线的能力差别很大。

### 路线 A：阿里云 ES 9.4 商业版实例（带 Kibana）

1. 在实例控制台「AI 服务中心 > 模型管理」取模型 API Key 和接入地址。
2. 在 Kibana 建嵌入连接器（OpenAI 兼容，模型 `ops-text-embedding-002`，任务类型 `text_embedding`）和对话连接器（OpenAI 连接器选「其他（OpenAI 兼容服务）」，模型 `qwen-turbo` / `qwen-plus` / `qwen3-max`，任务类型 `chat_completion`）。
3. 建索引：文本字段用 `copy_to` 写入 `semantic_text` 字段并指定 `inference_id`，向量由 ES 服务端生成；bulk 分块写入。
4. 在 Agent Builder 里对话或建工具；应用通过 `POST /api/agent_builder/converse` 调用 Agent，或用 MCP server `/api/agent_builder/mcp`。
5. 可选 Workflows 做编排。

前提与风险：Agent Builder 要求 ES 9.3.2 以上；Elastic 官方文档写明 Agent Builder 和 Workflows 都需要 Enterprise 订阅，阿里云文档没有说明实例自带哪种许可证，需要现场确认。详见 [02-alicloud-es-agent-builder.md](02-alicloud-es-agent-builder.md)、[03-elastic-agent-builder-workflows.md](03-elastic-agent-builder-workflows.md)。

### 路线 B：Agentic ES Serverless（阿里云 ES Agent 引擎版）

1. 在应用侧调用 embedding 模型生成向量。
2. 用 `PUT /_slice_collection/{name}` 建 Collection，向量存为 `dense_vector`（`bbq_disk`）；单表场景配置 `default_slice`。
3. 用 Bulk 写入，每批 2–5 MiB。
4. 检索用 `retriever.rrf` 融合关键词和向量两路结果，业务过滤写在每一路自己的 `filter` 里。
5. Agent 的工具调用和上下文组织在应用里实现，演示界面用 Qoder Sites。

前提与风险：没有 Kibana、ES|QL、`semantic_text` 和服务端向量；必须自己有 embedding 模型的 API Key，活动是否提供未知。详见 [08-agentic-es-serverless.md](08-agentic-es-serverless.md)。

### 两条路线共同的未知点

- Qoder Sites 站点如何访问外部 Elasticsearch，官方文档没有说明。文档里能确认的只有 Agent 服务的联网取数、站点数据库与存储、Secrets 环境变量，需要赛前实测。见 [06-qoder-sites.md](06-qoder-sites.md)。
- 个人 Free 版 Qoder Sites 只能部署静态网页；要用数据库或 Agent 能力需要更高的套餐。

## 6. 资料索引

| 文件 | 内容 |
| --- | --- |
| [01-event.md](01-event.md) | 日程、参赛规则、评分细则、奖品、官方参考链接 |
| [02-alicloud-es-agent-builder.md](02-alicloud-es-agent-builder.md) | 在阿里云 ES 上开通 Agent Builder 的全流程和坑 |
| [03-elastic-agent-builder-workflows.md](03-elastic-agent-builder-workflows.md) | Elastic 官方文档：Agent Builder API、Workflows、agent-skills，以及 CSDN 四个专栏的文章清单 |
| [04-tutorials.md](04-tutorials.md) | 教程笔记：DeepSeek 接入、哈利波特问答（Agent Builder + Workflow）、自部署安装、EIS、向量搜索概念 |
| [05-data-ingest.md](05-data-ingest.md) | 写入数据：start-local、Python bulk、Qoder 导入 CSV、Agent Builder 实操 |
| [06-qoder-sites.md](06-qoder-sites.md) | Qoder Sites 的创建、发布、访问范围、后端能力，以及 GitHub 参考样例 |
| [07-past-projects.md](07-past-projects.md) | 往期获奖项目（矿物鉴定、景枢、Embodied3D-DataAgent、SRE Alert Copilot、Cal Hacks）的做法和可借鉴的点 |
| [07b-hacknight-beijing.md](07b-hacknight-beijing.md) | Hacknight Beijing 的规则与建议，用 Connectors 把外部数据接进 Agent Builder |
| [08-agentic-es-serverless.md](08-agentic-es-serverless.md) | Agentic ES Serverless 的能力边界、请求示例、配额 |
| [09-agentic-context-plugin.md](09-agentic-context-plugin.md) | 企业上下文引擎插件（Agentic Context）的组成、行为、配置和隐私提醒 |
| [sources/event-article.md](sources/event-article.md) | 活动文章全文 |
| `../../.agents/skills/alibabacloud-elasticsearch-agentic-es-guide/` | 阿里云官方 Skill 原文，Agentic ES 的权威参考（`references/capabilities.json` 是能力白名单） |
| `../../vendor/` | 两个活动资料包的原始 ZIP |

## 7. 现状（2026-12-12 12:10）

- Qoder 工作区已装 Elastic 官方 agent-skills（32 个，含 `kibana-agent-builder`、`kibana-workflows`、`elasticsearch-ingest`、`elasticsearch-esql`）。
- Qoder 已安装 Agentic Context 插件 0.2.4，尚未配置连接。
- Qoder 已安装 Agentic ES 指南 Skill，即 `.agents/skills/` 下这一份。
- 整理资料用的那台 Mac 没有 Docker、Elastic CLI，也没有 ES 相关的环境变量，自部署路线需要先装 Docker。
- 所有接入凭据都还没拿到。

## 8. 待确认清单

1. 活动提供的是阿里云 ES 9.4 商业版实例，还是 Agentic ES Serverless。
2. ES 和 Kibana 的地址、API Key 或用户名密码；Agentic ES 的应用 Endpoint、用户名密码和 IP 白名单。
3. 对话模型和 embedding 模型的 API Key 与接入地址。路线 B 必须自己有 embedding。
4. 企业上下文引擎的服务根地址、工作空间名、业务用户 ID、API Key，以及知识库名称。
5. 赛前公布的推荐 Agent 工具清单：企业上下文引擎、Agentic Search 是否已在 Qoder 应用市场上架。
6. 当前 Qoder 账号的 Qoder Sites 套餐能否使用数据库或 Agent 能力；站点能否访问外部 ES。
7. 作品主题和演示数据。

## 9. 协作

- 代码仓库：`timlincnnuk-web/Super-Effects`（私有）。
- 活动要求参赛代码用 Qoder 编写，用其他 AI 编程工具写参赛代码可能与规则冲突。
