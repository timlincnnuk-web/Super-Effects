# AgentHack Shanghai 活动文章全文

来源：<https://blog.csdn.net/UbuntuTouch/article/details/169921266>（Elastic 中国社区官方博客）。抓取时间为 2026-12-12，页面脚本和导航已剔除，图片换成了资料包 `images/` 里的本地文件。

首次发布：2026-11-03 09:18:39

![图片](https://i-operation.csdnimg.cn/images/a7311a21245d4888a669ca3155f1f4e5.png)本次活动聚焦基于阿里云AI搜索（Elasticsearch 9.4/Agentic ES）与Qoder AI Coding工具构建可运行AI Agent应用。参赛者需完成数据写入、语义检索、Agent工具调用及任务闭环，强调RAG、企业上下文理解与Workflow编排能力。技术栈涵盖Elastic Agent Builder、Workflows、Semantic Search等Elastic生态组件，并支持通义千问等大模型集成。

![图片](../images/poster.png)

地点：上海徐汇阿里巴巴徐汇滨江园区

-----------------

**报名**：[AgentHack Shanghai｜基于阿里云AI搜索 Elasticsearch x Qoder 构建AI Agent应用 预约报名-Elastic 中国官方活动号活动-活动行](https://elastic.huodongxing.com/event/5885527618000 "AgentHack Shanghai｜基于阿里云AI搜索 Elasticsearch x Qoder 构建AI Agent应用 预约报名-Elastic 中国官方活动号活动-活动行")

🚀 **活动背景**

-----------

本次活动由 Elastic 社区、阿里云与 Qoder 合作举办。围绕真实场景，使用 Qoder 完成 AI Coding，结合阿里云 AI 搜索与 Elastic 生态构建智能体，在一天内把想法推进为可运行、可演示的作品。

从企业知识问答、业务分析到信息研究，智能体不仅要调用模型，还要找到相关信息、理解业务上下文并完成任务。本次活动聚焦 AI 编程、搜索检索与 Agent 工具的组合实践。

Qoder 是本次活动唯一指定的 AI Coding 编程工具；阿里云 AI 搜索与 Elastic 生态提供可选的搜索基础设施和应用组件。鼓励参赛者展示真实的数据检索与工具调用链路，说明它们如何改善智能体的输出。

可结合 [Qoder CN](https://qoder.cn/ "Qoder CN") 与 Elastic Agent Builder、MCP、[Workflows](https://blog.csdn.net/ubuntutouch/category_13123998.html "Workflows") 等开展实践。各组件按所选环境的版本、授权和兼容范围使用，不要求在一个作品中集齐所有能力。

相关技术文档参考：[Elastic AI Builder Documentation](https://blog.csdn.net/ubuntutouch/category_13134509.html "Elastic AI Builder Documentation") 及 Elastic [官方文档](https://www.elastic.co/docs/explore-analyze/ai-features/elastic-agent-builder "官方文档")。

🛠️ **开发工具与推荐 Agent 工具**

------------------------

✅**唯一指定 AI Coding 编程工具：**Qoder。请使用 [Qoder CN](https://qoder.cn/ "Qoder CN") 完成代码编写、调试与迭代；活动提供 1 个月 Qoder CN 专业版会员。

**✅推荐 Agent 工具：**企业上下文引擎、Agentic Search。前者帮助组织和检索企业知识及业务背景，后者用于补充公开信息与来源。正式推荐清单以赛前公布为准，仅在完成 Qoder 应用市场上架并验证一键安装后纳入活动推荐。

**✅鼓励有效使用 Agent 工具：**演示工具实际参与任务的过程、结果和价值，在技术应用项内体现加分。工具为可选项，未上架工具不作为评分前提；仅安装、配置或展示工具名称不计有效应用。

🔍**搜索基础设施部署（三选一）**

-------------------

**活动官方推荐：**阿里云 Elasticsearch 9.4 或 Agentic ES。

鼓励使用搜索基础设施。选择接入的团队可从以下三种部署路径中任选一种，并在演示中说明数据如何写入、检索结果如何被智能体使用。

### **✅ 方案一｜阿里云 Elasticsearch 9.4 或 Agentic ES（活动官方推荐）**

*   **版本：**Elasticsearch 9.4；或选择 Agentic ES（阿里云 Elasticsearch Agent 引擎版）

接入支持：活动安排预配置环境与接入凭据；具体开放地域、规格、资源额度及有效期，以赛前环境指引为准。选择 Agentic ES 时，应按其 API 兼容范围接入，不默认包含全部 Agent Builder 或 Workflows 能力。

*   _注册及启动指南请参考官方链接。_[Elasticsearch - 全托管云搜索 - 兼容开源ELK - 智能化运维 - AI搜索](https://www.aliyun.com/product/bigdata/elasticsearch "Elasticsearch - 全托管云搜索 - 兼容开源ELK - 智能化运维 - AI搜索")

Agentic ES 产品说明：[阿里云 Elasticsearch Agent 引擎版](https://help.aliyun.com/zh/es/user-guide/what-is-ai-engine-edition "阿里云 Elasticsearch Agent 引擎版")。下列 Agent Builder 教程按对应版本和环境选用。

*   [阿里云开通试用到登陆 Kibana 教程](https://www.bilibili.com/video/BV1Z4Nj64EEe/ "阿里云开通试用到登陆 Kibana 教程")

*   [如何为阿里云 Elasticsearch 创建推理端点，连接器，Workflow 并写入数据](https://elasticstack.blog.csdn.net/article/details/162767283 "如何为阿里云 Elasticsearch 创建推理端点，连接器，Workflow 并写入数据")

*   [如何为阿里云 Elasticsearch 创建推理端点 连接器 Workflow 并写入数据 - 视频](https://www.bilibili.com/video/BV13pNJ6oEf6/ "如何为阿里云 Elasticsearch 创建推理端点 连接器 Workflow 并写入数据 - 视频")

*   [哈利波特问答 Agent Builder + Workflow 教程](https://shimo.im/docs/m4kMMd57VDFnKnkD "哈利波特问答 Agent Builder + Workflow 教程")

*   阿里云试用[链接](https://free.aliyun.com/?spm=5176.14058969.J_3759233040.1.1c5069afFW3p4q&productCode=elasticsearch "链接")

### **✅ 方案二｜Elastic Cloud Serverless 试用版**

试用：可通过 Elastic Cloud 注册试用，时长、额度与注册要求以官方申请页面为准。

模型接入：按所选项目支持的 Connectors 和模型服务完成配置，并提前验证可用性。

*   访问地址：[elastic.co](https://cloud.elastic.co/ "elastic.co")

*   有关如何配置 DeepSeek 作为 Agents 的推理模型，请参考文章 “[Elasticsearch：在 Elastic 中玩转 DeepSeek R1 来实现 RAG 应用](https://elasticstack.blog.csdn.net/article/details/145532862 "Elasticsearch：在 Elastic 中玩转 DeepSeek R1 来实现 RAG 应用")” 的最后部分。

*   如何使用 Elastic Cloud，请观看视频：[Elastic 黑客松比赛说明](https://www.bilibili.com/video/BV1bCMv6uE9m/?spm_id_from=333.1387.homepage.video_card.click "Elastic 黑客松比赛说明")

### **✅ 方案三｜自部署 Elasticsearch 集群**

版本：活动推荐 Elasticsearch 9.4。使用 [Skills](https://blog.csdn.net/ubuntutouch/category_13161324.html "Skills") 等组件前，请确认对应版本、许可和依赖。

*   [部署指南](https://elasticstack.blog.csdn.net/article/details/99413578 "部署指南")请参考相关技术文章

*   详细安装操作，请观看视频：[为 AI 安装自己的 Elasticsearch 集群](https://www.bilibili.com/video/BV12eML6CEPP/ "为 AI 安装自己的 Elasticsearch 集群")

*   使用本地一键部署，请阅读文章 “[用 start-local 脚本在本地运行 Elastic Stack 并创建 AI agents](https://elasticstack.blog.csdn.net/article/details/163474343 "用 start-local 脚本在本地运行 Elastic Stack 并创建 AI agents")”

如何写入数据到 Elasticsearch，请阅读如下的文章：

*   [如何写入 IMDB 电影数据并针对它运用 AI Agent Builder 对它进行分析](https://elasticstack.blog.csdn.net/article/details/162719025 "如何写入 IMDB 电影数据并针对它运用 AI Agent Builder 对它进行分析")

[CSV 数据导入参考（原教程使用 Claude Code）](https://elasticstack.blog.csdn.net/article/details/162122725 "CSV 数据导入参考（原教程使用 Claude Code）")：仅参考数据结构与导入流程，活动中的 AI Coding 统一使用 Qoder。

更多写入数据的方式，请参考开发者指南 “[Elastic：开发者上手指南](https://elasticstack.blog.csdn.net/article/details/102728604 "Elastic：开发者上手指南")”。

📆 **活动形式｜AgentHack 实战开发**

--------------------------

活动于 2026 年 12 月 12 日在上海举行，10:30 开始，18:00 颁奖。包含主题分享、AI Coding 工作坊、4 小时创作时段和作品评审；具体场地以报名页面及活动通知为准。

**以实战为主：**上午通过主题分享与工作坊帮助大家进入状态；开发阶段由导师答疑，建议赛前完成基础环境准备。

**核心目标：**支持个人或团队带着真实问题参赛，在集中创作时段内交付可运行的智能体原型，并清楚展示任务、数据、工具与结果之间的关系。

**现场支持：**Qoder 研发与活动导师提供技术答疑和方案交流；提供午餐，支持个人或组队开发。

**🗓️ 活动日程｜12 月 12 日（上海）**

**时间**

**环节 / 分享主题**

**分享人 / 参与者**

10:30–10:40

开场

刘晓国

10:40–11:00

解锁阿里云 AI 搜索新能力

张粲宇

11:00–11:20

AI Coding 工作坊

Qoder 研发

11:20–11:30

规则说明、组队与开发准备

主持人与全体参与者

11:30–15:30

AgentHack 实战开发（4 小时创作时段，含午餐）

个人 / 团队；导师现场答疑

15:30–17:45

作品演示与评委问答

参赛者；刘晓国、张粲宇、Qoder 研发

17:45–18:00

评审汇总与自由交流

评委及全体参与者

18:00

颁奖与合影

全体参与者

分享与工作坊合计 50 分钟，预留 10 分钟说明规则与准备。午餐在创作时段内按需安排；路演顺序与单队时长根据最终参赛队伍数量在现场公布。

**📝 报名规则**

-----------

**活动名额：**限额 70 人，报满即止；具体报名及审核规则以活动行页面和后续通知为准。

*   **参会承诺**：为确保资源有效利用，请仅在有明确参赛意向时报名。已报名者请务必准时出席，以免占用其他开发者的机会。感谢大家的理解与配合

### **🎁 参与本次活动，你将收获什么**

*   **1 个月 Qoder CN 专业版会员：**活动提供会员权益，在可用额度内体验前沿模型与 AI Coding 产品能力，活动后继续打磨作品。领取方式、激活期限和模型范围以活动权益说明为准。

*   **前沿 AI 搜索视野：**了解阿里云 AI 搜索的新能力，以及搜索、企业上下文与 Agent 工具在智能体应用中的使用思路，为后续技术选型建立判断依据。

*   **与研发面对面：**参加 Qoder 研发带来的 AI Coding 工作坊，在开发过程中就代码实现、数据接入和工具调用问题获得现场答疑。

*   **一份可展示的作品：**用 4 小时创作时段将想法落成原型，积累可用于个人作品集、团队内部分享或后续产品验证的项目与演示材料。

*   **可带走的实战方法：**练习从需求拆解、数据准备、搜索接入到 Agent 调用和演示的完整流程，沉淀可以继续复用的代码、提示词与实践经验。

*   **有针对性的反馈：**通过作品展示与评委问答，发现方案在场景价值、技术实现和用户体验上的改进方向，为下一轮迭代明确重点。

*   **认识同路人：**与 AI Coding、搜索和 Agent 方向的开发者交流，寻找互补的队友，在协作中拓展技术视角与社区联系。

*   **专注创作与展示机会：**现场提供协作空间、导师答疑和午餐；通过路演练习产品表达，并有机会获得活动奖项。

🏆 **奖项设置**

-----------

![图片](../images/prizes.jpeg)

> **注**：实际奖品根据最终实物确认。

📋 **参赛规则指南**

-------------

*   **组队方式：**支持个人参赛或团队组队，评判标准聚焦于最终交付的产品质量，而非团队规模。

*   **项目范围：**可从零开始构建全新应用，或对现有项目进行功能扩展。

交付要求：使用 Qoder 进行 AI Coding，并在评审开始前交付可演示的成果及访问 / 运行说明；已有项目需说明本次活动完成的新增内容。

*   **参考案例：**[GitHub Sample Projects](https://github.com/mcp-use/mcp-use-elastic-hack-a-night "GitHub Sample Projects")，更多黑客松相关内容，请[在此](https://blog.csdn.net/ubuntutouch/category_13170362.html "在此")查看。

**允许使用的工具与技术栈**

AI 编程工具：唯一指定 Qoder，使用 Qoder CN 账号参与；会员权益及推荐 Agent 工具见前文。其他开发框架、语言和常规调试工具可按项目需要选择。

云服务与大模型：可使用阿里云服务、通义千问（Qwen）及活动期间可用的其他模型和云服务；提前确认账号、调用额度和网络可达性。

*   **第三方资源：**开源库、公共API 及合规数据源（请严格遵守速率限制及服务条款）。

**📌 适配人群 & 赛前准备**

------------------

**👤适合人群**

欢迎希望动手构建智能体的开发者、AI Coding 实践者、搜索与 RAG 工程师，以及带着业务问题寻找原型方案的产品与创业团队。ES 初学者也可参与，建议提前完成基础接入验证。

**✍️赛前前置准备**

*   建议无 ES 开发经验的参与者提前阅读《[Elastic：开发者上手指南》](https://elasticstack.blog.csdn.net/article/details/102728604 "Elastic：开发者上手指南》")。

建议赛前完成所选搜索环境的部署与接入验证（阿里云 Elasticsearch 9.4 / Agentic ES、Elastic Cloud 或自部署），准备少量可用于演示的数据，跑通一次写入与检索。

请提前安装并登录 [Qoder CN](https://qoder.cn/ "Qoder CN")，熟悉基本操作。准备笔记本电脑、所需开发依赖及项目想法；推荐 Agent 工具按赛前公布的清单安装和验证。

📜 **知识产权说明**

-------------

*   **所有权归属：**参赛者所构建的代码、演示内容及衍生作品，其知识产权完全归参赛者所有。Elastic 及阿里云不主张任何权利。

*   **合规责任：**参赛者需自行确保所使用的第三方代码或数据符合许可协议。因许可冲突引发的法律责任由参赛者自行承担。

🏅 **评委与评分细则（总分 100 分）**

------------------------

![图片](../images/rubric.jpeg)

*   **技术项评分：**Qoder 与 Agent 工具有效应用 20 分，搜索基础设施有效应用 20 分。使用赛前公布的推荐 Agent 工具并展示有效结果，可在对应技术项内加分；实际完成搜索接入并改善任务结果，同样在对应项内计分，总分仍为 100 分。仅安装工具、部署实例或列出技术名称不计有效应用；同一成果不重复计分。

三种部署路径按实际效果采用相同评分尺度，官方推荐不等于选择该平台即得分。作品未使用某类能力时，可正常参与评审，但不获得相应技术应用分；未上架的推荐工具不影响其他已实现能力的评价。

演示站点使用 Qoder Sites 构建；参赛者需准备可访问的网站地址用于评审，操作参考 [Qoder Sites 官方文档](https://docs.qoder.com/zh/qoder/sites "Qoder Sites 官方文档")。

*   **评审依据：**现场运行效果、作品访问地址、关键调用或检索结果，以及作者对实现过程的说明。各项按上表评分，总分 100 分。

专项奖另按企业上下文应用效果评选，与综合评分分别记录；具体奖项安排以最终公布为准。

**⚠️ 参会须知**

-----------

*   **携带物品：**笔记本电脑、电源适配器、以及您的创意想法。

*   **行为准则：**所有参与者须遵守 [Elastic 开源社区行为准则](https://elasticstack.blog.csdn.net/article/details/161146045 "Elastic 开源社区行为准则")。

**🌟 12月12日 上海相约，携手探索 AI Agents 无限可能，期待各位开发者的精彩创作！**
