# 《流放之路 2》1.0 · 刺客（Assassin）升华天赋树

> *"The Silent Brotherhood taught you the fine art of murder. Prospero shall have the souls you owe."*
> *「无声兄弟会教会了你谋杀这门艺术。普罗斯佩罗将收走你欠下的灵魂。」*
>
> **数据基线**：已基于官方 1.0.0 preview 天赋树导出（`poe2-skilltree-1.0/data.json`，commit `73854d1`）完成全节点拓扑、大点数值与全部 9 个前置小点的实测核验与勘误。

---

## 一、升华树结构总览

从**右侧起始节点（Root，`5162`）**出发，刺客升华树呈**放射状**发出 **6 条起始分支**，其中底部 **`First Blood`** 与 **`Into the Shadows`** 两条分支**共同汇聚**至终极黑暗节点 **`Dark Fortune`**；而 **`Marked for Death`** 为 2 点独立终点（不连向 `Dark Fortune`）。

```text
[升华起始点 (Root, 5162)]
 │
 ├── (小点: +12% 中毒幅度) ──▶ [Lethal Venom]                                               剧毒分支 (2 点)
 │
 ├── (小点: 对传奇 +20% 暴伤) ──▶ [Reaper's Touch] ──▶ (小点: 击杀回 1% 血/蓝) ──▶ [Soul Collector]   收割/连杀分支 (4 点)
 │
 ├── (小点: 对传奇 +20% 击中伤) ──▶ [Prospero's Blade]                                      灵魂契约分支 (2 点)
 │
 ├── (小点: +12% 印记效果) ──▶ [Marked for Death]                                           死亡标记分支 (2 点 · 独立终点)
 │
 └── [鲜血 / 潜行 → 黑暗汇聚分支]
      ├── (小点: 黑暗消耗效果 +8%) ──▶ [First Blood]          ──▶ (小点: 伏击伤 +20%) ──┐
      └── (小点: 10m 侦测范围 -15%) ──▶ [Into the Shadows*]   ──▶ (小点: 潜行移速 +4%) ──┴──▶ [Dark Fortune] (单线 4 点 / 双线 7 点)
```

> **关于 `Into the Shadows`（`11312`）**：官方 JSON 确认为单个多选节点（`isMultipleChoiceVariant: true`，仅耗 **1 点**），在 `Veil of Night` 与 `Elusive Shade` 之间**二选一**，二者**均赋予技能 `Into The Shadows`**。
>
> **重大拓扑勘误（2026-12-10 按官方 1.0 JSON 修正）**：早期草图曾将 `Marked for Death` 与 `Dark Fortune` 误记为同一条 4 点线；实测 `data.json` 证实 `Marked for Death` 为 2 点独立终点（`out: []`），`Dark Fortune` 改为从 **`First Blood`** 或 **`Into the Shadows`** 汇聚连入（`in: [30998, 40007]`）。这意味着「`Into the Shadows` + `Dark Fortune`」只需 **4 点**（原以为需 6 点），配点灵活性大幅提升（注：汇聚模型与 poe2brain 前置字段冲突，待试炼界面裁决）。

### 升华前置小点全表（9 个小点 · 官方 1.0 JSON 实测）

| 节点 ID | 名称 | 数值 | 所在连线 |
|---|---|---|---|
| `42596` | Poison Damage | **12% 提高中毒幅度** | Start → `Lethal Venom` |
| `49159` | Critical Hits against Unique Targets | **对传奇（Unique）敌人 +20% 暴击伤害加成** | Start → `Reaper's Touch` |
| `36460` | Life and Mana on Kill | **击杀回复 1% 最大生命与 1% 最大魔力** | `Reaper's Touch` → `Soul Collector` |
| `43404` | Damage against Unique Targets | **对传奇（Unique）敌人 +20% 击中伤害** | Start → `Prospero's Blade` |
| `33215` | Mark Effect | **12% 提高印记（Mark）技能效果** | Start → `Marked for Death` |
| `10414` | Darkness Effect | **消耗 Darkness 的技能视为多消耗 8% Darkness** | Start → `First Blood` |
| `30998` | Ambush Damage | **20% 提高伏击（Ambushing）技能伤害** | `First Blood` → `Dark Fortune` |
| `25344` | Reduced Enemy Detection Range | **10 米内敌人的潜行侦测范围降低 15%** | Start → `Into the Shadows` |
| `40007` | Movement Speed while Stealthed | **潜行状态下 +4% 移动速度** | `Into the Shadows` → `Dark Fortune` |

### 升华点预算（关键）

| 分支 | 节点构成 | 点满消耗 |
|---|---|---|
| 剧毒 | 小点（+12% 毒幅度）+ Lethal Venom | **2 点** |
| 收割/连杀 | 小点（对传奇 +20% 暴伤）+ Reaper's Touch + 小点（击杀回 1% 血/蓝）+ Soul Collector | **4 点** |
| 灵魂契约 | 小点（对传奇 +20% 击中伤）+ Prospero's Blade | **2 点** |
| 死亡标记 | 小点（+12% 印记效果）+ Marked for Death | **2 点** |
| 鲜血 / 潜行 → 黑暗汇聚（单路径） | 小点 + `First Blood` 或 `Into the Shadows` + 小点 + `Dark Fortune` | **4 点** |
| 鲜血 / 潜行 → 黑暗汇聚（双路径全满） | 两条 3 点路径 + `Dark Fortune` | **7 点** |
| **全点满合计（8 大点 + 9 小点）** | | **17 点** |

**角色升华点上限为 8 点**（四次试炼各给 2 点，按节点逐个计点分配，见上表）。

> **17 点才能全点满，但只有 8 点可用——不到一半。**
> 这意味着刺客的构筑核心矛盾依然是：**你必须放弃过半升华树**，但得益于 `Into the Shadows → Dark Fortune` 仅需 4 点，8 点预算刚好能同时拿下「`Into the Shadows → Dark Fortune`（4）+ `Marked for Death`（2）+ 任意 2 点分支（`Lethal Venom` / `Reaper's Touch` / `Prospero's Blade`）」。详见第八节配点方案。

---

## 二、分支一：剧毒分支

### Lethal Venom（致命毒素，`22050`）

**效果**（1.0 官方 JSON 实测，已修正早期预览 20% / 20 秒口径）：
- 你施加的 **Poison（中毒）** 造成伤害的速度加快 **30%**
- 无法对已经受到非 **Necrotic Poison（坏死性中毒）** 影响的目标施加非 Necrotic Poison
- 你施加的非 Necrotic Poison 在持续时间结束时，有 **50% 几率**（原预览 20%）作为 **Necrotic Poison** 重新施加，且具有**无法缩放的 16 秒**（原预览 20 秒）持续时间

> **数值变更解读**：转化率从 20% 大幅上调至 **50%**，持续从 20 秒微调至 **16 秒**，综合期望坏死毒叠层（`0.5 × 16 = 8.0` vs 旧 `0.2 × 20 = 4.0`）直接**翻倍（×2.0）**，极大缓解开荒期锁毒叠层偏慢的问题。

**背景文本**：*"The viper need only strike once."*（「毒蛇只需一击。」）

> **机制说明：Necrotic Poison（坏死性中毒）**
>
> - Necrotic Poison 的行为与普通 **Poison** 完全相同，但 Necrotic Poison **不计入**目标可同时承受的最大 **Poison** 数量上限。
>   这意味着目标可以同时受到**任意数量**的 Necrotic Poison 影响（且**额外于**普通中毒）。
> - Necrotic Poison 能否被 Spread 待核（Herald 扩散的是普通毒）。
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

### Reaper's Touch（收割者之触，`12799`）

**效果**（1.0 官方 JSON 实测）：
- 每击杀 **1 点 Power（强度）** 的 **Rare（稀有）** 或 **Unique（传奇）** 敌人，获得 **1 层** Reaper's Touch
- 对 **Rare（稀有）与 Unique（传奇）** 敌人造成 **15% 更多（more）伤害**（原预览仅标 Unique，1.0 实装覆盖稀有怪）

**背景文本**：*"A worthy mark holds sway over its lessers. Cut through that root, and watch the field wither as one."*
（「值得一杀的印记，能号令其下位者。斩断那条根，看整片原野一同枯萎。」）

> **机制说明：Reaper's Touch**
>
> - 你最多可以拥有 **100 层** Reaper's Touch（上限与消耗机制转引自 Deathblow 说明，节点原文未载，待核）。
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

**600 层的真实用法**：不是「常驻 +40% 暴击」；须先由击杀达到 600 层里程碑，停手本身不积累层数，里程碑后的爬升随时间进行、暴击即重置。属于**节奏型资源**。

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
> | 基础属性（Lv 18） | 消耗 **80 魔力**（工具授予明细作 14，等级口径冲突待核）/ 冷却 **9.00s** / 施法 **0.60s** / 需求等级 **78** |
> | 需求 | 任意 **Martial Weapon（武术武器）** 或 **Unarmed（空手）** |
>
> **技能描述**：锁定你的猎物并逼近猎杀，进入 **Stealth（潜行）** 并创造一个 **Shade（暗影）**。随机选择附近一名敌人作为你的**猎物（Prey）**，附近所有其他敌人进入**死亡之触（Deathtouched）**状态，降低其侦测范围。击杀你的猎物会治疗你，并 **Trigger（触发）** 一把浸血匕首在处于死亡之触状态的敌人之间 **Chain（连锁）**。该技能可以在使用其他技能期间施放以打断它们。
>
> **技能数值**：
>
> | 项目 | 数值 |
> |---|---|
> | Shades 最大生命 | **1433（预览口径待核）** |
> | Deathtouch 半径 | **10 米** |
> | Stealth 状态下移动速度 | **+10%** |
> | 猎物锁定持续 | **8 秒** |
> | 击杀猎物回复 | **15% 最大生命** |
> | 额外机制 | 若该技能无可用次数且你未处于 Stealth，**击杀敌人重置冷却** |
>
> **品质额外效果**：`0(0-20)%` 提高 **Cooldown Recovery Rate（冷却回复速度）**
>
> **附属子技能 `Death's Dagger`（1.0 官方 JSON 补全 · Lv 1 面板）**：
> - 攻击伤害：**265%**（转引待核）
> - **无法被闪避（Can't be Evaded）**
> - 对处于死亡标记（Deathmarked）的目标**必定连锁（Always Chains）**
> - 双持时两把武器分别命中，各造成 **35% less 伤害**
> - **击中无视敌人怪物的物理伤害减免（Ignore Physical Damage Reduction）**

---

## 六、分支五：死亡标记（独立 2 点）与汇聚终极节点 Dark Fortune

### Marked for Death（死亡标记，`20159` · 独立 2 点终点）

**效果**：
- 赋予技能：**Assassin's Mark（刺客印记）**（**注**：1.0 官方 JSON 确认本节点 `out: []`，**不再通向 `Dark Fortune`**）

**背景文本**：*"The mark is a brand upon your very soul. Once marked, there is no hope for escape."*
（「这印记是烙在你灵魂上的烙印。一旦被标记，便再无逃脱的希望。」）

> **赋予技能：Assassin's Mark**
>
> | 项目 | 内容 |
> |---|---|
> | 类型 | **Mark** |
> | 标签 | Duration |
> | 基础属性 | Lv 1：**15 魔力**；Lv 18：**59 魔力**（需求 78 级）；冷却 **1.00s** / 使用时间 **0.50s** |
>
> **技能描述**：**Mark（标记）** 一个目标，使其更容易被 **Immobilised（定身/瘫痪）**。**Immobilising** 目标会 **Activate（激活）** 该 Mark，施加强力的 **Critical Weakness（暴击弱点）** 并 **Consume（消耗）** 该 Mark。
>
> **技能数值（Lv 1 JSON 实测 → Lv 18 满级）**：
>
> | 项目 | Lv 1（开荒刚点出） | Lv 18（终局） |
> |---|---|---|
> | Marked 目标上限 | **1 个** | **1 个** |
> | 对 Marked 目标的 Hits | **25%** 提高 Immobilisation 累积 | **34%** 提高 Immobilisation 累积 |
> | 异常状态触发 | 处于对应 `Primed` 状态被击中时直接触发冰冻/感电/眩晕/钉身 | 同左 |
> | Activated 时施加 | **10 层 Critical Weakness，幅度 +25%**（折算总暴率约 +12.5% 为推算） | **10 层，幅度 +42%**（约 +14.2% 待核） |
> | Mark 持续时间 | **4 秒** | **4 秒** |
>
> **品质额外效果**：对 Marked 目标的 Hits 造成 `+0(0-20)%` 提高 **Immobilisation** 累积

**与 1.0 暴击改动的耦合**：

1.0 把 **Critical Weakness** 改为 **+1% 总暴击率**（不再受暴击率 % 加成缩放），上限 **10 层**，持续 8 秒。

而 Assassin's Mark 激活时一次性施加 10 层暴击弱点（按每层 1% 总暴率 × 幅度折算约 +12.5%，Lv18 约 +14.2%，为推算待核）：

```
Lv 1：10 层 × 1% × 1.25 = +12.5% 总暴击率（二升华开荒期即几乎吃满红利）
Lv 18：10 层 × 1% × 1.42 ≈ +14.2% 总暴击率
```

> 在「天赋树几乎删光暴击率来源」的 1.0 里，这是**极稀缺且低级无衰减的暴击率供给**。

---

### 汇聚终极节点：Dark Fortune（黑暗命运，`63282`）

> **连线勘误**：本节点位于 **`First Blood` → `Ambush Damage (+20%)`** 与 **`Into the Shadows` → `MS while Stealthed (+4%)`** 两条路径的**共同汇聚点**（`in: [30998, 40007]`），任走其一即可用 **4 点**点出。

**效果**（1.0 官方 JSON 实测）：
- 每秒回复 **3 点** **Darkness（黑暗）**（原预览误识/旧版为 1 点/秒，**正式版 ×3 倍加强**，满 50 层自然回满仅需 **~16.7 秒**）
- 你创造的 **Darkness Remnants（黑暗残余）** 同时赋予 **5 层** **Shadowcloak（暗影斗篷）**

**背景文本**：*"Prospero, lend me your power, and I will fill your Underworld with souls."*
（「普罗斯佩罗，借我你的力量，我将用灵魂填满你的冥界。」）

> **机制说明：Darkness（黑暗）**
>
> - **Ambushing Attacks（伏击攻击）** 会消耗你**所有** Darkness；每点增伤 **2% more**（OCR 单源待核）。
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
> | Shades 最大生命 | **1433（预览口径待核）** |
> | 迟钝半径 | **10 米** |
> | 敌人感官迟钝持续 | **4 秒（Lv 1 JSON 实测） / 6 秒（Lv 18 预览图，随等级缩放）** |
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

## 八、配点方案（8 点预算 · 已按 1.0 官方拓扑修正）

由于全点满需 **17 点**、上限只有 **8 点**，**必须放弃过半分支**。以下是修正拓扑后的典型取舍。

### 方案 A：纯毒清图（6 点起，留 2 点机动）

```
剧毒分支：小点(+12%毒幅度) + Lethal Venom                    (2 点)
收割分支：小点(对传奇+20%暴伤) + Reaper's Touch              (2 点)
潜行分支：小点(-15%侦测) + Elusive Shade                     (2 点)
剩余 2 点：按需补 Marked for Death / Prospero's Blade / Dark Fortune
```

**收益**：
- 毒快 30% + **50%** 转 **16 秒**坏死性中毒（期望叠层 ×2）
- Reaper's Touch 清图无限斩杀 + 对**稀有/传奇** +15% more
- 潜行偏斜 40% 减伤

**代价**：放弃 Killstreak（Soul Collector）。

### 方案 B：收割滚雪球（8 点）

```
收割分支：小点 + Reaper's Touch + 小点 + Soul Collector      (4 点)
潜行分支：小点 + Elusive Shade                               (2 点)
剧毒分支：小点 + Lethal Venom                                (2 点)
```

**合计 8 点**，覆盖三条分支。

**收益**：
- Killstreak 25 层常驻 **15% more 闪避 + ES**
- 60 层拿 20 层 Reaper's Touch → 无限斩杀
- 1000 层对 Boss **10% 斩杀**
- 潜行 40% 偏斜 + 50% 转 16s 坏死毒

**风险**：8 秒 / 10 秒双衰减，纯 Boss 战收割资源枯竭。

### 方案 C：黑暗伏击 + Eclipse 完全体（8 点 · 拓扑修正后最香）

```
潜行→黑暗：小点(-15%侦测) + Elusive Shade + 小点(+4%潜行移速) + Dark Fortune  (4 点)
           （若用 Bloodstalker 作潜行开关，可改为 First Blood 路径 4 点）
死亡标记：小点(+12%印记效果) + Marked for Death                               (2 点)
机动 2 点：Lethal Venom（混合毒爆）/ Reaper's Touch（纯直伤）/ Prospero's Blade (2 点)
```

**收益**：
- **4 点即可同时拿到 `Elusive Shade`（全偏斜保命）+ `Dark Fortune`（3 Darkness/s 自动回满）**
- 满额伏击增伤按未核口径推算（基础上限与每点增伤待核，基础树与硬币可推高上限）
- Assassin's Mark 激活得 10 层暴击弱点（折算总暴率约 +12.5%→+14.2%，推算待核）
- Shadowcloak 点减伤 + 2 点自由搭配核心输出分支

**代价**：需要管理 Darkness / Rage 互斥与潜行/Eclipse 节奏。

### 方案 D：潜行偏斜坦克（6–8 点）

```
潜行→黑暗：小点 + Elusive Shade + 小点 + Dark Fortune        (4 点)
收割分支：小点 + Reaper's Touch                              (2 点)
其余 2 点：按需分配到剧毒、死亡标记或灵魂契约
```

**收益**：潜行期间 **40% 全命中减免**（含法术）+ 黑暗每秒回 3 点 + Shadowcloak 减伤。

**代价**：依赖「持续被打」触发 `Into The Shadows`，一击秒杀时来不及触发。

### 方案对比

| 方案 | 点数 | 清图 | 单体 | Boss | 生存 | 复杂度 |
|---|---|---|---|---|---|---|
| A 纯毒清图 | 6–8 | ★★★★★ | ★★★★☆ | ★★★☆☆ | ★★★☆☆ | 低 |
| B 收割滚雪球 | 8 | ★★★★★ | ★★★★☆ | ★★★☆☆ | ★★★★☆ | 高 |
| C 黑暗伏击 / Eclipse | 8 | ★★★★☆ | ★★★★★ | ★★★★★ | ★★★★☆ | 高 |
| D 潜行坦克 | 6–8 | ★★★☆☆ | ★★★☆☆ | ★★★☆☆ | ★★★★★ | 低 |

---

## 九、关键机制速查

### Necrotic Poison（坏死性中毒）

| 特性 | 说明 |
|---|---|
| 与普通 Poison 的区别 | **不占中毒层数上限** |
| Lethal Venom 转化率与时长 | 普通毒过期后 **50% 几率**转为 **16 秒**不可缩放坏死毒 |
| 可叠加数量 | **任意数量**（额外于普通中毒） |
| 能否 Spread | **不能** |
| 毒气云限制 | 同一目标同时只能有 **1 层**来自毒气云 |

### Darkness / Shadowcloak

| 项目 | 数值 |
|---|---|
| 默认最大 Darkness | **50**（基础树暗影区可再拿至少 **+13**，`Prospero's Coins` 可额外给 `+5`） |
| 自然回复 | **3 点/秒**（来自 Dark Fortune，1.0 官方 JSON 实测，满 50 约 16.7 秒） |
| 伏击增伤 | **每点 2% more** → 满 50 层 **+100% more**（63 层 **+126% more**） |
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

## 十、信息缺口（1.0 JSON 核验后剩余项）

1. **Soul Contracts / Prospero's Coins 的完整词缀池与交易规则** —— 12-10 官方实机已确认硬币掉落即已污染、最多装备 2 枚且含跨升华词缀与 `+5 Maximum Darkness`；完整词缀池及 `Soul Contracts` 具体流程待开服实测（另确认「消耗暴击球额外造分身 / 分身死 **20%** 回暴击球」为纯涂油大点 **`Prospero's Due`**，非硬币词缀）。
2. ~~**各小点的具体数值**~~ —— ✅ 已由 1.0 官方 JSON 全量补全（见第一节小点全表）。
3. ~~**First Blood 是否有除 Bloodstalker 之外的被动效果**~~ —— ✅ 已由 1.0 官方 JSON 确认无其他被动，并补全附属 `Death's Dagger`（Lv 1 265% 攻伤、必中、无视物免）。
4. ~~**节点间连线的确切走法与总点数**~~ —— ✅ 已由 1.0 官方 JSON 确认 `Marked for Death` 为独立 2 点终点、`Dark Fortune` 由 `First Blood` 与 `Into the Shadows` 汇聚，全树共 8 大点 + 9 小点 = **17 点**，`Into the Shadows` 为单点二选一。

---

## 十一、数据来源与置信度

| 数据 | 来源 | 置信度 |
|---|---|---|
| 6 起始分支 + `First Blood`/`Into the Shadows` 汇聚 `Dark Fortune` 拓扑 | **官方 1.0.0 preview `data.json`（`73854d1`）**（poe2brain 前置字段仅列 First Blood，待裁决） | **高** |
| 全部 8 大点 + 9 前置小点精确数值 | **官方 1.0.0 preview `data.json`（`73854d1`）** | **极高** |
| Lethal Venom（50% / 16 秒）与 Dark Fortune（3/秒）与 Reaper's Touch（Rare+Unique 15% more） | **官方 1.0.0 preview `data.json`** | **极高** |
| Killstreak 9 个里程碑 | 结构图 + poe2db 1.0.0 双向一致 | **高** |
| Into The Shadows（单点多选，Lv 1 迟钝 4s / Lv 18 6s） | 官方 1.0.0 `data.json` + 4K 图 | **高** |
| Assassin's Mark（Lv 1 10 层/25% → Lv 18 10 层/42%） | 官方 1.0.0 `data.json` + 4K 图（折算总暴率待核） | **高** |
| Bloodstalker（含 `Death's Dagger` 265% 必中无视物免） | 官方 1.0.0 `data.json` + 4K 图（魔力口径冲突见第五节） | **高** |
| 涂油专属大点 `Prospero's Due`（耗暴击球造 Shade / 20% 死回球） | 官方 1.0.0 `data.json`（`14559`） | **极高** |

> **术语说明**：本文件所有游戏术语保留英文原文并附中文译名，以便对照游戏内文本。中文译名以 PoE2 官方简中为准，未公布的采用直译。
