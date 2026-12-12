# 活动规则与评分

来源：Elastic 中国社区官方博客的活动文章（2026-11-03 发布），全文见 [sources/event-article.md](sources/event-article.md)。报名页 <https://elastic.huodongxing.com/event/5885527618000> 有滑块验证，未能读取。评分表和奖品来自文章配图，原图在 `images/`。

## 日程（12 月 12 日，上海）

| 时间 | 环节 | 分享人 / 参与者 |
| --- | --- | --- |
| 10:30–10:40 | 开场 | 刘晓国 |
| 10:40–11:00 | 解锁阿里云 AI 搜索新能力 | 张粲宇 |
| 11:00–11:20 | AI Coding 工作坊 | Qoder 研发 |
| 11:20–11:30 | 规则说明、组队与开发准备 | 主持人与全体参与者 |
| 11:30–15:30 | AgentHack 实战开发（4 小时创作时段，含午餐） | 个人 / 团队；导师现场答疑 |
| 15:30–17:45 | 作品演示与评委问答 | 参赛者；刘晓国、张粲宇、Qoder 研发 |
| 17:45–18:00 | 评审汇总与自由交流 | 评委及全体参与者 |
| 18:00 | 颁奖与合影 | 全体参与者 |

路演顺序与单队时长在现场公布。开发阶段有 Qoder 研发与活动导师答疑，提供午餐。

## 参赛规则

- **组队**：个人或团队均可，评判标准聚焦最终交付的产品质量，而非团队规模。
- **项目范围**：可从零构建全新应用，或对现有项目做功能扩展。
- **交付**：使用 Qoder 进行 AI Coding，并在评审开始前交付可演示的成果及访问 / 运行说明；已有项目需说明本次活动完成的新增内容。
- **名额**：限额 70 人。

## 允许使用的工具与技术栈

- **AI 编程工具**：唯一指定 Qoder，使用 Qoder CN 账号参与。其他开发框架、语言和常规调试工具可按项目需要选择。
- **云服务与大模型**：可使用阿里云服务、通义千问（Qwen）及活动期间可用的其他模型和云服务；提前确认账号、调用额度和网络可达性。
- **第三方资源**：开源库、公共 API 及合规数据源，严格遵守速率限制及服务条款。
- **推荐 Agent 工具**：企业上下文引擎（组织和检索企业知识及业务背景）、Agentic Search（补充公开信息与来源）。正式推荐清单以赛前公布为准，只有在 Qoder 应用市场上架并验证一键安装后才纳入推荐。工具是可选项。
- **Elastic 组件**：Agent Builder、MCP、Workflows、Semantic Search 等，按所选环境的版本、授权和兼容范围使用。

## 评分细则（总分 100 分）

![评分表](images/rubric.jpeg)

| 评分维度 | 权重 | 评价重点 |
| --- | --- | --- |
| 技术应用 | 40% | 考察 Qoder 与 Agent 工具有效使用，以及搜索基础设施的实际应用。鼓励展示工具调用、数据写入与检索、上下文组织等完整链路，并说明技术如何改善结果。 |
| 场景价值与创新 | 30% | 合并实用性、创新性与可操作性：目标用户和问题是否明确，方案是否有新意，智能体的输出是否能够帮助用户完成实际任务。 |
| 完成度与演示 | 30% | 合并数据处理、演示叙事与美观度：数据是否可用，核心流程是否跑通，演示是否清楚，界面是否易读易用，作品能否稳定展示。 |

文章对技术项的补充说明：

- Qoder 与 Agent 工具有效应用 20 分，搜索基础设施有效应用 20 分。
- 使用赛前公布的推荐 Agent 工具并展示有效结果，可在对应技术项内加分；实际完成搜索接入并改善任务结果，同样在对应项内计分。
- 仅安装工具、部署实例或列出技术名称不计有效应用；同一成果不重复计分。
- 三种部署路径按实际效果采用相同评分尺度，官方推荐不等于选择该平台即得分。
- 作品未使用某类能力时，可正常参与评审，但不获得相应技术应用分；未上架的推荐工具不影响其他已实现能力的评价。
- 评审依据：现场运行效果、作品访问地址、关键调用或检索结果，以及作者对实现过程的说明。
- 专项奖另按企业上下文应用效果评选，与综合评分分别记录。

## 奖项设置

![奖项设置](images/prizes.jpeg)

| 奖项 | 奖品 | 名额 |
| --- | --- | --- |
| 一等奖 | 阿里云 alloy 设计师款旅行箱 24 寸 | 1 名 |
| 二等奖 | 阿里云 Teeni AI 联名对话智能体套装、阿里云通勤环保双肩包 | 2 名 |
| 三等奖 | 阿里云智聆未来耳机礼盒、阿里云拍拍灯 | 5 名 |
| 特别奖 | Qoder 零钱包、捏捏、贴纸等 | 限量 |

- 特别奖用于善用企业上下文解决具体业务问题的智能体作品。
- 所有参与者获得 1 个月 Qoder CN 专业版会员。
- 实际奖品以最终实物为准。

## 搜索基础设施（三选一）

### 方案一：阿里云 Elasticsearch 9.4 或 Agentic ES（官方推荐）

- 版本：Elasticsearch 9.4；或 Agentic ES（阿里云 Elasticsearch Agent 引擎版）。
- 活动安排预配置环境与接入凭据；开放地域、规格、资源额度及有效期以赛前环境指引为准。
- 选择 Agentic ES 时，应按其 API 兼容范围接入，不默认包含全部 Agent Builder 或 Workflows 能力。
- 产品页：<https://www.aliyun.com/product/bigdata/elasticsearch>
- Agentic ES 产品说明：<https://help.aliyun.com/zh/es/user-guide/what-is-ai-engine-edition>

### 方案二：Elastic Cloud Serverless 试用版

- 访问地址：<https://cloud.elastic.co>；时长、额度与注册要求以官方申请页面为准。
- 模型接入按所选项目支持的 Connectors 和模型服务配置，并提前验证可用性。

### 方案三：自部署 Elasticsearch 集群

- 活动推荐 9.4；使用 Skills 等组件前，确认对应版本、许可和依赖。
- 本地一键部署 start-local：<https://github.com/elastic/start-local>

## 主办方的赛前建议

- 赛前完成所选搜索环境的部署与接入验证，准备少量演示数据，跑通一次写入与检索。
- 提前安装并登录 Qoder CN，准备笔记本、开发依赖和项目想法。
- 无 ES 经验的参与者先读《Elastic：开发者上手指南》：<https://elasticstack.blog.csdn.net/article/details/102728604>

## 活动公告给出的参考链接

**方案一教程**

- [阿里云开通试用到登录 Kibana 教程（B 站视频）](https://www.bilibili.com/video/BV1Z4Nj64EEe/)，未读
- [如何为阿里云 Elasticsearch 创建推理端点，连接器，Workflow 并写入数据](https://elasticstack.blog.csdn.net/article/details/162767283)，[视频版](https://www.bilibili.com/video/BV13pNJ6oEf6/)未读
- [哈利波特问答 Agent Builder + Workflow 教程](https://shimo.im/docs/m4kMMd57VDFnKnkD)（文章版：<https://blog.csdn.net/ubuntutouch/article/details/171020174>）
- [阿里云试用链接](https://free.aliyun.com/?productCode=elasticsearch)

**方案二教程**

- [Elasticsearch：在 Elastic 中玩转 DeepSeek R1 来实现 RAG 应用](https://elasticstack.blog.csdn.net/article/details/145532862)，最后部分讲 DeepSeek 作为 Agent 推理模型
- [Elastic 黑客松比赛说明（B 站视频）](https://www.bilibili.com/video/BV1bCMv6uE9m/)，未读

**方案三教程**

- [部署指南](https://elasticstack.blog.csdn.net/article/details/99413578)
- [为 AI 安装自己的 Elasticsearch 集群（B 站视频）](https://www.bilibili.com/video/BV12eML6CEPP/)，未读
- [用 start-local 脚本在本地运行 Elastic Stack 并创建 AI agents](https://elasticstack.blog.csdn.net/article/details/163474343)

**写入数据**

- [如何写入 IMDB 电影数据并针对它运用 AI Agent Builder](https://elasticstack.blog.csdn.net/article/details/162719025)
- [CSV 数据导入参考（原教程使用 Claude Code）](https://elasticstack.blog.csdn.net/article/details/162122725)：只参考数据结构和导入流程，活动中的 AI Coding 统一用 Qoder

**其他**

- [Elastic Agent Builder 官方文档](https://www.elastic.co/docs/explore-analyze/ai-features/elastic-agent-builder)
- [Elastic AI Builder 专栏](https://blog.csdn.net/ubuntutouch/category_13134509.html)、[Workflows 专栏](https://blog.csdn.net/ubuntutouch/category_13123998.html)、[Skills 专栏](https://blog.csdn.net/ubuntutouch/category_13161324.html)、[Hackathon 专栏](https://blog.csdn.net/ubuntutouch/category_13170362.html)
- [GitHub Sample Projects](https://github.com/mcp-use/mcp-use-elastic-hack-a-night)
- [Qoder Sites 官方文档](https://docs.qoder.com/zh/qoder/sites)
- [Elastic 开源社区行为准则](https://elasticstack.blog.csdn.net/article/details/161146045)
