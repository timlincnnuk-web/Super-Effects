# Elastic Agent Builder 与 Workflows（官方文档）

来源：Elastic 官方文档、elastic/agent-skills 的 README，以及 Elastic 中国社区官方博客四个专栏的目录页。来自读文档，未实测。

已读完官方文档与四个专栏目录。有三处无法确认，已在相应位置标注：Agent Builder 的 YAML 导出/导入没有官方文档，agent-skills 的 README 没有提到 Qoder，AI Builder 专栏可能还有第 2 页。

## A. Elastic Agent Builder

- **定位**：Kibana 内的 AI 对话式 agent 平台，用自然语言对 Elasticsearch 数据问答并执行动作。（https://www.elastic.co/docs/explore-analyze/ai-features/elastic-agent-builder ）
- **版本**：Elastic Cloud Serverless 为 GA；Elastic Stack 9.2 为 Preview，9.3 起 GA。部署形态是 Elasticsearch + Kibana，Serverless 各项目类型默认开启。（同上；/agent-builder/get-started ）
- **License**：API 参考页写明「Elastic Agent Builder requires an Enterprise subscription」；Serverless 需要相应的 project feature tier。（https://www.elastic.co/docs/api/doc/kibana/group/endpoint-agent-builder ）
- **核心概念**：官方列为四部分。
  - Agent Chat：同步对话界面。
  - Agents：由 instructions 加 tools 构成，默认 agent 为 `elastic-ai-agent`。
  - Skills：指令、tools、上下文的打包，按需加载，可用斜杠命令调用。
  - Tools：模块化函数，内置工具只读。（入口页；/agent-builder/skills ）
- **「data access」不是独立组件**：工具以调用者（用户或 API key）的 ES 权限执行，需要索引权限 `read`、`view_index_metadata`；模型走 Inference API 时还需要集群权限 `monitor_inference`。Kibana 权限为 `feature_agentBuilder.read`、`.all`、`.manage_agents`、`.manage_tools`、`.manage_skills`。（/agent-builder/permissions ）
- **MCP connectors**：先建 Kibana MCP connector，再在 Tools 页新建 `MCP` 类型工具或用「Bulk import MCP tools」批量导入，工具 ID 形如 `namespace.tool-name`。此功能为 Preview（9.3 起）。（/agent-builder/tools/mcp-tools ）
- **内置工具**（均只读）：
  - `platform.core.*`：`search`、`generate_esql`、`execute_esql`、`list_indices`、`get_index_mapping`、`get_document_by_id`、`index_explorer`、`product_documentation`、`create_visualization`。
  - 工作流类：`execute_workflow`、`get_workflow_execution_status`、`generate_workflow`、`resume_workflow_execution`。
  - 其余命名空间：`platform.workflows.*`、`platform.streams.*`、`platform.sig_events.*`、`observability.*`、`security.*`。（/agent-builder/tools/builtin-tools-reference ）
- **API 调用方式**：路径前缀 `/api/agent_builder`，自定义 space 加 `/s/<space-id>`，请求头 `Authorization: ApiKey <key>` 和 `kbn-xsrf: true`。（/agent-builder/kibana-api ）
- **对外暴露**：MCP server 在 `{KIBANA_URL}/api/agent_builder/mcp`，可用 API key 或 OAuth（仅 Serverless）；A2A 在 `POST /api/agent_builder/a2a/{agentId}`。（/agent-builder/mcp-server ；API 参考页）
- **导出/导入**：文档未说明。
  - 猜测的 `/agent-builder/export-import` 返回 404，API 参考页也没有任何 export/import 端点。
  - 可行的替代是 `GET` 各 agent、tool、skill 的 JSON，再用 `POST`/`PUT` 重建。
  - 对比：Workflows 有 `POST /api/workflows/export`。
  - 博客里的 `es_agents_dump` 是作者个人工具，不是官方功能。（https://blog.csdn.net/UbuntuTouch/article/details/155241617 ）

示例请求（均出自 /agent-builder/kibana-api ）：

```bash
# 创建 agent
curl -X POST "${KIBANA_URL}/api/agent_builder/agents" \
  -H "Authorization: ApiKey ${API_KEY}" -H "kbn-xsrf: true" -H "Content-Type: application/json" \
  -d '{"id":"new-agent-id","name":"Search Index Helper",
       "access_control":{"access_mode":"shared"},
       "configuration":{"instructions":"You are a custom agent ...",
         "tools":[{"tool_ids":["platform.core.search","platform.core.list_indices",
                              "platform.core.get_index_mapping","platform.core.get_document_by_id"]}]}}'

# 创建 ES|QL 自定义工具
curl -X POST "${KIBANA_URL}/api/agent_builder/tools" \
  -H "Authorization: ApiKey ${API_KEY}" -H "kbn-xsrf: true" -H "Content-Type: application/json" \
  -d '{"id":"example-esql-tool","type":"esql","description":"...","tags":["analytics"],
       "configuration":{"query":"FROM financial_trades | WHERE execution_timestamp >= ?startTime | STATS trade_count=COUNT(*) BY symbol | LIMIT ?limit",
         "params":{"startTime":{"type":"date","description":"..."},"limit":{"type":"integer","description":"..."}}}}'

# 对话（同步）
curl -X POST "${KIBANA_URL}/api/agent_builder/converse" \
  -H "Authorization: ApiKey ${API_KEY}" -H "kbn-xsrf: true" -H "Content-Type: application/json" \
  -d '{"input":"What is Elasticsearch?","agent_id":"elastic-ai-agent"}'
```

其他端点：
- 流式对话：`POST /api/agent_builder/converse/async`，可带 `conversation_id`。
- 直接运行工具（检索端点）：`POST /api/agent_builder/tools/_execute`，请求体 `{"tool_id":"platform.core.search","tool_params":{"query":"..."}}`。
- 创建 skill：`POST /api/agent_builder/skills`，字段为 `id`、`name`、`description`、`content`、`tool_ids[]`。
- 会话管理：`POST /api/agent_builder/conversations`。

## B. Workflows

- **是什么**：Kibana 原生的自动化引擎，用 YAML 定义「触发器 + 步骤」，可版本化复用。（https://www.elastic.co/docs/explore-analyze/workflows ）
- **版本**：Serverless GA；Stack 9.3 Preview、9.4 GA。9.3 需在 Advanced Settings 打开 `workflows:ui:enabled`，9.4 起默认开启。（/workflows/get-started/setup ）
- **License**：Stack 上需要 Enterprise subscription，Serverless 需要相应的 project feature tier。（/agent-builder/agents-and-workflows 的 Prerequisites）
- **触发器**：`manual`、`scheduled`（`with.every`）、`alert`，以及事件驱动类如 `workflows.failed`、Cases、entity store、Agent Builder 会话事件（多数为 Preview）。（/workflows/triggers ）
- **步骤类型**：
  - Action：如 `elasticsearch.search`、`elasticsearch.esql.query`、`console`、`slack`。
  - Flow control：`if`、`switch`、`foreach`、`while`、`parallel`、`wait`、`waitForInput`。
  - AI：`ai.prompt`、`ai.classify`、`ai.summarize`、`ai.agent`。
  - 另有 Data action、Composition（`workflow.execute`）和 `kibana.request`。（/workflows/steps ；/agents-and-workflows ）
- **必填字段**：`name`（space 内唯一，也是 API 标识）、`triggers`、`steps`；其余可选：`description`、`enabled`、`tags`、`version`、`consts`、`inputs`、`outputs`、`settings`。9.5 起 `inputs` 放在 `manual` 触发器下。（/workflows/authoring-techniques/anatomy ）
- **部署运行**：
  - UI：YAML 编辑器内 Save，再 Run（编辑器内为 test run）。
  - API：`POST /api/workflows/workflow` 创建，`POST /api/workflows/workflow/{id}/run` 运行，`POST /api/workflows/test` 测试，`GET /api/workflows/schema` 取 schema。
  - 权限：`feature_workflowsManagement.read`、`.workflow_execute`、`.all`。
  - 来源：https://www.elastic.co/docs/api/kibana/group/endpoint-workflows ；/workflows/authoring-techniques/use-yaml-editor
- **与 Agent Builder 互通**：workflow 里用 `ai.agent` 步骤调 agent；agent 通过 workflow tool 或 `platform.core.execute_workflow` 触发 workflow。（/agents-and-workflows ）

最小 YAML（取自官方首页）：

```yaml
name: My Workflow
enabled: true
triggers:
  - type: manual
steps:
  - name: step_one
    type: elasticsearch.search
    with:
      index: "my-index"
      query:
        match_all: {}
  - name: step_two
    type: console
    with:
      message: "Found: {{ steps.step_one.output.hits.total.value }}"
```

## C. Skills（GitHub elastic/agent-skills）

- **是什么**：Elastic 官方的 Agent Skills 库，状态为 Technical Preview，Apache 2.0，遵循 agentskills.io 开放标准。每个 skill 是一个含 `SKILL.md` 的文件夹，frontmatter 为 `name`、`description`（唯一触发依据）、`metadata.version`、`metadata.visibility`。（https://github.com/elastic/agent-skills ）
- **共 32 个技能**：
  - Cloud（2）：`cloud-onboarding`、`cloud-provisioning`。
  - Elasticsearch（10）：`elasticsearch-esql`、`-ingest`、`-index-design`、`-onboarding`、`-search-relevance`、`-query-optimization`、`-reindex`、`-cluster-health`、`-anomaly-detection`、`-anomaly-detection-explainer`。
  - Kibana（7）：`kibana-agent-builder`、`kibana-workflows`、`kibana-dashboards`、`kibana-alerting-rules`、`kibana-cases`、`kibana-anomaly-detection`、`kibana-context-engine`。
  - Observability（6）：`observability-onboarding`、`-llm-obs`、`-sre-triage`、`-service-reliability`、`-k8s-investigation`、`-csp-investigation`。
  - Security（7）：`security-alert-triage`、`-alert-analysis`、`-threat-hunting`、`-case-management`、`-detection-rule-management`、`-ml-integrations`、`-generate-security-sample-data`。
- **安装**（README 列出三种方式）：

```bash
# 1) Claude Code 插件
claude plugin marketplace add https://github.com/elastic/agent-skills
claude plugin install elastic-kibana@elastic-agent-skills   # 另有 elastic-elasticsearch / -observability / -security / -cloud
# 2) npx（需 Node.js）
npx skills add elastic/agent-skills                         # 交互选择
npx skills add elastic/agent-skills@elasticsearch-esql      # 指定 skill
npx skills add elastic/agent-skills -a cursor -a claude-code
# 3) 本地克隆
git clone https://github.com/elastic/agent-skills.git && cd agent-skills
./scripts/install-skills.sh add -a <agent> -s <skill>
```

- **支持的 agent 及目录**：`claude-code`（`.claude/skills`）、`cursor`、`codex`、`opencode`、`cline`、`github-copilot`、`gemini-cli`（均为 `.agents/skills`）、`windsurf`、`roo`、`pi`。
- **Qoder**：README 未列出 Qoder，文档未说明；只能按 Agent Skills 标准手动放入 skill 文件夹。当前 Qoder 环境里已能看到 `kibana-agent-builder`、`kibana-workflows` 等同名 skill，但这是本机观察，不是文档内容。
- **与 Agent Builder 的关系**：两者是不同的东西。
  - agent-skills 面向编码工具里的 agent，教它正确调用 Elasticsearch/Kibana API。
  - Agent Builder 的 skills 运行在 Kibana 内，通过 `POST /api/agent_builder/skills` 或 plugins 分发。
  - 连接点：`kibana-agent-builder` skill 就是让编码 agent 去创建和管理 Agent Builder 的 agents 与 tools。（README Scope；/agent-builder/skills ）

## D. CSDN 专栏文章清单

各专栏目录页上的文章链接域名是 `elasticstack.blog.csdn.net/article/details/<id>`。下面按 `blog.csdn.net/ubuntutouch/article/details/<id>` 形式列出，文章 ID 已核对，域名等价性未逐条验证。目录页每页 40 条，四个专栏的日期文章数分别为 40、38、12、22，AI Builder 专栏恰好满页，可能有第 2 页未读到。

**【专栏3】AI Builder**（https://blog.csdn.net/ubuntutouch/category_13134509.html ）
1. 在 Kibana Agent Builder 中创建 Agent，并为它添加自定义 Skill — https://blog.csdn.net/ubuntutouch/article/details/171372635
2. 哈利波特问答 Agent Builder + Workflow 教程 — https://blog.csdn.net/ubuntutouch/article/details/171020174
3. 如何写入 IMDB 电影数据并针对它运用 AI Agent Builder — https://blog.csdn.net/ubuntutouch/article/details/162719025
4. 如何为阿里云 Elasticsearch 创建推理端点，连接器，Workflow 并写入数据 — https://blog.csdn.net/ubuntutouch/article/details/162767283
5. 阿里云 ES Agent Builder 使用指引 — https://blog.csdn.net/ubuntutouch/article/details/162036514
6. 如何使用 Connectors 接入数据到 Elastic Agent builder 里进行企业搜索 — https://blog.csdn.net/ubuntutouch/article/details/170858748
7. 借助 AWS Quick 和 Elastic Agent Builder 的 MCP 服务器，用自然语言查询百万笔交易 — https://blog.csdn.net/ubuntutouch/article/details/171531312
8. 你和你的 AI agent 不应该使用 curl：介绍 Elastic CLI 和 Agent Skills — https://blog.csdn.net/ubuntutouch/article/details/165576417
9. 用 start-local 脚本在本地运行 Elastic Stack 并创建 AI agents — https://blog.csdn.net/ubuntutouch/article/details/163474343
10. 使用向量搜索构建现代应用的最佳实践 — https://blog.csdn.net/ubuntutouch/article/details/161995864
11. 一个提示词，一个完整工作流：Elastic 的 AI agent 为你编写自动化流程 — https://blog.csdn.net/ubuntutouch/article/details/163298745
12. Elastic MCP Apps 入门：安装与试用 — https://blog.csdn.net/ubuntutouch/article/details/161621339

**【专栏4】Workflow**（https://blog.csdn.net/ubuntutouch/category_13123998.html ）
1. 深入浅出 Elastic 工作流（Workflows）：核心架构与十一大顶级字段详解 — https://blog.csdn.net/ubuntutouch/article/details/163698784
2. Workflows 介绍 - 9.3 — https://blog.csdn.net/ubuntutouch/article/details/157650912
3. 使用 Elastic Workflows 构建自动化 — https://blog.csdn.net/ubuntutouch/article/details/157726149
4. 智能搜索 - AI Builder 及 Workflow — https://blog.csdn.net/ubuntutouch/article/details/158891163
5. 如何在 workflow 里调用一个 agent — https://blog.csdn.net/ubuntutouch/article/details/159651314
6. 如何从 workflow 调用一个工具 — https://blog.csdn.net/ubuntutouch/article/details/164716961
7. 可执行操作的 AI agents：使用 Agent Builder 和 Workflows 自动化 IT 请求 — https://blog.csdn.net/ubuntutouch/article/details/158066961
8. 创建 geocoding workflow，并在 agent 中使用它进行位置搜索 — https://blog.csdn.net/ubuntutouch/article/details/158125152
9. 创建 tavily 网页搜索 workflow 及在 agent 中使用它 — https://blog.csdn.net/ubuntutouch/article/details/158100108
10. Elastic Stack 中的 Human-in-the-Loop (HITL) 审批工作流实战 — https://blog.csdn.net/ubuntutouch/article/details/164015170
11. 暂停 AI agent 等待人工审批，72 小时后恢复 — https://blog.csdn.net/ubuntutouch/article/details/166340392
12. 如何在 Workflow 里发送企业微信信息 - WeCom — https://blog.csdn.net/ubuntutouch/article/details/163910920

**【专栏5】Skills**（https://blog.csdn.net/ubuntutouch/category_13161324.html ，共 12 篇，全列）
1. 在 Kibana Agent Builder 中创建 Agent，并为它添加自定义 Skill — https://blog.csdn.net/ubuntutouch/article/details/171372635
2. 一条命令。自然语言。你的 Elasticsearch 数据，直接进入终端 — https://blog.csdn.net/ubuntutouch/article/details/162516104
3. 如何通过 Claude Code 来写入 CSV 数据到 Elasticsearch — https://blog.csdn.net/ubuntutouch/article/details/162122725
4. Elastic Agent Builder 中的 agents, tools, skills 及 plugins — https://blog.csdn.net/ubuntutouch/article/details/160970201
5. Elastic 的 AI agent skills — https://blog.csdn.net/ubuntutouch/article/details/160967240
6. 为 AI Agent builder 创建 skill plugin — https://blog.csdn.net/ubuntutouch/article/details/160941620
7. Elastic 的 Agent skills：让你的 AI 代理成为 Elastic 专家 — https://blog.csdn.net/ubuntutouch/article/details/159155015
8. 从你的 AI agent 开始使用 Elastic Security — https://blog.csdn.net/ubuntutouch/article/details/159155340
9. Elastic Observability 的 Agent Skills — https://blog.csdn.net/ubuntutouch/article/details/159155258
10. Elastic 和 Cursor 合作 加速 上下文工程 与 coding agents — https://blog.csdn.net/ubuntutouch/article/details/160677400
11. 智能搜索 - AI builder，workflow 及 skills — https://blog.csdn.net/ubuntutouch/article/details/160539500
12. 智能搜索 - AI builder 及 skills — https://blog.csdn.net/ubuntutouch/article/details/160545040

**【专栏6】Hackathon**（https://blog.csdn.net/ubuntutouch/category_13170362.html ）
1. Elasticsearch Agent Builder 黑客松（Hackathon） — https://blog.csdn.net/ubuntutouch/article/details/161484152
2. Hacknight Beijing：基于阿里云与 Elastic 构建 AI Agents — https://blog.csdn.net/ubuntutouch/article/details/161516826
3. 使用 Qoder 将 CSV 文件导入 Elasticsearch — https://blog.csdn.net/ubuntutouch/article/details/170033454
4. 哈利波特问答 Agent Builder + Workflow 教程 — https://blog.csdn.net/ubuntutouch/article/details/171020174
5. 使用 Codex 来写入 PDF 文件并创建 AI Agent 对它进行问答 — https://blog.csdn.net/ubuntutouch/article/details/171103686
6. Cal Hacks 12.0 中最优秀的 Elastic Agent Builder 项目及经验总结 — https://blog.csdn.net/ubuntutouch/article/details/155256156
7. Agent Builder，超越聊天框：推出增强型基础设施 — https://blog.csdn.net/ubuntutouch/article/details/157282496
8. SRE Alert Copilot — https://blog.csdn.net/ubuntutouch/article/details/162876455
9. Embodied3D-DataAgent：基于阿里云 Elastic+AI Agent Builder 的具身机器人 3D 资产全链路数据智能体 — https://blog.csdn.net/ubuntutouch/article/details/162876175
10. Hacknight Beijing 基于阿里云 X Elastic 构建 AI Agents - 用 RRF 融合检索，把矿物鉴定准确率从 36% 拉到 92% — https://blog.csdn.net/ubuntutouch/article/details/162875375
11. 景枢：基于 Elastic AI Agent Builder 的多景区购票智能运维中枢技术解析 — https://blog.csdn.net/ubuntutouch/article/details/162874403
12. 捕捉不可见的错误：为肯尼亚的 HIV 项目构建一个重复数据检测 agent — https://blog.csdn.net/ubuntutouch/article/details/161409534

专栏6 未列入的同类文章：情绪疗愈 agent（162966492）、SkillGap Radar（162906672）、start-local 本地运行（163474343）、IMDB 数据写入（162719025）、阿里云 ES Agent Builder 使用指引（162036514）。

Sources:
- [Elastic Agent Builder](https://www.elastic.co/docs/explore-analyze/ai-features/elastic-agent-builder)
- [Agent Builder API 参考](https://www.elastic.co/docs/api/doc/kibana/group/endpoint-agent-builder)
- [Workflows API 参考](https://www.elastic.co/docs/api/kibana/group/endpoint-workflows)
- [elastic/agent-skills](https://github.com/elastic/agent-skills)
- [Elastic AI agent builder 介绍（五）- 备份 tools 及 agents](https://blog.csdn.net/UbuntuTouch/article/details/155241617)
