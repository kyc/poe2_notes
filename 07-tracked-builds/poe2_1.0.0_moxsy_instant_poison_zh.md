# [追踪] Moxsy — 0.01s 瞬逝毒黑科技与暗影/毒系四大升华横向评测

## 1. 追踪元信息

| 字段 | 内容 |
| :--- | :--- |
| **原作者 / 平台** | Moxsy（YouTube） |
| **原帖链接** | 视频（12-09 深度解析）：http://www.youtube.com/watch?v=ERlVCNQegeY<br>机制灵感来源（Reddit `@MalakaTV`）：https://www.reddit.com/r/pathofexile2builds/comments/1ydohjb/necr%C3%B3tic_poison_secret_tech/ |
| **原帖最后更新** | `2026-12-09`（预告 1.0 JSON 落地后发布完整毒系开荒/终局规划） |
| **本地同步日期** | `2026-12-09` |
| **当前状态** | `Watching`（核心结论已对照进分析库；终局珠宝孔位与 `Prospero's Coins` 待 1.0 JSON 与开服实测） |
| **关联主体文档** | `02-analysis/poe2_1.0.0_assassin_analysis_zh.md`（第 9.4 节）<br>`03-builds/poe2_1.0.0_assassin_leveling_wheelchair_zh.md`<br>`03-builds/poe2_1.0.0_infiltrator_poison_leveling_zh.md`<br>`TODO_1.0_POST_JSON.md` |

---

## 2. 原版构筑快照（原汁原味保留）

### 2.1 核心黑科技：0.01s「瞬逝毒（Instant Poison）」与 `Lethal Venom` 反转机制
Moxsy 在 12 月 9 日发布的 38 分钟长视频《INSTANT POISON TECH (.01s!) + Best Shadow/ Dagger Ascendancy Breakdown!》中，完整拆解了 1.0 毒系核心升华 **`Lethal Venom`** 的正反两面：

1. **为什么前期直点 `Lethal Venom` 是陷阱（Bait）**：
   * `Lethal Venom` 使中毒造成伤害加快 `30%`（等价 `30% more` 伤害并缩短持续），但附带硬性限制：**无法对已带有非坏死性中毒的目标再次施加非坏死性中毒**（单体普通毒上限锁定为 1 层；双持 `Viper Strike` 因两把武器同时命中，理论上可一次打出 2 层，但之后直到过期前均无法再叠新毒）。
   * 过期转化为不可缩放坏死性中毒（Necrotic Poison）的概率与时长口径待校订：⚠️ **官方导出 `Lethal Venom` 原文为 50% 概率、不可缩放 16 秒**，与口述「正式补丁由 50% 下调至 20%、时长 20 秒」不一致，且 PN 全文对该节点无明文——以导出为准待实机双轨（见 [天赋树 Review](poe2_1.0.0_tree_review_zh.md)）。如果普通毒持续时间很长，前期不仅叠毒被锁死，而且每几秒才能抽一次 20% 转化，开荒手感会非常差。
2. **终局高造价反转思路（把普通毒压到 `0.01s–0.18s`）**：
   * **关键原理**：非坏死毒到期转化为坏死毒时，按原中毒的**每秒伤害（DPS）完整持续 20 秒**（不会将总伤摊薄到 20 秒），且坏死毒不占普通毒上限。因此只要把普通毒持续压到近乎瞬间过期（`0.01s–0.18s`），每次高频攻击上毒都会立刻过期并重新上毒，高频触发 `20%` 转化判定，在 20 秒内叠出海量坏死毒层数。
   * **核心组件 1 — 永恒珠宝 `Undying Hate`（征服 `Amanamu`）**：可将辐射范围内的显著天赋转化为可叠加的 **`Fast Rot（速朽）`**——每 `10` 点贡品（Tribute）提供 **`2% 伤害型异常状态幅度提高`** 与 **`1% 减少伤害型异常状态持续时间`**。Moxsy 实机演示圈出 3 个 `Fast Rot` 配 `200+` 贡品后，中毒幅度拉高至 `160%+`，单靠一颗未极限优化的珠宝就把普通毒持续从 1 秒以上压到了 **`0.31s`**（额外还能洗出投射物分叉额外投射物、得球额外得球等词条）。
   * **核心组件 2 — 血脉辅助 `Cadi's Ire`**：使被辅助技能的中毒每 `1` 点怒气造成伤害加快 **`2%`**（默认 30 怒气即加快 `60%`），配合 `Fast Rot` 可进一步将普通毒压至 **`~0.18s`**（堆满全树减持续后最低可达 **`0.01s–0.06s`**）。

### 2.2 暗影与毒系四大升华横向对比

| 升华职业 | Moxsy 核心评价 | 关键节点拆解 | 适用流派 |
| :--- | :--- | :--- | :--- |
| **刺客（Assassin）** | **终局毒伤上限全游最高，但前期偏弱且高度依赖未知机制** | • **`Lethal Venom`**：0.01s 瞬逝毒核心乘区；<br>• **`Prospero's Blade`**：击杀独特 Boss 掉落并装备最多 2 枚 `Prospero's Coins`（词缀池未知，若能提供传染/额外坏死转化率将决定刺客首发价值）；<br>• **`Reaper's Touch`**：对独特 +15% more + 斩杀普通/魔法怪（前期装备差时体感极强，注意纯 DoT 不会自动触发斩杀，需击中判定）；<br>• **`Killstreak`**：需 2 个大点且对巅峰 Boss 无效，纯后期速刷图节点；<br>• **`Elusive Shade`**：受击自动进潜行（8s CD）+ **进潜行后 2 秒内不可被侦测** + 潜行偏斜所有击中不破潜；<br>• **`Dark Fortune`**：黑暗残响提供 `Shadowcloak`（每层减免 1 点减免前物理击中伤），搭配 `Blade of Night` 产残响是不错的物理减伤补充。 | 终局高造价瞬逝毒；高单发爆发 `Viper Strike` |
| **渗透者（Infiltrator）** | **综合强度最均衡，最适合作为毒匕首开荒跳板** | • **`Maligaro's Workshop`（神级节点）**：使穿刺变为**幽魂穿刺且造成 60% 存储伤的 1.5m 混沌范围伤害**（可直接用通用 `% 混沌伤害` 同时放大穿刺与中毒，无需双修物理+毒）；同时抽取穿刺叠加 **`Neurotoxin`（神经毒素）**，叠满 100% **定身目标 5 秒**（等同毒系自带稳定冰冻控制）；<br>• **`Perfect Crime`**：提供 `Scapegoat`（3s CD 受击生成分身）+ **20% 击中伤害由最近的分身代为承受**（常驻 20% 减伤 + 自动补分身）；<br>• **`Stolen Sight`**：致盲效果词缀同步放大更多闪避与暴击率；<br>• **`Expert Planning`**：非瞬发技能 +1 充能与 30% CDR；<br>• **`Maligaro's Perfection`**：额外抽取 +1 穿刺，并赋予引导技 `Maligaro's Extraction`（6m 范围一次抽空最多 50 层穿刺并射出碎片）。 | 毒匕首稳健开荒（后期可洗回刺客）；穿刺陷阱流 |
| **夏乌拉侍僧（Acolyte of Chayula）** | **最安逸的「高频击中」毒系开荒选择** | • **`Herald of Chayula`**：非捷光环攻击击中附加 **凋零（Decay）**，击杀或主动引爆消耗全部层数造成基于层数的混沌爆炸（极契合 50 层 **`Blade Vortex`（飞刃风暴）** 或新技能 **`Cobra Lash`（灵蛇之击）** 等高频攻击，不适合慢速单hit `Viper Strike`）；<br>• **`Threads of Chaos`**：使混沌击中可累积**冰冻**，从而用混沌爆炸连锁触发 **`Herald of Ice`（寒冰之捷）** 清屏；<br>• **`Chayula's Gift`**：+10% 最大混沌抗、混沌抗翻倍、20% 物理伤转混沌承伤（走 CI 等同 20% 物理免疫）。 | `Blade Vortex` / `Cobra Lash` 高频叠毒清屏流 |
| **追猎者（Pathfinder）** | **常规非坏死毒多叠层路线** | • **`Overwhelming Toxicity`**：最大中毒层数翻倍（常规可达 ~14 层）但降低持续时间；若走坏死毒体系则价值大降，适合完全不碰坏死毒的传统叠毒流；<br>• **`Sustainable Practices`**：加强至 60% 闪避值提供元素伤害减免。 | 传统非坏死毒上限流 |

### 2.3 Moxsy 个人开服规划与预载关注清单
* **首发路线选择**：倾向于**开荒先选渗透者（Infiltrator）**，一二试炼拿下 `Maligaro's Workshop`（混沌幽魂穿刺范围清图 + 5 秒神经毒素定身保命），等异界攒够通货买齐 `Undying Hate (Amanamu)` + `Cadi's Ire` 后，再**洗升华转为刺客（Assassin `Lethal Venom`）** 玩终局 0.01s 瞬逝毒（备选方案为夏乌拉侍僧起手玩 `Blade Vortex / Cobra Lash`）。
* **预载解包必看项**：
  1. `Prospero's Coins` 的具体词缀池（决定刺客是否值得直接首发）；
  2. 新技能 **`Cobra Lash`**（连锁投射物飞盘，高频叠毒）与 **`Viper's Bite`** 的面板数值；
  3. 1.0 重做后的 63 个后置珠宝孔位置，验证 `Undying Hate` 是否仍能同时圈中多个 `Fast Rot` 并堆高 Tribute。

---

## 3. 追踪更新日志（Changelog）

* **`2026-12-09`**：发布 38 分钟完整深度解析视频《INSTANT POISON TECH (.01s!) + Best Shadow/ Dagger Ascendancy Breakdown!》，首次公开演示 `Undying Hate (Amanamu)` 3×`Fast Rot`（0.31s 毒持续）+ `Cadi's Ire` 压至 0.01s–0.18s 的实机机制，并明确「渗透者 `Maligaro's Workshop` 开荒过渡 → 终局洗回刺客 `Lethal Venom`」的双阶段路线。

---

## 4. 差异对照与待蒸馏清单（Distillation Queue）

| 机制 / 技巧 | 原作者方案 | 与我方主体方案差异 | 评估与决策 | 状态 |
| :--- | :--- | :--- | :--- | :--- |
| **0.01s 瞬逝毒终局反转体系** | `Undying Hate (Amanamu)` 堆多个 `Fast Rot` + `Cadi's Ire` 怒气加速，配合 `Lethal Venom` 叠坏死毒（口述 20s/20%） | 我方已将核心原理写入 `02-analysis/poe2_1.0.0_assassin_analysis_zh.md` 第 9.4 节与 `TODO_1.0_POST_JSON.md`；**导出复核补充**：`Lethal Venom` 为 50%/不可缩放 16 秒（与口述冲突）；基底树减毒时长仅远端 `Building Toxins`（-20%）与 `Faster Poison` 5% 小点，树本身几乎无压缩能力；`Fast Rot`/`Undying Hate` 不在导出数据内、63~68 珠宝孔中待实机圈点 | **已落地分析，闸门维持**：待开服正式版核坏死毒数值与珠宝圈选范围后再建独立终局 PoB2 盘；「前期直点是 bait」结论被树数据加强 | `[x]` 已蒸馏<br>（12-09，导出复核补记） |
| **前期直点 `Lethal Venom` 锁毒警告** | 警告常规开荒直点 `Lethal Venom` 会锁死普通毒叠层（双持 `Viper Strike` 最多同时上 2 层） | 我方已同步写入 `03-builds/poe2_1.0.0_assassin_leveling_wheelchair_zh.md`、速查卡避坑 #9 及 `06-day1/README.md` 五节 | **已落地**：配备了 `Reaper's Touch` 与渗透者备选止损方案 | `[x]` 已蒸馏<br>（12-09） |
| **渗透者开荒跳板 → 终局洗刺客** | 渗透者 `Maligaro's Workshop`（混沌幽魂穿刺 + 5s 神经毒素定身）+ `Perfect Crime`（20% 分摊）过渡，后期洗刺客 | 我方已有独立的 `03-builds/poe2_1.0.0_infiltrator_poison_leveling_zh.md`（② 渗透者毒匕首） | **高度吻合**：等 1.0 预载确认**跨升华洗点成本**后，补充至 `06-day1` 与四象限决策表 | `[ ]` 待核查跨升华成本 |
| **夏乌拉侍僧 `Blade Vortex / Cobra Lash` 混沌冰捷流** | `Herald of Chayula` 凋零爆炸 + `Threads of Chaos` 混沌感冰触发 `Herald of Ice` | 我方当前聚焦刺客/渗透者双升华，尚未单开夏乌拉侍僧毒匕首分支 | **备选参考**：若 1.0 预载显示 `Cobra Lash` 数值极强且跨升华成本过高，可作为毒匕首第三分支补充 | `[ ]` 观察预载数值 |
