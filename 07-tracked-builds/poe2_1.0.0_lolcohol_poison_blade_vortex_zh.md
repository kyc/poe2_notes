# [追踪] Lolcohol — 刺客剧毒飞刃风暴（Lethal Venom + Blade Vortex）

## 1. 追踪元信息

| 字段 | 内容 |
| :--- | :--- |
| **原作者 / 平台** | Lolcohol（YouTube / Mobalytics / Twitch） |
| **原帖链接** | 视频（12-09 构筑概念）：http://www.youtube.com/watch?v=Ujnxr6nRdKA<br>Mobalytics 施工中草稿：https://mobalytics.gg/poe-2/profile/lolcohol/builds/wip-lolcohol-shadow-league-starter |
| **原帖最后更新** | `2026-12-09`（等待 1.0 天赋树 JSON 公布后验证极短毒阈值并更新 Mobalytics） |
| **本地同步日期** | `2026-12-10` |
| **当前状态** | `Watching`（概念验证阶段：依赖 1.0 新天赋树减毒持续节点与 `Undying Hate` 珠宝孔，暂不替换开荒主体） |
| **关联主体文档** | `02-analysis/poe2_1.0.0_assassin_analysis_zh.md`（第 9.4 节）<br>`03-builds/poe2_1.0.0_assassin_leveling_wheelchair_zh.md`<br>`07-tracked-builds/poe2_1.0.0_moxsy_instant_poison_zh.md`<br>`TODO_1.0_POST_JSON.md` |

---

## 2. 原版构筑快照（原汁原味保留）

### 2.1 核心引擎：`Lethal Venom` 短毒高频转 20 秒坏死毒
Lolcohol 在 12 月 9 日发布的《PoE 2 - Everyone Is Sleeping on Assassin League Start Builds》中，围绕刺客升华 **`Lethal Venom`** 提出了一套以 **`Blade Vortex（飞刃风暴）`** 为单体核爆触发器的毒系方案：

1. **反转 `Lethal Venom` 单毒限制**：
   * `Lethal Venom` 提供 `Poisons you inflict deal Damage 30% faster`，但限制**无法对已带有非坏死性中毒的目标再次施加非坏死性中毒**；普通毒过期时有概率重新施加为持续时间不可缩放的坏死性中毒（Necrotic Poison）。⚠️ **数值冲突（导出复核）**：官方导出 `Lethal Venom` 原文为 **50% 概率、不可缩放 16 秒**（见 [天赋树 Review](poe2_1.0.0_tree_review_zh.md)），与上文 20%/20 秒口述不一致、PN 无明文，引用须双轨待实机。
   * 当技能击中频率为每秒 `10` 次时，只要把普通毒持续时间压到 **`≤ 0.1` 秒**，每次击中挂上的普通毒都会在下一击到来前瞬间过期并不断掷骰 `20%` 转化，从而在 20 秒窗口内叠出多层高伤坏死毒。
2. **压缩中毒持续时间的 5 个来源**：
   * 升华 **`Lethal Venom`**：中毒造成伤害加快 `30%`；
   * 辅助宝石 **`Swift Affliction`（极速腐化）**：提供 `less` 持续时间；
   * 天赋树节点：减少中毒 / 异常状态持续时间（`reduced/less duration of poisons`）；
   * **手套镶嵌物 `Catla's Gloom`（前缀词缀）**：伤害型异常状态造成伤害加快 **`14–20%`**；
   * **永恒珠宝 `Undying Hate`（转化显著天赋 `Fast Rot`）**：每 `10` 点贡品（Tribute）提供 **`1%` 减少伤害型异常状态持续时间**。

### 2.2 单体三步核爆轴（`Ethereal Knives` + `Blade Vortex`）
* **刷图过渡**：由于单目标高频抽刺轴不适合快节奏跑图，Lolcohol 计划刷图阶段先用 **`Cobra Lash（灵蛇之击）`** 等清图技能。
* **Boss 单体三步轴**：
  1. **铺底毒**：高频攻击先触发一次 `20%` 转化，在 Boss 身上挂出 **20 秒坏死毒**（因普通毒仅 `0.1` 秒极易断档，必须靠 20 秒坏死毒维持目标始终处于「已中毒（Poisoned）」状态）；
  2. **叠穿刺**：使用 **`Ethereal Knives（虚空之刃）`** 快速向目标叠满 **`20` 层穿刺（Impales）**；
  3. **飞刃抽刺转毒**：引导 **`Blade Vortex（飞刃风暴，Tier 11 / 41 级解锁）`**（*勘误：原档案按 poe2db 13 级展示宝石误标为 52 级，已按 `assets/skills/Blade_Vortex.txt` 核实为 Tier 11 = 41 级*）从已中毒目标身上抽取穿刺生成环绕飞刃；从中毒目标抽取的飞刃自带 **`500% more` 中毒幅度**（幽魂飞刃另获 `100%` 额外混沌伤）。最多 `50` 把飞刃高频旋转击中目标，将 `500% more` 幅度的短毒持续转化为 20 秒坏死毒。

### 2.3 作者自述的风险与未知点
* 作者明确提示该构筑目前仍为**高风险概念验证（"might be complete bait"）**，成败完全取决于 1.0 新天赋树能否在低预算下将普通毒持续压至 `~0.1s` 级别。
* 作者末尾提出疑问：当坏死毒持续被锁定为不可缩放的 `20` 秒时，堆叠「中毒造成伤害加快（deal damage faster）」是否直接等价于独立 `more` 总伤乘区（已向 GGG 设计师 `Viperesque` 求证）。

---

## 3. 追踪更新日志（Changelog）

* **`2026-12-09`**：发布 8 分 48 秒视频《PoE 2 - Everyone Is Sleeping on Assassin League Start Builds》及 Mobalytics 草稿（`wip-lolcohol-shadow-league-starter`），提出 `Lethal Venom` + `Catla's Gloom` 手套镶嵌物 + `Undying Hate (Fast Rot)` + `Ethereal Knives` 叠 20 层穿刺 + `Blade Vortex`（`500% more` 中毒幅度）的终局/41+（原误标 52+，已按 Tier 11 修正）单体核爆循环。

---

## 4. 差异对照与待蒸馏清单（Distillation Queue）

| 机制 / 技巧 | 原作者方案 | 与我方主体方案差异 | 评估与决策 | 状态 |
| :--- | :--- | :--- | :--- | :--- |
| **手套镶嵌物 `Catla's Gloom`（14–20% 伤害型异常加速）** | 手套打孔镶嵌 `Catla's Gloom` 获取 `14–20%` 伤害型异常造成伤害加快，与 `Fast Rot` 协同压短普通毒时长 | 我方先前仅收录了 `Undying Hate (Fast Rot)` 与血脉辅助 `Cadi's Ire`，未纳入该手套镶嵌物 | **高价值新词缀源**：已补充进 `TODO_1.0_POST_JSON.md` P0-1 瞬逝毒核查清单，预载后核实获取途径与镶嵌物分类 | `[x]` 已登记<br>（12-10） |
| **`Blade Vortex`（500% more 毒幅度）作为短毒转坏死毒引擎** | 先挂坏死毒维持目标中毒状态（口述 20s，导出 16s 待实机）→ `Ethereal Knives` 叠 20 层穿刺 → `Blade Vortex` 抽刺生成 `500% more` 毒幅度飞刃高频转毒 | 我方开荒主体采用 1 级双持 `Viper Strike` 轮椅推图（`Blade Vortex` 经核实为 **Tier 11 / 41 级**解锁，但需贴身 `1.5m` 引导抽刺且依赖终局压毒时长组件）；**导出复核**：五来源中的天赋项实际仅远端 `Building Toxins`（毒时长 -20%）+ `Faster Poison` 5% 小点，树本身压缩能力远弱于概念所需，缺口全押 `Undying Hate`/`Catla's Gloom` | **不适合作为前期开荒方案**：Xbox 手柄开荒期贴身引导抽刺容错低且依赖终局珠宝压毒时长；保留为**终局刺客（75+ 级）**备选变种，待正式版核坏死毒数值与珠宝圈选后与 Moxsy 瞬逝毒对比 | `[ ]` 待实机终局验算 |
| **坏死毒 20s 锁时长下的「加快伤害」乘区** | 询问在持续时间不可缩放的 20s 坏死毒上，`deal damage faster` 是否直接变成纯 `more` 总伤 | 按 PoE2 结算规则，固定 20s 窗口内提升每秒跳伤速率不缩短总时长，等价于独立 `more` 乘区 | **理论自洽**：待开服实测确认 `Lethal Venom` 转化出的坏死毒是否继承施加者的 `deal damage faster` 词缀 | `[ ]` 开服实测项 |
