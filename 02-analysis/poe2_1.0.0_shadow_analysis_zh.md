# 《流放之路 2》1.0 暗影（Shadow）总览

> **本文定位**：跨职业的**总览与对照**，不重复节点级细节。
> 每个升华的完整机制、数值、配点方案见各自的专题文档：
> - [刺客（Assassin）深度分析](poe2_1.0.0_assassin_analysis_zh.md)
> - [渗透者（Infiltrator）深度分析](poe2_1.0.0_infiltrator_analysis_zh.md)
> - [刺客升华树](../04-reference/poe2-shadow-1.0-assassin-tree-analysis.md)（6 分支）
> - [渗透者升华树](../04-reference/poe2-shadow-1.0-infiltrator-tree-analysis.md)（4 分支）
>
> **数据来源**：1.0.0 官方 Patch Notes 正文 + 官方升华树说明 + poe2db 1.0.0 + poe2brain 0.5.5 机制库

---

## 一、职业基本盘

| 项目 | 数值 |
|---|---|
| 力量 / 敏捷 / 智力 | **7 / 11 / 11** |
| 主武器 | 匕首（Dagger） |
| 升华 | **刺客（Assassin）**、**渗透者（Infiltrator）** |
| 新基底 | 20+ 匕首、**20+ 陷阱（Trap）** |
| 新技能 | **29 个**（PN 逐一列出） |
| 天赋树 | 暗影/武僧区新增 **166 个**暗影主题天赋（全职业最多） |
| 专属基石 | **Embrace the Night**（暗影/武僧出生点东北） |

### 1.1 关键结构性发现：陷阱是「物品」

公告有两处互证：

1. `Added over 20 Trap base item types.`（新增 20+ **陷阱基底物品类型**）
2. `Added Swords, Daggers and Traps as reward options for the Corrupted Precursor Beacon.`（把**剑、匕首、陷阱**列为奖励类别）

第 2 条把「陷阱」与武器类型并列，说明 1.0 的陷阱是**可装备物品类别**，不是 PoE1 那种纯技能。

> **置信度：高**（两条独立证据）。但陷阱占用哪个装备槽，官方未说明。

---

## 二、两条升华的分野

### 2.1 一句话概括

| 升华 | 一句话 |
|---|---|
| **刺客（Assassin）** | **击杀节奏型**：用 Shade 复制放大单体、用 Killstreak 放大清图、用潜行偏斜撑生存 |
| **渗透者（Infiltrator）** | **技能循环型**：把「陷阱 + 危险物状态机 + 穿刺转化 + 混沌控制」四个系统缝在一起 |

**刺客 = 毒 / 连杀 / 暗影；渗透者 = 穿刺 / 混沌 / 陷阱。**

---

### 2.2 升华树结构速查

#### 刺客：6 条起点分支（`Dark Fortune` 由鲜血/潜行双线汇聚，已按 1.0.0 JSON 纠偏）

| 分支 | 核心节点 | 点满 |
|---|---|---|
| 剧毒 | Lethal Venom（50% 转 16s 坏死毒） | 2 点 |
| 收割/连杀 | Reaper's Touch（稀有/传奇 15% more）→ Soul Collector | 4 点 |
| 灵魂契约 | Prospero's Blade | 2 点 |
| 印记 | Marked for Death（独立终点） | 2 点 |
| 鲜血 → 黑暗 | First Blood（Bloodstalker）→ Dark Fortune（3 Darkness/s） | 4 点 |
| 潜行 → 黑暗 | Into the Shadows（Veil of Night / Elusive Shade 二选一）→ Dark Fortune | 4 点（与鲜血双走共 7 点） |
| **合计** | **9 小点 + 8 大点** | **17 点**（单线进黑暗 **16 点**） |

#### 渗透者：4 条分支（10 小点 + 8 大点）

| 分支 | 核心节点 | 点满 |
|---|---|---|
| 致盲/替罪羊 | Stolen Sight → Perfect Crime | 4 点 |
| 火焰引爆 | Leave No Trace | 2 点 |
| 周密计划 | Expert Planning（含前置小点共 +38% CDR） | 2 点 |
| 三大盗窃目标（**单条路径**） | Target → The Grand Heist | 4 点 |
| **合计**（单路径全分支 / 全树） | | **12 点**（全树 **18 点**） |

> **共同约束**：角色升华点上限 **8 点**。
> - 刺客全树共 **17 点**（单线进黑暗 16 点）→ 只能覆盖约一半；但 `Into the Shadows → Dark Fortune` 仅需 4 点，终局配点比旧图宽松得多
> - 渗透者单路径全分支需 **12 点**（全树 18 点）→ 必须取舍
>
> **两者都必须放弃部分分支**，这是 1.0 暗影构筑的核心矛盾。

---

### 2.3 刺客：四个核心系统（摘要）

完整机制见[刺客分析](poe2_1.0.0_assassin_analysis_zh.md)。

| 系统 | 机制要点 | 关键数值 |
|---|---|---|
| **Shade（暗影分身）** | 敌人分不清你与 Shade；**近战伏击时 Shade 复制该攻击** | 复制伤害 **50% less**，默认上限 **3 个**，持续 **6 秒**；伤害归**玩家** |
| **Killstreak** | 击杀累积，分段解锁 | **8 秒**未击杀回到已达成里程碑（非清零）；**600 层** +40% 暴击率，**1000 层**对传奇斩杀 |
| **Darkness** | 伏击消耗全部，每点增伤 | 默认上限 **50**（暗影基础树可再堆 `+13`），`Dark Fortune` 回复 **3/秒**，每点 **2% more** → 默认满层 **+100% more**；与 Rage **互斥** |
| **Reaper's Touch** | 击杀稀有/传奇得层，普通怪处决 | 上限 **100 层**，**10 秒**清空；另提供**对稀有与传奇 15% more 伤害** |

**Shade 的 2.5 倍乘区**：

| Shade 数量 | 近战伏击总伤害 |
|---|---|
| 0 | 100% |
| 1 | 150% |
| 2 | 200% |
| **3（上限）** | **250%** |

**Eclipse 的真实窗口**：默认 50 上限下，无回复约 **8.3 秒**，含 `Dark Fortune`（3/秒）约 **8.9–9.0 秒**（前 4 秒免费、第 5 秒起 6/秒且每秒 +40% 递增；叠加暗影基础树 `+13 Max Darkness` 与 `Grim Bargain` 暴击回黑暗可进一步延长）。

---

### 2.4 渗透者：四个核心系统（摘要）

完整机制见[渗透者分析](poe2_1.0.0_infiltrator_analysis_zh.md)。

| 系统 | 机制要点 | 关键数值 |
|---|---|---|
| **危险物状态机** | 1.0 改为「装填 → 可触发 → 到时 → 重装」，四条新规 | **Izaro's Prototype** 每 **2.5 秒**脉冲强制引爆+重装（被引爆危险物 **30% less 伤害**），图腾 **10 秒** |
| **Spectral Impale** | 穿刺被抽取时**改为附加混沌伤害**并爆炸 | 爆炸 = 储存伤害 **60%**，**1.5 米**，无法缩放 |
| **Neurotoxin** | 混沌命中累积，满值定身 | **5 秒**定身 + **20%** 混沌增伤；**12 秒**免疫；需累计 **500% 异常阈值**的混沌伤害 |
| **Runic Ward** | 致命伤害拦截池（非护盾） | Cadigan's Forge：胸甲护甲+闪避每 **5 点** +1，ES 每 **5 点** +2 |

**Dart Traps**（核心输出）：冷却 **0.30s / 6 次**（`Expert Planning` 后 7 次），Lv 1 攻伤 40% / Lv 18 攻伤 **120%**，**4 投射物**，命中中毒 + 残废。

---

## 三、与 1.0 全局改动的耦合（本文档独有）

### 3.1 暴击：暗影是最大受益者

1.0 对暴击做了系统性收紧：

| 改动 | 影响 |
|---|---|
| 天赋树**移除几乎所有「增加暴击率」来源** | 全职业暴击率来源枯竭 |
| **Critical Weakness 改为 +1% 总暴击率**（上限 10 层） | 从乘算变加算 |
| 武器暴击词缀改为**本地暴击率**（T1 57-66%） | 需重新评估武器 |
| **手套不再能出暴击伤害，改为可出暴击率** | 暴伤来源减少 |
| **珠宝不再出暴击率** | 又少一个来源 |

**为什么暗影免疫**：

| 暴击来源 | 数值 | 是否在天赋树上 |
|---|---|---|
| Assassin's Mark（10 层暴击弱点） | **10 层 × 1% × 1.42 ≈ +14.2%** | ❌ 升华自带 |
| Killstreak 600 层 | **+40% 暴击率** | ❌ 升华自带 |
| Stolen Sight（渗透者） | **+30% 提高暴击率**（+20% more 命中/闪避） | ❌ 升华自带 |

> 当所有职业的暴击率来源被删光时，暗影的暴击供给**全部来自升华**，完全不受影响。

### 3.2 中毒：刺客独占

| 1.0 改动 | 对暗影的影响 |
|---|---|
| 中毒基础持续 **2s → 4s** | 毒伤总量翻倍 |
| 新增 **Necrotic Poison**（不占层数上限） | 刺客 Lethal Venom 是核心供给方 |
| 天赋树**移除所有中毒来源** | 刺客从升华拿毒，相对优势扩大 |
| **Plague Bearer 施加坏死性中毒**，存储 4%→6% | 可叠二次爆发 |
| **Herald of Plague 扩散全部毒** | 清图毒扩散效率大增 |

### 3.3 穿刺：渗透者改写用途

| 1.0 改动 | 对暗影的影响 |
|---|---|
| 穿刺上限 **60 → 20 层** | 传统叠层加伤流被砍 2/3 |
| **从中毒目标抽穿刺 → 1.5m 爆炸** | 与 Spectral Impale 的 60% 混沌爆炸叠加 |
| **能施加穿刺的命中，始终禁止抽取穿刺** | 必须分离「施穿刺」与「抽穿刺」两个技能 |

> 穿透者的穿刺流不是「叠层加伤」，而是「**存伤害 → 抽出来炸混沌**」。

### 3.4 危险物：渗透者独占控制权

1.0 把危险物改成带「装填状态」的状态机（四条新规），而 `Izaro's Prototype` 是唯一能**接管这个状态机**的升华。

### 3.5 陷阱辅助的可用性变化

公告：`Support gems no longer assume that attacks hit enemies, meaning that attacks that do not hit (currently Hollow Form and throwing a Trap) will no longer be supported by many support gems.`

**「投掷陷阱」被明确定义为「不命中的攻击」**，因此大量辅助宝石**无法**作用于投掷陷阱本身，只能作用于陷阱触发出来的技能。

> 这是暗影玩家最容易踩的坑——辅助配置逻辑与普通攻击流完全不同。

### 3.6 Embrace the Night 基石

暗影/武僧出生点东北的新基石：

> 你**没有 Spirit**
> 基础最大 Nightguard 为 **100**，每级 **+10**
> 受到的伤害在扣除生命或能量护盾之前，先从 Nightguard 中「保留」
> Nightguard 保留持续 **5 秒**

| 角色等级 | 最大 Nightguard |
|---|---|
| 1 | 110 |
| 50 | 600 |
| 90 | **1000** |
| 100 | 1100 |

**代价**：完全没有 Spirit = 不能开任何光环（Herald、Plague Bearer、Banner 等全部失效）。

> 对**不依赖光环的纯物理/陷阱暗影**是纯收益；对需要 Herald of Plague 的毒流直接冲突。
> **这是刺客毒流与坦克流的分水岭。**

### 3.7 其他相关改动

| 改动 | 影响 |
|---|---|
| **Charm 槽 3 → 6** | 生存空间大幅提升 |
| **药剂系统全面加强**（回复率 ×2~2.5） | 暗影生命池偏薄，收益高 |
| **偏斜值（Deflection）** 基础 40% 减免、95% 上限 | 潜行偏斜链的价值基础 |
| **冻结/钉刺可多次消耗**（稀有 2 次 / 传奇 3 次） | Assassin's Mark 依赖定身，可重复触发 |
| **技能冷却改为「效果开始时」进入** | 被打断不再吃冷却 |

---

## 四、两个升华的横向对比

| 对比项 | 刺客 | 渗透者 |
|---|---|---|
| **升华树分支数** | **6 条** | **4 条** |
| **全点满消耗** | **17 点**（单线进黑暗 16 点） | **12 点**（单路径全分支；全树 18 点） |
| 强度来源 | **击杀节奏**（Killstreak / Reaper's Touch） | **技能循环**（Hazard 状态机） |
| Boss 战 | 资源枯竭，断崖下跌 | **不依赖击杀，反而更强** |
| 衰减惩罚 | **8 秒 / 10 秒硬衰减** | 无硬衰减 |
| 核心乘区 | Shade 复制（2.5 倍）+ Darkness（+100% more） | 穿刺转化 + Neurotoxin 控制 |
| 复杂度来源 | 6 套资源 + Shade 投放位置 | 状态机 + 穿刺分离 + 混沌计量 |
| 生存手段 | 潜行全偏斜 + Shadowcloak 点减伤 + Cloak of Darkness 守护 | Runic Ward 反秒杀 + Scapegoat 转移 |
| 清图能力 | ★★★★★ | ★★★★☆ |
| 单体爆发 | ★★★★☆ | ★★★★☆ |
| Boss 战 | ★★☆☆☆ | ★★★★☆ |

### 选谁？

| 你的目标 | 推荐 |
|---|---|
| **开荒 / 清图爽快** | **刺客**（Killstreak 雪球 + Reaper's Touch 无限终结） |
| **Boss / 硬核 / SSF** | **渗透者**（不依赖击杀，Runic Ward 抗秒杀） |
| **操作简单** | 渗透者（无硬衰减），但**陷阱布置仍需适应** |
| **上限最高** | 刺客（Eclipse + 3 Shade = **5.0~5.25 倍**理论乘区），但**窗口基础约 8.3 秒且需先攒 100 Glory** |

---

## 五、技能清单（29 个）

PN 原文列出的 29 个新技能，按 poe2db 已同步的**阶级**整理：

| 阶级 | 技能 |
|---|---|
| 1 | Trap（陷阱）、Shrapnel Trap（破片陷阱） |
| 3 | Shroud（裹尸）、Freezing Trap（冰冻结陷阱）、Ethereal Knives（虚空之刃）、Viper Strike（毒蛇打击） |
| 5 | Blade of Night（夜幕之刃）、Concussive Trap（震荡陷阱）、Pestilent Volley（疫毒齐射） |
| 7 | Fire Trap（火焰陷阱）、Shadow Assault（暗影突袭）、Whispers of the Damned（亡者低语） |
| 9 | Shadow Extraction（暗影抽取）、Whirling Blades（旋刃）、Poison Trap（剧毒陷阱） |
| 11 | Electrocution Trap（电刑陷阱）、Detonate（引爆）、Duplicity（双重身） |
| 13 | Null Trap（虚空陷阱）、Contingency Plan（应急预案）、Blade Vortex（刀阵）、Cluster Trap（集束陷阱）、Eclipse（蚀） |
| 14 | Cloak of Darkness（暗影斗篷） |
| 4 | Scrap Collector（拾荒者） |
| 8 | Grim Bargain（残酷交易） |
| 渗透者授予 | Scapegoat、Dart Traps |

> **注**：`Plague Bearer`、`Herald of Plague`、`Trail of Caltrops`、`Ghost Dance` 是**既有技能**，1.0 中被重新归类到暗影的技能切割页。
>
> ⚠️ **数据缺口**：PN 原文共列出 29 个暗影新技能；上表已按 poe2db 阶级整理 26 个（含基础技能 `Trap` 与 `Shrapnel Trap`），其余 5 个 PN 条目中，`Cobra Lash`（灵蛇鞭击）在 poe2db 仅收录旧版数据（缺 1.0 阶级），而 `Nightmare`（梦魇）、`Jagged Edge`、`Viper's Bite`、`Weaver's Trap` 四个在 poe2db 1.0.0 尚无独立页面（404）。**需游戏内确认。**

### 结构性观察

- **9 个陷阱技能**（Shrapnel / Freezing / Concussive / Fire / Poison / Electrocution / Null / Cluster / Weaver's）覆盖 物理/冰/火/毒/雷/虚空 六种伤害类型
- **匕首技能**以「快速多段 + 异常」为主
- **暗影系技能**（Shroud、Cloak of Darkness、Shadow Assault、Shadow Extraction、Whispers of the Damned、Nightmare、Eclipse）围绕 Stealth / Shade / 潜行设计

---

## 六、信息状态

### 已确认（1.0.0 官方 JSON + 官方公告）

| 项目 | 结论 |
|---|---|
| ✅ 刺客树结构与小点 | **6 起点分支**（`Dark Fortune` 由 `First Blood`/`Into the Shadows` 双线汇聚，`Marked for Death` 独立 2 点），**8 大点 + 9 小点**（全树 17 点），全部小点数值已补全 |
| ✅ 渗透者树结构与小点 | **4 条分支**，底部三条盗窃路径汇聚，**8 大点 + 10 小点**（单路径全分支 12 点 / 全树 18 点），全部小点数值已补全 |
| ✅ 陷阱是物品 | 双手武器（TrapTool），3 前 3 后词缀 |
| ✅ 1.0.0 终版核心数值纠偏 | `Lethal Venom`（50%/16s）、`Dark Fortune`（3/s）、`Reaper's Touch`（稀有+传奇 15% more）、`Izaro's Prototype`（2.5s / 30% less）、`Dart Traps`（0.30s / 6 次） |
| ✅ 暗影基础树关键节点 | `+13 Max Darkness`（含 `A Debt to Darkness`）、`Specialty Sapper`（+1 冰冻/感电消耗 + 10% 重装）、`Engineering Enigma`（+1 陷阱充能）、`Prospero's Due` 涂油大点等已落地 |

### 仍待确认

| 项目 | 状态 |
|---|---|
| Soul Contracts / Prospero's Coins 完整词缀池与交易规则 | 12-10 实机已确认部分词缀，完整表待解包/游戏内确认 |
| `Jagged Edge` / `Viper's Bite` / `Weaver's Trap` | poe2db 查不到，疑似改名 |
| **所有构筑的 PoB2 实测** | **未做**（PoB2 引擎树仍停留在 `0_5`，待 `TreeData/1_0`） |

---

## 七、一句话结论

**刺客是「清图机器」**——Killstreak + Reaper's Touch 让它在刷图上几乎无敌，但所有资源都有 8~10 秒衰减，进入纯 Boss 战就资源枯竭。

**渗透者是「机制实验田」**——Neurotoxin、Spectral Impale、危险物状态机接管，每个节点都在引入新系统，上限高但复杂度也高，且 Boss 战不依赖击杀反而更强。

**两者共享的决定性红利**：1.0 把暴击率、中毒、穿刺、致盲的来源从天赋树上删光了，而暗影两条升华都从自身提供了这些来源。**这是暗影在 1.0 里最被低估的结构性优势。**
