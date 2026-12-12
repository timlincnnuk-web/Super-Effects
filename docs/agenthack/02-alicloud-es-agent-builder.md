# 在阿里云 ES 上开通 Agent Builder

来源：Elastic 中国社区官方博客的两篇实操文章和阿里云帮助文档。来自读文档，未实测。文中【文档N】对应下列来源；标「截图」的条目只出现在文档 2 的配图里。

- 文档 1：[阿里云 ES Agent Builder 使用指引](https://blog.csdn.net/ubuntutouch/article/details/162036514)
- 文档 2：[如何为阿里云 Elasticsearch 创建推理端点，连接器，Workflow 并写入数据](https://blog.csdn.net/ubuntutouch/article/details/162767283)
- 文档 3：[阿里云 Elasticsearch Agent 引擎版](https://help.aliyun.com/zh/es/user-guide/what-is-ai-engine-edition)
- 文档 4：[阿里云 Elasticsearch 产品页](https://www.aliyun.com/product/bigdata/elasticsearch)

标注约定：【文档N】表示正文可查；标「截图」的条目只出现在文档 2 的配图里。

## A. Agent Builder 是什么、怎么开通

- **定义**：Elastic 提供的智能代理构建能力，基于 LLM 对 ES 数据做检索、分析和交互，可做运维问答、日志分析、安全分析、知识库助手。入口在 Kibana：菜单 → Elasticsearch > Agents。【文档1】【文档2】
- **版本**：需 ES 9.3.2 及以上；文档 2 的试用集群实测就是 9.3.2。四篇都没提到 9.4。【文档1】【文档2】【文档4】
- **开通**：阿里云 ES 控制台 → 实例 → 配置与管理 > 可视化控制 → Kibana「修改配置」加公网白名单 →「公网入口」，用 ES 用户名和密码登录。【文档1】
- **License**：Agent Builder 自身的 license 要求，文档未说明。【文档1】【文档2】
- **产品形态**：两篇实操都基于普通商业版实例加 Kibana；Serverless、Agent 引擎版能否使用 Agent Builder，文档未说明。【文档1】【文档3】【文档4】

## B. 接入全流程

1. **取模型密钥和地址**：实例控制台 AI 服务中心 > 模型管理，复制「模型调用 API Key」和「模型服务接入地址」。文档 2 走的是 AI 搜索开放平台控制台 > API Keys >「创建 API Key」，同页「访问域名」给出 host。【文档1】【文档2】
2. **嵌入推理端点**：Kibana 堆栈管理 > 连接器 > 创建连接器 > AI Connector（技术预览）→ 服务选 OpenAI → Model ID 填 `ops-text-embedding-002` → URL 和 API Key → 任务类型选 `text_embedding` → 填 Inference ID（创建后不可改）→ 保存并测试。【文档2】
3. **建索引并写数据**：源字段用 `copy_to` 写入 `semantic_text` 字段，并指定 `inference_id`；Python 客户端用 `api_key` 连接，`bulk` 分块写入。【文档2】
4. **大模型连接器**：Elasticsearch > Agents > 连接器 > 创建连接器。
   - 文档 1 选 AI Connector，服务类型 OpenAI；文档 2 的截图选「OpenAI 连接器」，提供商「其他（OpenAI 兼容服务）」。
   - Model ID 填 `qwen-turbo`、`qwen-plus` 或 `qwen3-max`；Task type 选 `chat_completion`；点「保存并测试」。
   - 出现「执行测试时，连接器运行成功」即通过。【文档1】【文档2】
   - 模型提供方是阿里云 AI 搜索开放平台（OpenAI 兼容接口），不是通义/DashScope，也不是 OpenAI 官方域名。【文档1】【文档2】
5. **创建 Agent**：不用单独创建，连接器通过后刷新 Agents 页即出现 Elastic AI Agent；在输入框左下角下拉框选中你的连接器就能对话。内置工具只提到 `platform.core.search`（自然语言转 ES|QL），完整清单文档未说明。【文档1】【文档2】
6. **通过 API 调用 Agent**：请求示例和响应结构，文档未说明。【文档1】【文档2】
7. **导出或导入 Agent（YAML / JSON）**：文档未说明。【文档1】【文档2】
8. **Workflow**：堆栈管理 > 高级设置 > 工作区设置，搜索 `workflow`，开启 `workflows:ui:enabled` 后点「保存更改」。【文档2】

## C. Agentic ES（文档名为「Agent 引擎版」）

- **名称**：文档 3 全文称「Agent 引擎版」，没有出现「Agentic ES」。【文档3】
- **定位**：面向 RAG、AI Coding、Agent 记忆、多租户搜索的云原生搜索引擎；对象存储、索引节点（写入）、查询节点三者解耦。【文档3】
- **数据组织**：Collection 是统一访问入口（用法类似索引名），Slice 代表知识库、代码库、Agent、租户等业务空间。【文档3】
- **API 兼容范围**：
  - 仅「在支持的 API 范围内」可用 ES REST API 和 Query DSL（全文、向量 KNN、过滤、聚合）；官方客户端与 Kibana 可沿用。
  - 版本号是 9.99.x，9.99.0 对应内核 9.5.0，「不表示支持 ES 9.x 的全部功能和 API」，须查对应的「API 兼容性文档」。【文档3】
- **是否包含 Agent Builder / Workflows / MCP**：文档未说明；「与阿里云 ES 生态能力的深度结合」只被列为后续方向。【文档3】
- **连接方式和试用**：Kibana 地址、ES endpoint、鉴权（Basic / API Key）、试用方式与限额，文档均未说明；只说地域、规格、计费以购买页为准。【文档3】

## D. 坑点

- **白名单两处都要配**：ES「安全配置 > 公网访问」及其白名单（9200 端口，HTTP），Kibana「修改配置」白名单（443 端口，HTTPS）；默认只有 `127.0.0.1`。【文档1】【文档2】
- **模型限制**：`ops-qwen-turbo` 不支持在 AI 助手中使用。【文档1】
- **批量上限**：嵌入端点单次批处理超过约 32 条文本会返回 500（fastjson getInputValue error），所以 bulk 块大小设为 25。【文档2】
- **文档 2 自相矛盾**：正文说 `inference_id` 是 `alibaba_text_embedding`，代码却用 `openai-text_embedding-pmja5fdpvkc`；以你自己实例里实际创建的 ID 为准。【文档2】
- **地址别照抄**：文中的 `default-8s7v…` 是作者自己的接入地址，chat/completions 的 URL 还多了一个斜杠；文中两次提醒按自己的配置修改。【文档2】
- **API Key 要重输**：每次编辑连接器都必须重新输入 API Key。【文档2】
- **Workflows 门槛**：在 9.3 中默认隐藏，且界面标注「Requires enterprise license」。【文档2】
- **Agent 引擎版差异**：未指定 Slice 的查询默认被拒绝；Slice 不是权限边界；集群 API 返回的版本号与控制台显示的不一致。【文档3】
- **文档质量**：文档 1 的「官方文档」链接是坏链；文档 2 大量步骤只有截图。【文档1】【文档2】

## E. 一句话定位与延伸链接

- **文档 1**：在阿里云 ES 9.3.2+ 上开通 Agent Builder 的最短路径（控制台 → Kibana → AI Connector → 对话验证）。
- **文档 2**：从试用开通到启用 Workflow 的端到端教程（API Key → 嵌入端点 → semantic_text 写入 → 大模型连接器 → Agents）。
- **文档 3**：Agent 引擎版的官方概览（架构、Collection/Slice、API 兼容性）。
- **文档 4**：阿里云 ES 产品页（试用入口、Serverless 计价、版本对比），没有提到 Agent 引擎版。

值得继续读：

- Elastic Agent Builder 官方文档：https://www.elastic.co/docs/explore-analyze/ai-features/elastic-agent-builder （文档 1 的链接损坏，去掉多余前缀后即此地址，未验证可达）【文档1】
- 创建 AI 推理模型：https://help.aliyun.com/zh/es/user-guide/create-an-ai-inference-model 【文档1】
- 支持的服务列表：https://help.aliyun.com/zh/open-search/search-platform/developer-reference/list-of-supported-services 【文档1】
- 内容生成服务：https://help.aliyun.com/zh/open-search/search-platform/developer-reference/openai-api-details 【文档1】
- 文本向量化：https://help.aliyun.com/zh/open-search/search-platform/developer-reference/text-vectorization 【文档2】
- 写入 IMDB 数据并用 Agent Builder 分析：https://elasticstack.blog.csdn.net/article/details/162719025 【文档2】
- Workflows 系列文章：https://blog.csdn.net/ubuntutouch/category_13123998.html 【文档2】
- Agent 引擎版用户指南：https://help.aliyun.com/zh/es/ai-engine-edition-user-guide 【文档3】
- DiskBBQ 与向量检索：https://help.aliyun.com/zh/es/user-guide/vector-retrieval-diskbbq-and-knn 【文档3】
- 无状态架构与资源规划：https://help.aliyun.com/zh/es/user-guide/stateless-architecture-and-resource-planning 【文档3】
- ES 免费试用：https://free.aliyun.com/?productCode=elasticsearch 【文档2】【文档4】
- ES 智能运维助手：https://help.aliyun.com/zh/es/user-guide/es-smart-ops-agent 【文档4】
- AgentHack Shanghai 活动页：https://elasticstack.blog.csdn.net/article/details/169921266 （见于文档 1 页面的「相关推荐」，不属于正文）

## 附：文档中的请求与代码

```
# 模型服务 URL（host 来自 AI 搜索开放平台 API Keys 页的「访问域名」）
http://{host}/compatible-mode/v1/embeddings
http://{host}/compatible-mode/v1/chat/completions

# Dev Tools 验证嵌入端点（返回 200，147 ms）
POST _inference/alibaba_text_embedding
{ "input": "The sky above the port was the color of television tuned to a dead channel." }
# -> {"text_embedding":[{"embedding":[ ... ]}]}
GET _inference/_all

# mapping 片段
"overview":          {"type": "text", "copy_to": ["overview_semantic"]}
"overview_semantic": {"type": "semantic_text", "inference_id": "<你的端点 ID>"}

# Python 客户端（环境变量 ES_URL / ES_API_KEY）
Elasticsearch(es_url, api_key=es_api_key, verify_certs=True, request_timeout=300)
client.indices.create(index="imdb", body=INDEX_MAPPING)
client.cluster.health(index="imdb", wait_for_status="yellow", timeout="30s")
bulk(client, actions, chunk_size=25, raise_on_error=False)

# ES 连通性（文档 2 的试用集群返回 "number": "9.3.2"）
curl -u elastic:<YourPassword> http://<实例ID>.public.elasticsearch.aliyuncs.com:9200/
```
