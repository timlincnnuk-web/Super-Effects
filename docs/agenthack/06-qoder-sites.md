# Qoder Sites 与参考样例

来源：Qoder 官方文档、qoder.cn 官网、GitHub 样例仓库。来自读文档，未实测。文中括号里的 `docs.qoder.com/zh/qoder/sites`、`docs.qoder.com/zh/cli/sites`、`qoder.cn` 是来源页面，「同上」指与上一条相同。

资料都能打开，但有三个缺口：公开文档没有站点 descriptor 文件、自定义域名和额度数字的说明；样例仓库只有一个项目；`qoder.cn/pricing` 的套餐内容没抓到。

## A. Qoder Sites

**定位与版本**
- 在 Qoder 中通过对话创建网站，直接预览、修改、发布，分「个人版」和「企业版」两种（docs.qoder.com/zh/qoder/sites）。
- 适用版本：个人 Free、Lite、Pro、Pro+、Ultra，企业 Teams、Enterprise（同上）。
- 个人 Free 版仅支持静态网页部署，不支持数据库与存储服务（同上）。

**创建**
- 入口：导航栏「更多 → 站点 → 添加站点」，Qoder 打开新任务，输入框引用 `@sites`（同上）。
- 可选起步模版（作为附件），或直接写需求；只有 `@sites` 标签、没有文字或就绪附件时不能发送（同上）。
- CLI 侧有三个入口：会话内自然语言、`/sites` 面板、`qoder sites` 子命令（docs.qoder.com/zh/cli/sites）。内置四个 Skills：`sites-building`、`sites-build-agent-app`、`sites-hosting`、`sites-management`（同上）。
- 站点项目目录结构、descriptor 文件名与格式：文档未说明。唯一线索是Qoder 产品内置 Skill 列表里的一句「`.<site-name>.qoder.site` descriptor 标识站点」，公开网页文档里查不到。

```bash
qoder sites list
qoder sites operations
qoder sites describe <operation>
qoder sites <operation> [--input <JSON> | --input-file <path>]
```

**预览**
- 点击回复中的网站产物卡片，在右侧「站点」面板打开预览，可全屏（docs.qoder.com/zh/qoder/sites）。
- 调整方式三种：设计画布直接改、对话提修改、面板「标注」点选元素（同上）。
- 没有独立的本地预览命令：文档未说明。

**发布与网址**
- 站点面板右上角「发布」→ 状态变「已发布」→ 打开发布详情查看网站地址 →「访问」（同上）。
- CLI 对应 `prepare_site`、`publish_site`、`get_publish_status`（docs.qoder.com/zh/cli/sites）。
- 预览与已发布版本分开，修改后必须再次发布才生效（docs.qoder.com/zh/qoder/sites）。
- AI 生成内容标识无法去除（同上）。

**域名与权限**
- 自定义域名：文档未说明。只能改「地址前缀」，后缀固定（更多 → 设置 → 常规）（同上）。
- 访问范围在「分享 → 更改访问范围」设置，新站点默认仅自己可访问（同上）：
  - 个人版：仅自己、仅受邀用户（邮箱或 Qoder UID）、任何人都可访问；选公开需点「允许公开访问」确认。
  - 企业版多一档「组织成员可访问」；公开需管理员先开放互联网可见权限。
- 受限站点的访问者必须登录有权限的 Qoder 账号，转发链接不会增加权限（同上）。

**后端能力**
- Agent：站点可调用 Qoder Cloud Agents 的 Agent 服务，在访问者操作后处理数据、联网取数、生成文本或图片，产出保存到站点数据库与存储（同上）。
- 数据库：操作有 `get_database_schema`、`create_database_migration`、`apply_database_migration`、`query_database_rows`（docs.qoder.com/zh/cli/sites）。
- 存储：`upload_storage_file`、`delete_storage_object`、`list_storage_objects`（同上）。
- 云函数：文档只称「Server Functions」，仅列出 `get_function_logs`；如何编写和调用，文档未说明（同上）。
- Secret：`/sites` 面板「环境变量（Secrets）」可添加、替换、删除，值只写不可读回（同上）。
- 站点如何直连外部 Elasticsearch（如阿里云 ES）：文档未说明。

**额度与付费**
- 上线初期限时免费，有使用额度；账号下所有站点用量合并计算，额度可能动态调整（docs.qoder.com/zh/qoder/sites）。
- 达上限后新建站点可能受限，用量高的站点可能暂停公开访问（同上）。具体数字文档未说明。
- 不强制 Pro，但 Free 只能静态部署（同上）。
- qoder.cn 首页定价说明：新用户免费试用两周专业版，之后付费或降级免费版，按 Credits 计量（qoder.cn）。

**qoder.cn 官网**
- 定位是「智能体工作台，以编程智能体为核心引擎」（qoder.cn）。
- 产品家族：桌面端、移动端、IDE、JetBrains 插件、CLI、Agent SDK、Cloud Agents、QoderWake、企业版（同上）。
- 首页没有「Quest 模式」和「MCP」字样；只有页脚的「能力市场」链接（/marketplace）（同上）。

## B. mcp-use 样例仓库

仓库 `mcp-use/mcp-use-elastic-hack-a-night` 只有一个样例项目 "Elastic MCP Agent"，不是多个（github.com/mcp-use/mcp-use-elastic-hack-a-night）。

- **用途**：在海量 MCP server 中搜索，并动态连接到 server 执行任务。
- **技术栈**：Python + uv；`mcp-use 1.3.10`（`MCPClient`、`MCPAgent`）；`langchain 0.3` + `langchain-anthropic`（`claude-3-7-sonnet-latest`）；`elasticsearch 9.1.0` 客户端。
- **文件**：`agent/agent.py`、`agent/server_manager.py`、`agent/utils.py`、`chat.py`、`run.py`、`search.py`、`ELASTIC_RESOURCES.md`、`server_dataset/public_servers_rows.csv`（约 1.1 MB）。
- **ES 集成**：Elastic Cloud Serverless 上传 CSV 建索引 `public_servers`，README 给出字段 mapping；`search.py` 用 `retriever.standard` + `multi_match`（字段 `description`）。
- **环境变量**：`ELASTIC_INDEX_URL`、`ELASTIC_API_KEY`、`ANTHROPIC_API_KEY`。

```bash
git clone git@github.com:mcp-use/mcp-use-elastic-hack-a-night.git
uv venv && source .venv/bin/activate
uv pip install -r requirements.txt
python search.py     # 先验证检索
python chat.py       # 或 python run.py
```

**README 对参赛者的建议**
- 技术栈不限，但强烈建议用 mcp-use 的 `MCPAgent`，至少用 `MCPClient`。
- 加分项一：server 需要凭据时向用户询问。
- 加分项二：同时连接多个 server。
- 搜索返回的 `config` 有两种格式（带或不带 `mcpServers` 外层），要写函数归一化，README 给了 `normalize_server_config`。
- 示例 `ElasticServerManager` 每步刷新模型可用工具；`ELASTIC_RESOURCES.md` 给了按 star 数和更新时间加权排序的 `function_score` 等查询。

**注意事项**
- README 写的 CSV 文件名是 `public_server_rows.csv`，实际文件是 `server_dataset/public_servers_rows.csv`。
- 仓库 `.env.example` 里带有一段已填入的 Elastic API key 和地址，来源无法验证，不建议直接用。
- README 面向原活动的 Discord 领 key，没有任何 Qoder、Qoder Sites 或阿里云 ES 的内容。

## C. 4 小时交付推荐流程（仅归纳文档内容）

1. **赛前确认版本**：需要数据库或 Agent 能力就不能用 Free；具体哪一档可用，文档未说明，建议赛前实测（docs.qoder.com/zh/qoder/sites）。
2. **创建**：「更多 → 站点 → 添加站点」，用 `@sites` 加模版或需求。需求写明使用者、要解决的问题、展示的信息、用户能做的操作，并附一句「先生成预览，暂不发布」（同上）。
3. **Agent 部分**：写明访问者提交什么、产出什么、结果如何展示和保存（同上）。
4. **数据存放**：需要保存用户修改时说明用途。浏览器本地存储的数据不随发布同步给他人；要跨设备就存站点数据库（同上）。
5. **预览验收**：在站点面板完整提交一次 Agent 任务，确认结果正确且已保存，再用画布、对话或标注调整（同上）。
6. **发布并放开访问**：点「发布」，在发布详情复制网址；再到「分享 → 更改访问范围」选「任何人都可访问」并确认，评委才能免登录打开（同上）。
7. **留出重发时间**：每次修改后都要重新发布才对外生效（同上）。
8. **演示证据**：「更多 → 访问统计」可看访问次数和独立访客；检索结果截图需在预览里自备（同上）。
9. **额度风险**：限免额度可能触顶导致公开访问暂停，建议尽早发布（同上）。

**文档中的空白**：站点如何接入阿里云 ES 没有任何说明。文档化的路径只有 Agent 服务的「联网取数」、站点数据库与存储、Secrets 环境变量三条，能否跑通需赛前验证。

## D. 无法访问或内容缺失

| 链接 | 状态 | 缺失内容 |
|---|---|---|
| https://docs.qoder.com/zh/qoder/sites | 可访问，单页 | 无「自定义域名」「额度与限制」「最佳实践」「数据库」「云函数」子页，`llms.txt` 索引里也没有 |
| https://docs.qoder.com/zh/cli/sites | 可访问 | 只列操作名，无函数编写方法和站点代码结构 |
| https://qoder.cn/ | 可访问 | 无 Quest 模式、MCP、应用市场的介绍，只有能力市场链接 |
| https://qoder.cn/pricing | 已抓取但内容为空 | 页面为脚本渲染，套餐价格和 Credits 额度未取到 |
| https://github.com/mcp-use/mcp-use-elastic-hack-a-night | 可访问 | 只有 1 个样例，没有多项目列表 |
| https://docs.qoder.com/cloud-agents/billing | 未读 | Cloud Agents 计费规则未核对 |
