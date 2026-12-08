# PoE2 1.0.0 · 暗影（Shadow）构筑指南 v2

> **依据**：[poe2db Version_1.0.0](https://poe2db.tw/Version_1.0.0) 补丁原文 + 本机 poe2brain 0.5.5 关键词库（用于区分"1.0 新规则"与"0.5.x 旧机制"）。
> **状态标注**：`[原文]` = 补丁明确写了；`[推断]` = 依据机制推演，需实装验证；`[未知]` = 补丁未公布。
> **重要前提（已更新）**：本指南写作时补丁**没有公布 Assassin / Infiltrator 的升华节点内容**，因此以「机制杠杆」而非「固定配点」组织。
>
> ⚠️ **2026-12-08 补记**：后续已取得两职业的**官方完整升华树说明**，详见：
> - [刺客升华树](../04-reference/poe2-shadow-1.0-assassin-tree-analysis.md)（6 条分支）
> - [突击者升华树](../04-reference/poe2-shadow-1.0-infiltrator-tree-analysis.md)（4 条分支）
>
> **本文的机制分析仍然有效**，但涉及「升华未知」的判断已被上述两份文档取代。

---

## 0. 一句话结论

1.0 给暗影的三条主杠杆是：**① Poison 基础时长 2s→3s + Withered 改为"受到的持续伤害"（毒/火/流血全吃）；② 暴击率来源被从天赋树/珠宝里抽走、改由"武器本地 %暴击 + 手套暴击率 + Critical Weakness"重建；③ 新增 Nightguard（Embrace the Night）与 6 护符，把生存从"堆精魂"改成"堆缓冲+药剂"。** 陷阱与 Hazard 是两套独立系统，**不要混配**。

---

## 1. 1.0 暗影必须知道的 10 条底层规则

| # | 规则 | 原文依据 | 对暗影的意义 |
|---|---|---|---|
| 1 | **Poison 基础时长 3s**（原 2s） | `[原文]` | 毒流总伤 +50%，等价于一个免费的大增伤节点 |
| 2 | **Withered 改为 5% increased Damage over Time**，叠 10 层 | `[原文]` | 0.5.5 词库是"5% 混沌伤害承受"，1.0 变成**所有 DoT**（毒/火/流血）→ 毒刀阵、放血、燃烧全吃 |
| 3 | **天赋树 / 腐化基底 / 珠宝不再给中毒几率** | `[原文]` | 中毒来源必须来自**技能本体或辅助**，配装时先确认技能自带多少 |
| 4 | **天赋树移除穿刺几率** | `[原文]` | 穿刺必须靠技能/辅助（Impaling Blades I–III 等） |
| 5 | **天赋树基本移除暴击几率；珠宝不再出暴击几率** | `[原文]` | 暴击率路径重建：武器本地 % → 手套暴击率 → Critical Weakness |
| 6 | **武器暴击词缀改为"本地 %"**（T1 = 57–66% increased） | `[原文]` | 低基础暴击底子吃词缀收益差 → **高基础暴击匕首价值上升** |
| 7 | **Critical Weakness：+1% 暴击率/层（不再是基础暴击率），8s，10 层** | `[原文]` | 合计 +10% 暴击率，且**不吃暴击率百分比修正**（在删词缀的环境里反而保值） |
| 8 | **Freeze / Pin 可多次消耗**：普通/魔法 1、稀有 2、Unique 3 | `[原文]` | 冰陷阱 / 钉缚流收益接近翻倍 |
| 9 | **投掷陷阱不算 Hit** → 大量辅助不能插在"扔陷阱"上，但"被陷阱触发的技能"仍可被支持 | `[原文]` | 陷阱配辅助的位置从"陷阱本体"改为"触发技能" |
| 10 | **Charm 上限 3→6**；Flask 类天赋改为**固定时长生效**，数值约 ×2~2.5 | `[原文]` | 暗影生存转向"6 护符 + 药剂"，不再依赖精魂光环 |

**另需注意的连带改动**：所有影响范围内天赋的**珠宝半径 -30%**（旧 Time-Lost / Against the Darkness 构造需重算）；图腾改为**玩家付费 + 共用玩家冷却**；Companion 复活 15s（非 Companion 7.5s）；玩家的 **Power 5→1**。

---

## 2. 升华：Assassin 与 Infiltrator

`[未知]` 两者具体节点补丁未公布。

**已知的间接信号（仅作方向参考，不可当结论）**：
- 补丁同时给了 Shadow **20+ 匕首基底 + 20+ 陷阱基底 + 166 个暗影/武僧区主题天赋**，说明官方确实把"匕首近战/暴击"与"陷阱/危险物"两条线都做进了暗影区；
- "166 个"是**区域主题天赋总量**，不是"166 个全是毒/陷阱/暴击"，请勿据此预期溢出式加强；
- 补丁里**唯一公布的升华改动**全部属于 Oracle / Tactician / Witchhunter / Blood Mage / Infernalist / Acolyte —— 暗影两个升华在 1.0 是**全新实装**，不是调整。

**开服前 30 分钟该做的事**：先读 Assassin 与 Infiltrator 的节点，重点看三件事——
1. 是否提供**中毒/穿刺/暴击率/暴击伤害**中的哪几项（决定走哪条主线）；
2. 是否提供**陷阱/危险物**专属加成（决定 Trap 与 Hazard 哪边是真主线）；
3. 是否与 **Spirit / Nightguard** 冲突（决定能否点 Embrace the Night）。

---

## 3. 五大方向（按"开服可落地性"排序）

### 方向 A：毒 + Withered 持续伤流（**开荒首选**）

**为什么最强**：完全不吃武器点伤、不吃暴击率——这两样正是 1.0 被砍得最狠的。同时吃满 Poison 3s 与 Withered 改动。

| 项 | 内容 | 状态 |
|---|---|---|
| 主力 | *Viper Strike*、*Cobra Lash*、*Pestilent Volley*（技能自带中毒是核心，天赋已不再补中毒几率） | `[原文]` 技能存在；具体中毒几率 `[未知]` |
| 辅助 | *Swift Affliction I/II*（新增 +30% more 异常 Magnitude）、*Acrimony*（+20% more 非异常 DoT，但**成本倍率 120%、生命回复 -100%**）、*Deadly Resolve*（90–367%→**90–438%**）、*Corrosion*（护甲破裂 = 毒伤 30%，原 80%，**削弱**） | `[原文]` |
| Withered 来源 | 需从技能/辅助/诅咒找；点 **Withering Collapse** 可让 Withered 同时增伤**混沌 Hit**，但**你无法造成 DoT**——与毒流**互斥**，别点 | `[原文]` |
| 装备 | *Icefang Orbit*（中毒几率 → **25–35% 中毒 Magnitude**）、*Quatl's Molt*（+17–31% 混沌抗 + Venomous Serpent 疾跑存毒释放） | `[原文]` |
| 增幅珠宝 | *Concentrated Liquid Despair* 在 Emerald 上改给 **Ailment Magnitude**（原暴击几率） | `[原文]` |
| 风险 | 天赋无中毒几率 → 若技能自身中毒几率不足，需靠辅助补；**Plague Bearer 是 Spirit 技能**，点 Embrace the Night 就用不了 | `[原文]` |

**打法**：贴脸叠毒 → 走位等毒结算，Withered 层数维持 → 用高单发技能打 BOSS（毒+CB 类爆发另见方向 E）。

---

### 方向 B：Trap 陷阱流（**最稳的"不吃装备"路线**）

**核心认知**：Trap（陷阱）与 Hazard（危险物）**是两套系统**。
- **Rearm I / Rearm II / Delayed Reaction 改的是 Hazard，不是 Trap**——Poison Trap 不会因为插了 Rearm 而重复触发。`[原文]`
- **Multitrap、Preset Fuse、Prolonged Electrocution** 才是陷阱侧的新辅助（名字已公布，数值 `[未知]`）。

| 项 | 内容 |
|---|---|
| 新技能 | Poison / Fire / Freezing / Electrocution / Concussive / Null / Cluster Trap，及功能件 *Detonate*、*Contingency Plan*、*Scavenge* `[原文]` |
| 配辅助的正确位置 | **插在被陷阱触发的技能上**，不是插在"扔陷阱"这个动作上（投掷陷阱不算 Hit）`[原文]` |
| 天赋 | 陷阱基底 20+ 与暗影区天赋应覆盖投掷速度/范围；具体节点 `[未知]` |
| 与 Freeze 的联动 | Freeze 可多次消耗（Unique 3 次）→ Freezing Trap / 冰系陷阱对 BOSS 收益明显高于 0.5.x `[原文]` |
| 风险 | 技能等级与蓝耗；1.0 图腾共用玩家冷却与费用，**不要用图腾去"代打"陷阱** |

---

### 方向 C：Hazard 危险物连锁流（**后期/装备依赖型**）

| 项 | 内容 |
|---|---|
| 引擎 | *Rearm I*（T1 辅助，25% 概率重新装填，**可突破 100%**）、*Rearm II*（35%，原 30%）、*Delayed Reaction*（无持续时间的 Hazard 获得 **2s 基础时长**）`[原文]` |
| 装备引擎 | **The Infinite Pursuit**（危险物 +10–20% 暴击率、+50% 暴伤、15% 移速；授予 *Bone Spear Thicket*：地面骨矛爆炸并施加 **Maim + Impale**）`[原文]` |
| 联动 | 骨矛提供 Impale + 另一套技能提供 Poison → 才有资格谈"从中毒目标移除 Impale 触发爆炸"（见方向 E） |
| 风险 | Hazard 暴击率/暴伤依赖该暗金，**没有它这条线不成型**；Hazard 的"触发"定义补丁未细化 `[未知]` |

---

### 方向 D：暴击刺杀（**后期上限，非开荒**）

**1.0 暴击率的三条真实来源**：
1. **武器本地 %暴击**（T1 57–66% increased，放大底子基础暴击）→ **高基础暴击匕首是稀缺品**；
2. **手套暴击率**（手套不再出暴击伤害，改为可出暴击几率）`[原文]`；
3. **Critical Weakness +10% 暴击率**（10 层 × 1%，不受百分比修正稀释）`[原文]`。

**可用加成**：*Supercritical*（**75% increased 暴伤**，原 100%，被削）、*Nightscale*（30–40% 暴击率，原 30–50%）、*Nightscale* 与 *The Infinite Pursuit* 均为 `[原文]`。

**潜行体系**：
- *Snipe* 现在**释放前不再打破 Stealth** `[原文]`，且蓝耗 -50%；但冰爆伤害 **764–3067% → 484–2337%**（大砍），Unique 敌人不再额外 33–70% more；
- 新技能 *Cloak of Darkness*、*Smoke Cloak*、*Shadow Assault*、*Blade of Night* 与辅助 *Concealment*、*Explosive Retreat* `[原文]`（数值 `[未知]`）。

**结论**：这条线**不适合开荒**。暴击率天花板前期太低（天赋树已无暴击率、珠宝已无暴击率），必须等武器与手套成型。

---

### 方向 E：Impale 穿刺引爆（**只做"第二发"用**）

**原文精确表述**：
> Removing Impale **from a Poisoned target** now causes an explosion, dealing secondary Physical Damage equal to the Impale's stored damage to that target and all other targets within 1.5 metres. **This damage is not affected by any damage modifiers.**

**必须修正的三个误读**：
1. **触发顺序是"先中毒 → 再移除穿刺"**，不是"移除中毒时爆炸"；且补丁**没有给出"如何移除 Impale"的技能清单** `[未知]`。
2. "爆炸不吃伤害修正"只针对**爆炸这一下**；**穿刺储存的伤害**是正常计算的（0.5.5 词库：Impale 存储穿刺击中**预减伤物理伤害的 30%**）——所以这条线**恰恰需要全力堆物理增伤**，不是"不需要修正"。
3. "能施加穿刺的击中永远不会移除穿刺"= **施加与移除是两套来源**，不代表"更容易叠层"；而且**Impale 默认上限 60 → 20**（更易叠满但上限降低）。

**结论**：把它当**毒流之上的"单发结算"补充**，而不是独立主线。主力仍是毒。

---

## 4. Embrace the Night（拥抱黑夜）生存体系

**原文** `[原文]`：你**没有 Spirit**；基础最大 Nightguard **100**，每级 **+10**；受到伤害时等量先从 Nightguard **保留**，超出部分才扣生命/能量护盾；**保留持续 5 秒**。

**正确理解**：
- 这是**"延迟池/防一击穿"**，**不是减伤**：它把一次爆发伤害变成"占用 5 秒缓冲容量"。
- **点它的前提是 BD 完全不需要 Spirit**——是"你有精魂才不能点"，不是"精魂富余才能点"。Herald 系、*Plague Bearer*、召唤、Spirit 触发类全部与之**互斥**。
- 90 级约 **1000 点**缓冲，但**对高频小伤害与 DoT 环境近乎无效**（5 秒保留期被持续吃满后，后续伤害直接落到血/ES）。
- 它**不与闪避/Deflection 叠加计算**：Deflection 是"按几率触发、触发时减 40% 伤害"（0.5.5 词库 `[原文]`），**不是常驻 40% 减伤**，堆不起几率时收益有限。

**什么时候点**：纯自施法/纯主动攻击、无 Spirit 依赖、且 BD 靠 6 护符 + 药剂维持生存的暗影。
**什么时候不点**：任何需要 Herald / Plague Bearer / 召唤 / Spirit 触发的毒流（这几乎覆盖方向 A 的主流版本）。

**替代生存包（通用）**：
- **6 Charm**（上限 3→6）+ 腰带 implicit 仍给 +1~2 Charm 位；
- Flask 天赋固定时长生效、回复/充能约 ×2~2.5 → 稳定循环；
- *Gloomform*（100–150% 闪避与 ES、疾跑闪避翻倍、Shadow Illusion 分身爆炸）`[原文]`——但**它给的是分身，不是减伤**，别当成防御核心。

---

## 5. 配装路线图（按阶段）

| 阶段 | 目标 | 关键项 |
|---|---|---|
| **A0 开荒（1–4 章）** | 不依赖武器/暴击 | 自带中毒或自带陷阱的技能 + 6 护符位 + 药剂天赋；**别在天赋上找中毒/暴击几率** |
| **A1 5–6 章 / 早期终局** | 补 DoT 幅度 | *Swift Affliction I/II*、Withered 来源、*Acrimony*（注意成本 120%）、*Icefang Orbit* |
| **B1 中期** | 转 Trap 或加深毒 | Trap：Multitrap / Preset Fuse；毒：Concentrated Liquid Despair（Emerald → Ailment Magnitude） |
| **C1 后期** | Hazard 引擎 | *The Infinite Pursuit* + Rearm I/II + Delayed Reaction |
| **D1 成型** | 暴击刺杀 | 高基础暴击匕首 + 本地 %暴击 T1 + 手套暴击率 + Critical Weakness 叠层 + Supercritical |

**词缀优先级（1.0 环境）**：
- 武器：本地 %暴击（T1 57–66%）> 点伤/攻速；**双手武器相对单手已从 1.4x 降到 1.3x，附加伤害词缀再 -9%** `[原文]`，暗影近战优先单手 + 双持；
- 首饰：戒指 T1 元素/混沌 35–40%、项链 T1 法术伤害 39–45%（法系走刀阵/放血吃这条）；**施法速度首饰被削（25–28% → 21–24%）**；
- 手套：暴击几率（新）/ 生命 / 抗性；
- 符文：法杖 Iron Rune 最高 **60% 法术伤害**、Desert/Glacial/Tempest 最高 **18% 额外元素**、武器 Liberation Rune **+1 Charm 位** `[原文]`。

---

## 6. 避坑清单（12 条）

1. 不要在天赋树/珠宝上找**中毒几率、穿刺几率、暴击几率**——1.0 已移除。
2. **不要把 Rearm 插给 Poison Trap**——Rearm 只作用于 Hazard。
3. **不要把辅助插在"扔陷阱"上**——投掷陷阱不算 Hit，插在被触发的技能上。
4. 点 **Embrace the Night 就不能有 Spirit** → Plague Bearer / Herald / 召唤全废。
5. **Withering Collapse** 与任何 DoT 流互斥（"你无法造成持续伤害"）。
6. **Critical Weakness 是 +10% 暴击率，不是 +10% 基础暴击率**；也别指望它吃暴击率百分比修正。
7. 穿刺爆炸是"**从中毒目标身上移除穿刺**"，不是"消耗中毒"；且补丁未给出移除手段。
8. 爆炸"不吃伤害修正"只针对爆炸本身；穿刺池是**预减伤物理 × 30%**，需要堆物理增伤。
9. **Plague Bearer 伤害不再吃伤害修正**，且储存率仅 4%→6%。
10. 珠宝半径全面 -30%，旧 Time-Lost 布局直接失效。
11. 双手武器（长棍/双手锤/弩）1.0 整体下调，暗影不要默认双持双手。
12. **Assassin / Infiltrator 节点、1.0 新技能与新辅助数值均未公布**——所有配点表都要开服后按实际节点重排。

---

## 7. 待验证清单（开服后逐项打勾）

- [ ] Assassin 是否给中毒/暴击率/暴击伤害节点？Infiltrator 是否给陷阱/Hazard 节点？
- [ ] Poison Trap / Viper Strike / Cobra Lash 的**自带中毒几率**是多少（天赋已不再补）？
- [ ] "移除 Impale"有哪些技能/机制可用？
- [ ] Hazard 的"Triggered"是否包含 Trap 爆炸与骨矛爆炸？
- [ ] Multitrap / Preset Fuse / Prolonged Electrocution / Concealment 的具体数值。
- [ ] Nightguard 是否有天赋/装备可以提升上限或缩短保留时间？
- [ ] 166 个暗影天赋中，实际含"Nightguard / 中毒 / 陷阱 / 暴击"词条的比例。
- [ ] 1.0 新增暗金（Fell Shadow / Nightstep / Reach of Night / Greenfang / Bluetongue / Death's Hand 等）的实际词缀——**目前只有名字，任何"重点留意"都是猜测**。

---

## 8. 本机工具现状

- poe2brain 同步数据为 **0.5.5**（`patch: 0.5.5`），**不含 1.0 内容**，因此本指南未做任何 PoB2 DPS 校验；
- 等数据同步到 1.0 后，建议执行：
  1. `poe2_pob_load`（导入自己的暗影）→ `poe2_pob_audit`（去水+红字）→ `poe2_pob_fix_gaps`（抗性/属性补齐）；
  2. `poe2_pob_stat_weights(equip_slot="Weapon 1")` → `poe2_pob_trade_link`（按新词缀体系找匕首）；
  3. `poe2_ninja_search(class_name="Shadow", league=...)` 看早期天梯流派分布，验证"毒流 vs 陷阱流"哪个真的成立。
