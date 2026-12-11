# 《流放之路 2》1.0 · 渗透者（Infiltrator）升华天赋树

> *"Wraeclast holds many secrets, begging to be stolen."*
> *「瑞克拉斯特藏着无数秘密，等着被偷走。」*

> **数据来源**：官方 1.0.0 preview 天赋树导出（`poe2-skilltree-1.0/data.json`，commit `73854d1`）+ 官方 1.0 升华树 4K 原图
> **交叉验证**：poe2brain 0.5.5 机制库 + 1.0.0 官方 Patch Notes 原文（已核验全部 8 大点 + 10 小点拓扑与数值，并修正 `Izaro's Prototype` 与 `Dart Traps` 正式版数值）

---

## 一、升华树结构总览

从**右侧起始节点（Root）**出发，渗透者升华树分为 **4 条主要分支**，其中**底部三条并行目标路径最终共同汇聚**至终极节点 `The Grand Heist`。

```text
[升华起始点 (Root, 45406)]
 │
 ├── (小点: +15% 致盲效果) ──▶ [Stolen Sight] ──▶ (小点: 分身 +20% 生命) ──▶ [Perfect Crime]   致盲/替罪羊分支 (4 点)
 │
 ├── (小点: 引爆范围 +10%) ──▶ [Leave No Trace]                                                火焰范围引爆分支 (2 点)
 │
 ├── (小点: +8% 冷却回复) ──▶ [Expert Planning]                                                冷却回复与充能分支 (2 点)
 │
 └── [盗窃目标汇聚分支]
      ├── (小点: +15% 穿刺幅度) ──▶ [Target: Maligaro's Workshop]  ──▶ (小点: +15% 穿刺幅度) ──┐
      ├── (小点: +20% 危险物伤) ──▶ [Target: The Lord's Labyrinth] ──▶ (小点: +20% 危险物伤) ──┼──▶ [The Grand Heist]
      └── (小点: +5% 最大护罩)  ──▶ [Target: Cadigan's Forge]      ──▶ (小点: +5% 最大护罩)  ──┘     （三选一）
```

> **结构要点（官方 1.0 JSON 全量核实）**：
> - 四条分支**各自都有小点前置**，包括 `Expert Planning`（前置小点额外提供 **+8% CDR**，与大点合计 **38% CDR**）。
> - 底部三条 Target 路径是**并行**关系，各自由「小点 → Target → 小点」组成，**汇聚**到 `The Grand Heist`（全树共 8 大点 + 10 小点 = **18 点**）。
> - `The Grand Heist` 是**三选一**单点多选（`isMultipleChoiceVariant: true`），不是三个都拿。
> - ⚠️ 拓扑双模型：本文按 data.json「三路径汇聚」描述；poe2brain `tree_1_0` 另标注 Grand Heist 前置仅 Maligaro's Workshop（`min_points: 4`）。两模型冲突，待试炼分配界面裁决；凡本文标「原图口径/待复核」处同理以游戏内为准。

### 升华前置小点全表（10 个小点 · 官方 1.0 JSON 实测）

| 节点 ID | 名称 | 数值 | 所在连线 |
|---|---|---|---|
| `1894` | Blind Effect | **15% 提高致盲效果** | Start → `Stolen Sight` |
| `60377` | Shade Life | **Shade 暗影分身 +20% 最大生命** | `Stolen Sight` → `Perfect Crime` |
| `30803` | Detonator Area | **引爆（Detonator）技能 +10% 效果范围** | Start → `Leave No Trace` |
| `36668` | Cooldown Recovery Rate | **+8% 冷却回复速度**（与大点合计 **38% CDR**） | Start → `Expert Planning` |
| `4991` / `37563` | Impale Effect（前后各 1 个） | **各 +15% 穿刺幅度**（单线合计 +30%） | Start → `Maligaro's Workshop` → `The Grand Heist` |
| `56451` / `43555` | Hazard Damage（前后各 1 个） | **各 +20% 危险物伤害**（单线合计 +40%） | Start → `The Lord's Labyrinth` → `The Grand Heist` |
| `13317` / `49902` | Runic Ward（前后各 1 个） | **各 +5% 最大符文护罩**（单线合计 +10%） | Start → `Cadigan's Forge` → `The Grand Heist` |

### 升华点预算

| 分支 | 节点构成 | 点满消耗 |
|---|---|---|
| 致盲/替罪羊 | 小点 + Stolen Sight + 小点 + Perfect Crime | **4 点** |
| 火焰引爆 | 小点 + Leave No Trace | **2 点** |
| 周密计划 | 小点 + Expert Planning | **2 点** |
| 盗窃目标（**单条路径**） | 小点 + Target + 小点 + The Grand Heist | **4 点** |
| 盗窃目标（两条路径） | 3 + 3 + The Grand Heist | **7 点** |
| 盗窃目标（三条路径） | 3 × 3 + The Grand Heist | **10 点** |

**角色升华点上限为 8 点**（四次试炼各给 2 点，按节点逐个计点分配，见上表）。

> **8 点预算下的现实选择**：
> - **致盲分支（4）+ 单条盗窃路径（4）= 8 点** —— 最常见的完整配置
> - **火焰引爆（2）+ 周密计划（2）+ 单条盗窃路径（4）= 8 点** —— 刚好用满
> - **两条盗窃路径 = 7 点** —— 想同时拿两个 Target 就必须放弃整条致盲分支

---

## 二、分支一：致盲与替罪羊分支

### Stolen Sight（窃取视觉）

**效果**：
- 被你 **Blinded（致盲）** 的敌人 **Critical Hit Chance（暴击率）降低 30%**
- 当你 **Presence（存在范围）** 内有被 Blinded 的敌人时，你获得 **Stolen Sight**

**背景文本**：*"They cannot catch what they cannot see."*（「他们抓不住看不见的东西。」）

> **机制说明：Stolen Sight**
>
> `tree_1_0` 节点原文仅两行（见上方效果）。4K 原图曾转录命中/闪避/暴击三围及“致盲幅度同步作用”说，与 tree_1_0 冲突，按规则**不采用**。

**实战解读**：
- **防御向**：致盲敌人暴击率 -30%，是强力的抗暴击手段
- **状态向**：场内有被致盲敌人时维持 Stolen Sight 状态本身（tree_1_0 未载三围增益）
- 致盲幅度词缀是否作用于该状态待核，不按三围双赢规划

---

### └── 后续节点：Perfect Crime（完美犯罪）

**效果**：
- 赋予技能：**Scapegoat（替罪羊）**
- 来自 **Hits（击中）** 的 **20% 伤害**会优先从你**最近的 Shade（暗影）**的生命中扣除

**背景文本**：*"When the blame falls, leave them chasing shadows."*（「当罪责降下，让他们去追影子吧。」）

> **赋予技能：Scapegoat**
>
> | 项目 | 内容 |
> |---|---|
> | 类型 | **Buff** |
> | 标签 | Persistent, Trigger, Duration |
> | 基础属性（Lv 18） | 冷却 **3.00s** / 需求等级 **78** |
>
> **技能描述**：当你陷入棘手境地时，诱饵是甩开追兵的完美工具。激活期间，被 **Hit** 时会 **Trigger（触发）** 在你附近创造一个 **Shade（暗影）**。
>
> | 项目 | 数值 |
> |---|---|
> | Shades 最大生命 | **1433（Lv18 快照确认；基础常数 25 为低等级值）** |
>
> **品质额外效果**：Shades 拥有 `0(0-20)%` 提高最大生命

**防御循环**：
```
被打 → 创造 Shade → 下次被打时 20% 伤害转给 Shade
     → Shade 承伤（生命 Lv18 快照 1433）→ 冷却后（3.0 秒）再造
```

> **重要**：`Perfect Crime` 的 20% 转移**依赖 Shade 存在**。而 `Scapegoat` 只在**被击中时**创造 Shade——所以第一次受击时没有 Shade 可转移，从第二次开始才生效。

---

## 三、分支二：火焰范围引爆分支

### Leave No Trace（不留痕迹）

**效果**：
- 非 **Persistent（持续存在）** 的**范围（Area）火焰（Fire）技能**视为 **Detonators（引爆技能）**
- 被 **Detonators** 引爆的技能造成 **20% 更多（more）伤害**

**背景文本**：*"Let them search through the ashes. They'll find no answers there."*（「让他们在灰烬中翻找吧，那里找不到答案。」）

> **机制解读**
>
> 这条把**所有非持续性的范围火焰技能**变成 Detonator。Detonator 在 PoE2 中的作用是**引爆**：
> - **毒气云**（Gas Cloud / Poison Cloud）——被引爆产生火焰爆炸
> - **可引爆的投射物**（如 Stormblast Bolts）
> - **其他标记为可引爆的地面效果**
>
> 典型应用：**Fire Trap / Fireball / Explosive Grenade** 等范围火焰技能现在可以直接引爆毒气云，无需额外的点燃源。
>
> **20% more 伤害**只作用于**被引爆的那个技能**，不是你自己放的火焰技能。

> ⚠️ **注意**：这条分支**不与其他分支联动**，是独立的功能性节点。它最适合**毒气云 + 火焰引爆**的构筑，而渗透者的三大 Target 路径都不涉及毒气云——所以这条分支的定位比较孤立。

---

## 四、分支三：周密计划分支

### Expert Planning（周密计划）

> **定位**：分支三，前置 **1 个小点**。

**效果**：
- **30% 提高 Cooldown Recovery Rate（冷却回复速度）**
- **非瞬发（Non-Instant）技能**获得 **+1 冷却使用次数（Cooldown Use）**

**背景文本**：*"A good thief improvises. A great thief never has to."*（「好的盗贼临场发挥，伟大的盗贼从不需如此。」）

> **这是渗透者最通用的节点**，需要 **2 点**（前置小点 **+8% CDR** + 大点 **+30% CDR & +1 充能**，合计 **+38% CDR**）。
>
> 服务对象：
> - **Dart Traps**：基础 **6 次使用**（1.0 JSON 实测）→ Expert Planning 后是否 **7 次**（触发授予技能适用性待核）
> - **Scapegoat**：3 秒冷却 → 更快（~2.17s）
> - **Izaro's Prototype**：脉冲频率受冷却恢复影响（基础 2.5s → **~1.81s**）
> - 任何有冷却的非瞬发技能（`震荡陷阱` 3→4 充能、`冰霜陷阱` 2→3 充能）
>
> **性价比**：2 点换 **+38% CDR** + 全非瞬发技能 +1 充能。
> 加成本身很强，但**前置小点让它的优先级下降**——如果预算是 8 点且只能选一条分支走满，
> 通常优先「致盲分支（4）+ 单条盗窃路径（4）」而不是拆出来点这个。

---

## 五、分支四：三大盗窃目标（汇聚分支）

三条路径**并行**，各自独立，最终汇聚到 `The Grand Heist`。

### 路径 A：Target: Maligaro's Workshop（马雷葛萝的工坊）

**效果**：你发现了马雷葛萝的工坊并窃取了**黑毒（Black Venom）**，获得：
- 施加的 **Impales（穿刺）** 变为 **Spectral（幽魂）**
- **提取（Extracting）Impales** 时造成的**混沌范围伤害**会施加 **Neurotoxin（神经毒素）**

**背景文本**：*"Inquisitor Maligaro was among the most innovative thaumaturgists of the Eternal Empire. His black venom was known to cripple with even the smallest of doses."*
（「审判官马雷葛萝是永恒帝国最具创新精神的奇术师之一。他的黑毒即便最微小的剂量也足以致残。」）

> **机制说明：Spectral Impale（幽魂穿刺）**
>
> Spectral Impales 的行为与普通 **Impale** 相同，区别在于：
> - 被提取时附加的是 **Chaos（混沌）** 伤害，而非 **Physical（物理）** 伤害
> - 并引发一次爆炸，对目标及 **1.5 米**内所有其他目标造成等同于**储存伤害 60%** 的**无法缩放的 Chaos 伤害**（原图口径，`tree_1_0` 节点原文未载比例，待复核）

> **机制说明：Neurotoxin（神经毒素）**
>
> | 项目 | 内容 |
> |---|---|
> | 触发条件 | 特定效果允许来自 **Hits** 的 **Chaos** 伤害施加 |
> | 累积方式 | 持续累积直至 **100%** |
> | 达到 100% 效果 | **Immobilise（定身）目标 5 秒**，使其无法移动或行动 |
> | 对玩家 | 移动速度被 **Slow 70%**，且 **3 秒**内无法行动 |
> | 增伤 | 目标在持续期间承受的 **Chaos 伤害提高 20%** |
> | 基础幅度 | 每造成等同于目标 **5% Ailment Threshold（异常状态阈值）** 的 Chaos 伤害，累积 **1%** |
> | 叠加规则 | 多次 Hits 可叠加；**8 秒**内未获得任何 Neurotoxin 则**全部清零** |
> | 特殊规则 | 若在已 Immobilised 状态下累积到 100%，将维持 100%，直到解除后再次获得时触发 |
> | 免疫 | 效果结束后目标 **12 秒**内免疫 Neurotoxin |

**Neurotoxin 触发门槛计算**：

| 目标异常阈值 | 需要累计的 Chaos 伤害 |
|---|---|
| 5,000 | 25,000 |
| 10,000 | **50,000** |
| 20,000 | **100,000** |

> **高门槛、高回报**：5 秒完全定身 + 20% Chaos 增伤。对 Boss 是**可重复的控制窗口**（12 秒免疫后有 CD）。

---

### 路径 B：Target: The Lord's Labyrinth（领主的迷宫）

**效果**：
- 赋予技能：**Dart Traps（飞镖陷阱）**
- 你秘密潜入了帝王迷宫，将其防御机关据为己有：
  - 当你的任一 **Hazards（危险物）** 引爆时，**Trigger（触发）** Dart Traps

**背景文本**：*"Izaro's imperial heart sought to build the ultimate trial. His trap-laden garden must hold many forgotten tools of great challenge."*
（「伊泽洛的帝王之心渴望建造终极试炼。他那布满陷阱的花园里，必定藏着许多被遗忘的强力工具。」）

> **赋予技能：Dart Traps（1.0 官方 JSON 实测更新）**
>
> | 项目 | 内容 |
> |---|---|
> | 类型 | **Attack** |
> | 标签 | Trigger, Projectile（preview JSON 称已移除 `Hazard`；poe2brain 快照仍带 hazard，待核） |
> | 基础属性 | 冷却 **0.30s（6 次使用）**（原预览 0.40s / 5 次）；攻击伤害 **40%（Lv 1）→ 120%（Lv 18）** |
>
> **技能描述**：当你的 **Hazards** 被激活时 **Trigger（触发）** 此技能，以**十字形态**发射带有致残与中毒效果的飞镖。
>
> | 项目 | 数值 |
> |---|---|
> | 命中效果 | **施加 Poison（中毒）** |
> | 命中效果 | **Maim（致残）** |
> | 投射物 | **呈环形发射 4 个 Projectiles** |
>
> **品质额外效果**：`0(0-20)%` 提高 **Maim 效果**

**为什么这是渗透者的核心输出节点**：
- **0.30 秒冷却 + 基础 6 次使用**（点 `Expert Planning` 后是否 **7 次**待核）= 1.8 秒内可打 6 轮，触发频次与充能上限均较早期预览加强
- 由 Hazard 引爆触发 → 与 `Izaro's Prototype` 的周期脉冲联动
- 4 投射物 × 6 次 = **24 发飞镖 / 1.8 秒**，每发都中毒 + 致残
- 配合 1.0 中毒持续 **4 秒** → 毒层可持续叠满

---

### 路径 C：Target: Cadigan's Forge（卡迪根的锻炉）

**效果**：你潜入了卡古兰的锻炉，带回了符文锻造的秘密：
- 装备的**胸甲（Body Armour）每有 5 点 Armour（护甲）和 Evasion（闪避）**，`+1` 最大 **符文护罩（Runic Ward）**
- 装备的**胸甲每有 5 点 Energy Shield（能量护盾）**，`+2` 最大 Runic Ward
- **所选技能**获得 **100% 提高 Runic Ward 消耗效率**，且**无 Reservation（保留）**

**四选一配置技能**（Select one option to allocate）：
1. **Leylines（地脉）**
2. **Remnants of Kalguur（卡古兰残片）**
3. **Conductive Runes（导电符文）**
4. **Fragments Of The Past（往昔碎片）**

**背景文本**：*"The King of Kalguur's personal forge is tended by untold hammers. Legends of what they've wrought somehow have carried across the sea."*
（「卡古兰之王的私人锻炉由无数铁锤照料。关于它们锻造之物的传说，不知怎的漂洋过海流传了下来。」）

> **机制说明：Runic Ward（符文结界）**
>
> PoE2 0.5.5 词库原文：
> > "Runic Ward is a last line of protection, **absorbing fatal damage instead of your Life**. If you take damage that would cause your Life to reach 0 while you have Runic Ward, you will **drop to 1 Life** and your Runic Ward will take the remaining damage."
>
> **这是「反一击秒杀池」，不是常规护盾。**（注：引文为 0.5.5 词库口径；1.0 塞克玛试炼中 Ward 受击会损失荣誉）
> - 只在**你会被打死时**生效（掉到 1 血，剩余伤害由 Runic Ward 承受）
> - 对**持续小伤害完全无效**
> - 与刺客 `Embrace the Night` 的 Nightguard（5 秒保留缓冲）不同，Runic Ward 是**致命伤害触发**

**Cadigan's Forge 的堆法计算**：

| 胸甲属性 | 换算公式 | 举例 |
|---|---|---|
| 护甲 + 闪避（合计） | 每 **5** 点 → **+1** Runic Ward | 2000 闪避 + 1000 护甲 = 3000/5 = **+600** |
| 能量护盾 | 每 **5** 点 → **+2** Runic Ward | 1500 ES = 1500/5×2 = **+600** |

> **ES 效率是护甲/闪避的 2 倍。**
> **最优胸甲是 ES + 闪避混合底子**：800 ES + 2000 EV → 800/5×2 + 2000/5 = 320 + 400 = **+720 Runic Ward**

**四个可选技能的机制**：

| 技能 | 类型 | 核心效果 |
|---|---|---|
| **Leylines** | 主动 | 站上地脉得法术增伤，但**持续消耗 Runic Ward** |
| **Remnants of Kalguur** | Spirit 30 | 你**击晕或击杀**的敌人有几率生成 Runic Ward Remnant，**这些 Remnant 可以 Overflow 你的 Runic Ward** |
| **Conductive Runes** | 主动 Hazard | **消耗 Runic Ward** 在前方锥形区域制造可装填的 Hazardous Runes，敌人踩上爆炸，造成**不基于武器伤害**的攻击伤害并施加 **Electrocution buildup** |
| **Fragments Of The Past** | 主动 | 消耗 Runic Ward，Verisium 火山 + 触发 Ice Fragments |

> **1.0 对 Remnants of Kalguur 的改动**（PN 原文）：
> > "Remnants of Kalguur: Now has **50% chance to spawn a Remnant on Immobilising an Enemy** (previously only when you Stunned an Enemy)."
>
> → 触发条件从「击晕」扩展到「**定身**」（Frozen / Pinned / Heavy Stunned / Electrocuted 均算 Immobilised），触发面大幅扩大。

**Runic Ward 自循环引擎**：

```
Cadigan's Forge（堆 Runic Ward 上限）
    ↓
Conductive Runes（消耗 Runic Ward 造 Hazard → 施加 Electrocution）
    ↓
Electrocution = Immobilised
    ↓
Remnants of Kalguur（定身时 50% 几率生成 Remnant）
    ↓
Remnant 可 Overflow Runic Ward
    ↓
回头喂养 Conductive Runes 的消耗
```

> **这是本树最漂亮的一处设计**：消耗 → 控制 → 生成 → 补充，形成闭环。
> 而 `Cadigan's Forge` 让**其中一个技能**获得 100% 提高的 Runic Ward 消耗效率且**无保留**，可省下所选技能的部分精神/消耗（Remnants 的 Spirit 成本待核）。

---

### └── 汇聚终极节点：The Grand Heist（终极劫案）

**三选一配置奖励**（Select one option to allocate）：
1. 赋予物品：**Maligaro's Perfection**
2. 赋予技能：**Izaro's Prototype**
3. 赋予技能：**Cadigan's Masterwork**

**背景文本**：*"Put your life on the line for the ultimate prize."*（「为终极奖赏押上你的性命。」）

---

#### 选项 1：物品 Maligaro's Perfection（马雷葛萝的完美之作）

**基底词缀（Implicit）**：
- 赋予技能：**1 级 Maligaro's Extraction**
- **击中（Hit）时额外提取（Extract）1 层 Impale**

**背景文本**：*"An arm grotesque, flesh filled with agony, yet the power it wields is worth the price."*
（「一条畸形的手臂，血肉中满是痛苦，但它所掌握的力量值这个代价。」）

> **物品赋予技能：Maligaro's Extraction**
>
> | 项目 | 内容 |
> |---|---|
> | 类型 | **Attack** |
> | 标签 | Projectile, AoE, Physical, Channelling |
> | 基础属性（Lv 1） | 消耗每秒 **4.7 魔力** / 攻击速度为基础的 **130%** / 攻击伤害 **10%** / 需求任意 **Martial Weapon（武术武器）** |
>
> **技能描述**：引导马雷葛萝的力量，伸出你的手臂并从前方目标体内扯出 **Impales**，将碎片拉入掌中。释放技能时发射这些碎片。
>
> | 项目 | 数值 |
> |---|---|
> | 每次攻击时间最多击中 | **4 个目标** |
> | 无目标时 | 改为从 **Corpses（尸体）** 中移除 Impales |
> | **无法施加 Impale** | ✅ |
> | 影响攻击速度的词缀 | 同样影响此技能的**消耗** |
> | 提取半径 | **6 米** |
> | 每次使用最多提取 | **50 层 Impales** |
>
> **品质额外效果**：每次攻击时间最多击中 `+0(0-2)` 个目标

> **「50 层」远超单目标上限**：1.0 把穿刺上限从 60 砍到 **20 层**，所以 50 层是为**多目标**设计的（4 目标 × 20 层 = 80，取 50 上限）。

---

#### 选项 2：技能 Izaro's Prototype（伊泽洛原型 · 1.0 JSON 重大数值勘误）

| 项目 | 内容 |
|---|---|
| 类型 | **Totem** |
| 标签 | AoE, Duration, Nova |
| 基础属性 | 消耗 **13 魔力（Lv 1）→ 78 魔力（Lv 18，需求 78 级）** |

**技能描述**：升起伊泽洛原型 **Totem（图腾）**，将你的 **Hazards** 保持在**静止状态**，防止其被敌人 **Triggered（触发）**。图腾会周期性释放**脉冲（Pulse）**，引爆并 **Rearming（重新武装）** 这些 Hazards。

| 项目 | 数值（1.0 官方 JSON 实测） |
|---|---|
| Totem 持续时间 | **10 秒** |
| 上限 | **1 个** |
| Totem 元素抗性 | **+55% 所有 Elemental Resistances**（preview JSON 口径，工具明细未列，待核） |
| Totem 混沌抗性 | **+25% Chaos Resistance**（同上待核） |
| 脉冲半径 | **4 米** |
| 脉冲频率 | **每 2.5 秒一次**（原预览 2 秒；吃 `Expert Planning` 38% CDR → **~1.81 秒**） |
| 冷却恢复词缀 | **同样适用于脉冲频率** |
| **引爆伤害惩罚（新增）** | **被脉冲引爆的 Hazards 造成 30% less 伤害**（`Detonated Hazards deal 30% less Damage`） |

**品质额外效果**：`+0(0-2)` 秒 Totem 持续时间

> **重大数值勘误（2026-12-10）**：1.0 官方 JSON 相比早期 4K 预览图，将脉冲间隔从 `2.0s` 调整为 **`2.5s`**，并新增 **`Detonated Hazards deal 30% less Damage`**。它依然是「接管 Hazard 状态机」与持续喂给 `Dart Traps` 触发的唯一升华手段，但在计算**单次脉冲陷阱伤害**时必须按 **0.7× 系数**扣减（不影响 `Dart Traps` 本体伤害；主动 `Detonate` 是否受该惩罚影响取决于减伤作用域，待核）。
>
> 1.0 对 Hazard 的重做（PN 原文）：
> - Hazards **只有在已装填（armed）时才能被触发**
> - Hazard **持续时间只在已装填时倒数**
> - 到时触发的 Hazard **不再忽略装填时间**
> - 到时触发的 Hazard **重新装填不再重置持续时间**
>
> → Izaro's Prototype 直接**绕过全部四条限制**：强制静止、强制周期引爆+重装，把被动的「等敌人踩」变成主动的「自动循环」。

---

#### 选项 3：技能 Cadigan's Masterwork（卡迪根的杰作）

| 项目 | 内容 |
|---|---|
| 类型 | **Buff** |
| 标签 | Persistent |
| 基础属性（Lv 18） | 需求等级 **78** |

**技能描述**：一名**杰作级维里西姆哨卫（Masterwork Verisium Sentry）**将伴随你，赋予你**随机的符文词缀（Runic Modifiers）**。赋予的词缀会在**切换区域时随机变化**。

| 符文词缀数量 | Lv 1 几率（1.0 JSON） | Lv 18 几率（4K 预览） |
|---|---|---|
| 1 条 | **60%** | **52%** |
| 2 条 | **30%** | **35%** |
| 3 条 | **10%** | **13%** |

**期望值**：Lv 1 = **1.50 条** → Lv 18 = **1.61 条**符文词缀（随技能等级缩放）。

> **赌博型节点**：每张图随机强度，无法围绕它做构筑，但理论上限（3 条符文词缀）很高。

---

## 六、配点方案（8 点预算）

### 方案 A：致盲 + 陷阱（推荐，8 点）

```
致盲分支：小点 + Stolen Sight + 小点 + Perfect Crime     (4 点)
盗窃路径 B：小点 + The Lord's Labyrinth + 小点 + The Grand Heist（选 Izaro's Prototype）  (4 点)
```

**收益**：
- **Stolen Sight**：致盲在场时获得状态（tree_1_0 两行，4K 三围不采用）；致盲敌人暴击率 -30%
- **Dart Traps**：0.30s / 6 次，4 投射物，中毒 + 残废
- **Izaro's Prototype**：每 2.5 秒自动引爆+重装 Hazard（引爆伤害 30% less，但持续触发无减伤的 Dart Traps）
- **Scapegoat**：20% 伤害转移给 Shade（前置小点 +20% Shade 生命）

**核心循环**：
```
放 Izaro 图腾（10 秒）
  → 每 2.5 秒脉冲引爆 Hazard（30% less）并强制重装
  → Dart Traps 触发（6 次 / 0.30s）
  → 24 发飞镖 / 1.8 秒，中毒 + 残废
  → 被击时 Scapegoat 造 Shade，转移 20% 伤害
```

**风险**：极度依赖图腾在场；图腾被打掉即断档。

---

### 方案 B：Runic Ward 护壁（8 点）

```
盗窃路径 C：小点 + Cadigan's Forge + 小点 + The Grand Heist（选 Cadigan's Masterwork）  (4 点)
致盲分支：小点 + Stolen Sight + 小点 + Perfect Crime    (4 点)
```

或更稳的版本：

```
盗窃路径 C：小点 + Cadigan's Forge（选 Remnants of Kalguur）+ 小点 + The Grand Heist（选 Izaro's Prototype）  (4 点)
周密计划：小点 + Expert Planning                            (2 点)
火焰引爆：小点 + Leave No Trace                            (2 点)
```
**合计 8 点，刚好用满。**

**收益**：
- **Runic Ward 反一击秒杀池**（ES + 闪避混合胸甲可堆到 +720 以上）
- **自循环引擎**：Conductive Runes 消耗 → Electrocution → Remnants 生成 → Overflow 补充
- Expert Planning 让循环更快

**代价**：Runic Ward **只在致命时生效**，对持续伤害无效。

---

### 方案 C：双盗窃路径（7 点）

```
盗窃路径 A：小点 + Maligaro's Workshop + 小点  (3 点)
盗窃路径 B：小点 + The Lord's Labyrinth + 小点  (3 点)
The Grand Heist                                (1 点)
```

**收益**：同时拿到 **Spectral Impale + Neurotoxin** 与 **Dart Traps**。

**代价**：**完全放弃致盲分支与防御节点**，生存全靠装备。

---

### 方案 D：冷却特化（8 点）

```
周密计划：小点 + Expert Planning                            (2 点)
盗窃路径 B：小点 + The Lord's Labyrinth + 小点 + The Grand Heist（选 Izaro's Prototype）  (4 点)
致盲分支：小点 + Stolen Sight                              (2 点)
```
**合计 8 点，刚好用满。**

**收益**：Dart Traps 是否由 6 次变 **7 次**待核，Izaro 脉冲从 2.5s 提速至 **~1.81s**，合计 **38% CDR**（含小点 +8%）。

---

### 方案对比

| 方案 | 点数 | 清图 | 单体 | Boss | 生存 | 复杂度 |
|---|---|---|---|---|---|---|
| A 致盲+陷阱 | 8 | ★★★★★ | ★★★☆☆ | ★★★☆☆ | ★★★☆☆ | 中 |
| B Runic Ward | 8 | ★★★☆☆ | ★★★☆☆ | ★★★★☆ | ★★★★★ | 高 |
| C 双盗窃路径 | 7 | ★★★★☆ | ★★★★☆ | ★★★☆☆ | ★☆☆☆☆ | 极高 |
| D 冷却特化 | 8 | ★★★★☆ | ★★☆☆☆ | ★★☆☆☆ | ★★☆☆☆ | 低 |

---

## 七、关键机制速查

### Stolen Sight 增益（tree_1_0 节点原文两行；4K 三围不采用）

| 项目 | 数值 |
|---|---|
| 触发条件 | Presence 内有被致盲的敌人 |
| Accuracy/Evasion/Crit 三围 | tree_1_0 未载，不采用（4K 转录弃用） |
| 致盲敌人暴击率 | **-30%** |
| 致盲幅度词缀 | 是否作用于该状态待核 |

### Neurotoxin

| 项目 | 数值 |
|---|---|
| 累积上限 | **100%** |
| 达到 100% | **定身 5 秒**（玩家：减速 70% + 3 秒无法行动） |
| 增伤 | **Chaos 伤害 +20%** |
| 基础幅度 | 每 **5% 异常阈值**的 Chaos 伤害 = **1%** |
| 衰减 | **8 秒**未获得则清零 |
| 免疫 | 效果结束后 **12 秒** |

### Runic Ward

| 项目 | 数值 |
|---|---|
| 机制 | **致命伤害拦截**（掉到 1 血，剩余由 Ward 承受） |
| 对持续伤害 | **无效** |
| Cadigan's Forge 换算 | 护甲+闪避每 **5 点** +1；ES 每 **5 点** +2 |
| ES 效率 | **2 倍于护甲/闪避** |

### Dart Traps

| 项目 | 数值 |
|---|---|
| 冷却 | **0.30s（6 次）**（1.0 JSON 实测，原预览 0.40s / 5 次） |
| 攻击伤害 | **40%（Lv 1）→ 120%（Lv 18）** |
| 投射物 | **4 个，环形** |
| 命中效果 | 中毒 + 残废 |
| 触发条件 | Hazard 被激活 |

### Izaro's Prototype

| 项目 | 数值 |
|---|---|
| 持续时间 | **10 秒** |
| 上限 | **1 个** |
| 脉冲间隔 | **每 2.5 秒**（1.0 JSON 实测，原预览 2 秒；吃 38% CDR → ~1.81s） |
| 脉冲引爆修正 | **Detonated Hazards deal 30% less Damage**（1.0 JSON 新增） |
| 脉冲半径 | **4 米** |
| 抗性 | +55% 元素 / +25% 混沌 |

---

## 八、已知陷阱

### ① Runic Ward 不是护盾

它**只在你会被打死时才生效**（掉到 1 血）。对**持续小伤害完全无效**。别把它当 ES 用。

### ② 致盲在 1.0 变难了

1.0 改动（PN 原文）：

| 改动 | 内容 |
|---|---|
| 天赋树 | **移除致盲几率来源**（"Chance to Blind and chance to Daze have been removed from the Passive Skill Tree"） |
| 珠宝 | **Chance to Blind on Hit 不再出现在珠宝上** |
| **Blind I** | 已更名为 **Surprise Attack**，**只对满血敌人致盲** |
| **Blind II** | 已更名为 **Blinding Potency**，**不再致盲敌人**，改为「致盲效果 +40%」（原 20%） |
| **Blindside** | **已无法获得** |

→ **1.0 里「随手致盲」几乎不存在了。** `Stolen Sight` 需要稳定的致盲来源，否则三项加成全是空谈。

**可能的致盲来源**：
- `Surprise Attack` 辅助（对满血敌人致盲）
- 部分技能自带致盲（如 `Shroud` 的 Shade 附近致盲）
- 部分装备/传奇物品

### ③ Spectral Impale 要求「两套技能」

1.0 有一条硬约束（PN 原文）：
> "Hits that can inflict Impale now can never remove Impale."

→ **能施加穿刺的击中，永远不能提取穿刺。**

所以必须：
1. 技能 A 施加穿刺（且不能提取）
2. 技能 B 提取（`Maligaro's Extraction` 明写**无法施加 Impale** ✅）

> 好消息：`Maligaro's Extraction` 本身就满足「不能施加」的条件，所以设计上是配套的。

### ④ Cadigan's Forge 是「四选一」，不是全都要

只能让**一个**技能获得 100% 提高的 Runic Ward 消耗效率 + 无保留。不能同时免费拿 Leylines 和 Remnants of Kalguur。

### ⑤ 三条盗窃路径 + The Grand Heist 的点数压力

单条路径 = 3 点 + Grand Heist 1 点 = **4 点**。
想拿两条路径 = **7 点**，几乎吃掉全部预算。

### ⑥ 8 点预算 vs 4 条分支

单路径全分支需 **12 点**（全树 18 点），预算只有 8 点。**必须放弃至少一条分支。**

---

## 九、数据来源与置信度

| 数据 | 来源 | 置信度 |
|---|---|---|
| 4 分支放射结构 + 三条并行路径汇聚 | 官方升华树说明 | **高** |
| 各节点效果文本 | 官方升华树说明 | **高** |
| Stolen Sight 三围 | 4K 原图转录与 `tree_1_0` 冲突，按规则不采用 | **不采用** |
| Cadigan's Forge（每 5 点换算） | 官方升华树说明 | **高** |
| Neurotoxin 完整规则 | 官方升华树说明 | **高** |
| Spectral Impale（60% / 1.5 米） | 官方升华树说明 | **高** |
| Dart Traps（0.30s / 6 次 / 4 投射物） | **官方 1.0.0 preview `data.json`** | **极高** |
| Izaro's Prototype（2.5s 脉冲 / 30% less 引爆伤） | **官方 1.0.0 preview `data.json`** | **极高** |
| Cadigan's Masterwork（Lv 1 60/30/10 → Lv 18 52/35/13） | 官方 1.0.0 `data.json` + 4K 图 | **极高** |
| Runic Ward 机制定义 | poe2brain 0.5.5 词库（1.0 塞克玛荣誉规则待核） | **中** |
| Conductive Runes 是 Hazard | poe2brain 0.5.5 实测 | **高** |
| Remnants of Kalguur 1.0 改动 | 1.0 PN 原文 | **高** |
| 穿刺不能同时提取 | 1.0 PN 原文 | **高** |
| 致盲来源被移除 | 1.0 PN 原文 | **高** |
| 各分支全部 10 个前置小点数值与拓扑（全树 18 点） | **官方 1.0.0 preview `data.json`（`73854d1`）** | **极高** |
| Soul Contracts 类系统 | 渗透者树中无此节点 | — |

> **术语说明**：本文件所有游戏术语保留英文原文并附中文译名，以便对照游戏内文本。
