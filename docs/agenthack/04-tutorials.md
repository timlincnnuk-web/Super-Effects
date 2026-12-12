# 教程笔记：DeepSeek、哈利波特问答、部署、EIS、向量搜索

来源：Elastic 中国社区官方博客的五篇文章。来自读文档，未实测。文中【文档N】对应下列来源。

- 文档 1：[Elasticsearch：在 Elastic 中玩转 DeepSeek R1 来实现 RAG 应用](https://elasticstack.blog.csdn.net/article/details/145532862)
- 文档 2：[哈利波特问答 Agent Builder + Workflow 教程](https://blog.csdn.net/ubuntutouch/article/details/171020174)
- 文档 3：[部署指南](https://elasticstack.blog.csdn.net/article/details/99413578)
- 文档 4：[通过 Cloud Connect 使用 EIS 为自管理 Elasticsearch 提供托管云推理](https://www.elastic.co/search-labs/blog/cloud-connect-elastic-inference-service)
- 文档 5：《向量搜索的快速介绍》第一部分（文中未显示 URL）

五篇文档均已读到全文，内容以首次成功抓取的版本为准。有两处与预期不符，先说明：

- **文档1 没有 Agent Builder 内容**：全文是 Playground + 连接器 + Python，没有“创建 DeepSeek 推理端点”的 API 步骤，也没有把 DeepSeek 选为 Agent 推理模型的章节。
- **文档5 是纯理论文章**：《向量搜索的快速介绍》，无版本、license 或实操示例。

## A. DeepSeek【文档1】

- 文档基于 Elastic Stack 8.17.1；创建 OpenAI 连接器前需开启白金版 30 天试用【文档1】
- 用 `_inference` API 创建 DeepSeek 端点的请求体：文档未说明【文档1】
- 在 Agent Builder 里选 DeepSeek 的步骤：文档未说明【文档1】
- 最接近的替代是文档2 的做法：建 OpenAI 连接器，再在 Agent 页面左侧选它（这是我的跨文档推断，文档1 本身没写）【文档2】

本地 Ollama：
```bash
docker run -d -v ./ollama:/root/.ollama -p 11434:11434 --name ollama ollama/ollama
docker exec -it ollama ollama pull deepseek-r1:7b
curl http://localhost:11434/v1/chat/completions -d '{
  "model": "deepseek-r1:7b", "stream": false,
  "messages": [{"role":"system","content":"...context..."},{"role":"user","content":"问题"}]}'
```

DeepSeek 官方 API：
```bash
curl https://api.deepseek.com/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <DeepSeek API Key>" \
  -d '{"model":"deepseek-chat","messages":[{"role":"system","content":"You are a helpful assistant."},{"role":"user","content":"中国最长的河流是什么？"}],"stream":false}'
```

Kibana 连接器（供 Playground 使用）：
```
Provider:        OpenAI -> other (OpenAI Compatible Service)
URL:             https://api.deepseek.com/chat/completions   (本地: http://localhost:11434/v1/chat/completions)
Default model:   deepseek-chat                                  (本地: deepseek-r1:7b)
API Key:         真实 key                                       (本地可填任意非空值)
```

```python
openai_client = OpenAI(api_key=OPENAI_API_KEY, base_url="https://api.deepseek.com/v1")  # 本地: http://localhost:11434/v1
resp = openai_client.chat.completions.create(model="deepseek-chat", messages=[...], stream=False)
```

## B. 哈利波特教程【文档2】

- **数据**：上传 PDF `harrypotter_sorcerers_stone_chapter_5.pdf`（“文件从这里下载”的 URL 文中未显示）【文档2】
- **前置**：阿里云控制台 → AI搜索开放平台 → API Keys 开通；区域选华北2（北京），记下访问域名【文档2】
- **Embedding 模型**：在“文本向量”页选，不要选 turbo【文档2】
- **连接器 1**：Agent → Connect LLM → 建 Alibaba Embedding 连接器，在 Additional settings 里编辑 Inference ID，会在 ES 创建推理接口【文档2】
- **连接器 2**：Alibaba Qwen 要选 OpenAI 连接器，不是 AI Connector【文档2】
- **索引与写入**：集成 → 上传文件 → 填 Index name → Advanced options 加 semantic text field → 选 Inference endpoint → Add → Import【文档2】
- **创建 Agent / Tool 的 API 请求**：文档未说明，全部是界面操作【文档2】
- **测试**：Agent 页面右侧选 Potter Answers，左侧选 Alibaba qwen 连接器，输入问题【文档2】

界面各步填写的字段：
```
Index name:            harrypotter
Copy to field:         content_vector
Tool Type:             Index search
Tool ID:               potter.chapter.5
Target pattern:        harrypotter
Agent ID:              potter-answers
Display Name:          Potter Answers
测试问题: What is Quidditch, and which Hogwarts House does Hagrid warn Harry against, linking it to dark wizards?
```

Workflow：
- 9.3 中为测试阶段，要先在 Kibana → Stack Management → 高级设置里开启（开关名文中未显示）【文档2】
- 触发器是 `manual`，在 YAML 编辑界面里编辑并运行测试【文档2】
- **调用方向是 Workflow 调 Agent**，不是 Agent 调 Workflow；反向调用文档未说明【文档2】

```yaml
name: Call Agent workflow
enabled: false
description: This is a new workflow
triggers:
  - type: manual
steps:
  - name: potter_agent
    type: kibana.request
    with:
      method: "POST"
      path: "/api/agent_builder/converse"
      headers:
        kbn-xsrf: "true"
      body:
        agent_id: potter-answers
        input: "What is Quidditch, and which Hogwarts House does Hagrid warn Harry against, linking it to dark wizards?"
    timeout: 10m
    on-failure:
      retry:
        max-attempts: 3
  - name: get_conversation
    type: kibana.request
    with:
      method: "GET"
      path: "/api/agent_builder/conversations/{{steps.potter_agent.output.conversation_id}}"
      headers:
        kbn-xsrf: "true"
  - name: hello_world_step
    type: console
    with:
      message: "{{ steps.get_conversation.output.rounds[0].response.message}}"
```

Embedding 接口地址：
```
http://default-xxx.platform-cn-beijing.opensearch.aliyuncs.com/compatible-mode/v1/embeddings
```

## C. 部署指南【文档3】

- **归档包**（`.tar.gz` / `.zip`，Linux / macOS / Windows）：校验 sha512、解压，`./bin/elasticsearch` 启动；示例版本 7.3.0【文档3】
- **Docker / docker-compose**：可一次装多个 Stack 组件，细节指向另文【文档3】
- **DEB / RPM**：自带启动脚本，自动配置 `vm.max_map_count`【文档3】
- **start-local 脚本**：列在 8.x/9.x 安装清单里，适合本地快速起 Stack【文档3】
- **云端**：Elastic Cloud、阿里云，各指向另文【文档3】
- 8.x 起默认启用安全，步骤略有差异，文中另列了约 20 篇 8.x 专题文【文档3】
- 阿里云 ES 9.4、Elastic Cloud Serverless 的开通步骤：文档未说明【文档3】

```bash
curl -fsSL https://elastic.co/start-local | sh
```

## D. EIS 与 Semantic Search

**EIS【文档4】**
- Elastic Inference Service 通过 Cloud Connect 让自管理集群把推理外包给 Elastic Cloud 的 GPU；文本加密上传、用完即弃，向量存回本地【文档4】
- 适用场景：本地或私有云集群没有 GPU、CPU 跑模型拖慢索引吞吐，想做语义搜索或 RAG【文档4】
- 版本 / license：Elastic Stack 9.3 的 Elastic Enterprise 自管理客户【文档4】
- 附带预配置的 Anthropic 连接器（Claude 3.7、Claude 4.5），无需自己的 API key【文档4】
- 开启路径：Stack Management → Cloud Connect → Connect to Elastic Cloud → 找到 Elastic Inference Service → Enable【文档4】
- 阿里云 ES 9.4 或 Serverless 上是否可用：文档未说明【文档4】

```json
PUT /semantic-search-eis
{ "mappings": { "properties": { "text": { "type": "semantic_text", "inference_id": ".jina-embeddings-v3" } } } }

POST /semantic-search-eis/_doc
{ "text": "Aberdeen Football Club" }

GET /semantic-search-eis/_search
{ "query": { "match": { "text": "soccer" } } }
```

**Semantic Search【文档5】**
- 三篇系列的第 1 篇，只讲概念：词汇搜索与向量搜索对比、嵌入向量、距离函数（L1、L2、Linf、余弦、点积）、ANN 算法（KD 树、IVF、量化、HNSW、LSH）【文档5】
- 适用场景：图像、视频、音频、原始文本等非结构化数据的自由文本查询；与词汇搜索互补【文档5】
- 版本 / license / 最小示例：文档未说明；实操在第 2 篇（ES 中设置向量搜索）和第 3 篇（混合搜索）【文档5】

## E. 坑、定位与延伸链接

**坑与注意事项**
- **文档1**
  - Playground 需要 `xpack.encryptedSavedObjects.encryptionKey`，用 `bin/kibana-encryption-keys generate` 生成后写入 `kibana.yml` 并重启【文档1】
  - 8.17 连接器页对 Ollama 的测试有故障，8.18 才修复【文档1】
  - 本地 Ollama 推理很慢【文档1】
  - R1 回答带 `<think>` 标签，中英混杂，每次输出不同【文档1】
  - Playground 生成的代码随版本变化（9.1.2 改用 `retriever.semantic`）【文档1】
- **文档2**
  - Embedding 不要选 turbo；Qwen 必须用 OpenAI 连接器【文档2】
  - Workflow 默认 `enabled: false`，需手动开启【文档2】
  - 调 Agent 设了 10m 超时并重试 3 次，说明 Agent 响应慢【文档2】
- **文档3**
  - macOS 需 `xattr -r -d com.apple.quarantine jdk.app`【文档3】
  - Linux 需 `sysctl -w vm.max_map_count=262144`【文档3】
  - 对外绑定要设 `network.host: 0.0.0.0` 和 `discovery.type: single-node`【文档3】
  - 7.0 起自带 JDK【文档3】
- **文档4**：连接流程里出现“用 Elastic Cloud 凭证认证”这一步（具体的网络连通要求文中未展开）【文档4】
- **文档5**：高维下 KD 树和 IVF 有维数灾难；量化不等于降维；向量归一化后点积等于余弦【文档5】

**一句话定位与链接**
1. 文档1：DeepSeek 接入 ES 做 RAG 的 Playground / Python 全流程（8.17.1）【文档1】
   - 数据：https://www.gutenberg.org/cache/epub/11/pg11.txt
   - 文中提到的《Agentic RAG 详解》等文未显示 URL
2. 文档2：阿里云 Embedding + Qwen + Agent Builder + Workflow 调 Agent 的端到端教程（9.3）【文档2】
   - “Workflows | Elastic Docs”和“AI搜索开放平台 文档”在文中未显示 URL
3. 文档3：ES 自管理安装总览（归档 / Docker / 包管理 / 云），示例偏旧【文档3】
   - https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.3.0-linux-x86_64.tar.gz
   - https://elastic.co/start-local
4. 文档4：EIS via Cloud Connect 为自管理集群提供托管推理【文档4】
   - 原文：https://www.elastic.co/search-labs/blog/cloud-connect-elastic-inference-service
5. 文档5：向量搜索概念入门（系列第 1 篇）【文档5】
   - 原文 "A quick introduction to vector search"（Elastic Labs）及第 2、3 篇在文中未显示 URL

**建议补查**：Agent Builder 里配置 DeepSeek 的官方文档、Workflows 官方文档、阿里云 ES 9.4 的 Agent Builder 开通条件。
