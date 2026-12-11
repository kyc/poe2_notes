# PoE2 1.0.0 Xbox 暗影（Shadow）Day 1 实战手册

> **适用版本**：Path of Exile 2 `1.0.0` 正式版（预下载 `2026-12-11 15:00 CST` / 正式开服 `2026-12-12 03:00 CST`）
> **游玩平台**：Xbox 主机端（手柄操作 + 官网云同步过滤器 + 手机 Xbox App 远程键盘）
> **路线定位**：**排除切武器套潜行复杂的 ③ 刺客陷阱**；**Lv.1–21（Act 1 → Act 2 塞克玛试炼前）背包双持匕首 + 双手陷阱双修试玩**，按手柄体感在 **Lv.22 一试炼**拍板定型（**④ 渗透者陷阱** / **① 刺客毒匕首** / **② 渗透者毒匕首**）。
> **同目录与直连配套**：
> - 仓库 Day 1 就绪度审查与开服实测清单：[poe2_1.0.0_day1_audit_report_zh.md](poe2_1.0.0_day1_audit_report_zh.md)
> - 匕首 + 陷阱双修开荒物品过滤器（已通过 `poe2brain` 语法校验）：[poe2_1.0.0_xbox_shadow_day1_leveling.filter](poe2_1.0.0_xbox_shadow_day1_leveling.filter)
> - 暗影 1.0.0 天赋树双线加点与 75+ 洗点路线（官方 `data.json` 实测）：[poe2_1.0.0_assassin_passive_tree_zh.md](../03-builds/poe2_1.0.0_assassin_passive_tree_zh.md)

---

## 一、开服前 T-1 小时准备清单（Xbox 专属）

- [ ] **1. 云端同步双修过滤器（必须开服前完成）**
  1. 在电脑或手机浏览器打开 Path of Exile 官网并登录**绑定 Xbox 的账号**。
  2. 进入 `My Account → Item Filters → Create New Filter`，选择 PoE2，将本目录下的 [poe2_1.0.0_xbox_shadow_day1_leveling.filter](poe2_1.0.0_xbox_shadow_day1_leveling.filter) 全文粘贴保存。
  3. 进 Xbox 游戏后打开 `Options → Interface → Item Filter`，刷新并选中该过滤器。
- [ ] **2. 手机安装并配对 Xbox App**
  - 连接主机后点开「遥控器 → 键盘输入」。回城逛 NPC 商店时，直接从手机复制本文第四节的**短正则**粘贴进商店搜索框，避免手柄敲虚拟键盘耗时。
- [ ] **3. 预载解包快检（`12-11 15:00 CST` 预下载后）**
  - 1.0 天赋树已核实暗影中内环 `group 1646` 同时拥有 **`Specialty Sapper`（+1 冰冻/感电消耗 + 10% 重装）**与 **`Engineering Enigma`（+1 陷阱冷却充能）**；开服重点复核刺客 `Prospero's Blade` 硬币完整词缀池与双持 `Viper Strike` 点 `Lethal Venom` 是否锁层（详见 [../TODO_1.0_POST_JSON.md](../TODO_1.0_POST_JSON.md)）。

---

## 二、Xbox 手柄键位与 0ms 自动切武器套设置

### 1. 武器套 0ms 自动锁定（全程无需手动按切武器键）
在技能面板选中对应技能 → 按 `X` 打开技能详情选项，按以下规则勾选武器套锁定（**Lv.1–21 升华前仅用到武器套 I**，Lv.31 解锁诅咒后启用武器套 II 自动切套）：

| 武器套 | 装备配置 | 锁定在该武器套的技能 | 16 点武器套天赋投向 |
| :--- | :--- | :--- | :--- |
| **武器套 I（主力输出）** | 双持高物理匕首 **或** 单把高 DPS 双手陷阱 | **Lv.1+ 即可用**：`Viper Strike` / `Ethereal Knives` / `Shroud` / `Freezing Trap` / `Concussive Trap`（6 级）/ `Shrapnel Trap`（武器自带）<br>**Lv.31+ 补充**：`Detonate`（31 级）/ `Izaro's Prototype`（45 级渗透者三升华） | 中毒/穿刺/攻速小点 + `Dizzying Sweep`（匕首）<br>**或** `group 1646` 两侧 AoE/CDR + `Dizzying Sweep` + `Catalytic Trigger`（陷阱，`Specialty Sapper` 留主树常驻） |
| **武器套 II（Lv.31+ 功能）** | 任意法杖/副手（无需绑匕首） | **Lv.10+ 过渡**：`Plague Bearer`（不占精神）<br>**Lv.31+ 核心**：`Despair`（绝望）/ `Elemental Weakness`（元素虚弱） | 诅咒效果 + 诅咒范围 + 持续时间 + 致盲效果幅度 |

> **效果**：按下诅咒键时系统自动 0ms 切到武器套 II 释放，下一秒按主攻技能自动 0ms 切回武器套 I，完全省去手柄切武器键位。

### 2. 分阶段手柄键位映射（Lv.1–21 升华前 vs Lv.31+ 完全体）
* **保持移动施法**：`Viper Strike` 保持默认移动施法（**不要开原地站立锁定**），推左摇杆指着怪群外围按技能即可触发自动冲刺 + `Virulent Burst`（1.4m AoE + 200% more 毒幅度）。
* **重要解锁门槛提示**：`引爆（Detonate）`、`元素虚弱（Elemental Weakness）`、`绝望（Despair）` 均为 **Tier 9（角色 31 级 / Act 3）** 技能，**Lv.1–21 升华前无法获得**，按下方「升华前阶段」键位用低阶技能无缝替代：

#### A. 试玩陷阱组键位演进（Lv.6 成型）

| Xbox 按键 | Lv.1–21 升华前（实际可用） | Lv.31+ 完全体（解锁 `Detonate` 与诅咒） | 键位说明 |
| :--- | :--- | :--- | :--- |
| **`X`** | **冰霜陷阱（`Freezing Trap`）**（1 级） | **冰霜陷阱（`Freezing Trap`）** | 全程清图主力 + 冻结 Boss（22 级连 `冰霜暴露`） |
| **`Y`** | **震荡陷阱（`Concussive Trap`）**（6 级）<br>*（1–5 级暂放 `虚空之刃` 补刀）* | **震荡陷阱（`Concussive Trap`）** | 冻住 Boss 后连丢 3–4 发打碎冰爆炸 |
| **`B`** | **翻滚（Dodge Roll）** | **翻滚（Dodge Roll）** | 通用位移躲红圈 |
| **`RT`** | **弹片陷阱（`Shrapnel Trap`）**（1 级/武器自带） | **引爆（`Detonate`）**（31 级） | 升华前无 `Detonate`，`RT` 放弹片预铺穿刺；31 级换 `Detonate` 一键 4 连碎冰 |
| **`LT + X`** | **霜冻炸弹（`Frost Bomb`）**（1 级临时减抗）<br>*（14 级可选测 `雷暴 Thunderstorm`）* | **元素虚弱（`Elemental Weakness`）**（31 级） | 31 级解锁后绑定武器套 II，释放自动 0ms 切套挂减抗 |
| **`LT + Y`** | *（空置 / 备用）* | **弹片陷阱（`Shrapnel Trap`）** / **伊泽洛原型（`Izaro's Prototype`）**（45 级） | 31 级把弹片移至此键预铺；④ 渗透者三试炼后放图腾 |

#### B. 试玩匕首组键位演进（Lv.1 海滩即成型）

| Xbox 按键 | Lv.1–21 升华前（实际可用） | Lv.31+ 完全体（解锁 `Despair` 诅咒） | 键位说明 |
| :--- | :--- | :--- | :--- |
| **`X`** | **毒蛇打击（`Viper Strike`）**（1 级） | **毒蛇打击（`Viper Strike`）** | 全程主攻，推摇杆指稍远目标自动冲刺叠毒 |
| **`Y`** | **裹尸布（`Shroud`）**（1 级） | **裹尸布（`Shroud`）** | 7 秒瞬发位移打断后摇 + 8m 致盲 + 进潜行 |
| **`B`** | **翻滚（Dodge Roll）** | **翻滚（Dodge Roll）** | 通用位移躲红圈 |
| **`RT`** | **虚空之刃（`Ethereal Knives`）**（1 级） | **虚空之刃（`Ethereal Knives`）** | Boss 战 `Shroud` 进潜行后插 1–2 发挂穿刺（不破潜），破隐一刀引爆 |
| **`LT + X`** | **瘟疫使者（`Plague Bearer`）**（10 级解锁，不占精神）<br>*（1–9 级空置）* | **绝望（`Despair`）**（31 级） | 31 级解锁后绑定武器套 II 自动切套减 25% 混沌抗 |
| **`LT + Y`** | *（空置）* | **瘟疫使者（`Plague Bearer`）** | 31 级后顺延至此键，存满毒伤打 Boss 收尾 |

---

## 三、Lv.1–21（Act 1 → Act 2 试炼前）双修试玩操作手册

> **核心原则**：前 21 级过路属性点严格 **敏 / 智对半点**（暗影初始 `7 力 / 11 敏 / 11 智`；`Viper Strike` 与 `Concussive Trap` 20 级满级均需 `86 敏 / 86 智`），100% 通用无损。
> **Lv.1–21 零洗点天赋起手速查**（完整坐标与 Lv.22–65 分叉见 [1.0 暗影天赋树指南](../03-builds/poe2_1.0.0_assassin_passive_tree_zh.md)）：
> - **Lv.1–18 通用骨架**：起手直奔 `Nimble Hands`（+8% 技能速度 / +5 敏智）→ `Shadewalk`（+4% 移速 / +15% 回蓝 / +5 敏智）→ `Mindful Awareness`（+24% EV/ES）→ 中枢 `Killer Instinct`（满血 +40% 攻伤）。
> - **Lv.19–21 倾向微调**：偏陷阱点起手 `Careful Planning`（+15% CDR）+ `Paralysed in Fear`（+50% 定身累积 + 定身威吓）；偏匕首点起手 `Weak Points`（+32% 增伤 + 10% 异常持续）。
> - **两大基石雷区（严禁误点）**：**`Embrace the Night`**（清零精神，废掉全部光环）与 **`Withering Disintegration`**（禁止造成任何 DoT，直接废毒）。

### 阶段 1：Lv.1–5（海滩起步与双持白嫖）
1. **1 级海滩双持技巧**：捡到第一把 `Glass Shank` 后**先不要装备**，暂停点击「在检查点复活」，原地再领一把直接双持（+50% 总伤、+1 中毒层数上限）。
2. **宝石拿取**：优先拿 Tier 1 **`Viper Strike（毒蛇打击）`**、**`Shroud（裹尸布）`**、**`Freezing Trap（冰霜陷阱）`**、**`Ethereal Knives（虚空之刃）`**，以及 Tier 1 辅助宝石。
3. **打法**：1–5 级先用双持 `Viper Strike` 冲刺推图，遇危险按 `Shroud` 瞬发位移打断后摇；商店顺手买一把最高白字的双手陷阱武器（Lv.2 `Clay Trap`）放背包备用。
4. **Lv.5 传奇彩蛋掉落提醒（`Nightwalker / 夜行者`，基底 `Frayed Shoes`）**：1.0 新暗金鞋，**5 级即可穿戴**（自带 `10% 移速` + 潜行时额外 `10% 移速`、闪避/护盾与 **`+2 Shade（暗影分身）上限`**），**26 级**解锁赋予技能 `Level 8 Shadowstep`（0 耗蓝，将翻滚替换为 4.3 米瞬移并在原地留 1 个 Shade，潜行下 +53% CDR）。同目录过滤器已将其加入 **S+ 顶级红星光柱高亮**（普通 `Frayed Shoes` 亦标为机会石白底）；开荒期一旦掉落或淘到，无论当时试玩哪套武器都先直接穿上。

### 阶段 2：Lv.6–21（双武器手感对照与最优 3 孔连线）

> **辅助石分配铁律**：Lv.1–21 期间掉落的均是 **Tier 1 未切割辅助宝石**（Tier 2 需 25 级解锁）。前期辅助石数量有限，**优先把主力输出技能插满 3 孔**，功能/Boss 插件初期裸连（1 孔）即可生效，有多余辅助石再按顺序补齐。

#### A. 匕首组最优 3 孔连线（优先级：`毒蛇打击` ＞ `裹尸布` ＞ `虚空之刃`）

| 优先级 | 技能 | 最优 3 孔辅助搭配（全部 Tier 1） | 机制与替换说明 |
| :--- | :--- | :--- | :--- |
| **① 核心主力**<br>（第一时间插满） | **毒蛇打击**<br>（`Viper Strike`） | **`Deadly Poison I`（致命毒素 I）**<br>+ **`Escalating Poison`（毒性加剧）** | `致命毒素 I` 大幅拉高毒伤；`毒性加剧` 额外 **+1 最大中毒层数**（配合双持共 3 层，1.0 基础毒 4 秒减 20% 后仍有 3.2 秒）。未凑齐前可用 **`Swift Affliction I`（极速腐化 I，1.0 新增 30% more 异常幅度）** 或 **`Withering Touch`（凋零之触，1.0 已删减伤惩罚）** 过渡。 |
| **② 位移保命**<br>（初期 1 孔即可） | **裹尸布**<br>（`Shroud`） | **`Cooldown Recovery I`（冷却回复 I）**<br>+ **`Magnified Area I`（范围扩大 I）** | 1 级本体已自带瞬发位移 + 8 米致盲独特怪 + 进潜行；多余辅助优先连 **`冷却回复 I`**（1.0 加强至 **30% 冷却恢复速度**，7s CD 压至 ~5.4s），第 3 孔补 **`范围扩大 I`** 扩大致盲覆盖面。 |
| **③ Boss 插件**<br>（初期 1 孔即可） | **虚空之刃**<br>（`Ethereal Knives`） | **`Multishot I`（多重射击 I）**<br>+ **`Brutality I`（野性残暴 I）** | 专供 Boss 战潜行状态释放（不破潜、不后跳）挂穿刺；多余辅助连 **`多重射击 I`** 增加投射物数量快速铺满穿刺，第 3 孔补 **`野性残暴 I`**（1.0 PN L1371–1373 实锤：`Brutality I/II` 改为 `+25%/+30%` 额外物理伤、**不再禁止混沌伤**，可安全用于毒匕首体系；仅 `Pure Brutality` 禁元素/混沌，参考 GuyThatDies & ZiggyD）。 |

* **体验要点**：**6 级**副手换 `Crone Knife`（自带 **4% 物理吸蓝**基底解决蓝耗）；**16 级**换双 `Skinning Knife`（`1.65 APS` 高攻速，避开 Lv.20 冰伤基底 `Moon Dagger`）。**`Shroud` 操作细节**：纯赶路按 `Shroud` 落地后需**手动普攻一下主动破隐**，否则一直保持潜行无法正常跑冷却（参考恶魔猫 12-10）。重点体会 Xbox 摇杆指远端怪冲刺割草的流畅度，以及打精英/Act 1 关底伯爵（Count Geonor）时贴身换血躲红圈的压力。

#### B. 陷阱组最优 3 孔连线（Lv.6 成型 · 优先级：`震荡陷阱` ＞ `冰霜陷阱` ＞ `弹片陷阱`）

| 优先级 | 技能 | 最优 3 孔辅助搭配（全部 Tier 1） | 机制与替换说明 |
| :--- | :--- | :--- | :--- |
| **① 核心爆发**<br>（6 级解锁优先插满） | **震荡陷阱**<br>（`Concussive Trap`） | **`Concentrated Area`（范围集中）**<br>+ **`Elemental Armament I`（元素军械 I）** | 碎冰爆炸（1,363%）全额转冰霜攻击伤，双吃范围伤与元素攻击增伤。前期 3 孔先保输出，等 Act 2 出现 **4 孔**再补 **`Second Wind I`（助力之风 I）** 凑 4 发充能（若 22 级选 ④ 渗透者拿 `周密计划` 原生 4 充能，则 4 孔也无需插它）。 |
| **② 清图冻结**<br>（1 级起主力控场） | **冰霜陷阱**<br>（`Freezing Trap`） | **`Magnified Area I`（范围扩大 I）**<br>+ **`Ice Bite I`（霜咬 I）** | `范围扩大 I` 扩大冰爆清群覆盖面；`霜咬 I`（1.0 加强至同样支持自身触发技能）冻结敌人后提供额外冰霜伤害，加快清图与 Boss 冻结累积。 |
| **③ 进场预铺**<br>（武器基底自带） | **弹片陷阱**<br>（`Shrapnel Trap`） | **`Brutality I`（野性残暴 I）**<br>+ **`Rearm I`（重新部署 I）** | 武器基底自带技能（原生 4 充能），仅在 Boss 进场前脚下预铺 4 发挂穿刺（放大 `冰霜陷阱` 抽出的冰碎片）；1.0 PN L1496 实锤 **`Rearm I` 降至 Tier 1（Act 1 可切，25% 超越重装危险物）**，优先连给 `弹片陷阱`（亦可实测连 `冰霜陷阱`，参考 ZiggyD & 恶魔猫双源）。 |

* **体验要点（Xbox 电动诚实预期）**：商店只看**面板总 DPS 最高**的双手陷阱（物理、冰/火/电点伤全通吃）。**Lv.6–15 一发 `冰霜陷阱` 通常只冻不杀**（漏网补 1 发震荡属正常，别误判流派弱）；**Lv.16 集中做装 + Lv.22 一升华 `周密计划`** 后才真正进入「一发一包、丢完就跑」。**Boss 战铁律**：首次冰冻前**务必留满 `震荡陷阱` 充能**，先丢 `冰霜/弹片` 冻住再一口气连砸碎冰（参考恶魔猫 12-10）。

### 阶段 3：分段做装纪律与 Act 1 顺路隐藏收益点（匕首 / 陷阱通用，参考 Fubgun / Lazy Exile / ZiggyD）

* **通货铁律**：Lv.1–4 不花通货；Lv.5 在 **Red Vale（红谷）** 武器点拿保底底子（`Crone Knife` 或 5 级陷阱）用蜕变+增幅过渡；**点金石囤到 Act 2 Lv.16 集中做一把毕业过渡武器**（点金 4 词 → 2×崇高凑 6 词 → 2×工匠孔插满符文：陷阱插 `Storm/Glacial Rune`，匕首插 `Iron Rune` / 物理精髓 `Lesser Essence of Abrasion`）；非 SSF 战役**绝不烧混沌石**；每 10 级迭代商店高回复血药。
* **Act 1 顺路必捡隐藏点**：① **Clearfell 小营地箱**（额外起始技能石，打 Beira 前凑齐双修技能）；② **Mud Burrow `Devourer`**（2 级技能石 + 1 级辅助石）；③ **Cemetery of the Eternals 边缘检查点特殊墓碑**（必掉 `Iron Ring / Lazuli Ring`）；④ **Tomb of the Consort** 与 **Mausoleum of the Praetor** 柱子开关隐藏房（各 +1 颗 1 级辅助石）。

---

## 四、Xbox 商店短正则速查（手机 Xbox App 复制粘贴）

> 全部经 `poe2brain`（1.0.0 规则库）校验通过、零漏判，字符数控制在 28–93 字符以内：

| 检索目标 | 直接复制粘贴 | 挑选铁律 |
| :--- | :--- | :--- |
| **跑速鞋**（46 字符） | `"item class: boots" "increased movement speed"` | 10% → 25%+ 移速第一优先，其次最大生命/抗性 |
| **双手陷阱武器**（93 字符） | `"class: traps" "adds physical damage\|adds cold damage\|adds fire damage\|adds lightning damage"` | **只看面板总 DPS 最高**直接换；Lv.22+ 留意带 `(20-30)% CDR` 隐性的 `Incense Trap` |
| **高物理/攻速匕首**（33 字符） | `"class: daggers" "hysi\|d ph\|peed"` | **只看物理伤害数值行**与攻速（元素点伤对毒贡献为 0） |
| **生命与抗性防具**（28 字符） | `"to maximum life\|resistance"` | 1.0 元素暴露改为 `-30%`，优先补满 75% 三系元素抗性 |

---

## 五、Lv.22 第一次塞克玛试炼 · 三选一拍板表

打完 Act 1 并推到 Act 2 **约 22 级塞克玛试炼（Trial of the Sekhemas）** 时，根据前 21 级手感直接拍板（**已排除操作繁琐的 ③ 刺客陷阱**）：

| 你的 Lv.1–21 手感结论 | 拍板路线 | 一试炼（2 点）必点 | 后续核心节奏（Lv.22–65） | 详细参考 |
| :--- | :--- | :--- | :--- | :--- |
| **丢雷碎冰更舒服、不想贴身躲技能**<br>（Xbox 综合首选） | **④ 渗透者 × 陷阱** | **`周密计划（Expert Planning）`**<br>（全非瞬发 +1 充能 + 38% 支线 CDR，震荡原生 4 发省下 `第二口气` 孔位） | 31 级装 `Detonate` 一键 4 连碎冰 → 二试炼 `飞镖陷阱`（0.30s/7次）→ 三试炼 `伊泽洛原型` 图腾每 ~1.81s 自动重装连爆（30% less 伤，起手爆发用 `Detonate`），单摇杆绕圈走位即可 | [渗透者陷阱指南](../03-builds/poe2_1.0.0_infiltrator_trap_leveling_zh.md)<br>[一页速查卡](../03-builds/poe2_1.0.0_infiltrator_trap_cheatsheet_zh.md)<br>[1.0 天赋树路线](../03-builds/poe2_1.0.0_assassin_passive_tree_zh.md) |
| **匕首冲刺砍毒很爽，想要极限单键省事** | **① 刺客 × 毒匕首** | **`剧毒（Lethal Venom）`**<br>（1.0 JSON 强化至 **50% 转 16s 坏死毒**；⚠️ 仍需点完实测双持叠毒层数，若锁死变慢原地改点 **`收割者之触`**） | 26 级开 `Herald of Plague` 全毒传染清屏 → 31 级补 `Despair` → 36 级双光环平推至终局 `Eclipse` 或瞬逝毒 | [刺客毒流指南](../03-builds/poe2_1.0.0_assassin_leveling_wheelchair_zh.md)<br>[一页速查卡](../03-builds/poe2_1.0.0_assassin_leveling_cheatsheet_zh.md)<br>[1.0 天赋树路线](../03-builds/poe2_1.0.0_assassin_passive_tree_zh.md) |
| **喜欢匕首近战，但觉得偏脆需要硬控保命** | **② 渗透者 × 毒匕首** | **`Target: Maligaro's Workshop`**<br>（零负面词缀，幽魂穿刺混沌范围爆） | Boss 战 `Shroud` 进潜行 → 1–2 发 `Ethereal Knives`（不破潜）→ `Viper Strike` 抽取触发 **5 秒定身 + 20% 混沌易伤**，三试炼拿 20% 伤害分摊 | [渗透者毒匕首指南](../03-builds/poe2_1.0.0_infiltrator_poison_leveling_zh.md)<br>[1.0 天赋树路线](../03-builds/poe2_1.0.0_assassin_passive_tree_zh.md) |

> **天胡变轨提示**：若 Lv.5–21 期间提前入手 **5 级传奇鞋 `Nightwalker（夜行者）`**，建议直接锁定 **① 刺客（毒匕首）**——`+2 Shade 上限` 可将终局 `Eclipse` 暗影复制从 3 分身（250%）拉高至 **5 分身（350%）**，且 `Shadowstep` 翻滚自动留分身大幅简化铺场。

---

## 六、Act 1–4 必拿永久奖励一页勾选表（三条路线通用）

> 1.0 移除 Act 4 后的 Interludes（幕间），直接衔接 Act 5–6；Act 1–4 永久任务奖励**全数保留**，漏拿直接亏 16 点武器套天赋、30% 全抗与 60 精神。

| 章节 | 推荐等级 | 区域 | Boss / 事件 | 永久奖励与最优选项 | 进度 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Act 1** | Lv.2 | Clearfell | Beira | **+10% 冰霜抗性**（克制 Act 1 关底 Count Geonor） | `[ ]` |
| **Act 1** | Lv.10 | Hunting Grounds | Crowbell | **+2 武器套天赋点** | `[ ]` |
| **Act 1** | Lv.11 | Freythorn | King In The Mists | **+30 精神（Spirit）**（开 `Ghost Dance` / `Herald of Plague` 前置） | `[ ]` |
| **Act 1** | Lv.12 | Ogham Farmlands | Una's Lute | **+2 武器套天赋点** | `[ ]` |
| **Act 1** | Lv.15 | Ogham Manor | Candlemass | **+20 最大生命** | `[ ]` |
| **Act 2** | ~Lv.22 | Trial of the Sekhemas | 第一次升华试炼 | **2 点升华**（按第五节三选一拍板） | `[ ]` |
| **Act 2** | Lv.25 | Keth | Kabala | **+2 武器套天赋点** | `[ ]` |
| **Act 2** | Lv.26 | Valley of the Titans | Medallion（三选一） | 选 **① +1 护符槽 + 30% 护符充能**（1.0 上限 6 槽，优先叠满免疫护符） | `[ ]` |
| **Act 2** | Lv.28 | Deshar | The Final Letter | **+2 武器套天赋点** | `[ ]` |
| **Act 2** | Lv.30 | Spires of Deshar | Sisters of Garukhan | **+10% 闪电抗性**（克制 Act 2/3 关底 Boss） | `[ ]` |
| **Act 3** | Lv.34 | Jungle Ruins | Mighty Silverfist | **+2 武器套天赋点** | `[ ]` |
| **Act 3** | Lv.35 | Venom Crypts | Venom Draught（三选一） | 选 **① +25% 眩晕阈值** 或 **② +30% 异常状态阈值** | `[ ]` |
| **Act 3** | Lv.36 | Azak Bog | Ignagduk | **+30 精神（Spirit）**（累计 60，实现双 30 精神光环） | `[ ]` |
| **Act 3** | Lv.37 | Jiquani's Machinarium | Blackjaw | **+10% 火焰抗性**（三系永久抗性 +30% 集齐） | `[ ]` |
| **Act 3** | Lv.44 | Aggorat | Blood Sacrifice | **+2 武器套天赋点** | `[ ]` |
| **Act 4** | Lv.51 | Isle Of Kin | Blind Beast | **+2 武器套天赋点** | `[ ]` |
| **Act 4** | Lv.51 | Trial Of The Ancestors | Hinekora | **+2 武器套天赋点**（累计 16 点集齐） | `[ ]` |
| **Act 4** | Lv.51 | Eye of Hinekora | Silent Hall | **+5% 最大魔力**（缓解连丢陷阱 / 图腾蓝耗） | `[ ]` |
| **Act 4** | Lv.51 | Eye of Hinekora | Tribal Medicine（二选一） | 选 **② 偏斜值（12% 闪避值）+ ES 充能** | `[ ]` |
| **Act 4** | Lv.51 | Abandoned Prison | Goddess of Justice（二选一） | 选 **① +30% 生命药剂回复** | `[ ]` |
| **Act 4** | Lv.52 | Halls Of The Dead | Tawhoa / Tasalio / Ngamahu | Tawhoa 选 **① +5 敏捷**；Tasalio 选 **① +5 智力**；Ngamahu 选 **② +5% 火焰抗** | `[ ]` |

---

*最后更新：2026-12-11（已接入 1.0 暗影天赋树双线路线、修正 `Glacial Rune` 与武器套口径，并完成双修过滤器开服前终检）*
