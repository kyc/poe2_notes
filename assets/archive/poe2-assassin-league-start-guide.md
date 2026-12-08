# 刺客（Assassin）1.0 赛季开荒指南

> **适用前提**：Shadow → **Assassin** 升华；1.0.0 赛季；国际服 SC。
> **数据基础**：poe2db 1.0.0 补丁原文（已核对）+ poe2brain **0.5.5** 技能/机制库（1.0 新技能数值未同步，凡涉及新技能的点数标注 `[未验证]`）。
>
> ⚠️ **重要更正（必读）**：本指南早期版本曾把一张 **PoE1 3.27 的 Assassin 升华图**误当 PoE2 内容，据此写了 `Infused Toxins` / `Toxic Delivery` / `Knife in the Back` 等节点路线。**那些节点全部属于 PoE1**。
>
> ✅ **2026-12-08 补记**：现已取得 PoE2 1.0 刺客的**官方完整升华树说明**，共 **6 条分支**。
> 详见 [刺客升华树](../04-reference/poe2-shadow-1.0-assassin-tree-analysis.md)。
> 本文升华部分可参考该文档，或直接看更聚焦开荒的 [刺客开荒轮椅指南](poe2_1.0.0_assassin_leveling_wheelchair_zh.md)。

---

## 0. 开荒核心判断（先看这 5 条）

| # | 判断 | 依据 |
|---|---|---|
| 1 | **开荒走"毒"而不是"暴击"** | `[原文]` 1.0 把暴击率从天赋树/珠宝抽走；暴击需要武器本地 %暴击 + 手套暴击率 + 升华配合，前期凑不齐。毒只需要"能中毒 + 中毒幅度" |
| 2 | **升华方向开服前无法确定** | `[原文]` 1.0 只写了"新增 Assassin 与 Infiltrator"，**节点内容零公布**。别提前押注 |
| 3 | **前期主力用已验证的毒技能** | 1.0 新技能（Viper Strike / Cobra Lash / Poison Trap / Pestilent Volley）数值未公开；Poisonburst Arrow / Vine Arrow 有完整 0.5.5 数据 |
| 4 | **不要点 Embrace the Night** | `[原文]` 它让 Spirit = 0；毒流前期靠 Herald of Plague / Plague Bearer 补伤害，砍掉 Spirit 等于自断一臂 |
| 5 | **武器优先级：攻速 > 点伤 > 暴击** | 毒伤幅度由"击中伤害"决定，攻速直接决定每秒叠毒次数 |

---

## 1. 时间轴总览

```
Act1  ── 毒弓起手（此阶段还拿不到升华）
Act2  ── Balbala 任务给 Djinn Barya → Sekhemas 1 层 → +2 点（拿完就停）
Act3  ── Trial of Chaos 4 房 → +2 点；同时拿 +30 Spirit ×2，开始挂 Herald
Act4  ── 天赋成型；补深层试炼拿剩余 4 点
Act5-6 ── 新章节（1.0 新增）
早期终局 ── 看数据决定是否转暴击
```

---

## 2. Act 1（1–15 级）：毒弓起手最省心

### 2.1 为什么选毒弓
- Shadow 起手区在 Dex 侧，**弓是 Dex 武器**，属性压力最小；
- **Vine Arrow**（Tier 3，需求等级 6，Dex 14）`[0.5.5 已验证]`：
  - 落点长出植物，藤蔓缠住敌人 → **减速 + 持续混沌伤害**；
  - **植物可以被中毒，中毒后伤害更高**；
  - 自带 DoT + 减速 = 开荒期最舒服的清图形态。
- **Poisonburst Arrow**（Tier 1，需求等级 1）`[0.5.5 已验证]`：命中即范围中毒，**1 级就能用**。

### 2.2 技能顺序
| 等级 | 动作 |
|---|---|
| 1–5 | **Poisonburst Arrow** + 任意增伤辅助 |
| 6 | 换 **Vine Arrow** 做主清图；Poisonburst 留作补毒 |
| 10+ | 加一个单体技能打精英 |

### 2.3 天赋（前 20 点）
- 优先：**中毒幅度 / 混沌伤害 / 持续伤害 / 技能速度 / 生命**；
- **不要找**：中毒几率、穿刺几率、暴击几率 —— `[原文]` 1.0 已从天赋树移除；
- 路过的 **Dex 小点**顺手拿（弓需求 Dex）。

### 2.4 升华：Act 1 拿不到，Act 2 才开
`[已验证·0.5.5 机制库]` 升华点来自 **Trial of the Sekhemas** 与 **Trial of Chaos**，**没有 Labyrinth**；8 点 = 4 组 ×2。

**Act 1 不用管升华**——第一个 Djinn Barya（`drop lvl 24`）来自 **Act 2 的 Balbala 任务线**（Traitor's Passage）。所以正确说法是：**Act 2 打 Sekhemas 第 1 层，拿第 1 组 2 点。**

> ⚠️ 本机 `poe2_inspect_ascendancy("Assassin")` 返回 `POE2_NOT_FOUND`（0.5.5 树里没有 Shadow），**1.0 补丁对 Assassin 只写了"新增"，零个节点文本**。节点只能开服后在游戏内读。
> 另：`poe2-shadow-1.0-assassin-tree-analysis.md` 已更正为"该截图是 PoE1 3.27/3.28"，**不能作为 PoE2 配点依据**。

**只拿这 2 点就停手，不要贪第 2 组**——原因见 §3.3。

---

## 3. Act 2（15–30 级）：补抗性 + 换武器基底

### 3.1 必做
- **抗性**：1.0 终局有 6 张"可失败地图"，抗性不足代价比 0.5.x 更狠；Act 2 开始把三抗往 40%+ 堆。
- **武器**：换**高攻速弓**（毒不看单发大伤，看每秒命中次数）。
- **辅助**：`[原文]` **Poison I / II / III 已不可获得**（"Can no longer be obtained"）。

### 3.2 关键提醒（这是 1.0 毒流最大的变化）
> `[原文]`：**"The Passive Skill Tree, Corrupted base type modifiers and Jewels no longer grant chance to Poison."**
> 再加上 Poison I–III 下架 → **中毒几率只能来自技能本体**（Poisonburst Arrow / Vine Arrow 自带），或来自尚未公布的升华/新辅助。
> **开服第一件要确认的事**：Viper Strike / Cobra Lash / Poison Trap 这些 1.0 新毒技能，**自带多少中毒几率**。

### 3.3 升华节奏：为什么 Act 2 只拿 2 点

**这是本章最重要的一节。**

#### 为什么不能一次拿完

0.5.5 机制库对 Sekhemas 的定义（原文）：

> "Maximum Honour in Trial of the Sekhemas scales from your **combined Life + Energy Shield pool** (mitigated by Armour, Evasion, Block, and **capped 75% Honour Resistance on Relics**)."

翻成开荒语言：

| 因素 | Act 2 现实 | 后果 |
|---|---|---|
| Honour 池 = 生命 + ES | 25 级 Shadow 约 **600–800** | 池子极小 |
| Honour 抗性来自**遗物** | **第一次跑 = 0 遗物 = 0% 抗性** | 每一下全额扣 Honour |
| 减伤靠护甲/闪避/格挡 | Shadow 前期闪避低、无格挡 | 几乎裸奔 |
| 楼层越深怪越强 | 第 2 层开始出 Affliction | 一个「你无法闪避」就废 |

**关键：Honour 不是生命，是独立被消耗的池子。** 你血满的时候 Honour 已经掉光了——这是低等级跑 Sekhemas 最反直觉的地方。

#### 1.0 没有下调这个难度

grep 整份 1.0 补丁，**唯一与 Sekhemas 相关的改动**是：

> "Rattlecage, the Earthbreaker in The Trial of the Sekhemas now drops an **Uncut Spirit Gem** the first time it is defeated."

→ 这是**奖励加强**，不是难度下调。0.5.x 的 Honour 数学在 1.0 完全成立。

#### 三段式节奏（推荐）

| 阶段 | 做什么 | 拿多少点 |
|---|---|---|
| **Act 2**（Djinn Barya，`drop lvl 24`，Balbala 任务线） | Sekhemas **第 1 层** | **+2** |
| **Act 3**（Chimeral Wetlands） | **Trial of Chaos 4 房间** ← **无 Honour 条** | **+2** |
| **Act 4 / 终局** | Sekhemas 深层 / Chaos 7–10 房 | 剩余 4 点 |

**为什么 Act 3 的 Trial of Chaos 更友好**（0.5.5 原文）：

> "adds 1 chosen Ultimatum modifier per room with **NO Honour bar** — instead you must survive raw monster damage and **7-stack Ruin** failure."

→ **没有 Honour 池**，只有「7 层 Ruin 即失败」。对低等级角色，**能吃几下、能跑能躲** 就够，比 Honour 那种"血满但池空"的机制宽容得多。

#### 什么情况下可以在 Act 2 硬上第 2 组

只有一种：**你已经刷出 2–3 个遗物**。

1. 第一次跑第 1 层（拿 2 点）→ 顺带掉几个遗物；
2. 把遗物的 **Honour 抗性堆到 50%+**（0.5.5 上限 75%，深层可到 90%）；
3. 再回去打第 2 层。

**没遗物就别去。这不是操作问题，是数学问题。**

#### Assassin 的取舍（不预设节点）

**Act 2 拿 2 点后，按实装节点挑一个"立刻改善战役"的，然后停手。** 挑选优先级（开服读节点时用）：

1. **有没有"任意伤害可中毒 / 补中毒几率"类节点** → 有就第一个点，它解决 1.0「天赋树已无中毒几率」的根本问题，价值最高；
2. 没有的话，选**防御类**（免疫伤害性异常 / 物理 Recoup / 闪避转化）——因为你此时只有 600 血；
3. 再没有，选**任何无条件的持续伤害/混沌增伤**。

**为什么不急着拿第 2 组**：你此刻毒伤基数很低，任何乘算节点（如"中毒时长 +X%"、"暴击毒 +X% more"）的**绝对收益都很小**，而多跑一次 Sekhemas 要付出 20 分钟 + 死亡风险。等到 Act 3 打完 Trial of Chaos 时，你的毒伤基数、Spirit（Ignagduk +30）、装备都已到位，第 2 组的边际收益才真正显现。

---

## 4. Act 3（30–45 级）：拿 Spirit，开始挂 Herald

### 4.1 必拿的两个 Spirit 奖励 `[0.5.5 已验证]`
| 地点 | 任务 | 奖励 |
|---|---|---|
| Act 1 Freythorn | King In The Mists | **+30 Spirit** |
| Act 3 Azak Bog | Ignagduk | **+30 Spirit** |

### 4.2 Spirit 怎么花
- **Herald of Plague**（Spirit / Uncut Tier 8，"荒芜之捷"）→ 毒扩散；
- 或 **Plague Bearer**（Spirit / Tier 4，"瘟疫使者"）→ 储毒爆发。
  - `[原文]` 1.0：Plague Bearer 储存率 4%→**6%**，但**伤害不再吃伤害修正**（因为已基于被修正过一次的毒伤）。
- ⚠️ 两者都要 Spirit，**这就是不能点 Embrace the Night 的原因**。

### 4.3 天赋（30–45 点）
- 继续堆 **中毒幅度 / 混沌 DoT**；
- 补 **生命 + 闪避**（Shadow 是 Dex/Int 混合，靠闪避 + 生命，不靠护甲）；
- **Withered 来源**：`[原文]` 1.0 Withered 从"5% 混沌伤害承受"改为 **"5% 持续伤害承受"**，叠 10 层 → 毒流吃满，有来源必拿。

### 4.4 升华第 2 组：Trial of Chaos 实战要点

`[0.5.5 已验证]` **Inscribed Ultimatum**（`drop lvl 1`）分 **4 / 7 / 10 房**三档。开荒选 **4 房**即可拿 2 点。

**唯一会瞬间失败的机制**（原文）：

> "**Stalking Ruin**（Shade inflicts Ruin; **7 stacks = instant Trial failure** regardless of EHP）"

→ 这不是"伤害不够"，是"**7 层即死**"。应对：

| 做法 | 原因 |
|---|---|
| **看到 Stalking Ruin 就换一个 Ultimatum** | 7 层失败与血量无关，堆 EHP 无用 |
| 优先选"怪物 +伤害/-生命"类词缀 | 纯数值压力，毒流能靠走位化解 |
| **避开 Tier-3 竞技场词缀** | 10 房才需要，4 房没必要冒险 |
| 带满 **6 Charm** 再进 | 1.0 Charm 上限 3→6，这是最便宜的容错 |

**为什么 4 房比 Sekhemas 第 2 层好**：没有 Honour 池 → 你的 600 血就是真实血量，能喝药、能靠闪避、能打完回血；而 Sekhemas 的 Honour 掉了不回来。

---

## 5. Act 4（45–60 级）：天赋成型

### 5.1 目标
- 三抗 **75%**；生命 **2000+**（Shadow 靠闪避 + 生命，别指望护甲）；毒 DPS 能稳定清蓝怪群。

### 5.2 装备优先级
| 部位 | 要什么 |
|---|---|
| 武器 | **高攻速弓**（或转匕首，见 §7） |
| 箭袋 | 攻速 / 中毒幅度 / 生命（`[原文]` 1.0：Toxic Quiver implicit 从"20–30% 中毒几率"改为 **15–25% 中毒幅度**） |
| 手套 | 生命 / 抗性（`[原文]` 1.0 手套**新增可出暴击几率**，但开荒不用） |
| 腰带 | **Charm 位**（`[原文]` 上限 3→6，腰带 implicit +1~2）→ 早期就能塞 2–3 个护符 |
| 戒指 | 混沌/元素伤害（`[原文]` T1 提到 35–40%）、生命、抗性 |
| 鞋子 | 移速（30%+） |

### 5.3 升华第 3–4 组（6–8 点）
**等实装。** 取舍原则：1.0 环境下优先"免疫伤害型异常"类防御节点（因为 **毒绕过 ES 直击生命**，`energy_shield_chaos_2x_and_bleed_poison_bypass` 已核）。

---

## 6. Act 5–6（60–70 级）：1.0 新内容

`[原文]` 1.0 新增 Act 5–6（24+ 区域、18 个新 Unique Boss）。

**开荒注意**：
- 新章节 Unique Boss 数值未知，**带满 6 个护符再进**；
- `[原文]` **Corrupted Blood 重做**：受伤时额外掉血并翻倍 → Act 5–6 若有 CB 怪，**别硬吃**；
- `[原文]` **Companion 复活 15s**（非 Companion 7.5s）→ 别指望宠物扛。

---

## 7. 什么时候转"暴击"（核心决策点）

### 7.1 转职条件
1. 拿到 **高基础暴击匕首**（`[原文]` 1.0 新增 20+ 匕首基底）；
2. 有 **手套暴击几率**词缀（`[原文]` 1.0 手套新增，同时**暴击伤害不能再 roll 在手套上**）；
3. **确认 Assassin 实装节点里有暴击率来源** —— 这一条开服前无法回答。

### 7.2 1.0 暴击率的真实来源（已用补丁原文核过）
| 来源 | 原文 |
|---|---|
| 武器**本地 %** 暴击 | "Critical Hit Chance modifiers on Martial Weapons now grant increased **local** Critical Hit Chance for the weapon, with the **tier 1 value being 57–66% increased** was +4.41–5%" |
| 手套暴击率 | "Critical Hit Chance modifiers can now roll on Gloves." |
| **Critical Weakness** | "+1% to Critical Hit Chance was +1% to base Critical Hit Chance, so it is **no longer affected by the Hit's percentage Critical Hit Chance modifiers**. The default duration is now **8 seconds** was 4 seconds, and it now **stacks up to 10 times** was 20." |

→ 关键：Critical Weakness 改成了**非基础暴击率**，所以在"暴击率百分比来源被删光"的 1.0 里，这 **+10%（满 10 层）反而是不会被稀释的硬加成**。

### 7.3 为什么是匕首而不是弓
`[原文]` 武器暴击词缀改为本地 % → **基础暴击越高的底子，吃词缀收益越大**。本机数据：匕首 Kris Knife 基础暴击 **15%**（`poe2_inspect_base` 已核，`critical_strike_chance=1500`），远高于弓的 5–6.7% 区间。

> 注意：**不要把 PoE1 的匕首基础暴击（8–9%）套到 PoE2 上**，两代数值不同。

---

## 8. 开荒期 10 条铁律

1. **中毒几率只能靠技能本体**（Poison I–III 已下架，天赋树/珠宝/腐化基底已无中毒几率）。
2. **不点 Embrace the Night**（Spirit=0，Herald/Plague Bearer 全废）。
3. **不在天赋树找暴击几率/穿刺几率**（1.0 已删/移除）。
4. **优先攻速**（毒伤看命中次数，不看单发大伤）。
5. **Charm 上限 6**：早期就塞满抗性/免晕/移速护符，性价比高于堆血量。
6. `[原文]` **Flask 天赋改为固定时长生效，数值约 ×2~2.5** → 药剂流开荒很顺。
7. **6 张可失败地图**（Jade Isles / Sacred Reservoir / Derelict Mansion / Sealed Vault / Patriarch Halls / Matriarch Halls）：进图前确认抗性与生命。
8. `[原文]` **双手武器被削**（相对单手 1.4x→1.3x，附加伤害词缀再 -9%）→ 开荒别碰双手弓。
9. `[原文]` **Withered 现在增伤所有 DoT**（不再只是混沌）→ 有来源就拿。
10. **升华开服再点**，别按 PoE1 节点名提前规划。

---

## 9. 需要开服验证的 8 件事

- [ ] **Assassin 与 Infiltrator 的实际节点文本**（1.0 补丁零公布）。
- [ ] 1.0 新毒技能（Viper Strike / Cobra Lash / Poison Trap / Pestilent Volley）的**自带中毒几率**是多少？
- [ ] 1.0 新辅助里有没有"任意伤害可中毒"或"补中毒几率"的？
- [ ] Assassin 是否提供暴击率来源（决定 §7 转职时点）。
- [ ] `poe2_inspect_ascendancy("Assassin")` 在数据同步到 1.0 后是否可用。
- [ ] 新章节 Unique Boss 的实际伤害量级。
- [ ] Corrupted Blood 重做后的实际致死阈值。
- [ ] 1.0 新增暗金（Fell Shadow / Nightstep / Reach of Night / Greenfang / Bluetongue / Death's Hand 等）的实际词缀——**目前只有名字**。

---

## 10. 一页速查

```
起手：Poisonburst Arrow(1级) → Vine Arrow(6级)
升华：Act2 Sekhemas 1层(+2) → Act3 Trial of Chaos 4房(+2) → 深层补满
      ⚠ Act2 别硬上第2组：没遗物=0% Honour抗性，池子只有600-800
天赋：中毒幅度 > 混沌DoT > 攻速 > 生命/闪避；不碰暴击/穿刺几率
Spirit：Act1 Freythorn(+30) + Act3 Azak Bog(+30) → Herald of Plague / Plague Bearer
装备：高攻速弓 + Charm位腰带 + 三抗 + 移速鞋
转暴击：高基础暴击匕首 + 手套暴击率 + 确认升华有暴击率来源
禁点：Embrace the Night / Withering Collapse(若走DoT)
禁猜：1.0 零公布 Assassin 节点，任何"节点名"都别信（含 PoE1 3.27 图）
```
