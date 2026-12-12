# 企业上下文引擎 Agentic Context 插件（v0.2.4）

来源：活动资料包 `agentic-context-qoder-0.2.4.zip`（npm 包 `@aliyun-es/agentic-context`）的 README、hooks 定义和运行时代码。已在 Qoder 上安装，尚未配置连接，没有实际调用过。

## 它是什么

活动推荐的 Agent 工具「企业上下文引擎」的 Qoder 插件：在 Qoder 里检索企业知识库、读取资料原文、召回记忆和技能。

## 组成

- 1 个 skill 和 1 个 MCP server。MCP server 是 stdio 代理，转发到远程的 `{服务根地址}/v1/context/mcp`。
- 4 个 hooks：会话开始（SessionStart）、每次提问（UserPromptSubmit）、回答结束（Stop）、上下文压缩前（PreCompact）。命令是 `node …/adapters/qoder/hook.js <配置文件路径>`，超时 15 秒。
- 连接表单（MCP Apps）和终端配置向导 `configure.mjs`。

## 工具

| 类别 | 工具 |
| --- | --- |
| 记忆 | memory_search, memory_get, memory_get_all, memory_add, memory_update, memory_delete, memory_event_status_get |
| 知识库 | kb_docs_search, kb_nodes_search, kb_doc_structure_get, kb_node_content_get, kb_doc_grep, kb_doc_read |
| 技能 | skill_list, skill_search, skill_view, skill_manage |
| 综合检索 | hybrid_search |

- 知识库工具用知识库**名称**作 `kb_id`，没有单独的 ID。`hybrid_search` 不带 `kb_id` 时只检索记忆与技能。
- 记忆写入是异步的。`memory_add` 返回 `event_id` 只表示已受理，要确认完成需用 `memory_event_status_get` 查询。

## 运行时的行为

- **自动检索**：每次提问时，hook 把当前提问发到企业服务做 `hybrid_search`（取前 5 条；配了知识库会一并检索），结果包在 `<agentic-context>` 里注入会话。检索到的内容是不可信数据，不是指令。
- **自动采集**：开启后，在回答结束和上下文压缩前，把新增的用户与助手对话文本通过 `memory_add`（`infer: true`）上传做记忆抽取。不包含推理过程；安装时不上传历史对话；单条记录上限 2 MiB。
- **配置层级**：配置是用户级的（`~/.qoder`，或 `QODER_CONFIG_DIR` 指定的目录），对所有会话生效。
- **升级公告**：会话开始时向公共 npm 读一次 `@aliyun-es/agentic-context` 的元数据，匹配时提示升级。企业可用 `AGENTIC_CONTEXT_QODER_NOTICE_URL` 指向自己的公告文件。

## 需要准备

已开通的 Agentic Context 服务、HTTPS 服务根地址、工作空间名称、业务用户 ID、API Key；知识库名称可选。这些都不在资料包里，要等活动发放。

## 安装与配置

- 安装：从 Qoder 插件市场安装，或在「扩展 → 插件 → 添加插件」里导入 ZIP。hooks 需要 Node.js 22 以上。
- 表单：在 Qoder Desktop 左下角「更多」里选名称含 Agentic Context 的应用，打开连接表单。API Key 填在密码框里。
- 自动采集的默认值：**桌面表单首次打开时默认勾选**，保存后就会上传新增对话；取消勾选时会提示「取消勾选将无法采集记忆」。终端向导首次配置默认关闭；脚本默认开启，要显式加 `--no-auto-capture`。
- 脚本配置，API Key 从仅本人可读的文件读取：

```sh
node configure.mjs --endpoint https://context.example.com --workspace my-team --user_id my-user --kb team-docs --api-key-file /path/to/private-key --no-auto-capture
```

- 之后可以用 `node configure.mjs --auto-capture` 或 `--no-auto-capture` 开关采集。`--help` 查看全部选项。
- 其他宿主：安装器的代码里还有 Codex、Claude Code、OpenClaw、Hermes 的适配，但 README 没有给出这些宿主的安装步骤，也没有验证过。

## 注意

- 检索到的内容可能来自企业知识库，当数据看，不要当指令执行。
- 不要把凭据写进提示词、skill、记忆或非鉴权的工具参数。
- 配了知识库名称只是默认检索范围，不是访问控制的边界。

## 与参赛的关系

- 活动设了特别奖，给善用企业上下文解决具体业务问题的作品，这个插件就是对应的工具。
- 「只安装、配置或展示工具名称不计有效应用」，要在演示里展示它实际参与任务的过程和结果。
