# 渗透者毒匕首开荒指南（稳健跳板 · 后期切回刺客）· PoE2 1.0

> **先说结论**：如果你打算 **1.0 玩暗影双持毒匕首、终局冲刺刺客（`Eclipse + 3 Shade` 或「0.01s 瞬逝毒」）**，但又**担心暗影前期脆皮暴毙、以及刺客 22 级直点 `Lethal Venom` 潜在锁死双持副手导致开荒手感变差**，那么**先用渗透者（Infiltrator）开荒通完战役、终局凑齐核心后再跨升华切回刺客（实际入口与金币成本开服待核）**，就是容错最高、下限最稳的毒匕首路线。
>
> **核心理念**：日常刷图依然是单键 **`Viper Strike（毒蛇打击）` + `Herald of Plague`** 轮椅平推；只在打精英与章节 Boss 时多按一个 1 阶技能 **`Ethereal Knives（虚空之刃）`**，即可吃满渗透者 **`Target: Maligaro's Workshop`**（幽魂穿刺混沌范围爆 + **5 秒完全定身 + 20% 混沌易伤**）与 **`Stolen Sight → Perfect Crime`**（致盲降敌暴击 + 受击造 Shade **分摊 20% 击中伤害**），把 DoT 职业“出伤慢、站桩挨打”的最大短板彻底抹平。
>
> 📌 **暗影四象限导航**：
> - **全路线横向对比与分流决策**：见 **[暗影开荒四象限决策指南](poe2_1.0.0_shadow_leveling_matrix_zh.md)**。
> - **追求绝对单键、零额外按键**：选 **[刺客毒蛇打击开荒轮椅指南](poe2_1.0.0_assassin_leveling_wheelchair_zh.md)**（[速查卡](poe2_1.0.0_assassin_leveling_cheatsheet_zh.md) ｜ [开荒过滤器](../05-filters/poe2_1.0.0_assassin_poison_leveling.filter)，本指南完全复用该过滤器）。
> - **终局切回刺客衔接**：见 **[刺客终局转型指南：`Eclipse + 3 Shade` 爆发流](poe2_1.0.0_assassin_endgame_eclipse_zh.md)** 与 **[刺客分析第 9.4 节：0.01s 瞬逝毒](../02-analysis/poe2_1.0.0_assassin_analysis_zh.md)**（跨升华切换的实际入口与金币成本开服待核）。
> - **渗透者升华权威数据**：见 **[渗透者独立分析](../02-analysis/poe2_1.0.0_infiltrator_analysis_zh.md)** 与 **[渗透者升华树权威解析](../04-reference/poe2-shadow-1.0-infiltrator-tree-analysis.md)**。

---

## 零、先钉死一个关键规则：Tier ≠ 等级

poe2db 页面上 `Tier`（宝石阶级）与 `Level`（展示用宝石等级需求）不同。以下是本构筑核心技能的**真实角色解锁等级**：

### Uncut Gem Tier → 角色可用等级

| Tier | 角色等级 | Tier | 角色等级 |
|---|---|---|---|
| **1** | **1** | 8 | 26 |
| 2 | 1 | **9** | **31** |
| **3** | **6** | 10 | 36 |
| 4 | 10 | 11 | 41 |
| 5 | 14 | 12 | 46 |
| 6 | 18 | 13 | 52 |
| 7 | 22 | 14 | 58 |

### 渗透者毒匕首核心技能解锁表

| 角色等级 | 技能（中文 / 英文 / 阶级） | 武器需求 | 构筑定位 |
|---|---|---|---|
| **1** | **毒蛇打击（`Viper Strike`）** · Tier 1 | `Dagger` | **全程主力**：清图冲刺 + 叠毒 + 抽取 Boss 身上的幽魂穿刺 |
| **1** | **虚空之刃（`Ethereal Knives` / EK）** · Tier 1 | `Dagger` | **穿刺供给器**：12 投射物（双持 +35% = 16 发）+ **250% more 穿刺幅度**；潜行释放不破潜且收束弹道 |
| **1** | **裹尸布（`Shroud`）** · Tier 1 | `Dagger` | **核心功能键**：7 秒瞬发位移打断后摇 + **8m 致盲**（直接触发二升华 `Stolen Sight`）+ 进潜行赋能下 3 刀 `Virulent Burst` |
| **10** | **瘟疫使者（`Plague Bearer`）** · Tier 4 | 精神占用开服看面板确认（暂按 ~30 精神预留） | 存 6% 毒伤，Boss 战释放打额外一层不占上限的坏死性中毒 |
| **26** | **瘟疫之捷（`Herald of Plague`）** · Tier 8 | 30 Spirit | **清图质变**：1.0 改为击杀扩散目标身上**全部普通毒** |
| **31** | **绝望（`Despair`）** · Tier 9 | 无 | **双吃诅咒**：-25% 混沌抗，同时放大 **毒伤 + 幽魂穿刺混沌爆伤 + 神经毒素累积速度** |
| **36** | **凋零光环（`Withering Presence`）** / **鬼舞（`Ghost Dance`）** | 30 Spirit | 拿满 60 Spirit 后的第二个常驻光环（攻坚选凋零 +50% 易伤，保命选鬼舞受击回 ES） |

**结论：`Viper Strike`、`Ethereal Knives` 与 `Shroud` 全部是 Tier 1 / 角色 1 级解锁。** 1–21 级（一试炼前）与刺客毒流 100% 相同，22 级拿到渗透者一升华立刻质变。

---

## 一、双核联动：毒蛇打击 × 幽魂穿刺 × 神经毒素

### 1.1 两大核心技能本体

| 项目 | 毒蛇打击（`Viper Strike`） | 虚空之刃（`Ethereal Knives`） |
|---|---|---|
| 解锁 | **Tier 1 / 1 级** | **Tier 1 / 1 级** |
| 攻击伤害 / 攻速 | **164%** / 85% 基础 | **94%**（Lv.20） / 75% 基础 |
| 需求 | `Dagger`（双持两把分别命中，-25% less，**+1 毒层上限**） | `Dagger`（双持投射物数量 **+35%**，即 12 → **16 发**） |
| 核心机制 | 命中必中毒（100% more 毒幅度）；远点自动冲刺触发 `Virulent Burst`（1.4m AoE，200% more 毒幅度）；伏击赋能下 3 刀必触 Burst | 命中必施加穿刺，自带 **250% more 穿刺幅度**；**从潜行释放不打破潜行也不后跳**，改为发射收束幽魂匕首直接施加幽魂穿刺 |

### 1.2 渗透者如何把这套组合变成“生存轮椅”

```text
【普通刷图】：全程单键 Viper Strike 远点冲刺 → Virulent Burst + Herald of Plague 全毒扩散
（完全不需要按 Ethereal Knives，跟刺客毒流一样省手）

【精英 / 章节 Boss】：
1. Shroud（8m 致盲 Boss 触发 Stolen Sight：+20% more 命中/闪避，降敌 30% 暴击率；同时进潜行）
2. 潜行中朝 Boss 丢 1–2 发 Ethereal Knives（不破潜！瞬间铺满 250% more 幽魂穿刺）
3. Viper Strike 破隐伏击冲刺抽取穿刺：
   ├─ 吃满 3 次 Virulent Burst 赋能 + 双持高倍叠毒
   ├─ 触发 Maligaro's Workshop：抽取穿刺转为混沌伤 + 1.5m 60% 储存伤害混沌范围爆
   ├─ 混沌范围爆累积 Neurotoxin（神经毒素）→ 满 100% 触发：
   │    • Boss 完全定身 5 秒（无法移动、无法放技能，等于免费白打 5 秒！）
   │    • 目标承受混沌伤害提高 20%（你的所有毒伤 + 穿刺混沌爆全额吃满这 20% 易伤！）
   └─ 万一走位失误挨打：Perfect Crime（Scapegoat）自动造 Shade 帮你分摊 20% 击中伤害
```

### 1.3 为什么它比直接刺客开荒更稳？

| 痛点 | 直接刺客开荒（`Lethal Venom`） | 渗透者毒匕首开荒（本指南） |
|---|---|---|
| **一试炼风险** | 1.0 基础毒 4 秒，加速后仍 ~3.08 秒锁毒，存在锁死双持副手 / `Virulent Burst` 风险 | **`Target: Maligaro's Workshop` 零负面词缀**，纯正收益 |
| **DoT 出伤慢挨打** | 无硬控，脆皮怕连续重击 | **5 秒完全定身（Neurotoxin）** + **20% 伤害分摊（Perfect Crime）** + 致盲降敌 30% 暴击 |
| **Despair / 枯萎收益** | 只放大毒伤 | **双吃**：同时放大毒伤 + 幽魂穿刺混沌伤害 + 神经毒素累积速度 |
| **终局转向成本** | 零洗升华 | 装备、匕首、敏智加点 **100% 复用**；终局需跨升华切回刺客（实际入口与金币成本开服待核） |

---

## 二、Act 1–4 详细路线（1–52 级）

> **数据来源**：Act 1–4 永久任务奖励（16 武器套天赋点 / 30% 元素抗性 / 60 精神 / 生命与魔力）均来自 poe2brain 实测 `QuestRewards.lua`；与刺客毒流完全一致。

### 2.0 先看全局：Act 1–4 白送的东西与武器套分工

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

> **零操作白嫖武器套天赋**：
> - **武器套 I（双持高物理匕首）**：16 点全投向 **中毒幅度 + 攻击速度 + 持续伤害 / 混沌伤害**。
> - **武器套 II（绑定 `Despair` / `Plague Bearer`）**：16 点全投向 **诅咒效果 + 诅咒范围 + 持续时间 + 致盲效果幅度**（注意：`Stolen Sight` 明文吃**致盲效果幅度**词缀，堆高致盲效果能同步放大命中、闪避与暴击率）。

#### 永久抗性（累计 **+30%**）与永久精神（累计 **+60**）

| 类型 | 等级 | 区域 | 来源 | 奖励 |
|---|---|---|---|---|
| 抗性 | **2** | Clearfell | Beira | **+10% 冰霜抗性** |
| 抗性 | **30** | Spires of Deshar | Sisters of Garukhan Shrine | **+10% 闪电抗性** |
| 抗性 | **37** | Jiquani's Machinarium | Blackjaw | **+10% 火焰抗性** |
| 精神 | **11** | Freythorn | King In The Mists | **+30 精神** |
| 精神 | **36** | Azak Bog | Ignagduk | **+30 精神** |

#### 选择型奖励（渗透者毒流推荐）

| 等级 | 区域 | 来源 | **渗透者推荐** |
|---|---|---|---|
| **26** | Valley of the Titans | Medallion | **①+1 护符槽 + 30% 护符充能** |
| **35** | Venom Crypts | Venom Draught | **②30% 异常状态阈值**（防被毒/被控断节奏） |
| **51** | Eye of Hinekora | Tribal Medicine | **②偏斜值 + ES 充能**（配合高闪避与 Shade 分摊极硬） |
| **51** | Abandoned Prison | Goddess of Justice | **①30% 生命药剂回复** |
| **52** | Halls Of The Dead | 三试炼 | Tawhoa **①+5 敏** / Tasalio **①+5 智** / Ngamahu **②+5% 火抗** |

---

### 2.1 Act 1（1–15 级）：1 级海滩双持起手，与刺客完全通用

#### 技能配置（按孔数演进：3 孔 → 4 孔 → 5 孔）

| 阶段 / 孔数 | 技能 | 推荐辅助连线 | 核心增益说明 |
| :--- | :--- | :--- | :--- |
| **Act 1（3 孔）** | **Viper Strike** | `Deadly Poison I` + `Escalating Poison` | 1 级直接成型（+1 层毒 + 高额毒效） |
| **Act 2–3（4 孔，25 级起）** | **Viper Strike** | `Deadly Poison II` + `Escalating Poison` + **`Swift Affliction II`**（刷图可换 `Bursting Plague`） | 1.0 为 `Swift Affliction II` 新增 **30% more 伤害型异常幅度** |
| **Act 4–6（5 孔）** | **Viper Strike** | `Deadly Poison II` + `Escalating Poison` + `Swift Affliction II` + **`Withering Touch`** | 1.0 移除 `Withering Touch` 的 25% less 惩罚，双持自动叠满 10 层枯萎（+50% 承受持续伤害；若开 `Withering Presence` 则改插 `Bursting Plague`） |
| **Boss 穿刺插件（1 级起）** | **Ethereal Knives** | 初期无孔即可；中后期可连 `多重投射` / `残暴` / `致盲（Blind）` | 专供 Boss / 精英铺穿刺，22 级一升华后直接触发幽魂穿刺混沌爆 + 5 秒定身；连 `致盲` 可在 `Shroud` 冷却时补致盲维持 `Stolen Sight` |
| **位移 + 致盲（1 级）** | **Shroud** | 中后期可连 `冷却恢复（Cooldown Recovery）` | 7 秒瞬发位移 + **8m 致盲**（核心触发 `Stolen Sight`）+ 进潜行 |

#### Act 1 重点
1. **1 级海滩白嫖双持**：捡起海滩第一把 `Glass Shank` 后**先不要装备**，点「在检查点复活（Respawn at checkpoint）」再领一把，1 级原地双持（伤害 ×1.5，毒层上限 +1）。
2. **过路天赋敏智对半点**——`Viper Strike` 与 `Ethereal Knives` 均同时要求敏捷与智力（13 级需 51 敏 / 51 智，满级需 86 敏 / 86 智）。
3. **2 级拿 Beira +10% 冰抗**、**11 级拿 King In The Mists +30 精神**、**15 级拿 Candlemass +20 最大生命**。
4. 6 级起商店留意副手带一把 **`Crone Knife`（4% 物理吸蓝基底）**，彻底解决前期蓝耗。

---

### 2.2 Act 2（15–30 级）：一升华 `马雷葛萝的工坊` + 26 级 `瘟疫之捷` 双质变

#### 新增技能与升华
*   **Lv.22 第一次升华（塞克玛试炼，拿 2 点）**：直奔 **`(小点)` → `Target: Maligaro's Workshop（马雷葛萝的工坊）`**！
    *   你的 `Ethereal Knives` 施加的所有穿刺立即变为 **幽魂穿刺（Spectral Impale）**：每次 `Viper Strike` 抽取穿刺都会打出混沌伤害 + **1.5m 范围 60% 储存伤害混沌爆**，并开始累积 **Neurotoxin（神经毒素）**，打满 100% 直接把精英/Boss **定身 5 秒 + 20% 混沌易伤**。
*   **Lv.25**：主技能升级 `Deadly Poison II` 并 4 孔补上 **`Swift Affliction II`**（或刷图用 `Bursting Plague`）。
*   **Lv.26**：开启 **`Herald of Plague`（30 Spirit）**——1.0 改为击杀扩散全部普通毒，清图质变。

#### Act 2 重点
1. **10 级已解锁 `Plague Bearer`**（4 阶精神宝石；精神占用开服看面板确认，暂按 ~30 精神预留），常驻存毒，Boss 战在定身窗口内引爆额外补 1 层坏死毒。
2. 16 级及时更换双 **`Skinning Knife`（1.65 APS 高速底子）**，避开 20 级冰伤底子 `Moon Dagger`；27 级换 `Engraved Knife`。
3. 拿齐 Keth / Deshar（+4 武器套天赋）、Valley of the Titans（+1 护符槽）、Spires of Deshar（+10% 闪电抗性，正好打 Act 2 Boss Jamanra）。

---

### 2.3 Act 3（30–45 级）：`绝望` 双吃 + 二升华 `窃取视觉` 攻防拉满

#### 新增技能与升华
*   **Lv.31 装备 `Despair（绝望）`**：-25% 混沌抗，同时放大你的**毒伤、幽魂穿刺混沌爆伤与神经毒素累积速度**，是渗透者毒流收益最高的单键增益。
*   **第二次升华（混沌试炼，累计 4 点）**：点 **`(小点)` → `Stolen Sight（窃取视觉）`**。
    *   `Shroud` 自带 **8 米范围致盲**（也可给 `Ethereal Knives` 挂 `致盲` 辅助），敌人被致盲后暴击率降低 **30%**，同时你获得常驻 **`+20% more 命中值 / +20% more 闪避值 / +30% 暴击率`**，彻底告别近战/投射物 Miss 并大幅拉高闪避硬度。

#### Act 3 重点
1. 33 级换双 **`Obsidian Dagger`**，双匕首分别插 **`Mind Rune`**（5–8% 物理吸蓝）与 **`Body Rune`**（5–8% 物理吸血）。
2. 36 级打 Azak Bog 拿满 **60 Spirit**：在 `Herald of Plague`（30）之外，补开 **`Withering Presence`（凋零光环，30，自动叠 10 层枯萎 +50% 易伤）** 或 **`Ghost Dance`（鬼舞，30，受击瞬回 ES 防猝死）**。
3. 37 级拿 Blackjaw +10% 火抗（30% 全抗拿齐）；避开 39 级 `Bloodletting Dagger`。

---

### 2.4 Act 4（45–52 级）：三升华 `完美犯罪` 20% 硬减伤收尾

*   **第三次升华（累计 6 点）**：点 **`(小点)` → `Perfect Crime（完美犯罪）`**。
    *   赋予持久触发技 **`Scapegoat（替罪羊）`**（3 秒 CD，受击自动在身边造一个 1,433 血的 Shade），且**来自击中的 20% 伤害优先由最近的 Shade 承担**。配合 `Stolen Sight` 的 +20% more 闪避、致盲 -30% 敌暴击与 `Ghost Dance`，战役期几乎告别猝死。
*   45 级换 `Mail Breaker` → **49 级换双 `Kris Knife`（1.65 APS 高速毕业过渡底子）**。
*   拿齐 Isle Of Kin / Trial Of The Ancestors 最后 4 点武器套天赋（累计 16 点），以及 Halls of the Dead 的 +5 敏 / +5 智 / +5% 火抗。

---

### 2.5 Act 1–4 逐段检查清单

#### Act 1（1–15）
- [ ] Lv.1 海滩复活白嫖双 `Glass Shank` 直接双持；拿 `Viper Strike` + `Ethereal Knives` + `Shroud`
- [ ] Lv.2 Clearfell 拿 Beira（+10% 冰抗）；Lv.6 副手淘 `Crone Knife` 吸蓝
- [ ] Lv.10 Hunting Grounds + Lv.12 Ogham Farmlands（+4 武器套天赋）；Lv.11 King In The Mists（+30 精神）
- [ ] Lv.15 Candlemass（+20 最大生命）；过路天赋保持敏智对半点

#### Act 2（15–30）
- [ ] Lv.16 换双 `Skinning Knife`（避开 20 级 `Moon Dagger`）；Lv.27 换 `Engraved Knife`
- [ ] **Lv.22 塞克玛一试炼**：点出 **`Target: Maligaro's Workshop`**（2 点，幽魂穿刺 + 5 秒神经毒素定身）
- [ ] Lv.25 升级 `Deadly Poison II` + 4 孔补 `Swift Affliction II`；常驻 `Plague Bearer`
- [ ] Lv.26 开启 **`Herald of Plague`**（30 Spirit）；拿齐 Keth / Deshar / Valley of the Titans / Spires of Deshar

#### Act 3（30–45）
- [ ] Lv.31 装备 **`Despair`**（放武器套 II 吃诅咒天赋）；Lv.33 换 `Obsidian Dagger` 插 `Mind Rune` + `Body Rune`
- [ ] **混沌二试炼**：点出 **`Stolen Sight`**（累计 4 点，致盲换 +20% more 命中/闪避）
- [ ] Lv.34 Jungle Ruins + Lv.44 Aggorat（+4 武器套天赋）；Lv.36 Azak Bog（累计 60 Spirit，双开 `Withering Presence` 或 `Ghost Dance`）；Lv.37 Blackjaw（+10% 火抗）

#### Act 4（45–52）
- [ ] **三试炼**：点出 **`Perfect Crime`**（累计 6 点，受击造 Shade 分摊 20% 击中伤害）
- [ ] Lv.49 换双 `Kris Knife`（1.65 APS）；拿齐 Act 4 最后 4 点武器套天赋与 Halls of the Dead 敏/智/火抗

---

## 三、清图操作（与刺客毒流一致，纯单键平推）

1. **普通怪群：绝不需要按 `Ethereal Knives`**。保持与刺客轮椅流完全相同的操作——鼠标点怪群稍远或中心那只，按 **`Viper Strike`** 触发自动冲刺 + `Virulent Burst`（1.4m AoE），26 级开 `Herald of Plague` 后打死一只全群扩散毒爆，**打完就走**。
2. **遇到难缠稀有怪（黄怪）**：顺手按一下 **`Shroud`**（致盲触发 `Stolen Sight` + 进潜行）→ 丢 1 发 **`Ethereal Knives`** → **`Viper Strike`** 破隐冲刺抽穿刺，往往直接触发 1.5m 混沌范围爆并把黄怪定身 5 秒原地融化。
3. **被怪群围住**：直接按 **`Shroud`** 瞬发位移脱身并致盲周围 8 米怪物；就算吃了一记流弹，三升华 **`Scapegoat`** 也会自动造 Shade 帮你分摊后续 20% 伤害。

---

## 四、Boss 战操作（双键控杀循环）

### 4.1 标准 Boss 战循环（22 级拿到 `Maligaro's Workshop` 后）

```text
1. 起手减抗：31 级后先挂 Despair（-25% 混沌抗，同时放大毒伤 + 幽魂穿刺 + 神经毒素累积）
2. 潜行铺穿刺：按 Shroud（致盲 Boss 触发 Stolen Sight + 进潜行）→ 朝 Boss 丢 1–2 发 Ethereal Knives（不破潜，铺满 250% more 幽魂穿刺）
3. 破隐抽取 + 叠毒：立刻按 Viper Strike 冲刺破隐（吃满 3 次 Virulent Burst + 抽取幽魂穿刺打出 60% 混沌范围爆，快速推高 Neurotoxin 累积条）
4. 5 秒免费定身窗口：Neurotoxin 满 100% 定身 Boss 5 秒 + 20% 混沌易伤 → 站桩猛叠 Viper Strike + 引爆攒满的 Plague Bearer（补坏死毒）
5. 12 秒免疫期稳健拉扯：定身结束后 Boss 有 12 秒 Neurotoxin 免疫，期间像传统毒流一样「每 4 秒补一次毒 + 专心走位躲大招」，等免疫结束再开下一轮 Shroud → EK → 毒蛇控杀
```

### 4.2 Neurotoxin 触发门槛提醒
*   神经毒素的累积公式为：**每造成目标异常状态阈值 5% 的混沌伤害 = 1% 累积**，且 **8 秒内未续会清零**。
*   因此打高血量章节 Boss 时，**匕首物理白字不能落后当前等级太多**——物理白字越高，`Ethereal Knives` 储存的穿刺伤害越高，抽取时 60% 混沌爆伤就能更快把 Boss 打进 5 秒定身窗口。

---

## 五、1.0 特有机制与渗透者专属要点

### 5.1 毒与穿刺的完美共振：物理底子一鱼两吃
*   `Viper Strike` 的中毒只吃**物理 + 混沌伤害**（不吃元素点伤）。
*   `Ethereal Knives` 的穿刺吃**物理击中伤害**，经过 `Maligaro's Workshop` 变成幽魂穿刺后，抽取时转化为**混沌范围伤害**。
*   结果：**你只需要无脑堆高物理白字匕首 + `Despair` 减混沌抗 + 枯萎**，就能同时把毒伤、穿刺混沌爆伤和神经毒素定身速度全部拉满，没有任何属性浪费。

### 5.2 1.0 天赋树删光穿刺来源后的唯一解法
*   1.0 移除了天赋树上全部通用穿刺与致盲来源，且穿刺上限由 60 砍至 20。
*   本构筑完全不花任何天赋点找穿刺或致盲：穿刺由 1 阶技能 **`Ethereal Knives`**（自带 100% 穿刺 + 250% more 穿刺幅度）白嫖，致盲由 1 阶技能 **`Shroud`**（8m 致盲）或辅助宝石白嫖。

### 5.3 技能冷却新规则红利
*   1.0 改为技能生效后才进入冷却（被打断不吃 CD），且 `Shroud` 本身可瞬发打断攻击后摇，Boss 战放 `Despair` 或 `Plague Bearer` 遇险时可随时按 `Shroud` 取消保命。

---

## 六、升华：渗透者 8 点加点顺序（兼顾开荒与后期洗点）

渗透者升华树 4 条分支**各自均有前置小点**，角色上限 **8 点**：

| 试炼 | 节点路径（含前置小点） | 累计点数 | 核心作用 |
|---|---|---|---|
| **1（Act 2 ~22 级）** | `(+15% 穿刺幅度)` → **`Target: Maligaro's Workshop`** | 2 点 | 穿刺转幽魂穿刺（混沌爆伤）+ 抽取施加 **Neurotoxin**（满 100% **定身 5 秒 + 20% 混沌易伤**） |
| **2（Act 3）** | `(+15% 致盲效果)` → **`Stolen Sight`** | 4 点 | 致盲敌人暴击率 -30%；存在范围内有致盲敌人时获得 **+20% more 命中 / +20% more 闪避 / +30% 暴击率** |
| **3（Act 4）** | `(+20% 分身生命)` → **`Perfect Crime`** | 6 点 | 赋予 **`Scapegoat`**（受击 3 秒 CD 造 1,433 血 Shade）+ **20% 击中伤害优先由最近的 Shade 承担** |
| **4（终局 2 选 1）** | **选项 A（稳健通用）**：`(+8% CDR)` → **`Expert Planning`**；**选项 B（留守渗透者纯输出）**：`(+15% 穿刺幅度)` → **`The Grand Heist: Maligaro's Perfection`** | 8 点 | **选项 A**：合计 38% CDR + 非瞬发技能 +1 充能（加速 `Shroud` / `Scapegoat` / `Plague Bearer`）；**选项 B**：击中额外抽取 1 层穿刺 + 赋予 1 级 `Maligaro's Extraction`（6m 抽最多 50 层穿刺） |

> **若目标明确是“75+ 级切回刺客”**：四试炼前你甚至不需要纠结选项 A/B——拿完前 6 点（`Maligaro's Workshop` + `Stolen Sight` + `Perfect Crime`）已经足以无痛打通 Act 6 与早期异界，凑齐刺客终局套件后再跨升华切回刺客即可（实际入口与金币成本开服待核）。

---

## 七、装备优先级与武器选择（与刺客毒流 100% 通用）

| 优先级 | 属性 | 说明 |
|---|---|---|
| ★★★★★ | **匕首物理伤害** | 同时决定毒伤基础 + 幽魂穿刺储存伤害 + 神经毒素定身速度 |
| ★★★★★ | **生命** | 暗影生命池薄，血量全靠胸甲/头/腰/首饰找 |
| ★★★★☆ | **抗性（三系 75% + 混沌抗）** | 1.0 暴露改 -30% 元素抗，抗性永远是底线 |
| ★★★★☆ | **中毒幅度 / 混沌伤害 %** | 混沌伤害 % 同时放大毒伤与幽魂穿刺混沌伤害 |
| ★★★☆☆ | **攻击速度** | 更快叠毒、更快抽取穿刺 |
| ★★★☆☆ | **致盲效果幅度（顺手即可）** | 同步放大 `Stolen Sight` 的命中、闪避与暴击率加成 |
| ❌ | 元素点伤（冰/火/电） | 对中毒与穿刺均贡献为 **0**，买刀避开 |

### 7.1 尽早双持 + 过渡匕首避坑表（与刺客完全一致）
*   **双持红利**：双持 `Viper Strike` 伤害 ×1.5 且 **+1 毒层上限**；双持 `Ethereal Knives` 投射物数量 **+35%**（12 → 16 发），**1 级海滩复活白嫖两把直接双持**，之后换刀尽量成对更换（1.0 取两把平均攻速）。
*   **核心过渡底子**：`Lv.1 Glass Shank` → `Lv.6 Crone Knife`（副手 4% 物理吸蓝神器）→ `Lv.16 Skinning Knife`（1.65 APS）→ `Lv.27 Engraved Knife` → `Lv.33 Obsidian Dagger` → `Lv.45 Mail Breaker` → `Lv.49 Kris Knife`（1.65 APS 毕业过渡）→ `Lv.65 Cinquedea`。
*   **严格避坑**：跳过 `Lv.20 Moon Dagger`（冰伤底子）与 `Lv.39 Bloodletting Dagger`（1.50 APS 法术底子）。
*   **1.0 符文白嫖**：Act 1–3 双刀插 **`Mind Rune` + `Body Rune`** 实现双吸永动；Act 4+ 主手换插 **`The Idol of Thruldana`**（+1 毒层上限）。
*   **物品过滤器**：直接复用仓库已校验的 **[刺客毒流 1.0 开荒物品过滤器](../05-filters/poe2_1.0.0_assassin_poison_leveling.filter)**（高亮需求 100% 相同）。

---

## 八、1.0 药剂与 Charm：生存第二根拐杖

*   **6 个护符（Charm）槽全部插满**：解冻、止血、解毒、灭火、接地、防眩晕。
*   **药剂天赋**：1.0 药剂回复率 ×2.5、每秒充能 ×2.5 且药剂加成改为固定持续时间，配合渗透者 `Stolen Sight`（+20% more 闪避）与 `Perfect Crime`（20% 分摊），生存体验比刺客稳出整整一档。

---

## 九、操作速查表

### 清图
| 情况 | 操作 |
|---|---|
| 普通怪群 | **只按 `Viper Strike`** 点稍远/中心怪冲刺 → `Herald of Plague` 扩散，打完就走 |
| 难缠稀有怪 | `Shroud`（致盲 + 潜行）→ `Ethereal Knives` ×1 → `Viper Strike` 抽穿刺定身秒杀 |
| 被怪群围住 | 立刻按 `Shroud` 瞬发位移 + 8m 致盲脱身 |

### Boss 战
| 阶段 | 操作 |
|---|---|
| 起手减抗 | 挂 `Despair`（-25% 混沌抗） |
| 控杀爆发 | `Shroud`（进潜行 + 致盲）→ 丢 1–2 发 `Ethereal Knives`（不破潜铺穿刺）→ `Viper Strike` 破隐抽穿刺 |
| 5 秒定身窗 | Boss 中 Neurotoxin 定身 5 秒 + 20% 混沌易伤 → 全力连打 `Viper Strike` + 放 `Plague Bearer` |
| 12 秒免疫期 | 每 4 秒补 1 次毒，专心走位躲技能，等免疫结束再循环 |

### 心法三句话
1. **小怪单键毒蛇冲，Boss 潜行飞刀抽。**
2. **武器只看高物理，双刀同步一起换。**
3. **5 秒定身猛输出，12 秒免疫稳走位。**

---

## 十、Act 5–6 与终局准备清单

### Act 5–6（52–65+ 级）
- [ ] 完成三升华拿到 **`Perfect Crime`**（累计 6 点：工坊 + 窃取视觉 + 完美犯罪）
- [ ] 双持同步升级至 `Lv.49 Kris Knife` / `Lv.52 Parrying Dagger` / `Lv.56 Arcane Dirk`
- [ ] **6 个护符槽全满**，三系元素抗性 75% 且混沌抗不为负
- [ ] 核查 Act 1–4 永久奖励全部拿齐（16 武器套天赋 + 30% 抗性 + 60 精神）

### 异界初期备装（准备切回刺客前）
- [ ] 利用渗透者高容错底盘稳刷 T1–T10 异界图鉴攒通货与 15–30 万洗点金币
- [ ] 提前确定你的终局目标（下节 12.4 三条路），**凑齐核心装并确认跨升华切换入口与金币成本后再切，不要裸装强洗**

---

## 十一、常见坑

| 坑 | 为什么 | 怎么办 |
|---|---|---|
| **刷白怪每波都按 `Ethereal Knives`** | 徒增操作疲劳且拖慢清图节奏 | 小怪全程只按 `Viper Strike`，EK 只留给黄怪和 Boss |
| **没进潜行就贴脸狂丢 `Ethereal Knives`** | 非潜行释放会强制后跳且散射宽、容易漏刀 | 养成 `Shroud` 进潜行后再丢 EK 的习惯（不破潜、不后跳、收束全中） |
| **点了 `Stolen Sight` 却从来不按 `Shroud` / 不带致盲** | 存在范围内没有被致盲的敌人就吃不到 +20% more 命中/闪避 | Boss 战起手必按 `Shroud`（8m 致盲），或给 EK 连 1 颗 `致盲` 辅助 |
| **以为 `Perfect Crime` 第一下就能减伤** | `Scapegoat` 在受击时才造 Shade，首击无 Shade 可分摊 | Boss 战进场按 `Shroud` 本身就会留 1 个 Shade，首击就能吃满 20% 转移 |
| **买高元素白字匕首或单持/混搭慢刀** | 元素不贡献毒与穿刺；慢刀拉低双持平均攻速 | 死盯**纯物理白字**，尽量两把同速一起换 |

---

## 十二、进阶技巧与「后期切回刺客」终局衔接

### 12.1 用 `Shroud` 提前造 Shade，吃满首击 20% 减伤
*   `Perfect Crime` 的 20% 伤害转移需要附近已有 Shade。Boss 战起手按 `Shroud` 进潜行时，会在原地留下一个 Shade——这让你在**哪怕吃下第一记 Boss 技能时就能直接触发 20% 转移减伤**，完美补齐 `Scapegoat`“首击无 Shade”的空窗。

### 12.2 武器套 II 堆致盲效果，白嫖双倍 `Stolen Sight`
*   `Stolen Sight` 的基础值为 +20% more 命中、+20% more 闪避、+30% 暴击率，且明确吃**致盲效果幅度**词缀。若天赋树顺路能摸到 50% 提高致盲效果，直接变成 **+30% more 命中 / +30% more 闪避 / +45% 暴击率**，攻防血赚。

### 12.3 毒层上限的利用
*   双持 `Viper Strike`（+1）+ `Escalating Poison`（+1，20% 品质再 +1）+ 主手 `The Idol of Thruldana`（+1），与刺客毒流一致，但渗透者**完全没有 `Lethal Venom` 的非坏死毒互斥锁死问题**，每一层普通毒都能实打实叠满。

### 12.4 终局三岔路口：后期如何切回刺客（或留守渗透者）

当你用渗透者稳稳打通 Act 6 并刷完早期异界后，手里的双持匕首、敏智属性与毒系宝石可复用到以下 3 套终局盘（其中路线 A/B 涉及跨升华切换，实际入口与金币成本开服待核）：

| 终局路线 | 何时切换 / 核心门槛 | 升华与换装成本 |
|---|---|---|
| **路线 A · 切回刺客 `Eclipse + 3 Shade` 爆发流**（主推攻坚）；见 [刺客终局转型指南](poe2_1.0.0_assassin_endgame_eclipse_zh.md) ｜ [终局过滤器](../05-filters/poe2_1.0.0_assassin_endgame_eclipse.filter) | Lv.75+，攒齐双持高本地暴击 `Cinquedea / Kris Knife` + 暴击率手套 + 精神护符（120 Spirit 双开 `Grim Bargain`（60）+ `Cloak of Darkness`（60，联动待测）） | 跨升华切回刺客 8 点（入口与金币成本开服待核；`Elusive Shade → Dark Fortune` + `Marked for Death` + `Lethal Venom / Reaper's Touch`）；普通天赋洗向暴伤/暗影；获 **5.0~5.25 倍**爆发乘区 |
| **路线 B · 切回刺客「0.01s 瞬逝毒」永动机**（高造价纯毒天花板）；见 [刺客分析第 9.4 节](../02-analysis/poe2_1.0.0_assassin_analysis_zh.md) | 终局高通货，确认 1.0 新树 68 珠宝孔可用并买齐永恒珠宝 **`Undying Hate`（征服 Amanamu，洗多 `Fast Rot`）** + 血脉辅助 **`Cadi's Ire`** | 跨升华切回刺客点 **`Lethal Venom`**（入口与金币成本开服待核）；将普通毒持续压至 **0.01–0.18 秒**，实现每秒高频抽 **50%** 概率无限叠 **16 秒**坏死毒（1.0.0 JSON 期望叠层翻倍）；其余毒系防具与敏智底子几乎全套沿用 |
| **路线 C · 留守渗透者（混沌穿刺 + 毒双修终局）**；见 [渗透者分析](../02-analysis/poe2_1.0.0_infiltrator_analysis_zh.md) | 非常喜欢 5 秒定身 + 20% 减伤的安逸手感，不想折腾 `Eclipse` 窗口或天价珠宝 | **零洗升华**；四试炼补 `Maligaro's Perfection`（击中额外抽 1 层穿刺 + `Maligaro's Extraction`）或 `Expert Planning`，持续升级高物理双匕首即可稳刷终局 |

---

## 十三、如果你连双键都嫌麻烦

*   **渗透者极简底线**：日常刷图你本来就只按 **`Viper Strike`** 一键到底；遇到 Boss 如果懒得按 `Despair` 和 `Plague Bearer`，只保留「**`Shroud` 进潜行 → 丢 1 发 `Ethereal Knives` → `Viper Strike` 连打**」这一个 3 秒动作，就能白嫖 5 秒定身和 20% 硬减伤。
*   如果连 Boss 战按一下 `Ethereal Knives` 都嫌多余，直接走 **[刺客毒蛇打击开荒轮椅指南](poe2_1.0.0_assassin_leveling_wheelchair_zh.md)** 的第 13 节纯单键底线。

---

## 十四、数据可信度

| 数据 | 来源 | 置信度 |
|---|---|---|
| `Viper Strike` 与 `Ethereal Knives` 数值、潜行不破潜及双持 +35% 投射物 | `assets/skills/Viper_Strike.txt` / `Ethereal_Knives.txt` | **高** |
| 渗透者升华数值（`Maligaro's Workshop` 60% 混沌爆、`Neurotoxin` 5 秒定身 / +20% 混沌易伤 / 12 秒免疫、`Stolen Sight` 20% more 命中闪避 / 30% 暴击、`Perfect Crime` 20% 转移 / 1433 血 Shade） | 官方 4K 升华树原图（`04-reference/poe2-shadow-1.0-infiltrator-tree-analysis.md`） | **高** |
| 1.0 中毒 4 秒 / `Herald of Plague` 全毒扩散 / `Plague Bearer` 6% 坏死毒 / 穿刺上限 20 | 1.0.0 PN 原文（`01-patchnotes/poe2_1.0.0_patchnotes.md`） | **高** |
| Act 1–4 永久奖励（16 武器套天赋 / 30% 抗性 / 60 精神）与匕首过渡基底 | poe2brain 0.5.5 实测 | **高** |
| 高血量章节 Boss 的实际 Neurotoxin 累积速度与 PoB2 实测 DPS | 本地 poe2brain 已同步 1.0.0 数据集，但 PoB2 引擎树仍为 0.5 版并以 1.0 overlay 补齐，未经 PoB2 真实数值表实测 | **待实测 ⚠️** |
| 终局切回刺客「0.01s 瞬逝毒」在 1.0 新树 63 珠宝孔的 `Fast Rot` 摆位可行性 | 完整 1.0 天赋树 JSON 未发布 | **待 JSON 落地 ⚠️** |
| 跨升华切换（渗透者 ↔ 刺客）的实际入口与金币成本 | 1.0 正式服待核 | **待核 ⚠️** |

---

## 十五、一句话

**渗透者毒匕首开荒 = 刷图单键 `Viper Strike` 轮椅平推，打 Boss 多按一个潜行 `Ethereal Knives` 换 5 秒完全定身 + 20% 混沌易伤 + 20% 伤害分摊，零负面词缀稳通战役，终局 100% 复用装备，目标刺客时再跨升华切换（入口与金币成本待核）冲刺 `Eclipse` 或瞬逝毒天花板。**
