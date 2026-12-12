# v0.4 更新（2026-12-12 UTC+8）

基于实际 v0.3 文件（53 来源、29 候选）；本次完整登记 90 来源，累计 121 条候选（包含数据缺口及适配记录，不等于已验证知识数）。原 DS-001–053 保留，新增编号为本地合并稿；未检查仓库最新 commit。

- R-03-B04：7 条新增候选。
- R-04-B01：30 条新增候选。
- R-05-B01：33 条新增候选。
- R-06-B01：22 条新增候选。

R-05 尚缺目标实机参数范围、步进及默认值；R-06 已定位 WFIT 采访、Warner 发行记录、Vintage Guitar 描述及 Ibanez 规格的搜索摘要，未完成音频试听、确切段落、实机验证。其他新增来源主要继承当前聊天历史线索，未独立复核；无权利批准。Kimi 尚未纳入。R-02 全量原型去重仍未完成。

所有候选 pending/not_approved。研究数据与实际运行的 ES 结果严格区分。见 ROOM335_DEMO_HANDOFF.md。下列原日志保留为历史记录，若有状态差异以上述更新为准。

---

# ToneBridge 研究日志 v0.2（整合归档）
日期：2026-12-12（UTC+8）。基线：Master Brief v0.2、Research Protocol v0.1、Registry v0.3（本地合并稿，待团队确认）。
## 本次整合与交付
已实际读取原始 29 行 Registry v0.1、Protocol、Work 的四份上传文件；合并 Work 的 5 个既有来源局部更新及 9 个新来源，另登记 B02/B03 的 15 个具体材料入口（含三个产品页面）；共 53 行。原 DS-001–029 保留，DS-030–038 对应 B01，DS-039–053 对应 B02/B03。Celestion 厂商首页 DS-010 与独立发表的技术文章、产品页及目录保留分立；B01 的 Premier Guitar 线索仍归 DS-025。所有记录未批准，权利状态按原表保留，新增来源未知。当前 GitHub 未读取，若团队有新增编号则先对照最新 commit 再分配，不能直接覆盖。
本次只做资料整合，不重新浏览外部来源。Work 报告的查证记录原样保存其归属；新增 B02/B03 仅作为历史线索，除 Work 已核的两个 Fender 配置之外，主张状态 unknown，核验 pending。未虚填访问日期或验证结果。
## 当前研究状态
| 批次 | 状态与交付 |
|---|---|
| R-01 | 初始29来源已登记 |
| R-02-B01/B02 | 历史统计及首批24/14候选保存；全量解析、去重与精确交集待 Timo/Qoder |
| R-03-B01 | 12条 Work 候选，保留主张及证据，关联完整 Registry 的 DS 编号 |
| R-03-B02 | 6条箱体候选，含两项 Fender 已有 Work 来源定位 |
| R-03-B03 | 11条扬声器候选：原历史9条，其中 Greenback、GA-SC64 各拆分一个独立主张 |
| R-03-B04 / R-04 / R-05 / R-06 | 尚待开展；P0 优先实际 Demo 的设备、固件、参数和录音段落 |
合计 29 条知识候选（12+6+11），均 pending / not_approved。未运行 ES、未验证数字模型、未试听。
## B02/B03 附加研究线索（不作为已核验规格）
箱体队列：Fender Deluxe/Twin Reverb 复刻版、MESA Rectifier Traditional 4×12、Oversized 4×12、WideBody Closed Back 1×12、Marshall 1960A。结构、容积、障板、扬声器组合等需要分别确认。
扬声器历史规格线索（频响定义、阻抗、测试条件须复核）：EVM12L Classic 200W/100dB/80–5000Hz；Vintage 30 60W/100dB/70–5000Hz；G12M Greenback 25W/98dB/75–5000Hz；Jensen C12K 8Ω 100W/99dB；GA-SC64 40W/100.5dB/80–5300Hz。均非本次核验结果；不得直接作为精确规格入库。EVM12L 另有300W及80–7000Hz线索，原始地址未取得，保持冲突开放。Jensen 各阻抗规格不合并。Celestion 2026 PDF、Jensen Tone Chart/频响/试听为待核来源，未提取曲线或音频。
标签候选：bass_punch, controlled_bass, loose_bass, vocal_midrange, mid_attack, restrained_highs, detailed_top_end, smooth_top_end, directional, wide_dispersion, balanced；需本体去重及语义审核。设备原型、数字模型与采集条件分开；Room 335 的器材组合仅是假设，不能认定为原录音配置。
## 上传建议
保留仓库当前路径，不重复建立同名 Registry。替换原 SOURCE_REGISTRY.csv；若已有更新先合并；更新 RESEARCH_LOG.md、R-02_RESEARCH_REPORT.md、R-03-B01_CANDIDATES.yaml；新增 R-03-B02_CANDIDATES.yaml、R-03-B03_CANDIDATES.yaml。旧 DELTA 已合并，无需另上传；Master Brief 和 Protocol 不变。先请 Timo 检查最新 commit、编号冲突、审批权限，再合并。ZIP 为传输便利，不需要将 ZIP 本身提交到仓库。
## 来源编号回执（本地提议）
- R03-S01 → DS-030
- R03-S02 → DS-031
- R03-S04 → DS-032
- R03-S05 → DS-033
- R03-S06 → DS-034
- R03-S07 → DS-035
- R03-S08 → DS-036
- R03-S09 → DS-037
- R03-S10 → DS-038
- B02-S01 → DS-039
- B02-S02 → DS-040
- B02-S03 → DS-041
- B02-S04 → DS-042
- B02-S05 → DS-043
- B03-S01 → DS-044
- B03-S02 → DS-045
- B03-S03 → DS-046
- B03-S04 → DS-047
- B03-S05 → DS-048
- B03-S06 → DS-049
- B03-S07 → DS-050
- B03-S08 → DS-051
- B03-S09 → DS-052
- B03-S10 → DS-053

## 上轮 Work 原始日志（历史记录，以下旧状态与旧路径不再作为当前操作指令）

# ToneBridge 研究日志 v0.1

更新日期 2026-12-12（UTC+8）。基线为 Master Brief v0.2、Research Protocol v0.1 和本地可读的 Registry v0.1 参考副本。

| 任务 | 历史会话记录 | 本次查证与状态 |
|---|---|---|
| R-01 来源普查 | 登记 DS-001 至 DS-029 | 本地参考表有 29 条连续且唯一的 DS 编号。原附件 `/mnt/data/SOURCE_REGISTRY.csv` 在当前环境不可读。交付 v0.2 CSV 增量供主控合并。 |
| R-02-B01 目录样本 | 比较 Quad Cortex、Helix 的模块目录和参数资料 | 打开四个目录入口，核对两个官方目录中的少量条目及第三方 README 的自报口径。 |
| R-02-B02 目录统计及跨品牌映射 | QC 人工计数 318、632。Helix 发布者报告 681 条模型和 6,861 条参数。首批箱头、单块映射分别有 24 组和 14 组候选。 | 四个数字均以历史待复核收录。Helix README 可定位对应自报数字。原型去重未完成。历史 24/14 组明细未取得。 |
| R-03-B01 箱头及音箱 | 6 组器材、10 个来源线索、c01–c12 草案 | 按实物变体与控制条件保存 12 条单主张候选。读取了四份原厂 PDF、Mark IIC+ 官方规格、Dumble 设计者采访和实机评测对应段落。所有候选均待项目审核和许可审查。 |
| R-03-B02/B03/B04 | 后续研究箱体、扬声器、麦克风和拾音 | 待开展。R-05 核对数字模块参数，R-06 独立研究《Room 335》录音及段落。 |

历史依据为「数据库检索与建设」中可回读的 Timo 交接说明（`96948586-5d93-447e-bb44-a093912fc54d`）、R-03-B01 研究（`401cc3f7-0d45-4cd4-b889-9b131f753fcc`）和 GitHub 文件清单（`84dcb885-2d36-42b6-8e8a-ce293825166a`）。本次读到会话接口返回的全部 5 轮，较早的 R-02 原报告与材料快照未包含在返回内容中。历史检索的 `turn…` 引用无法解析为原始地址，原指向标为未知。下列当前来源由本次查阅确认。两份 MESA PDF 在历史消息中已有完整直链，本次重新打开核对。[原研究会话](chatgpt-conversation://6b1cc6fa-a7ec-83ed-babe-cc8cc92ef9e5)

## R-03-B01 来源与查证范围

| 历史来源线索 | CSV 键 | 本次实际查阅 |
|---|---|---|
| R03-S01 Dumble 设计者采访 | R03-S01 | 核对 1985 年采访的原刊重刊。支持设计者对谐波目标与输入响应的陈述。[Guitar Player 采访](https://www.guitarplayer.com/gear/when-the-air-becomes-electric-thats-the-right-sound-howard-alexander-dumbles-1985-guitar-player-interview-in-full) |
| R03-S02 ODS #0128 实机评测 | R03-S02 | 核对作者对过载清晰度的主观听感及面板介绍。有关清晰度的候选限序列号 0128。[MusicRadar 实机评测](https://www.musicradar.com/news/rumble-with-the-dumble-up-close-with-an-overdrive-special) |
| R03-S03 ODS 电路演变 | DS-025（复用） | 找到 Tim Schroeder 的独立技术观察，覆盖一台特殊配置。历史提及的具体文章地址未知。本次文章未用于 12 条候选立证。[Premier Guitar 技术文章](https://www.premierguitar.com/gear/adventures-in-amplification-lineage-of-a-dumble-overdrive-special) |
| R03-S04 Lone Star 手册 | R03-S04 | 核对 50/100 W 手册印刷页 5 的 DRIVE / CLEAN 以及页 6 的 GAIN 区间。[MESA 手册](https://mesa-boogie.imgix.net/media/User%20Manuals/Lonestar.pdf) |
| R03-S05 Mark I Reissue 手册 | R03-S05 | 核对印刷页 2 的 INPUT 1 和 TREBLE。R03-S04、S05 是可独立定位的型号手册，DS-022 是手册库入口。[MESA 手册](https://mesa-boogie.imgix.net/media/User%20Manuals/Mark1%20Reissue.pdf) |
| R03-S06 Mark IIC+ 官方规格 | R03-S06 | 核对现代复刻 Head 的 Lead 模式，官方页型号 `2.MCP.AB`。[Gibson 产品规格](https://www.gibson.com/products/mesa-boogie-mark-iic-head) |
| R03-S07 Deluxe Reverb 手册 | R03-S07 | Rev C 印刷页 6，核对通道高频与 Input 2 的相对输入增益。[Fender Deluxe 操作手册](https://www.fmicassets.com/Damroot/Original/10001/021740_gamp_manual_all_revC.pdf#page=6) |
| R03-S08 Twin Reverb 手册 | R03-S08 | Rev E 印刷页 6，核对 Bright 与 Volume 的互动及 Input 2。[Fender Twin 操作手册](https://www.fmicassets.com/Damroot/Original/10001/021730_gamp_manual_all_revE.pdf#page=6) |
| R03-S09 Deluxe Reverb 产品资料 | R03-S09 | 查 Fender 日本区复刻产品页，列 22 W 和 1 × 12 英寸 Jensen C12K。[Fender Deluxe 产品页](https://jp.fender.com/products/65-deluxe-reverb) |
| R03-S10 Twin Reverb 产品资料 | R03-S10 | 查 Fender 日本区复刻产品页，列 85 W 和 2 × 12 英寸 Jensen C12K。两款清音余量对比仍属历史推断，待同条件实测。[Fender Twin 产品页](https://jp.fender.com/products/65-twin-reverb) |

YAML 沿用 c01–c12。为保持每条只有一个主张，c01 收录谐波设计目标，c04 收录中段 Gain 的起音描述，c05 收录高段 Gain 柔化起音，c08 收录 Treble 对 Bass 的影响，c12 限 Deluxe Reverb。Dumble 的延音目标、Lone Star 中段延音和高段压缩、Mark I 的 Middle 交互、Twin Reverb 的独立 Input 2 主张留待另立候选。c03 记录评测作者的观察，项目尚未复做试听。YAML 在协议模板上为每项增加 `ingest_approval: not_approved`。所有候选保持 `verification_status: pending`，来源权利为 `unknown`。证据核对范围见 YAML 条目。

## 上传路径与合并

| 文件 | 建议 GitHub 路径 | 动作 |
|---|---|---|
| SOURCE_REGISTRY_v0.2_DELTA.csv | `research/batches/SOURCE_REGISTRY_v0.2_DELTA.csv` | 归档增量。主控把审核后的变更合并到仓库已有的 `SOURCE_REGISTRY.csv` 路径。 |
| RESEARCH_LOG.md | `research/RESEARCH_LOG.md` | 新增或按现有目录归档。 |
| R-02_RESEARCH_REPORT.md | `research/reports/R-02_RESEARCH_REPORT.md` | 新增。 |
| R-03-B01_CANDIDATES.yaml | `research/batches/R-03-B01_CANDIDATES.yaml` | 新增待审批次。 |

路径采用历史会话建议和本地研究目录。历史截图提到 Registry 曾选择上传到仓库根目录，当前 GitHub 目录未取得，合并时以仓库实际位置为准。若已有同名文件，先对照最新 commit 和 Timo 的新增记录。GitHub commit、正式 Registry v0.2 和审批回执待团队填写。

CSV 沿用 Registry 的 21 列。9 行使用批内键 `R03-S01`、`R03-S02`、`R03-S04`–`R03-S10`，由主控去重后分配 DS。5 行 `DS-001`–`DS-004`、`DS-025` 是按 ID 提交的局部增量。空白字段表示合并时保留原值。已有 DS 行的核验状态和日期按查证范围合并，说明、历史线索及定位追加到现有记录。该批的 `not_approved` 仅代表本次新增用途未获批，不能覆盖主控另有凭证的审批。合并时比对新增来源的发布者、标题、规范 URL 和版次。正式编号由主控记入回执。对未批准材料，仅保存允许保留的链接与定位。

Timo / Qoder 后续处理获准的 R-02 目录解析、去重与冲突清单，并复核精确 SKU、固件和字段。研究主控审核 R-03 证据及许可。器材条件和实体控制交互可对应 Master Brief 的 `toneTraits[].conditions` 与 `controlSemantics`。正式字段、EV 编号和进入种子或 Elasticsearch 各按审核回执执行。
