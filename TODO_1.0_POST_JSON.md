# PoE2 1.0.0 完整 JSON 落地后 · 后续工作清单（TODO Roadmap）

> **创建日期**：2026-12-08
> **触发时机**：GGG 放出完整 1.0.0 天赋树 JSON（预计 **2026-12-09 ~ 12-11**，预下载为 12-11 07:00 UTC / 北京时间 15:00，正式开服为 12-11 19:00 UTC / 北京时间 12-12 03:00）且 `poe2brain` / PoB2 同步更新至 `1.0.0` 后立即启动。
> **文档目的**：登记当前所有受限于「完整 JSON 未发布 / 本地库停留在 `0.5.5`」的挂起任务，确保数据落地后按优先级闭环所有构筑与参考文档。

---

## Step 0 · 数据落地与工具链就绪检查（前置动作）

- [x] **0.1 留档官方原始数据**：GGG 官方 1.0.0 preview 天赋树导出（`73854d1`）已同步至工作区 `../poe2-skilltree-1.0/data.json`（含 `0.5.5h → 1.0.0` 全量 diff 与中文摘要）。
- [ ] **0.2 校验本地工具链同步状态**：`poe2brain` 已同步 `1.0.0` 数据集，但无头 `PoB2` 引擎树仍停留在 `0_5`（`pob2_tree_lag`），待 `TreeData/1_0` 落地后复检。
- [x] **0.3 同步全库基线声明**：已于 2026-12-10 完成 `README.md`、`04-reference/`、`02-analysis/`、`03-builds/` 与 `06-day1/` 的 1.0.0 天赋树基线声明与升华勘误同步。

---

## P0 · 刺客开荒与终局构筑直通校验（最高优先级，直接服务开服实战）

### P0-1：暗影 166 个新天赋节点解析与开荒/终局加点路线（✅ 已于 2026-12-10 落地主干闭环，仅剩永恒珠宝实机圈位）
- [x] **节点池提取**（已从 `poe2-skilltree-1.0/data.json` 全量提取并归档至 `03-builds/poe2_1.0.0_assassin_passive_tree_zh.md`）：
  - **中毒 / 混沌 / 穿刺集群**：已提取 `group 1576`（`Instilled Venom` 坏死毒挂枯萎）、`group 1626`（`Deep Trance` 攻速/效率）、`group 1681`（`Festering Wounds` + `Faster Poison` 5% 小点）、`group 1697`（`Necrosectomy` + 3 个毒/穿刺双吃小点）、`group 1878`（`Distant Dreamer` 额外混沌伤/抗）、`group 1783 / 1769`（`Torturer's Thrill` / `Vivisection`）及游侠侧 `Stacking Toxins` / `Building Toxins`（-20% 毒持续）；
  - **终局「0.01s 瞬逝毒」新树珠宝孔与镶嵌物核查（待开服实机圈位）**：1.0.0 JSON 确认全树 `jewelSlots` 由 31 翻倍至 **68**（67 个 `isJewelSocket` 节点，暗影区邻近孔位含 `22613` / `25809` / `38296` / `51396`），基础树几乎不提供压毒时长，永恒珠宝 `Undying Hate`（征服 Amanamu）能否圈出 2~3 个高 Tribute **`Fast Rot`** 配合 `Cadi's Ire` 与 **`Catla's Gloom`** 实现瞬逝高频转 **16s（50% 转化）** 坏死毒仍待开服实机/PoB2 1.0 核验；
  - **药剂与防御集群**：已提取紧贴陷阱轮盘的 `group 1704`（`Altered Brain Chemistry` +90% 蓝药回复 / `Warding Potions`）、游侠侧 `group 1642`（`Efficient Alchemy` +60% 回复）、偏斜/ES 核心 `group 1711`（`The Soul Meridian` 23% 闪避转偏斜 + 10% 保留效率）与 `group 1712`（`Mending Deflection` 20% 偏斜伤回血）及 `Chakra of Stability` / `Shimmering Mirage`；
  - **暗影专属起手盘 `skillOverrides` 核查（✅ `Weak Points` 已平反）**：直读 `data.json` 尾部 `Shadow.overridePairs` 实锤 **`Weak Points`（`13829`）确实位于暗影 1–15 级起手盘**（抽取穿刺 `+16%` + 伤害型异常 `+16%` = **合计 `+32%` 增伤** + `+10%` 异常持续，非口述 40%），同盘另含 **`Careful Planning`（`363`，+15% CDR）** 与 **`Paralysed in Fear`（`53204`，+50% 定身累积 + 定身威吓）**；仅 **`Nightmare`（梦魇）** 具体面板数值/冷却待开服技能表补齐；
  - **陷阱开荒关键节点核查（✅ 已核实）**：暗影中内环 `group 1646` **`Specialty Sapper`（`55114`）**（+1 冰冻/感电消耗 + 10% 重装）与 **`Engineering Enigma`（`53287`）**（+1 陷阱冷却充能），以及 `Catalytic Trigger`（`29726`）、`Clever Construction`（`63659`，+1 等级/+1 上限）、`Mechanical Genius`（`1403`）、`Devastating Devices`（`37688`）与外环 `Careful Planning`（`47994`）；
  - **关键未知数核查（✅ `+Maximum Darkness` 已闭环）**：暗影基础树 `group 1774`（`A Debt to Darkness` `47569` `+5` + `50587` `+3` + `162` `+2` = 4 点拿 `+10`）与 `group 1446`（`20445` `+3`）合计 **`+13 Maximum Darkness`**，叠加 `Prospero's Coins`（`+5`）与决斗者升华（`+5`）。
- [x] **新增路线文档**：已新建 `03-builds/poe2_1.0.0_assassin_passive_tree_zh.md`，完整给出 **Lv.1–21 双修通用起手 → Lv.22–65 渗透者陷阱 / 刺客毒匕首双线加点顺序、敏智 1:1 属性分配、16 点武器套分配、75+ 级终局 `Eclipse` 最短洗点路径与涂油推荐**。
- [x] **同步更新现有指南与索引**：已完成 `README.md`、`03-builds/`、`06-day1/README.md` 与 `07-tracked-builds/` 全部交叉链接与勘误同步（含 `Weak Points` `13829` 平反）。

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

- [x] **P1-1：升华前置「小点」数值与节点连线确认**（已于 2026-12-10 按官方 1.0.0 preview `data.json` 全量闭环）
  - 已补全刺客（9 个小点，全树 17 点）与渗透者（10 个小点，单路径 12 点 / 全树 18 点）全部精确数值与连线拓扑（含刺客 `Marked for Death` 独立 2 点、`Dark Fortune` 由 `First Blood`/`Into the Shadows` 双线汇聚，及 `Lethal Venom`/`Dark Fortune`/`Reaper's Touch`/`Izaro's Prototype`/`Dart Traps` 终版数值纠偏），全库同步完成。
- [ ] **P1-2：未收录暗影技能与 `Soul Contracts` 机制补全**
  - 核查 `02-analysis/poe2_1.0.0_shadow_analysis_zh.md` 第 259 行标记的 5 个未定稿技能：`Nightmare`（梦魇，12-10 官方展示已确认其为满 Glory 自主追击敌人的梦魇造物且无 `Minion` 标签、吃玩家自身攻击伤害与光环，待核具体阶级/倍率/持续）、`Cobra Lash`（1.0 阶级与数值）、`Jagged Edge`、`Viper's Bite`、`Weaver's Trap`（确认是否改名或收录），同步更新 `03-builds/poe2_1.0.0_assassin_leveling_wheelchair_zh.md` 第 44 行的 `Nightmare` 阶级标注。
  - 补全刺客分支三 `Prospero's Blade` 解锁的 **Soul Contracts（灵魂契约）** 与 **Prospero's Coins（普罗斯佩罗硬币，最多 2 枚）** 完整掉落与词缀表（12-10 官方展示已破冰硬币为已污染跨升华+暗影词缀；原待核的「耗暴击球造分身 / 分身死回暴击球」已由 1.0.0 JSON 确认为涂油专属大点 **`Prospero's Due` `14559`，回球几率 20%**；待核完整硬币词缀池、是否可交易与灵魂契约流程）。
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
