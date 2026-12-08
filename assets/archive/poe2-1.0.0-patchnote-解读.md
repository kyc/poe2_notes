# PoE2 1.0.0「Conquerors of Wraeclast」补丁解读

> 来源：[poe2db Version_1.0.0](https://poe2db.tw/Version_1.0.0)（社区 wiki，据腾讯国服补丁说明翻译；1.0 新增名词暂无官方英文，可能与 GGG 最终措辞不同）
> 注：本机 poe2brain 的同步数据版本为 **0.5.5**，尚未包含 1.0 数据，文中数值全部引自补丁原文，未做二次推算。

---

## 一、一句话总览

**最大的一版更新**：新增 2 个职业（Duelist 决斗者 / Shadow 游侠影）、4 个进阶职业、新联盟 Conquerors of Wraeclast（带真实时间「军队推进地图」系统 + 城堡争夺）、补完 Act 5–6；机制面上 **Corrupted Blood 重做、Poison 基础时长 2→3 秒、Charm 上限 3→6**，数值上 **双手武器集体砍 1.4x→1.3x、暴击几率词缀大洗牌（树/珠宝移除暴击几率，武器改为本地 %暴击）**，玩法上 **弩系（Crossbow）与 Mace 全面重做、Totem 要吃玩家费用与冷却**。

---

## 二、新内容（Build 选择面直接扩大）

| 类别 | 要点 |
|---|---|
| 职业 | **Duelist（决斗者）**、**Shadow（暗影）** |
| 进阶 | Duelist：**Knight（骑士）**、**Master-at-Arms**；Shadow：**Assassin（刺客）**、**Infiltrator** |
| 基底 | 40+ 剑、20+ 匕首、20+ 陷阱基底、120+ 其它基底 |
| 技能 | 约 60 个新主动技能：Cyclone、Blade Vortex、Blade Blast、Ethereal Knives、Cobra Lash、Viper Strike、Lacerate、Perforate、Rain of Steel、Exsanguinate、Whirling Blades、各类 Trap（Fire/Freezing/Poison/Cluster/Concussive/Electrocution/Null）、Worldcutter 等 |
| 辅助 | 12 个 Lineage 辅助 + 约 80 个新辅助（Elemental Penetration、Impaling Blades I–III、Dismember I–II 等） |
| 独有 | 70+ 件新 Unique（Oro's Sacrifice、Aegis Aurora、Windripper、Death's Hand、The Leviathan、The Wanderer…） |
| 战役 | Act 5–6（24+ 区域、18 个新 Unique Boss），Interlude 章节被移除（相关 6 个任务退役） |

**解读**：版本初期是"信息差红利期"——新基底/新 Unique 的价格发现尚未完成，先摸清哪个新 Unique 是"可用强力件"比追热门更划算。

---

## 三、联盟：Conquerors of Wraeclast

- **战役期**：地图中散布补给箱，带回给 Warrick 换点数；70+ 新兴趣点可征兵/做专属任务。
- **终局期**：军队分为 **3 个阵营**，建要塞 → 兵种招募；**城堡 Vault 掉新工艺材料 → Reforging 把不想要的词缀换成随机 Fractured 词缀**（Fractured 词缀再上工艺依然锁定）。
- **真实时间终局**：把兵 + Waystone 派给指挥官，自动跑图回收收益（离线收益型）。
- **全服活动**：100+ 座城堡，攻占后给 **物品稀有度提升**、特殊高收益地图、并可作为 Atlas 出发点。
- **挑战奖励**：完成 2/4/6/8 个挑战得 Oathsworn Guard 套装，另有图腾装饰记录挑战数。
- 含 SC / HC / SSF 版本，HC 死亡可移入对应 Standard。

**解读**：新联盟的"资产化"程度最高的是 **Fractured 重铸材料**——Fractured 词缀在终局 crafting 里是稀缺资源，早期大概率溢价；同时"派兵跑图"会让 **便宜 Waystone 的需求上升**。

---

## 四、终局（Atlas / 地图）变化——直接改变赚钱效率

| 改动 | 影响 |
|---|---|
| **击败联盟 Pinnacle Boss 给 Atlas 天赋点 6 → 3**（Expedition 不受影响） | 天赋成型速度砍半，早期"刷 Boss 点天赋"的套路收益下降；Expedition 相对成为"天赋点性价比"路线 |
| 联盟内容随机出现概率降低（带上 **Waystone + Tablet** 后失效） | 强制"每张图必挂 Tablet"，Tablet 消耗与价格上升 |
| Boss 碎片（Ancient/Faded/Weathered Crisis Fragment、Origin Cradle/Spark）**不再吃 Tablet 的 Waystone 数量加成**，只吃 Waystone 自身的 Waystone Drop Chance | 碎片 farming 的 juice 路线被削，改回"高掉落词缀 Waystone" |
| **6 张特殊图变可失败**（Jade Isles、Sacred Reservoir、Derelict Mansion、Sealed Vault、Patriarch/Matriarch Halls）：死亡即无法再挑战 | HC/SSF 级风险；带这 6 张图时优先堆生存 |
| 城市场景不再出现 Ancient Modifiers；Doryani「Damming the River」给 Spirit 怪 +15% 稀有度；「Aged Corruption」腐化精华时 13% 额外再腐化一次；「Head of the Serpent」仅为文本修正 | **精华腐化流（Essence farming）小幅加强** |
| 释放 Spirit 的 Atlas 天赋重做（每次升级给对应加成） | 需重新读天赋描述，旧配点可能失效 |

---

## 五、核心机制改动（影响几乎所有 Build 数学）

### 5.1 Corrupted Blood 完全重做 ⚠
不再是物理 DoT，而是 **"受伤时额外损失生命"** 的放大器：
- 默认上限 = **最大生命的一半**；
- 每损失 1 点生命，移除等量 Corrupted Blood，使这次损失 **翻倍**（超出部分不翻倍）；
- 溢出的生命回复可无害清除 CB；**能施加 CB 的 Hit 无法同时移除 CB**。

→ 结论：**高伤害单次 Hit 打 CB 目标时伤害近乎 x2**，低段数/持续型技能受益小。Blood Mage 的 Exsanguinate、Corrupting Cry 等成为"单体爆破"手段。

### 5.2 其它机制表

| 机制 | 旧 → 新 |
|---|---|
| **Poison 基础时长** | 2s → **3s**（+50% 总伤），毒流（Ranger/Huntress/新 Shadow）直接增伤 |
| 中毒几率来源 | **天赋树、腐化基底、珠宝不再给中毒几率**（只能从技能/装备拿） |
| **Charm 上限** | 3 → **6**（腰带基底 +1~3 → +1~2，但总量上限大涨）→ 生存向大加强 |
| **Critical Weakness** | 由 "+1% 基础暴击率" 改为 **"+1% 暴击率"（不再是基础值，不吃暴击率百分比加成）**；时长 4→8s，层数 20→10 |
| **护甲破裂（Armour Break / Fully Broken）** | 时长 12→15s；Fully Broken 物理承伤 20%→**25% increased**；**Sundered Armour 20%→25% more** |
| **Impale** | 最大层数 **60 → 20**（更易叠、新增天赋）；移除中毒目标身上的 Impale 会 **爆炸（1.5m 次生物理伤害 = 储存伤害，不吃伤害修正）** |
| **Freeze / Pin 消耗** | 可在定身结束前 **多次消耗**：普通/魔法 1 次、稀有 2 次、Unique **3 次**（达上限才免疫）→ 冰/钉流大幅加强 |
| **Withered** | 由 "敌人受到混沌伤害 5% increased" 改为 **"受到的持续伤害 5% increased"**（毒/火/流血 DoT 都吃，叠 10）→ DoT 流暴涨 |
| Jagged Ground | 基础时长 4s，自带 **敌人移速 -40%** |
| Archon of Undeath | 25% more 只对 **亡灵召唤物**（原为全体）；冷却恢复 100% increased（原 200% more）→ 削弱 |
| Combo | 统一 6s 后开始衰减 |
| 双持 | 同时双武器命中一律取 **两把武器平均攻速**；由武器触发的技能用该武器伤害，其它触发轮流 |
| 动画位移重做 | 起始同向位移吃移速加成；**移速越快位移越短**（防"平A跑图"式滥用） |
| Power（玩家的 Power） | 5 → **1** |
| **Companion 复活** | 单独计时，**15s**（非 Companion 召唤物 7.5s 不变） |

---

## 六、进阶职业改动（谁被砍、谁被 buff）

**Infernalist（地狱使徒）**
- Pyromantic Pact 重做：获得技能 + **5% 伤害转为额外火焰**；非引导法术额外耗蓝（按最大蓝量），按当前蓝量附加火焰伤害；**High Mana 时双倍**。
- 新增 **Loyal Pack**（+2 地狱犬）、**Vassal of Kosis**（召唤可复活的 Demon Magus 来施放镶嵌法术）、**Infernal Pact**（三选一赐福：Beidat=法术伤害、Ghorr=DoT、Kosis=召唤物伤害）。
- 地狱犬**不再算 Companion**，但有冲锋自爆指令。
- Beidat 系（Gaze/Hand/Will）生命保留 **25% → 33%**（更吃血，但 1.0 有 6 Charm 补偿）。
- Altered Flesh：20% 物理转混沌 → **15% 物理转火焰**。
- 移除 Bringer of Flame / Grinning Immolation / Seething Body。

**Blood Mage**：新增 **Blood Dominion**（诅咒区域内目标，被诅咒怪物死亡后短暂为你战斗）；**Blood Barbs → Exsanguinate**（血之触手，物理 + 施加 CB）；Tide of Blood 重做为 **Blood Vessel**（储存吸血生命，释放爆发）；移除 Gore Spike。

**Witchhunter**：Sorcery Ward 元素屏障上限 **32,000 → 5,000**（大幅削弱，"堆护甲闪避转元素盾"路线作废）。

**Acolyte of Chayula**：新增 **Order of the Guardians**（Flamekeeper 伙伴，用镶嵌长棍攻击）+ **Shared Teachings**（与大法师交换 Flame-Forged 叠层）；Unravelling 变成四选一（混沌伤害也可贡献 Freeze / Flammability+Ignite / Shock）；Chayula's Gift 额外 20% 物理转混沌；移除 Inner Turmoil。

**Tactician**：Whoever Pays Best 改为"技能可存 **2 倍上限的 Glory**"，而"无旗帜数量上限"变成默认机制。

**Oracle**：Harmony Within 额外给图腾 50% 成本效率；Forced Outcome 的必然暴击 **每层失败 -50% 暴击伤害加成**（原 -30%，削弱）；Primal Sting 中毒几率 30%→50%，但非中毒目标的毒 Magnitude 80%→30%。

---

## 七、天赋树（旧角色获得免费重置）

- **新增 4 个 Keystone**：Emergency Aid（Companion 低血时喝你的血瓶）、Withering Collapse（你的 Withered 也增伤混沌 **Hit**，但你不能造成 DoT）、Indomitable Will（护盾%→法力% 转眩晕/异常阈值）、**Embrace the Night（Shadow/Monk 区：无 Spirit，获得 Nightguard 护盾池，受伤先扣 Nightguard）**。
- **删减类（对旧 Build 是"被迫改点"）**：
  - 天赋树**不再给中毒几率**、**不再给致盲/恍惚几率**、**不再给护甲破裂来源**、**基本移除暴击几率**、**移除耐力/狂怒/能量球的"上限提升"点**（只留"原本 +2 上限"的 Notable，改为 +1）。
- **关键词改动**：
  - Flask 类天赋全部改为**固定时长生效**（不再因"资源满了"提前失效）→ 药剂流大幅顺手；
  - Mana Flask 回复点 ≈ ×2.5（10% → 25%），生命药剂回复 ≈ ×2（10% → 20%），充能点 ≈ ×2.5（0.1 → 0.25/s）；
  - "Recently（近期）"类词条大量改为 **"过去 8 秒内"**（Flashfire、Ursine Fury、充能消耗类、Arcane Mixtures）；
  - 闪击/技能速度小砍（Quickening 10%→6%、Honed Instincts 8%→6%、Lightning Quick 8%→6%…）；
  - **Overwhelm 40%→25% 双手伤害但去掉 -5% 攻速**；**Rending Earth 双手砸地"额外余震" 10%→20%**（震地流小加强）；
  - 灵能混合类：Chaos 伤害小点 7%→13%（毒/混伤流派受益）。

**解读**：1.0 是 **"暴击几率得从装备/技能找" + "球上限削减" + "药剂流解放"** 的一版；旧 BD 直接上线很可能暴击率塌方，需要珠宝/手套（新增可滚暴击几率）补。

---

## 八、技能要点（挑影响最大的）

### Crossbow / 弩（重做，重点）
- 未激活的弩技能也**按自身装填时间装填**（多键位弩流可行）。
- 每发 Grenade **消耗 1 次冷却使用**，多枚**快速连续发射**（不再是同时）→ 手雷 DPS 节奏变化。
- **毒气云不再被点燃敌人引爆**（Gas 流的关键机制被删）。
- 技能互换：**Galvanic Shards → Shockburst Shards**（命中受电击敌人脉冲），**Shockburst Rounds → Galvanic Rounds**（射出可连锁 2 次的闪电束，30–190% 攻击伤害，4 倍电击几率，等级 5）。
- Gas Grenade / Gas Arrow 爆炸与毒云伤害约 **×1.6–2**；Stormblast Bolts 可被弧射打爆、可被引爆技能增伤；Rapid Shot 满 Heat 后可继续输出。

### Mace / 砸地
- 大量 Mace 技能**移除攻速惩罚，改为"随攻速缩放的额外攻击时间"**——**双手锤整体更快**，单手锤持平或略快。
- **Ancestrally Boosted**：召唤 **2 个先祖**，伤害算你的、但 -50%（旧 1 个满伤 → 现在总量 ≈ 持平但更稳）。
- 数值：Boneshatter 攻速 60%→100%（+0.45s 额外时间）、Earthquake 75%→100%、Earthshatter 80%→100%、Molten Blast 75%→100%（点燃还附带 = 50% 点燃伤害的护甲破裂）、Volcanic Fissure 80%→100%。

### Totem（重大机制改动）⚠
- **玩家每次图腾用技能都要付一次费用**；图腾**共用玩家的冷却**，可消耗玩家的球/Infusion → 图腾流的蓝耗与冷却管理成为核心。
- 代价补偿：Ancestral Warrior Totem **放置不再耗蓝**，Shockwave Totem / Dark Effigy **蓝耗 -70%**。

### 其它高价值改动
- **Banner**：不再共享上限（每种各 1 面），需求 Glory 200→100，但**每 Hit 产生 Glory 减半**、Unique 少 50%，光环半径 6m→4.5–6.1m（随等级）。
- **Plague Bearer**：储存 4%→**6%** 预期毒伤，上限提高，但**不再吃二次增益（不吃伤害修正）**。
- **Corrupted Blood 系**：Corrupting Cry 重做（21–1033 CB，Unique +50%）。
- **Herald of Ash**：改为「视 30–49% 溢出伤害为火焰伤害来判定点燃」（修复多项失效）；**Herald of Blood**：流血 Magnitude +10–29%（去掉 43–59% Aggravate）。
- **Tornado +50% 物理**、**Glacial Cascade 消耗冰冻固定 250% more（不再对 Unique 特化 425%）**、Essence Drain 小幅上调、Twister 80–232%→65–171%（削弱）、Snipe 冰爆 764–3067%→484–2337%（大削）。
- **Gemling Legionnaire 的 Advanced Thaumaturgy 品质效果大批重写**（约 70 条）——旧配点/BD 对照时务必逐条核对。

---

## 九、辅助宝石（挑重点）

- **元素穿透合并**：Fire / Cold / Lightning Penetration **统一为 Elemental Penetration**（旧宝石自动转换）。
- **Brutality** 改版：25%/30% more 物理（禁用元素混沌）→ **25%/30% 额外物理 + 元素伤害 -50%**（可吃元素但大幅减）。
- **大量"暴击/毒/流血/护甲破裂"辅助下架**：Pitiless Critical I/II、Poison I–III、Bleed I–IV、Armour Break I–III、Overreach、Pinpoint Critical 等不可再获得。
- **Impending Doom**：由"诅咒到期触发"改为 **"被诅咒目标死亡时触发"**（打法完全不同）。
- **Searing Flame I/II**：命中伤害 -25%/-30% → **-10%/-20%**，Ignite Magnitude +75%/+100% → +50%/+75%（点燃辅助整体被削）。
- **Ignite I–III** Magnitude 100/150/200% → 30/40/50%，但 Ignite 更快结算（20/25/30%）——**改为"更快"路线**。
- **Inhibitor → Charge Inhibitor**：有球时增伤但不能消耗球。
- **Astronaut 级加强**：Stoicism（1%/2% → 4%/5% 每秒）、Withering Touch（去掉 -25% 伤害）、Morgana's Tempest（去掉 -35%）、Splinter Totem（去掉分裂惩罚）。
- **技能不再默认视为"命中"**：Hollow Form 与陷阱投掷类不能命中 → **多数辅助不再能吃**（需重新配辅）。
- 触发类辅助（Accelerated Growth、Fan the Flames、Living Lightning、Static Shocks 等）现可同时支持 **Attack 和 Spell**，伤害类型随被支持技能。

---

## 十、装备 / 词缀 / 武器（对配装影响最大）

### 10.1 武器（必须重新看 base）
- **双手武器相对单手从 1.4x 砍到 1.3x**，且双手武器的「附加物理/元素伤害」显性词缀 **-9%** → **双手 Build 整体 -7~10% 伤害**（含长棍、双手锤、弩）。
- 大量长棍/锤/矛/弩的 **攻速与基础伤害重调**（多数小幅下降）。
- **暴击词缀体系翻新**：武器上的暴击几率改为**本地 %暴击**（T1 = 57–66% increased），不再是 +4.41–5% 基础暴击。
- **手套不能再出暴击伤害加成，改为可出暴击几率**。
- 盾分三类（Tower / Crest / Round），Round 盾给 **Parry**（原 Raise Shield）。
- 靴子/手部新后缀共 **+18 个新武器后缀**；部分 Mace/Qstaff 新 implicit（如 Plated Mace 系给"强化砸地 20–25% 余震"）。

### 10.2 防御与属性
- 胸甲 **T1 最大生命 +200–214 → +225–250**（防御向被 buff）。
- 腰带 implicit **Charm 数 +1~3 → +1~2**，但总上限 3→6。
- 珠宝：**所有影响半径内天赋的珠宝半径 -30%**（Time-Lost / Against the Darkness 等构造作废重算）。
- 珠宝不再出 **暴击几率 / 致盲 / 恍惚 / 流血几率 / 中毒几率**；攻速词缀对**全武器生效**。
- Concentrated Liquid Fear：全部珠宝给 **暴击伤害加成**；Contempt 给的"额外前后缀"变成 **Fractured 词缀**。
- 戒指 T1 增伤词缀 27–30% → **35–40%**；项链 T1 法术伤害 27–30% → **39–45%**（法系装备变强）；但**施法速度**首饰 T1 25–28% → 21–24%（小削）。
- 弩 Quiver：T1 弓技能伤害 51–58%→41–45%、投射物速度 42–46%→36–40%（小削）。

### 10.3 Rune（符文，多重加强）
- **Body Rune**（武器物理吸血 3–6%→5–8%，法杖/皮甲 ES/生命上调）、**Desert / Glacial / Tempest Rune**（法杖元素额外伤害 6–12% → **12–18%**）、**Iron Rune**（法杖法术伤害 20–35% → **25–60%**）、**Stone Rune**（护甲眩晕阈值 → 眩晕**与异常**阈值）、Saqawal 天空符文 5%→7% 三元素。
- **Acrobatics Rune → Liberation Rune**：武器孔 **+1 Charm 位**。

### 10.4 值得关注的 Unique
- **Headhunter**：属性 +20–40 → **+10–20**（roll 变窄，**用 Divine 可能更差**）；腐化可出替换吸血词缀的特殊腐化附魔。
- **Atziri's Acuity**：流血几率 → **+30–50% 流血 Magnitude**。
- **Coward's Legacy**：现在**永久视为低血**（配低血 Build 大幅加强）。
- **Kingsguard → Biting Gale** 重做（耐力球期间全 Hit 被偏斜）；**Knight-errant** 改为 Valour 机制；**Keeper of the Arc** 改为 Runic Surge（40% less 受击伤害渐降再回升）。
- **Polar Eye**：+100 Spirit → **+60**，但新增 Werewolf Pack 技能。
- **Runeseeker's Call** 三孔符文效果 200% → **100%**（大削）。

---

## 十一、对 BD 选择的实用结论

1. **毒 / DoT 流吃到最大 buff**：Poison 2s→3s、Withered 改为"受到的持续伤害"、毒几率从装备/技能而非天赋找（需重配）。
2. **冰冻 / 钉住（Freeze / Pin）双倍到三倍回报**：Unique 可被消耗 3 次 → 冰爆、钉缚类 Build 上行。
3. **双手武器全体削弱（尤其弩/长棍/双手锤）**：配装建议优先看"攻速是否被砍"与"附加伤害词缀 -9%"，单手 + 双持路线相对受益（同时双武器命中改平均攻速，需双武器攻速接近）。
4. **暴击几率必须重找**：天赋树&珠宝移除 → 手套暴击几率、武器本地 %暴击、技能自带暴击、新武器后缀。
5. **图腾流要重算**：花费与冷却转移给玩家 → 需要成本效率（如 Oracle Harmony Within）与冷却恢复支撑。
6. **药剂流解放**：固定时长 + 数值翻倍 → 6 Charm + 药剂回复 Build 成为低成本高生存方案。
7. **精华腐化 / 城堡 Fractured 重铸** 是 1.0 早期两条明确的工艺收益路线（Aged Corruption 13% 额外腐化）。
8. **6 张可失败地图**与 **Sorcery Ward 上限 5,000** 让"堆护甲闪避转元素盾"的保命套路不再可靠 → 建议转向真实元素抗、Charm、生命/护盾基数。

---

## 十二、局限与下一步

- 本文所有数值来自 poe2db 社区 wiki（腾讯国服补丁翻译）。**1.0 新技能/新 Unique 的最终英文名、PoB2 是否已建模，均以 GGG 正式公告为准**。
- 本机 poe2brain 数据（0.5.5）**尚不包含 1.0 内容**，因此未对任何 1.0 新物品/技能做 PoB2 数值校验；等 poe2brain 同步到 1.0 后，可针对具体 Build 做：
  - `poe2_pob_load` → `poe2_pob_audit` → `poe2_pob_fix_gaps`（抗性/属性补足）
  - `poe2_pob_stat_weights` + `poe2_pob_trade_link`（按新词缀体系找装备）
  - `poe2_ninja_search`（看 1.0 早期天梯流派分布）
- 想深入某一块（如"Duelist/Shadow 哪个进阶开荒强"、"弩重建后的 BD"、"1.0 精华/城堡工艺收益"），告诉我方向，我可以拉天梯数据与工艺 EV 做量化对比。
