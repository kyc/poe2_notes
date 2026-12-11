# [追踪] Lazy Exile — 双持匕首永续 Eclipse 刺客开荒与终局指南

## 1. 追踪元信息

| 字段 | 内容 |
| :--- | :--- |
| **原作者 / 平台** | Lazy Exile（YouTube / Mobalytics / Twitch） |
| **原帖链接** | 视频（12-10 完整指南）：http://www.youtube.com/watch?v=fAqm3YJ6Uzc<br>Mobalytics 实时更新帖：https://mobalytics.gg/poe-2/builds/lazy-exile-shadow-eclipse-assassin-league-starter<br>配套避坑视频：https://www.youtube.com/watch?v=PILAmXx9IW4 |
| **原帖最后更新** | `2026-12-10`（Act 1–4 已完稿，Act 5–6 及开服前两日直播持续同步更新） |
| **本地同步日期** | `2026-12-10` |
| **当前状态** | `Distilled`（`Weak Points` `13829` 已由 `skillOverrides` 平反为 32% 并写入天赋路线；Lv.5/Lv.16 做装节点与 `Shroud` 落点技巧已合入；`Kris Knife` `+1 Shade` 与 `Curtain Call` 头盔已登记待开服核验；升华拓扑已按导出校订） |
| **关联主体文档** | `03-builds/poe2_1.0.0_assassin_leveling_wheelchair_zh.md`<br>`03-builds/poe2_1.0.0_assassin_endgame_eclipse_zh.md`<br>`02-analysis/poe2_1.0.0_uniques_watchlist_zh.md`<br>`06-day1/README.md`<br>`TODO_1.0_POST_JSON.md` |

---

## 2. 原版构筑快照（原汁原味保留）

### 2.1 核心定位：全程纯双持匕首、零陷阱、零中途洗点直通 `Perma-Eclipse`
Lazy Exile 在 12 月 10 日发布的 17 分 21 秒视频《**[PoE 2] Updated 1.0 Shades Perma Eclipse Assassin Build Guide - Dual Daggers League Starter**》中，给出了从 1 级海滩到异界图鉴的纯双持匕首方案：
* **不走陷阱过渡**：作者认为陷阱虽上手简单，但依赖预铺与站桩爆发，Boss 一旦移出雷区就会丢失大量伤害；双持匕首借助 `Viper Strike` 与 `Blade of Night` 自带的突进位移，机动性与实战灵活性更强。
* **以 `Shade` 暗影分身与 `Dark Fortune` 为锚点**：依靠分身复制近战伏击放大单体，依靠 `Dark Fortune` 黑暗回复与黑暗残响提供的 `Shadowcloak`（每层减免 1 点减免前物理击中伤）补齐闪避/ES 构筑最怕物理重击的短板。

### 2.2 三阶段技能循环演进
1. **阶段一：Act 1（Lv.1–21 · `Viper Strike` 过渡转 `Blade of Night`）**
   * **Lv.1–5**：海滩检查点复活白嫖双持匕首；核心起手为 `Shroud`（连 `Conceal` 产黑暗）进潜行 → **`Ethereal Knives`（虚空之刃，潜行释放不破潜并叠穿刺）** → **`Viper Strike`（连 `Brutality`）** 引爆穿刺并挂毒。
   * **Lv.6+ 清图转型**：解锁 **`Blade of Night`（暗夜之刃，连 `Brutality`）**，通过 `Shroud` → `Blade of Night` 击杀怪群刷新 `Shroud` 冷却，实现连续穿梭清图。
   * **Act 1 Boss 轴**：`Shroud（Conceal）` → `Ethereal Knives` → `Viper Strike`（挂毒、破甲，并（原文称激活天赋树 **`Weak Points`** 集群「抽取穿刺 `+20%` + 伤害型异常状态 `+20%`」合计 `40%` 增伤——⚠️ **1.0 官方导出复核：全树无 `Weak Points` 节点，该 40% 不成立**；导出可用的穿刺专精替代锚点见 §2.3 第 3 条校订））→ 连续施放 `Blade of Night`（Boss 陷入重度眩晕时直接放弃循环，纯按 `Blade of Night` 倾泻输出）。
2. **阶段二：Act 2–4（Lv.22–51 · 22 级下掉 `Viper Strike`，切入 `Shade` 抽取体系）**
   * **技能替换**：Act 1 末拿到 `Wind Dancer` 与 `Shadow Assault`；**22 级起下掉 `Viper Strike`**，换上 **`Sniper's Mark`**、**`Shadow Extraction`**（消耗 `Engulfed in Darkness` 生成高血量 Shade）与 **`Shadow Assault`**（满分身时连打触发全员同频冲刺）；Act 3 补入 **`Grim Bargain`**（暴击回黑暗）与可选防御反击技 **`Duplicity`**。
   * **保留增伤小技巧（`skillOverrides` 平反）**：下掉 `Viper Strike` 后失去中毒来源，作者建议在**匕首上镶嵌火点伤符文或找火焰附加点伤词缀**，靠点燃（Ignite，同属伤害型异常状态）继续触发天赋 `Weak Points`（`13829`，位于暗影起手覆盖盘）的 **`+16%` 伤害型异常增伤段**（双段合计 **`32%`** 而非口述 40%，技巧依然有效）。
3. **阶段三：Lv.52+ 与异界图鉴（永续 `Eclipse` 完全体）**
   * **刷图循环**：开启 `Eclipse` 后持续衔接 `Shroud` → `Blade of Night`，依靠 `Dark Fortune`、`Grim Bargain` 暴击回黑暗与 `Engulfed in Darkness` 黑暗残响维持高覆盖率。
   * **Boss 轴**：若首轮无法重度眩晕，先打 `Shroud` → `Blade of Night` → `Shadow Extraction` 铺满分身，再开 `Eclipse` 连按 `Shadow Assault`；若首轮即可打出重度眩晕，则直接开 `Eclipse` 狂按 `Blade of Night` 打出额外 `Engulfed in Darkness` 爆炸。

### 2.3 五大开荒操作与做装里程碑
1. **1 级海滩双持白嫖**：捡起第一把匕首后先不装备，在检查点复活原地再拿一把实现 1 级双持。
2. **`Shroud` 落点控距（防破潜关键）**：按 `Shroud` 时**切勿把鼠标/摇杆直接指在怪物身上**，否则会直接冲进怪物视野锥导致瞬间破潜；应停在近战范围外一拍释放 `Shroud`，再靠 `Viper Strike` 或 `Blade of Night` 自带突进补完最后一段距离。
3. **前期天赋（`skillOverrides` 复核平反）**：实测 `poe2-skilltree-1.0/data.json` 尾部暗影起手覆盖区（`Shadow.overridePairs`），**`Weak Points`（`13829`，`shadow_class_start16`）确实位于暗影 1–15 级起手盘**（此前仅检索 `nodes` 曾误判其不存在），真实数值为「近 8 秒抽取穿刺 `+16%` 伤害 + 近 8 秒施加伤害型异常 `+16%` 伤害（**合计 `+32%`**，非口述 40%）+ `+10%` 伤害型异常持续」；Act 1 锚点与 22 级后火点伤符文续杯技巧均成立，中后期可再叠加暗影区 `Torturer's Thrill`（`18357`）与 `Vivisection`（`31755`）。
4. **分段武器做装节点**：
   * **Lv.1–4**：不消耗任何通货；
   * **Lv.5（`Redvale`）**：点击地图中的 **Refine Weaponry** 获取保底 5 级匕首基底，直接用蜕变石 + 增幅石点出过渡词缀，并顺刷早期征服者联盟事件拿稀有装；
   * **Lv.10–11**：升级逛 NPC 商店找 10 级匕首、点伤手套/戒指与跑速鞋，囤积点金/富豪/崇高/工匠石；
   * **Lv.16（Act 2）**：**第一次全套做装节点**（点金产出 4 词缀 → 崇高凑 6 词缀 → 工匠石打孔插 `Iron Rune` / `Storm Rune` 或火点伤符文；*注：原口播提及富豪石仅适用于蓝装起步，点金后已是黄装不可再用富豪*），后续在 **Lv.27 / Lv.33** 重复做装；
   * **Lv.49 `Kris Knife`（关键底子）**：作者提到 49 级暴击匕首基底（`Kris Knife`）自带 **`+1 Shade`**（若 1.0 正式 JSON 确认，双持即可再多 2 个分身，可直接用到终局）。
5. **生命药剂迭代**：从 10 级起每隔约 10 级（`10 / 16 / 23 / 30 / 40...`）在商店更新带瞬回或高回复速率的生命药剂。

### 2.4 升华加点顺序（8 点）与 1.0 暗影新传奇联动
* **升华 8 点顺序**：一试炼 **`First Blood`（赋予 `Bloodstalker`）** → 二试炼 **`Dark Fortune`**（黑暗回复 + 黑暗残响提供 5 层 `Shadowcloak` 物理减伤）→ 三试炼 **`Prospero's Blade`**（进图鉴开始刷普罗斯佩罗硬币，作者称硬币可洗出分身上限、暴击率与暴击球词缀）→ 四试炼视装备选 **`Marked for Death`（`Assassin's Mark`）** 或 **`Into The Shadows`（偏斜防御）**。此外作者也看好 15 秒持续召唤恶魔分身复制技能的 **`Nightmare`**。
  > ⚠️ **拓扑校订（官方导出连边，推翻先前 4K 图勘误）**：据 `poe2-skilltree-1.0/data.json` 连边 BFS，`Dark Fortune` 的强制前置是 **`Into the Shadows`**：`Reduced Enemy Detection Range (小点) → Into the Shadows (2) → Movement Speed while Stealthed (小点) → Dark Fortune (累计 4)`。`Marked for Death` 仅连 `Mark Effect` 小点、是叶子分支，与 Dark Fortune 无连边。预算因此为：`First Blood (2) + Into→Dark Fortune 链 (4) + Prospero's Blade (2) = 8` **可行**（原作者排序恰好成立）；若走 `Reaper's Touch → Soul Collector` 链 (4) + Into→Dark Fortune 链 (4) = 8，则无 First Blood。先前「Marked 为前置」的 4K 图结论已作废，待实机最终确认。
* **两件 1.0 官方倒计时暗影新传奇**：
  * **5 级传奇鞋 `Nightwalker`**：提供 **`+2 Shade 上限`**（3 → 5 分身，伏击总倍率从 `2.5x` 升至 `3.5x`，等效 `+40% more` 总伤）与穿怪位移技能 `Shadowstep`。
  * **新传奇头盔（赋予脱离技能 `Curtain Call`）**：破潜时对敌人施加 `Surprise` 减益使你的**暴击变为幸运（Lucky Crits，Roll 两次取高）**、破潜时偏斜幸运，并赋予脱离技能 **`Curtain Call`**（留下致盲烟雾并降低怪物侦测范围，方便安全叠 `Ethereal Knives` 后再突进）。

---

## 3. 追踪更新日志（Changelog）

* **`2026-12-10`**：发布 17 分 21 秒完整指南视频《[PoE 2] Updated 1.0 Shades Perma Eclipse Assassin Build Guide - Dual Daggers League Starter》及 Mobalytics 实时更新帖（`lazy-exile-shadow-eclipse-assassin-league-starter`），完整给出零陷阱双持匕首直通 `Perma-Eclipse` 三阶段循环、Lv.5 `Redvale` / Lv.16 全套做装节点、`Weak Points` 40% 增伤节点及 `Nightwalker` / `Curtain Call` 头盔联动。

---

## 4. 差异对照与待蒸馏清单（Distillation Queue）

| 机制 / 技巧 | 原作者方案 | 与我方主体方案差异 | 评估与决策 | 状态 |
| :--- | :--- | :--- | :--- | :--- |
| **早期天赋 `Weak Points`（口述 40% → 实测 32%）** | 抽取穿刺 + 伤害型异常双触发增伤（后期可用火点伤符文触发点燃续吃） | **1.0 官方导出 `skillOverrides` 复核平反**：节点 `13829`（`shadow_class_start16`）确实就在暗影起手盘内，真实词条为 `16% + 16% = 32%` 增伤 + `10%` 异常持续（纠偏此前仅搜 `nodes` 误判不存在） | **已平反并蒸馏**：已将准确数值（32% + 10% 异常持续）写入 `03-builds/poe2_1.0.0_assassin_passive_tree_zh.md` 暗影起手盘 | `[x]` 已蒸馏<br>（12-10，32% 实测） |
| **Lv.5 `Redvale` 精炼武器台 & Lv.16 做装节点** | Lv.5 点 `Refine Weaponry` 保底底子用蜕变/增幅过渡，囤通货至 Lv.16（Act 2）全套点金/崇高/打孔做武器 | 已合入 `assassin_leveling_wheelchair_zh.md`、`cheatsheet` 与 `06-day1/README.md` 分段做装纪律 | **已落地**：与 Fubgun/ZiggyD 三源对齐 | `[x]` 已蒸馏<br>（12-10） |
| **Lv.49 `Kris Knife` `+1 Shade` 基底 & `Curtain Call` 头盔** | 称 49 级 `Kris Knife` 自带 `+1 Shade`；新传奇头盔破潜触发 `Surprise` 幸运暴击并赋予脱离技 `Curtain Call` | 我方已收录 `Nightwalker` 鞋子与 `Kris Knife`（1.65 APS），尚未收录该新头盔与 `+1 Shade` 基底词缀 | **已同步登记**：已补入 `02-analysis/poe2_1.0.0_uniques_watchlist_zh.md` 第 1.8 节与 `TODO_1.0_POST_JSON.md` | `[x]` 已登记<br>（12-10） |
| **`Shroud` 控距释放防破潜技巧** | 停在近战范围外一拍按 `Shroud`，避免直接指怪冲进视野锥破潜 | 我方 `06-day1/README.md` 已强调推摇杆指稍远目标冲刺及不贴脸按 `Shroud` | **策略一致**：维持现有操作规范 | `[x]` 已印证<br>（12-10） |
| **`Dark Fortune` 自然黑暗回复数值口径** | 视频口述 `Dark Fortune` 每秒回复 `3` 点 Darkness | **1.0 官方导出 `Dark Fortune` 节点原文即「Regenerate 3 Darkness per second」**，与视频口述一致；此前据 4K 图「修正为 1 点/秒」的口径与导出冲突（见 [天赋树 Review](poe2_1.0.0_tree_review_zh.md)） | **改以官方导出为准（3 点/秒），待开服正式版实机复核**：`Eclipse` 窗口估算按 3/秒上限、1/秒下限双轨；同步回退 `assassin_analysis_zh.md` 第 4.1 节旧口径 | `[x]` 已核验防踩坑<br>（导出复核） |
| **升华树拓扑与 8 点预算** | 视频排序将 `Dark Fortune` 置于二试炼、`Marked for Death` 放四试炼备选，并列 4 条分支 | **官方导出连边：`Into the Shadows` 为 `Dark Fortune` 强制前置**（`Reduced Detection → Into → Movement Speed → Dark Fortune`，累计 4 点）；`Marked for Death` 仅连小点、为叶子。此前 4K 图拓扑与导出冲突，已作废 | **以导出拓扑为准**：`First Blood (2) + Into→Dark Fortune 链 (4) + Prospero's Blade (2) = 8` 可行；`Marked for Death` 不再作为前置写入配点 | `[x]` 已核验防踩坑<br>（导出复核） |
