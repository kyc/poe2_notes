# [追踪] Moxsy — Deathsplosion 夏乌拉侍僧凋零引爆匕首开荒

## 1. 追踪元信息

| 字段 | 内容 |
| :--- | :--- |
| **原作者 / 平台** | Moxsy（YouTube / Maxroll） |
| **原帖链接** | 视频（12-09 构筑详解）：http://www.youtube.com/watch?v=Z2EbfLplWE4<br>Maxroll 规划器（施工中）：https://maxroll.gg/poe2/planner/038pi607 |
| **原帖最后更新** | `2026-12-09`（等待 1.0 天赋树 JSON 落地后补全加点路径与过滤器） |
| **本地同步日期** | `2026-12-09` |
| **当前状态** | `Watching`（备选路线观察：属于武僧转夏乌拉侍僧，非暗影升华，待 1.0 JSON 核验数值） |
| **关联主体文档** | `03-builds/poe2_1.0.0_assassin_leveling_wheelchair_zh.md`<br>`03-builds/poe2_1.0.0_infiltrator_poison_leveling_zh.md`<br>`07-tracked-builds/poe2_1.0.0_moxsy_instant_poison_zh.md` |

---

## 2. 原版构筑快照（原汁原味保留）

### 2.1 核心机制：`Herald of Chayula（夏乌拉之捷）` + `Blade Vortex（飞刃风暴）` 凋零引爆
Moxsy 在 12 月 9 日发布的《Decay Stacking Chayula Will Be INSANE! // Path of Exile 2 1.0 "Deathsplosion" Build League Starter》中，提出了一套**不依赖武器白字伤害**的高频混沌引爆开荒方案（职业基底为**武僧 Monk** 升华 **夏乌拉侍僧 Acolyte of Chayula**）：

1. **`Herald of Chayula`（一升华核心）**：
   * 所有**非捷光环攻击击中**默认附加 **`10` 层凋零（Decay）**。
   * 20 级数据库面板下每层凋零造成 **`13` 点基础混沌伤害**（受全局混沌伤害、天赋及技能辅助如 `Brutality` 25% 额外物理伤、混沌辅助 20% 额外混沌伤放大，但**完全不看武器伤害**）。
   * 击杀带凋零的敌人时消耗全部层数触发混沌范围爆炸；打 Boss 时可**主动按下技能键**直接引爆 Boss 身上的全部凋零层数。
2. **为什么选 `Blade Vortex` / `Cobra Lash` 而非 `Viper Strike`**：
   * `Viper Strike` 双持连刺仅算 2 次击中 = `20` 层凋零（`260` 点基础混沌伤），频率过低。
   * **`Blade Vortex（飞刃风暴，41 级解锁）`**：从周围抽取穿刺生成最多 **`50` 把环绕飞刃**，每把飞刃击中 **`5` 次**后消散 = 合计 **`250` 次高频击中**。
   * **理论上限算式**：跑图擦过怪群击中 10 次即叠 `100` 层凋零（`1,300` 基础混沌爆炸）；打 Boss 打满 250 次击中 = `2,500` 层凋零 × `13` = **`32,500`（约 `32,000`）点基础混沌爆炸伤害**（尚未计算任何 `%` 增伤与 `more` 乘区，且不包括飞刃本身 250 次击中的直伤）——直接超越拿着顶级双手锤砸两发 20 级 `Hammer of the Gods`（`3,000%` 效能 ≈ `30,000` 基础伤）。
   * **备选高频技 `Cobra Lash（灵蛇之击）`**：投掷在敌人间弹射的剧毒匕首投射物，1.0 具体数值待 JSON 公布。

### 2.2 夏乌拉侍僧四升华点法与联动链
* **一试炼（2 点）**：**`Herald of Chayula`** — 核心凋零叠加与主动/击杀混沌引爆。
* **二试炼（4 点）**：**`Waking Dream`**（赋予 `Into the Breach`）— 生成提供生命/魔力回复及「获得额外混沌伤害」的裂隙残响。
* **三试炼（6 点）**：**`Threads of Chaos`** — 选择 **「混沌击中伤害同样计入冰冻累积」**，从而让 `Herald of Chayula` 的混沌爆炸冻结敌人，进一步连锁触发 **`Herald of Ice（寒冰之捷）`** 实现全屏双捷连爆（`Herald of Ice` 自身不会叠凋零，不构成无限循环，但可负责碎冰扩散）。
* **四试炼（8 点，二选一）**：
  * **进攻上限向（Moxsy 主选）**：**`Choice of Power`**（残响效果提高 `50%`、拾取范围提高 `50%`、所有夏乌拉之焰均为紫色额外混沌残响）——该效果**同时放大 `Blade of Night` 掉落的黑暗残响（Darkness Remnants）**，加速积累 Darkness 与 `Eclipse` 爆发。⚠️ **导出复核**：该节点在官方导出已更名 **`Lucid Dreaming`**（词条一致：残响 +50% 效果、50% 更远拾取；火焰颜色为其多选 variant）；「一升华核心」节点名亦为 `Herald of the Dreamer`（grants `Herald of Chayula` 技能）。引用节点名时须更新。
  * **生存防御向**：**`Chayula's Gift`**（`+10%` 最大混沌抗、混沌抗性翻倍、`20%` 物理伤害转为混沌承伤）。

### 2.3 开荒起步与前期技能连线（Lv.1–40 过渡）
* **海滩双持倒腾技巧（Mule Tech）**：由于夏乌拉侍僧属于**武僧（Monk）**，开局海滩不掉匕首；作者计划先建一个**暗影（Shadow）**角色，利用「捡第一把 `Glass Shank` 不装备 → 检查点复活白嫖第二把」拿到双匕首，击杀海滩 Boss 后进城存入共享仓库，再切回武僧双持匕首开荒。
* **前期技能与辅助配置**：
  * **`Viper Strike`**：`Swift Affliction` + `Brutality`（1.0 不再削减混沌伤）
  * **`Ethereal Knives`**：`Withering Touch`（1.0 移除减伤惩罚）+ `Brutality`
  * **`Pestilent Volley`（瘟疫齐射）**：`Swift Affliction` + `Prolonged Duration`（**必须等目标已中毒后再释放**，将飞刀插入中毒目标额外扩散一层毒云，弥补双持 `Viper Strike` 2 层毒上限）
  * **清图与辅助插件**：`Contagion`（1.0 虽削弱为仅传染 1 层毒，但前期怪群清图依然好用）、`Blade of Night`（攒黑暗残响 + AoE 清图）、`Whisper of the Damned`（Act 1 末尾解锁，潜行状态下先手施放接 `Viper Strike` 分摊混沌伤）。
* **早期装备词缀优先级**：鞋子 `移动速度`；戒指 `攻击附加物理点伤`；手套 `附加物理点伤 / 攻击速度`；项链 `+# 近战技能等级`；防具 `最大生命 / 元素抗性`。

---

## 3. 追踪更新日志（Changelog）

* **`2026-12-09`**：发布 19 分钟专题开荒指南《Decay Stacking Chayula Will Be INSANE! // Path of Exile 2 1.0 "Deathsplosion" Build League Starter》并上线 Maxroll 规划器草稿（`038pi607`），完整给出 `Herald of Chayula` + `Blade Vortex` 250 次击中 `32,000` 基础凋零爆炸算式、`Threads of Chaos` 混沌感冰连爆 `Herald of Ice` 机制，以及武僧借暗影小号倒腾海滩双匕首的开局步骤。

---

## 4. 差异对照与待蒸馏清单（Distillation Queue）

| 机制 / 技巧 | 原作者方案 | 与我方主体方案差异 | 评估与决策 | 状态 |
| :--- | :--- | :--- | :--- | :--- |
| **`Pestilent Volley` 附加毒云机制** | 对**已中毒**目标释放 `Pestilent Volley`（连 `Swift Affliction + Prolonged Duration`），在双持 `Viper Strike` 2 层毒基础上额外铺一层毒云 | 我方 `03-builds/poe2_1.0.0_assassin_leveling_wheelchair_zh.md` 尚未重点纳入 `Pestilent Volley` 增毒循环 | **高价值待核验**：仅 1 个技能位即可提升前期 Boss 单体叠毒总量；待 1.0 JSON 确认 `Pestilent Volley` 数值与持续时间后决定是否补入毒匕首指南 | `[ ]` 待 JSON 核验 |
| **`Threads of Chaos` + `Herald of Ice` 混沌碎冰连爆** | 走武僧 → 夏乌拉侍僧，用混沌爆炸冻结怪物触发 `Herald of Ice` | 我方主体角色锁定**暗影（刺客 / 渗透者）**，无法直接点出夏乌拉升华 | **跨职业参考**：作为备选开荒职业档案留存，不合并进暗影主体文档 | `[-]` 跨职业存档 |
| **`Choice of Power` 放大黑暗残响（Darkness Remnants）** | 夏乌拉四升华残响 +50% 效果可同步放大 `Blade of Night` 产出的黑暗残响 | 仅夏乌拉侍僧可用，暗影无法获取 | **机制备注**：印证 `Blade of Night` 产出的黑暗残响在标签上属于 `Remnant`（残响）类别 | `[-]` 跨职业存档 |
