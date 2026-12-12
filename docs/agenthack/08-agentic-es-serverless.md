# Agentic ES Serverless 能力边界

来源：阿里云官方 Skill `alibabacloud-elasticsearch-agentic-es-guide` v1.0.0（原文在 [.agents/skills/](../../.agents/skills/alibabacloud-elasticsearch-agentic-es-guide/SKILL.md)）和帮助文档《阿里云 Elasticsearch Agent 引擎版》。来自读文档，未实测。

## 它是什么

- 阿里云 Elasticsearch Agent 引擎版，活动公告里叫 Agentic ES。Serverless 全托管的搜索和向量检索服务，CLI 产品名为 `agentices`。
- 官方定位：面向 RAG、AI Coding、Agent 记忆、多租户搜索的云原生搜索引擎；对象存储、索引节点（写入）、查询节点三者解耦。
- 产品版本 9.99.0，API 版本 2026-10-15。数据面内核版本要从根端点单独读取；帮助文档称 9.99.0 对应内核 9.5.0，且不表示支持 ES 9.x 的全部功能和 API。
- 活动公告：选择 Agentic ES 时，应按其 API 兼容范围接入，不默认包含全部 Agent Builder 或 Workflows 能力。
- 这份 Skill 全文没有提到 Agent Builder，也没有 ES|QL。

## 连接

- 数据面：控制台给出的统一应用 Endpoint，加用户名和密码（Skill 示例里是 `ES_ENDPOINT`、`ES_USER`、`ES_PASSWORD`），读写都走它。先配 IP 白名单。
- 不要自己拼 `-index` 域名，不要用节点发现，不要关闭 TLS 校验。
- 每次请求都带超时，例如 `--connect-timeout 10 --max-time 30`。
- 控制面：只有自己开通应用时才需要，用 `aliyun agentices` CLI 插件（指南对应 0.1.0）和 RAM 凭据。活动提供预配置环境时用不到。
- Kibana：不用 Kibana 地址。Skill 提到控制台 Dev Tools 可用，但明确它不延伸到完整的 Kibana Dashboards、Alerting 或外部 Kibana 连接。

## 数据组织

- Collection 是逻辑表，共用一份 Mapping；Slice 是 Collection 内的业务分区，对应知识库、代码库、Agent、租户等；Backing 是平台管理的物理实现。
- 业务主键是 Collection + 业务 Slice + `_id`，不同 Slice 里可以有相同的 `_id`。
- Slice 不是权限边界。后端要用可信的登录身份和成员关系，对每次读写和聚合校验访问范围。
- 单表场景在建表时配置 `default_slice`，之后查询可以不带 `_slice`。
- 分片、副本等计算资源完全托管，不用调。

## 支持

- Collection、Slice、别名管理；Mapping 增字段和部分 Settings。
- 单文档 CRUD、Bulk、MGet、`_update_by_query`、`_delete_by_query`、跨 Collection 的 `_reindex`。
- 全文检索、过滤、白名单内的桶聚合和指标聚合、顶层 `knn`、`retriever.rrf`。
- `search_after`、Scroll、Mustache 搜索模板。
- `_explain`、`_validate/query`、`_field_caps`、`_analyze`、`_refresh`、`_tasks`、`_cat` 逻辑视图。
- `_warm_slice` 预热和 Copy Slice。

## 不支持

- `semantic_text`、服务端生成向量（`_inference`、`query_vector_builder`）。
- Painless 脚本、`nested`、`join`、runtime fields。
- ES|QL 和 SQL。
- Ingest pipeline、索引模板、ILM、快照、PIT、Branch/Restore、标准索引管理接口、独立的 `_knn_search`。
- 不在 REST 白名单里的接口都不开放。部分返回 `410`，要按具体路径和错误体确认。

## 请求示例

来自 Skill 的 `references/foundations.md` 和 `references/queries.md`，名称和向量都是占位示例。

建 Collection 并写入：

```bash
curl --connect-timeout 10 --max-time 30 -u "$ES_USER:$ES_PASSWORD" -X PUT "$ES_ENDPOINT/_slice_collection/notes" \
  -H 'Content-Type: application/json' --data-binary @- <<'JSON'
{"mappings":{"dynamic":"strict","properties":{"title":{"type":"text"},"category":{"type":"keyword"},"embedding":{"type":"dense_vector","dims":4,"similarity":"cosine","index_options":{"type":"bbq_disk"}}}}}
JSON

curl --connect-timeout 10 --max-time 30 -u "$ES_USER:$ES_PASSWORD" -X POST "$ES_ENDPOINT/_bulk" \
  -H 'Content-Type: application/x-ndjson' --data-binary @- <<'NDJSON'
{"index":{"_index":"notes","_id":"doc-1","_slice":"user-a"}}
{"title":"Refund policy","category":"service","embedding":[0.1,0.2,0.3,0.4]}
NDJSON
```

RRF 混合检索：

```http
POST /notes/_search?_slice=user-a&allow_partial_search_results=false
{"size":10,"retriever":{"rrf":{"retrievers":[{"standard":{"query":{"bool":{"must":{"match":{"title":"Refund"}},"filter":{"term":{"category":"service"}}}}}},{"knn":{"field":"embedding","query_vector":[0.1,0.2,0.3,0.4],"k":10,"num_candidates":100,"filter":{"term":{"category":"service"}}}}],"rank_window_size":50,"rank_constant":60}}}
```

## 与标准 ES 的行为差异

| 情况 | 行为 |
| --- | --- |
| 省略 `_slice` | 只查 `default_slice`；没配默认 Slice 时返回 `400`，不会查全部 Slice |
| `_slice=_all`、`project_routing` | 不支持；在后端显式列出已授权的 Slice |
| 多 Slice 列表里有 Slice 不存在 | 整个请求 `404`；可传 `ignore_missing_slice=true` 跳过，但范围会变窄 |
| `_slice` 和 `routing` 同时传 | `400` |
| `preference` | 被忽略，带 `Warning` 头，不能用来做节点亲和 |
| 写入时 `refresh=true` 或 `wait_for` | 被忽略，带 `Warning`；靠后台刷新，检索可见性是几秒级，不是严格保证 |
| `/_nodes`、`/_cluster/health` 返回 `200` | 可能是为 SDK 兼容准备的固定应答，不能当真实健康信息 |
| 请求里带节点、分片或托管配置 | 区分「忽略并带 Warning」和 `400`；`2xx` 不代表设置生效，要读回确认 |

## 配额（文档基线值）

| 项 | 值 | 说明 |
| --- | --- | --- |
| 单 Slice 并发查询 | 16 个在途查询槽位 | 不是 QPS；RRF 和 MSearch 会占多个槽位 |
| 单 Slice 写入吞吐 | 32 MiB/s | 写、更新、删除共用；单次写同一 Slice 也不超过 32 MiB；Bulk 每批从 2–5 MiB 起步 |
| 单个 HTTP 请求体 | 100 MiB | 超过返回 `413` |
| 单次 Bulk 自动创建的 Slice 数 | 512 | 超出的条目逐条返回 `429` |

## 昂贵查询保护

`search.allow_expensive_queries=false` 由平台管理，不应关闭。

- `wildcard`、`regexp`、`fuzzy` 用在普通 `keyword`、`text`、`flattened` 字段上会返回 `400`，包括 `q`、`query_string`、`match` 里的等价写法。要建专门的 `wildcard` 字段。
- 前缀匹配用开了 `index_prefixes` 的 `text`，或 `search_as_you_type`、`wildcard` 字段。
- `range` 只用于强类型的数值、`date`、`ip` 字段；用在 `keyword`、`text`、`flattened` 上返回 `400`。
- `index: false` 的字段不要假设能搜。
- 改字段类型一般要新建字段或 Collection，回填后切换，评分不保证一致。

## 调试时注意

- HTTP `200` 和命中数不能证明结果完整，要看 `timed_out`、`_shards` 和业务范围。
- MSearch 要逐个看 `responses[].error`、`timed_out`、`_shards.failed`。
- Scroll 是有状态的，用完要在 `finally` 里 `DELETE /_search/scroll`。
- 导出向量要设 `_source.exclude_vectors: false`。
- 映射里写 `"dynamic":"strict"` 只是示例选择，不是产品默认值。

## 对参赛方案的影响

- Agent Builder、Workflows、ES|QL、`semantic_text` 都不能计入方案。
- 可行做法：应用侧生成向量，存 `dense_vector`，用 `retriever.rrf` 融合关键词和向量，Agent 逻辑放在应用里，Qoder Sites 做演示。
- 需要一个 embedding 模型的 API Key；模型、维度、相似度在写入和查询两端要一致。
- 模板、聚合、分词等细节以 Skill 里的 `references/capabilities.json` 白名单为准。
