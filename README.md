# PoE2 1.0 资料库

《流放之路 2》1.0.0 正式版（2026-12-11 上线）的官方资料、深度分析与构筑指南。

> **数据基线说明**
> - 官方数据：1.0.0 Patch Notes（[news/683](https://pathofexile2.com/news/683)，含 12-10 NZT 更新）+ **GGG 官方 1.0.0 preview 天赋树导出（`../poe2-skilltree-1.0/data.json`，commit `73854d1`，2026-12-10 已落地核验）**
> - 暗影双升华树（刺客 / 渗透者）的**完整拓扑、全部前置小点与大点终版数值**均已按 `1.0.0` 官方 JSON 完成全库勘误与同步
> - 本地 `poe2brain` 已同步至 **1.0.0 数据集**，但无头 `PoB2` 引擎树仍停留在 `0_5`（`pob2_tree_lag`），待 `TreeData/1_0` 落地后再补做 PoB2 量化实测；条目级核验结论见各文档置信度标注

---

## 目录结构

```
poe2_notes/
├── README.md                ← 本索引
├── TODO_1.0_POST_JSON.md    ← 1.0 完整 JSON 落地后的后续工作清单（P0–P2）
├── 01-patchnotes/  (3)      官方补丁说明（原文 / 全译 / 速览）
├── 02-analysis/    (5)      职业/升华/机制分析 + 传奇物品速览
├── 03-builds/     (15)      开荒与构筑指南（暗影四象限决策 / 1.0 暗影天赋树双线加点与洗点路线 / 全职业推荐 / 刺客与渗透者毒流、陷阱开荒、速查卡、终局 / 4 套 1.0 潜力股轮椅构筑）
├── 04-reference/   (3)      升华树权威数据 + 术语表
├── 05-filters/     (2)      物品过滤器（可直接导入游戏）
├── 06-day1/        (3)      Xbox 暗影 Day 1 实战总控手册 + 审查报告 + 匕首/陷阱双修开荒过滤器
├── 07-tracked-builds/ (14)  外部玩家 BD 追踪与蒸馏缓冲池（隔离存放、定期提纯回流）
└── assets/                  素材
    ├── images/     (6)      官方天赋树图
    ├── ocr/       (13)      OCR 提取文本
    ├── skills/    (26)      暗影技能抓取数据
    ├── raw/        (1)      官方 API 原始 JSON
    └── archive/    (3)      已归档的过时文档
```

---

## 01 · 官方补丁说明

| 文件 | 说明 |
|---|---|
| [poe2_1.0.0_patchnotes.md](01-patchnotes/poe2_1.0.0_patchnotes.md) | **英文原文**，2070 行。从 GGG 内部 API JSON 转换，1793 个文本节点零丢失，含 6 张天赋树图 |
| [poe2_1.0.0_patchnotes_zh.md](01-patchnotes/poe2_1.0.0_patchnotes_zh.md) | **完整中文全译**，2056 行。逐条对应原文，数字 token 2688 个逐一比对一致 |
| [poe2_1.0.0_summary_zh.md](01-patchnotes/poe2_1.0.0_summary_zh.md) | **中文速览**，151 行。关键时间点、核心机制改动、构筑影响解读 |

---

## 02 · 深度分析

| 文件 | 说明 |
|---|---|
| [poe2_1.0.0_shadow_analysis_zh.md](02-analysis/poe2_1.0.0_shadow_analysis_zh.md) | **暗影（Shadow）总览**，300 行：两职业分野、升华树结构速查、与 1.0 全局改动的耦合、横向对比（不重复节点细节） |
| [poe2_1.0.0_assassin_analysis_zh.md](02-analysis/poe2_1.0.0_assassin_analysis_zh.md) | **刺客（Assassin）独立分析**：Shade 复制体系、Darkness/Eclipse 经济、Killstreak 里程碑 |
| [poe2_1.0.0_infiltrator_analysis_zh.md](02-analysis/poe2_1.0.0_infiltrator_analysis_zh.md) | **渗透者（Infiltrator）独立分析**：危险物状态机、Spectral Impale、Neurotoxin、Runic Ward 引擎 |
| [poe2_1.0.0_uniques_watchlist_zh.md](02-analysis/poe2_1.0.0_uniques_watchlist_zh.md) | **1.0 新增/修改传奇物品速览（刺客相关筛选，待验证）**：群魔殿/致命一击/悉妮蔻拉之眼等重做条目、版本分化口径、毒系转向与陷阱专属传奇缺位（追逐点在稀有词缀池） |
| [poe2_1.0.0_trap_cooldown_charges_zh.md](02-analysis/poe2_1.0.0_trap_cooldown_charges_zh.md) | **陷阱充能机制解析**，306 行：陷阱=双手武器（TrapTool）、13 基底仅 Incense 带充能隐性、CDR 公式换算、+1充能 vs CDR 取舍、Second Wind 辅助 |

### 刺客升华树（6 条起点分支 · 1.0.0 JSON 已校对）

> 完整节点拓扑、全部 9 个小点数值与配点方案见 [刺客升华树文档](04-reference/poe2-shadow-1.0-assassin-tree-analysis.md)

| 分支 | 核心节点 | 点满 |
|---|---|---|
| 剧毒 | Lethal Venom（50% 转 16s 坏死毒） | 2 点 |
| 收割/连杀 | Reaper's Touch（稀有/传奇 15% more）→ Soul Collector | 4 点 |
| 灵魂契约 | Prospero's Blade | 2 点 |
| 死亡标记 | Marked for Death（独立终点） | 2 点 |
| 鲜血 → 黑暗 | First Blood → Dark Fortune（3 Darkness/s） | 4 点 |
| 潜行 → 黑暗 | Into the Shadows（Veil of Night / Elusive Shade 二选一）→ Dark Fortune | 4 点（与鲜血双走共 7 点） |

> 全树共 **17 点**（单线进黑暗 16 点），角色上限 **8 点** → 必须取舍，但 `Into the Shadows → Dark Fortune` 仅需 4 点。

### 渗透者升华树（4 条分支 · 1.0.0 JSON 已校对）

> 完整节点拓扑、全部 10 个小点数值与配点方案见 [渗透者升华树文档](04-reference/poe2-shadow-1.0-infiltrator-tree-analysis.md)

| 分支 | 核心节点 | 点满 |
|---|---|---|
| 致盲/替罪羊 | Stolen Sight → Perfect Crime | 4 点 |
| 火焰引爆 | Leave No Trace | 2 点 |
| 周密计划 | Expert Planning（含前置小点共 +38% CDR） | 2 点 |
| 三大盗窃目标（单条） | Target → The Grand Heist | 4 点 |

> 单路径全分支需 **12 点**（全树 18 点），角色上限 **8 点** → 必须取舍。

---

## 03 · 构筑指南

| 文件 | 说明 |
|---|---|
| [poe2_1.0.0_leveling_builds_zh.md](03-builds/poe2_1.0.0_leveling_builds_zh.md) | **全职业开荒推荐**：6 个方案 + 1.0 加强/削弱对照 + 横向评级 |
| [poe2_1.0.0_shadow_leveling_matrix_zh.md](03-builds/poe2_1.0.0_shadow_leveling_matrix_zh.md) | **暗影开荒四象限决策指南**：横向拆解「刺客 / 渗透者 × 毒匕首 / 陷阱」四条路线、分阶段（前期/成型）多维评分、Lv.1–31 开服实测分流决策树、设备/模式过滤与终局重构成本（跨升华切换成本待核） |
| [poe2_1.0.0_assassin_passive_tree_zh.md](03-builds/poe2_1.0.0_assassin_passive_tree_zh.md) | **暗影 1.0.0 天赋树加点与洗点路线指南**（官方 `data.json` 实测提取）：暗影起手 35 节点 `skillOverrides`（含 `Weak Points` / `Careful Planning` / `Paralysed in Fear`）、五大核心集群字典、Lv.1–21 通用起手 → Lv.22–65 渗透者陷阱与刺客毒匕首双线加点、16 点武器套分工与 Lv.75+ `Eclipse` 最短洗点路径 |
| [poe2_1.0.0_assassin_leveling_wheelchair_zh.md](03-builds/poe2_1.0.0_assassin_leveling_wheelchair_zh.md) | **刺客开荒轮椅指南**：Viper Strike 3→5 孔演进、Act 1–6 完整路线、双武器套分工与符文/基底避坑 |
| [poe2_1.0.0_assassin_leveling_cheatsheet_zh.md](03-builds/poe2_1.0.0_assassin_leveling_cheatsheet_zh.md) | **刺客开荒技能与装备速查卡**：1–65 级里程碑总表、Act 1–4 永久奖励勾选表、商店检索正则（Regex）与十大避坑清单 |
| [poe2_1.0.0_assassin_trap_leveling_zh.md](03-builds/poe2_1.0.0_assassin_trap_leveling_zh.md) | **刺客陷阱开荒指南（冰冻震荡爆发流）**：基于 Fubgun 1.0 框架并按正式 PN 勘误，单把双手陷阱物/元通吃，Act 3 起 `Detonate` 潜行 4 连碎冰秒 Boss，8 点升华零洗点直通终局 `Eclipse`；含第十一节高抗 Boss 三层保底与 12.3 毒匕首第三路线（均待验证） |
| [poe2_1.0.0_assassin_trap_cheatsheet_zh.md](03-builds/poe2_1.0.0_assassin_trap_cheatsheet_zh.md) | **刺客陷阱开荒一页速查卡**：1–65 级里程碑总表、Act 1–4 永久奖励勾选表、商店检索正则（双手陷阱/跑速鞋/终局暴击底子）、Boss 三步秒杀轴与十大避坑速查 |
| [poe2_1.0.0_infiltrator_trap_leveling_zh.md](03-builds/poe2_1.0.0_infiltrator_trap_leveling_zh.md) | **渗透者陷阱开荒指南（冰冻震荡 × 塔防连爆流）**：零切武器潜行猴戏，靠 `Expert Planning`（+1 充能/30% CDR）原生 4 发震荡碎冰 + `Dart Traps` 飞镖雨 + `Izaro's Prototype` 自动重装引爆图腾打造最稳远程塔防轮椅 |
| [poe2_1.0.0_infiltrator_trap_cheatsheet_zh.md](03-builds/poe2_1.0.0_infiltrator_trap_cheatsheet_zh.md) | **渗透者陷阱开荒一页速查卡**：1–65 级里程碑总表、Act 1–4 永久奖励勾选表、商店检索正则（双手陷阱/跑速鞋/冷却魔力）、升华双方案与图腾塔防 Boss 轴及十大避坑速查 |
| [poe2_1.0.0_infiltrator_poison_leveling_zh.md](03-builds/poe2_1.0.0_infiltrator_poison_leveling_zh.md) | **渗透者毒匕首开荒指南（稳健跳板 · 后期切回刺客）**：刷图单键 `Viper Strike` 平推，Boss 战穿插潜行 `Ethereal Knives` 触发 `Maligaro's Workshop`（5 秒定身 + 20% 混沌易伤）与 `Perfect Crime`（20% 伤害分摊），装备 100% 复用，终局目标刺客时需跨升华切换（成本待核） |
| [poe2_1.0.0_assassin_endgame_eclipse_zh.md](03-builds/poe2_1.0.0_assassin_endgame_eclipse_zh.md) | **刺客终局转型指南**：从 Viper Strike 开荒无缝转型 `Eclipse + 3 Shade` 爆发流（硬性门槛、8 点洗点、1.0 暴击换装、精神配置与 `Eclipse` 爆发操作轴） |
| [poe2_1.0.0_warbringer_totem_wheelchair_zh.md](03-builds/poe2_1.0.0_warbringer_totem_wheelchair_zh.md) | **1.0 潜力轮椅 · 战争使者木墙震荡/先祖图腾**（A+ / ★★★★★）：30% 木墙分摊 + 75% 格挡 15% 承伤 + 护甲爆炸 365% + 图腾魔耗大减的纯物理脱手轮椅 |
| [poe2_1.0.0_tactician_mortar_gas_wheelchair_zh.md](03-builds/poe2_1.0.0_tactician_mortar_gas_wheelchair_zh.md) | **1.0 潜力轮椅 · 战术家迫击炮毒气手雷**（A+ / ★★★★★）：迫击炮降耗修 Bug + 毒气手雷 6 充能坏死毒云 + 全屏钉刺控场的纯塔防洗地轮椅 |
| [poe2_1.0.0_infernalist_minion_wheelchair_zh.md](03-builds/poe2_1.0.0_infernalist_minion_wheelchair_zh.md) | **1.0 潜力轮椅 · 炼狱师三犬+恶魔法师+永久虫群**（A / ★★★★★）：绕开幽魂削弱雷区，靠 3 永生犬 + 自动施法恶魔法师 + 永久贪婪虫群打造全自动召唤大军 |
| [poe2_1.0.0_pathfinder_concoction_wheelchair_zh.md](03-builds/poe2_1.0.0_pathfinder_concoction_wheelchair_zh.md) | **1.0 潜力轮椅 · 寻路者爆炸调和单键走 A**（S / ★★★★☆）：408% 效能暴涨 + 4 阶炼金师之恩惠 + 35 新药剂天赋的零武器焦虑单键黑马 |

### 全职业开荒评级速查

| 排名 | Build | 技能最早可用 | 装备依赖 | 综合 |
|---|---|---|---|---|
| 1 | 火球点燃女巫 | 1 级（Flame Wall） | 极低 | **S** |
| 2 | 毒爆箭游侠 | 1 级 | 中（弓） | **S** |
| 3 | 七伤破战士 | 1 级 | 高（锤） | **A+** |
| 4 | 弩手手雷流 | 1 级 | 中（弩） | **A** |
| 5 | 电弧魔巫 | 14 级 | 极低 | **A** |
| 6 | 暗影刺客 | 1 级 | 中~高（双匕首） | **A-（Viper Strike 轮椅） / B（传统机制流）** |

---

## 04 · 参考资料

| 文件 | 说明 |
|---|---|
| [poe2-shadow-1.0-assassin-tree-analysis.md](04-reference/poe2-shadow-1.0-assassin-tree-analysis.md) | **刺客升华树**（权威 · 1.0.0 JSON 已校对）：6 起点分支（`Dark Fortune` 双线汇聚）、8 大点 + 9 前置小点全量数值（全树 17 点）+ 4 套配点方案 |
| [poe2-shadow-1.0-infiltrator-tree-analysis.md](04-reference/poe2-shadow-1.0-infiltrator-tree-analysis.md) | **渗透者升华树**（权威 · 1.0.0 JSON 已校对）：4 条分支、三条盗窃路径汇聚、8 大点 + 10 前置小点全量数值（单路径 12 点 / 全树 18 点）+ 4 套配点方案 |
| [GLOSSARY_zh_terms.md](04-reference/GLOSSARY_zh_terms.md) | **术语对照表**：约 200 个 PoE2 术语的中英对照 + 翻译规则 |

---

## 05 · 物品过滤器

| 文件 | 说明 |
|---|---|
| [poe2_1.0.0_assassin_poison_leveling.filter](05-filters/poe2_1.0.0_assassin_poison_leveling.filter) | **刺客毒流 1.0 开荒物品过滤器**：可直接导入游戏，突出高物理匕首、跑速鞋、6 槽护符、毒/混沌精华与符文（已通过语法与零误报校验） |
| [poe2_1.0.0_assassin_endgame_eclipse.filter](05-filters/poe2_1.0.0_assassin_endgame_eclipse.filter) | **刺客终局 `Eclipse + 3 Shade` 物品过滤器**：严格档位，突出本地暴击/高物理 `Cinquedea / Kris Knife`、暴击率/攻速手套、精神护符、暴伤珠宝与终局通货（已通过语法与零误报校验） |

---

## 06 · Day 1 实战手册（Xbox 暗影开荒）

| 文件 | 说明 |
|---|---|
| [06-day1/README.md](06-day1/README.md) | **Xbox 暗影 Day 1 实战总控手册**：开服前 T-1h 云同步清单、手柄键位与 0ms 自动切套设置、Lv.1–21 匕首/陷阱双修试玩表、主机端 ≤93 字符商店短正则、Lv.22 试炼三选一拍板与 Act 1–4 奖励勾选 |
| [poe2_1.0.0_day1_audit_report_zh.md](06-day1/poe2_1.0.0_day1_audit_report_zh.md) | **Day 1 就绪度审查报告（Xbox 专项）**：仓库文件/过滤器/正则/开服必测项审查闭环与时间轴核验清单 |
| [poe2_1.0.0_xbox_shadow_day1_leveling.filter](06-day1/poe2_1.0.0_xbox_shadow_day1_leveling.filter) | **Xbox 暗影 Day 1 双修开荒物品过滤器**：同步高亮匕首（绿菱形）与双手陷阱武器/`Incense Trap`（青蓝菱形），可上传 PoE 官网云同步至 Xbox（已通过 `poe2_filter_validate` 校验） |

---

## 07 · 外部参考 BD 追踪池

| 文件 | 说明 |
|---|---|
| [07-tracked-builds/README.md](07-tracked-builds/README.md) | **外部 BD 追踪看板与蒸馏规范**：隔离存放社区玩家构筑快照、变更日志与待蒸馏清单，经 1.0 核验或实机验证后再提纯回流至主体构筑 |
| [poe2_1.0.0_guythatdies_shadow_daggers_zh.md](07-tracked-builds/poe2_1.0.0_guythatdies_shadow_daggers_zh.md) | **GuyThatDies（Mobalytics）刺客匕首开荒追踪**：记录 12-09 更新的 6 级 `Blade of Night` + 闪电之捷清图、`Brutality I` 1.0 改动与待蒸馏评估项 |
| [poe2_1.0.0_fubgun_shadow_traps_zh.md](07-tracked-builds/poe2_1.0.0_fubgun_shadow_traps_zh.md) | **Fubgun 渗透者陷阱开荒追踪**：记录 12-09 完整 1.0 方案（确定走渗透者升华、Act 2 `Lv.16` 武器做装节点、52 级 `Cluster Trap + Living Lightning` 自动抽穿刺） |
| [poe2_1.0.0_jungroan_cluster_trap_zh.md](07-tracked-builds/poe2_1.0.0_jungroan_cluster_trap_zh.md) | **Jungroan（正荣）集束陷阱核爆追踪**：记录 12-09 推演的 20 级 `Cluster Trap` 单发 `15,069%` 三重穿刺引爆算式（契合渗透者 `Spectral Impale`），等待次日完整攻略 |
| [poe2_1.0.0_moxsy_instant_poison_zh.md](07-tracked-builds/poe2_1.0.0_moxsy_instant_poison_zh.md) | **Moxsy 0.01s 瞬逝毒与四升华横评追踪**：记录 12-09 长视频中的 `Undying Hate` + `Cadi's Ire` 瞬逝毒机制、刺客/渗透者/夏乌拉横评与渗透者开荒转刺客策略 |
| [poe2_1.0.0_moxsy_chayula_deathsplosion_zh.md](07-tracked-builds/poe2_1.0.0_moxsy_chayula_deathsplosion_zh.md) | **Moxsy 夏乌拉侍僧凋零引爆追踪**：记录 12-09 开荒指南中的 `Herald of Chayula` + `Blade Vortex` 250 击中混沌核爆、混沌感冰连爆与 `Pestilent Volley` 叠毒思路 |
| [poe2_1.0.0_lolcohol_poison_blade_vortex_zh.md](07-tracked-builds/poe2_1.0.0_lolcohol_poison_blade_vortex_zh.md) | **Lolcohol 刺客剧毒飞刃风暴追踪**：记录 12-09 构筑概念中的 `Lethal Venom` 短毒转坏死毒、`Catla's Gloom` 手套镶嵌物与 41 级 `Blade Vortex` 抽刺核爆思路 |
| [poe2_1.0.0_darthmicrotransaction_assassin_viper_strike_zh.md](07-tracked-builds/poe2_1.0.0_darthmicrotransaction_assassin_viper_strike_zh.md) | **DarthMicrotransaction 刺客全升华与毒蛇打击首发追踪**：记录 12-09 视频中的刺客 6 分支拆解、`Viper Strike + Lethal Venom` 减毒持续首发计划及与渗透者强度对比 |
| [poe2_1.0.0_lazyexile_shades_eclipse_assassin_zh.md](07-tracked-builds/poe2_1.0.0_lazyexile_shades_eclipse_assassin_zh.md) | **Lazy Exile 双持匕首永续 Eclipse 刺客追踪**：记录 12-10 完整指南中的零陷阱双匕首直通 `Perma-Eclipse`、`Weak Points` 40% 增伤节点、Lv.5/Lv.16 做装与 `Curtain Call` 头盔联动 |
| [poe2_1.0.0_pohx_phys_dagger_assassin_zh.md](07-tracked-builds/poe2_1.0.0_pohx_phys_dagger_assassin_zh.md) | **Pohx 纯物理匕首刺客追踪**：记录 12-10 开荒前瞻中的 `Shroud + Blade of Night + Bloodstalker` 双重连锁清图、`Into The Shadows` 前后期动态切换与转阶段 `Cluster Trap` 预铺穿刺思路 |
| [poe2_1.0.0_ziggyd_dagger_shadow_zh.md](07-tracked-builds/poe2_1.0.0_ziggyd_dagger_shadow_zh.md) | **ZiggyD（Maxroll）双匕首伏击+副手陷阱追踪**：记录 12-10 新手开荒指南中的 `Rearm I` 1 阶陷阱重装、`Glorious Carnage` 充能辅助、Act 1 隐藏收益点位及 4K 树/1.0 PN 勘误 |
| [poe2_1.0.0_devilcat_shadow_leveling_zh.md](07-tracked-builds/poe2_1.0.0_devilcat_shadow_leveling_zh.md) | **恶魔猫（DevilCat）双渗透者开荒与官方刺客展示解包**：记录 12-10 匕首/陷阱双渗透者攻略，及首次曝光的 `Prospero's Coins` 跨升华词缀、`+5 Max Darkness` 与 `Nightmare` 自主攻击机制 |

---

## assets · 素材

| 目录 | 内容 |
|---|---|
| `assets/images/` | **6 张官方天赋树图**（Knight ×2、Assassin ×2、Infiltrator ×2），3840×2160 PNG |
| `assets/ocr/` | 上述 4 张暗影图的 OCR 提取文本（`_o2.txt` 为高质量版，`_tsv.tsv` 为带坐标版） |
| `assets/skills/` | **26 个暗影技能**的 poe2db 抓取数据（含阶级、数值、标签、需求） |
| `assets/raw/` | `news683.json` —— GGG 官方 API 原始 JSON（440KB，留档） |

> 说明：OCR 的 `*_tsv.png`（放大图，约 30MB）已删除，可用 `magick -resize 200%` 随时重新生成。

---

## 阅读路径建议

| 你想做的事 | 从这里开始 |
|---|---|
| Xbox 手柄 Day 1 实战开服 | **[Xbox 暗影 Day 1 总控手册](06-day1/README.md)**（配套 [双修开荒过滤器](06-day1/poe2_1.0.0_xbox_shadow_day1_leveling.filter)） |
| 跟踪外部玩家 BD 动态与待蒸馏条目 | **[外部 BD 追踪看板](07-tracked-builds/README.md)**（如 [GuyThatDies 匕首开荒](07-tracked-builds/poe2_1.0.0_guythatdies_shadow_daggers_zh.md)） |
| 了解 1.0 改了什么 | [中文速览](01-patchnotes/poe2_1.0.0_summary_zh.md) → [完整全译](01-patchnotes/poe2_1.0.0_patchnotes_zh.md) |
| 选个职业开荒 | [全职业开荒推荐](03-builds/poe2_1.0.0_leveling_builds_zh.md) |
| 找 1.0 潜力股轮椅 Build | [寻路者爆炸调和](03-builds/poe2_1.0.0_pathfinder_concoction_wheelchair_zh.md) / [战争使者图腾](03-builds/poe2_1.0.0_warbringer_totem_wheelchair_zh.md) / [战术家迫击炮](03-builds/poe2_1.0.0_tactician_mortar_gas_wheelchair_zh.md) / [炼狱师新召唤](03-builds/poe2_1.0.0_infernalist_minion_wheelchair_zh.md) |
| 玩刺客/暗影 | [暗影四象限决策](03-builds/poe2_1.0.0_shadow_leveling_matrix_zh.md) → [暗影总览](02-analysis/poe2_1.0.0_shadow_analysis_zh.md) → [刺客分析](02-analysis/poe2_1.0.0_assassin_analysis_zh.md) → [毒流轮椅开荒](03-builds/poe2_1.0.0_assassin_leveling_wheelchair_zh.md)（[速查卡](03-builds/poe2_1.0.0_assassin_leveling_cheatsheet_zh.md)） / [陷阱竞速开荒](03-builds/poe2_1.0.0_assassin_trap_leveling_zh.md)（[速查卡](03-builds/poe2_1.0.0_assassin_trap_cheatsheet_zh.md)） → [终局转型](03-builds/poe2_1.0.0_assassin_endgame_eclipse_zh.md) → [传奇物品速览](02-analysis/poe2_1.0.0_uniques_watchlist_zh.md) |
| 玩渗透者 | [暗影四象限决策](03-builds/poe2_1.0.0_shadow_leveling_matrix_zh.md) → [渗透者分析](02-analysis/poe2_1.0.0_infiltrator_analysis_zh.md) → [渗透者陷阱开荒](03-builds/poe2_1.0.0_infiltrator_trap_leveling_zh.md)（[速查卡](03-builds/poe2_1.0.0_infiltrator_trap_cheatsheet_zh.md)） / [渗透者毒匕首开荒](03-builds/poe2_1.0.0_infiltrator_poison_leveling_zh.md) → [渗透者升华树](04-reference/poe2-shadow-1.0-infiltrator-tree-analysis.md) |
| 查陷阱充能/冷却机制 | [陷阱充能解析](02-analysis/poe2_1.0.0_trap_cooldown_charges_zh.md)（双手武器槽 / 13 基底 / CDR 公式 / +1 充能来源） |
| 查升华树与基础树加点 | [刺客升华树](04-reference/poe2-shadow-1.0-assassin-tree-analysis.md) / [渗透者升华树](04-reference/poe2-shadow-1.0-infiltrator-tree-analysis.md) / **[暗影 1.0 天赋树双线路线](03-builds/poe2_1.0.0_assassin_passive_tree_zh.md)** |
| 查术语译名 | [术语表](04-reference/GLOSSARY_zh_terms.md) |

---

## 归档文档

以下文档因**信息滞后**已移入 `assets/archive/`，仅供追溯当时的推断过程，**不要作为当前依据**：

| 文件 | 归档原因 |
|---|---|
| [poe2-1.0.0-patchnote-解读.md](assets/archive/poe2-1.0.0-patchnote-解读.md) | 基于 poe2db 社区 wiki 的解读；已被官方 PN 全译（01 目录）取代 |
| [poe2-assassin-league-start-guide.md](assets/archive/poe2-assassin-league-start-guide.md) | 升华部分写于「官方未公布」时期；已被[刺客升华树](04-reference/poe2-shadow-1.0-assassin-tree-analysis.md)与[开荒轮椅指南](03-builds/poe2_1.0.0_assassin_leveling_wheelchair_zh.md)取代 |
| [poe2-shadow-1.0-build-guide-v2.md](assets/archive/poe2-shadow-1.0-build-guide-v2.md) | 以「机制杠杆」组织、未含具体配点；已被 02 目录三篇分析与 04 目录两棵升华树取代 |

> 这三份文档的**机制分析部分仍然准确**（毒穿盾、双持数学、陷阱物品化等），
> 但涉及「升华树未知」「配点无法确定」的判断已过时。

---

## 已知信息缺口

> 完整 JSON 落地后的分级执行清单与校验步骤见 **[TODO_1.0_POST_JSON.md](TODO_1.0_POST_JSON.md)**。

| 项目 | 状态 |
|---|---|
| ~~各升华树「小点」的具体数值与节点拓扑~~ | ✅ **已由官方 1.0.0 preview `data.json`（`73854d1`）全量补全并完成全库勘误** |
| ~~暗影基础树关键大点与 1–65 级加点路线~~ | ✅ **已全量提取并新建 [暗影 1.0 天赋树路线指南](03-builds/poe2_1.0.0_assassin_passive_tree_zh.md)**（含 `skillOverrides` `Weak Points`、`group 1646`、防御/黑暗/药剂集群与 75+ 洗点） |
| ~~陷阱占用的装备槽~~ | ✅ **已确认：双手武器（TrapTool），3 前 3 后词缀** |
| Soul Contracts / Prospero's Coins 完整词缀池与流程 | 12-10 实机已确认部分跨升华/暗影词缀，完整表与交易规则待开服确认 |
| Act 5–6 区域地图与任务奖励数据 | 待开服/解包补全 |
| 所有 build 的 PoB2 实测 | **未做**（PoB2 引擎树仍为 `0_5`，待 `TreeData/1_0` 发布） |
| 1.0 新建传奇物品完整词条（如 `Winter's Bite`） | 数据库为空存根，待数值表落地（见 [传奇速览 1.6 节](02-analysis/poe2_1.0.0_uniques_watchlist_zh.md)） |

---

*最后更新：2026-12-10（已同步官方 1.0.0 preview 天赋树 JSON 核验勘误）*
