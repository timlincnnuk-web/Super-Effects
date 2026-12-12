# ToneBridge Research Protocol v0.1

**基线**　2026-12-12 · 依据 Master Brief v0.2 与「数据库检索与建设」完整会话  
**适用范围**　资料发现、筛选、证据采集、候选合并、种子审核与 Elasticsearch 导入。

## 1. 研究分类与来源登记

| 标签 | 研究方向 | 知识记录 |
|---|---|---|
| A | 综合效果器模块目录，包括型号、固件、变体及原型映射 | `device_models`，关联 `devices` |
| B | 真实器材及音色认知，包括箱头、箱体、扬声器、单块、麦克风和拾音器 | `canonical_gear` |
| C | 数字模块参数规格与语义，包括范围、单位、步进、枚举、默认值和使用条件 | `parameter_specs` |
| D | 歌曲及录音音色，包括身份、版本、段落、听感和原始设备主张 | `song_tones` |
| E | 参考预设、链路、使用经验及调节反馈 | `reference_presets`，按主张关联器材或参数 |

在 [SOURCE_REGISTRY.csv](SOURCE_REGISTRY.csv) 中，每个独立发布的来源只占一行。`category_tags` 可同时采用多个标签，按 A–E 排序并用 `|` 连接。页面锚点、文档版次、PDF 页码、仓库文件与条目、Wiki 修订号都属于具体证据定位。一个机构可发布多个独立来源，例如 Neural DSP 的模块清单、手册和编辑器。不同入口转引同一份手册时，证据去重并保留可访问入口。

首次登记沿用 DS-001 至 DS-013 的原有映射，补录从 DS-014 开始。历史查阅或抽查记录填在 `historical_status`。当前核验需要单独记录查阅日期、方法、范围及证据。

| CSV 字段 | 填写规则 |
|---|---|
| `source_id`、`source_name`、`publisher`、`source_type`、`canonical_url` | 稳定 ID、来源名称、发布者、来源类型和规范入口。类型用原厂目录、官方手册、社区资源等相应英文值。 |
| `category_tags`、`coverage`、`granularity`、`locator_hints` | 分类、覆盖、颗粒度与定位入口。`locator_hints` 可用 ` | ` 连接多条路径。 |
| `research_priority`、`quality_notes`、`next_action` | `P0`、`P1`、`later` 为研究优先级。质量描述记录适合支持的主张、覆盖缺口和已见问题。下一步写可执行动作。 |
| `origin`、`origin_ref`、`historical_status` | `conversation` 为历史会话，`master_brief` 为任务书，`conversation_with_lookup` 为历史线索加本轮入口补查，`new_lookup` 为本版新增线索。`origin_ref` 存会话消息 ID、文档章节或入口依据。 |
| `current_check_status`、`checked_on` | `not_checked` 时日期留空。`entry_checked` 只确认入口和基本用途。后续做字段或实机核验时用 `sample_checked` 或 `scope_verified`，填日期（`YYYY-MM-DD`），在审查记录中链接实际覆盖的条目。 |
| `license_status`、`license_notes` | `unknown` 为未确认。`reported_mixed`、`reported_restricted`、`reported_no_data_grant` 为历史线索，分别表示可能混合授权、有限制、未找到数据授权。审查后按具体材料与用途记 `confirmed_allowed`、`confirmed_restricted` 或 `confirmed_prohibited`，并附范围与出处。 |
| `ingest_approval`、`pipeline_status` | 审批用 `not_approved`、`approved`、`rejected`。处理状态可用 `registered`、`triage`、`staged`、`seed_ready`、`indexed`、`deferred` 或 `retired`。来源层的 `approved` 仅覆盖审批记录所列的材料和用途。 |

CSV 使用 UTF-8、逗号分隔和首行列名。缺失值留空。来源筛选同时看相关性、出处及可信度、颗粒度、版本匹配、可复核性。高优先级和高质量均独立于许可与入库批准。

## 2. 主控、稳定 ID 与去重

「数据库检索与建设」会话作为数据研究主控。现阶段由一个主控模型完成首批取样、分类和合并，领域负责人审核证据与听感，Timo 负责工程契约、导入与集成。数据契约稳定后，Kimi 或其他专项会话可按任务范围搜索、读手册、提取参数及交叉核对。统一使用同版 Master Brief、Registry 和 Protocol。专项研究交回候选批次，正式分配、许可决策和并入由主控统一协调并经项目成员审核。

| 对象 | 稳定规则 | 示例 |
|---|---|---|
| 来源、研究任务、证据、参考预设 | 主控顺序分配 `DS-NNN`、`R-NN`、`EV-NNN`、`PRE-NNN`，超出位数顺延。`PRE` 用于整理入库的参考预设。 | `DS-006`、`R-03`、`EV-001`、`PRE-001` |
| 真实器材 | `gearId` 使用品牌、型号及必要的硬件变体。 | `ibanez_ts808` |
| 产品与数字模型 | `deviceId` 标识精确 SKU。`modelId` 使用已登记的设备前缀、模块语义和必要的通道／变体。 | `neural_dsp_quad_cortex`、`qc_green_808` |
| 参数 | `paramId` 为模块内部稳定键。跨记录引用用 `modelId.paramId`，固件规格另带适用区间。 | `qc_green_808.overdrive` |
| 歌曲、录音、段落 | `songId` 按歌曲与艺术家稳定标识。另定 `recordingId` 和其下的 `sectionId`，保留外部 ID 与别名。 | 歌曲键如 `larry_carlton_room_335`。录音和段落待识别后定键。 |
| 音色词 | `tagId` 采用词汇表中的稳定语义键。 | `mid_forward` |

例值展示命名格式。术语与 JSON 字段以 GitHub 上审核后的 Schema 为准。稳定语义键采用小写蛇形命名。显示名、URL 或转写变化保留原 ID，更新别名或链接。拆分、合并、废弃均保留旧 ID 与重定向或替代关系，已发 ID 不重用。相同参数在不同固件的规格发生变化时，保留参数标识及各自适用的规格记录。索引键可用参数全名加稳定规格版本键，防止后一次导入覆盖适用其他固件的记录。

主控合并按以下顺序执行。

1. 查 Registry 的发布者、项目、规范 URL、别名和镜像关系。规范化跟踪参数和无意义的锚点，同时保留指向不同产品、文档版次或条目的必要参数。已有来源复用 DS 并补标签。新来源先给批内临时键。
2. 查实体与变体。真实器材用品牌、型号、年代／电路变体。数字模块用精确 SKU、厂商内部键（如可得）、显示名、类别与变体。歌曲先按艺术家和标题，再按录音、发行和段落消歧。预设按发布者、原始条目和修订版定位，再比较目标 SKU、固件、输出和规范化链路。不同对象及规格适用范围分别保留。
3. 按「对象、字段或主张、适用条件」比对提取结果。相同主张合并为一个记录，连接多条独立证据。同一材料的镜像、转载、版本一致的 PDF 入口或重复提取只计一次，互相引用的资料记录共同出处。有条件的差异保留各自作用域。冲突依第 4 节处理。
4. 主控为通过合并的来源和证据发正式 ID，并在批次回执记录临时键对应的正式 ID、重复项、冲突、审批结果、下一负责人及 GitHub 位置。重新提交同批记录时沿用批次 ID 和临时键，便于主控更新已有候选。

## 3. 按主张采证

`DS` 指来源入口。`EV` 指具体主张及其材料定位，正式知识通过 `evidenceRefs[]` 引用 `EV`，证据再回链 `sourceId`。例如 DS-006 下的 Amp Block 参数语义与 Cab Block 使用建议分别立证。同一条来源可以支撑多项主张，同一项主张也可有数条证据。每条证据记录 `evidenceId`、`sourceId`、`claimType`、`grade`、发布者、标题、URL 或有权保留的观察记录、文档版本／commit、页码／小节／时间戳、查阅日期、适用条件、核验人。可记录短摘录或自写摘要，受限材料保留允许的定位信息。

| 证据等级 | 适用口径 |
|---|---|
| A | 厂商对相应规格的资料，附证的同版本实机／编辑器观察，或指明同一录音及版本的乐手亲述、官方 Rig Rundown／官方预设。按每条主张的实际覆盖评定。 |
| B | 可追溯的可信第三方分析、测试、专业教程，或有复核记录的领域观察。主观试听按 `observed` 保留试听条件。 |
| C | 社区经验、Wiki、用户预设或未经独立证实的配方建议。厂商托管平台上的用户内容仍按作者及主张评估。 |
| D | AI 归纳或推断、为目标听感生成的参数建议。保留输入证据、推断链和适用条件。 |

`grade` 表示证据性质，`verificationStatus` 采用 `pending`、`verified`、`rejected` 记录规格核验。音色特征另带 `claimStatus`（`documented`、`observed`、`inferred`、`unknown`）。分类 A–E 与证据等级 A–D 属于不同字段。找不到直接证据时将主张留在待审，明确 `unknown`。规格核验、完整链路搭建检查和听感试听各自记录结果。生成建议可以保持 D 级并通过参数规格校验。

- **真实器材**　`canonical_gear` 按实际型号及变体记录音色、角色、搭配和实体旋钮作用。优先找原厂手册及产品资料，辅以技术分析、专业实测或社区经验。区分厂商形容、客观测量和观察，写明设置、输入、搭配与输出。用 `tone_ontology` 归一标签和别名，保留主观描述和适用条件。
- **模型与参数**　先用官方清单核对显示名和变体，再按精确 SKU、固件、模块变体和依赖核对数字控制项。实体旋钮语义、数字参数规格、调节后的音色影响分别采证。数字规格记录显示名、类型、单位、范围、步进／枚举、默认值、必填和条件性参数。`parameterSemantics` 与 `origin` 可随候选提出，合并前由 Schema 确认。`origin` 的建议值为 `original_control`、`digital_extension`、`system_control`、`unknown`。`mappingKind` 用 `modeled_on`、`functional_equivalent` 或 `none`，并写清映射依据和近似替代差异。跨设备不得复制范围、默认值或做比例换算。缺失数值留空并标 `pending`，以目标器材或编辑器复核。
- **编辑器观察**　在有权使用的目标硬件或官方编辑器中加载模块，记录硬件、固件、编辑器版本和兼容模式，定位每个参数页面。用新建模块或有明确复位依据的观察区分出厂默认、用户默认和预设设定。逐项查看边界、步进、枚举与出现条件。能留存时记录截图位置、观察者和复现步骤。预设内数值只能佐证该预设的设置。Helix Native 观察外推到硬件前要有目标 SKU/固件兼容依据。
- **歌曲与参考预设**　曲目／录音身份、录音当时用具、实际试听观察、现代重建建议分别采证。录音事实须匹配该录音和段落。记录音源链接、段落或时间范围、监听条件及观察人，以后台标签辅助检索。预设另记作者、原始条目、版本、目标 SKU/固件、输入与输出、顺序、模块、设置及 IR／Capture 等依赖。官方工厂预设、社区方案和项目自建参考链分别标出处。可下载的条目仍逐项查许可。

## 4. 冲突与许可审查

发现冲突时并存原主张和证据，记录可能原因、影响字段、适用 SKU／固件或录音版本、负责人及下一步。先判断是否为单位、译名、实物变体或版本差异，再按主张选依据。例如规格优先用目标版本官方参数文档及可复现观察，录音原始用具优先找指明同一录音的直接证据。两条有效证据仍矛盾时，主控记录决定与理由，未解决的精确规格保留 `pending` 并排除出生成候选。典型历史线索是 DS-001 对 Facial Fuzz 和 112 US DLX Black C12K 00s 的疑似错配，先查官方目录和对应版本，再定映射。

许可按具体材料、权利人和用途审查。分别记录查看、下载、批量访问、内部保存、文本提取／结构化、索引或向量化、GitHub 提交、再分发／公开演示所需的权利、限制及来源。审查记录至少写明材料及版本、权利人、条款 URL／版本或授权凭证、适用操作与受众、署名／传递要求、审核人及日期。检查访问限制与 API 速率。代码、数据库、文字、图片、手册、音频、IR、Capture 和单个预设可受不同条款约束。

**许可未知、证据不足或用途超出授权时，默认 `not_approved`。** 目录可记录允许保留的来源元数据和待核线索。获准保存的原件才进入 `raw`。未获所需授权的内容留为链接、允许保存的版本信息或合法取得的校验值，原件与未授权的复用结果不进入种子、索引、生成上下文或公开 Demo。社区仓库的代码许可证、浏览可达性、已有下载按钮和历史关于许可的判断都需逐项独立核查。不复制未获准分发的整份手册、第三方数据表、预设文件或音频。

## 5. 专项研究候选模板

每批对应一个 `R` 任务，使用同版基线。每条候选聚焦一个主张，`local_id` 在批内唯一。证据可重复列出以表示独立来源。已有 DS 填 `existing_source_id`，新来源填发布者、入口等线索。研究人员提交内容与建议，正式编号和批准在主控回执记录。缺字段填 `null` 并列入 `gaps`，不补造值。以下为 YAML 提交模板，`<...>` 为待填写项。

```yaml
task_id: <R 任务编号>
batch_id: <稳定批次名>
researcher: <人或模型及专项会话>
submitted_on: <YYYY-MM-DD>
baseline: {master_brief: v0.2, protocol: v0.1, registry_revision: null}
candidates:
  - local_id: c01
    categories: [C]
    dataset: parameter_specs
    existing_entity_id: null
    entity: <对象、品牌/型号及必要变体>
    claim_type: <主张类型>
    claim: <单条可检验结论或空缺说明>
    extracted_fields: {} # 原文显示值与规范化值，可列字段名、类型、单位等
    scope:
      device_sku: null
      firmware: null
      editor_and_mode: null
      recording_id: null
      section_or_time_range: null
      conditions: null
    claim_status: unknown
    verification_status: pending
    evidence:
      - local_id: e01
        existing_source_id: null
        source_name: <来源名>
        canonical_url: <来源入口>
        publisher: <发布者或观察者>
        title: <材料标题>
        item_url_or_observation_ref: null
        locator: <页码/小节/条目/时间戳或复现路径>
        revision_or_commit: null
        checked_on: null
        method: <历史线索/本轮阅读/编辑器或实机观察>
        grade_proposed: null
        summary: null
        rights: {status: unknown, terms_ref: null, allowed_use: null}
    duplicates_or_conflicts: []
    gaps: []
    next_action: <下步核对动作及建议负责人>
```

## 6. P0 研究顺序与验收

1. **锁定对象（TB-02，T+25 前）**　确定 Quad Cortex 与 Line 6 Helix 的精确 SKU、固件、可用实机或编辑器、FRFR 直连输出，以及 Larry Carlton《Room 335》的录音室版本和主旋律段落。Helix Floor 为候选 SKU，QC mini 单独识别。先用 DS-026 定曲目，必要时用 DS-009 消歧。后台由领域负责人试听、记录目标和范围。保留原录音器材的独立证据或明确未知。
2. **补最小可用规格（TB-03）**　仅为两条候选链研究所需的音箱、箱体（允许经核验的组合模块）与至少一个效果模块。先用 DS-002／DS-004 查模块，再用 DS-014／DS-016 与 DS-017／DS-020 查对应固件的参数和路径。DS-019 须经兼容性核查后纳入。DS-001／DS-003／DS-005 可帮助定位缺口。补最少量的真实原型、可溯源音色特征、跨设备映射或功能近似理由和首版词汇。只在已确认可前置的接法启用实体单块。保留未暴露参数的已核验默认或保持出厂默认的依据。
3. **形成两份参考预设及证据（TB-03/04/05）**　优先自建同一目标和设备画像的 QC、Helix 串联参考链，逐条记录完整参数、依赖、路径和资源约束，验证可搭建性。至少一个数值参数可编辑并复验。规格、整链搭建及试听结果分别落记录。无目标版本的完整搭建检查且资料也不足以覆盖路由或资源约束时，标 `unverified`。T+140 第二台仍待证时可用版本匹配且已校验的参考链回放，否则展示待核验映射。P0 通过以两台均满足 Master Brief 验收为准。
4. **检查检索闭环（TB-04/07）**　按歌曲与艺术家命中实际录音、段落及证据，按角色或原型取候选，按 SKU／固件／依赖／核验状态硬筛模块与参数。保留命中 ID、过滤条件、数据版本、校验及运行模式。正常模式为真实 Elasticsearch 命中加 Agent 条件生成。规则生成、本地种子或回放须标明实际模式。P0 联调通过后再做第二段落、更多曲目、更多设备及批量音频等工作。

## 7. GitHub、Elasticsearch 与 Qoder 边界

边发现边登记，按小批次筛选、采证、清洗与审核。`research/` 下的 Registry 和 Protocol 是共享研究基线。原件依权利归 `data/raw/`，审查前候选依权利归 `data/staging/` 或等价的受控待审位置。审核后按 Schema 发布 `data/seed/` 的版本化 JSON，包括五组核心记录与 `tone_ontology`，以及辅助的 `devices` 和 `evidence`。GitHub 保存版本、来源、批准和可复跑记录，共享项目回写对应 commit 与数据版本。Elasticsearch 从批准的种子构建运行时索引。

进入种子的记录必须通过 Schema、主键唯一性、关系完整性、证据定位、许可用途与人工审核。精确规格及兼容性还须 `verified`。获准保留的观察与推断携带主张状态和证据，运行时按用途过滤。导入以稳定 ID 幂等写入，记录 Schema、数据版本、commit 与索引版本。精确字段用适当的 `keyword` 映射，固件按结构化适用规则比较。与原数据同版生成冗余检索字段。导入前检查计数、ID 与引用，导入后抽查曲目、段落、证据和设备硬筛，并用错 SKU／固件用例验证排除行为。保留可回退的种子或索引版本，修正回到 GitHub 经审核后重导。

参赛作品的 AI Coding 使用 **Qoder（Qoder CN 账号）**。应用、采集／清洗／校验脚本、Schema 工程实现、Elasticsearch 映射及导入代码和测试均在 Qoder 工作分支中实现、调试，由项目成员审核合并。ChatGPT 和 Kimi 承担资料研究、候选整理、规格说明和评审。参赛演示站点用 **Qoder Sites** 构建并提交可访问网址。凭证放本地 `.env` 或服务端环境变量，索引导入和运行时读取按需分权。工程交接包含任务编号、分支／commit、Schema／数据版本、验证结果、缺口与下一负责人。活动执行依据项目资料包「硬性要求」及主办方现场说明。[AgentHack Shanghai 活动页](https://elastic.huodongxing.com/event/5885527618000)

## 8. v0.1 初始登记说明

- DS-001 至 DS-013 继承历史编号与历史线索，补录的历史来源也沿用相同的查阅口径。`locator_hints` 中的页面用于后续采证。`origin_ref` 中的消息 ID 来自对应研究会话。[数据库检索与建设](chatgpt-conversation://6b1cc6fa-a7ec-83ed-babe-cc8cc92ef9e5)
- 本轮入口检查覆盖 HX Edit（DS-020）、Cortex Cloud（DS-027）、CustomTone（DS-028）及 Neural DSP Unity Community 的相关帖子（DS-029）。软件运行、单条预设、设备固件规格和这些内容的复用授权仍待另行核验。[HX Edit 下载页](https://line6.com/software/index.html?hardware=Helix&os=All&submit_form=set) · [Cortex Cloud 官方说明](https://neuraldsp.com/quad-cortex-updates/cortex-cloud-web-is-now-available) · [CustomTone Helix 列表](https://line6.com/customtone/browse/helix/) · [Unity 社区讨论](https://unity.neuraldsp.com/t/is-there-a-manual-that-shows-every-block-and-parameter-and-what-each-does/19086)
- v0.1 所有来源的初始 `ingest_approval` 为 `not_approved`。这个版本交付来源登记和工作规范。后续批次通过相应核验及审核后再生成种子。
