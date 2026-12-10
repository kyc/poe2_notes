# PoE2 1.0.0 完整 JSON 落地后 · 后续工作清单（TODO Roadmap）

> **创建日期**：2026-12-08
> **触发时机**：GGG 放出完整 1.0.0 天赋树 JSON（预计 **2026-12-09 ~ 12-11**，预下载为 12-11 07:00 UTC / 北京时间 15:00，正式开服为 12-11 19:00 UTC / 北京时间 12-12 03:00）且 `poe2brain` / PoB2 同步更新至 `1.0.0` 后立即启动。
> **文档目的**：登记当前所有受限于「完整 JSON 未发布 / 本地库停留在 `0.5.5`」的挂起任务，确保数据落地后按优先级闭环所有构筑与参考文档。

---

## Step 0 · 数据落地与工具链就绪检查（前置动作）

- [ ] **0.1 留档官方原始数据**：将 GGG 官方放出的 1.0.0 完整天赋树 JSON 保存至 `assets/raw/passive_tree_1.0.0.json`（与 `assets/raw/news683.json` 同级）。
- [ ] **0.2 校验本地工具链同步状态**：调用 `poe2_status` 检查 `poe2brain` 数据库与无头 `PoB2` 是否已更新至 `1.0.0`（确认 `poe2_inspect_gem("Viper Strike")` 与暗影区节点可正常查询）。
- [ ] **0.3 同步全库基线声明**：数据同步完成后，更新 `README.md` 顶部「数据基线说明」与底部「已知信息缺口」状态表。

---

## P0 · 刺客开荒与终局构筑直通校验（最高优先级，直接服务开服实战）

### P0-1：暗影 166 个新天赋节点解析与开荒/终局加点路线
- [ ] **节点池提取**：从 `passive_tree_1.0.0.json` 中筛选暗影/武僧区新增的 **166 个暗影主题天赋**，重点统计：
  - 中毒幅度（Poison Magnitude）、中毒速度（Damaging Ailments deal damage faster）、**减少中毒持续时间**与**额外中毒层数上限（+Max Poisons）**节点；
  - **终局「0.01s 瞬逝毒」新树珠宝孔与镶嵌物核查（参考 Moxsy / Lolcohol）**：1.0 移除主干道珠宝孔改为 63 个显著后置孔位，核查新树上永恒珠宝 `Undying Hate`（征服 Amanamu）能否圈出 2~3 个可叠加的 **`Fast Rot`**（每 10 Tribute 提供 2% 幅度 + 1% 减异常持续）并堆高 Tribute，配合血脉辅助 `Cadi's Ire`（每怒气毒快 2%）与手套镶嵌物 **`Catla's Gloom`**（`14–20%` 伤害型异常造成伤害加快）实现普通毒 0.01–0.18s 瞬逝高频转 20s 坏死毒（同步对比 `Viper Strike` 与 `Blade Vortex` 500% more 毒幅度触发器）；
  - 持续伤害（DoT）、混沌伤害与药剂回复/充能（1.0 加强至 ×2~2.5）集群位置；
  - 偏斜值（Deflection Rating）、闪避/ES 复合防御与暴击伤害加成节点位置；
  - **开荒早期增伤节点与新技能核查（参考 Lazy Exile）**：定位暗影起手区的 **`Weak Points`** 集群（抽取穿刺 `+20%` 增伤 + 伤害型异常状态 `+20%` 增伤，合计 `40%` 增伤），并核查 `Nightmare`（15 秒恶魔分身复制技能）的具体数值与适用场景；
  - **陷阱开荒关键节点核查**：定位暗影起手区的 **`+1 冰冻消耗（+1 Freeze Consumption）`** 节点、陷阱冷却/投掷速度轮盘，以及周边元素曝露效果与诅咒幅度节点（同步回填至 `03-builds/poe2_1.0.0_assassin_trap_leveling_zh.md`）；
  - **关键未知数核查**：检索全树与暗影专精中是否存在 **`+Maximum Darkness`（最大黑暗上限）** 词缀（直接决定 `Eclipse` 窗口长度与 `Dark Fortune` 爆发上限，补齐 `02-analysis/poe2_1.0.0_assassin_analysis_zh.md` 第 506 行缺口）。
- [ ] **新增路线文档**：新建 `03-builds/poe2_1.0.0_assassin_passive_tree_zh.md`，给出 **1–65 级开荒加点优先级（含敏/智属性分配节点）** 与 **75+ 级终局洗点最短路径**。
- [ ] **同步更新现有指南**：将验证后的天赋关键集群回填至 `03-builds/poe2_1.0.0_assassin_leveling_wheelchair_zh.md`、`03-builds/poe2_1.0.0_assassin_leveling_cheatsheet_zh.md` 与 `03-builds/poe2_1.0.0_assassin_endgame_eclipse_zh.md`。

### P0-2：PoB2 无头实测与「挤水分」审计（`poe2_pob_*` 工具链）
- [ ] **实测模型 A（Lv.52 Act 4 结束 · 轮椅开荒盘）**：
  - 配置：双持 49 级 `Kris Knife` / 52 级 `Parrying Dagger` + 升华 `Lethal Venom` + 4/5 孔 `Viper Strike` + `Herald of Plague` + `Withering Presence` / `Ghost Dance`。
  - 核查项：真实中毒 DPS、单目标最大叠毒层数、单次重击 EHP（`poe2_pob_hc_audit`）以及 `51 敏 / 51 智`（满级 `86 敏 / 86 智`）属性缺口；
  - **核心机制实测（开服必验 · Moxsy 预警）**：实测 1.0 基础 4 秒毒下，点出 `Lethal Venom` 后是否会因「双持两把武器分别命中」锁死 `Viper Strike` 副手命中与 `Virulent Burst` 的叠毒；横向对比「22 级直点 `Lethal Venom`」「延后点 `Lethal Venom`（一试炼先点 `Reaper's Touch`）」「渗透者 `Maligaro's Workshop` 开荒后期洗回刺客」三条路线的真实 DPS 与手感，并单独建立终局「0.01s 瞬逝毒（`Undying Hate` + `Fast Rot` + `Cadi's Ire`）」PoB2 验算模型。
- [ ] **实测模型 C（Lv.31–65 刺客冰冻震荡陷阱开荒盘 · `poe2_1.0.0_assassin_trap_leveling_zh.md`）**：
  - **核心机制实测（开服必验）**：`Shroud` 标注 `Requires: Dagger` 而陷阱技能标注 `Requires: Trap`，开服第一时间实测「武器套 II 切匕首按 `Shroud` 进潜行 → 切回武器套 I 丢 4 发 `Concussive Trap` 并按 `Detonate`」是否会因切换武器打断潜行或破坏全员 `Ambush` 判定；
  - **升华技能等级缩放核查**：确认二升华（Act 3）点出 `Marked for Death` 后，赋予的 `Assassin's Mark` 在低角色等级时的实际可用等级与暴击弱点幅度缩放；
  - **Fubgun 主体 + Jungroan 实机意见合并核查**：确认 `Herald of Ice` 陷阱触发实效、41 级 `Null Trap` 清图与 `Dark Fortune` 残响/`Shadowcloak` 联动、天赋/装备上的 **`Trap Rearm`（陷阱自动重装）** 具体数值，以及 52 级 `Cluster Trap` 打 Act 5 超大 Boss 的取舍，信息落地后统一合并优化两份陷阱开荒文档；
  - **PoB2 核查**：核验 4 发碎冰 × 满 50 Darkness（+100% more）+ `Cold Exposure` + `Elemental Weakness` 的真实单轮总伤与魔力消耗。
- [ ] **实测模型 B（Lv.85+ 异界图鉴 · `Eclipse + 3 Shade` 终局爆发盘）**：
  - 配置：双持高本地暴击 `Cinquedea` + 暴击率手套 + `Grim Bargain` + `Cloak of Darkness`（120 Spirit）+ `Eclipse`，对比「路线 I · 混合毒爆（`Viper Strike`）」与「路线 II · 纯直伤（`Shadow Assault`）」。
  - 核查项：
    - 去掉虚高配置后的真实暴击率与基础约 **8.3 秒** `Eclipse` 窗口峰值 DPS（同步评估 `100 Glory` 启动周期与窗口外常态 DPS 基线）；
    - **`Cloak of Darkness` 联动判定**：开服/PoB2 实测 `Eclipse` 的「视为消耗满额 Darkness（`count as expending`）」是否真正触发 `Cloak of Darkness` 的「实际消耗转化守护（`Darkness that you consume`）」，核算守护盾真实覆盖率；
    - **路线 I 混合毒爆乘区审计**：对比去掉 `Escalating Poison` / `Despair` / 枯萎后，`Lethal Venom` + `Swift Affliction II` + `Deadly Poison II`（降击中伤害）与 `Supercritical` 暴击直伤之间的收益权衡；
    - **新暗金与匕首基底上限核查（参考 Lazy Exile）**：核实 49 级 **`Kris Knife`** 基底是否自带 **`+1 Shade`** 词缀（双持是否可叠加至 `+2 Shade`），并锁定官方预览**破潜幸运暴击头盔（赋予技能 `Curtain Call`）**的装备本体名称与完整词缀，评估其替换稀有头盔的收益；
    - **终局连招蓝耗压力**：核算 `Shroud`（20 级 81 Mana）+ `Eclipse`（57 Mana / 0.75s 施法）+ 高攻速连招下，单靠副手 `Mind Rune` 物理吸蓝在转阶段/无法吸取词缀下的续航缺口。

### P0-3：1.0 新增 20+ 匕首基底与新辅助宝石数据补全
- [ ] **补全 20+ 新匕首基底表**：检索 1.0 新增匕首基底的掉落等级、基础攻速（APS）、物理白字与基底词缀，更新：
  - `03-builds/poe2_1.0.0_assassin_leveling_wheelchair_zh.md`（第 7.2 节过渡匕首表）
  - `03-builds/poe2_1.0.0_assassin_leveling_cheatsheet_zh.md`（第 4.1 节匕首避坑表）
  - `05-filters/poe2_1.0.0_assassin_poison_leveling.filter`（将优选新匕首基底加入模块 2 高亮列表）
- [ ] **核查辅助宝石数值**：确认 `Deadly Poison I / II` 在 1.0 的真实基础数值（消除 `0.5.5` 数据库中 `Quality:` 前缀歧义），并排查 70 个新辅助宝石（如 `Dismember`、`Impaling Blade` 等）是否有更优连线替换。

---

## P1 · 暗影全职业升华与未知机制闭环（完善 `02-analysis/` 与 `04-reference/`）

- [ ] **P1-1：升华前置「小点」数值与节点连线确认**
  - 补全 `04-reference/poe2-shadow-1.0-assassin-tree-analysis.md`（8 个前置小点）与 `04-reference/poe2-shadow-1.0-infiltrator-tree-analysis.md`（各分支前置小点）的具体数值。
  - 核实刺客 `Veil of Night / Elusive Shade` 二选一分支与渗透者 `The Grand Heist` 三选一汇聚节点的升华点数消耗（确认全点满是否严格为 16 点 / 10+ 点）。
- [ ] **P1-2：未收录暗影技能与 `Soul Contracts` 机制补全**
  - 核查 `02-analysis/poe2_1.0.0_shadow_analysis_zh.md` 第 259 行标记的 5 个未定稿技能：`Nightmare`（梦魇）、`Cobra Lash`（1.0 阶级）、`Jagged Edge`、`Viper's Bite`、`Weaver's Trap`（确认是否改名或收录），同步更新 `03-builds/poe2_1.0.0_assassin_leveling_wheelchair_zh.md` 第 44 行的 `Nightmare` 阶级标注。
  - 补全刺客分支三 `Prospero's Blade` 解锁的 **Soul Contracts（灵魂契约）** 与 **Prospero's Coins（普罗斯佩罗硬币，最多 2 枚）** 完整掉落与词缀机制。
- [ ] **P1-3：陷阱（Trap）装备槽位与渗透者（Infiltrator）实测闭环**
  - 确认 20+ 种 `Trap` 基底物品占用的具体装备槽位（主手/副手/双手/专用槽）及词缀池，更新 `02-analysis/poe2_1.0.0_infiltrator_analysis_zh.md` 第 730 行，并用 PoB2 实测 `Dart Traps + Izaro's Prototype + Spectral Impale` 循环 DPS。
- [x] **P1-4：对 `02-analysis/poe2_1.0.0_infiltrator_analysis_zh.md` 执行全量交叉审计**（已于 2026-12-08 完成，直接核对 4K 官方原图并同步修正 `Stolen Sight` 与 `Neurotoxin` 数值至全库）
  - 参照已完成的 `poe2_1.0.0_assassin_analysis_zh.md` 审计标准，逐项核对渗透者独立分析与 `assets/skills/` 抓取文本、OCR 原文及 `04-reference/GLOSSARY_zh_terms.md` 的一致性。

---

## P2 · 战役 Act 5–6、图鉴新树与终局过滤器扩展

- [ ] **P2-1：补充 Act 5–6 区域等级、Boss 机制与新增任务奖励**
  - 提取 Act 5–6 新增 24 个区域、18 个 Unique Boss 及新增永久任务奖励（武器套天赋点 / 抗性 / 精神），补全 `03-builds/poe2_1.0.0_assassin_leveling_wheelchair_zh.md` 第十节与 `03-builds/poe2_1.0.0_assassin_leveling_cheatsheet_zh.md` 第二节。
- [ ] **P2-2：重做后的 75 点核心图鉴天赋树（Core Atlas Tree）与征服者挂机策略**
  - 解析 75 点图鉴树拓扑，规划刺客开荒进异界后的图鉴加点路线，以及 `Conquerors of Wraeclast`（招募部队 / 委派指挥官挂机清图）资源循环。
- [x] **P2-3：生成终局 `Eclipse + 3 Shade` 爆发流专属物品过滤器**（已于 2026-12-08 生成并校验通过 `05-filters/poe2_1.0.0_assassin_endgame_eclipse.filter`）
  - 基于 `03-builds/poe2_1.0.0_assassin_endgame_eclipse_zh.md`，生成 `05-filters/poe2_1.0.0_assassin_endgame_eclipse.filter`（突出高本地暴击 `Cinquedea / Kris Knife`、暴击率手套、暴伤珠宝、精神护符与终局高阶通货）。
- [ ] **P2-4：更新全职业开荒横向评级表**
  - 结合 1.0 实测数据复核 `03-builds/poe2_1.0.0_leveling_builds_zh.md` 中暗影刺客的评级（当前为 `B（首发）`）及与其他 5 个开荒方案的横向对比。
