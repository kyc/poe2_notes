# 刺客开荒轮椅指南 · PoE2 1.0

> **先说结论**：刺客能无痛开荒，但**必须放弃刺客那套复杂系统**。
> 你要的不是「玩刺客」，而是「用刺客的底子打一个最简单的东西」。
> 那个东西叫 **Viper Strike（毒蛇打击）**。
>
> 📌 **配套速查表与四象限导航**：
> - **一页速查卡**：开服双屏/打印对照一页流见 **[刺客 1.0 开荒技能与装备速查卡](poe2_1.0.0_assassin_leveling_cheatsheet_zh.md)**（含 1–65 级里程碑、商店检索正则与十大避坑表）。
> - **暗影四象限总控台**：横向对比「刺客 / 渗透者 × 毒匕首 / 陷阱」及开服分流决策见 **[暗影开荒四象限决策指南](poe2_1.0.0_shadow_leveling_matrix_zh.md)**。

---

## 零、先钉死一个关键规则：Tier ≠ 等级

poe2db 页面上 `Tier` 和 `Level` 是两个不同的东西，很容易看错。

### Uncut Gem Tier → 角色可用等级

| Tier | 角色等级 | Tier | 角色等级 |
|---|---|---|---|
| **1** | **1** | 8 | 26 |
| 2 | 1 | 9 | 31 |
| 3 | 6 | 10 | 36 |
| 4 | 10 | 11 | 41 |
| 5 | 14 | 12 | 46 |
| 6 | 18 | 13 | 52 |
| 7 | 22 | 14 | 58 |

**校验**（用已知正确的 poe2brain 数据反推）：
- Spark = Tier 1 → 角色 **1** 级 ✓
- Fireball = Tier 3 → 角色 **6** 级 ✓
- Gas Arrow = Tier 7 → 角色 **22** 级 ✓

poe2db 页面上写的 `Requires: Level 52` 是**该页面展示用的宝石等级（13 级）的角色需求**，不是技能解锁等级。

### 所以暗影技能的真实解锁表

| 等级 | 技能 |
|---|---|
| **1** | **Viper Strike**、Ethereal Knives、Shroud、Freezing Trap、Shrapnel Trap |
| 6 | Blade of Night、Pestilent Volley、Concussive Trap |
| 10 | Scrap Collector、**Plague Bearer** |
| 14 | Shadow Assault、Fire Trap |
| 22 | Poison Trap、Whirling Blades、Shadow Extraction |
| 26 | Grim Bargain |
| 31 | **Despair**、Duplicity、Detonate、Electrocution Trap |
| 41 | Contingency Plan、Null Trap、Blade Vortex |
| 52 | Cluster Trap、Eclipse、Nightmare ⚠️（poe2db 未收录，阶级待确认） |
| 58 | Cloak of Darkness |

**结论：Viper Strike 是 Tier 1，角色 1 级就能用。** 这是整个轮椅方案成立的前提。

---

## 一、轮椅核心：Viper Strike（毒蛇打击）

### 1.1 技能本体

| 项目 | 数值 |
|---|---|
| 解锁 | **Tier 1 / 角色 1 级** |
| 攻击伤害 | **164%**（1 阶技能里极高） |
| 攻击速度 | 85% 基础 |
| 魔力消耗 | 22（快照值；低等级面板待核） |
| 需求 | Dagger（匕首） |
| 标签 | Attack, AoE, Melee, Strike, **Trigger**, **Chaos** |

### 1.2 它自带了你需要的一切

```
Viper Strike
├─ 命中施加中毒                      ← 不需要找毒来源
├─ 100% more 中毒幅度                ← 毒直接翻倍
├─ 目标远时自动冲刺                  ← 自带位移
├─ 并额外触发 Virulent Burst         ← 自带 AoE
│    ├─ 59% 攻击伤害
│    ├─ 1.4 米范围
│    └─ 200% more 中毒幅度（59%/1.4m/200% 转引自 poe2db，工具快照未载，待核）
└─ 伏击时，接下来 3 次近战攻击
    首次命中额外触发 Virulent Burst  ← 额外爆发
```

**这就是轮椅的本质**：一个技能同时提供「位移 + 单体 + 群体 + 异常 + 爆发」，你不需要再拼第二套系统。

### 1.3 为什么它特别适合 1.0

1.0 把**天赋树上所有中毒来源删光了**（"更难施加但更强"）。这本来是对毒流的削弱——但 Viper Strike **自带中毒**，完全不受影响。

同时 1.0 白送了毒的最大红利：

| 1.0 改动 | 对 Viper Strike |
|---|---|
| **中毒基础持续 2 秒 → 4 秒** | **毒总伤害翻倍** |
| 新增坏死性中毒（不占层数上限） | 可额外叠一层 |
| **Plague Bearer 现在施加坏死性中毒**，存储 4%→6% | 中期可加装 |
| **Herald of Plague 扩散全部毒**（不再只扩散最强） | 清图毒扩散效率大增 |

---

## 二、Act 1-4 详细路线（1-52 级）

> **为什么单独写这一段**：1.0 对 Act 1-4 的内容基本没改动（只是移除了 Act 4 之后的 Interludes，改为新增 Act 5-6）。
> 所以 Act 1-4 的路线可以直接沿用已验证的成熟路径——这是**唯一有现成经验可循的部分**，值得写细。
>
> **数据来源与置信度**：
> - ✅ **任务奖励表**（16 天赋点 / 30% 抗性 / 60 精神）转引 poe2brain 同步的 `QuestRewards` 数据（源文件为 PoB2 数据，1.0 六幕结构待复核；表内 8 处×2=16 点算术无误），**中置信度**
> - ✅ **区域名**（Clearfell / Hunting Grounds / Oathm Farmlands / Freythorn / Ogham Manor 等）均可在 poe2brain 核实
> - ⚠️ **标有 ⚠️ 的区域**（Grelwood / Red Vale、Maraketh Wastes、Temple of Kopec）是**按常规路线推断**，
>   未逐一核实。实际推进顺序请以游戏内为准。

### 2.0 先看全局：Act 1-4 白送的东西

刺客开荒能不能顺，很大程度取决于**有没有把这些任务奖励拿全**。

#### 武器套天赋点（累计 **16 点**）

| 等级 | 区域 | 来源 | 奖励 |
|---|---|---|---|
| **10** | Hunting Grounds | Crowbell | +2 武器套天赋点 |
| **12** | Ogham Farmlands | Una's Lute | +2 武器套天赋点 |
| **25** | Keth | Kabala | +2 武器套天赋点 |
| **28** | Deshar | The Final Letter | +2 武器套天赋点 |
| **34** | Jungle Ruins | Mighty Silverfist | +2 武器套天赋点 |
| **44** | Aggorat | Blood Sacrifice | +2 武器套天赋点 |
| **51** | Isle Of Kin | Blind Beast | +2 武器套天赋点 |
| **51** | Trial Of The Ancestors | Hinekora | +2 武器套天赋点 |

> **武器套天赋点是独立的**，可以和主天赋树分开点（仅限武器/攻击/异常/诅咒等进攻与功能集群，不能点生命/抗性）。
> **零操作进阶白嫖（利用 0ms 自动切武器套）**：
> - **武器套 I（双持匕首）**：16 点全部投向 **中毒幅度 + 攻击速度 + 持续伤害**。
> - **武器套 II（副手可空置或任放一把带混沌/范围词缀的副手）**：16 点全部投向 **诅咒效果 + 诅咒范围 + 持续时间**，并在技能面板把 `Despair` 与 `Plague Bearer` 锁定为「仅使用武器套 II」。
> - 释放 `Despair` 时系统自动 0ms 切套吃满范围与减抗增效，下一秒按 `Viper Strike` 自动切回双匕首，操作按键完全不变。

#### 永久抗性（累计 **+30%**，三系各 10%）

| 等级 | 区域 | 来源 | 奖励 |
|---|---|---|---|
| **2** | Clearfell | Beira | **+10% 冰霜抗性** |
| **30** | Spires of Deshar | Sisters of Garukhan Shrine | **+10% 闪电抗性** |
| **37** | Jiquani's Machinarium | Blackjaw | **+10% 火焰抗性** |

> 1.0 暴露改成 **-30% 元素抗**，怪物降你抗更狠。这 30% 白送抗性必须拿。

#### 永久精神（累计 **+60**）

| 等级 | 区域 | 来源 | 奖励 |
|---|---|---|---|
| **11** | Freythorn | King In The Mists | **+30 精神** |
| **36** | Azak Bog | Ignagduk | **+30 精神** |

> 精神决定你能开几个光环。
> `Herald of Plague` 需要 **30 Spirit**（poe2brain 实测 `spirit_cost=30`）。
> `Plague Bearer` 属于 4 阶持续精神技能（数据库快照 `spirit_cost` 字段为空，不可断言为 0）——**精神占用开服看面板确认，暂按 ~30 精神预留**；若开服确认为 0 精神，36 级拿满 60 精神后可双开 `Herald of Plague`（30）+ 下列任一 30 精神光环；若实际占 30 精神，则在 60 精神阶段于 `Plague Bearer` 与下列光环间二选一（或装备补精神后再全开）：
> - **攻坚增伤向：`Withering Presence`（凋零光环，30 Spirit）**——自动对存在范围（Presence）内敌人周期性施加 `Withered`（每层枯萎增伤数值待核），开上它 Boss 战全自动挂满枯萎，还能为主技能腾出一个辅助孔。
> - **防猝死生存向：`Ghost Dance`（鬼舞，30 Spirit，1.0 已移入暗影技能页）**——受击时消耗鬼影按闪避值瞬间回复能量护盾，专治刺客生命池薄怕连续挨打；或选 **`Wind Dancer`（风舞者，30 Spirit）** 提高闪避并在受击时击退近战怪。

#### 永久生命 / 魔力

| 等级 | 区域 | 来源 | 奖励 |
|---|---|---|---|
| **15** | Ogham Manor | Candlemass | **+20 最大生命** |
| **51** | Eye of Hinekora | Silent Hall | **5% 最大魔力** |

#### 选择型奖励（刺客怎么选）

| 等级 | 区域 | 来源 | 选项 | **刺客推荐** |
|---|---|---|---|---|
| **26** | Valley of the Titans | Medallion | ①+1 护符槽 + 30% 护符充能；②+1 护符槽 + 30% 护符效果持续 | **①护符充能**（1.0 有 6 槽，充能更重要） |
| **35** | Venom Crypts | Venom Draught | ①25% 眩晕阈值；②30% 异常状态阈值；③25% 魔力再生 | **②异常阈值**（毒流怕被自己毒死/被异常打断） |
| **51** | Eye of Hinekora | Tribal Medicine | ①30% 护甲闪避护盾；②偏斜值 + ES 充能 | **②偏斜**（刺客是敏捷基底） |
| **51** | Abandoned Prison | Goddess of Justice | ①30% 生命药剂回复；②30% 魔力药剂回复 | **①生命药剂**（刺客生命薄） |
| **52** | Halls Of The Dead | Tawhoa's Test | ①+5 敏捷 ②+5% 闪电抗 | **①敏捷**（匕首需求敏捷） |
| **52** | Halls Of The Dead | Tasalio's Test | ①+5 智力 ②+5% 冰霜抗 | **①智力**（Viper Strike 需 51 智） |
| **52** | Halls Of The Dead | Ngamahu's Test | ①+5 力量 ②+5% 火焰抗 | **②火焰抗**（力量对刺客无用） |

---

### 2.1 Act 1（1-15 级）：只做一件事

#### 技能配置（按孔数演进：3 孔 → 4 孔 → 5 孔）

| 阶段 / 孔数 | 主技能 | 推荐辅助连线 | 核心增益说明 |
| :--- | :--- | :--- | :--- |
| **Act 1（3 孔）** | **Viper Strike** | **Deadly Poison I** + **Escalating Poison** | 1 级直接成型（+1 层毒 + 高额毒效） |
| **Act 2–3（4 孔，25 级起）** | **Viper Strike** | **Deadly Poison II** + **Escalating Poison** + **`Swift Affliction II`**（或刷图用 **`Bursting Plague`**） | 1.0 为 `Swift Affliction I/II` 新增 **30% more 伤害型异常幅度**；`Bursting Plague` 触发中毒尸爆清群 |
| **Act 4–6（5 孔）** | **Viper Strike** | **Deadly Poison II** + **Escalating Poison** + **`Swift Affliction II`** + **`Withering Touch`** | 1.0 移除 `Withering Touch` 原有 `25% less 伤害` 惩罚，双持 2 次命中自动叠满 10 层枯萎（+50% 承受持续伤害）；若已开 `Withering Presence` 光环，此孔可常驻 **`Bursting Plague`** |
| **紧急位移（1 级）** | **Shroud** | 无需辅助 | 7 秒瞬发位移打断攻击后摇 + 致盲 + 进潜行触发下一击伏击（致盲范围待核） |

**为什么选这几个核心辅助**：

- **Deadly Poison I / II**（Tier 1 / Tier 2 25 级）：降低命中伤害，大幅提高毒效果
  → poe2brain 抓到的数值为 `-25% 命中伤害 / +75% 毒效果`，但这两个字段在数据里标的是 **`Quality:` 前缀**，可能只是**品质加成**而非基础效果。**基础值需游戏内确认**。
  → 无论如何，Viper Strike 164% 攻击伤害足够高，即使命中伤害打折，毒的总收益仍然显著为正。
- **Escalating Poison**（Tier 1，1 级可用）：`额外施加 1 层毒，但毒持续时间 -20%`
  → 毒层数 +1。配合 4 秒基础持续，缩短 20% 后仍有 **3.2 秒**；工具字段另有 additional stacks 项，品质是否再 +1 待核。
- **Swift Affliction I / II**（Tier 1 / Tier 2 25 级，**1.0 史诗加强**）：1.0 补丁新增 **`30% more 伤害型异常状态幅度`**（与 `Lethal Venom` 的 30% 加速独立乘算）。
- **Withering Touch / Bursting Plague**（Tier 1 / Tier 2 25 级）：前者据称在 1.0 移除了 25% less 伤害惩罚（待核），配合双持高频命中叠枯萎；后者让中毒敌人死亡时产生范围瘟疫爆发，与 `Herald of Plague` 叠加清场。

#### 区域推进与关键节点

| 等级 | 区域 | 要做什么 |
|---|---|---|
| 1-2 | **Clearfell** | 拿 Viper Strike + 两个毒辅助；找 **Beira** 领 **+10% 冰霜抗** |
| 3-6 | **Grelwood / Red Vale** ⚠️ | 打 The Bloated Miller 等早期 Boss；**凑第二把匕首** |
| 6 | — | **Blade of Night** 解锁（Tier 3，可选 AoE 补充） |
| 10 | **Hunting Grounds** | 找 **Crowbell** 领 **+2 武器套天赋点** |
| 11 | **Freythorn** | 打 **King In The Mists**，领 **+30 精神** |
| 12 | **Ogham Farmlands** | 完成 **Una's Lute**，领 **+2 武器套天赋点** |
| 13-15 | **Ogham Manor / Ogham Village** | 打 **Count Geonor**（Act 1 Boss）；领 **Candlemass +20 最大生命** |

#### Act 1 重点

1. **凑两把匕首立刻双持**（Glass Shank 掉落等级 1，商人有卖；**海滩双持技巧（待验证）**：开局捡到第一把匕首后先**不要装备**，直接点「在检查点复活」即可再领一把，1 级原地双持）。
2. **分段做装纪律（参考 Lazy Exile & ZiggyD）**：Lv.1–4 不花通货；Lv.5 在 **Red Vale** 拿保底底子（`Crone Knife`）蜕变+增幅过渡；Lv.10 `Simple Dagger` 起可用 `Lesser Essence of Abrasion` 洗物理词缀；**通货囤到 Lv.16（Act 2 `Skinning Knife`）集中做装**（点金 4 词 → 崇高凑 6 词 → 工匠打孔插符文），非 SSF 战役绝不烧混沌石；每 10 级更新高回复血药。
3. **过路天赋敏智对半点**——提前为 `Viper Strike` 双属性需求打底（13 级需 51 敏 / 51 智）；Act 1 顺路可收 Clearfell 营地箱（额外起始技能石）、Mud Burrow `Devourer`（2 级技能石+1 级辅助石）及 Cemetery 特殊墓碑戒指。
4. **辅助与潜行细节**：`Ethereal Knives` 穿刺插件可试连 **`Brutality I / II`**（1.0 改为额外物理伤且不再禁止混沌伤，但带 50% less 元素伤；潜行形态不命中，是否吃其加成待实测）；纯赶路用 `Shroud` 落地后可手动普攻破隐（破隐条件与冷却结算待实测，参考恶魔猫 12-10）。
5. **Freythorn 的 King In The Mists 必打**——+30 精神是开光环的前提；遇到 **Count Geonor**（Act 1 Boss）时，你的 **+10% 冰霜抗** 正好派上用场。

#### 这一阶段你不需要

- ❌ Killstreak（没有）
- ❌ Reaper's Touch（没有）
- ❌ Darkness（没有）
- ❌ 管 Shade（没有）

---

### 2.2 Act 2（15-30 级）：补抗性 + 开光环

#### 新增技能

| 等级 | 技能 | 作用 |
|---|---|---|
| 14 | **Shadow Assault**（Tier 5） | 三连击，终结打击造 Shade（可选，轮椅流不用） |
| 22 | **Poison Trap**（Tier 7，需陷阱武器） | 不命中但施加坏死性中毒（伤害数值待核；**需在第二武器套装备陷阱物品才能释放**） |
| **25** | **Deadly Poison II / Swift Affliction II / Bursting Plague**（Tier 2 辅助） | **直接替换升级 Deadly Poison I，4 孔装 Swift Affliction II（30% more 毒幅度）或 Bursting Plague（尸爆）** |
| **26** | **Herald of Plague**（Tier 8，30 Spirit） | **击杀扩散全部普通毒，清图质变** |
| 26 | **Grim Bargain**（Tier 8） | 暴击 +5 Darkness（可选，需要 Darkness 体系才用） |

> ⚠️ **修正**：本文早期版本把 `Herald of Plague` 写在 Act 2 开头，但它实际是 **8 阶 / 26 级**才解锁。
> 15-25 级期间清图只能靠 Viper Strike 本体的 Burst AoE。

#### 区域推进与关键节点

| 等级 | 区域 | 要做什么 |
|---|---|---|
| 15-20 | **The Maraketh Wastes / Vastiri Outskirts** ⚠️ | 推进主线；**凑齐 6 个护符槽**；此时无 Herald，靠 Burst AoE 清群 |
| **~22** | **Traitors Passage → Trial of the Sekhemas** | **做第一次升华试炼（塞克玛试炼）**——一次直接拿 **2 点升华**，点出【前置小点】+ **`Lethal Venom`** |
| 22 | — | **Poison Trap** 解锁（需在第二武器套装备陷阱物品才能切换释放，可对 Boss 补 1 层坏死性中毒） |
| 25 | **Keth** | 找 **Kabala** 领 **+2 武器套天赋点** |
| 26 | **Valley of the Titans** | 完成 **Medallion**，选 **①+1 护符槽 + 30% 充能** |
| **26** | — | **Herald of Plague 解锁**，装上（30 Spirit） |
| 28 | **Deshar** | 完成 **The Final Letter**，领 **+2 武器套天赋点** |
| 30 | **Spires of Deshar** | 找 **Sisters of Garukhan Shrine**，领 **+10% 闪电抗性** |
| 30 | **The Heart of Keth / Titan Grotto** | 打 **Jamanra, the Risen King**（Act 2 Boss） |

#### Act 2 重点

1. **~22 级完成第一次塞克玛试炼**——PoE2 每次试炼直接给 **2 点升华**，正常可一步点出【前置小点】+ **`Lethal Venom`**（⚠️ **开服实测预警**：1.0 基础毒持续为 4 秒，若实测发现 `Lethal Venom` 锁死双持 `Viper Strike` 副手/`Virulent Burst` 导致前期手感变差，可先点 `Reaper's Touch` 或用渗透者过渡，详见**第六节预警**）
2. **Plague Bearer 装上**（10 级已解锁，Tier 4 精神宝石；精神占用开服看面板确认，暂按 ~30 精神预留）
3. **26 级装 Herald of Plague**（Tier 8，30 Spirit）——击杀扩散全部毒，清图质变
4. **护符槽优先**——1.0 有 6 个槽，是刺客脆皮的救命符
5. Act 2 Boss **Jamanra** 是闪电系，你刚拿的 **+10% 闪电抗** 正好用上

> **15-25 级的清图策略**：此时还没有 Herald of Plague，靠 Viper Strike 的 **Virulent Burst**（1.4m AoE）清群。
> 点怪群中心那只，让 Burst 覆盖一片。

---

### 2.3 Act 3（30-45 级）：拿齐永久抗性 + 精神

#### 新增技能

| 等级 | 技能 | 作用 |
|---|---|---|
| 31 | **Despair**（Tier 9） | **降混沌抗（数值待核）**——毒流核心增益，必装 |
| 41 | **Contingency Plan**（Tier 11） | 刷新所有陷阱冷却（可选） |

#### 区域推进与关键节点

| 等级 | 区域 | 要做什么 |
|---|---|---|
| 31 | — | **Despair 解锁**，立刻装上 |
| 34 | **Jungle Ruins** | 打 **Mighty Silverfist**，领 **+2 武器套天赋点** |
| 35 | **Venom Crypts** | 完成 **Venom Draught**，选 **②30% 异常状态阈值** |
| 36 | **Azak Bog** | 打 **Ignagduk**，领 **+30 精神**（累计 60） |
| 37 | **Jiquani's Machinarium** | 打 **Blackjaw**，领 **+10% 火焰抗性** |
| 40-44 | **Aggorat / Temple of Kopec** ⚠️ | 完成 **Blood Sacrifice**，领 **+2 武器套天赋点**；打 **Doryani**（Act 3 Boss） |

#### Act 3 重点

1. **Despair 一解锁就装**——这是毒流伤害的最大单点提升
2. **精神累计到 60**：`Herald of Plague` 吃 30，`Plague Bearer` 精神占用开服看面板确认（暂按 ~30 精神预留）；若面板确认不占精神则**剩下 30 Spirit 双开 `Withering Presence`（自动枯萎增伤）或 `Ghost Dance`（受击瞬回 ES 防猝死）**，若实际占 30 精神则在 `Plague Bearer` 与上述光环间按需取舍或用装备补精神
3. **三系永久抗性全部拿齐**（冰霜 10% + 闪电 10% + 火焰 10%）
4. Act 3 Boss **Doryani** 会放闪电，你的闪电抗已经拿了

---

### 2.4 Act 4（45-52 级）：补充生存/被动升华 + 收尾

#### 关键节点：**升华点 Lethal Venom（正常在 Act 2 一试炼已点出）**

**注意：升华树是有前置的。** 刺客树从 Root 放射出 6 条分支，每条分支前都有 **1 个小点**。
所以「拿到 Lethal Venom」实际需要 **2 点**（PoE2 每次试炼恰好给 **2 点**，正常在 Act 2 约 22 级完成第一次塞克玛试炼时即可一步点满）：

```
Root ──▶ (小点) ──▶ Lethal Venom
         1 点        1 点
```

**刺客升华（Assassin）轮椅流只走这一条**：

| 升华节点 | 效果 |
|---|---|
| **小点**（前置 `42596`） | **12% 提高中毒幅度（Poison Magnitude）**（1.0.0 JSON 实测） |
| **Lethal Venom** | 中毒伤害**快 30%**；坏死性中毒互斥规则；**50% 概率**（原预览 20%）转坏死性中毒（**16 秒**不可缩放，期望叠层较旧图翻倍） |

**为什么只点这一条**：
- Killstreak 8 秒衰减 → 断节奏就掉
- Reaper's Touch 层数只从稀有/传奇获取 + 10 秒清空（其 15% more 被动不依赖层数）
- Darkness 需要管 Eclipse 的爆发窗口（默认 50 上限下前 4 秒免扣 + 后续加速流失，不计回复总计约 **8.3 秒**，且需先攒满 100 Glory）→ 太复杂

**轮椅的哲学：只吃 Lethal Venom 这一条分支（2 点），剩下 6 点全部跳过或留给别的分支。**（⚠️ 关于前期点 `Lethal Venom` 潜在锁毒/双持手感风险与止损替代方案，见**第六节开服必测预警**。）

> **8 点预算的剩余 6 点怎么花？**
> - **生存向（含前后期动态切换，参考 Pohx 12-10）**：走**潜行分支**（`-15% 敌侦测小点 + Into the Shadows`，2 点），**开荒期选 `Elusive Shade`**（潜行期间偏斜所有命中）；**后期异界全屏弹幕环境**可花少量金币切换同一大点的另一变体 **`Veil of Night`**（被偏斜的命中不打破潜行），防止流弹频繁打断潜行节奏。
> - **纯被动增伤向**：走**收割分支前两层**（`对传奇 +20% 暴伤小点 + Reaper's Touch`，2 点），即便 Boss 战不攒层数，也提供**对稀有（Rare）与传奇（Unique）敌人常驻 15% more 伤害**（1.0.0 JSON 确认覆盖 Rare）；无限阈值终结联动属暗金 Deathblow 说明，归属待核。
> - 剩余 2~4 点可留着，或补其他分支的小点凑属性。

#### 区域推进与关键节点

| 等级 | 区域 | 要做什么 |
|---|---|---|
| 45-50 | **Kingsmarch 外围** | 推进 Act 4 主线 |
| 51 | **Isle Of Kin** | 打 **Blind Beast**，领 **+2 武器套天赋点** |
| 51 | **Trial Of The Ancestors** | 完成 **Hinekora** 试炼，领 **+2 武器套天赋点** |
| 51 | **Eye of Hinekora** | **Silent Hall** → 5% 最大魔力；**Tribal Medicine** → 选 **②偏斜值 + ES 充能** |
| 51 | **Abandoned Prison** | **Goddess of Justice** → 选 **①30% 生命药剂回复** |
| 52 | **Halls Of The Dead** | 三个试炼：Tawhoa → **①+5 敏捷**；Tasalio → **①+5 智力**；Ngamahu → **②+5% 火焰抗** |
| 52 | **Kingsmarch** | 打 Act 4 主线 Boss |

#### Act 4 重点

1. **补齐/确认升华**——若 Act 2 已做一试炼，二/三试炼可补 `Elusive Shade` 与 `Reaper's Touch`；若此前跳过试炼，最晚在 Act 4 前务必拿到 `Lethal Venom`
2. **三个 Halls of the Dead 试炼必做**——+5 敏捷/+5 智力解决匕首属性需求（Viper Strike 需要 51 敏 51 智）
3. **Act 4 结束后直接进 Act 5**（Interludes 已移除，不再有幕间章节）

---

### 2.5 Act 1-4 累计收益汇总

走完 Act 1-4，你白拿到：

| 项目 | 累计 |
|---|---|
| **武器套天赋点** | **16 点** |
| **永久元素抗性** | **+30%**（冰/电/火各 10%） |
| **永久精神** | **+60** |
| **永久生命** | +20 最大生命 |
| **永久魔力** | 5% 最大魔力 |
| **护符槽** | +1（来自 Medallion） |
| **升华点** | 每完成 1 次试炼给 2 点（Act 2 塞克玛一试炼即可拿满 2 点点出 Lethal Venom） |

#### 技能解锁时间线（Act 1-4 范围内）

| 等级 | 技能 | 轮椅流用不用 |
|---|---|---|
| **1** | **Viper Strike**、Deadly Poison I、Escalating Poison | ✅ **核心** |
| **1** | **Shroud**（7 秒瞬发位移打断后摇 + 致盲 + 白赚伏击） | ✅ **推荐装上**（极简版可省） |
| 1 | `Ethereal Knives`（可选 Boss 潜行补穿刺爆发插件）；Freezing Trap、Shrapnel Trap | ⬜ 可选 |
| 6 | Blade of Night、Pestilent Volley、Concussive Trap | ⬜ 可选 |
| **10** | **Plague Bearer** | ✅ **装上** |
| 14 | Shadow Assault、Fire Trap | ⬜ 可选 |
| **22** | **Poison Trap**（需第二武器套装备陷阱） | ⬜ **可选（Boss 补毒）** |
| 22 | Whirling Blades、Shadow Extraction | ⬜ 跳过 |
| **25** | **Deadly Poison II**、Bursting Plague（Tier 2 辅助） | ✅ **升级替换** |
| **26** | **Herald of Plague** | ✅ **装上**（30 Spirit） |
| 26 | Grim Bargain | ⬜ 跳过（需要 Darkness 体系） |
| **31** | **Despair** | ✅ **装上** |
| 31 | Duplicity、Detonate、Electrocution Trap | ⬜ 跳过 |
| 41 | Contingency Plan、Null Trap、Blade Vortex | ⬜ 跳过 |

**轮椅流在 Act 1-4 的完整技能槽配置（4 孔版，Act 4–6 开 5 孔补 `Withering Touch`）**：
```
Viper Strike（主技能）
├─ Deadly Poison II（25 级替换 I）
├─ Escalating Poison（+1 毒层上限）
├─ Swift Affliction II（25 级，1.0 新增 30% more 毒幅度 / 刷图可换 Bursting Plague）
└─ [5 孔补] Withering Touch（1.0 移除 25% less 伤害惩罚，自动叠 10 层枯萎）
Herald of Plague（光环，26 级，30 Spirit，击杀扩散全部普通毒）
Withering Presence 或 Ghost Dance（36 级拿满 60 Spirit 后双开，30 Spirit）
Plague Bearer（存毒，10 级，精神占用开服看面板确认、暂按 ~30 精神预留，Lv.31+ 绑定武器套 II；与上项同开需额外精神，靠装备补足或二选一）
Despair（诅咒，31 级，降混沌抗（数值待核），绑定武器套 II）
Shroud（1 级瞬发位移，打断攻击后摇躲 Boss 大招 + 致盲 + 白赚伏击）
```

---

### 2.6 Act 1-4 逐段检查清单

#### Act 1（1-15）

- [ ] Viper Strike 到手（**1 级就能拿**）
- [ ] 插上 Deadly Poison I + Escalating Poison
- [ ] 找**两把**匕首 → **立刻双持**（海滩捡第一把先不装备，点「在检查点复活」领第二把，技巧待验证，Glass Shank drop lvl 1）
- [ ] Beira：+10% 冰霜抗
- [ ] Crowbell：+2 武器套天赋点
- [ ] King In The Mists：+30 精神
- [ ] Una's Lute：+2 武器套天赋点
- [ ] Candlemass：+20 最大生命

#### Act 2（15-30）

- [ ] **~22 级第一次塞克玛试炼**：直接拿 **2 点升华**，点出【小点】+ **Lethal Venom**
- [ ] Plague Bearer 装上（10 级已解锁，精神占用开服看面板确认，暂按 ~30 精神预留）
- [ ] Poison Trap（22 级，可选——需在第二武器套装备陷阱物品，仅用于 Boss 补 1 层坏死性中毒）
- [ ] **Herald of Plague 装上（26 级，30 Spirit）**
- [ ] Kabala：+2 武器套天赋点
- [ ] Medallion：**选 ①+1 护符槽 + 30% 充能**
- [ ] The Final Letter：+2 武器套天赋点
- [ ] Sisters of Garukhan Shrine：+10% 闪电抗

#### Act 3（30-45）

- [ ] **Despair 装上（31 级，立刻）**
- [ ] Mighty Silverfist：+2 武器套天赋点
- [ ] Venom Draught：**选 ②30% 异常状态阈值**
- [ ] Ignagduk：+30 精神（累计 60）
- [ ] Blackjaw：+10% 火焰抗
- [ ] Blood Sacrifice：+2 武器套天赋点

#### Act 4（45-52）

- [ ] 确认已点出 **Lethal Venom**（若 Act 2 跳过一试炼，此处务必补齐）
- [ ] Blind Beast：+2 武器套天赋点
- [ ] Hinekora：+2 武器套天赋点
- [ ] Silent Hall：5% 最大魔力
- [ ] Tribal Medicine：**选 ②偏斜值 + ES 充能**
- [ ] Goddess of Justice：**选 ①30% 生命药剂回复**
- [ ] Tawhoa's Test：**①+5 敏捷**
- [ ] Tasalio's Test：**①+5 智力**
- [ ] Ngamahu's Test：**②+5% 火焰抗**

---

## 三、清图操作

### 3.1 先搞懂：Viper Strike 有两个触发条件

这是所有操作的基础。技能描述里藏着一个关键分支：

> Perform a noxious stab that Poisons enemies. **If the target is further away, dash to them and Trigger Virulent Burst in addition to the stab.**

| 形态 | 触发条件 | 命中构成 | 毒层 |
|---|---|---|---|
| **贴身刺击** | 目标已在近战范围内 | 本体命中（双持 = 2 次） | **2 层** |
| **冲刺刺击** | **目标在近战范围外** | 冲刺 + 本体命中 + **Virulent Burst** | **3 层** |

**核心操作结论：远距离起手比贴身攻击更强。**（层数计数基于双持双命中假设，毒层上限规则待核）

因为：
1. 多一个 Virulent Burst 的伤害（59%）
2. Burst 的毒幅度是 **200% more**（本体只有 100% more）
3. Burst 是 1.4 米 AoE，**顺带打周围其他怪**

**所以清图时，你要点"稍远一点"的怪，而不是走上去贴脸。**

### 3.2 基础循环：三步

```
① 看到怪群 → 点最外围/最远的怪
② 角色自动冲刺过去 → 打出 Burst（AoE 顺带清周围）
③ 立刻转向下一个目标 → 重复
```

**不要做的事**：
- ❌ 不要走上去贴脸（少一层 Burst 毒 + 少 AoE）
- ❌ 不要站着连点同一只怪（毒已经上了，继续点浪费）
- ❌ 不要等怪死才动（毒是 DoT，会自己烧死）

### 3.3 为什么"打完就走"是对的

PoE2 的毒是 **Chaos DoT**，关键特性：

> **Damage from Poison bypasses Energy Shield to remove Life directly.**

毒**穿透能量护盾**直接打生命。这意味着：
- 有 ES 的怪（如蓝怪、某些精英）毒会直接穿透
- 你不需要把怪打到破盾，毒会自己完成

配合 1.0 的 **中毒基础持续 4 秒**（原 2 秒无损输出窗口更宽）。

**正确节奏：上毒 → 走开 → 毒烧死 → 你已经在打下一群了。**

### 3.4 怪群处理：优先打"中间那只"

因为 Virulent Burst 是 **1.4 米 AoE**：

```
        ○   ○
     ○   ★   ○        ★ = 点这只（怪群中心）
        ○   ○

冲刺到 ★ → Burst 1.4m 范围 → 周围的 ○ 全部吃到毒
```

**如果怪群很散**，就点**最近的那只**，靠 Burst 覆盖一小片，然后靠 `Herald of Plague` 扩散。

### 3.5 Herald of Plague 的扩散机制

1.0 改动（PN 第 1229 行）：

> `Herald of Plague: now spreads all regular poison on the target killed instead of only the strongest poison, but spreads each poison to a single enemy, prioritising different enemies if possible.`

**含义**：
- 以前：只扩散**最强的一层毒**给所有附近敌人
- 现在：扩散**全部毒层**，但每层只传给**一个**敌人，且优先传给不同敌人

**操作含义**：击杀一个被叠满毒的怪 → 周围一圈怪各继承一层毒 → 它们也开始掉血 → 你继续打下一个。

**这是清图滚雪球的核心**，所以：
- 优先**打死已经中毒的怪**（毒层最多）
- 不要把伤害分散到没中毒的怪上

### 3.6 站位原则

| 场景 | 做法 |
|---|---|
| 直线走廊 | 沿走廊推进，点最远的怪，让冲刺带你前进 |
| 开阔场地 | 绕圈打，始终保持"下一步有怪可点" |
| 狭窄门口 | 站在门口，点门内怪，Burst 覆盖门口一片 |
| 远程怪群 | 优先点远程怪（冲刺会把你带到它面前，顺便打断它） |

**核心心法：冲刺就是你的日常位移。** 清图推进无需额外赶路技，每次 Viper Strike 都在移动（仅在 Boss 放大招或被围时用 1 级瞬发 `Shroud` 紧急打断脱身）。

### 3.7 什么时候要停下来

毒流最怕的不是伤害不够，是**被围住**。

**危险信号**：
- 冲刺后发现周围有 5+ 只怪且都在攻击你
- 血量掉到 50% 以下
- 有稀有怪在读条技能

**应对**：
1. 立刻停止攻击，向空地走
2. 毒会继续烧死追你的怪
3. 等 2-3 秒，再回头点

**记住：毒不需要你站着看它生效。**

---

## 四、Boss 战操作

### 4.1 Boss 战的核心矛盾

刺客在 Boss 战有个先天问题：**Killstreak 与 Reaper's Touch 的层数都失效**（前者 8 秒衰减且需要击杀，后者层数只从稀有/传奇获取；Reaper 的 15% more 被动不受层数影响）。

但 Viper Strike 毒流**不依赖这两个系统**，所以反而没影响。Boss 战靠的是：

1. **毒层叠满**
2. **Despair 降混沌抗**
3. **持续 DoT 磨血**
4. **走位规避**

### 4.2 标准 Boss 战循环

```
阶段 1：起手（0-3 秒）
  ├─ 先放 Despair（降混沌抗（数值待核））
  ├─ 点 Boss → 冲刺 + Burst 起手
  └─ 立刻接 2-3 次 Viper Strike 叠毒

阶段 2：维持（3-10 秒）
  ├─ 毒在烧（4 秒一轮）
  ├─ 在安全窗口补 Viper Strike
  └─ Despair 到期前补放

阶段 3：规避（Boss 放大招时）
  ├─ 停止攻击，专注走位（紧急时用 Shroud 瞬发位移打断后摇 + 致盲 + 进潜行）
  ├─ 毒继续烧（不打断 DoT）
  └─ 大招结束立刻回来补毒（潜行接 Viper Strike 触发伏击；想打进阶爆发可在潜行内先穿插 1–2 发 Ethereal Knives，详见 12.2 节）

阶段 4：收尾（Boss 血量 < 20%）
  ├─ 补满毒层
  ├─ 不要贪刀（Boss 死亡前常有爆炸/毒圈）
  └─ 让毒烧死
```

### 4.3 关键：Boss 战要"少打多等"

**新手最常见的错误是贪刀。**

毒流的数学决定了：

| 行为 | 收益 |
|---|---|
| 站桩连打 10 秒 | 毒层叠满，但可能被打死 |
| 打 3 秒 + 走位 3 秒 + 打 3 秒 | 毒层维持，安全 |

**因为毒持续 4 秒**，你只要**每 4 秒内打一次**，毒就不会断。

**所以**：
- 打 2-3 下 → 退开
- 等 3 秒（毒在烧）
- 再打 2-3 下
- 重复

### 4.4 各类型 Boss 的应对

#### 近战型 Boss（冲脸、挥砍）

- **保持中距离**，让 Boss 走过来
- 它一进入你的攻击距离就点（冲刺会贴上去）
- 打完立刻往侧后方走
- **不要正面站桩**

#### 远程型 Boss（法术、投射物）

- **绕圈移动**，让投射物打空
- 每次绕到 Boss 侧后方时打一下
- 冲刺会把你带到 Boss 身边，打完立刻撤

#### 召唤型 Boss（放小怪）

- **这是毒流最舒服的 Boss 类型**
- 小怪会被你的 AoE 顺带毒死
- 击杀小怪触发 `Herald of Plague` 扩散
- 甚至可以靠小怪积累 Killstreak（限已点 Soul Collector 的配点）

#### 阶段型 Boss（换阶段有动画）

- **动画期间是免费输出窗口**
- 提前站位，动画一开始就贴上去打
- 换阶段通常有 3-5 秒，足够叠满毒

### 4.5 什么时候用 Plague Bearer

**Plague Bearer**（4 阶 / **10 级可用**，精神占用开服看面板确认，暂按 ~30 精神预留）

> While active, stores a portion of the Poison Damage you deal. Using this Skill unleashes the stored Poison to damage and Poison enemies around you.

1.0 改动：存储比例 **4% → 6%**，且**现在施加坏死性中毒**。

**用法**：
- 平时一直开着（被动存毒）
- **Boss 战在爆发窗口（Boss 硬直/换阶段）释放**
- 释放后周围一圈怪/Boss 立刻吃到坏死性中毒

**注意**：Plague Bearer 的伤害是**不可缩放的**（因为它基于已经缩放过的毒伤），所以它是个**补充爆发**，不是主力。

---

## 五、1.0 特有机制与操作要点

### 5.1 毒只吃物理 + 混沌伤害

这是很多人不知道的机制：

> `Physical and Chaos damage from Hits Contribute to Poison Magnitude.`

**含义**：

| 武器属性 | 对毒的贡献 |
|---|---|
| **物理伤害** | ✅ 全额贡献 |
| **混沌伤害** | ✅ 全额贡献 |
| 火焰伤害 | ❌ **完全不贡献** |
| 冰霜伤害 | ❌ 不贡献 |
| 闪电伤害 | ❌ 不贡献 |

**所以武器选择的隐藏规则**：

```
最优：高物理 + 高混沌
次优：纯高物理
最差：高元素附加但物理低（看着面板高，毒吃不到）
```

**买武器时不要只看 DPS 面板**，要看**物理伤害那一行**。

### 5.2 Despair 的时机（31 级后）

**Despair**（9 阶 / **31 级**，降混沌抗（数值待核））

- 毒的混沌 DoT 直接吃这个减抗
- **但它是范围诅咒，有短暂延迟**
- 所以：**先放 Despair，等 1 秒，再上毒**

**Boss 战时**：Despair 到期前补放（诅咒有持续时间）。

### 5.3 暴露对毒无效

1.0 把暴露从 -20% 改成 **-30% 元素抗**。

**但注意**：暴露降的是**元素抗**，毒是**混沌伤害**，**暴露对毒无效**。

不要浪费位置给元素暴露。

### 5.4 技能冷却的新规则

1.0 改动（PN 第 1008-1010 行）：

> Most skills with cooldowns are now put on cooldown when their effect begins, rather than immediately when you begin to use the skill. This means being interrupted no longer puts a skill on cooldown.

**对毒流的意义**：Viper Strike 本身无冷却，但 `Plague Bearer`、`Despair` 等有。**被打断不再吃冷却**，所以 Boss 战可以放心在危险时取消施法。

---

## 六、升华：刺客 还是 渗透者？

### 结论：**选刺客，只点 Lethal Venom**

| 升华 | 对 Viper Strike 毒流的帮助 | 评价 |
|---|---|---|
| **刺客 Lethal Venom** | 前置 +12% 毒幅度 + 毒快 30% + **50% 转 16s 坏死性**（期望叠层 ×2） | ✅ **直接收益，被动生效** |
| 刺客其他节点 | 需要 Killstreak / Darkness / Shade 运转 | ❌ 太复杂 |
| **渗透者** | `Maligaro's Workshop`（幽魂穿刺混沌爆 + 5 秒定身 + 20% 混沌易伤）+ `Perfect Crime`（20% 分摊减伤） | ⚠️ **非单键轮椅，但是最稳生存跳板**（Boss 战需穿插 `Ethereal Knives`，详见 **[渗透者毒匕首开荒指南](poe2_1.0.0_infiltrator_poison_leveling_zh.md)**） |

**纯单键轮椅 = 刺客；稳健控杀生存跳板 = 渗透者。** 你若只认一根手指按到底、零额外按键，选刺客。

### 升华加点顺序（每次试炼给 2 点，含前置小点）

```
一试炼（Act 2 ~22 级，2 点） → 剧毒分支【小点】→ Lethal Venom      ← 毒流核心一步到位
二试炼（2 点，可选）         → 潜行分支【小点】→ Elusive Shade     ← 受击进潜行，单次偏斜 40% 减免（偏斜后破潜）
三试炼（2 点，可选）         → 收割分支【对传奇 +20% 暴伤】→ Reaper's Touch ← 对稀有/传奇常驻 15% more + 刷图处决白/蓝怪
四试炼（2 点，终局）         → 自由分配 / 留作终局洗点储备
```

> **注意**：升华树是**有向树**，不能跳过前置直接点远端节点。
> Lethal Venom 在剧毒分支的**第二层**，所以必须先花 1 点在小点上。
>
> **属性硬门槛预警**：暗影初始属性仅 `7 力 / 11 敏 / 11 智`，而 `Viper Strike` 升级同时要求**敏捷与智力**（13 级需 `51 敏 / 51 智`，20 级满级需 **`86 敏 / 86 智`**）。天赋树过路属性节点**必须敏智对半点**，切忌全点敏捷导致后期宝石无法升级。

> **⚠️ 开服必测预警：前期直点 `Lethal Venom` 的锁毒风险与止损备选（参考 Moxsy 1.0 分析）**
>
> 1. **为何前期仍需实测防锁毒（但 1.0.0 JSON 已大幅改善）**：1.0 中毒基础持续从 2 秒翻倍至 **4 秒**，就算有 `Lethal Venom` 加速 30%，单层普通毒仍持续 **~3.08 秒**。期间由于互斥规则无法再上普通毒；虽然 1.0.0 JSON 已将坏死毒转化率由 20% 暴涨至 **50%**（16 秒不可缩放，期望叠层翻倍），但 `Viper Strike` 技能原文仍标注双持为「**两把武器分别命中**」，若引擎按先后结算，主手上毒后副手与 `Virulent Burst` 仍存在被锁死的风险——**开服拿一试炼后务必第一时间对着木桩/Boss 实测**。
> 2. **若实测锁死/手感变差，两条即刻止损路线**：
>    - **刺客内延后点**：一试炼先点 `Reaper's Touch`（仅对稀有/传奇 15% more；无限斩杀属 Deathblow 联动待核）或 `Elusive Shade`（受击潜行偏斜保命），等后期有减持续手段后再点 `Lethal Venom`。
>    - **同职业渗透者开荒跳板**：改走 **[渗透者毒匕首开荒指南](poe2_1.0.0_infiltrator_poison_leveling_zh.md)**——拿 **`Maligaro's Workshop`**（穿刺转混沌范围爆 + 神经毒素定身窗口，原图口径待核，缓解 DoT 出伤慢挨打的痛点）+ **`Perfect Crime`**（受击出 Shade + 20% 硬减伤）稳健通完战役，终局目标刺客时再跨升华切换（实际入口与金币成本开服待核）。
> 3. **终局天花板提示**：`Lethal Venom` 的真正质变在终局高造价「**0.01s 瞬逝毒**」黑科技——靠永恒珠宝 `Undying Hate`（工具原文为 Ulaman 口径；`Fast Rot`/`Cadi's Ire` 为旧树推算待核）把普通毒持续压到 **0.01–0.18 秒**（推算），每秒高频抽 **50%** 概率无限叠 **16 秒**坏死毒（详见 `02-analysis/poe2_1.0.0_assassin_analysis_zh.md` 第 9.4 节）。

---

## 七、装备优先级

| 优先级 | 属性 | 说明 |
|---|---|---|
| ★★★★★ | **匕首物理伤害** | Viper Strike 是攻击技能，武器伤害是基础 |
| ★★★★★ | **生命** | 刺客生命池薄，这是生存底线 |
| ★★★★☆ | **抗性（尤其混沌）** | 毒流自己也怕毒 |
| ★★★★☆ | **中毒幅度** | 直接乘算毒伤 |
| ★★★☆☆ | **攻击速度** | 更快叠毒 |
| ★★★☆☆ | **持续伤害** | 毒是 DoT |
| ★★★☆☆ | **点伤混沌 / 混沌伤害 %** | 物理与混沌伤害均全额贡献中毒幅度，但优先级低于高物理底子匕首（注意：纯「攻击伤害 %」仅限击中，不加成 DoT） |
| ❌ | 暴击率/暴击伤害 | 1.0 堆不起来，别浪费 |

### 7.1 武器选择：**尽早双持，不是 40 级后**

> ⚠️ 本文早期版本把双持放在「40 级后补强」，这是**错误**的。双持没有任何等级门槛。

**双持 Viper Strike 的实际数学**（每击 75% 与毒层 +1 为转引口径待核；平均攻速为 PN 确认）：

| 项目 | 单持 | 双持 |
|---|---|---|
| 命中次数 | 1 次 | **2 次独立命中** |
| 每次伤害 | 100% | 75%（-25% less） |
| **合计伤害** | **100%** | **150%** |
| 毒层上限 | 基准 | **+1 层** |
| 攻速 | 单把武器攻速 | **两把武器的平均值**（1.0 新规，不叠加） |

**净收益（按上述口径）：伤害约 ×1.5，攻速取平均值。**

1.0 明确规定（PN 第 704 行）：

> `While dual wielding, attacks that hit with both weapons in a single use will always use the average attack speed of both weapons.`

所以双持 Viper Strike = 用平均攻速打两次，各 75%。**只要第二把匕首不比第一把差太多，就是纯赚。**

### 7.2 什么时候换双持？看匕首掉落等级与基底避坑

> 注：1.0 新增 20+ 种匕首基底尚未公布完整属性表，开服后同等级段优先挑**物理白字最高**的新基底即可；以下为已实测的既有基底过渡表：

| 匕首基底 | 中文 | 掉落等级 | 基础攻速 / 基底特性 | 时机与评价 |
|---|---|---|---|---|
| **Glass Shank** | 玻璃利片 | **1** | 1.55 APS | **开局 1 级双持**（海滩捡第一把先不装备，检查点复活可再领一把直接双持） |
| **Crone Knife** | 巫婆小刀 | **6** | **4% 物理攻击吸取魔力基底** | **Act 1 神器**，副手带一把彻底解决蓝耗 |
| **Simple Dagger** | 简易匕首 | **12** | 1.55 APS | Act 1 纯物理过渡 |
| **Skinning Knife** | 剥皮刀 | **16** | **1.65 APS（高速底子）** | **Act 2 首选**，攻速快约 6.5% |
| ~~Moon Dagger~~ | ~~月之匕首~~ | ~~20~~ | 冰霜点伤基底 | ❌ **避坑**：冰伤不贡献中毒，不如等 27 级刀 |
| **Engraved Knife** | 纹刻小刀 | **27** | 1.55 APS | **Act 2–3 关键衔接**，填补 16→33 级断档 |
| **Obsidian Dagger** | 黑曜石匕首 | **33** | 1.55 APS | Act 3–4 主力物理底子 |
| ~~Bloodletting Dagger~~ | ~~出血匕首~~ | ~~39~~ | 法术魔力转生命消耗（1.50 APS） | ❌ **避坑**：基底对攻击流无效且基础攻速最慢 |
| **Mail Breaker** | 锁甲破坏者 | **45** | 暴击破甲基底 | Act 5 过渡 |
| **Kris Knife** | 波刃刀 | **49** | **1.65 APS（高速底子）** | **Act 5 毕业级底子**，攻速手感极佳 |
| **Parrying Dagger** | 格挡匕首 | **52** | 1.55 APS | Act 6 过渡 |
| **Arcane Dirk** | 奥术短刀 | **56** | 1.55 APS | Act 6 过渡 |
| **Cinquedea** | 五指短剑 | **65** | 1.55 APS，最高物理白字 | 终局底子 |

**Glass Shank 是 drop lvl 1 的匕首**——Act 1 海滩开局捡到第一把匕首后**先不要装备**，直接点「在检查点复活（Respawn at checkpoint）」就会再刷出一把（技巧待开服验证），**1 级就能直接双持**；进城后商人处也有基础匕首出售。

### 7.3 正确时机：**拿到第二把能用的匕首就换**

不用等任何等级。唯一要考虑的是「第二把匕首别比第一把差太多」，因为 1.0 用的是**平均攻速**，一把慢刀会拖慢整体。

**实操建议**：
- Act 1 拿到两把 Glass Shank / Crone Knife → **直接双持**（副手带一把 `Crone Knife` 吸蓝极舒服）
- 之后每次换武器，**尽量两把一起换**，避免一快一慢拉低平均攻速
- 如果第二把明显差于第一把（比如掉了 30% 伤害），那就先单持

### 7.4 1.0 武器符文与神像白嫖方案

1.0 补丁大幅加强了武器镶嵌物，开荒期打孔插符文几乎零成本：
- **Act 1–3 解决蓝血续航**：双匕首分别镶嵌 1 颗 **`Mind Rune`（心灵符文，吸蓝数值待核）** 与 **`Body Rune`（躯体符文，吸血数值待核）** 解决续航。
- **Act 4–终局拉高单体上限**：主手换插 **`The Idol of Thruldana`**（1.0 重做为**「目标可额外承受 +1 层你施加的中毒，中毒造成伤害仅慢 10%」**），配合双持 `Viper Strike`（+1 层）与 `Escalating Poison`（+1 层），单目标毒层上限直接再加一层。

---

## 八、1.0 药剂与 Charm：轮椅的第二根拐杖

1.0 对生存的最大改动，正好是刺客最需要的：

| 改动 | 数值 | 对刺客的意义 |
|---|---|---|
| **Charm 槽 3 → 6** | 翻倍 | 6 个免疫覆盖，刺客脆皮的救命符 |
| 药剂回复率天赋 | 大幅提高（数值待核） | 生命药剂回得更快 |
| 生命回复天赋 | 提高（数值待核） | 同上 |
| 每秒充能天赋 | 提高（数值待核） | 药剂充能更足 |
| **药剂期间加成改固定持续时间** | 不再因满血消失 | 以前满血药剂效果就没了，现在能吃满 |

**具体建议**：
- **6 个 Charm 全装满**，优先：解冻、止血、解毒、灭火、接地、防眩晕
- 药剂天赋在 Act 2-3 就值得点，这是最划算的生存投资

---

## 九、操作速查表

### 清图

| 情况 | 操作 |
|---|---|
| 看到怪群 | 点**最远/最外围**的怪（触发冲刺 + Burst） |
| 怪群密集 | 点**中心那只**（Burst 1.4m 覆盖） |
| 打死一只后 | 立刻转向下一只，**不要停留** |
| 被围住 | 停止攻击 → 走向空地 → 毒自己烧 |
| 遇到稀有怪 | 优先杀 |
| 血量 < 50% | 停手走位，等药剂/毒烧 |

### Boss 战

| 阶段 | 操作 |
|---|---|
| 起手 | Despair → Viper Strike 起手（远距离） |
| 叠毒 | 2-3 次连打，把毒层叠满 |
| 维持 | 每 4 秒内至少打 1 次（毒不会断） |
| Boss 大招 | 完全停止攻击，专注走位 |
| Boss 硬直 | **全力输出**（免费窗口） |
| 血量 < 20% | 补毒，**不要贪刀** |
| Plague Bearer | 在爆发窗口释放 |

### 心法三句话

1. **点远处，不贴脸**（多一层 Burst 毒 + AoE）
2. **打完就走**（毒是 DoT，会自己烧）
3. **每 4 秒补一次毒**（毒持续 4 秒）

---

## 十、Act 5-6 与终局准备清单

> Act 1-4 的逐段清单见 [2.6 节](#26-act-1-4-逐段检查清单)。这里是 Act 5-6 及进入终局前的收尾。

### Act 5-6（52-65+ 级）

- [ ] 升华点满（优先 Lethal Venom）
- [ ] 保持双持，两把匕首同步升级（双持收益按待核口径）
- [ ] **6 个护符（Charm）全部装满**：解冻、止血、解毒、灭火、接地、防眩晕
- [ ] 抗性全部拉满（**尤其混沌**，毒流自己也怕毒）
- [ ] 补 Poison Trap（22 级可装，可选——需在第二武器套装备陷阱物品，仅用于 Boss 补 1 层坏死性中毒）
- [ ] 检查 Act 1-4 的任务奖励是否**全部拿齐**（16 天赋点 + 30% 抗性 + 60 精神）

### 进入终局前

- [ ] 确认已点出 **Lethal Venom**
- [ ] 确认双匕首的物理伤害达标（**不要看元素 DPS**）
- [ ] 确认混沌抗性不为负
- [ ] 确认药剂天赋已点（1.0 药剂回复率 ×2.5，性价比最高）

---

## 十一、常见坑

### 构筑类

| 坑 | 为什么 | 怎么办 |
|---|---|---|
| **想玩 Killstreak 滚雪球** | 8 秒衰减，Boss 战归零 | 别碰，专注 Viper Strike |
| **想玩 Reaper's Touch** | 只从稀有/传奇获取，10 秒清空 | 同上 |
| **想开 Eclipse 爆发** | 52 级才有，需先攒满 100 Glory 且开启后 4 秒起加速耗尽（基础约 8.3 秒） | 后期再考虑 |
| **堆暴击** | 1.0 天赋树暴击率来源删光 | 完全放弃暴击 |
| **堆穿刺** | 上限 60 → 20 | 天赋与词缀不投资（Boss 战仅可零投资白嫖 `Ethereal Knives` 穿刺插件） |
| **用 Spectre 召唤** | 1.0 法术伤害 -55%（20 级） | 不碰 |
| **不堆抗性** | 1.0 暴露 -30%，怪物降抗更狠 | 抗性优先级拉到最高 |
| **单匕首** | 少一次命中（双持收益待核） | **1 级海滩捡刀先不装备、检查点复活领第二把直接双持（技巧待验证）** |
| **一快一慢的匕首** | 1.0 双持用平均攻速，慢刀拖后腿 | 两把匕首尽量同步升级 |

### 操作类

| 错误 | 后果 | 正确做法 |
|---|---|---|
| 走上去贴脸打 | 少一层 Burst 毒、少 AoE | 点稍远的怪，让冲刺带你过去 |
| 站着连点同一只 | 浪费输出，且被反击 | 上完毒就走 |
| 追着残血怪打 | 毒会自己烧死它 | 转向下一个目标 |
| Boss 战贪刀 | 被打死 | 打 2-3 下就退 |
| 买高元素 DPS 的匕首 | 毒吃不到元素伤害 | 看**物理伤害**那一行 |
| 给元素暴露 | 对混沌毒无效 | 换 Despair |
| 分散伤害到多只怪 | 毒层不够，都杀不死 | 集中打死一只，靠 Herald 扩散 |

---

## 十二、进阶技巧（可选）

### 12.1 用冲刺赶路

Viper Strike 的冲刺不只是攻击，**也是位移**：

- 点远处的怪 → 角色冲过去
- 清完一片 → 点下一片的怪 → 继续冲

**这比走路快**，也是日常清图不需要额外赶路位移技的原因（`Shroud` 仅留作 Boss 战紧急打断后摇与保命）。

### 12.2 紧急位移与白赚伏击窗口（`Shroud` 实战技巧）

`Shroud` 是 **Tier 1 / 1 级瞬发位移技能**（可打断当前攻击后摇，7 秒冷却）：

> Ambushing an enemy Empowers your next 3 Melee Attacks to Trigger Virulent Burst on Hit

**零负担实用用法**：
1. Boss 抬手放大招时，直接按 **`Shroud`** 冲刺躲避（同时对 8 米内 Boss 施加 **Blind 致盲** 降低其命中率）。
2. 躲开后角色处于**潜行（Stealth）**状态，紧接着按 `Viper Strike` 就会自动判定为 **Ambush（伏击）**，使接下来 **3 次近战攻击首次命中全部额外引爆 `Virulent Burst`**（200% more 中毒幅度）。
3. **既当保命位移，又白赚一轮高倍爆发**，完全不需要额外记复杂循环。

**可选进阶爆发插件：`Shroud → Ethereal Knives ×1–2 → Viper Strike`（Boss 已中毒时）**：
* **前置条件**：装备 1 阶技能 **`Ethereal Knives`（虚空之刃）**，且确保 Boss 身上**已有毒层**。
* **操作序列**：按 **`Shroud`** 进潜行后，在接 `Viper Strike` 之前，先朝 Boss 丢 **1–2 发 `Ethereal Knives`**，再立刻按 **`Viper Strike`** 破隐冲刺伏击。
* **为什么能白嫖爆发**：
  1. `Ethereal Knives` 从潜行释放不打破潜行（投射物与穿刺幅度数值待核，潜行形态发射收束幽魂匕首施加幽魂穿刺）。
  2. 随后 `Viper Strike` 破隐伏击一刀同时吃三重收益：**`Shroud` 留下的 Shade 复制攻击（50% less，关键词口径待核）+ 后续 3 次 `Virulent Burst` 赋能 + 从已中毒目标抽取穿刺的二次爆炸**。
* **轮椅边界**：纯零天赋、零词缀投资的白嫖插件，只在打高血量单体 Boss 时锦上添花；嫌手忙或懒得多按一个键直接跳过，完全不影响轮椅流通关。

### 12.3 毒层上限的利用

双持 Viper Strike 的毒层增益待核（见 7.1 节口径）。

加上：
- `Escalating Poison`（+1 层；品质是否再 +1 待核）
- 主手镶嵌 `The Idol of Thruldana`（+1 层）
- 天赋树的毒层上限（如果有）

**毒层越多，Herald of Plague 扩散时传出去的毒越强。**

### 12.4 终局转型桥梁（Act 6 通关后 → `Eclipse + 3 Shade` 爆发流）

当你用本轮椅方案顺利通关 Act 6、进入异界图鉴（Endgame）并凑齐高物理匕首与生存装后，如果觉得纯毒持续输出打巅峰 Boss 偏慢，只需通过金币洗点即可无缝转型为高上限爆发流（完整洗点、换装、连线与操作轴见 **[刺客终局转型指南：Eclipse + 3 Shade 爆发流](poe2_1.0.0_assassin_endgame_eclipse_zh.md)**）：
- **升华调整（集齐 8 点）**：**首转推荐零洗点**——保留开荒 `Lethal Venom`（2 点），按汇聚拓扑补齐 **`Elusive Shade → Dark Fortune`（4 点，受击潜行偏斜 + 每秒回 3 黑暗，满额增伤待核）** + **`Marked for Death`（2 点，独立终点，`Assassin's Mark` 约 +12.5~14.2% 总暴率为推算待核）**；后期彻底毕业后再视情况把 `Lethal Venom` 洗为 `Reaper's Touch`（2 点）。
- **技能扩充**：加入 52 级解锁的 **`Eclipse`**（前 4 秒不扣黑暗、第 5 秒起 `6/s` 按每秒 +40% 加速流失，默认 50 上限无回复约 **8.3 秒**、含 `Dark Fortune` 3/s 约 **8.9–9.0 秒**窗口内所有攻击视为满额 Darkness 伏击且 Shade 不过期）+ `Shadow Assault` / `Shadow Extraction` 铺满 3 个 Shade，在保留 `Viper Strike` 毒体系的同时获得理论爆发乘区（推算口径待实测）。

---

## 十三、如果你连这个都嫌麻烦

### 真·单键轮椅版：只保留「设置好就不用按」的被动底线

想省掉所有操作循环，但又不想在 Act 4–6 坐牢，把体系精简到下面这 **6 条最小底线**即可：

1. **主技能（随工匠石开 4–5 孔）**：1 级拿 `Viper Strike`，凑两把匕首双持；随进度把辅助插满 `Deadly Poison I/II` + `Escalating Poison` + `Swift Affliction II`（25 级）+ `Withering Touch`（5 孔），不切武器套、不按陷阱。
2. **天赋与属性**：PoE2 天赋树几乎没有 `% 最大生命` 节点（血量靠装备找）；过路属性点**敏智对半点**（防后期卡宝石等级），其余只抓**闪避 / ES / 偏斜 + 药剂回复 + 中毒幅度 / 持续伤害**。
3. **常驻光环（开一次就再也不用按）**：26 级开 `Herald of Plague`（30 Spirit，全毒扩散清图），36 级开 `Ghost Dance` 或 `Withering Presence`（30 Spirit）。
4. **装备底线**：按等级同步更换两把**高物理白字匕首**，插 `Mind Rune` + `Body Rune` 解决蓝血续航，**6 个护符槽全插满**防冻防晕防流血。
5. **升华（Act 2 ~22 级）**：过一次塞克玛试炼直接拿 **2 点升华**，一步点出【前置小点】+ **`Lethal Venom`**。
6. **战斗操作（1 主攻 + 1 紧急键）**：平时只用鼠标点稍远的怪按 `Viper Strike`（自动冲刺 + `Virulent Burst` → 上毒就走）；仅在 Boss 放大招或被怪群围死时按一下 1 级瞬发 `Shroud` 脱身（或直接翻滚），一路打通 Act 6。

**你完全不需要管**：`Killstreak`、`Darkness`、`Shade`、`Eclipse`、`Poison Trap`、切武器套，甚至 `Plague Bearer` 和 `Despair` 嫌麻烦都可以只在硬 Boss 时按一下。

---

## 十四、数据可信度

| 数据 | 来源 | 置信度 |
|---|---|---|
| Viper Strike 数值（164%、100% more 毒、Burst 59%/1.4m/200% more） | poe2db 1.0.0 页转引（工具快照仅确认 164%/85%） | **中** |
| Viper Strike 是 Tier 1 | poe2db（已用 Spark/Fireball/Gas Arrow 基准校验） | **高** |
| Deadly Poison I / Escalating Poison 数值 | poe2brain 0.5.5 实测 | **高** |
| 1.0 中毒 4 秒 / 天赋树删毒来源 | PN 原文 | **高** |
| 毒只吃物理+混沌 | poe2brain 关键词页（Poison） | **高** |
| 毒穿透能量护盾 | poe2brain 关键词页（EnergyShield） | **高** |
| Herald of Plague 扩散全部毒 | PN 原文第 1229 行 | **高** |
| Plague Bearer 4 阶/10 级、6% 存储 | poe2brain + PN | **高** |
| Despair 9 阶/31 级、降混沌抗 | poe2brain 关键词页（减抗数值未在工具返回中确认） | **中** |
| 双持规则（平均攻速、两次独立命中） | PN 原文第 704/705/728 行 | **高** |
| 1.0 冷却新规则 | PN 原文第 1008-1010 行 | **高** |
| 匕首基底掉落等级 | poe2brain 0.5.5 实测 | **高** |
| Act 1-4 任务奖励（16 天赋点 / 30% 抗性 / 60 精神） | poe2brain 同步数据（源文件为 0.5 时代 PoB2 QuestRewards.lua，1.0 结构待复核） | **中** |
| Act 1-4 内容未改动 | PN 原文（仅移除 Interludes） | **高** |
| **Herald of Plague = 8 阶 / 26 级 / 30 Spirit** | poe2brain 实测（required_level=26, spirit_cost=30） | **高** |
| **Plague Bearer 精神占用待开服确认** | 数据库 `spirit_cost=null` 但属持续精神技能，暂按 ~30 精神预留 | **中（待实机）** |
| Escalating Poison（+1 毒层 / -20% 持续） | poe2brain 实测 | **高** |
| Lethal Venom 效果 | OCR（公告图） | **中高** |
| **Deadly Poison I 的 -25%/+75%** | poe2brain 字段标 `Quality:` 前缀，**基础值存疑** | **中** |
| **部分 Act 区域名**（Grelwood 等） | 按常规路线推断，未核实 | **低** |
| Nightmare 解锁阶级（52 级） | poe2db 1.0 暂无独立页面，按同批技能推断 | **低** |
| 升华树连线与小天赋数值 | 未公开 | **低** |

⚠️ 仍未经 PoB2 真实数值表实测（本地 `poe2brain` 已同步 1.0.0 数据集，但 PoB2 引擎树仍为 0.5 版并以 1.0 overlay 补齐）。冲刺距离、Burst 触发判定等细节需上线后微调。

> **本文件已于 2026-12-08 复核**，修正项：
> - `Herald of Plague` 从「Act 2 开头」改为「**26 级**」（原文误标为早期可用）
> - `Plague Bearer` 因数据库快照 `spirit_cost=null` 曾误标为不占 Spirit，已修正为「**精神占用开服看面板确认，暂按 ~30 精神预留**」
> - `Deadly Poison I` 的数值标注了不确定性（数据字段带 `Quality:` 前缀），并在 25 级补充 `Deadly Poison II` 升级节点
> - 补充 `Poison Trap` 需第二武器套装备陷阱物品（`Requires: Trap`）及坏死性中毒不扩散的限制
> - 修正装备优先级表中「混沌伤害」对中毒 DoT 贡献的表述，补全 `Elusive Shade` 单次破潜与 `Reaper's Touch` 15% more 对传奇被动备选
> - 部分 Act 区域名与 `Nightmare` 阶级加 ⚠️ 标注（未逐一核实）

---

## 十五、一句话

**刺客开荒轮椅 = Viper Strike 一路捅到底，只点 Lethal Venom 一个升华被动，其余系统全部无视。**

点远处，打完就走，毒会自己烧死它们。这就是 1.0 刺客最无痛的开荒方式。
