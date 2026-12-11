# [追踪] DarthMicrotransaction — 刺客全升华拆解与毒蛇打击（Lethal Venom）首发方案

## 1. 追踪元信息

| 字段 | 内容 |
| :--- | :--- |
| **原作者 / 平台** | DarthMicrotransaction TV（YouTube / Twitch） |
| **原帖链接** | 视频（12-09 升华与构筑解析）：http://www.youtube.com/watch?v=JoxNbl3RWHk<br>直播频道：https://www.twitch.tv/darthmicrotransaction |
| **原帖最后更新** | `2026-12-09`（预告后续视频拆解渗透者 Infiltrator，并在开服实测 `Lethal Venom` + `Viper Strike`） |
| **本地同步日期** | `2026-12-10` |
| **当前状态** | `Watching`（升华机制全解与首发实测承诺；关键新技能 `Viper's Bite` / `Cobra Lash` / `Bloodstalker` 数值待 1.0 JSON 揭晓） |
| **关联主体文档** | `02-analysis/poe2_1.0.0_assassin_analysis_zh.md`<br>`04-reference/poe2-shadow-1.0-assassin-tree-analysis.md`<br>`03-builds/poe2_1.0.0_assassin_leveling_wheelchair_zh.md`<br>`06-day1/README.md` |

---

## 2. 原版构筑快照（原汁原味保留）

### 2.1 首发定位：明知渗透者更强，仍锁定刺客 `Viper Strike + Lethal Venom`
DarthMicrotransaction 在 12 月 9 日发布的 20 分 36 秒视频《**Path of Exile 2 dropped New Shadow Assassin.. Why I'm 100% Playing this**》中，完整拆解了 1.0 刺客（Assassin）全部 6 条升华分支并明确开荒规划：
* **强弱客观判断**：作者直言从纸面强度与版本主流程度看，**渗透者（Infiltrator，尤其是陷阱流）** 整体更稳、更强（预告下期视频专门拆解渗透者）。
* **个人首发锁定**：作者仍决定 100% 首发**刺客**，主玩 **`Viper Strike`（毒蛇打击）+ `Lethal Venom`（减中毒持续时间堆坏死毒）**，亲自在开荒期验证 GGG 为刺客设计的「潜行进出暗杀 + 短毒滚动转化 20s 坏死毒」原生玩法。

### 2.2 六条升华分支逐条拆解要点
1. **收割与连杀分支（`Reaper's Touch` → `Soul Collector`）**：
   * **`Reaper's Touch`（2 点）**：强调「对传奇敌人造成 `15% more` 伤害」是**独立无条件乘区**（不依赖收割层数）；击杀稀有/传奇按强度（普通 1 / 魔法 2 / 稀有 5 / 传奇 20）获得层数，击中普通/魔法怪消耗 1 层触发**无限终结阈值**（命中即处决）。
   * **`Soul Collector / Killstreak`（4 点）**：拆解 `25`（`15% more` 闪避/ES）至 `1000`（对传奇 `10%` 血量直接处决）全部 9 档里程碑，指出关键宽容规则——**脱战 8 秒断档仅回退至已达成的最高里程碑而非清零**（因此 1000 层一旦解锁，本张地图内的 Boss 斩杀永久生效）；同时指出 `150` 层的 `Haunted（闹鬼）` 具体机制在补丁中尚未公布。
2. **剧毒分支（`Lethal Venom`，2 点）与毒系核心争议**：
   * **机制拆解**：提供 `30%` 中毒伤害加快，限制目标同时只能承受 `1` 层非坏死性中毒，普通毒过期时有概率重新施加为持续时间不可缩放的坏死性中毒（可无限叠加、不可扩散、毒气云限单层）。⚠️ **数值冲突（导出复核）**：官方导出 `Lethal Venom` 原文为 **50% 概率、时长不可缩放 16 秒**，与口述 20%/20 秒不一致（PN 对该节点沉默），引用须双轨待实机。作者计划用 `Swift Affliction` 与天赋「减少中毒持续时间」加速普通毒过期并滚动叠加 20s 坏死毒。
   * **作者提出的两大疑点**：
     * **是否二次吃加成（Double-dipping）**：普通毒过期转化为坏死毒时，是否会再吃一次中毒幅度加成（作者结合近期 `Plague Bearer` 改版口径推测**不会二次吃加成**）；
     * **双持 `Viper Strike` 的冲突与未公布新技能出口**：`Viper Strike` 自身一次攻击施加 `2` 层中毒，在 `Lethal Venom` 锁死 `1` 层普通毒下会浪费 `1` 个常规毒位；作者因此重点关注未公布新技能 **`Viper's Bite`**（推测为消耗/转化坏死毒的专用技能）与 **`Cobra Lash`**（连锁投射物飞盘清图）。
3. **鲜血追猎分支（`First Blood` → `Bloodstalker`，2 点）**：
   * 作者认为最贴合刺客幻想的技能：锁定 `1` 名敌人为猎物（持续 `8` 秒，潜行移速 `+10%`），同时对 `10` 米内其余敌人施加 `Deathtouched` 降低其侦测范围、进入潜行并生成 Shade；击杀猎物回复 `15%` 最大生命并触发一把**浸血匕首（Blood-soaked Dagger）在周围死亡之触敌人间连锁弹射**，且无可用次数且非潜行状态下击杀任意敌人直接重置冷却（浸血匕首具体倍率待解包确认）。
4. **灵魂契约分支（`Prospero's Blade`，2 点）**：
   * 称为目前纯盲盒分支（独特首领掉落最多可装备 `2` 枚 `Prospero's Coins`，词条完全未知）。
5. **潜行/偏斜分支（`Into The Shadows`：`Veil of Night` / `Elusive Shade`，2 点）**：
   * 自动进入潜行 + 生成 Shade + 二选一「潜行时偏斜所有击中」或「偏斜的击中不打破潜行」，定位为功能与生存过渡。
6. **印记与黑暗分支（`Marked for Death` → `Dark Fortune`，4 点）**：
   * `Assassin's Mark` 使目标更易被定身/瘫痪，激活后施加 `10` 层 `+42%` 幅度暴击弱点（约 `+14.2%` 总暴击率）；`Dark Fortune` 提供自然黑暗回复与黑暗残响额外赋予 `5` 层 `Shadowcloak`（每层减免 `1` 点减免前物理击中伤）。

---

## 3. 追踪更新日志（Changelog）

* **`2026-12-09`**：发布 20 分 36 秒视频《Path of Exile 2 dropped New Shadow Assassin.. Why I'm 100% Playing this》，逐条解析刺客 6 条升华分支，对比刺客与渗透者开荒定位，并锁定以「刺客 `Viper Strike` + `Lethal Venom` 减中毒持续时间」作为个人 1.0 首发实测构筑。

---

## 4. 差异对照与待蒸馏清单（Distillation Queue）

| 机制 / 技巧 | 原作者方案 | 与我方主体方案差异 | 评估与决策 | 状态 |
| :--- | :--- | :--- | :--- | :--- |
| **`Dark Fortune` 自然黑暗回复数值口径** | 视频口述 `Dark Fortune` 每秒回复 `3` 点 Darkness | **1.0 官方导出节点原文即「Regenerate 3 Darkness per second」**，与作者口述一致；此前据 4K 图「修正为 1 点/秒」与导出冲突，已回退（见 [天赋树 Review](poe2_1.0.0_tree_review_zh.md)） | **作者口述成立（3 点/秒），待正式版实机复核**：窗口估算双轨（3 上限 / 1 下限）；同步回退 `assassin_analysis_zh.md` 第 4.1 节旧口径 | `[x]` 已核验防踩坑<br>（导出复核） |
| **双持 `Viper Strike` 与 `Lethal Venom` 单毒冲突及新技能出口** | 指出 `Viper Strike` 双持双毒会受限于 `Lethal Venom` 单普通毒上限，关注未公开新技能 `Viper's Bite` 与 `Cobra Lash` | 我方 `06-day1/README.md` 五节已预设「22 级点 `Lethal Venom` 立刻实测叠毒手感，偏慢则改点 `Reaper's Touch`」的止损机制 | **高度一致**：待 1.0 JSON 落地后优先核查 `Viper's Bite`、`Cobra Lash` 与 `Bloodstalker` 浸血匕首具体倍率 | `[ ]` 待 JSON 核验新技能 |
| **渗透者陷阱综合强度优于刺客毒流** | 坦言渗透者陷阱在纸面强度与稳定性上更胜一筹，选择刺客主要基于职业机制体验 | 我方 `06-day1/README.md` 将 **④ 渗透者 × 陷阱** 列为 Xbox 开荒综合首选，**① 刺客 × 毒匕首** 列为单键备选 | **战略印证**：维持现有 Lv.1–21 双修试玩、Lv.22 试炼拍板的稳健路线不变 | `[x]` 已印证<br>（12-10） |
