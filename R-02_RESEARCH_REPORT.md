# R-02 目录与跨品牌映射研究报告 v0.1

2026-12-12（UTC+8）。范围为 R-02-B01 目录样本和 R-02-B02 初步统计与跨品牌映射。依据 Master Brief v0.2、Research Protocol v0.1 和历史研究会话。涉及 `devices`、`device_models`、`parameter_specs` 及与 `canonical_gear`、`evidence` 的关系。

## 历史统计

| 对象 | 历史数字 | 口径与状态 |
|---|---:|---|
| Quad Cortex 目录 | 318 | 历史人工计数，待复核。原逐项清单、分类筛选及目录快照未知。 |
| Quad Cortex 官方模块及 Capture 目录 | 632 | 历史人工计数，待复核。交接说明记载含插件及 Capture。具体分类边界、目录修订及原始计数清单未知。 |
| Helix 第三方目录 | 681 | 历史发布者报告的模型记录数，待独立复核。 |
| Helix 第三方目录 | 6,861 | 历史发布者报告的参数记录数，待独立复核。 |
| 跨品牌箱头映射 | 24 组 | 历史候选数。完整映射清单和逐项证据未取得，待复核。 |
| 跨品牌单块映射 | 14 组 | 历史候选数。完整映射清单和逐项证据未取得，待复核。 |

318 由本次请求明确为历史人工计数，其原文和逐项底稿未在可读会话中出现。632、681、6,861 及 24/14 组见历史交接说明（`96948586-5d93-447e-bb44-a093912fc54d`）。318 与 632 的覆盖范围无法从现有底稿对齐。原型去重未完成，唯一真实器材总数未知。[历史研究会话](chatgpt-conversation://6b1cc6fa-a7ec-83ed-babe-cc8cc92ef9e5)

## 本次目录查证

| 来源 | 2026-12-12 的核对范围 | 仍需核查 |
|---|---|---|
| DS-001 Vheissu Cortex Device List | 打开公开仓库入口。目录与历史线索可供定位。 | 固定 commit，逐项核对 JSON、字段和按材料适用的授权。历史 `reported_mixed` 待审。 [第三方 QC 目录](https://github.com/Vheissu/cortex-device-list) |
| DS-002 Neural DSP Device List | 官方页分别列 V1 / V2 Captures、建模分类及 Plugin devices。抽查 Green 808、Facial Fuzz、112 US DLX Black C12K 00s 和 Deluxe Reverb 版本。 | 锁定目录快照、QC SKU、CorOS 和插件依赖，再复做计数。 [QC 官方目录](https://neuraldsp.com/device-list) |
| DS-003 ociadi Helix Model Catalog | README 继续自报 681 / 6,861，快照生成时间写为 2026-04-07 02:23:06 UTC。README 介绍模块标识、分类、参数、范围、默认值及 DSP 等字段。 | 当前检查限 README。待固定 commit 并独立计算模型数组和各模型参数数组。固件适用和数据复用的授权范围待审。历史 `reported_no_data_grant` 待审。 [发布者 README](https://github.com/ociadi/helix-model-catalog#catalog-snapshot) |
| DS-004 Line 6 Helix Models | 抽查 Scream 808、US Deluxe Vib，目录给出原型和新增版本。 | 核对 Helix Floor 或团队选定的精确 SKU、固件、变体及对应控制项。 [Line 6 官方目录](https://cdn.line6.com/helix-models/) |

## 映射样本与冲突线索

- **Ibanez TS808。** DS-002 的 Green 808 与 DS-004 的 Scream 808 都明示 TS808 原型。可提交同源建模的待审对，保留各自的显示名、设备、固件、可用布局和旋钮定义。[QC 官方目录](https://neuraldsp.com/device-list) · [Line 6 官方目录](https://cdn.line6.com/helix-models/)
- **Fender Deluxe Reverb Vibrato。** DS-002 将 US DLX Normal 和 US DLX Vibrato 列在 US DLX 65 Reissue 的子通道栏。DS-004 将 US Deluxe Vib 定位到 Deluxe Reverb 的 Vibrato 通道。两项可按原型系列及通道对照，Line 6 条目的电路年代与 QC 的 '65 复刻版本是否一致待证。QC 的 US DLX 64 Vintage 单独保留。[QC 官方目录](https://neuraldsp.com/device-list) · [Line 6 官方目录](https://cdn.line6.com/helix-models/)
- **已知冲突线索。** DS-001 的历史记录指出 Facial Fuzz 与 112 US DLX Black C12K 00s 疑似错配。本次确认 DS-002 当前分别列为 Dunlop Fuzzface 和配 Jensen C12K 的 Fender Deluxe Blackface 箱体。DS-001 的当时版本及冲突字段待固定 commit 后复核，冲突保持开放。[QC 官方目录](https://neuraldsp.com/device-list) · [第三方 QC 目录](https://github.com/Vheissu/cortex-device-list)

## 复核与工程交接

1. Timo / Qoder 先锁定目标 SKU、CorOS/Helix 固件和获准访问的资料快照，记录版本、日期与 commit 或校验值。Quad Cortex 与 QC mini 分开，Helix Floor 仍是候选 SKU。
2. 盘点时分别报告目录原始行、数字模块、Capture、插件和可辨识的实体原型。实体原型以品牌、型号、电路代际和必要硬件变体归并。数字模块按设备、版本、模块变体、通道及类型记录。独立保留 Amp、Preamp、Cab、IR 及组合模块的类别和依赖。记录别名、重复、缺省和未解析行。
3. 对已获许可的范围独立统计模型数组和参数明细，说明谓词、空值和分组口径。将目录原型陈述、项目拟议的 `modeled_on` 与 `functional_equivalent` 分别采证，无法确认的精确原型或参数留空。交回版本化统计、映射候选、冲突及待研究清单。
4. 先为《Room 335》双设备演示核对所需模块。参数值、单位、步进、枚举、默认状态、资源和依赖由官方资料或目标版本编辑器／实机验证。真实器材的旋钮语义只能支持检索和调节解释。许可和候选审核完成后再进入种子、生成或 Elasticsearch。

## 当前会话补充（历史结果，非本次重新核验）
QC 历史分类：吉他音箱83、箱体62、吉他过载/失真24、调制23、混响18、压缩15、贝斯音箱13、延迟12、Utility 12、Pitch 10、贝斯箱体8、IR Loader 8、Wah 7、EQ 6、Morph 6、贝斯过载5、Filter 4、Looper 1、Synth 1。上述 19 类实际加总 **318**；历史初报 328 已修正。V1 Capture 123、V2 Capture 41、插件150，历史合计632；另有57项未发布线索，不计入632。此口径和各类边界未独立核验。
Helix 第三方历史分类数据虽有细分，但未经独立解析且与总数口径未对齐，不能视为完整统计。
历史 24 组箱头候选：Fender Deluxe Reverb、Twin Reverb、Princeton Reverb、Super Reverb、Tweed Bassman；MESA Lone Star、Dual Rectifier、Bass 400+；Marshall JCM800 2203、Super Lead 100、JTM45；Roland JC-120；Vox AC15、AC30；Matchless DC30；Hiwatt DR103；Soldano SLO-100；Diezel VH4；Bogner Shiva、Überschall；Friedman BE/HBE 100；EVH 5150III 100W 6L6；Gallien-Krueger 800RB；Ampeg SVT。
历史 14 组单块候选：Ibanez TS808、Klon Centaur、Fulltone OCD、Nobels ODR-1、BOSS SD-1/DS-1/MT-2（分别三项）、DOD 250、Pro Co RAT、Dallas Rangemaster、EHX Big Muff Pi、Russian Big Muff、Fuzz Face 系列、Tech 21 Bass Driver DI。
上述均为原型/系列候选，不是逐项核实的交集或同源映射。尤其电路变体、数字显示名、SKU 和固件必须回到 DS-002/004 核对。DS-001 两项历史疑似错配保留开放，不能据历史聊天认定已解决。未进行全量去重或正式入库。
