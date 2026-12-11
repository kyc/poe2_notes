# [追踪] GuyThatDies — [1.0] The ULTIMATE Shadow Leveling Build

## 1. 追踪元信息

| 字段 | 内容 |
| :--- | :--- |
| **原作者 / 平台** | GuyThatDies（Mobalytics） |
| **原帖链接** | https://mobalytics.gg/poe-2/builds/shadow-daggers-league-starter |
| **原帖最后更新** | `2026-12-09` |
| **本地同步日期** | `2026-12-09` |
| **当前状态** | `Ready to Distill`（含 2 项高价值待评估条目） |
| **关联主体文档** | `03-builds/poe2_1.0.0_assassin_leveling_wheelchair_zh.md`<br>`03-builds/poe2_1.0.0_assassin_leveling_cheatsheet_zh.md`<br>`06-day1/README.md` |

---

## 2. 原版构筑快照（原汁原味保留）

### 2.1 核心定位与路线选择理由
* **核心定位**：刺客（Assassin）匕首潜行速度开荒（Speed Leveling），前 5 级用双持 `Viper Strike` + `Ethereal Knives` 过渡，**6 级起转型 `Blade of Night`（暗夜之刃）+ `Herald of Thunder`（闪电之捷）潜行一刀清图**，单体依靠 Darkness 易伤 + 穿刺引爆 + 中毒叠加。
* **作者对比纯陷阱的理由**：前期陷阱范围小、拿到 `Concussive Trap` 前单体偏弱；匕首攻击全部自带突进位移（Built-in Dash），配合潜行高达 `60% more` Darkness 增伤与高基础点伤武器，清图与单体节奏更主动。

### 2.2 分阶段玩法与技能循环
1. **1 级海滩双持白嫖**：捡起僵尸掉落的第一把匕首后**不要装备**，直接点击在检查点复活（Respawn at checkpoint）可白嫖第二把匕首实现双持；随后开宝箱拿 `Shroud` 与副手（Weapon Set 2）`Basket Trap`。
2. **击杀米勒（The Bloated Miller）**：副手陷阱普攻 `Shrapnel Trap` + 主手匕首普攻交替击杀。
3. **1–5 级循环**：
   * 清图：`Shroud` → `Ethereal Knives` → `Viper Strike`
   * 单体（拿到 EK 前）：`Shrapnel Trap`（挂穿刺）→ `Viper Strike`（上毒 + 抽取穿刺）
   * 单体（拿到 EK 后）：`Shroud` → `Ethereal Knives` (×2) → `Viper Strike`
4. **6–13 级循环（`Blade of Night` 转型）**：
   * **清图**：`Shroud` → `Blade of Night` → `Shroud` → `Blade of Night`（不能贴脸怪群按 `Shroud`，否则瞬间破隐；若未一刀秒，先用 `Ethereal Knives` 挂穿刺再用 `Blade of Night` 触发范围爆炸）。
   * **单体 Boss**：近身起手 `Blade of Night`（挂 Darkness 减益）→ 立刻按 `Shroud` 向后位移拉开身位并重新进潜行 → 潜行状态下连打 `Ethereal Knives` (×2–3) 叠穿刺 → 近身打 `Viper Strike` (×2–3) 上毒引爆穿刺 → 补 `Pestilent Volley`（瘟疫齐射）追加中毒。

### 2.3 技能连接与 Act 1 领取路线
* **属性门槛**：Str 10 / Dex 20 / Int 10
* **宝石升级优先级**：`Viper Strike` > `Blade of Night` > `Ethereal Knives`

| 技能 | 辅助连接 | 原作者备注与获取节点 |
| :--- | :--- | :--- |
| **`Shroud`** | `Conceal` | 开局宝箱获取；`Conceal` 在 The Manor Ramparts / Gallows 拿 |
| **`Viper Strike`** | `Escalating Poison` + `Concentrated Area` | 1 级 Renly 领取；`Escalating Poison`（Mud Burrow）、`Concentrated Area`（Hunting Grounds） |
| **`Ethereal Knives`** | `Brutality I` + `Retreat I` | 1 级 Clearfell 领取；**1.0 关键机制：`Brutality I` 不再降低混沌伤害**，可安全用于叠加高额物理穿刺 |
| **`Blade of Night`** | `Lightning Attunement` + `Innervate` | 3 级 The Rust King 领取；`Lightning Attunement`（Tomb of the Consort）、`Innervate`（Mausoleum of the Praetor） |
| **`Pestilent Volley`** | — | 3 级 The Grim Tangle（赛季机制奖励）领取，用于 Boss 战补毒 |
| **`Herald of Thunder`** | `Elemental Armament I` + `Concentrated Area` | 精魂宝石开启，确保 `Blade of Night` 清图一刀秒 |

### 2.4 装备词缀优先级与商店正则
* **原版商店搜索正则（42 字符）**：
  ```text
  "!(uiv)" "dagger|mov|[egdl] da.* to a"
  ```
* **匕首基底迭代**：Lv.1 `Glass Shank` → Lv.5 `Crone Knife` → Lv.10 `Simple Dagger`。
* **选装核心原则**：
  * 前期清图 `Blade of Night` 吃所有元素与物理点伤，**直接选面板总点伤最高的武器**（例如 `1–10 闪电点伤` 优于 `2–3 物理点伤`）；打 Boss 时穿刺与中毒更吃物理底子。
  * **词缀权重**：`% 物理伤害提高 / 物理点伤` > `闪电点伤` > `+# 近战技能等级` > `火焰/冰霜点伤`。
  * **防具/首饰**：鞋子 `移速 > 抗性/生命/护甲`；戒指 `物理点伤 > 闪电点伤 > 冰火点伤 > 抗性/生命`；手套 `物理点伤 > +# 近战技能 > 闪电点伤 > 攻速`；项链 `+# 近战技能 > 生命/抗性`；腰带 `Rawhide Belt`。

### 2.5 原作者升华规划
* **主选 Assassin**：一升华（Balbala 后）先点 **`Prospero's Blade`**（作者计划开服实测 1.0 新增的 `Prospero's Coins` 机制）；二、三升华（Lv.60 Barya）点 **`Reaper's Touch`**（对独特敌人 +15% 伤害与击杀传播中毒）+ **`Soul Collector`**；四升华倾向 **`Elusive Shade`**（自动潜行 + 潜行偏斜所有击中 + 进潜行 2 秒内不可被侦测）。
* **备选 Infiltrator**：`Maligaro's Workshop`（`Neurotoxin`）+ `Maligaro's Perfection`（额外穿刺提取）。

---

## 3. 追踪更新日志（Changelog）

* **`2026-12-09`**：作者大幅重写 1.0 指南，新增 6–13 级 **`Blade of Night` + `Herald of Thunder`** 潜行一刀流清图体系、完整的 Act 1 技能/辅助领取路线、42 字符商店正则，并在 FAQ 确认 **`Brutality I` 在 1.0 不再削减混沌伤害**；评论区补充了未一刀秒时用 `EK` 挂穿刺 + `Blade of Night` 引爆的兜底思路。
* **`2026-12-08`**：初版建立追踪，收录「1 级海滩检查点复活双持匕首技巧」与「1–5 级 `Shroud -> Ethereal Knives -> Viper Strike` 穿刺引爆思路」。

---

## 4. 差异对照与待蒸馏清单（Distillation Queue）

| 机制 / 技巧 | 原作者方案 | 与我方主体方案差异 | 评估与决策 | 状态 |
| :--- | :--- | :--- | :--- | :--- |
| **1 级海滩检查点复活双持** | 捡第一把匕首不装备，检查点复活再拿一把直接双持 | 我方 `03-builds` 轮椅指南、速查卡及 `06-day1/README.md` 均已吸收 | **已落地**：零成本大幅提升 1–5 级双持体验 | `[x]` 已蒸馏<br>（12-09） |
| **Boss 战潜行 `EK` 穿刺插件** | `Shroud` 进潜行后插 `EK` 挂穿刺再 `Viper Strike` 破隐引爆 | 我方已作为可选进阶操作写入速查卡 5.2 节与轮椅指南 | **已落地**：兼顾轮椅单键与高血量 Boss 爆发 | `[x]` 已蒸馏<br>（12-09） |
| **6 级 `Blade of Night` + `Herald of Thunder` 清图** | 6 级起转 `Shroud -> Blade of Night` 配合闪电之捷一刀清屏，支持元素点伤匕首 | 我方目前前期主打 `Viper Strike` 冲刺单点（26 级才开 `Herald of Plague`），且 `06-day1` 强调 Xbox 精简键位 | **高价值待评估**：可显著改善 6–25 级前中期 AoE 效率，但需在 Xbox 上测试按键密度及元素点伤匕首对后续转纯毒的影响 | `[ ]` 待测试蒸馏 |
| **`Brutality I` 辅助改动** | 1.0 后 `Brutality I` 不再降低混沌伤害，可直连 `Ethereal Knives` 堆高物理穿刺 | 1.0 PN L1371–1373 实锤 `Brutality I/II` 不减混沌伤；已同步至 `assassin_leveling_wheelchair_zh.md`、`cheatsheet` 与 `06-day1/README.md` | **已落地**：明确可安全连 `Ethereal Knives` 穿刺插件 | `[x]` 已蒸馏<br>（12-10） |
| **42 字符超短商店正则** | `"!(uiv)" "dagger|mov|[egdl] da.* to a"` | 我方 `06-day1` 已拆分独立短正则（匕首 33 字符 / 跑速鞋 46 字符），分类更精准且不漏词缀 | **参考保留**：我方分类正则更适合 Xbox 分项筛选，无需替换 | `[-]` 不采纳 |
| **升华加点顺序（一试炼直点 `Prospero's Blade`）** | `Prospero's Blade`、`Reaper's Touch`、`Soul Collector`、`Elusive Shade` **均为导出正式节点名**（`Elusive Shade` 为 `Into the Shadows` 大点的多选 variant）；一试炼赌未知硬币池的取舍问题维持不变。**导出复核补充**：`Reaper's Touch → Soul Collector` 为累计 4 点链，节点文本仅载层数获得与对独特敌人 15% more，原作者「击杀传播中毒」类描述在节点文本中无据，须以层数机制实测为准（见 [天赋树 Review](poe2_1.0.0_tree_review_zh.md)） | 我方主体毒匕首指南优先围绕 `Lethal Venom` / `Reaper's Touch` 实测稳定收益，不把一试炼押注在未知词缀池的 `Prospero's Coins` 上 | **暂不采纳其加点顺序**：待 1.0 JSON 揭晓硬币词缀池后再评估 `Prospero's Blade` 优先级 | `[-]` 暂不采纳 |
