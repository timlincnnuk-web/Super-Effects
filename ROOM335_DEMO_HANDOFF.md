# Room 335 · P0 Demo 交接 v0.4

2026-12-12（北京时间）。交给 Timo / Qoder；本文为研究交接，不是已运行的 Preset 或 ES 种子。

## 最小展示路径
用户输入 Room 335 / Larry Carlton；My Rig: Ibanez AZ2402 Hyperion HH，FRFR；目标为 1978 studio 主旋律（精确时间段待试听）。由实际 Elasticsearch 查询歌曲/证据，再检索设备模型，按精确 SKU、固件、依赖与验证状态硬过滤，Agent 仅使用合规候选，输出设备专属链及参数，Validator 逐项核验。UI 展示真实命中 ID、理由、来源、数据版本与校验状态。若使用本地或回放，明确标注实际模式，不能声称实时 ES。

## 核心证据
- DS-026 [Warner](https://wmg.jp/discography/12104)：1978 录音与首曲 Room 335。
- DS-087 [WFIT 2024-12-23](https://www.wfit.org/text/music/2024-12-23/mr-335-larry-carlton)：Carlton 回忆经典录音时期仍用早期 MESA/Boogie，并描述 87/57 拾音尝试。这不是确切录音设备清单，不能据此断言唯一音箱或排除 Dumble；型号、麦克风最终混合、单块未知。
- DS-088 [Vintage Guitar](https://www.vintageguitar.com/87528/fretprints-larry-carlton/)：报道将该曲与温暖、有延音的 ES-335 音色联系。项目未试听完整原录音。
- DS-089 [Ibanez](https://www.ibanez.com/usa/products/detail/az2402_00_02.html)：Hyperion HH、dyna-MIX10。琴颈全双线圈、关闭 Power Tap 为试听起点而非原录音设置。

## 候选链（所有模块仍须目标版本确认）
| 角色 | QC | Helix Floor |
|---|---|---|
| Optional OD | Green 808 | Scream 808 |
| Amp | CA 1Star Drive 100W Normal | Cali Texas Ch2 |
| Cab | 112 US DLX SC64 | 1x12 Open Cast |
| Reverb | Room | Dynamic Room |
| Output | FRFR | FRFR |

OD 为共同 TS808 原型候选，Amp 为同 Lone Star 系列，Cab/Reverb 为功能适配候选，非同一真实器材。Lone Star 是现代替代，不是早期 Boogie 原录音器材。参数均未确认；不要展示为可加载预设或已验证的实机链。建议以 OD 旁路为初始试听，按音色调整，避免不必要的多级增益。

## P0 阻塞及工程验收
1. 锁定 SKU、固件、编辑器版本和输出，领域负责人试听原始参考并标定段落。
2. Qoder 读取 R-05 候选与 Kimi 后续批次；只用已核验且批准的参数规格，未知值 null，不假定 0–10，不将 preset 示例等同 factory default。UI 未确认参数可展示但不得标可校验。至少一个数值参数可编辑并复验。
3. 校验模块、参数、路由/DSP资源、插件与外部依赖。两台均满足 Master Brief 才能标 P0 通过。若无法完成，展示候选或已验证参考回放并标实际模式。
4. 记录实际检索请求/命中、索引版本、schema、候选过滤、agent 输出及 validator 结果。音色相似度独立标 not_tested。
5. 权利审查前不得批量公开第三方内容、导入生产索引或把候选送入运行时 Agent。当前仅为链接及自主归纳的候选归档，全部待审核。公开仓库先审查凭证与第三方资料许可。

## 文件与同步
完整 v0.4 包包含原四个研究文件、更新 Registry/Log 及五个新增文件。原有四文件逐字节保留。仓库已有编号或内容若与本地合并稿冲突，先合并并修正所有引用，不覆盖 Timo；未读取 GitHub 最新 commit。Kimi 结果另立批次，后续 v0.4.1 审核合并。ChatGPT 仅资料研究与归档，Qoder 负责参赛代码、数据处理与 ES。
