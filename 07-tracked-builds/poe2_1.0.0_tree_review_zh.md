# [Review] 07-tracked-builds × 1.0 天赋树（官方导出核验）

> **依据（优先级）**：① 官方导出 `poe2-skilltree-1.0/data.json`（`1.0.0 preview`，节点图含连边，可算路径成本）为天赋树唯一口径；② 本地 1.0 PN（`01-patchnotes/`）只补 PN 明文，PN 未载者不引；③ MCP `poe2_*` 的 PoB2 引擎树仍是 `0_5`（`pob2_tree_lag`），升华节点返回空，**本文不引用任何 PoB2 天赋数值**。
> **核验方法**：按节点名/词条全树检索（5593 节点）+ 升华图 BFS 路径成本 + 与暗影升华簇的欧氏距离定位基底树区域。距离仅作区域参考，非真实路径点数。
> **预览版警告**：导出为 preview，与开服正式版可能有数值差。凡导出与既有档案冲突且 PN 沉默者，本文标「冲突待实机」，不单方面判档案错；但**拓扑/存在性**冲突（节点不存在、连边方向）以导出为准，因其为机器可读图而非 OCR。

---

## 一、全局树事实（影响所有 build）

| # | 事实（导出/PN） | 对 tracked 的含义 |
| :--- | :--- | :--- |
| G1 | 珠宝孔：导出 `isJewelSocket` 67 个、`jewelSlots` 列表 68 个（PN 称 63）；孔不在属性主干道、位于大点之后（PN L959），暗影区附近有 2 个孔（距升华簇 ~3700–3800 单位，为最近的一批） | Moxsy 瞬逝毒「3 颗 `Undying Hate` 同圈多 `Fast Rot`」在导出中**无法验证**——转化池（`Fast Rot`/`Undying Hate`）根本不在导出数据内（全树检索 0 命中），须靠实机珠宝圈选，闸门维持 |
| G2 | 暴击率来源近乎清空：基底树仅 3 个带 increased Crit Chance 的节点，且 `Throatseeker`/`Erraticism` 实际是「暴伤↑、暴率↓」 | 依赖树上堆暴率的写法失效；`Grim Bargain`（暴击回黑暗）、`Marked for Death` 暴击弱点（另见 PN L684：`Critical Weakness` 改 +1% 总暴率、上限 10 层）须按「武器本地暴率 + 条件暴伤」重估，树只剩暴伤侧 |
| G3 | `Blind` 施加源：基底树仍有 `Disorientation`（盲效果↑+对盲增伤）、`Sand in the Eyes` 等**效果/条件**节点，但无通用「命中致盲」小点；PN L986 称已移除致盲等来源 | `Stolen Sight`（须 `Blinded by you` 的敌人）在场——节点文本为「`Enemies Blinded by you have 30% reduced Critical Chance` + 你有 Stolen Sight」，无稳定致盲源时仍空转的风险成立（同电动构想既有判断） |
| G4 | 穿刺：PN L986「移除穿刺来源」指**施加**源；导出基底树新增的是**专精**侧——暗影区有 `Vivisection`（+5 最大穿刺）、`Torturer's Thrill`（抽取后 4%/层穿刺幅度，上限 40%）、`Surpassing Extraction Chance` 小点（15% 额外抽取）、`Impale Magnitude` 12% 小点、`Blighted Barbs` | 物理穿刺流（Pohx/Jungroan）的树上投资**没有被删，反而有专属簇**；但「抽取穿刺 +20% 伤害」类旧节点不存在（见 Lazy 条） |
| G5 | 中毒时长缩减：基底树只有 `Building Toxins`（20% reduced Poison Duration +1 毒层上限，距暗影簇 ~7551，属远端）与 `Faster Poison` 5% 小点；绝大多数毒节点是**延长**持续（8–12% 小点、`Lasting Toxins` 40%） | 树本身**几乎不能**把毒压到 0.1s 以下；瞬逝毒的压缩必须靠珠宝/辅助/镶嵌物，树最多贡献 ~20%+零星 5% 加快。Lolcohol 五来源里「天赋减时」一项实际很弱 |
| G6 | 最大充能（+1 Power/Frenzy/Endurance）已删：导出仅剩「获得充能时同时获得最大充能」类转化小点（PN L981–982） | 任何依赖树上 +Max Charge 的老写法失效；本目录无 build 依赖此项，仅 `Expert Planning` 的升华 +1 冷却次不受影响 |
| G7 | 新基石 `Embrace the Night`（无 Spirit，Nightguard 100+10/级）位于暗影起始东北方（距暗影簇 ~4873，**就在暗影区**）；`Withering Disintegration`（你不造成 DoT）在女巫侧远端 | `Embrace the Night` 是暗影顺路可达的**陷阱基石**：点它即无 Spirit，`Ghost Dance`/`Herald of Ice` 等光环流（电动构想、Fubgun）绝对不可顺手点；毒/Decay 流（Moxsy 夏乌拉）不可点 `Withering Disintegration`（无 DoT 直接废掉凋零/毒） |
| G8 | 陷阱基底树（暗影区实锤 · 2026-12-10 复核增补）：暗影中内环 `group 1646`（`x≈6164–6636, y≈-1957`，`shadow_traps*`）同时拥有 **`Specialty Sapper`（`55114`：危险物冻结/电刑可多消耗 +1 次 + 10% 重装）** 与 **`Engineering Enigma`（`53287`：`Skills which Throw [Trap\|Traps] have +1 Cooldown Use`）**；外环另有 `Clever Construction`（`63659`：+1 陷阱技能等级 / +1 Trap Limit）、`Devastating Devices`（破隐触发陷阱按顺序 +10/20/+40% Rearm）、`Careful Planning`、10% 陷阱 CDR 小点与 5% Rearm 小点 | ⚠️ **原版 G8 纠偏**：① 原文漏检了 `53287 Engineering Enigma`（基底树**确实存在**投掷陷阱 +1 冷却充能大点）；② 原文以升华孤岛坐标（`13000, -10000`）测距误将 `group 1646` 判为「~9213 远端跨区」，实测坐标 `x≈6164–6636, y≈-1957` 实为暗影/武僧中内环核心陷阱簇，比外环 `Clever Construction`（`9167, -6835`）更近起点；`Rearm` 宝石侧仍有 Tier 1 `Rearm I`（25% 超越重装，PN L1496） |

## 二、升华图勘误（导出连边，先于逐 build 结论）

### 刺客（Shadow1，BFS 成本 = 边数 = 点数）

```
Assassin 起点
├─ Reaper's Touch (2) ─ Life/Mana on Kill ─ Soul Collector (4)
├─ Lethal Venom (2)          [叶子]
├─ Prospero's Blade (2)      [叶子]
├─ Marked for Death (2) ─ Mark Effect [叶子·死胡同]
├─ First Blood (2)           [叶子]
└─ Reduced Detection (1) ─ Into the Shadows (2) ─ Movement Speed (3) ─ Dark Fortune (4)
                             └ Ambush Damage ─ Dark Fortune （双入口汇合）
```

- **Dark Fortune 的前置是 `Into the Shadows`，不是 `Marked for Death`。** 本目录 Lazy/Pohx/ZiggyD 三档及汇总草案 G/H/J 路径均写「`(小点)→Marked for Death→(小点)→Dark Fortune` 4 点串联（4K 图勘误）」——**与导出图冲突，应回退**。`Marked for Death` 只有 `Mark Effect` 一个小点邻居，是叶子。
- 后果比旧勘误宽松：`First Blood (2) + Into→Dark Fortune 链 (4) + Prospero's Blade (2) = 8` **恰好可行**，Pohx 原案的「弹性位」在导出图下又活了；但 `Reaper→Soul Collector 链 (4) + Into→Dark Fortune 链 (4) = 8` 则**没有** First Blood（2+4+4=10 超预算）。
- `Into the Shadows` 是多选大点：两 variant 分别是「Deflected 击中不破潜」（Veil 向）与「潜行时偏斜所有击中」（Elusive 向），共用同一 grantskill。Pohx 的前期/后期切换 = 洗一个多选 variant，非换节点；洗点成本导出无数据。
- 数值冲突（待实机）：导出 `Dark Fortune` =「每秒回复 **3** 点 Darkness」（多档档案据 4K 图「修正」为 1 点/秒并称视频口述 3 为误读——**导出支持视频口径**）；导出 `Lethal Venom` =「30% faster；50% 概率重施为时长不可缩放 **16 秒** Necrotic」（档案通行的 20%/20s 在 PN 与导出中均无出处，PN 对该节点沉默）。

### 渗透者（Shadow2）

```
Infiltrator 起点
├─ Expert Planning (2) [叶子]      Cooldown 小点为其前置
├─ Target: Maligaro's Workshop (2) ─ Impale Effect ─┐
├─ Target: The Lord's Labyrinth (2) ─ Hazard Damage ─┼─ The Grand Heist (4) [多选]
├─ Target: Cadigan's Forge (2) ─ Runic Ward ────────┘    ├ Maligaro's Perfection（物品）
│                                                          ├ Izaro's Prototype（技能·图腾）
└─ Stolen Sight (2) ─ Shade Life ─ Perfect Crime (4)     └ Cadigan's Masterwork（技能）
   Leave No Trace (2) [叶子]
```

- **`Maligaro's Perfection` 与 `Izaro's Prototype` 不是独立大点**，而是 `The Grand Heist`（累计 4 点处）的多选 variant（导出 `variantEffects` 实锤，含第三项 `Cadigan's Masterwork`，各档均未提）。Fubgun「四升华二选一 Perfection / Stolen Sight」口径应改为：**三试炼（6 点）时已可抵达 Heist 做 Perfection/Izaro 二选一**（Expert 2 + Target 2 + Heist 链 2 = 6），四试炼再点 `Stolen Sight` 链或回洗。
- 电动构想的「三升华 `Izaro's Prototype`」时机在导出图下**成立**（Labyrinth 2 → Hazard 小点 → Heist，Expert 2，共 6 点），但其技能数值有漏项：导出 grantskill 页写明 **Pulse 每 2.5 秒**（吃 CDR 缩放）、**引爆的 Hazard 造成 30% less Damage**、图腾持续 10 秒。「~1.54 秒一轮自动连爆」需约 62% CDR 才成立且未扣 30% less，强度预期须下修。
- `Target:` 三节点是否互斥（选一封二）导出连边上无法判定（三者各有通往 Heist 的共享小点邻居），实机确认前不要假设 Workshop→Perfection 是唯一合法链。

## 三、逐 build 结论

| Build（档案） | 结论 | 树相关实锤 |
| :--- | :--- | :--- |
| **Fubgun 渗透者陷阱** | ✅ 树安全（2 处校订后成立） | ① 复核 G8 纠偏：`group 1646`（`x≈6164–6636, y≈-1957`，暗影中内环 `shadow_traps*`）同时包含 **`Specialty Sapper`（+1 冰冻/感电消耗 + 10% 重装）**与 **`Engineering Enigma`（+1 陷阱冷却充能）**，并非远端跨区；战役期 4 连碎冰可行。② 四升华 Perfection 按 §二 Heist 多选理解（6 点可抵达）。③ 其余（Expert Planning、Lv.16 做装、Second Wind 挪位）均已验证并完成首轮蒸馏。 |
| **GuyThatDies 匕首** | ✅ 树安全 | 升华链 `Reaper's Touch→Soul Collector`（4）、`Into the Shadows` variant、`Prospero's Blade` 在导出图均为合法节点且成本如其规划；一试炼赌硬币的取舍维持原「暂不采纳」评级即可。`Brutality I`、商店正则与树无关。 |
| **Jungroan Cluster Trap** | ⚠️ 上限算式待实机 | `Spectral Impale 60%` 在 Workshop 节点文本中**无数值**（导出只写「Impales are Spectral」），60% 出处须实机；中毒抽取爆炸 100% 存储伤 PN L689 实锤（且标 unscalable），感电穿刺 100% 仍只有 LA 口述。好消息：物理穿刺专精簇在暗影区实锤（G4），`Trap Rearm` 5% 小点与 `Devastating Devices` 在区内（G8）。15,069% 在三项覆盖实测前仍不得作预期（维持原闸门）。 |
| **Moxsy 瞬逝毒** | ⚠️ 已正确闸门，树侧补强其警告 | `Lethal Venom` 锁单层与 30% faster 导出实锤，但概率/时长为 50%/16s（导出）而非档案的 20%/20s，**两数均待实机**，引用时须标冲突。珠宝圈选`Fast Rot`导出无数据（G1）；树减时仅 `Building Toxins` 20% 且远端（G5）。「前期直点是 bait」结论被树数据**加强**。跨升华洗点成本仍未知。 |
| **Moxsy 夏乌拉 Deathsplosion** | ⚠️ 节点已改名（2 处） | `Threads of Chaos` 为多选大点、混沌感冰 variant 实锤；`Choice of Power` 在导出已更名 `Lucid Dreaming`（残响 +50% 效果、拾取 +50%），赫拉德节点名为 `Herald of the Dreamer`（grants `Herald of Chayula`），`Chayula's Gift`（20% 物转混沌）实锤。跨职业存档评级不变；引用节点名时须更新。 |
| **Lolcohol 毒涡** | ⚠️ 概念链最脆一环在树侧 | 五来源中天赋项实际仅 `Building Toxins` 20%（远端）+ `Faster Poison` 5% 小点（G5），压到 ≤0.1s 的缺口比原估算更大；`Catla's Gloom`/`Undying Hate` 均非树数据可验。维持「41+ Boss 插件、非开荒」定位，`Blade Vortex`（Tier 11）本身与树无关。 |
| **DarthMicrotransaction 刺客拆解** | ⚠️ 其口述被导出平反 | 视频口述 Dark Fortune 3 点/秒与导出一致，仓库「4K 修正为 1 点/秒」的三处纠偏（本档/Lazy/Pohx）**应回退为冲突待实机**。升华六分支除拓扑外均与导出节点名对齐；`Viper's Bite`/`Cobra Lash` 为技能非天赋，树外核验。 |
| **Lazy Exile Eclipse** | ✅ 核心断言平反（数值微调：32% 非 40%） | ⚠️ **复核纠偏（`skillOverrides`）**：原检索漏扫了 `data.json` 尾部暗影起手覆盖区 `Shadow.overridePairs`。实测 **`Weak Points`（`13829`，`shadow_class_start16`）确实就在暗影 1–15 级起手盘内**，原文为「近 8 秒抽取穿刺 `+16%` 伤害 + 近 8 秒施加伤害型异常 `+16%` 伤害（合计 **`+32%`**，非视频口述 40%）+ `+10%` 伤害型异常持续」——Act 1 锚点与火点伤续杯技巧均成立，但收益按 32% 核算。Dark Fortune 拓扑与 3/s 回复同步以导出为准。 |
| **Pohx 物理匕首** | ⚠️ 结论反转：原案可行 | 动态切换 Elusive/Veil = `Into the Shadows` 多选 variant 切换，概念成立（洗点成本待核）。其 `First Blood → Dark Fortune → Into the Shadows + 弹性位 Prospero` 在导出图下正好 8 点，**仓库勘误将其否决是误判**（勘误误以 Marked 为 DF 前置）。保留待核：`Bloodstalker` 前摇、`Jagged Edge`（技能非树）。 |
| **ZiggyD 双匕首** | ⚠️ 勘误的勘误 | 速刷线 `Reaper→Soul (4) + Elusive (2) + First Blood (2) = 8` 导出合法 ✅。其「慢节奏线超预算」结论建立在错误的 Marked→DF 前置上：导出下 `Reaper 链 (4) + Into/DF 链 (4) = 8`（无 First Blood）是合法慢线。`Rearm I`/`Glorious Carnage` 为宝石（PN），与树无关。 |
| **DevilCat 双线+解包** | ⚠️ 情报多在树外 | `Expert Planning`（+1 次、30% CDR）导出实锤，双线锁渗透者无树冲突。`Nightmare` 在导出**全树 0 命中**（仅 Chayula 的 `Sap of Nightmares` 同名异物）——其「无 Minion 标签自主攻击」无法用树数据证实/证伪，须技能面板核验。硬币词缀、`+5 Max Darkness` 为物品系统，树外；导出仅有基底树 `Maximum Darkness` +2/+3 小点（非 +5）。 |
| **Xbox 电动轮椅构想** | ⚠️ 1 项强度下修，1 项平反 | ① 复核 G8 纠偏：`Specialty Sapper`（+1 冰冻/感电消耗）与 `Engineering Enigma`（+1 陷阱充能）均位于暗影中内环 `group 1646`（原测距误以升华孤岛为原点），点出后可稳吃 4 连碎冰。② Izaro 图腾脉冲 2.5s 基准（含 Expert 支线 38% CDR 约 1.81s）+ 引爆 Hazard 30% less（导出技能页），需下修图腾爆发预期（起手 4 连碎冰务必走手动 `Detonate`）。核心 Xbox 电动纪律已蒸馏回流至主体。 |
| **汇总草案（路径 A–K）** | ⚠️ 继承性错误待回写 | 路径 G/H/J 的 Dark Fortune 拓扑与 8 点预算、路径 B 的 +1 冰冻消耗、路径 C 的 20s 坏死毒、路径 D/E 的 20% 转化率，均须按 §一/§二回写；第四节闸门中「`Dark Fortune`（1 点/秒已按 4K 核实）」应改为 3 点/秒（导出）vs 1 点/秒（4K OCR）冲突待实机。 |

## 四、回写清单（2026-12-10 已逐档写回原文档）

1. **三处 Dark Fortune 纠偏回退**：DarthMicrotransaction、Lazy Exile、Pohx 三档的「1 点/秒、50 上限（Pohx 档）」改为「导出 3 点/秒；上限导出无明文，待实机」；拓扑统一改为 Into→Dark Fortune 链，并恢复 Pohx 弹性位、ZiggyD 慢线的合法性表述。
2. **`Weak Points` 平反纠偏**（Lazy 档 + 路径 G）：`13829` 位于暗影起手 `skillOverrides`（原仅查 `nodes` 漏检），真实数值为 `16% + 16% = 32%` 增伤 + `10%` 异常持续（非口述 40%），起手锚点恢复有效并同步写入主体天赋树指南。
3. **冰冻消耗与陷阱充能平反**：`Specialty Sapper`（`55114`）与 `Engineering Enigma`（`53287`）均在暗影中内环 `group 1646`，非远端跨区，已同步更新 Fubgun 与电动构想。
4. **Lethal Venom 数字标冲突**：50%/16s（导出）vs 20%/20s（社区口述），PN 沉默，实机前任何算式须双轨。
5. **节点改名**：`Choice of Power → Lucid Dreaming`、`Herald of Chayula` 节点 → `Herald of the Dreamer`（Moxsy 夏乌拉档）；`Maligaro's Perfection`/`Izaro's Prototype` 注明为 `The Grand Heist` 多选 variant 及 6 点抵达成本（Fubgun/电动构想）。

*Review 日期：2026-12-10；同日已按本清单逐档写回原文档（Lazy/Pohx/ZiggyD/Darth/Moxsy 双档/Lolcohol/Fubgun/Jungroan/DevilCat/GuyThatDies/Xbox 电动构想/路径汇总），各档以导出校订注 + §4 表格行更新为准。正式版升级时须以新导出复跑 §二 BFS 与全局检索。*
