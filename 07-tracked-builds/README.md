# 07 · 外部参考 BD 追踪与蒸馏池（Tracked Builds）

> **目录定位**：专用于存档、跟踪社区主播与头部玩家的《流放之路 2》1.0.0 构筑动态，**与 `03-builds/`、`05-filters/`、`06-day1/` 主体定稿区物理隔离**。
> **核心原则**：外部攻略只在本目录如实记录快照与更新日志，不直接修改主体文档；仅当机制经过 1.0 正式补丁/PoB2 核验或实机手感确认后，再通过「蒸馏流程」提纯回流至主体构筑。

---

## 一、追踪总览看板（Tracking Board）

| 作者 / 来源 | 追踪档案 | 原攻略定位 | 最近外部更新 | 当前状态 | 关联主体文档 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GuyThatDies**<br>（Mobalytics） | [poe2_1.0.0_guythatdies_shadow_daggers_zh.md](poe2_1.0.0_guythatdies_shadow_daggers_zh.md) | 刺客匕首潜行开荒（1–5 级双持毒匕首 → 6 级 `Blade of Night` + 闪电之捷清图） | `2026-12-09` | `Distilled`（12-10）<br>（`Brutality I` 已合入；`Blade of Night` 留开服手感实测） | `03-builds/poe2_1.0.0_assassin_leveling_wheelchair_zh.md`<br>`03-builds/poe2_1.0.0_assassin_leveling_cheatsheet_zh.md`<br>`06-day1/README.md` |
| **Fubgun**<br>（YouTube / Mobalytics） | [poe2_1.0.0_fubgun_shadow_traps_zh.md](poe2_1.0.0_fubgun_shadow_traps_zh.md) | 渗透者陷阱开荒（1–51 级冰冻震荡 → 52 级 `Cluster Trap + Living Lightning` 自动抽穿刺 + `Null Trap` 清图 → 终局转刺客匕首） | `2026-12-09` | `Distilled`（12-10）<br>（Lv.16 做装、`Second Wind` 挪位、52+ 分支均已合入） | `03-builds/poe2_1.0.0_infiltrator_trap_leveling_zh.md`<br>`03-builds/poe2_1.0.0_infiltrator_trap_cheatsheet_zh.md`<br>`03-builds/poe2_1.0.0_assassin_trap_leveling_zh.md`<br>`06-day1/README.md` |
| **Jungroan（正荣）**<br>（YouTube / LA 试玩） | [poe2_1.0.0_jungroan_cluster_trap_zh.md](poe2_1.0.0_jungroan_cluster_trap_zh.md) | 20 级 `Cluster Trap` 三重穿刺核爆（单发 `15,069%` 效能，联动渗透者 `Spectral Impale`）+ `Null Trap` 清图 | `2026-12-09` | `Watching`<br>（等次日完整攻略） | `03-builds/poe2_1.0.0_assassin_trap_leveling_zh.md`<br>`03-builds/poe2_1.0.0_infiltrator_trap_leveling_zh.md`<br>`02-analysis/poe2_1.0.0_infiltrator_analysis_zh.md` |
| **Moxsy**<br>（YouTube · 暗影毒系） | [poe2_1.0.0_moxsy_instant_poison_zh.md](poe2_1.0.0_moxsy_instant_poison_zh.md) | 0.01s 瞬逝毒（`Undying Hate` + `Fast Rot` + `Cadi's Ire`）、暗影/毒系四升华横评与渗透者跳板转刺客策略 | `2026-12-09` | `Watching`<br>（等 JSON 核珠宝孔与硬币） | `02-analysis/poe2_1.0.0_assassin_analysis_zh.md`<br>`03-builds/poe2_1.0.0_assassin_leveling_wheelchair_zh.md`<br>`03-builds/poe2_1.0.0_infiltrator_poison_leveling_zh.md` |
| **Moxsy**<br>（YouTube / Maxroll · 夏乌拉） | [poe2_1.0.0_moxsy_chayula_deathsplosion_zh.md](poe2_1.0.0_moxsy_chayula_deathsplosion_zh.md) | 夏乌拉侍僧「Deathsplosion」凋零引爆匕首开荒（`Herald of Chayula` + 50 刃 `Blade Vortex` 250 击中 + 混沌感冰连爆 `Herald of Ice`） | `2026-12-09` | `Watching`<br>（跨职业备选 · 观察 `Pestilent Volley`） | `03-builds/poe2_1.0.0_assassin_leveling_wheelchair_zh.md`<br>`03-builds/poe2_1.0.0_infiltrator_poison_leveling_zh.md` |
| **Lolcohol**<br>（YouTube / Mobalytics） | [poe2_1.0.0_lolcohol_poison_blade_vortex_zh.md](poe2_1.0.0_lolcohol_poison_blade_vortex_zh.md) | 刺客 `Lethal Venom` 短毒转坏死毒 + `Ethereal Knives` 叠 20 穿刺 + 41 级 `Blade Vortex`（500% more 毒幅度）单体核爆 | `2026-12-09` | `Watching`<br>（终局变种观察 · 等 JSON 核减毒时长） | `02-analysis/poe2_1.0.0_assassin_analysis_zh.md`<br>`03-builds/poe2_1.0.0_assassin_leveling_wheelchair_zh.md`<br>`TODO_1.0_POST_JSON.md` |
| **DarthMicrotransaction**<br>（YouTube / Twitch） | [poe2_1.0.0_darthmicrotransaction_assassin_viper_strike_zh.md](poe2_1.0.0_darthmicrotransaction_assassin_viper_strike_zh.md) | 刺客 6 分支全拆解 + 首发 `Viper Strike` 搭配 `Lethal Venom` 减中毒持续时间实测方案 | `2026-12-09` | `Watching`<br>（等 JSON 核 `Viper's Bite` / 浸血匕首数值） | `02-analysis/poe2_1.0.0_assassin_analysis_zh.md`<br>`04-reference/poe2-shadow-1.0-assassin-tree-analysis.md`<br>`03-builds/poe2_1.0.0_assassin_leveling_wheelchair_zh.md`<br>`06-day1/README.md` |
| **Lazy Exile**<br>（YouTube / Mobalytics） | [poe2_1.0.0_lazyexile_shades_eclipse_assassin_zh.md](poe2_1.0.0_lazyexile_shades_eclipse_assassin_zh.md) | 纯双持匕首永续 `Eclipse`（零陷阱、Lv.22 切 `Shadow Extraction + Shadow Assault`、Lv.5/Lv.16 做装与 `Curtain Call` 头盔联动） | `2026-12-10` | `Distilled`（12-10）<br>（`Weak Points` `13829` 已平反 32% 并入天赋路线；Lv.5/16 做装与暗金已合入） | `03-builds/poe2_1.0.0_assassin_passive_tree_zh.md`<br>`03-builds/poe2_1.0.0_assassin_leveling_wheelchair_zh.md`<br>`03-builds/poe2_1.0.0_assassin_endgame_eclipse_zh.md`<br>`TODO_1.0_POST_JSON.md` |
| **Pohx**<br>（YouTube / Twitch / Mobalytics） | [poe2_1.0.0_pohx_phys_dagger_assassin_zh.md](poe2_1.0.0_pohx_phys_dagger_assassin_zh.md) | 纯物理匕首刺客（`Shroud + Blade of Night + Bloodstalker` 双重连锁清图、`Into The Shadows` 动态切换与转阶段 `Cluster Trap` 叠穿刺） | `2026-12-10` | `Distilled`（12-10）<br>（`Into The Shadows` 动态切换已合入；`Jagged Edge` 待开服） | `02-analysis/poe2_1.0.0_assassin_analysis_zh.md`<br>`03-builds/poe2_1.0.0_assassin_leveling_wheelchair_zh.md`<br>`03-builds/poe2_1.0.0_assassin_endgame_eclipse_zh.md`<br>`06-day1/README.md` |
| **ZiggyD**<br>（Maxroll） | [poe2_1.0.0_ziggyd_dagger_shadow_zh.md](poe2_1.0.0_ziggyd_dagger_shadow_zh.md) | 新手向双匕首伏击开荒 + 武器套 II 陷阱保底（揭露 `Rearm I` 1.0 降为 Tier 1 辅助、`Glorious Carnage` 与 Act 1 隐藏宝石/戒指点位） | `2026-12-10` | `Distilled`（12-10）<br>（`Rearm I`、`Glorious Carnage`、Act 1 隐藏点全部合入） | `03-builds/poe2_1.0.0_assassin_leveling_wheelchair_zh.md`<br>`03-builds/poe2_1.0.0_assassin_endgame_eclipse_zh.md`<br>`03-builds/poe2_1.0.0_infiltrator_trap_leveling_zh.md`<br>`06-day1/README.md` |
| **恶魔猫（DevilCat）**<br>（YouTube / 流亡者典籍） | [poe2_1.0.0_devilcat_shadow_leveling_zh.md](poe2_1.0.0_devilcat_shadow_leveling_zh.md) | 匕首/陷阱双渗透者开荒指南 + 官方 Jonathan Rogers 刺客实机解包（首次揭晓 `Prospero's Coins` 跨升华词缀、`+5 Max Darkness` 与 `Nightmare` 自主攻击非召唤物机制） | `2026-12-10` | `Distilled`（12-10）<br>（操作纪律与树侧已合入；硬币全池/`Nightmare` 面板待开服） | `02-analysis/poe2_1.0.0_assassin_analysis_zh.md`<br>`03-builds/poe2_1.0.0_infiltrator_trap_leveling_zh.md`<br>`03-builds/poe2_1.0.0_assassin_leveling_wheelchair_zh.md`<br>`06-day1/README.md`<br>`TODO_1.0_POST_JSON.md` |
| **汇总草案**<br>（tracked 层蒸馏索引） | [poe2_1.0.0_tracked_shadow_leveling_paths_zh.md](poe2_1.0.0_tracked_shadow_leveling_paths_zh.md) | 11 份快照蒸馏为 A–K 十一条开荒路径草案 + 候选四路线，已完成 1.0 天赋树复核与首轮安全项回流 | `2026-12-10` | `Partially Distilled`<br>（首轮已回流，剩余实机闸门见第四节） | 本目录 11 份档案<br>`TODO_1.0_POST_JSON.md` |
| **锁定构想**<br>（Xbox 电动轮椅） | [poe2_1.0.0_shadow_leveling_concept_xbox_electric_zh.md](poe2_1.0.0_shadow_leveling_concept_xbox_electric_zh.md) | 渗透者陷阱电动轮椅定稿构想：2 键主循环、升华 6 点锁定+2 点延迟、Lv.16 做装锚点、分阶段强度预期与止损开关 | `2026-12-10` | `Distilled`（12-10）<br>（核心电动纪律已合入渗透者指南与 Day 1 手册） | `03-builds/poe2_1.0.0_infiltrator_trap_leveling_zh.md`<br>`06-day1/README.md` |
| **天赋树 Review**<br>（官方导出核验） | [poe2_1.0.0_tree_review_zh.md](poe2_1.0.0_tree_review_zh.md) | 以 `poe2-skilltree-1.0/data.json` 复核全部 13 份档案（含 `group 1646` 陷阱簇与 `skillOverrides` `Weak Points` 平反） | `2026-12-10` | `Distilled`（12-10）<br>（结论已全部写回并生成主体天赋树路线） | 本目录全部档案<br>`03-builds/poe2_1.0.0_assassin_passive_tree_zh.md` |

---

## 二、文件命名与状态生命周期

### 1. 文件命名规范
统一采用：`poe2_<版本>_<作者名全小写>_<流派英文短名>_zh.md`
* 示例：`poe2_1.0.0_guythatdies_shadow_daggers_zh.md`、`poe2_1.0.0_siahz_perma_eclipse_zh.md`

### 2. 状态流转定义
* **`Watching`（持续观察）**：原作者仍在频繁迭代，或关键数值依赖 1.0 完整 JSON / 开服实测，暂不合入主体。
* **`Ready to Distill`（待蒸馏）**：已出现高价值新机制/新连线且与 1.0 补丁自洽，等待批量提纯合并进主体文档。
* **`Distilled`（已蒸馏合入）**：当前版本高价值条目均已同步至 `03-builds/` 或 `06-day1/`，仅作存档或等待作者下一轮大改。
* **`Archived`（已搁置淘汰）**：实装后证实不适合个人路线（如过分依赖稀有暗金、Xbox 手柄操作过于繁琐或数据被砍废），保留记录但不回流主体。

---

## 三、蒸馏回流标准流程（Distillation SOP）

1. **原汁原味存档（Snapshot First）**：每次外部攻略更新，先在本目录对应档案中记录「原版快照」与「更新日志（Changelog）」，不掺杂个人魔改，方便后续对比原作者思路变化。
2. **四维过滤评估（Filter Gate）**：将新变动填入档案第 4 节「差异对照与待蒸馏清单」，逐条按以下四项把关：
   * **版本真实性**：是否基于 `1.0.0` 正式补丁（剔除预热期旧升华名称、已删改辅助限制等过时信息）；
   * **数值收益**：是否比现有主体方案有明确的伤害、清图效率或生存提升；
   * **Xbox 手柄适配度**：按键数量与切武器频率是否符合主机端轮椅/可控容错标准；
   * **装备获取成本**：开荒期白/蓝/黄装即可运行，还是强依赖特定暗金。
3. **提纯回流与联动同步（Merge & Sync）**：
   * 仅将**验证后的结论、技能连线、商店正则或过滤规则**写入 `03-builds/` 与 `06-day1/`，并在改动处附简短溯源备注（如 `参考 GuyThatDies 12-09 更新`）；
   * 若涉及新基底、新暗金或新掉落高亮，同步更新 `05-filters/` 或 `06-day1/*.filter` 并运行 `poe2_filter_validate`；
   * 完成后将追踪档案第 4 节对应行勾选为 `[x] 已蒸馏`，更新本看板状态。
