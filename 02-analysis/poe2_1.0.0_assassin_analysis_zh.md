# 刺客（Assassin）独立深度分析 · PoE2 1.0

> **数据来源与置信度**
> - 1.0 官方 Patch Notes 正文（news/683）
> - 公告内嵌 4 张升华天赋图 → Tesseract OCR 提取
> - **poe2db 1.0.0 版本页交叉验证**（Killstreak / Scapegoat / Dart Traps / Nightmare / Ambushing / Shade 关键词页）
> - 标注 `[已核实]` = OCR 与 poe2db 双向一致；`[OCR]` = 仅图源；`[推算]` = 本人基于规则的数值推导

---

## 一、刺客的定位

**一句话**：刺客是 1.0 的**多资源滚雪球型近战刺客**——用「暗影分身复制攻击」放大单体，用「连杀层数」放大清图，用「潜行全偏斜」撑住生存。它的强度曲线完全取决于**能否维持节奏**。

**基础盘**

| 项目 | 数值 |
|---|---|
| 力量/敏捷/智力 | 7 / 11 / 11 |
| 主武器 | 匕首 |
| 核心资源 | Killstreak、Reaper's Touch、Darkness、Shadowcloak、Shade、Glory |
| 资源数量 | **6 套**（全职业最多） |
| 衰减惩罚 | Killstreak 8 秒、Reaper's Touch 10 秒 |

---

## 二、核心引擎：Shade（暗影分身）

这是理解刺客的**第一性原理**，先讲它，因为几乎所有技能都为它服务。

### 2.1 Shade 的权威规则 `[已核实·poe2db 关键词页]`

> Shades are spectral clones of you. Enemies cannot distinguish between you and your Shades, and will target a Shade as if it were you.
> Shades cannot move and will not act on their own, but **Ambushing with a Melee Attack will cause your Shades to also perform that Attack if they are in range of a target**.
> When a Shade performs your Skill, their portion deals **50% less damage**, but is otherwise identical to the portion you perform and is **part of the same Skill use**. Any damage dealt is dealt by **you, not the Shade**.
> Shades have a default duration of **6 seconds**. You have a default Shade Limit of **3**.

### 2.2 三条必须吃透的推论

**推论 1：Shade 是「伤害乘区」，不是「召唤物」**

| Shade 数量 | 近战伏击总伤害 |
|---|---|
| 0 | 100% |
| 1 | 150% |
| 2 | 200% |
| **3（上限）** | **250%** |

每多一个 Shade，伏击近战攻击就 +50% 伤害。三个 Shade 铺满 = **2.5 倍**。

**推论 2：伤害归属玩家 → 所有词缀、暴击、异常全部吃满**

> "Any damage dealt is dealt by you, not the Shade."

这意味着 Shade 复制的那 50% 伤害：
- 吃你的暴击率/暴伤
- 吃你的中毒/点燃/穿刺幅度
- 吃你的「击中时」触发
- **会给你叠 Killstreak、叠 Reaper's Touch、触发 Engulf in Darkness 的黑暗残响（Darkness Remnant）**

这是 1.0 中最强的伤害倍增机制之一，因为它**不是一个独立的低配分身，而是同一次技能使用的延伸**。

**推论 3：Shade 不移动 → 必须「投放」**

Shade 不能走。所以你必须用技能把它**生成在目标附近**：
- `Shadow Assault` 第三击（终结打击）→ 生成的 Shade **dash 穿过敌人**，同时**将场上所有已存在的其他 Shade 全部传送到目标位置并重复冲刺**（自带一键聚拢投放，大幅降低手动摆位难度）
- `Shroud` → 在前一个位置生成（需要你先冲到目标旁）
- `Duplicity` → 在你原本位置生成，然后你传送到敌人背后（Shade 会留在原地，需注意位置）
- `Into The Shadows` / `Bloodstalker` → 在附近生成

**这是刺客操作难度的真正来源**：不是资源管理，而是**每 6 秒内要把 3 个 Shade 摆到目标附近，然后打出伏击**。

### 2.3 Shade 生成器全表 `[已核实]`

| 技能 | Shade 生命 | 触发方式 | 冷却 |
|---|---|---|---|
| Into The Shadows | **1433** | 受到命中自动触发 | 8.00s |
| Shroud | — | 主动位移 + 进入潜行 | 7.00s |
| Shadow Assault | **641** | 第三击（终结打击） | — |
| Shadow Extraction | **64% 最大生命** | 命中被 Engulf 的敌人 | — |
| Duplicity | **327** | 格挡/被击时 | — |
| Bloodstalker | **1433** | 主动进入潜行 | 9.00s |

> **关键**：`Shadow Extraction` 的 Shade 生命是「你最大生命的 64%」——这是唯一随角色成长的 Shade，在高生命构筑下远超前几个固定值。

---

## 三、Ambush（伏击）：所有爆发的前提

### 3.1 定义 `[已核实·poe2db 关键词页]`

> An Attack is **Ambushing** if it is used while you are in **Stealth** and **causes you to break Stealth**. Channelling Skills cannot Ambush.

三条硬性条件：
1. 必须在**潜行中**使用
2. 这次攻击**必须打破潜行**
3. **引导技能无法伏击**

### 3.2 各技能的伏击专属效果 `[已核实]`

| 技能 | 伏击时额外效果 |
|---|---|
| **Blade of Night** | **40% more 攻击速度**，冲刺到目标并命中宽幅范围内所有敌人 |
| **Viper Strike** | 使接下来 **3 次近战攻击**在首次命中时触发 Virulent Burst |
| **Shadow Assault** | 立即冲刺并**直接打出终结打击** |
| **Whirling Blades** | 按**消耗的每点 Darkness 额外发射 1 个投射物** |
| **Ethereal Knives** | 从潜行使用**不打破潜行**（特例！），改为发射更密集的幽魂匕首 |
| **Detonate** | **从潜行中使用时**，所有引爆都视为伏击，并获得 Darkness 增伤加成 |
| **Duplicity** | 被击时传送到敌人背后并在原位置留 Shade |

**注意 Ethereal Knives 是唯一「不破潜行」的伏击**——这意味着它可以**连续伏击**，是唯一能在一轮潜行内打出多次伏击的技能。

### 3.3 进入潜行的全部途径

| 途径 | 来源 |
|---|---|
| Into The Shadows | 受到命中自动触发（8s CD） |
| Bloodstalker | 主动（9s CD） |
| Shroud | 主动位移（7s CD） |
| Duplicity | 被击时传送后进入 |
| **Eclipse** | **所有攻击都视为从潜行发动**（核心！） |

---

## 四、Darkness 经济系统

这是刺客的**爆发货币**。

### 4.1 基础规则 `[已核实]`

| 项目 | 数值 |
|---|---|
| 默认上限 | **50**（已按高清原图人工校对，修正 OCR 误识的 `30`） |
| 自然回复 | **1 点/秒**（来自 Dark Fortune；已修正 OCR 误识的 `3 点/秒`） |
| 与 Rage 互斥 | 有 Rage 时获得 Darkness 会掉 Rage，反之亦然 |

### 4.2 获取途径 `[已核实]`

| 来源 | 数量 |
|---|---|
| 自然回复 | 1/秒（**满 50 需 50 秒**） |
| Engulf in Darkness 爆炸留下的黑暗残响（Darkness Remnant） | **5 点/个** |
| Impale 被 Engulf 的敌人 | **+1 点** |
| **Grim Bargain**（60 Spirit 持续增益） | **暴击时 +5 点** |

### 4.3 消耗途径

**1. Dark Fortune（进攻消耗）** `[OCR]`
> 伏击攻击消耗你**全部** Darkness，每点造成 **2% more 伤害**。

| Darkness 上限 | 满层伏击增伤 |
|---|---|
| 40 | +80% more |
| **50（默认）** | **+100% more** |
| 60 | +120% more |

**Grim Bargain** 还有一条：`Skills that consume Darkness count as consuming 10% increased amount of Darkness` `[已核实]`
→ 消耗 50 点算作消耗 **55 点** → 伏击增伤 **110% more**。

**2. Cloak of Darkness（防御转化，14 阶 / 60 Spirit 持续增益）** `[已核实]`
> 激活期间，你消耗的任何 Darkness 都会转化为 **守护（Guard）**，每消耗 1 点获得 **10 点守护**（持续 4 秒）。

→ 满层 50 点伏击可直接转化 **500 点守护**（含 Grim Bargain 算作 55 点 → **550 点守护**）；配合 `Eclipse` 期间「每次攻击视为消耗满额 Darkness」的机制，可在爆发窗口内高频刷新守护值，直接补齐刺客抗单次重击的生存短板。

### 4.4 Eclipse：把伏击变成常态 `[已核实]`

**Eclipse**（13 阶 / 技能等级 13，57 魔力，0.75s 施法）
> 通过获得 Darkness 来积累 Glory。Glory 满时，你可以向 Prospero 求助，**将你的 Shades 束缚于你的意志**。
> 技能持续期间，**你的每一次攻击都视为从潜行发动**，且**你的 Shades 不会过期**。
> 然而，你的 Darkness 会**以递增的速率流失**，耗尽时技能结束。

| 参数 | 数值 |
|---|---|
| 需求 | 100 Glory |
| 前 4 秒 | 不消耗 |
| 第 4 秒起 | 6 点/秒，每秒递增 **40%** |

**流失模拟** `[推算]`：

| 秒 | 消耗速率 | 剩余（上限 50，含 1/秒回复） |
|---|---|---|
| 4 | 6.0/s | 45.0 |
| 5 | 8.4/s | 37.6 |
| 6 | 11.76/s | 26.8 |
| 7 | 16.46/s | 11.4 |
| 8 | 23.05/s | 0 |

**结论**：默认 **50** 上限下，Eclipse 基础有效窗口约 **8.3–8.5 秒**（前 4 秒免扣，第 5 秒起加速流失；不计回复约 8.3 秒，含 1/秒自然回复约 8.5 秒，若叠加 `Grim Bargain` 暴击回黑暗则更长）。因为后段消耗是指数增长的，堆更高上限的收益会递减。

### 4.5 Eclipse 的真实价值 `[推算]`

Eclipse 描述里有一句极关键的话：

> Attacks count as being used from Stealth **and expending maximum Darkness**

这意味着 Eclipse 期间：
- 每次攻击都是伏击 → 每次都触发 Dark Fortune
- 每次攻击都**视为消耗满值 Darkness** → 每次都吃满 **100% more**（默认 50 上限 × 2%；含 Grim Bargain 则 110%）
- 且**不需要真的扣 Darkness**（真实扣除来自 Eclipse 自身的时间轴）

**所以 Eclipse = 基础约 8.3 秒内「无限次满额伏击」**。

配合 Shade 体系：

```
Eclipse 激活（基础约 8.3 秒窗口，含自然回复约 8.5 秒）
  ├─ 每次近战攻击都算伏击 → 3 个 Shade 全部复制（2.5 倍伤害）
  ├─ 每次攻击吃满 Dark Fortune（100-110% more）
  ├─ Shade 不会过期（不用重新投放）
  └─ 窗口内可以打出 N 次满额伏击
```

这是刺客**唯一的高强度爆发窗口**，也是它区别于「持续输出职业」的核心设计。

---

## 五、Killstreak：清图雪球

### 5.1 完整里程碑 `[已核实·poe2db 与 OCR 双向一致]`

> 每击杀 1 点怪物 Power 得 1 层。里程碑奖励**在每个区域内永久保留**。若 **8 秒**未击杀敌人，Killstreak 重置到**你已获得的最高里程碑**。

| 层数 | 效果 |
|---|---|
| **25** | **15% more 闪避与能量护盾** |
| 60 | 获得 20 层 Reaper's Touch（每区域一次） |
| 100 | 造成开场重击时获得 5 点生命 |
| 150 | **你气场内的敌人被「闹鬼」（Haunted）** |
| 250 | 8% 提高技能速度 |
| 400 | 击杀时**威吓（Intimidate）**你气场内的敌人 |
| 600 | 每秒 +5% 暴击率，最多 +40%，**暴击后重置** |
| 800 | 50% 提高开场重击阈值 |
| **1000** | **对传奇敌人获得终结（Culling Strike，俗称斩杀），且终结阈值 +100%** |

### 5.2 关键设计：重置是「回到里程碑」而非「清零」

> "your Killstreak resets to the highest milestone you've achieved"

**这是刺客最重要的宽容机制**。你打到 600 层后，就算断 8 秒，也只是回到 600 层对应的状态，而不是从 0 开始。

实际含义：
- 打到 25 层后断档 → 仍保有 15% more 闪避/ES
- 打到 600 层后断档 → 仍保有「每秒 +5% 暴击率」的机制（但层数归位后需重新累积）
- 打到 1000 层后断档 → **永久保有对传奇终结（斩杀）**

**所以 1000 层是一个「一次性解锁」**——一旦达成过，整个区域内的 Boss 都吃终结。

### 5.3 里程碑的实战分层

| 层级 | 层数 | 达成难度 | 价值 |
|---|---|---|---|
| **保底层** | 25 | 极低（几波小怪） | 常驻 15% more 闪避+ES，性价比最高 |
| 资源层 | 60 | 低 | 20 层 Reaper's Touch，清图起飞 |
| 功能层 | 150 / 400 | 中 | Haunted / Intimidate，都是 10% 增伤类 |
| **暴击层** | 600 | 中高 | +40% 暴击率（需攒满，暴击后归零） |
| **终结层** | 1000 | 高 | 对 Boss 10% 血终结（斩杀），一次性解锁 |

### 5.4 600 层的真实用法 `[推算]`

> 每秒 +5% 暴击率，上限 +40%，**暴击后重置**

这不是「常驻 +40% 暴击」，而是：
- 停手 **8 秒** 攒满 40%
- 打出一发**必定暴击**的技能
- 归零，重新攒

**最优解**：把它当成「每隔 8 秒一次的保证暴击」。配合：
- 高暴伤装备（暴击伤害加成在 1.0 里被加强，手套改出暴击率）
- **Assassin's Mark 的 10 层暴击弱点**
- 单发高倍率技能（`Shadow Assault` 终结打击 177%、`Viper Strike` 164%）

### 5.5 1000 层的终结（Culling Strike）计算 `[推算]`

PoE2 基础终结阈值（poe2brain 实测口径）：

| 怪物稀有度 | 基础终结阈值 |
|---|---|
| 普通 | 35% |
| 魔法 | 20% |
| 稀有 | 10% |
| **传奇** | **5%** |

Killstreak 1000：`Culling Strike against Unique Enemies, with 100% increased Culling Strike Threshold`

→ 传奇终结阈值 5% × (1 + 100%) = **10%**

**这是 1.0 中极少数能对巅峰 Boss 生效的终结来源**。10% 血直接处决，等价于跳过 Boss 最后 10% 的血量——对高血量 Boss 是实打实的 DPS 提升。

---

## 六、Reaper's Touch：清图处决器

### 6.1 规则 `[OCR]`

> 你可拥有最多 **100** 层。每击杀一个稀有或传奇敌人，按其 Power 获得 1 层。
> 命中普通或魔法目标时，若可能则消耗 1 层，使该次命中获得**终结（Culling Strike）效果与无限终结阈值**。
> 若 **10 秒**内未获得任何层数，则失去全部。

**另一条被动效果**：该节点还提供**对 Unique（传奇）敌人 15% more 伤害**——不需要任何层数即可生效。
这是刺客在 Boss 战里少数**不依赖资源**的固定增伤。

### 6.2 「无限终结阈值」的含义 `[推算]`

普通终结有阈值限制（普通怪 35%）。「无限阈值」= **无视血量百分比，命中即处决**。

实际手感：
1. 击杀 1 个稀有怪（Power 通常 5-10）→ 得 5-10 层
2. 接下来 5-10 次对普通/魔法怪的命中 = **必定秒杀**
3. 继续找下一个稀有怪续层

### 6.3 致命缺陷

**10 秒衰减 + 只从稀有/传奇获取** = 这个资源在 **Boss 战中完全不可用**。

刺客在纯 Boss 战（如巅峰 Boss）里，Reaper's Touch 永远是 0 层。这决定了刺客的定位是**清图职业**，不是 Boss 杀手。

---

## 七、暴击体系：1.0 的隐藏赢家

### 7.1 1.0 对暴击的系统性收紧

| 改动 | 影响 |
|---|---|
| 天赋树**移除几乎所有「增加暴击率」来源** | 全职业暴击率来源枯竭 |
| **Critical Weakness 改为 +1% 总暴击率**（不再被暴击率%放大），上限 10 层 | 暴击弱点从「乘算」变「加算」 |
| 武器暴击词缀改为**本地暴击率**（T1 57-66%） | 需要重新评估武器 |
| **手套不再能出暴击伤害，改为可出暴击率** | 暴伤来源减少 |
| **珠宝不再出暴击率** | 又少一个来源 |

### 7.2 刺客为何免疫这次削弱

| 暴击来源 | 数值 | 是否在天赋树上 |
|---|---|---|
| Assassin's Mark（10 层暴击弱点） | **+10% 总暴击率 × 1.42 幅度 = 约 +14.2%** | ❌ 升华自带 |
| Killstreak 600 | **+40% 暴击率** | ❌ 升华自带 |
| Stolen Sight（渗透者） | +30% 提高暴击率（+20% more 命中 / +20% more 闪避） | ❌ 升华自带 |
| 手套暴击率词缀 | 可出 | ✅ 装备 |

**结论**：当所有职业的暴击率来源被删光时，刺客的暴击率供给**全部来自升华**，完全不受影响。这是 1.0 中暗影最被低估的结构性优势。

### 7.3 Assassin's Mark 详解 `[OCR]`

**Assassin's Mark**（升华赋予技能等级 18 / 需求 78 级，59 魔力，冷却 1.00s，使用 0.50s）
- 标记目标，使其更易被**定身（Immobilised）**
- 定身标记目标时**激活标记**：施加 **10 层暴击弱点，幅度 +42%**，并消耗标记
- 标记持续 **4 秒**，同时只能有 1 个标记目标
- 对标记目标的命中 **+34% 定身累积**
- 品质：+0-20% 定身累积

**关键联动**：1.0 改动「冻结（Freeze）/ 钉刺（Pin）可多次消耗」（稀有 2 次、传奇 3 次）→ 意味着**定身（Immobilised）类效果可以反复触发**，Assassin's Mark 的激活频率随之提升。

---

## 八、生存体系

### 8.1 三层防御

**第一层：潜行全偏斜** `[OCR]`
- `Elusive Shade`：潜行期间**偏斜所有命中**
- `Veil of Night`：**被偏斜的命中不会打破潜行**

PoE2 偏斜基础减免 **40%** 命中伤害、上限 **95% 偏斜几率**，且**独立于闪避、对攻击与法术同时生效**（poe2brain 0.5.5 口径）。

这个循环是：被打 → 触发 Into The Shadows → 进潜行 → 偏斜所有命中 → 偏斜不破潜行 → **只要持续被打就一直潜行+全偏斜**。

**第二层：Shadowcloak 点减伤** `[OCR]`
- 无限持续的可叠加增益
- 每层使受到的**命中前物理伤害 -1**
- 失去层数 = 被减免的伤害量
- **黑暗残响（Darkness Remnant）每个额外 +5 层**
- 黑暗再生来自同节点 Dark Fortune（**1 点/秒**，已修正 OCR 误识的 `3 点/秒`）

这是「点防御」：对高频小额物理伤害极强，对单次大额物理伤害几乎无用。属于**清图续航**而非 Boss 抗性。

**第三层：Killstreak 25 层**
- 常驻 **15% more 闪避与能量护盾**
- 门槛极低，等于白送

**第四层：Cloak of Darkness 守护（Guard）护盾** `[已核实]`
- 保留 60 Spirit 激活后，每消耗 1 点 Darkness 获得 **10 点守护**（持续 4 秒），不受 `Shadowcloak`「仅限物理」的限制，可同时吸收物理与元素/混沌重击。
- 满额 50 Darkness 伏击一次即可提供 **500~550 点守护**；若 `Eclipse` 爆发窗口（基础约 8.3 秒）内「视为消耗满额 Darkness（`count as expending`）」能触发 `Cloak of Darkness`（`Darkness that you consume`），则每次攻击均可高频刷新守护盾，是应对 Boss 单次大额伤害的核心手段（**⚠️ 触发风险提示**：按 GGG 词条惯例，「视为消耗」存在不触发「实际消耗」衍生事件的可能，需 1.0 开服实测；同时该技能与禁用 Spirit 的 `Embrace the Night` 基石互斥）。

### 8.2 生存短板

- **无护甲**（敏捷/智力基底，护甲来源少）
- **Shadowcloak 对 Boss 大额物理伤害无效**（需依赖 `Cloak of Darkness` 的守护值应对单次重击）
- **潜行链依赖「持续被打」**——如果 Boss 一击秒杀，潜行来不及触发
- **精神（Spirit）槽位紧张 / 互斥**：`Cloak of Darkness`（60）、`Grim Bargain`（60）、`Herald of Plague`（30）需权衡取舍，且与禁用精神的 `Embrace the Night` 基石完全互斥

---

## 九、Lethal Venom：毒专精

### 9.1 规则 `[OCR]`

- **你施加的中毒造成伤害快 30%**
- 无法对已中非坏死性中毒的目标施加非坏死性中毒
- **非坏死性中毒到期后，20% 几率以「坏死性中毒」形式再次施加，持续 20 秒且不可缩放**
- 毒气云同一目标同时只能有 1 层坏死性中毒

### 9.2 与 1.0 全局毒改动的叠加

| 1.0 改动 | 对刺客的增益 |
|---|---|
| 中毒基础持续 **2s → 4s** | 毒伤总量翻倍 |
| 新增 **Necrotic Poison**（不占层数上限） | 刺客是核心供给方 |
| **天赋树移除所有中毒来源** | 刺客从升华拿毒，相对优势扩大 |
| **Plague Bearer 施加坏死性中毒**，存储 4%→6% | 可叠二次爆发 |
| **Herald of Plague 扩散全部毒**（不再只扩散最强） | 清图毒扩散效率大增 |
| 毒气云改为单层坏死性中毒 | 与 Lethal Venom 的规则一致 |

### 9.3 毒系核心技能 `[已核实]`

**Viper Strike**（1 阶，164% 攻击伤害，85% 攻速）
- 命中施加中毒，**100% more 中毒幅度**
- 距离远时冲刺并**额外触发 Virulent Burst**
- **伏击时**使接下来 3 次近战攻击在首次命中时触发 Virulent Burst
- 双持时**两把武器分别命中**（25% less 伤害），且**该技能的中毒可同时多叠 1 层**

**Virulent Burst**：59% 攻击伤害，1.4m 范围，**200% more 中毒幅度**

→ Viper Strike 的毒幅度：本体 100% more + Burst 200% more = **极高层数**
→ 双持额外 +1 毒层上限

---

## 十、构筑方向

### 方案 A：Eclipse 爆发型（推荐）

**核心循环**
```
1. 用 Shadow Assault / Shroud 铺 3 个 Shade 到目标旁
2. 积累 Darkness（自然 1/s + 黑暗残响 5/个 + Grim Bargain 暴击 5）
3. Glory 满 100 → 开 Eclipse
4. 基础约 8.3 秒窗口内：每次近战攻击 = 伏击
   → 3 Shade 复制 = 2.5 倍
   → Dark Fortune 满额 = 100-110% more
   → Shade 不过期，无需重新投放
5. Eclipse 结束 → 重新铺 Shade + 攒 Darkness
```

**关键数值**：3 Shade 复制（`2.5x`）× 满 50 Darkness 的 Dark Fortune（`+100% more`，即 `2.0x`；含 Grim Bargain 为 `2.1x`）= **5.0 倍~5.25 倍**理论满额伤害乘区（即使按平均半槽 Darkness 折算亦有约 **3.75 倍**）

**装备重点**
- Darkness 上限（每点 +2% more，收益极高）
- 暴击伤害加成（手套已不能出，改从珠宝/武器/天赋找）
- 技能速度

**优势**：爆发窗口明确，伤害乘区极高
**风险**：Eclipse 基础窗口仅约 8.3 秒，窗口外是垃圾时间；Glory 100 需求意味着每轮爆发之间有较长准备期

### 方案 B：Killstreak 清图流

**核心**：Soul Collector + Reaper's Touch + 高攻速匕首
- 25 层保底 → 15% more 闪避/ES
- 60 层 → 20 层 Reaper's Touch → 无限终结（斩杀）滚雪球
- 1000 层 → 对 Boss 10% 终结（斩杀）

**优势**：清图速度天花板
**风险**：8 秒 / 10 秒双衰减，断档即崩

### 方案 C：毒匕首

**核心**：Lethal Venom + Viper Strike（双持）+ Plague Bearer + Herald of Plague
- 双持 Viper Strike：25% less 伤害，但 +1 毒层上限 + 两把武器分别命中
- 毒基础 4 秒 × 1.3 加速
- 20% 转化坏死性中毒（20 秒不可缩放）

**优势**：1.0 毒机制全面加强，刺客独占毒来源
**风险**：Embrace the Night 与 Herald of Plague 冲突

### 方案 D：Ethereal Knives 连续伏击

**核心**：Ethereal Knives（1 阶，12 投射物，250% more 穿刺幅度）
- **从潜行使用不打破潜行** → 唯一能连续伏击的技能
- 幽魂匕首不命中但施加**幽魂穿刺**（Spectral Impale）

**注意**：这条路线实际更偏渗透者（幽魂穿刺是渗透者升华），刺客用只能拿普通穿刺。

---

## 十一、刺客的强弱总结

| 维度 | 评级 | 依据 |
|---|---|---|
| **清图** | **S** | Killstreak 雪球 + Reaper's Touch 无限终结 |
| **单体爆发** | **A** | Eclipse 基础约 8.3 秒窗口 5.0~5.25 倍理论乘区 |
| **持续单体** | **C** | 窗口外资源枯竭，Reaper's Touch 归零 |
| **Boss 战** | **B-** | 仅靠 1000 层终结 + 标记暴击，无清图资源 |
| **生存** | **A-** | 潜行全偏斜链 + 25 层 15% more + Shadowcloak |
| **操作难度** | **极高** | 6 套资源 + Shade 投放位置 + 伏击时机 |
| **容错** | **低** | 8 秒 / 10 秒双衰减 |

### 刺客的设计意图

刺客是**「节奏型职业」**：所有强度都建立在「不停击杀」上。它的上限极高（清图时几乎无敌），但一旦进入纯单体、无小怪的环境（巅峰 Boss），资源全部枯竭，强度断崖式下跌。

**这是 1.0 最「爽」但也最「挑场景」的职业**。

---

## 十二、待确认项

1. **Darkness 上限的提升来源**——公告与 poe2db 均未列出刺客可用的 +最大 Darkness 天赋/装备。这直接决定 Eclipse 窗口长度与 Dark Fortune 增伤上限，是刺客最重要的未知数。
2. **Eclipse 的「expending maximum Darkness」是否真的不扣真实资源，以及能否触发 `Cloak of Darkness`**——若不扣真实资源，Eclipse 价值极高，否则约 8.3 秒窗口内只能打 1-2 次伏击；同时需实测「视为消耗」能否触发 `Cloak of Darkness` 的守护转化。
3. **Shade 复制是否触发「击中时」效果**（如中毒、穿刺）——poe2db 说「is part of the same Skill use」暗示会，但需实测。
4. **Soul Contracts / Prospero's Coins** 完整机制（公告仅两句话）。
5. **暗影主题 166 个天赋**的具体内容。
