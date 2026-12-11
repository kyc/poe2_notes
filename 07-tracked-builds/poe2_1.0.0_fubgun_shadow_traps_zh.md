# [追踪] Fubgun — 1.0 暗影渗透者陷阱开荒与终局转匕首规划

## 1. 追踪元信息

| 字段 | 内容 |
| :--- | :--- |
| **原作者 / 平台** | Fubgun（YouTube / Twitch / Mobalytics） |
| **原帖链接** | 视频（12-09 1.0 完整开荒规划）：http://www.youtube.com/watch?v=B0ZDPKvdfjo<br>Mobalytics 开荒攻略（持续更新）：https://mobalytics.gg/poe-2/builds/shadow-league-starter-leveling-guide |
| **原帖最后更新** | `2026-12-09`（预告预载解包后同步更新 Mobalytics，开服首日/次日发终局转匕首盘） |
| **本地同步日期** | `2026-12-09` |
| **当前状态** | `Ready to Distill`（升华路线已转正为渗透者，含 Lv.16 武器做装节点、52 级 `Cluster Trap + Living Lightning` 自动抽穿刺等高价值条目） |
| **关联主体文档** | `03-builds/poe2_1.0.0_infiltrator_trap_leveling_zh.md`<br>`03-builds/poe2_1.0.0_infiltrator_trap_cheatsheet_zh.md`<br>`03-builds/poe2_1.0.0_assassin_trap_leveling_zh.md`<br>`06-day1/README.md` |

---

## 2. 原版构筑快照（原汁原味保留）

### 2.1 总体路线与升华排序（正式拍板走渗透者 Infiltrator）
Fubgun 在 12 月 9 日发布的《Shadow is Broken, My League Start Plans for 1.0 - Path of Exile 2》中，明确了 **「战役与前期异界（含神性仲裁者）全走渗透者陷阱 → 后期装备成型再洗升华转刺客匕首（`Eclipse`）」** 的双阶段竞速策略：
* **为什么开荒死磕陷阱而非匕首**：匕首开荒需要**两把纯物理高白字武器**，首日冲进度极难同步更新；陷阱只需**一把武器**且**物理/全元素点伤通吃**，伤害堪比狙击（Snipe）且容错极高。
* **渗透者升华点法（1.0 正式版排序）**：
  1. **一试炼（2 点）**：**`Expert Planning（周密计划）`** — 非瞬发技能 `+1` 冷却充能 + `30%` 冷却恢复速度（同时作用于所有陷阱与 `Shroud`，前期手感与跑图速度质变）。
  2. **二试炼（4 点）**：**`Dart Trap（飞镖陷阱）`** — 5 次充能 × `120%` = `600%` 攻击伤害，**必中中毒 + 瘫痪（Maim）**，且可连 `Living Lightning` 等功能辅助实现自动感电、破甲与高频抽取穿刺。
  3. **三试炼（6 点）**：**`Maligaro's Workshop（马雷葛罗工坊）`** — 穿刺转为**幽魂穿刺（`Spectral Impale`，60% 存储伤混沌范围爆）** + **`Neurotoxin（神经毒素）` 5 秒定身**，补充清图 AoE 与硬控。
  4. **四试炼（8 点，二选一）**：
     * **穿刺核爆向**：**`Maligaro's Perfection`**（不点其主动引导技，纯粹为了配备的饰品槽位词缀 **`Extract an additional Impale on hit`（击中额外抽取 1 层穿刺）**，让 52 级 `Cluster Trap` 的穿刺抽取速度直接翻倍）。⚠️ **导出校订**：`Maligaro's Perfection` 不是独立大点，而是 **`The Grand Heist` 的多选 variant**（另两 variant 为 `Izaro's Prototype` 图腾技、`Cadigan's Masterwork`）；经 Workshop 链累计 4 点抵达，与 `Expert Planning` 并取时在**三试炼（6 点）**即可选 Perfection，不必等四试炼（见 [天赋树 Review](poe2_1.0.0_tree_review_zh.md)）；
     * **通用攻防向**：**`Stolen Sight`**（利用致盲效果放大更多闪避值与暴击率）。
  * *注：`Leave No Trace` 因伤害已严重溢出无需点出。*

### 2.2 分阶段技能循环与辅助切石顺序

#### 阶段 1：Lv.1–5（海滩过渡与双武器套起手）
* **配置**：副手武器套带双匕首（用于 `Shroud` + `Ethereal Knives` 潜行多 35% 投射物挂 13 层穿刺），主手武器套带陷阱（用于 `Freezing Trap` 一次抽取最多 16 层穿刺并生成冰晶清怪）。
* **宝石拿取**：海滩免费领 `Shroud`；回城首颗技能石选 **`Freezing Trap`** + 首颗辅助石 **`Ice Bite`**；Clearfell 拿 **`Ethereal Knives`**；Brambleghast 拿 **`Frost Bomb`**；武器基底自带 **`Shrapnel Trap`**。
* **循环**：`Shroud` 冲刺进潜行 → `Ethereal Knives` 铺穿刺 → `Freezing Trap` 抽穿刺清屏（击杀白怪立即重置陷阱与 `Shroud` 冷却）；打锈王（Rust King）没充能时直接用匕首普攻补刀。

#### 阶段 2：Lv.6–30（Act 1–2 冰冻震荡三连碎冰）
* **6 级质变**：拿到 **`Concussive Trap（震荡陷阱）`**（`209%` 基础伤 + 对冰冻目标触发 `1,300%` 冰爆并消耗 1 层冰冻）。1.0 默认可连续消耗 **3 次**冰冻（约 `4,800%` 效能）。⚠️ **导出校订**：暗影起手区**不存在** `+1 冰冻消耗` 节点（全树仅远端 `Specialty Sapper`「Hazard 冻结可多消耗 1 次」与决斗者侧 `Rhythm of Ice` 概率型，见天赋树 Review）——4 发碎冰须跨区投资 `Specialty Sapper`，Lv.6–30 阶段按默认 3 次设计，4 次（超 `6,000%–6,600%`）仅为远期可选。
* **辅助切石优先级**：
  1. `Freezing Trap` — **`Ice Bite`**
  2. `Concussive Trap` — **`Concentrated Effect`**
  3. `Concussive Trap` — **`Elemental Armaments`**
  4. `Concussive Trap` — 第 2 颗 **`Elemental Armaments`**（偏 Boss） **或** `Freezing Trap` — **`Magnified Effect`**（偏清图，1.0 洗宝石金币极低可随时切换）
* **精魂光环**：开启 **`Herald of Ice（寒冰之捷）`**（陷阱算角色自身攻击可触发捷光环；若实测异常则转点天赋陷阱充能节点）。
* **Act 2 关键升级**：
  * 给 **`Shroud`** 连 **`Second Wind（第二口气）`**，配合一试炼 `Expert Planning` 实现 **3 层充能**（`1 + 1 + 1`），杀 3 只白怪即回满 3 段位移；
  * 启用 **`Freezing Mark（冰冻印记）`**（加速冻结 + 冻结时获得 **`30% 额外冰霜伤害`**）；
  * 首个 **4 孔**优先给 **`Concussive Trap`**（原口播提及补 `Deliberation（从容不迫）` 或 1.0 新辅助——*注：`从容不迫` 为 3 阶辅助，需 **Lv.52** 才解锁，Act 2–4 过渡期请先插 1–2 阶增伤/冰穿辅助，Lv.52 后再正式换上*）；
  * **`Frost Bomb`** 随等级同步升级，确保其暴露等级上限始终高于当前地图等级。

#### 阶段 3：Lv.31–51（Act 3 感电 + 潜行 `Detonate` 核爆）
* **`Electrocuted Trap（Electrocution Trap，电刑陷阱）`**：连 `Innervate` + `Overload`，提供 **`25% 额外闪电伤害`**（让高单发 `Concussive Trap` 顺带打出**感电 +20% 易伤**）与电刑控场。
* **二试炼 `Dart Trap`** 进场挂必中中毒与瘫痪。
* **31 级 `Detonate（引爆）` Boss 秒杀轴**（伤害溢出时的可选爆发键）：跑图攒 `Shroud` 黑暗值（每按 1 次 `Shroud` 给 10 点 Darkness，攒至 30 点 = `+60% more` 伏击增伤）→ 冻住 Boss → `Shroud` → 连丢 4 发 `Concussive Trap` → 潜行按 **`Detonate`** 触发全员伏击（`10,000%+` 效能，叠满 `Frost Bomb` 暴露 + `Elemental Weakness` 负抗与 `Freezing Mark` 30% 额外冰伤可秒杀任何战役 Boss）。

#### 阶段 4：Lv.52+（Act 5–6 → 早期异界转型 `Cluster Trap` + `Void Trap`）
* **单体切换为 `Cluster Trap（集束陷阱）`**（单发超 `10,000%+` 效能，与 Jungroan 路线完全汇合）：
  * **全重叠**：主炸弹 + 15 颗小炸弹，堆暗影区 AoE 扩大单颗半径而不扩大散布实现全重叠；
  * **感电穿刺**：丢 1 发 `Electrocution Trap` 使穿刺带电；
  * **全自动高速抽穿刺三件套**：
    1. **`Dart Trap`**（二试炼技能，每次命中自动抽穿刺）；
    2. **`Living Lightning`（活体闪电辅助/召唤物）**：只要造成闪电伤害即召唤持续攻击的闪电随从，每次攻击自动抽取穿刺；
    3. 必要时补丢 `Freezing Trap` 或召唤弓手辅助抽取。
* **清图切换为 `Void Trap（Null Trap，虚无陷阱）`**：3.2m 超大范围（`471% + 145% ≈ 600%` 效能）+ 1.8m 二次爆炸 + 产出 Darkness 增伤；诅咒位灵活选 `Vulnerability`、`Despair`（三试炼 `Maligaro's Workshop` 转混沌幽魂穿刺后收益高）或 `Frost Bomb`。

### 2.3 战役武器做装与换代时间表（重点）
* **Lv.1 初始陷阱**：不花任何通货。
* **Lv.4–5 陷阱**：在 **Red Vale（红谷）** 必掉武器节点获取首把过渡陷阱 → 用蜕变石（Transmutation）+ 增幅石（Augmentation）洗出点伤前缀，用到 Lv.10–11。
* **Lv.10–11 陷阱**：同样蜕变 + 增幅过渡（若手头有 2 颗点金石可点 1 颗，但**强烈建议把点金石留给 16 级**）。
* **Lv.16 陷阱（Act 2 全力投入节点）**：拿到 16 级基底后直接 **点金石（Alchemy）+ 2 颗崇高石（Exalt）** 做满 6 词缀 → 打 **2 个工匠孔（Artificer's Orb）** → 镶嵌 **2 颗符文**（优先 **`Storm Runes`** 拉满最高点伤，或 **`Cold Runes`** 强化冻结效率）。
* **后续节点**：Lv.27–33 换底，之后捡到高白字稀有直接替换。

---

## 3. 追踪更新日志（Changelog）

* **`2026-12-09`**：发布 22 分钟完整 1.0 开荒视频《Shadow is Broken, My League Start Plans for 1.0 - Path of Exile 2》，正式确认**开荒走渗透者（Infiltrator）**而非刺客，公开 `Expert Planning -> Dart Trap -> Maligaro's Workshop -> Maligaro's Perfection` 升华链、Act 2 `Lv.16` 点金双崇高双符文做装节奏，以及 Lv.52 `Cluster Trap + Living Lightning` 自动抽穿刺体系。
* **`2026-12-08`**：初版预热视频框架，此前已按 1.0 补丁说明改编为 `03-builds/poe2_1.0.0_assassin_trap_leveling_zh.md` 与 `03-builds/poe2_1.0.0_infiltrator_trap_leveling_zh.md`。

---

## 4. 差异对照与待蒸馏清单（Distillation Queue）

| 机制 / 技巧 | 原作者方案 | 与我方主体方案差异 | 评估与决策 | 状态 |
| :--- | :--- | :--- | :--- | :--- |
| **开荒升华选渗透者（Infiltrator）** | 一试炼 `Expert Planning` → 二试炼 `Dart Trap` → 三试炼 `Maligaro's Workshop` → 经 Workshop 链在三试炼尾选 `The Grand Heist` variant `Maligaro's Perfection`（导出校订：非独立四升华大点） | 我方 `06-day1/README.md` 与 `infiltrator_trap_leveling_zh.md` **已采用完全一致的渗透者方案**，而旧版 `assassin_trap_leveling_zh.md` 仍保留着刺客版本 | **高度印证**：确认我方 ④ 渗透者陷阱方向完全正确；可考虑将 `assassin_trap` 标记为「零洗点刺客变体」，主推渗透者版 | `[x]` 主体已对齐 |
| **Act 2 `Lv.16` 武器全力做装节点** | Lv.5 Red Vale 过渡 → **Lv.16 基底点金 + 2× 崇高 + 2× 工匠孔 + 2× 闪电/冰霜符文** | 已蒸馏入 `infiltrator_trap_leveling_zh.md`、速查卡、`assassin_trap` 与 `06-day1/README.md` | **已落地**：单把 6 词双孔武器横推 Act 2–3 | `[x]` 已蒸馏<br>（12-10） |
| **`Shroud` 连 `Second Wind` 凑 3 充能** | Act 2 给 `Shroud` 连 `Second Wind`，配 `Expert Planning` 达到 3 层瞬发位移且击杀重置 | 已作为副手带匕首赶路时的可选优化写入 `infiltrator_trap_leveling_zh.md` Act 2 重点（Xbox 纯电动路线可跳过） | **已落地**：兼容手柄纯电动与带匕首赶路两类玩家 | `[x]` 已蒸馏<br>（12-10） |
| **Lv.52 `Cluster Trap` + `Living Lightning` 自动抽穿刺** | 52 级转 `Cluster Trap`，用 `Dart Trap` + **`Living Lightning`**（闪电伤召唤物高频攻击）全自动抽干 18 层穿刺，清图用 `Null Trap` | 已作为「52+ 物理核爆进阶可选分支（待开服实测穿刺引爆口径）」写入 `infiltrator_trap_leveling_zh.md` 第十一节 | **已落地（标待实测）**：保留为 52+ 进阶分叉，待 Jungroan 完整攻略与实测补细节 | `[x]` 已蒸馏<br>（12-10，进阶可选） |
| **战役陷阱武器切换策略（前期双武器套 vs 全程单陷阱）** | 仅 Lv.1–5 用「副手双匕首 `Shroud + EK` → 主手 `Freezing Trap`」，Lv.6 起全程只用陷阱（仅 31 级可选 `Detonate` 切匕首） | 我方 `06-day1/README.md` 已经优化为 **Lv.1–21 升华前全程武器套 I 零切套**（手柄更友好） | **保持我方 Xbox 优化**：不引入前期切武器操作 | `[-]` 已针对手柄优化 |
