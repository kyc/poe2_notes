# 渗透者（Infiltrator）独立深度分析 · PoE2 1.0

> **数据来源与置信度**
> - 1.0 官方 Patch Notes 正文（news/683）
> - 公告内嵌 4 张升华天赋图 → Tesseract OCR 提取（渗透者多数节点 poe2db **尚无独立页面**，OCR 为唯一来源）
> - **poe2db 1.0.0 页交叉验证**：Scapegoat、Dart Traps、Shrapnel Trap、Nightmare 及各陷阱技能
> - 标注 `[已核实]` = OCR 与 poe2db 双向一致；`[OCR]` = 仅图源；`[推算]` = 基于规则的数值推导
> - ⚠️ 与 poe2brain `tree_1_0` 冲突处以 tree_1_0 为准：Stolen Sight 三围不采用；Shade 生命以 Lv18 快照为准；Grand Heist 前置拓扑字段本身有内部矛盾，仍以试炼界面为终审。

---

## 一、渗透者的定位

**一句话**：渗透者是 1.0 的**机制实验田**——把「陷阱（物品）+ 危险物状态机 + 穿刺转化 + 混沌毒素」四个系统缝在一起，上限极高、复杂度也极高。

**基础盘**

| 项目 | 数值 |
|---|---|
| 力量/敏捷/智力 | 7 / 11 / 11（与刺客相同） |
| 主武器 | 匕首 **+ 陷阱（Trap 作为物品类别）** |
| 核心机制 | Neurotoxin、Spectral Impale、Hazard 状态机、Shade、Blind |
| **升华树分支数** | **4 条**（致盲/火焰引爆/周密计划/三大盗窃目标） |
| **全点满消耗** | **12 点**（单路径全分支；全树 10 小点 + 8 大点 = **18 点**） |

### 1.1 升华树结构（官方）

从**右侧起始节点（Root）**出发，4 条分支，其中**底部三条盗窃路径并行汇聚**至 `The Grand Heist`：

```text
[升华起始点 (Root)]
 │
 ├── (+15% 致盲效果) ──▶ [Stolen Sight] ──▶ (+20% 分身生命) ──▶ [Perfect Crime]       致盲/替罪羊分支 (4点)
 │
 ├── (+10% 引爆范围) ──▶ [Leave No Trace]                                             火焰范围引爆分支 (2点)
 │
 ├── (+8% 冷却回复) ───▶ [Expert Planning]                                            冷却回复分支 (2点)
 │
 └── [盗窃目标汇聚分支]
      ├── (+15% 穿刺幅度) ──▶ [Target: Maligaro's Workshop]  ──▶ (+15% 穿刺幅度) ──┐
      ├── (+20% 危险物伤) ──▶ [Target: The Lord's Labyrinth] ──▶ (+20% 危险物伤) ──┼──▶ [The Grand Heist]
      └── (+5% 符文护罩)  ──▶ [Target: Cadigan's Forge]      ──▶ (+5% 符文护罩)  ──┘     （三选一，单线 4点）
```

**升华点预算**：

| 分支 | 节点构成 | 点满消耗 |
|---|---|---|
| 致盲/替罪羊 | 小点 + Stolen Sight + 小点 + Perfect Crime | **4 点** |
| 火焰引爆 | 小点 + Leave No Trace | **2 点** |
| 周密计划 | 小点 + Expert Planning | **2 点** |
| 盗窃目标（**单条路径**） | 小点 + Target + 小点 + The Grand Heist | **4 点** |
| 盗窃目标（两条路径） | 3 + 3 + The Grand Heist | **7 点** |

> **8 点预算下最完整的配置是「致盲分支 4 + 单条盗窃路径 4」。**
> 想同时拿两个 Target 就必须放弃整条致盲分支。

---

## 二、先厘清一个关键事实：陷阱是「物品」

公告两处互证：

1. `Added over 20 Trap base item types.` — 新增 20+ **陷阱基底物品类型**
2. `Added Swords, Daggers and Traps as reward options for the Corrupted Precursor Beacon.` — 把**剑、匕首、陷阱**并列为奖励类别

而所有陷阱技能的「Requires」栏写的是 **`Requires: Trap`**（不是武器、不是等级）`[已核实]`：

```
Fire Trap          → Requires: Trap
Poison Trap        → Requires: Trap
Freezing Trap      → Requires: Trap
Null Trap          → Requires: Trap
Cluster Trap       → Requires: Trap
Shrapnel Trap      → Requires: Trap
Concussive Trap    → Requires: Trap
Electrocution Trap → Requires: Trap
Detonate           → Requires: Trap
```

**结论**：1.0 的陷阱是可装备的物品类别，与武器并列。这是渗透者整条流派的物理基础，也是 PoE2 相对 PoE1 的根本性差异（PoE1 陷阱是纯技能）。

> ✅ **已确认（poe2brain 1.0.0 实测）**：陷阱 = `TrapTool`，路径 `TwoHandWeapons/Traps`，即**双手武器**。
> 需 Dex + Int，**不能直接攻击**，投掷后落地（手动引爆 or 敌人靠近触发）。
>
> **词缀空间**：3 前缀 + 3 后缀，可出 `(105-119)% increased Trap Damage`、`+5 to Level of all Trap Skill Gems`、
> `(100-109)% increased Critical Hit Chance with Traps` 等。
>
> **装备槽冲突**：装陷阱 = **不能用盾 / 副手 / 主手武器**。
>
> 详见 [陷阱充能机制解析](poe2_1.0.0_trap_cooldown_charges_zh.md)。
>
> 待确认：能否腐化 / 亵渎。

---

## 三、危险物（Hazard）状态机 —— 1.0 重做与渗透者的接管

### 3.1 1.0 对危险物的四条新规则 `[已核实]`

| 新规则 | 原文 |
|---|---|
| ① | `Hazards can now only be triggered while they are armed.` |
| ② | `Hazard duration now only ticks down while they are armed.` |
| ③ | `Hazards that trigger at the end of their duration no longer ignore arming time.` |
| ④ | `Hazards that trigger at the end of their duration now no longer reset that duration when rearming` |

翻译成机制语言：

```
危险物生命周期：
  投出 → [装填期 armed=false，不可触发，不耗持续时间]
       → [已装填 armed=true，可触发，持续时间开始倒数]
       → 触发（敌人踩到 / 到时 / 被引爆）
       → 重新装填（持续时间不重置！）
       → 立刻可再次触发
```

**规则 ④ 是最狠的**：到时触发的危险物重新装填后**不重置持续时间**，意味着它一装填好就会**立即再次触发**——变成自动连发。

> **详见**：[陷阱充能机制解析 · 第九章「陷阱触发详细机制」](poe2_1.0.0_trap_cooldown_charges_zh.md#九陷阱触发详细机制)——包含完整生命周期、五种触发入口、各陷阱逐个触发方式、Rearm 循环、Izaro 图腾接管及 Controlled Hazard / Delayed Reaction 对照。

### 3.2 各技能的应对方式 `[已核实]`

| 技能 | 危险物类型 | 触发条件 |
|---|---|---|
| **Shrapnel Trap** | Trap, Hazard | 手动引爆（Detonation Type: **Manual**） |
| **Cluster Trap** | Trap, Hazard | 敌人触发 / 被引爆（炸弹延迟 2 秒） |
| **Fire Trap** | Trap, **Detonator**, Hazard | 敌人触发 |
| **Poison Trap** | Trap, **Detonator**, Hazard | 敌人触发 |
| **Null Trap** | Trap, Hazard | 敌人触发 |
| **Freezing Trap** | Trap, Hazard, **[Fragment]** | 敌人触发 |
| **Concussive Trap** | Trap, **Payoff**, Hazard, Wind | 敌人触发（可引爆冰冻、扩散点燃与扩大毒气云） |
| **Electrocution Trap** | Trap, Hazard | 敌人触发 |

### 3.3 Izaro's Prototype：唯一能「接管」状态机的升华 `[已核实·1.0.0 JSON]`

**Izaro's Prototype**（Lv 1 13 魔力 / Lv 18 78 魔力，图腾）

> 举起 Izaro 的原型图腾，**将你的危险物保持在静止状态**，防止它们被敌人触发。它周期性地释放一次脉冲，**引爆并重新装填**危险物。

| 参数 | 数值（1.0.0 官方 JSON `42151` 终版） |
|---|---|
| 图腾持续时间 | **10 秒** |
| 上限 | 1 |
| 图腾抗性 | **+55% 全元素抗性**、**+25% 混沌抗性** |
| 脉冲半径 | **4 米** |
| 脉冲间隔 | **每 2.5 秒**（早期预览图为 2 秒；含 `Expert Planning` 支线 38% CDR → **~1.81 秒**） |
| **引爆伤害修正** | **被引爆的 Hazards 造成 `30% less Damage`（1.0.0 JSON 新增惩罚）** |
| 冷却恢复词缀 | **也作用于脉冲频率** |
| 品质 | +0-2 秒图腾持续时间 |

**为什么这是渗透者的核心（1.0.0 终版再评估）**：

- 危险物默认是「投出去等敌人踩」的被动机制
- Izaro's Prototype 把它变成「**每 2.5 秒（含 CDR 可压至 ~1.81 秒以内）自动引爆+重装**」的主动输出机器
- 虽然单次引爆附加了 **`30% less Damage`** 惩罚，但换来无限自动重装与高频触发加强后的 `Dart Traps`（0.30s / 6 次）及 `Scrap Collector` 废料循环，在长线 Boss / 站桩塔防场景仍有独特价值

### 3.4 Rearm 辅助的加强 `[已核实]`

| 辅助 | 变化 |
|---|---|
| **Rearm I** | 阶级 **3 → 1**（更早获得）；超越几率 **20% → 25%** |
| **Rearm II** | 超越几率 **30% → 35%** |

「超越几率（Surpassing Chance）」意味着可以**超过 100%**——两次 100% = 必定重新装填两次。配合 Izaro 的强制重装，可以做到一次脉冲触发多轮。

### 3.5 配套：Scrap Collector `[已核实]`

**Scrap Collector**（4 阶，30 Spirit 保留，12 级）
> 当你的手雷或陷阱引爆时，有 **58% 超越几率**留下一个废料残响（Remnant）。
> 收集 **4 个废料**后获得 1 层 **Ordnance（军械）**。
> Ordnance 可用于**绕过手雷与陷阱技能的冷却**。
> 上限 3 层 Ordnance，残响持续 8 秒。

这是陷阱流的**冷却绕过引擎**：58% 超越几率意味着高频率触发，4 个碎片换 1 次免费投掷。

### 3.6 配套：Contingency Plan `[已核实]`

**Contingency Plan**（11 阶，57 魔力，冷却 **50 秒**）
> 刷新**所有**陷阱的冷却，并使接下来几个陷阱造成更多伤害。**不打破潜行**。

- 36% 提高冷却恢复速度
- 被强化的陷阱造成 22% 提高伤害

50 秒冷却的「大重置」，用于爆发窗口。

### 3.7 危险物机器完整循环 `[推算]`

```
Izaro's Prototype 放下（10 秒）
  ├─ 每 2.5 秒脉冲（含 Expert Planning 支线 38% CDR 约 1.81s）→ 引爆所有危险物（30% less）+ 强制重装
  │    ├─ 每次引爆 → Dart Traps 触发（0.30s CD, 6 次；Expert Planning 后是否 7 次（待核））
  │    ├─ 每次引爆 → Scrap Collector 58% 超越几率产废料
  │    └─ Rearm 25-35% 超越几率 → 额外重装
  ├─ 收集 4 废料 → 1 Ordnance → 绕过一次陷阱冷却
  └─ 10 秒内无 CDR 触发 4 次脉冲（含 38% CDR 触发 5 次）× N 个危险物
```

**10 秒窗口内的输出量**：4~5 次脉冲 × 每个危险物（单次 0.7× 伤害倍率），核心补偿在于触发大幅加强后的 `Dart Traps`、Multitrap 与 Rearm 叠加。

---

## 四、Dart Traps：陷阱流的自动炮台 `[已核实·1.0.0 JSON]`

**Dart Traps**（冷却 **0.30 秒 / 6 次使用**；Lv 1 攻伤 40% / Lv 18 攻伤 **120%**；已移除旧 `Hazard` 标签）
> 当你的危险物被激活时触发此技能，以**十字形**发射带**残废（Maim）**与**中毒**的飞镖。

| 参数 | 数值（1.0.0 官方 JSON `38263`） |
|---|---|
| 冷却 | **0.30 秒（6 次，Expert Planning 后是否 7 次（待核））** |
| 攻击伤害 | Lv 1 40% / Lv 18 120% |
| 触发条件 | **危险物被激活时** |
| 投射物 | **4 个，圆形排列** |
| 命中效果 | **施加中毒**、**命中残废** |
| 品质 | +0-20% 残废效果 |

**为什么它是核心**：

- 0.30 秒冷却 + 6 次 = **1.8 秒内可打满 6 轮**（`Expert Planning` 后 7 轮），相比旧预告图（0.40s / 5 次）明显加强
- 4 投射物 × 基础 6 次 = **24 发飞镖**（Expert Planning 后是否 28 发待核），每发都中毒 + 残废
- 配合 1.0 中毒持续 4 秒 → **毒层可以持续叠满**

---

## 五、Spectral Impale：穿刺的「用途改写」`[OCR]`

### 5.1 规则

> 幽魂穿刺的行为与穿刺完全相同，区别在于：
> - 你施加的穿刺变为**幽魂穿刺**
> - **被抽取时改为附加混沌伤害**（而非物理伤害）
> - 并引发爆炸：对目标及 **1.5 米**内所有目标造成**不可缩放的混沌伤害，等于储存伤害的 60%**（原图口径，`tree_1_0` 节点原文未载比例，待复核）

### 5.2 与 1.0 穿刺改动的耦合 `[已核实]`

| 1.0 改动 | 影响 |
|---|---|
| **穿刺上限 60 → 20 层** | 传统叠层加伤流被砍 2/3 |
| **从中毒目标抽穿刺 → 1.5m 爆炸** | 与 Spectral Impale 的 60% 混沌爆炸**叠加** |
| **能施加穿刺的命中，始终禁止抽取穿刺** | 必须分离「施穿刺」与「抽穿刺」两个技能 |
| 穿刺「更易施加」+ 天赋树新增专精 | 施加端被加强 |

**关键设计**：穿刺不再是「叠 60 层吃加伤」，而是「**存伤害 → 抽出来炸混沌**」的转化器。20 层上限反而让抽取频率更高。

### 5.3 伤害链 `[推算]`

PoE2 穿刺基础：储存**命中前物理伤害的 30%**（poe2brain 0.5.5 口径，1.0 储存比例待复核）

```
单次命中 5000 物理
  → 单层穿刺储存 1500
  → 抽取时附加 1500 混沌（而非物理）
  → 并爆炸 1500 × 60% = 900 混沌（1.5m 范围）
```

**50 层一次抽取**（Maligaro's Extraction 上限）：

| 单次命中物理 | 50 层混沌附加 | 50 层爆炸合计 |
|---|---|---|
| 1000 | 15,000 | 9,000 |
| 5000 | 75,000 | 45,000 |

**注意**：混沌伤害吃混沌增伤与减抗，且爆炸是范围伤害。这条链在群体场景下会乘以目标数量。

### 5.4 穿刺供给端 `[已核实]`

| 技能 | 穿刺能力 |
|---|---|
| **Shrapnel Trap**（1 阶，0 魔力，3s CD / 4 次） | **200% more 穿刺幅度**，**一次施加 3 层穿刺** |
| **Cluster Trap**（13 阶，199%） | **250% more 穿刺幅度**，陷阱与炸弹**各施加 3 层** |
| **Ethereal Knives**（1 阶，12 投射物） | **250% more 穿刺幅度**，命中施加穿刺 |
| **Whirling Blades**（7 阶，20 投射物） | **250% more 穿刺幅度**，命中施加穿刺 |

**Shrapnel Trap 是最优供给端**：1 阶（早期可得）、**0 魔力消耗**、3 秒冷却 4 次、一次 3 层。

### 5.5 抽取端：Maligaro's Extraction `[OCR]`

**Maligaro's Extraction**（1 级技能，4.7 魔力/秒，攻击速度 130% 基础，攻击伤害 10%）
> 引导 Maligaro 之力，伸展手臂**从前方目标身上撕下穿刺**，拉入手中。松开时发射碎片。

| 参数 | 数值 |
|---|---|
| 每次攻击时间命中 | **最多 4 个目标** |
| 无目标时 | 从**尸体**上移除穿刺 |
| **无法施加穿刺** | ✅（符合 1.0 规则） |
| 攻击速度词缀 | **也影响该技能消耗** |
| 抽取半径 | **6 米** |
| 每次使用最多抽取 | **50 层** |
| 品质 | 每攻击时间命中 +0-2 个目标 |

**「50 层」远超单目标 20 层上限** → 说明是为**多目标**设计：4 目标 × 20 层 = 80，取 50 上限。

### 5.6 Maligaro's Perfection（配套物品）`[已核实·4K 原图校对]`

- 赋予技能：**1 级 Maligaro's Extraction**
- 隐性词缀：**命中时额外抽取 1 层穿刺**

---

## 六、Neurotoxin：混沌控制机制 `[已核实·4K 原图校对]`

### 6.1 规则

> 特定效果允许**混沌伤害的命中**施加 Neurotoxin。Neurotoxin 累积到 **100%** 时，**定身目标 5 秒**（无法移动或行动；已按官方 4K 原图校对，修正早期转录的 `3 秒`）。
> 对玩家：移动速度降低 **70%**，且 **3 秒**无法行动。
> 无论哪种情况，目标在持续期间额外承受 **20% 提高的混沌伤害**。
> 基础幅度：**每对目标造成其异常状态阈值 5% 的混沌伤害 = 1% Neurotoxin**。
> 多次命中可叠加，但 **8 秒**未获得则全部清空。
> 若在**已定身**状态下累积到 100%，则维持 100% 直到在非定身状态下再次获得。
> 效果结束后目标 **12 秒**内免疫 Neurotoxin（已按官方 4K 原图校对，修正早期转录的 `10 秒`）。

### 6.2 触发门槛计算 `[推算]`

| 目标异常阈值 | 需要累计的混沌伤害 |
|---|---|
| 5,000 | 25,000 |
| 10,000 | **50,000** |
| 20,000 | **100,000** |
| 40,000 | 200,000 |

**换算成命中次数**（异常阈值 10,000）：

| 单次混沌命中 | 需要命中次数 |
|---|---|
| 1,000 | 50 次 |
| 2,500 | 20 次 |
| 5,000 | **10 次** |

**结论**：这是一个**高门槛、高回报**的机制。要稳定触发，需要：
1. 高混沌命中伤害（不是 DoT，是**命中**）
2. 高频混沌命中（抽取 Spectral Impale 的混沌范围爆是主要供给；Dart Traps 本身为物理命中+中毒，不直接供给 Neurotoxin）
3. 或者降低目标异常阈值的手段

### 6.3 收益评估

**对 Boss**：**5 秒**完全定身 + 20% 提高混沌承伤 + **12 秒**免疫后有 CD → **可重复的控制窗口**。5 秒定身对 Boss 意味着 5 秒无干扰输出，在 PoE2 里相当珍贵。

**对玩家**：这是设计给怪物用的对称机制，说明后期会有怪物施加 Neurotoxin。

### 6.4 供给端 `[OCR]`

**Spectral Impale 的爆炸**：
> 抽取幽魂穿刺时造成的**混沌范围伤害会施加 Neurotoxin**

**Maligaro's Perfection 的配套**（Target: Maligaro's Workshop）：
> - 施加的穿刺变为幽魂穿刺
> - 抽取穿刺时的混沌范围伤害会施加 Neurotoxin

**这两条是渗透者独有的 Neurotoxin 供给链**。别人即使有混沌伤害也不一定能施加 Neurotoxin。

---

## 七、Target: Cadigan's Forge —— 符文护罩（Runic Ward）上限引擎 `[已核实·官方说明]`

> 你潜入了卡古兰的锻炉，带回了符文锻造的秘密。

**效果**：
- 装备的**胸甲（Body Armour）每有 5 点 Armour（护甲）和 Evasion（闪避）**，`+1` 最大 **符文护罩（Runic Ward）**
- 装备的**胸甲每有 5 点 Energy Shield（能量护盾）**，`+2` 最大 Runic Ward
- **所选技能**获得 **100% 提高 Runic Ward 消耗效率**，且**无 Reservation（保留）**

**换算计算**：

| 胸甲属性 | 换算公式 | 举例 |
|---|---|---|
| 护甲 + 闪避（合计） | 每 **5** 点 → **+1** Runic Ward | 2000 闪避 + 1000 护甲 = 3000/5 = **+600** |
| 能量护盾 | 每 **5** 点 → **+2** Runic Ward | 1500 ES = 1500/5×2 = **+600** |

> **ES 效率是护甲/闪避的 2 倍。**
> **最优胸甲是 ES + 闪避混合底子**：800 ES + 2000 EV → 800/5×2 + 2000/5 = 320 + 400 = **+720 Runic Ward**

**Runic Ward 机制**（poe2brain 0.5.5 词库原文）：

> "Runic Ward is a last line of protection, **absorbing fatal damage instead of your Life**. If you take damage that would cause your Life to reach 0 while you have Runic Ward, you will **drop to 1 Life** and your Runic Ward will take the remaining damage."

→ **这是「反一击秒杀池」，不是常规护盾。**（注：引文为 0.5.5 词库口径；1.0 塞克玛试炼中 Ward 受击会损失荣誉）
- 只在**你会被打死时**生效（掉到 1 血，剩余伤害由 Runic Ward 承受）
- 对**持续小伤害完全无效**
- 与刺客 `Embrace the Night` 的 Nightguard（5 秒保留缓冲）不同，Runic Ward 是**致命伤害触发**

**Runic Ward 自循环引擎**：

```
Cadigan's Forge（堆 Runic Ward 上限）
    ↓
Conductive Runes（消耗 Runic Ward 造 Hazard → 施加电刑 Electrocution）
    ↓
Electrocution = Immobilised
    ↓
Remnants of Kalguur（1.0：定身时 50% 几率生成 Remnant，原仅击晕）
    ↓
Remnant 可 Overflow Runic Ward
    ↓
回头喂养 Conductive Runes 的消耗
```

> **消耗 → 控制 → 生成 → 补充，形成闭环。**
> 而 `Cadigan's Forge` 让**其中一个技能**获得 100% 提高的 Runic Ward 消耗效率且无保留，可省下所选技能的部分精神/消耗（Remnants 的 Spirit 成本待核，“白送 30 Spirit”口径未证）。

---

## 八、致盲分支（Stolen Sight 与 Perfect Crime）

> ⚠️ **此处修正一个此前的归类错误**：`Leave No Trace` **不属于致盲分支**，
> 它是**独立的第二条分支（火焰范围引爆）**。之前把它放在这里是因为 OCR 时没看清树结构。

### 8.1 Stolen Sight `[已核实·4K 原图校对]`

**效果**：
- 被你 **Blinded（致盲）** 的敌人 **Critical Hit Chance 降低 30%**
- 当 **Presence** 内有被致盲的敌人时，你获得 **Stolen Sight**

> `tree_1_0` 节点原文仅两行（见上方效果）。4K 原图曾转录命中/闪避/暴击三围及“致盲幅度同步作用”说，与 tree_1_0 冲突，按规则**不采用**。

**这是渗透者的抗暴击节点**：
- 致盲在场 → 维持 Stolen Sight 状态；被致盲敌人暴击率 −30%
- 致盲幅度词缀是否作用于该状态待核，不按三围放大规划

### 8.2 与 1.0 致盲改动的耦合 `[已核实]`

| 改动 | 影响 |
|---|---|
| 天赋树**移除致盲来源** | 渗透者从升华拿致盲，相对优势 |
| **Blind I → Surprise Attack**（只对满血敌人致盲） | 致盲更稀缺 |
| **Blind II → Blinding Potency**（致盲效果 **+40%**，原 20%） | 幅度翻倍 → 窃取视觉同步受益 |
| **Blindside 已无法获得** | 少一个来源 |

原基于三围的 Blinding Potency 放大推算随三围一并废止（tree_1_0 无此三围）。

---

## 九、火焰引爆分支：Leave No Trace

### 9.1 效果 `[已核实·官方说明]`

> 非 **Persistent（持续存在）** 的**范围（Area）火焰（Fire）技能**视为 **Detonators（引爆技能）**
> 被 **Detonators** 引爆的技能造成 **20% 更多（more）伤害**

**背景文本**：*"Let them search through the ashes. They'll find no answers there."*
（「让他们在灰烬中翻找吧，那里找不到答案。」）

### 9.2 机制解读

这条把**所有非持续性的范围火焰技能**变成 Detonator。Detonator 在 PoE2 中的作用是**引爆**：

| 可被引爆的对象 | 说明 |
|---|---|
| **毒气云**（Gas Cloud / Poison Cloud） | 被引爆产生火焰爆炸 |
| **可引爆的投射物** | 如 Stormblast Bolts |
| **其他标记为可引爆的地面效果** | 视技能标签而定 |

典型应用：**Fire Trap / Fireball / Explosive Grenade** 等范围火焰技能现在可以直接引爆毒气云，无需额外的点燃源。

> **20% more 伤害**只作用于**被引爆的那个技能**，不是你自己放的火焰技能。

### 9.3 定位评估

> ⚠️ **这条分支与渗透者其余分支联动很弱**。
>
> 渗透者的三大 Target 路径（Maligaro 穿刺 / Labyrinth 陷阱 / Cadigan 符文）**都不涉及毒气云**，
> 所以 `Leave No Trace` 在渗透者手里更像一个**孤立的功能性节点**，
> 除非你专门配毒气云技能（如 Gas Arrow / Poison Trap 的毒云）。

**结论**：8 点预算下，这条分支的优先级**低于**致盲分支（4 点，攻防一体）和盗窃路径（4 点，含 The Grand Heist 终极奖励）。

---

## 十、Scapegoat：伤害转移 `[已核实·poe2db]`

**Scapegoat**（18 级，冷却 3.00 秒，持久/触发/持续）
> 当你陷入困境时，诱饵是甩掉追兵的最佳工具。激活期间，**受到命中会在你附近创造一个暗影**。

| 参数 | 数值 |
|---|---|
| Shade 最大生命 | **1433（Lv18 快照确认；基础常数 25 为低等级值）** |
| 品质 | Shade 最大生命 +0-20% |

**OCR 补充**：`20% of Damage from Hits is taken from your nearest Shade's Life before you`

→ **命中伤害的 20% 由你最近的 Shade 生命承担**

**循环**：被打 → 造 Shade → 下次被打 20% 转给 Shade → Shade 死了再造

冷却 3.0 秒 + Shade 生命 1433（Lv18 快照确认），属于**中频防御层**。与刺客的 `Into The Shadows`（冷却 8 秒，Shade 生命同为 Lv18 口径待核）相比，Scapegoat 冷却更短但只转移 20%。

---

## 十一、其他节点

### 11.1 Expert Planning `[OCR]`
> **30% 提高冷却恢复速度**
> **非瞬发技能 +1 冷却使用次数**

对陷阱流是核心：Dart Traps 基础 **6 次** → 是否 **7 次**取决于触发授予技能是否吃 +1 use（待核）；各陷阱的使用次数也 +1。

### 11.2 Cadigan's Masterwork `[OCR]`
**（18 级，持久）**
> 你被一台「大师级维瑞西姆哨兵」伴随，赋予你**随机符文词缀**。词缀在区域之间随机变化。

| 词缀数量 | 概率 |
|---|---|
| 1 条 | **52%** |
| 2 条 | **35%** |
| 3 条 | **13%** |

**期望值** = 1×0.52 + 2×0.35 + 3×0.13 = **1.61 条符文词缀**（Lv18 口径转引自 4K 预览；poe2brain 明细为 60%/30%/10%，等级缩放待核）

属于「每张图随机强度」的赌博节点。

### 11.3 两个「多选一」的正确归属 `[已核实·官方说明]`

> ⚠️ **此处修正一个此前的误判**：`Cadigan's Forge` 与 `The Grand Heist` 是**两个不同的多选节点**，
> 不是一个节点下的两组选项。我之前把两者混在一起了。

**① Target: Cadigan's Forge 的四选一**（在该路径节点本身）

| 选项 | 类型 | 核心效果 |
|---|---|---|
| Leylines | 主动 | 站上地脉得法术增伤，**持续消耗 Runic Ward** |
| Remnants of Kalguur | Spirit 30 | 击晕/击杀生成 Runic Ward Remnant，**可 Overflow Runic Ward** |
| Conductive Runes | 主动 Hazard | **消耗 Runic Ward** 造可装填 Hazardous Runes，爆炸施加电刑（Electrocution） |
| Fragments Of The Past | 主动 | 消耗 Runic Ward，Verisium 火山 + 触发 Ice Fragments |

**② The Grand Heist 的三选一**（汇聚终极节点，需先走完任意一条盗窃路径）

| 选项 | 类型 | 核心效果 |
|---|---|---|
| Maligaro's Perfection | 物品 | 赋予 Maligaro's Extraction + 隐性：命中时额外提取 1 层穿刺 |
| Izaro's Prototype | Totem | 每 2.5 秒脉冲引爆（30% less 伤害）+ 重装 Hazard，图腾 10 秒 |
| Cadigan's Masterwork | Buff | 随机符文词缀（Lv 1: 60%/30%/10% → 1.50 条；Lv 18: 52%/35%/13% → 1.61 条） |

> **两个多选是独立的**：你可以先选 Cadigan's Forge 的一个技能，再在 The Grand Heist 选一个终极奖励。
> **真正的取舍在 The Grand Heist**：`Izaro's Prototype`（自动循环）与 `Maligaro's Perfection`（穿刺抽取）**只能选一个**。

### 11.4 Nightmare —— 修正一个误判 `[已核实·poe2db]`

**Nightmare 不是渗透者授予技能，而是暗影通用匕首技能**：

```
Nightmare
Attack — AoE, Melee, Strike, Duration, Conditional
Tier: 13 | Level: 13 | Cost: 68 Mana
Requires: Level 52, 51 Dex, 51 Int
Requires: Dagger
```

> 通过创造 Shades 来积累 Glory。Glory 满时，唤起不可名状的力量创造一个**新的 Shade**，然后将你**所有 Shades 转化为无敌的梦魇造物**。这些恶魔暗影自主行动，不再复制你的技能，但可以自由移动与攻击，直到维系它们的能量消散。

- 每创造一个 Shade 获得 **13 Glory**
- 需求 **100 Glory**
- 恶魔 Shade 持续 **20 秒**

**这是刺客的爆发技能**（需要匕首 + Shade 体系），不是渗透者的。我此前的分类有误，此处更正。

---

## 十二、渗透者的整体机制图

```
                ┌─────────────────────────────────┐
                │   陷阱（物品）× 20+ 基底          │
                └───────────┬─────────────────────┘
                            ↓ 投出
                ┌─────────────────────────────────┐
                │  Hazard 状态机（1.0 重做）        │
                │  装填 → 可触发 → 到时 → 重装      │
                └───────────┬─────────────────────┘
                            ↓
        ┌───────────────────┼───────────────────┐
        ↓                   ↓                   ↓
  Izaro's Prototype   敌人踩触发          Detonate 主动引爆
  （每2.5秒脉冲引爆30%less+重装）
        ↓
  ┌─────┴─────┬──────────┬──────────┐
  ↓           ↓          ↓          ↓
Dart Traps  Scrap       Rearm      Neurotoxin
(0.3s/6次)  Collector   (25-35%)   (混沌命中)
  ↓           ↓                       ↓
毒+残废     Ordnance              5秒定身
           绕过冷却              +20%混沌承伤

                ┌─────────────────────────────────┐
                │  Spectral Impale（穿刺转混沌）    │
                │  施穿刺 → 抽取 → 60%混沌爆炸      │
                └───────────┬─────────────────────┘
                            ↓
                  Maligaro's Extraction（抽50层）
                            ↓
                      混沌爆炸 → 施加 Neurotoxin
```

---

## 十三、构筑方向（含 8 点配点）

> **点数预算前提**：单路径全分支需 12 点（全树 18 点），但角色上限 **8 点**。以下方案均已按 8 点核算。
> ⚠️ 拓扑双模型：本节按 data.json「任意 Target 路径汇聚至 Grand Heist」排点；poe2brain `tree_1_0` 则标注 Grand Heist 前置仅 Maligaro's Workshop。两模型互斥，待一试炼分配界面裁决后全库统一。

### 方案 A：致盲 + 陷阱（推荐，8 点）

**配点**：
```
致盲分支：小点 + Stolen Sight + 小点 + Perfect Crime                (4 点)
盗窃路径 B：小点 + The Lord's Labyrinth + 小点 + The Grand Heist     (4 点)
                                            └─ 选 Izaro's Prototype
```

**核心技能**：Izaro's Prototype + Dart Traps + Scrap Collector + Rearm I/II + Multitrap（1.0 新辅助）
（注：本方案未点 `Expert Planning`，所以 Dart Traps 保持 6 次而非 7 次）

**循环**：
```
放 Izaro 图腾（10 秒）
  → 每 2.5 秒脉冲引爆所有危险物（30% less 伤害）
  → Dart Traps 触发（6 次 / 0.30s）
  → Scrap Collector 58% 超越几率产废料 → Ordnance 绕 CD
  → Rearm 25-35% 超越几率额外重装
  → 4 次脉冲内持续输出（堆 CDR 可提至 5 次+）
```

**关键**：把**冷却恢复速度**堆高（Izaro 脉冲频率也吃这个词缀）

**优势**：全自动，操作量低，毒+残废覆盖稳定
**风险**：极度依赖图腾在场（10 秒 / 1 个上限）；图腾被打掉即断档

### 方案 B：穿刺转化爆发（8 点）

**配点**：
```
盗窃路径 A：小点 + Maligaro's Workshop + 小点 + The Grand Heist      (4 点)
                                            └─ 选 Maligaro's Perfection
致盲分支：小点 + Stolen Sight + 小点 + Perfect Crime                (4 点)
```
> 注：`Maligaro's Extraction` 来自 **The Grand Heist 选 Maligaro's Perfection**，
> 而 `Maligaro's Workshop` 只提供 Spectral Impale。两者是**不同节点**，都需要。

**核心**：Shrapnel Trap（供穿刺）+ Maligaro's Extraction（抽穿刺）+ Spectral Impale + Neurotoxin

**循环**：
```
1. Shrapnel Trap 投出（0 魔力，3s CD / 4 次，一次 3 层穿刺）
   → 每个目标最多 20 层（约 7 次命中）
2. Maligaro's Extraction 引导抽取（6 米，最多 4 目标 × 50 层）
3. 抽取瞬间：
   - 混沌伤害附加（替代物理）
   - 60% 储存伤害的混沌爆炸（1.5m）
   - 混沌爆炸施加 Neurotoxin
4. Neurotoxin 累积 100% → **5 秒**定身 + 20% 混沌承伤
5. 定身期间继续输出（+20% 混沌承伤）
```

**优势**：穿刺从「叠层加伤」变成「存伤害炸混沌」，绕开 60→20 层削弱；Neurotoxin 提供 **5 秒**控制窗口
**风险**：需要分离「施穿刺」与「抽穿刺」；Neurotoxin 需累计 500% 异常阈值的混沌伤害

### 方案 C：致盲闪避坦克（8 点）

**配点**：
```
致盲分支：小点 + Stolen Sight + 小点 + Perfect Crime                (4 点)
盗窃路径 C：小点 + Cadigan's Forge + 小点 + The Grand Heist          (4 点)
                                          └─ 选 Cadigan's Masterwork
                                     或 选 Izaro's Prototype
```

**核心**：Stolen Sight + Blinding Potency + Scapegoat

- 致盲在场 → Stolen Sight 状态 + 敌方暴击 −30%（tree_1_0 两行，三围不采用）
- Blinding Potency 的 +40% 致盲效果只放大致盲本身，不按三围规划
- 致盲敌人暴击率 -30% → 抗暴击
- Scapegoat 20% 伤害转移 + Shade（Lv18 快照 1433 生命）

**优势**：抗暴击向，致盲覆盖即生效
**风险**：需维持致盲覆盖；天赋树删光致盲来源

### 方案 D：Runic Ward 护壁（8 点）

**配点**：
```
盗窃路径 C：小点 + Cadigan's Forge + 小点 + The Grand Heist          (4 点)
                              └─ 选 Remnants of Kalguur
                                                    └─ 选 Izaro's Prototype
周密计划：小点 + Expert Planning                                    (2 点)
火焰引爆：小点 + Leave No Trace                                     (2 点)
```

**核心**：符文护罩（Runic Ward）自循环（Conductive Runes 消耗 → 电刑 Electrocution → Remnants 生成 → Overflow 补充）
配合 `Cadigan's Forge` 让 Remnants of Kalguur **免 30 Spirit**

> **注**：此方案放弃致盲分支，生存靠 Runic Ward 的**反一击秒杀**。

**优势**：高 Runic Ward 反秒杀池（ES+闪避混合胸甲 +720 以上）+ 危险物定身自循环，不依赖图腾在场
**风险**：放弃致盲分支（失去 Stolen Sight 状态与减暴击）且点数极紧，Runic Ward 对持续伤害无效

---

## 十四、渗透者的强弱总结

| 维度 | 评级 | 依据 |
|---|---|---|
| **清图** | **A** | Izaro 自动循环 + Dart Traps 高频毒/残废 |
| **单体爆发** | **A-** | 50 层穿刺抽取 + 60% 混沌爆炸 |
| **持续单体** | **B+** | 依赖图腾续接，Neurotoxin 12 秒免疫有断档 |
| **Boss 战** | **A-** | Neurotoxin 5 秒定身可重复，穿刺抽取不依赖击杀 |
| **生存** | **B+** | Scapegoat 20% 转移 + Stolen Sight 闪避 + 致盲降暴击 |
| **操作难度** | **极高** | 危险物状态机 + 穿刺/抽取分离 + Neurotoxin 计量 |
| **容错** | **中** | 无 8/10 秒硬衰减，但依赖图腾与技能循环 |

### 与刺客的本质区别

| 对比项 | 刺客 | 渗透者 |
|---|---|---|
| **升华树分支数** | **6 条**（剧毒/收割/灵魂契约/鲜血/印记黑暗/潜行） | **4 条**（致盲/火焰引爆/周密计划/三大目标） |
| **全点满消耗** | **17 点**（单线进黑暗 16 点） | **12 点**（单路径全分支；全树 18 点） |
| 强度来源 | **击杀节奏**（Killstreak/Reaper's Touch） | **技能循环**（Hazard 状态机） |
| Boss 战 | 资源枯竭，断崖下跌 | **不依赖击杀，反而更强** |
| 衰减惩罚 | 8 秒 / 10 秒硬衰减 | 无硬衰减 |
| 核心乘区 | Shade 复制 + Dark Fortune（黑暗上限与增伤为 4K 原图口径，待复核） | 穿刺转化 + Neurotoxin 控制 |
| 复杂度来源 | 6 套资源 + Shade 投放 | 状态机 + 穿刺分离 + 混沌计量 |
| 完成度 | 相对完整 | 相对完整（官方说明已含全部节点数值） |

---

## 十五、信息状态

### 已解决（官方说明已确认）

| 项目 | 结论 |
|---|---|
| ✅ 树形结构 | **4 条分支**，底部三条盗窃路径并行汇聚至 The Grand Heist |
| ✅ The Grand Heist 分组 | **三选一**：Maligaro's Perfection / Izaro's Prototype / Cadigan's Masterwork |
| ✅ Cadigan's Forge 分组 | **四选一**：Leylines / Remnants of Kalguur / Conductive Runes / Fragments Of The Past |
| ✅ Izaro's Prototype 与 Maligaro's Perfection 关系 | **在同一多选组**，只能选一个（构筑分水岭已确认） |
| ✅ 各节点数值 | 官方说明已含完整数值 |
| ✅ Leave No Trace 归属 | **独立的火焰引爆分支**，不属于致盲分支 |
| ✅ Nightmare 归属 | 暗影通用匕首技能，非渗透者授予 |

### 仍待游戏内确认

1. ~~**陷阱占哪个装备槽**~~ → ✅ **已确认：双手武器（TrapTool），3 前 3 后词缀**。仅「能否腐化/亵渎」待确认
2. ~~**各小点的具体数值**~~ → ✅ **已由 1.0.0 JSON 全量补全**（10 个小点详见第一节与升华参考文档）
3. ~~**升华点是否每节点 1 点**~~ → ✅ **已确认**：单节点多选（`The Grand Heist` / `Cadigan's Forge`）严格为 1 点，单路径全分支 12 点、全树 18 点
4. **Neurotoxin 的供给来源是否仅限渗透者**（说明写「特定效果」，未列全）
5. **Spectral Impale 的混沌爆炸是否吃混沌增伤/减抗**（描述说「无法缩放」，通常指不吃暴击/命中加成，但减抗可能仍生效）
6. **"TBD" 技能位** —— 早期 OCR 曾读到过，但官方说明中未出现，可能已定稿移除
