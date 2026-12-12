# 写入数据：start-local、Python bulk、Qoder 导入 CSV

来源：Elastic 中国社区官方博客的四篇文章。来自读文档，未实测。文中【文档N】对应文末「四篇原文」。

四篇正文都已读到全文；文档 2 页面标题实际是「…对它进行分享」。

## A. start-local
- 前置只有 Docker Desktop（Windows 另装 WSL），仅供本地开发，不能用于生产【文档1】
- 一条命令拉起 ES 9.4.4 和 Kibana 9.4.4，生成目录 elastic-start-local，内含 compose 文件、.env 和启停脚本【文档1】
- 地址与凭据：Kibana 在 5601、ES 在 9200，用户名 elastic；密码和 API Key 随机生成，打印在安装输出里，也存在 .env【文档1】
- 许可证：一个月试用、含全部功能，到期回落为 Basic，到期日写在 .env【文档1】
- 默认没有可用 LLM，要三选一：Add inference endpoint（文中以 DeepSeek 为例）、配置连接器、Cloud Connect（需 Elastic Cloud 账号）【文档1】
- 可选下载 E5 嵌入模型，会自动创建 inference endpoint；ML 起不来时调大 Docker Desktop 内存【文档1】

```
curl -fsSL https://elastic.co/start-local | sh
./start.sh      # 重启；./stop.sh 停止；docker ps 查看容器
# .env 中的凭据项（值随机生成）
ES_LOCAL_PASSWORD=...   ES_LOCAL_API_KEY=...   ES_LOCAL_LICENSE_EXPIRE_DATE=...
# Add inference endpoint 表单（DeepSeek 示例，来自截图）
Service: DeepSeek | API Key: <DeepSeek 的 key> | Model ID: deepseek-chat
Model task type: chat_completion | Inference endpoint ID: deepseek-chat_completion
# 验证
GET _inference/_all
POST _inference/.multilingual-e5-small-elasticsearch
{ "input": "The sky above the port was the color of television tuned to a dead channel." }
```

## B. 写入方式、mapping、chunk
- 文档1、2：Python 脚本 ingest_imdb.py，用 bulk 帮助函数逐批写入，chunk_size 为 50，连接信息放 .env【文档1】【文档2】
- 文档2 另一条路：用 Kibana 的 Upload file 导入，再手改 mapping【文档2】
- 文档1、2 的 mapping：overview 同时支持全文和语义检索，靠 copy_to 复制到 semantic_text 子字段；其余字段是 keyword 和 double【文档1】【文档2】
- 文档3：Qoder 调用 skill 自带的 ingest.js，加 --infer-mappings 让 ES 自动推断字段类型，没有语义字段【文档3】
- 文档4：Claude Code 调 Elastic agent skills 的 ingest.js，提示词里指定 location 为 geo_point【文档4】
- chunk 大小只有文档1、2 写明；文档3、4 文档未说明【文档3】【文档4】

```
# 文档1、2：文档未给出 pip 安装命令，脚本 import 了 dotenv、elasticsearch、elastic_transport
DELETE imdb                      # 改用 Python 前先删掉 Upload file 建的索引
# .env: ES_URL="http://localhost:9200"  ES_API_KEY="<KEY>"
python ingest_imdb.py
GET imdb/_search
GET imdb/_mapping
DELETE /_ml/trained_models/.multilingual-e5-small-elasticsearch?force=true   # E5 装失败时
# 文档3
node scripts/ingest.js --file imdb_movies.csv --infer-mappings --target test \
  --node https://localhost:9200 --api-key "<KEY>" --delete-index
# 文档4：启动 VSCode 前导出
export ELASTICSEARCH_URL="https://localhost:9200"
export ELASTICSEARCH_API_KEY="<KEY>"
export ELASTICSEARCH_INSECURE="true"
```
```json
"overview": { "type": "text", "copy_to": ["overview_semantic"] },
"overview_semantic": { "type": "semantic_text", "inference_id": ".multilingual-e5-small-elasticsearch",
  "model_settings": { "service": "elasticsearch", "task_type": "text_embedding",
                      "dimensions": 384, "similarity": "cosine", "element_type": "float" } },
"genre": { "type": "keyword" }, "date_x": { "type": "keyword" }, "score": { "type": "double" }
```

## C. Qoder 导入 CSV
- 用法是纯对话加内置 skill elasticsearch-file-ingest；MCP 和 Elastic CLI 文档未说明【文档3】
- 四步：一句话提需求；回答连接方式（本地默认、Elastic Cloud、自定义 URL 加 API Key）；自动推断 mapping 并导入；自动验证条数和 mapping【文档3】
- 可直接照搬：下面两句提示词，以及进阶参数 --mappings、--transform、--source-index【文档3】
- 聊天截图补充：Qoder 先进 skill 目录执行 npm install，自签证书时跳过 TLS 校验【文档3】
- 效果：10,178 条，ES 9.5.0，约 30 秒，4 轮对话【文档3】

```
I have an imdb at /Users/liuxg/python/imdb/imdb_movies.csv, please index it to Elasticsearch, and the index name is "test"
I have a Elasticsearch running at @ https://localhost:9200. Please index it to this cluster
# skill 目录（来自截图）：~/.agents/skills/elasticsearch-file-ingest
# Please treat location field as geo_point data type. Ingest the data.csv file into Elasticsearch   <- 文档4 的提示词
```

## D. Agent Builder 实操
- 文档2 没有创建自定义 Agent，只选默认 Elastic AI Agent 和 deepseek 模型后直接提问；API 调用文档未说明【文档2】
- 文档2 的测试问题：哪一年生产的电影最多、哪类电影最多，由 Agent 自己推理 ES|QL 作答【文档2】
- 文档1 建工具：Manage components 进 Tools 点 New tool，Type 选 ES|QL，填 Tool ID、Description 和查询语句，点 Save & test【文档1】
- 文档1 建 Agent：Agents 点 New agent，填 Agent ID、Display name、Custom Instructions；默认已勾 6 个 platform.core.* 工具，再勾自建工具，Save 后点 Chat 测试【文档1】
- 自建工具的好处：不让 LLM 每次重新推理 ES|QL，更快、省 token、结果一致【文档1】
- 通过 API 调用 Agent 的方法文档未说明【文档1】【文档2】

```
FROM imdb
| STATS movie_count = COUNT(*) BY genre
| SORT movie_count DESC
| LIMIT 100
```

## E. 坑、定位、延伸
- 文档1 是 start-local 入门文；保存 inference endpoint 时开着 VPN 可能失败【文档1】
- 文档2 是 IMDB 数据的端到端范例；「调整后 mapping」把 date_x 写成 date，但随后查到的 mapping 里仍是 keyword，以实际为准【文档2】
- 文档3 是 Qoder 零代码导入演示；正文和截图明文贴出 API Key，不要照抄【文档3】
- 文档4 是 Claude Code 加 Elastic skills 的最短示例；安装 skill 的步骤在另一篇文章【文档4】
- 语义检索的查询写法四篇都文档未说明【文档1】【文档2】【文档3】【文档4】
- 延伸链接的完整 URL 见文末 Sources

## Sources

四篇原文：
- [用 start-local 脚本在本地运行 Elastic Stack 并创建 AI agents（文档1）](https://blog.csdn.net/UbuntuTouch/article/details/163474343)
- [如何写入 IMDB 电影数据并针对它运用 AI Agent Builder 对它进行分享（文档2）](https://blog.csdn.net/UbuntuTouch/article/details/162719025)
- [使用 Qoder 将 CSV 文件导入 Elasticsearch（文档3）](https://blog.csdn.net/UbuntuTouch/article/details/170033454)
- [如何通过 Claude Code 来写入 CSV 数据到 Elasticsearch（文档4）](https://blog.csdn.net/UbuntuTouch/article/details/162122725)

文中给出的延伸链接：
- [GitHub - elastic/start-local](https://github.com/elastic/start-local)
- [elastic/agent-skills（skills/elasticsearch，含 ingest.js）](https://github.com/elastic/agent-skills/tree/main/skills/elasticsearch)
- [Elastic 的 AI agent skills](https://elasticstack.blog.csdn.net/article/details/160967240)
- Elastic AI agent builder 介绍：[一](https://elasticstack.blog.csdn.net/article/details/152212513)、[二](https://elasticstack.blog.csdn.net/article/details/153689733)、[三](https://elasticstack.blog.csdn.net/article/details/154293247)、[四](https://elasticstack.blog.csdn.net/article/details/155194636)、[五](https://elasticstack.blog.csdn.net/article/details/155241617)
- [你的第一个 Elastic Agent：从单个查询到 AI 驱动的聊天（二）](https://elasticstack.blog.csdn.net/article/details/155064514)
- [Elasticsearch：在 Elastic 中玩转 DeepSeek R1 来实现 RAG 应用](https://elasticstack.blog.csdn.net/article/details/145532862)
- [跳过 MLOps：通过 Cloud Connect 使用 EIS 为自管理 Elasticsearch 提供托管云推理](https://elasticstack.blog.csdn.net/article/details/157769789)
- [使用 start-local 脚本在本地运行 Elasticsearch](https://elasticstack.blog.csdn.net/article/details/143747798)
- [Elastic 中国社区官方博客 Hackathon 专栏](https://blog.csdn.net/ubuntutouch/category_13170362.html)

文档2 提到但没有抓到链接的两篇，只能按标题去找：《Elasticsearch：使用 Docker 来启动 Elastic Stack 并设置 AI Agent Builder》和《Elasticsearch：Retrievers 介绍 - Python Jupyter notebook》。

补充搜索结果（同一作者，只看到标题，正文未读）：
- [AgentHack Shanghai｜基于阿里云AI搜索 Elasticsearch x Qoder 构建AI Agent应用](https://blog.csdn.net/UbuntuTouch/article/details/169921266)
- [如何为阿里云 Elasticsearch 创建推理端点，连接器，Workflow 并写入数据](https://blog.csdn.net/UbuntuTouch/article/details/162767283)
- [Elasticsearch：为 AI Agent builder 创建 skill plugin](https://blog.csdn.net/UbuntuTouch/article/details/160941620)
