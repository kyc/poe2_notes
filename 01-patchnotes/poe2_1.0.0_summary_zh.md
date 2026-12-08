# PoE2 1.0.0 正式版 Patch Notes 中文速览

> 原文：<https://pathofexile2.com/news/683> — **Content Update 1.0.0 — Path of Exile 2: Full Release**
> 发布：2026-12-08 01:14 UTC（JST 2026-12-08 10:14）· 作者 Stacey_GGG
> 完整英文原文：[poe2_1.0.0_patchnotes.md](poe2_1.0.0_patchnotes.md)（2070 行，全文未删改）

## 0. 关键时间点

| 事件 | UTC | 日本时间 (JST) | 北京时间 |
|---|---|---|---|
| 服务器关闭（预下载开始） | 2026-12-11 07:00 | 12-11 16:00 | 12-11 15:00 |
| **1.0 正式开服** | 2026-12-11 19:00 | **12-12 04:00** | **12-12 03:00** |

- 1.0 起 PoE2 **退出抢先体验、转为免费游戏**，新增 macOS 客户端（独立版 + Steam）与土耳其语。
- 抢先体验（EA）赛季角色创建已关闭，但所有 EA 角色与物品仍可访问；EA 角色自动迁入永久 EA 联盟。
- 新挑战联盟 **Conquerors of Wraeclast**（征服者，官方中文名待公布），含 SC / HC / SSF 变体，HC 死亡后下沉到对应 SC 联盟。

## 1. 内容规模

- **完整六章战役**：新增 Act 5、Act 6，共 24 个新区域、18 个新 Unique Boss、20+ 新 Champion 稀有怪、120+ 新基底物品；**Interludes 章节被整体移除**（相关内容分散到别处）。
- **两个新职业**：
  - **Duelist（决斗者）**：Ascendancy 为 **The Knight（骑士）** 与 **The Master at Arms（武备大师）**；23 个新技能（Cyclone、Perforate、Eviscerate、Rain of Steel、Worldcutter、Arcane Parry…）；新增 20+ 单手剑、20+ 双手剑基底。
  - **Shadow（暗影）**：Ascendancy 为 **The Assassin（刺客）** 与 **The Infiltrator（渗透者）**；29 个新技能（Blade Vortex、Ethereal Knives、Fire/Freezing/Poison/Null Trap、Whirling Blades、Viper Strike…）；新增 20+ 匕首、20+ 陷阱基底。
- 其他新技能：Molten Forge（锤）、Blood Rage（矛）、Spirits of Solerai（魔巫光环）、Soul Extraction（混沌）。
- **Unique 装备**：**66 件全新 + 43 件重做**（"让 Unique 变强"是本版重点之一）。

## 2. 核心机制改动（对构筑影响最大）

### 2.1 流血 / 中毒 / 点燃
- **Bleeding 基础幅度 15% → 30%**（预减伤物理 DPS 占比翻倍），怪物身上基础持续 5s → **8s**（玩家与召唤物不变）。
- **Poison 基础持续 2s → 4s**；新增 **Necrotic Poison（坏死毒）**，不占用毒层上限；**毒气云现在只施加 1 层 Necrotic Poison**（不再反复叠毒）。
- **Ignite 基础持续 4s → 5s**；Wildfire 等点燃扩散间隔 1s → 0.5s。
- 天赋树上**移除了流血/中毒相关来源（含 Incision）**——"更难施加、但更强"。

### 2.2 暴击体系
- **Critical Weakness** 改为 **+1% 总暴击率**（不再受"暴击率 % 加成"缩放），基础持续 8s，**上限 10 层**（原 20）。
- 天赋树**移除了几乎所有"增加暴击率"来源**，改为"暴击命中后的条件伤害 / 暴击伤害加成"，防止轻松堆到 100% 暴击。
- 武器上的暴击率词缀改为**本地暴击率（57-66% T1）**；**手套不能再出暴击伤害、改为可出暴击率**；珠宝不再出暴击率。

### 2.3 破甲 / 穿刺 / 冻结
- **Armour Break 与 Fully Broken Armour 基础持续 12s → 15s**；Fully Broken 增伤 20% → **25%**；Sundered Armour 追加 20% → **25%**。
- **Impale 上限 60 → 20 层**，但更易施加且天赋树新增专精；从中毒目标身上"抽取穿刺"会**爆炸**（1.5m 内不可缩放副伤）。
- **Freeze / Pin 可被多次 Consume**（普通/魔法 1 次、稀有 2 次、Unique 3 次），不再一次消耗即免疫。

### 2.4 新关键词
- **Decay（腐朽）**：Contagion / Essence Drain / Profane Ritual 等混沌技能施加的 debuff，可被 Soul Extraction 等"消耗 Decay"的技能移除换取巨额伤害。
- **Opening Blows（开场重击）**：替代原"满血敌人"判定——普通怪 ≥65%、魔法 ≥80%、稀有 ≥90%、Unique ≥95% 生命时算 Opening Blow。
- **Necrotic Poison**：见上。

### 2.5 防御与资源
- **Charm 槽位 3 → 6**。
- **Flask 全面重做加强**：天赋上"药剂期间加成"改为**固定持续时间**；魔力药剂回复率天赋值 ×2.5（多为 25%）、生命回复 ×2（多为 20%）、每秒充能 ×2.5（多为 0.25/s）。目标是让药剂投入与吸血投入等价。
- **Exposure（元素暴露）默认 -30% 元素抗**（原 -20%）。
- **Withered** 改为 **5% increased Damage over Time taken**（不再只加混沌承伤），仍可叠 10 层。
- **Corrupted Blood 完全重做**：现在是"受到伤害时额外流失生命"的 debuff，默认上限为最大生命的 50%，受伤流失生命会等量清除 2 倍腐血。
- **Sekhemas 试炼**中打到 Ward 现在也会掉 Honour。

### 2.6 其他战斗规则
- **Combo 衰减固定 6 秒**（不再按技能/辅助单独设定）。
- **双持**：一次攻击用双武器的技能统一按平均攻速；交替武器的技能仍按各自攻速。
- **技能冷却**改为"效果开始"时才进入冷却（被打断不再吃冷却）；绕过冷却会重置冷却。
- **Jagged Ground** 基础 4s，默认给范围内敌人 **40% 减速**。
- **Rite of the Passage 的 Spirit 祝福全套重做**：Owl / Serpent / Primate / Bear / Boar / Ox / Wolf / Stag / Cat 九种附身各给一套新加成（多为 30% increased Damage、额外元素/混沌伤害、减伤或回复），并各自周期召唤对应的灵兽。
- **Total Attack Time → Added Attack Time**：位移/挥击类技能现在能吃满全局攻速加成，同时保持"武器不主导攻速"的设计目标。

## 3. 天赋树（这是本版最大的结构性改动）

- 由于改动量巨大，**所有现有角色获得免费天赋重置**。
- **珠宝孔不再出现在属性主干道上**，改为藏在 Notable 之后/连接处，全树共 **63 个珠宝孔**。丢失珠宝的角色可用 `/reclaimjewels` 取回。
- 新增约 **522 个**主题天赋：决斗者 140、暗影 166、猎手 31、裂隙(Fissure) 22、碎片技能 20、图腾 37、物理法术+Pin 23、魔力药剂 23、药剂 35、Decay 12、Recoup 速度 5、点燃速度/火伤 8。
- **新 Keystone**：
  - **Emergency Aid**：Companion 低血时使用你的生命药剂。
  - **Trarthan Ingenuity**：任意主手武术武器都能用 Grenade 技能，但每次消耗 10 点魔力药剂充能。
  - **Arcane Archery**：持弓时可再装备法杖，但法杖加成 -50%。
  - **Withering Disintegration**：你施加的 Withered 也提高混沌直伤承伤，**但你不造成任何持续伤害**。
  - **Indomitable Will**：把"基于最大 ES 的眩晕/异常阈值"改为基于最大魔力。
  - **Embrace the Night**：**没有 Spirit**，改为 100 基础 Nightguard（每级 +10），伤害先从 Nightguard 扣除，5 秒后恢复。
- **重做 Keystone**：Pain Attunement、Unwavering Stance、Dance with Death（移到达决斗者区，围绕 Parry 重做）。
- **移除**：天赋树上除 +2 Charge 的 Notable 外的几乎所有最大耐力/狂怒/暴击球来源（Notable 改为 +1），大量 Armour Break / Blind / Daze / Impale / 流血 / 中毒来源。

## 4. 技能

- **弩（Crossbow）整体重做**：弹药技能可在使用另一种弹药时**后台换弹**；费用改为"使用时支付"；手雷每发消耗 1 次冷却并成串齐射。Galvanic Shards ↔ Shockburst Rounds **互换名字与机制**（Galvanic Rounds 变成 T5 连锁闪电，Shockburst Shards 变成 T9 冲击脉冲）。
- **锤（Mace）**：多数技能移除攻速惩罚改为 Added Attack Time（双手锤整体更快）；Boneshatter 击晕给耐力球；Sunder 动作重做并保留动量。
- **Molten Fissure 系**：后震最小间隔 0.2s → 0.5s，**所有产生熔岩裂隙的技能后震伤害 -70%**。
- **召唤物**：Spectre / Tamed Beast 伤害计算修正——法术伤害与附加攻击伤害约 **-25%（10 级）/ -55%（20 级）/ -70%（30 级）**，但高威力召唤物获得更多附加伤害（Quadrilla +100%、Mighty Silverfist +363%）。
- **Banner**：不再共享全局上限，改为每种 1 个；需求 Glory 200 → 100，持续时间 10s，光环半径 4.5-6.1m。
- **图腾**：使用你的技能时消耗**你**的资源，并使用**你**的冷却；Ancestral Warrior Totem 不再消耗魔力。
- **Ancestral Boost**：现在总是生成 **2 个祖先**，按你的属性结算但造成 50% less 伤害。
- 混沌 DoT（Essence Drain 等）：早期略降、**后期大幅加强**（30 级 2368/s vs 原 1955/s）。
- **The Hooded One 现在可用金币重塑技能/辅助宝石**为对应类型的未切割宝石。

## 5. 辅助宝石

- **70 个新辅助**（含 Dismember I/II、Impaling Blade I-III、Puppet Master I/II、Galvanising Blades I/II、Elemental Penetration、Decay、Combustion、Overchannel…）+ **12 个新 Lineage Support**。
- **38 个辅助被移除**（Armour Break I-III、Bleed I-IV、Poison I-III、Pin II/III、Crackling Barrier、Volatility…）；**28 个改名**。
- **Brutality I/II 重做**：改为 "Gain 25%/30% of Damage as Extra Physical，Deal 50% less Elemental Damage"（不再"禁用元素/混沌"）。
- **Volatility buff 彻底移除**，相关辅助登录即删除。
- 火/冰/雷穿透合并为 **Elemental Penetration**（旧宝石自动转换）。

## 6. 装备与做装

- **法术技能等级词缀大幅削弱**（针对法系 gem level 一家独大）：
  - 法杖：全法术 +6 → **+4**；特定 tag +7 → **+5**；且**改为前缀**。
  - 法杖/魔杖：全法术 +4 → **+3**，tag +5 → **+4**，同样改为前缀。
  - 法器：+2 → **+1**，改为前缀。
  - 法杖/魔杖/法器的"增加法术伤害"前缀改为 **more** 类型，数值下调。
- **双手武术武器伤害系数 1.4 → 1.3 倍单手**；双手武器附加物理/元素词缀约 -9%。
- **大量武器基底攻速/暴击调整**（详见原文 Item Changes）。
- **盾牌拆分为 Tower Shields / Crest Shields / Targes 三类**；Targe 给 Parry 而非 Raise Shield。
- **品质硬上限 40% → 50%**。
- **珠宝**：半径类珠宝影响范围 **-30%**（含 Unique，现有物品同步受影响）；大部分珠宝词缀数值区间收窄；武器/技能类型专属暴伤不再出现在珠宝上。
- **腰带**：新增"药剂每秒 +0.56-0.62 充能"最高阶前缀；腰带基底 Charm 槽 +1-3 → **+1-2**。
- **戒指**：T1 元素/混沌伤害 27-30% → **35-40%**；护符 T1 法术伤害 27-30% → **39-45%**。
- **Fracturing Orb** 现在只能用于"至少 4 个可固定词缀"的稀有物品；**Desecrated 词缀不能固定**。
- 新增 **Soul Core of Vizoma**、7 个新 Aldur's Legacy 符文；Aldur 符文改为 **Socket-Bound**（不能再镶进 Martial Artist 纹身，可用 `/reclaimsocketboundtattooedrunes` 取回）。

## 7. 终局与联盟

- **Core Atlas Tree 完全重建**：节点大幅合并，满配 **75 点**；难度类节点改为多选；点数只来自堡垒中有图标的地图或任务目标。
- 击败联盟 Pinnacle Boss 给 **3** 点（原 6），Expedition 除外。
- **Conquerors of Wraeclast** 新系统：招募部队 → 打城堡 → 委派指挥官**实时挂机清图**（消耗部队 + Waystones）；全球 **100+ 城堡**由各阵营争夺，占领可提供物品稀有度与特殊地图。
- 城堡宝库掉落**新通货**：把不想要的词缀**重铸为随机固定（fractured）词缀并锁定**。
- 6 张地图（Jade Isles、Sacred Reservoir、Derelict Mansion、Sealed Vault、Patriarch/Matriarch Halls）现在**死亡不可重打**。

## 8. 对现有构筑 / 做装的实战影响（我的解读）

1. **法系"堆技能等级"路线被削弱**，法杖/魔杖的技能等级词缀变前缀还会和别的强力前缀抢位；法系要开始重视 more 类型法伤与暴伤/施法速度。
2. **暴击流整体降档**：天赋暴击率来源被清空、Critical Weakness 改成固定 +1% 总暴击率，靠暴击率堆满的思路要改成"暴击后条件增伤 + 暴伤"。
3. **物理异常（流血/破甲/穿刺）被"限量但增质"**：流血基础翻倍、破甲增伤上调，但天赋来源被移除，必须靠技能/辅助/装备专精。
4. **药剂构筑被明确 buff**：6 个 Charm 槽 + 药剂天赋数值翻倍，下赛季"药剂流"是被鼓励的方向。
5. **召唤流（Spectre/驯兽）大改**：法术型 Spectre 直接 -55%（20 级）量级，需要重新评估；高威力攻击型召唤反而受益。
6. **锤系/双手武器手感重做**：攻速惩罚改 Added Attack Time，双手锤普遍变快，锤 Build 值得重新测试。
7. **珠宝体系被"限强"**：半径珠宝 -30%，靠范围珠宝吃多 Notables 的构筑收益下降。

## 9. 工具链状态提醒（重要）

当前本地 poe2brain 的游戏数据仍同步在 **0.5.5（Forbidden Rites）**：

- 可查：1.0 之前已存在的技能、辅助、基底、词缀、Unique。
- **不可查**：Duelist / Shadow、Cyclone / Blade Vortex / Ethereal Knives 等新技能、新基底（已验证 `poe2_inspect_gem("Cyclone")` 返回 not found）、新 Keystone 的具体数值。
- 因此本速览中的所有 1.0 数值均**来自官方 Patch Notes 原文**，不是来自本地 gamedata；等 poe2brain 同步 1.0 后再用 PoB2 做实际 DPS/EHP 验证。

## 文件清单

| 文件 | 说明 |
|---|---|
| [poe2_1.0.0_patchnotes.md](poe2_1.0.0_patchnotes.md) | 官方 Patch Notes 完整英文原文（Markdown，含 6 张天赋图） |
| [poe2_1.0.0_summary_zh.md](poe2_1.0.0_summary_zh.md) | 本中文速览 |
| `news683.json` | GGG 官方内部 API 原始 JSON（440KB，留档） |
| `../assets/images/` | Knight / Assassin / Infiltrator 天赋树官方图 |
