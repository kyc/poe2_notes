# 刺客（Assassin）1.0 终局转型指南：Viper Strike 开荒 → `Eclipse + 3 Shade` 爆发流

> **文档定位**：本指南承接 [刺客开荒轮椅指南](poe2_1.0.0_assassin_leveling_wheelchair_zh.md) 与 [开荒速查卡](poe2_1.0.0_assassin_leveling_cheatsheet_zh.md)，详解通关 Act 6 进入异界图鉴（Endgame）后，如何从「非暴击持续毒伤（DoT）」平滑转型为「**高暴击 + 满额 Darkness 伏击 + 3–5 暗影分身（Shade）同频复制**」的高上限爆发体系（装备 1.0 新传奇鞋 **`Nightwalker（夜行者）`** 可从 3 分身扩至 **5 分身**）。
>
> **理论依据与置信度**：
> - 机制与乘区拆解见 [刺客深度分析](../02-analysis/poe2_1.0.0_assassin_analysis_zh.md) 与 [刺客升华树](../04-reference/poe2-shadow-1.0-assassin-tree-analysis.md)
> - 所有技能数值均来自 1.0.0 官方 Patch Notes（news/683）及 poe2db 1.0.0 抓取数据，未经 PoB2 实测

---

## 一、转型定位与硬性门槛（何时洗点）

### 1.1 为什么要分阶段转型？

开荒期采用纯毒轮椅流（仅需 2 点 `Lethal Venom` + `Viper Strike`）是因为 1.0 删光了天赋树上的暴击率来源，且 `Eclipse` 体系同时依赖**高暴击、4 次试炼全 8 点升华、高精神池与多技能联动**。

**切忌 52 级刚解锁 `Eclipse` 就立刻洗点**——在暴击率未达标、`Grim Bargain` 无法通过暴击稳定回黑暗前，`Eclipse` 窗口外会陷入严重输出真空。

### 1.2 启动转型的四项硬性前置条件

满足以下全部 4 条后，再开始洗点换装：

| 前置项 | 最低门槛 | 原因与依据 |
| :--- | :--- | :--- |
| **1. 角色等级** | **≥ 70–78 级** | 升华赋予的 `Assassin's Mark`（技能等级 18）需求等级为 **78 级**；终局最高物理白字匕首 `Cinquedea` 掉落等级为 **65 级**。 |
| **2. 升华点数** | **集齐全部 8 点**（完成 4 次试炼） | 按 1.0.0 JSON 实测拓扑，核心体系为 **`Into the Shadows (Elusive Shade) → Dark Fortune`（4 点）** + **`Marked for Death`（2 点，独立终点）** + `Lethal Venom` 或 `Reaper's Touch`（**2 点**），缺一不可。 |
| **3. 暴击启动底子** | **双本地暴击匕首 + 暴击率手套** | 1.0 天赋树删除了几乎所有暴击率节点，必须先购齐武器本地暴击后缀与手套暴击率词缀。 |
| **4. 洗点金币储备** | **15 万–30 万金币** | PoE2 无后悔石（Orb of Regret），重洗普通天赋树与升华节点全部消耗金币（75 级左右单点洗点成本约数千金币）。 |

---

## 二、升华洗点与 8 点预算分配

保留开荒期已点的剧毒分支（2 点），按 1.0.0 官方 JSON 实测拓扑将剩余 6 点投入 **潜行→黑暗汇聚支线（4 点）** 与 **死亡标记独立支线（2 点）** 即可完成「路线 I · 混合毒爆」零摩擦首转；后期装备彻底毕业后，也可选择洗掉剧毒分支换取「路线 II · 纯直伤攻坚」。

### 2.1 升华节点配置总表（8 点预算 · 1.0.0 JSON 实测拓扑）

| 分支 | 节点路径（含前置小点数值） | 点数 | 核心机制与实战定位 |
| :--- | :--- | :--- | :--- |
| **潜行 → 黑暗**；*(必点核心 + 生存)* | `(-15% 敌侦测)` → **`Into the Shadows (Elusive Shade / Veil of Night)`** → `(+4% 潜行移速)` → **`Dark Fortune`** | **4 点** | • **`Into the Shadows` 动态切换（参考 Pohx 12-10）**：受击自动触发瞬发潜行 + Shade + 10m 致盲；**前期攻坚选 `Elusive Shade`**（潜行偏斜所有命中，40% 减伤防暴毙），**后期高密度弹幕刷图**可花少量金币洗同位变体 **`Veil of Night`**（被偏斜的命中不破潜）保节奏。<br>• **`Dark Fortune`**（1.0.0 JSON 汇聚节点）：每秒自然回复 **3 点 Darkness**（早期预览图为 1 点）；伏击消耗全部 Darkness 每点造成 **2% more 伤害**（默认 50 上限 = **`+100% more`**，暗影基础树还可堆 `+13`）；黑暗残响额外赋予 **+5 层 `Shadowcloak`**。 |
| **死亡标记**；*(必点暴击乘区 · 独立终点)* | `(+12% 印记效果)` → **`Marked for Death`** | **2 点** | • 赋予 `Assassin's Mark`，定身目标后一次性施加 **10 层暴击弱点**（Lv 1 即 +25% 幅度 ≈ +12.5% 总暴率，Lv 18 +42% 幅度 ≈ **+14.2% 总暴击率**），1.0 最稀缺的暴击率乘区。 |
| **路线 I：混合毒爆**；*(推荐首转，保留开荒分支)* | `(+12% 毒幅度)` → **`Lethal Venom`** | **2 点** | **平滑度最高**：无需洗掉开荒升华，继续以 `Viper Strike` 作为主力伏击技能，吃满击中直伤 + 快 30% 中毒 + **50% 概率转化 16 秒不可缩放坏死性中毒**（1.0.0 JSON 终版期望叠层较旧图翻倍）。 |
| **路线 II：纯直伤攻坚**；*(后期极限毕业可选)* | `(对传奇 +20% 暴伤)` → **`Reaper's Touch`** | **2 点** | 放弃中毒转化，换取**对稀有（Rare）与传奇（Unique）敌人不依赖任何资源的常驻 `15% more` 伤害**，以及刷图击杀稀有怪后对普通/魔法怪的无限阈值终结（处决）。 |

---

## 三、换装与词缀重构清单

1.0 对装备暴击与珠宝词缀做了结构性重构（**武器暴击改为本地暴击率、手套改出暴击率、珠宝删除暴击率只留暴伤、半径类珠宝范围 -30%**），换装必须严格围绕 1.0 新词缀池进行。

### 3.1 逐部位换装对照表

| 装备部位 | 开荒旧配置（淘汰） | 终局转型目标（新购 / 重铸） | 1.0 关键词缀优先级与镶嵌物细节 |
| :--- | :--- | :--- | :--- |
| **主 / 副手匕首** | 纯物理 / 毒幅度匕首（无暴击词缀） | 双持 **`Cinquedea`**（65 级最高物理底子 `21–62`）或 **`Kris Knife`**（49 级 `1.65 APS` 高速底子） | • **前缀**：`物理伤害 %` + `点伤物理`（+ `点伤混沌`）。• **后缀（核心）**：**本地暴击率 `+(4.41–5)%`**（将匕首 15% 基础暴击率拉升至 `19.4%–20%`）+ `暴击伤害加成` + `攻击速度` / `+近战技能等级`。• **镶嵌**：主手插 `Iron Rune`（14–20% 武器物理伤）或 1.0 重做的 `Celestial Alloy`（5–8% 武器暴击率）；副手可留 1 颗 `Mind Rune`（5–8% 物理吸蓝）或 `Body Rune`（5–8% 物理吸血）。 |
| **手套** | 生命 + 攻速 + 抗性 | 高闪避或闪避/ES 复合底子（`Dex` / `Dex+Int`） | **1.0 核心红利**：手套不再出暴伤，**后缀必须洗出「暴击率（Critical Hit Chance）」** + `攻击速度` + 抗性；前缀找 `最大生命` + `攻击点伤物理`。 |
| **胸甲 / 护符**；*(精神池决定上限)* | 纯生命 / 抗性装（仅靠剧情 60 精神） | **`Solar Amulet`**（自带精神基底）+ 高闪避/ES 胸甲 | 尽量在护符与胸甲凑出 **+30 至 +60 精神（Spirit）**，将总精神池推至 **90–120 点**，解锁双 60 精神完全体光环。 |
| **鞋子** | 常规开荒移速鞋 | **进攻毕业首选：`Nightwalker（夜行者）`**（5 级新传奇鞋，基底 `Frayed Shoes`）<br>*（抗性不足时过渡：高闪避/ES 稀有鞋 `25%–35% 移速 + 生命 + 抗性`）* | • **核心上限突破**：提供 **`+2 to Shade Limit`**（分身上限 3 → **5 个**，伏击复制倍率从 `250%` 跃升至 **`350%`**，等效独立 `+40% more` 总伤）+ `10% 移速`（潜行 `20%`）+ 26 级解锁 `Level 8 Shadowstep`（0 耗蓝，翻滚替换为 `4.3m` 瞬移并在原位留 1 个 Shade，潜行 CD `~3.40s`）。• **配装代价**：鞋位无生命与元素/混沌抗性，需在头/胸/手/戒指拉满 75% 三系抗性。 |
| **头盔 / 腰带** | 常规开荒抗性装 | 高闪避/ES 头盔 + 高生命/双抗腰带 | 补齐 75% 三系元素抗性 + 混沌抗性正向；**6 个护符（Charm）槽保持全满**（解冻、止血、解毒、灭火、接地、防眩晕）。 |
| **珠宝** | 毒幅度 / 持续伤害珠宝 | 稀有普通珠宝（避开半径类珠宝，1.0 范围已削弱 30%） | 1.0 珠宝已删除暴击率词缀，全孔锁定 **`最大生命 + 暴击伤害加成 + 攻击速度 / 技能速度`**。 |

### 3.2 终局转型仓库 / 市集检索正则（已通过 `poe2brain` 校验）

```text
# 1. 本地暴击 / 高物理 / 攻速匕首
"item class: daggers" "to critical hit chance|increased physical damage|increased attack speed"

# 2. 暴击率 / 攻速手套
"item class: gloves" "critical hit chance|increased attack speed"

# 3. 暴击伤害加成 / 生命珠宝
"item class: jewels" "to maximum life|critical damage bonus"

# 4. 精神 / 生命护符
"item class: amulets" "to spirit|to maximum life"
```

---

## 四、精神（Spirit）配置与完整技能连线清单

### 4.1 精神（Spirit）三档配置演进

| 总精神池 | 保留组合 | 实战机制收益 |
| :--- | :--- | :--- |
| **60 Spirit**；*(转型起步标配)* | **`Grim Bargain`**（8 阶，60 Spirit） | **核心引擎**：暴击时 **`+5 Darkness`**（大幅加速攒满 100 Glory 开 `Eclipse`），且消耗黑暗视作提高 10%（50 点算 55 点 → `Dark Fortune` 伏击增伤从 `100% more` 提至 **`110% more`**）。 |
| **90 Spirit**；*(过渡进阶)* | **`Grim Bargain`**（60）+ **`Ghost Dance`**（30）或 **`Herald of Plague`**（30） | 兼顾黑暗回流与防猝死 ES 瞬回（路线 I 混合毒爆刷图可用 `Herald of Plague`）。 |
| **120 Spirit**；*(终局完全体)* | **`Grim Bargain`**（60）+ **`Cloak of Darkness`**（14 阶，60 Spirit） | **攻防闭环（⚠️ 需开服实测）**：激活 `Cloak of Darkness` 后每实际消耗 1 点 Darkness 转化 **10 点守护（Guard，持续 4 秒）**；若 `Eclipse` 窗口内「视为消耗满额 55 Darkness（`count as expending`）」能触发 `Cloak of Darkness`（`Darkness that you consume`），则每次挥刀均可刷新 **550 点全伤守护盾**。**风险提示**：按 GGG 词条惯例，「视为消耗」存在不触发「实际消耗」衍生事件的可能，若实测不联动，120 Spirit 可改开 `Ghost Dance` + 其他防御/功能光环。 |

### 4.2 主动技能与辅助宝石连线表（按 1.0 改动校验）

| 技能定位 | 技能名称（阶级） | 推荐辅助宝石连线（4–6 孔） | 核心作用与 1.0 联动细节 |
| :--- | :--- | :--- | :--- |
| **主力输出**；*(路线 I · 混合毒爆)* | **`Viper Strike`**（1 阶） | `Close Combat II`（近战 II）；+ `Rapid Attacks II`（1.0 改 20% 攻速）；+ `Supercritical`（1.0 给 +75% 暴伤）；+ `Swift Affliction II`（1.0 给 30% more 毒幅度）；+ `Deadly Poison II`（6 孔补） | `Eclipse` 期间每次攻击都算**伏击（Ambush）**，不仅享受 3 个 Shade 复制（`2.5x`）× `Dark Fortune`（`2.1x`），还会持续刷新「伏击后接下来 3 次近战攻击首次命中触发 `Virulent Burst`」，实现全自动连环毒爆。 |
| **主力输出**；*(路线 II · 纯直伤)* | **`Shadow Assault`**（5 阶） | `Close Combat II` + `Rapid Attacks II` + `Supercritical` + `Concentrated Area`（范围集中）+ `Execute III`（处决 III） | 非潜行时三连击第三击造 Shade 并**将场上所有其他 Shade 全部传送到 Boss 位置重复冲刺（177% 伤害）**；潜行 / `Eclipse` 期间直接使用则跳过前两击，**直接瞬移打出终结打击**。 |
| **黑暗制造器** | **`Blade of Night`**（3 阶） | `Rapid Attacks I/II` + `Pin`（1.0 改名，叠加定身累积）+ `Prolonged Duration II`（延长 `Engulf` 持续） | 命中施加 `Engulfed in Darkness`（被定身或死亡时爆炸掉落 **+5 Darkness 黑暗残响**并叠加 `Shadowcloak`），同时作为下一步抽取高血量 Shade 的前置。 |
| **高血量 Shade 制造** | **`Shadow Extraction`**（7 阶） | `Close Combat I` + `Supercritical` + `Rapid Attacks I` | 命中被 `Engulfed in Darkness` 的敌人时消耗减益，生成一个 **64% 角色最大生命的高血量 Shade** 并背刺（177% 伤害），Boss 战不易被范围技能瞬间清掉。 |
| **位移与一键聚怪** | **`Shroud`**（1 阶）+ **`Shadowstep`**（8 级，传奇鞋 `Nightwalker` 赋予） | `Shroud` 连 `Cooldown Recovery I/II` + `Blind`；`Shadowstep` 0 耗蓝替换翻滚（无需额外孔位） | `Shroud` 7 秒瞬发位移打断后摇并在起点留 Shade 进潜行；配合 `Nightwalker` 的 `Shadowstep`（翻滚即 `4.3m` 瞬移并原位留 1 个 Shade，潜行 CD `~3.40s`）快速铺满 5 个 Shade，再打一发 `Shadow Assault` 第三击一键全部拉到 Boss 脸上。 |
| **暴击弱点触发器** | **`Assassin's Mark`**（升华 Lv.18）；+ 副手 **`Freezing Trap`**（1 阶） | 印记连 `Prolonged Duration I/II` + `Cooldown Recovery I`；副手陷阱连 `Magnified Area I` | 利用 1.0「冻结 / 钉刺可多次消耗（稀有 2 次 / 传奇 3 次）」机制，用带 `Pin` 的 `Blade of Night` 或副手 `Freezing Trap`（250% more 冰冻累积）快速定身 Boss，反复引爆印记拿满 **10 层暴击弱点（+14.2% 总暴击率）**。 |
| **终极爆发开关** | **`Eclipse`**（13 阶） | **`Glorious Carnage`**（1.0 新辅助，PN L1292，击杀额外充能 Glory，参考 ZiggyD，数值待开服核验）+ `Cooldown Recovery I/II`（如适用） | 需 **100 Glory**（通过获取 Darkness 或 `Glorious Carnage` 击杀积累）。开启后前 4 秒不扣黑暗，第 5 秒起按 `6/s` 且每秒递增 40% 加速流失（默认 50 上限无回复约 **8.3 秒**，含 `Dark Fortune` 3/s 约 **8.9–9.0 秒**，叠加暗影树 `+13 Max Darkness` 与 `Grim Bargain` 更长），期间提供「全攻击视为满额 Darkness 伏击 + Shade 持续时间暂停」爆发窗口。 |

---

## 五、终局 Boss 战 `Eclipse` 爆发操作轴（基础约 8.3 秒窗口）

```text
[阶段 1 · 铺场与攒资源]
  ├─ 对 Boss 挂 Assassin's Mark
  ├─ 打 Blade of Night 挂 Engulfed in Darkness + 触发定身（拿满 10 层暴击弱点 ≈ +14.2% 总暴击）
  ├─ 接 Shadow Extraction 消耗减益，生成 64% 最大生命的高血量 Shade
  ├─ 释放 Shroud 位移 + Shadowstep（Nightwalker 翻滚留分身）快速铺满 3–5 个 Shade → 打一发 Shadow Assault 第三击把场上所有 Shade 一键吸到 Boss 脸上
  └─ 靠暴击（Grim Bargain +5）与黑暗残响（+5）攒满 50 Darkness 与 100 Glory

[阶段 2 · 开启 Eclipse（前 4 秒免扣 + 第 5 秒起加速流失，基础约 8.3 秒）]
  ├─ 按下 Eclipse → 场上 3–5 个 Shade 持续时间冻结，每次近战攻击全部视为满额 Darkness 伏击
  ├─ 单次挥刀理论乘区 = 默认 3 Shade 2.5x × 2.1x = 5.25 倍；装备 Nightwalker（5 Shade）3.5x × 2.1x = 7.35 倍
  └─ 若已开 Cloak of Darkness（120 Spirit）且实测「视为消耗」可触发转化，每刀同步刷新 550 点全伤守护（Guard）护盾

[阶段 3 · 窗口收尾]
  └─ 约第 8.3 秒（不计窗口内回黑暗）Darkness 耗尽退出 Eclipse → 切回游走节奏重复阶段 1 攒下一轮 Glory
```

---

## 六、转型期常见踩坑与数据可信度

### 6.1 四大转型踩坑预警

1. **未凑齐暴击装就提前洗掉 `Lethal Venom`**：`Grim Bargain` 依赖**暴击**才能每次稳定回复 5 点 Darkness；暴击率过低会导致 Darkness 恢复极慢，100 Glory 攒不出来。务必保留 `Lethal Venom` 作为过渡护城河。
2. **点选 `Embrace the Night` 基石**：该基石会**彻底禁用 Spirit**，导致 `Grim Bargain`、`Cloak of Darkness`、`Herald of Plague` 全部失效。本流派**绝对不能点 `Embrace the Night`**。
3. **混用 Rage（盛怒）词缀**：`Darkness` 与 `Rage` 互斥，获得其中一种会挤掉另一种，武器与天赋避免拿盛怒词缀。
4. **手动逐个摆设 Shade 浪费时间**：无需走位把 3 个 Shade 挨个放在 Boss 旁边，直接利用 **`Shadow Assault` 第三击「将场上所有其他 Shade 传送到目标位置并重复冲刺」** 的机制即可一键聚拢。
5. **无脑假设 `Eclipse` 必触发 `Cloak of Darkness` 守护盾**：`Eclipse` 原文为 `count as ... expending maximum Darkness`（视为消耗），而 `Cloak of Darkness` 要求 `any Darkness that you consume`（实际消耗）。1.0 开服后务必先在藏身处或低阶图实测该联动是否生效，若不生效则不要强行堆 120 Spirit 开 `Cloak of Darkness`。

### 6.2 数据可信度说明

| 数据项 | 来源 | 置信度 |
| :--- | :--- | :--- |
| `Eclipse` / `Grim Bargain` / `Cloak of Darkness` / `Shadow Assault` / `Shadow Extraction` 技能数值 | poe2db 1.0.0 抓取数据（`assets/skills/`） | **高** |
| 新传奇鞋 `Nightwalker（夜行者）` 及赋予技能 `Level 8 Shadowstep` 数值 | 官方 1.0 倒计时预览图（2026-12-10） | **高（已核实）** |
| 升华分支拓扑、前置小点与 `Dark Fortune` / `Marked for Death` / `Elusive Shade` / `Lethal Venom` 数值 | 官方 1.0.0 preview `data.json`（`73854d1`）实测 | **极高** |
| 1.0 暴击词缀改版（武器本地暴击、手套暴击、珠宝删暴击）与冻结/钉刺多次消耗 | 1.0.0 官方 Patch Notes（news/683） | **高** |
| Soul Contracts 完整词缀池与 `Prospero's Due`（涂油大点：耗暴击球造分身 / 分身死 20% 回球） | `Prospero's Due` 已由 1.0 JSON 确证；硬币全池待开服 | **高 / 待补** |
| 全套终局 DPS / EHP 实际数值 | 本地 `poe2brain` 停留在 0.5.5，**未经 PoB2 实测** | **推算** |
