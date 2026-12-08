# 《流放之路 2》1.0 · 刺客（Assassin）升华天赋树

> *"The Silent Brotherhood taught you the fine art of murder. Prospero shall have the souls you owe."*
> *「无声兄弟会教会了你谋杀这门艺术。普罗斯佩罗将收走你欠下的灵魂。」*

---

## 一、升华树结构总览

从**右侧起始节点（Root）**出发，刺客升华树呈**放射状**分为 **6 条主要分支**。

```text
[升华起始点 (Root)]
 │
 ├── (小点) ──▶ [Lethal Venom]                              剧毒分支
 │
 ├── (小点) ──▶ [Reaper's Touch] ──▶ (小点) ──▶ [Soul Collector]    收割/连杀分支
 │
 ├── (小点) ──▶ [Prospero's Blade]                          灵魂契约分支
 │
 ├── (小点) ──▶ [First Blood]                               鲜血追猎分支
 │
 ├── (小点) ──▶ [Marked for Death] ──▶ (小点) ──▶ [Dark Fortune]    印记/黑暗分支
 │
 └── (小点) ──▶ [Veil of Night] / [Elusive Shade]           潜行/偏斜分支
```

> **关于分支六**：`Veil of Night` 与 `Elusive Shade` 位于**同一潜行分支的同一节点位置**，二者**均赋予技能 `Into The Shadows`**。这是**二选一**的关系，不是上下游。

### 升华点预算（关键）

| 分支 | 节点构成 | 点满消耗 |
|---|---|---|
| 剧毒 | 小点 + Lethal Venom | **2 点** |
| 收割/连杀 | 小点 + Reaper's Touch + 小点 + Soul Collector | **4 点** |
| 灵魂契约 | 小点 + Prospero's Blade | **2 点** |
| 鲜血追猎 | 小点 + First Blood | **2 点** |
| 印记/黑暗 | 小点 + Marked for Death + 小点 + Dark Fortune | **4 点** |
| 潜行/偏斜 | 小点 + Veil of Night **或** Elusive Shade | **2 点** |
| **全点满合计** | | **16 点** |

**角色升华点上限为 8 点**（4 组 × 2 点，来自塞克玛试炼 / 混沌试炼）。

> **16 点才能全点满，但只有 8 点可用——只能覆盖约一半。**
> 这意味着刺客的构筑核心矛盾是：**你必须放弃一半的升华树。** 详见第五节配点方案。

---

## 二、分支一：剧毒分支

### Lethal Venom（致命毒素）

**效果**：
- 你施加的 **Poison（中毒）** 造成伤害的速度加快 **30%**
- 无法对已经受到非 **Necrotic Poison（坏死性中毒）** 影响的目标施加非 Necrotic Poison
- 你施加的非 Necrotic Poison 在持续时间结束时，有 **20% 几率**作为 **Necrotic Poison** 重新施加，且具有**无法缩放的 20 秒**持续时间

**背景文本**：*"The viper need only strike once."*（「毒蛇只需一击。」）

> **机制说明：Necrotic Poison（坏死性中毒）**
>
> - Necrotic Poison 的行为与普通 **Poison** 完全相同，但 Necrotic Poison **不计入**目标可同时承受的最大 **Poison** 数量上限。
>   这意味着目标可以同时受到**任意数量**的 Necrotic Poison 影响（且**额外于**普通中毒）。
> - Necrotic Poison **无法被 Spread（扩散）**。
> - 一个目标同一时间只能受到来自**毒气云**的 **1 层** Necrotic Poison 影响。

**与 1.0 全局改动的耦合**：

| 1.0 改动 | 对 Lethal Venom 的意义 |
|---|---|
| 中毒基础持续 **2 秒 → 4 秒** | 毒总伤害翻倍 |
| 新增 **Necrotic Poison** 机制 | 刺客是核心供给方 |
| 天赋树**移除所有中毒来源** | 刺客从升华拿毒，相对优势扩大 |
| **Plague Bearer 施加坏死性中毒** | 可叠二次爆发 |

---

## 三、分支二：收割与连杀分支

### Reaper's Touch（收割者之触）

**效果**：
- 每击杀 **1 点 Power（强度）** 的 **Rare（稀有）** 或 **Unique（传奇）** 敌人，获得 **1 层** Reaper's Touch
- 对 **Unique（传奇）** 敌人造成 **15% 更多（more）伤害**

**背景文本**：*"A worthy mark holds sway over its lessers. Cut through that root, and watch the field wither as one."*
（「值得一杀的印记，能号令其下位者。斩断那条根，看整片原野一同枯萎。」）

> **机制说明：Reaper's Touch**
>
> - 你最多可以拥有 **100 层** Reaper's Touch。
> - 当 **Hitting（击中）** **Normal（普通）** 或 **Magic（魔法）** 目标时，若可行则消耗 **1 层**，使该次 **Hit** 获得 **Culling Strike（终结）** 及**无限的 Culling Strike 阈值**。
> - 如果你 **10 秒**内未获得任何 Reaper's Touch，则**失去所有层数**。

**「无限 Culling Strike 阈值」的含义**：

PoE2 基础终结阈值（poe2brain 实测口径）：

| 怪物稀有度 | 基础阈值 |
|---|---|
| 普通 | 35% |
| 魔法 | 20% |
| 稀有 | 10% |
| 传奇 | 5% |

「无限阈值」= **无视血量百分比，命中即处决**。

> ⚠️ **缺陷**：只从稀有/传奇获取 + 10 秒清空 → **Boss 战永远是 0 层**。这是纯清图资源。

---

### └── 后续节点：Soul Collector（灵魂收集者）

**效果**：
- 每击杀 **1 点 Power（强度）** 的敌人，获得 **1 层 Killstreak（连杀）**

**背景文本**：*"The debt is not what drives you. A hunger for death fuels you now, feeding some dark urge within..."*
（「驱使你的并非债务。如今是嗜杀之欲在喂养你内心某种黑暗的冲动……」）

> **机制说明：Killstreak（连杀）**
>
> Killstreak 会随着你在区域内击杀的怪物增多而让你变强，并在达到里程碑时解锁加成。
> **里程碑奖励在当前区域内永久生效。** 如果你 **8 秒**内未击杀敌人，Killstreak 将**重置为你已达到的最高里程碑**。

#### 里程碑完整列表

| 层数 | 效果 |
|---|---|
| **25** | **15% 更多（More）闪避（Evasion）与能量护盾（Energy Shield）** |
| **60** | 获得 **20 层 Reaper's Touch**（每个区域限一次） |
| **100** | 触发 **Opening Blow（开场重击）** 时回复 **5 点生命** |
| **150** | 你 **Presence（存在范围）** 内的敌人处于 **Haunted（闹鬼/缠身）** 状态 |
| **250** | **8% 提高技能速度（Skill Speed）** |
| **400** | 击杀时 **Intimidate（威吓）** 你 Presence 内的敌人 |
| **600** | 每秒获得 **5% 提高暴击率**，最高 **40%**，在你**暴击时重置** |
| **800** | **50% 提高 Opening Blow 阈值** |
| **1000** | 对 **Unique（传奇）** 敌人获得 **Culling Strike（终结）**，且 **Culling Strike 阈值提高 100%** |

> **关键宽容机制**：`Killstreak 重置为你已达到的最高里程碑`——断档**不是清零**。
> 所以 **1000 层一旦达成过，整个区域内对 Boss 的斩杀永久生效**。

**1000 层的斩杀换算**：传奇基础 **5%** × (1 + 100%) = **10% 生命直接处决**。

**600 层的真实用法**：不是「常驻 +40% 暴击」，而是「停手 8 秒攒满 40% → 打出一发必暴 → 归零重攒」。属于**节奏型资源**。

---

## 四、分支三：灵魂契约分支

### Prospero's Blade（普罗斯佩罗之刃）

**效果**：
- 解锁：**Soul Contracts（灵魂契约）**
- **Unique（传奇）** 首领被击杀时会掉落 **Prospero's Coins（普罗斯佩罗硬币）**
- 你最多可以装备 **2 枚** Prospero's Coins

**背景文本**：*"As I lay at death's door, I reached for the coin. Prospero's deal bound my life to his will, for a price."*
（「当我躺在死亡门前，我伸手抓住了那枚硬币。普罗斯佩罗的交易把我的命绑在了他的意志上，代价不菲。」）

> ⚠️ **公告与结构图均未说明「灵魂契约」的具体机制**。这是 1.0 信息缺口最大的系统之一，推测是与黑暗之神普罗斯佩罗签约换取力量的装备/天赋系统。**需游戏内确认。**

---

## 五、分支四：鲜血追猎分支

### First Blood（首血）

**效果**：
- 赋予技能：**Bloodstalker（鲜血追猎者）**

**背景文本**：*"Prospero makes his choice. Their blood must be spilled. Who am I to deny his wish?"*
（「普罗斯佩罗做出了选择。他们的血必须流。我凭什么拒绝他的愿望？」）

> **赋予技能：Bloodstalker**
>
> | 项目 | 内容 |
> |---|---|
> | 类型 | **Spell** |
> | 标签 | Attack, Trigger, Projectile, AoE, Duration |
> | 基础属性（Lv 18） | 消耗 **80 魔力** / 冷却 **9.00s** / 施法 **0.60s** / 需求等级 **78** |
> | 需求 | 任意 **Martial Weapon（武术武器）** 或 **Unarmed（空手）** |
>
> **技能描述**：锁定你的猎物并逼近猎杀，进入 **Stealth（潜行）** 并创造一个 **Shade（暗影）**。随机选择附近一名敌人作为你的**猎物（Prey）**，附近所有其他敌人进入**死亡之触（Deathtouched）**状态，降低其侦测范围。击杀你的猎物会治疗你，并 **Trigger（触发）** 一把浸血匕首在处于死亡之触状态的敌人之间 **Chain（连锁）**。该技能可以在使用其他技能期间施放以打断它们。
>
> **技能数值**：
>
> | 项目 | 数值 |
> |---|---|
> | Shades 最大生命 | **1433** |
> | Deathtouch 半径 | **10 米** |
> | Stealth 状态下移动速度 | **+10%** |
> | 猎物锁定持续 | **8 秒** |
> | 击杀猎物回复 | **15% 最大生命** |
> | 额外机制 | 若该技能无可用次数且你未处于 Stealth，**击杀敌人重置冷却** |
>
> **品质额外效果**：`0(0-20)%` 提高 **Cooldown Recovery Rate（冷却回复速度）**

---

## 六、分支五：印记与黑暗分支

### Marked for Death（死亡标记）

**效果**：
- 赋予技能：**Assassin's Mark（刺客印记）**

**背景文本**：*"The mark is a brand upon your very soul. Once marked, there is no hope for escape."*
（「这印记是烙在你灵魂上的烙印。一旦被标记，便再无逃脱的希望。」）

> **赋予技能：Assassin's Mark**
>
> | 项目 | 内容 |
> |---|---|
> | 类型 | **Mark** |
> | 标签 | Duration |
> | 基础属性（Lv 18） | 消耗 **59 魔力** / 冷却 **1.00s** / 使用时间 **0.50s** / 需求等级 **78** |
>
> **技能描述**：**Mark（标记）** 一个目标，使其更容易被 **Immobilised（定身/瘫痪）**。**Immobilising** 目标会 **Activate（激活）** 该 Mark，施加强力的 **Critical Weakness（暴击弱点）** 并 **Consume（消耗）** 该 Mark。
>
> **技能数值**：
>
> | 项目 | 数值 |
> |---|---|
> | Marked 目标上限 | **1 个** |
> | 对 Marked 目标的 Hits | **34% 提高 Immobilisation 累积** |
> | 异常状态触发 | Marked 目标处于对应异常状态的 **Primed（预备）** 状态并被 Hit 时，会被 **Frozen（冰冻）**、**Electrocuted（感电瘫痪）**、**Stunned（眩晕）** 或 **Pinned（钉身）** |
> | Activated 时施加 | **10 层 Critical Weakness**，**Magnitude（效果幅度）提高 42%** |
> | Mark 持续时间 | **4 秒** |
>
> **品质额外效果**：对 Marked 目标的 Hits 造成 `+0(0-20)%` 提高 **Immobilisation** 累积

**与 1.0 暴击改动的耦合**：

1.0 把 **Critical Weakness** 改为 **+1% 总暴击率**（不再受暴击率 % 加成缩放），上限 **10 层**，持续 8 秒。

而 Assassin's Mark **一次性给满 10 层**，且幅度 **+42%**：

```
10 层 × 1% × 1.42 ≈ +14.2% 总暴击率
```

> 在「天赋树几乎删光暴击率来源」的 1.0 里，这是**极稀缺的暴击率供给**。

---

### └── 后续节点：Dark Fortune（黑暗命运）

**效果**：
- 每秒回复 **1 点** **Darkness（黑暗）**
- 你创造的 **Darkness Remnants（黑暗残余）** 同时赋予 **5 层** **Shadowcloak（暗影斗篷）**

**背景文本**：*"Prospero, lend me your power, and I will fill your Underworld with souls."*
（「普罗斯佩罗，借我你的力量，我将用灵魂填满你的冥界。」）

> **机制说明：Darkness（黑暗）**
>
> - **Ambushing Attacks（伏击攻击）** 会消耗你**所有**的 Darkness，每消耗 **1 点** Darkness 造成 **2% 更多（more）伤害**。
> - 默认情况下，你拥有 **50 点**最大 Darkness。
> - Darkness 仅在**很长时间未获得任何 Darkness 时**才会衰减。
> - **Darkness 与 Rage（盛怒）互斥**：当你在拥有 Rage 时获得 Darkness，若空间不足容纳两者，你将失去 Rage，反之亦然。

**伏击增伤换算**：

| Darkness 上限 | 满层伏击增伤 |
|---|---|
| **50（默认）** | **+100% more 伤害** |
| 60 | +120% more |
| 40 | +80% more |

> **这是刺客最强的单发爆发倍率**——默认就能拿到 **+100% more**。

> **机制说明：Shadowcloak（暗影斗篷）**
>
> - Shadowcloak 是一种**可叠加且持续时间无限**的 **Buff**。
> - 每层 Shadowcloak 使你承受来自 **Hits** 的**减伤前（Pre-mitigation）物理伤害降低 1 点（-1）**。
> - 你会**失去与所减免伤害量相等的层数**。

**这是「点防御」**：
- 对**高频小额**物理伤害（小怪白字、多段打击）极强
- 对**单次大额**物理伤害（Boss 重击）几乎无用
- 属于**清图续航**而非 Boss 抗性

---

## 七、分支六：潜行与隐入暗影分支

> **注意**：以下两个节点位于**同一分支的同一位置**，是**二选一**关系，二者**均赋予 `Into The Shadows` 技能**。

### 1A. Veil of Night（夜幕）

**效果**：
- 赋予技能：**Into The Shadows（隐入暗影）**
- **Deflected Hits（被偏斜的击中）** 不会打破 **Stealth（潜行）**

**背景文本**：*"I will remain unseen under the veil of night."*（「在夜幕之下，我将始终不被看见。」）

### 1B. Elusive Shade（飘忽暗影）

**效果**：
- 赋予技能：**Into The Shadows（隐入暗影）**
- 处于 **Stealth（潜行）** 状态时 **Deflect（偏斜）所有 Hits**

**背景文本**：*"I am but a shade, ephemeral and fleeting."*（「我不过是一道暗影，转瞬即逝。」）

---

> **赋予技能：Into The Shadows**
>
> | 项目 | 内容 |
> |---|---|
> | 类型 | **Spell** |
> | 标签 | Trigger, AoE, Duration |
> | 基础属性（Lv 18） | 冷却 **8.00s** / 施法 **Instant（瞬发）** / 需求等级 **78** |
>
> **技能描述**：你超自然强化的反射神经让你能够反客为主。此技能在你被 **Hit** 时**自动 Trigger（触发）**，使你进入 **Stealth（潜行）**，创造一个 **Shade（暗影）**，并迟钝周围敌人的感官，降低他们侦测你的能力，如同他们被 **Blinded（致盲）** 一样。
>
> **技能数值**：
>
> | 项目 | 数值 |
> |---|---|
> | 进入 Stealth 后无法被侦测 | **2 秒** |
> | Shades 最大生命 | **1433** |
> | 迟钝半径 | **10 米** |
> | 敌人感官迟钝持续 | **6 秒** |
>
> **品质额外效果**：`0(0-20)%` 提高 **Cooldown Recovery Rate（冷却回复速度）**

### 两个选项的取舍

| 选项 | 单独效果 | 实战价值 |
|---|---|---|
| **Elusive Shade** | 潜行时偏斜**所有** Hits | PoE2 偏斜基础减免 **40%** 命中伤害、上限 **95% 偏斜几率**，且**独立于闪避、对攻击与法术同时生效** |
| **Veil of Night** | **被偏斜的命中不打破潜行** | 维持潜行状态的连续性 |

> **两者合起来才是完整防御链**：
> ```
> 被打 → 自动触发 Into The Shadows → 进入潜行
>      → Elusive Shade：偏斜所有命中（40% 减免）
>      → Veil of Night：偏斜不破潜行
>      → 只要持续被打，就一直潜行 + 全偏斜
> ```
> **但二选一意味着你只能拿到一半。** 单独拿 `Elusive Shade` 的价值更高（直接给 40% 减免），单独拿 `Veil of Night` 则几乎没有防御意义。

---

## 八、配点方案（8 点预算）

由于全点满需 16 点、上限只有 8 点，**必须放弃一半分支**。以下是几种典型取舍。

### 方案 A：纯毒清图（5 点）

```
剧毒分支：小点 + Lethal Venom            (2 点)
收割分支：小点 + Reaper's Touch          (2 点)
潜行分支：小点                            (1 点，或补其他)
```

**收益**：
- 毒快 30% + 20% 转坏死性
- Reaper's Touch 清图无限斩杀
- 对传奇 +15% more

**代价**：放弃 Killstreak（Soul Collector）、放弃暴击、放弃黑暗爆发。

### 方案 B：收割滚雪球（4 点 + 3 点）

```
收割分支：小点 + Reaper's Touch + 小点 + Soul Collector   (4 点)
潜行分支：小点 + Elusive Shade                            (2 点)
剧毒分支：小点 + Lethal Venom                             (2 点)
```

**合计 8 点**，覆盖三条分支。

**收益**：
- Killstreak 25 层常驻 **15% more 闪避 + ES**
- 60 层拿 20 层 Reaper's Touch → 无限斩杀
- 1000 层对 Boss **10% 斩杀**
- 潜行 40% 偏斜

**风险**：8 秒 / 10 秒双衰减，Boss 战资源枯竭。

### 方案 C：黑暗伏击爆发（6 点）

```
印记分支：小点 + Marked for Death + 小点 + Dark Fortune   (4 点)
剧毒分支：小点 + Lethal Venom                             (2 点)
```

**收益**：
- **满 50 点 Darkness 伏击 = +100% more 伤害**
- Assassin's Mark 给满 10 层暴击弱点（≈ +14.2% 总暴击率）
- Shadowcloak 点减伤
- 毒快 30%

**代价**：需要管理 Darkness / Rage 互斥，且伏击需要进入潜行。

### 方案 D：潜行偏斜坦克（4 点）

```
潜行分支：小点 + Elusive Shade                  (2 点)
收割分支：小点 + Reaper's Touch                 (2 点)
其余 4 点：按需分配到剧毒或印记分支
```

**收益**：潜行期间 **40% 全命中减免**（含法术）。

**代价**：依赖「持续被打」才能维持，一击秒杀时来不及触发。

### 方案对比

| 方案 | 点数 | 清图 | 单体 | Boss | 生存 | 复杂度 |
|---|---|---|---|---|---|---|
| A 纯毒清图 | 5 | ★★★★★ | ★★★☆☆ | ★★☆☆☆ | ★★☆☆☆ | 低 |
| B 收割滚雪球 | 8 | ★★★★★ | ★★★★☆ | ★★★☆☆ | ★★★★☆ | 高 |
| C 黑暗伏击 | 6 | ★★★☆☆ | ★★★★★ | ★★★★☆ | ★★★☆☆ | 极高 |
| D 潜行坦克 | 4 | ★★★☆☆ | ★★☆☆☆ | ★★☆☆☆ | ★★★★★ | 低 |

---

## 九、关键机制速查

### Necrotic Poison（坏死性中毒）

| 特性 | 说明 |
|---|---|
| 与普通 Poison 的区别 | **不占中毒层数上限** |
| 可叠加数量 | **任意数量**（额外于普通中毒） |
| 能否 Spread | **不能** |
| 毒气云限制 | 同一目标同时只能有 **1 层**来自毒气云 |

### Darkness / Shadowcloak

| 项目 | 数值 |
|---|---|
| 默认最大 Darkness | **50** |
| 自然回复 | **1 点/秒**（来自 Dark Fortune） |
| 伏击增伤 | **每点 2% more** → 满层 **+100% more** |
| 衰减条件 | 长时间未获得才衰减 |
| 与 Rage | **互斥** |
| Shadowcloak 每层 | 减伤前物理伤害 **-1** |
| Darkness Remnant | 额外给 **5 层** Shadowcloak |

### Killstreak 衰减

| 项目 | 数值 |
|---|---|
| 断档判定 | **8 秒**未击杀 |
| 断档结果 | **回到已达成最高里程碑**（非清零） |
| 范围 | 区域内永久生效 |

---

## 十、信息缺口

1. **Soul Contracts / Prospero's Coins 的完整机制** —— 结构图只给了「解锁 / 掉落 / 最多 2 枚」，没有具体效果。
2. **各小点的具体数值** —— 结构图只标了「(小点)」，未列出小天赋的实际加成。
3. **First Blood 是否有除 Bloodstalker 之外的被动效果** —— 当前只写了「赋予技能」。
4. **节点间连线的确切走法** —— 结构图给出的是分支归属，具体的路径节点（是否还有中间小点）需游戏内确认。
5. **升华点是否每节点 1 点** —— 按 PoE2 通用规则推断，但 Veil of Night / Elusive Shade 作为二选一是否计 1 点需确认。

---

## 十一、数据来源与置信度

| 数据 | 来源 | 置信度 |
|---|---|---|
| 6 分支放射结构 | 用户提供的结构图 | **高** |
| 各节点效果文本 | 用户提供的结构图（含 OCR 交叉验证） | **高** |
| Killstreak 9 个里程碑 | 结构图 + poe2db 1.0.0 双向一致 | **高** |
| Darkness 上限 50 / 回复 1 | 结构图 | **高** |
| Into The Shadows 迟钝 6 秒 | 结构图 | **高** |
| Assassin's Mark（10 层 / 42% / 4 秒） | 结构图 + OCR 一致 | **高** |
| Bloodstalker（80 魔力 / 9s / 1433 HP / 15% 回复） | 结构图 + OCR 一致 | **高** |
| 升华点消耗推算（16 点全满） | 按「每节点 1 点」推断 | **中** |
| 小点具体数值 | 未提供 | **无** |

> **术语说明**：本文件所有游戏术语保留英文原文并附中文译名，以便对照游戏内文本。中文译名以 PoE2 官方简中为准，未公布的采用直译。
