# [追踪] Pohx — 纯物理匕首刺客（Phys Dagger Assassin）1.0 首发方案

## 1. 追踪元信息

| 字段 | 内容 |
| :--- | :--- |
| **原作者 / 平台** | Pohx（YouTube / Twitch / Mobalytics） |
| **原帖链接** | 视频（12-10 开荒前瞻）：http://www.youtube.com/watch?v=OPbBgJLh1Bk<br>Mobalytics 主页：https://mobalytics.gg/poe-2/profile/pohx<br>直播频道：http://twitch.tv/Pohx |
| **原帖最后更新** | `2026-12-10`（预告开服后视纯物理手感决定维持物理流或切向 `Lethal Venom` / 陷阱退路） |
| **本地同步日期** | `2026-12-10` |
| **当前状态** | `Ready to Distill`（含 `Into The Shadows` 前后期二选一切换思路与转阶段 `Cluster Trap` 预铺穿刺技巧；`Bloodstalker` 前摇及 `Jagged Edge` 待 JSON 核验） |
| **关联主体文档** | `02-analysis/poe2_1.0.0_assassin_analysis_zh.md`<br>`03-builds/poe2_1.0.0_assassin_leveling_wheelchair_zh.md`<br>`03-builds/poe2_1.0.0_assassin_endgame_eclipse_zh.md`<br>`06-day1/README.md` |

---

## 2. 原版构筑快照（原汁原味保留）

### 2.1 核心定位与动机：高机动潜行连招与开服双退路
Pohx 在 12 月 10 日发布的 16 分 06 秒视频《**POE2 - Phys Dagger Assassin | My 1.0 Starting Build**》中，选择了**纯物理匕首刺客（Phys Dagger Assassin）**作为 1.0 首发：
* **选型初衷**：作者认为借助匕首与 `Shroud` 的潜行短距瞬移机制能大幅改善 PoE2 的近战移动体验；整体属于约 3 个功能键加左键的**高频节奏连招流（"piano playstyle"）**。
* **预设开服退路**：作者坦言若开服实测纯物理匕首打高血量 Boss 刮痧，可随时在刺客框架内转向 **`Lethal Venom` 毒流**，或直接转型**陷阱流（Trapper）**。

### 2.2 清图与单体技能循环
1. **清图核心：两键「双重连锁爆炸」循环**
   * **起手**：先手按 `Shroud` 进入潜行并在原地留下 1 个暗影分身（Shade），随后使用 **`Blade of Night`（暗夜之刃）** 冲锋挥砍，给怪群挂上 `Engulf in Darkness`（目标死亡或被瘫痪/重度眩晕时触发范围爆炸）。
   * **接力引爆**：紧接着按下 **`Bloodstalker`（鲜血追猎者，一试炼 `First Blood` 赋予）**——再次进入潜行、留分身，锁定 `1` 名猎物并对周围 `10` 米内敌人施加 `Deathtouched`。随后再次挥刀，分身同步复制 `Blade of Night` 斩杀猎物，同时触发**两层连锁清屏**：
     1. `Engulf in Darkness` 的范围爆炸；
     2. `Bloodstalker` 触发的**浸血匕首（Blood-soaked Dagger）**在所有 `Deathtouched` 敌人之间高速弹射。
2. **前期/Boss 过渡与转阶段偷伤害技巧**
   * **分身衔接**：解锁 `Eclipse` 前，主要通过 **`Shadow Extraction`** 消耗 `Engulf in Darkness` 生成高血量分身维持输出。
   * **转阶段预铺 `Cluster Trap` 叠穿刺**：作为纯物理流派，主堆 **Impale（穿刺）**（并重点关注 1.0 补丁中尚未公布具体面板的新物理技能 **`Jagged Edge`**）；在 Boss 转阶段或使用脱离技能进潜行拉开身位时，顺手丢几发 **`Cluster Trap`** 提前铺满大量物理穿刺，再冲回近战位一次性抽取引爆。
3. **终局 `Eclipse` 窗口原则**
   * 开启 `Eclipse` 后全攻击视为满额 Darkness 伏击且分身同步复制。Pohx 强调**「分身生成速率」必须与「最大分身上限」保持平衡**——即便把上限堆到 9 个，若需要 10 秒才能生成完毕也毫无实战意义，需结合天赋树与辅助宝石中的「额外生成分身概率」词缀匹配生成效率。

### 2.3 升华加点与前/后期动态切换（8 点）
* **一试炼（2 点）**：**`First Blood`（赋予 `Bloodstalker`）** — 提供第二个主动进潜行入口、分身来源与清图连锁（*注：`Bloodstalker` 描述可打断其他技能施放但面板带施法时间，开服需实测其前摇是否卡手*）。
* **二试炼（4 点）**：**`Dark Fortune`** — 提供自然黑暗回复，使进图遭遇首波怪时即可吃满 Darkness 伏击增伤启动连锁。
* **潜行防御分支（`Into The Shadows`，2 点，动态切换）**：受击自动进潜行并获得 `2` 秒不可被侦测缓冲；
  * **开荒前期**：点 **`Elusive Shade`（潜行时偏斜所有击中）**，防止开荒期不熟悉 Boss 招式被单次重击秒杀；
  * **后期异界**：高密度全屏投射物环境下改点 **`Veil of Night`（偏斜的击中不打破潜行）**，防止被流弹频繁打断潜行节奏。
* **三 / 四试炼弹性位（2 点）**：视 `Prospero's Coins` 强度决定是否点 **`Prospero's Blade`**；若武器本地暴击词缀尚未成型，则跳过依赖高暴击的 `Marked for Death`，转点 **`Reaper's Touch` → `Soul Collector`（`Killstreak`）** 拿清图终结与传奇 `15% more` 增伤。

> ⚠️ **拓扑校订（官方导出连边，推翻先前 4K 图勘误）**：据 `poe2-skilltree-1.0/data.json`，`Dark Fortune` 的强制前置是 **`Into the Shadows`** 本身：`Reduced Enemy Detection Range (小点) → Into the Shadows (2) → Movement Speed while Stealthed (小点) → Dark Fortune (累计 4)`；`Marked for Death` 是只有 `Mark Effect` 小点的叶子，与 Dark Fortune 无连边。故原案预算成立：`First Blood (2) + Into→Dark Fortune 链 (4) + Prospero's Blade (2) = 8`；若改走 `Reaper's Touch → Soul Collector` 链 (4)，则须放弃 Into 链或 First Blood（二者同取即 10 点超预算）。`Elusive Shade`/`Veil of Night` 是同一 `Into the Shadows` 大点的两个多选 variant，前期/后期切换 = 洗该 variant（成本待实机核）。

---

## 3. 追踪更新日志（Changelog）

* **`2026-12-10`**：发布 16 分 06 秒视频《POE2 - Phys Dagger Assassin | My 1.0 Starting Build》，完整阐述纯物理匕首刺客思路、`Shroud + Blade of Night + Bloodstalker` 双重连锁清图循环、`Into The Shadows` 前后期动态切换策略及转阶段 `Cluster Trap` 预铺穿刺技巧。

---

## 4. 差异对照与待蒸馏清单（Distillation Queue）

| 机制 / 技巧 | 原作者方案 | 与我方主体方案差异 | 评估与决策 | 状态 |
| :--- | :--- | :--- | :--- | :--- |
| **`Into The Shadows` 前/后期二选一动态切换** | 开荒期选 `Elusive Shade`（全偏斜保命）防暴毙；后期异界弹幕多时洗成 `Veil of Night`（偏斜不破潜）保输出 | 已蒸馏入 `assassin_leveling_wheelchair_zh.md` 与 `assassin_endgame_eclipse_zh.md` 升华表 | **已落地**：单节点双变体金币切换成本低 | `[x]` 已蒸馏<br>（12-10） |
| **Boss 转阶段用 `Cluster Trap` 预铺穿刺** | 物理近战在 Boss 转阶段或脱离进潜行时，顺手丢几发 `Cluster Trap` 预存穿刺再近身引爆 | 属于物理匕首流的跨体系偷伤害技巧（实战中切双手陷阱武器或占用技能栏有操作成本） | **Xbox 手柄不采纳**：按键/武器套负担过重，仅作 PC 端进阶参考保留在档案中 | `[-]` 不采纳（手柄向） |
| **`Dark Fortune` 黑暗上限与回复数值口径** | 视频口述默认上限 `30`、每秒回复 `3` 点 Darkness | **1.0 官方导出 `Dark Fortune` 节点原文为「Regenerate 3 Darkness per second」**（回复与视频一致）；导出未明文基础上限，「50」与「30」孰是待实机。此前据 4K 图的「上限 50、回复 1/秒」修正与导出冲突，已回退（见 [天赋树 Review](poe2_1.0.0_tree_review_zh.md)） | **回复按导出 3/秒（双轨估算：3 上限 / 1 下限），上限待实机**；同步回退 `assassin_analysis_zh.md` 第 4.1 节旧口径 | `[x]` 已核验防踩坑<br>（导出复核） |
| **升华树拓扑与 8 点预算** | 视频拟 `First Blood + Dark Fortune + Into The Shadows` 并留弹性位点 `Prospero's Blade` 或收割分支 | **导出连边：`Into the Shadows` 即 `Dark Fortune` 的前置链**（`Reduced Detection → Into → Movement Speed → Dark Fortune` 累计 4 点），`Marked for Death` 为叶子。原案 `First Blood (2) + Into→Dark Fortune 链 (4) + Prospero's Blade (2) = 8` 成立；收割链 (4) 与 Into 链 (4) 同取不成立 | **以导出拓扑为准，已恢复弹性位**：Prospero 弹性位可取；收割分支须与 Into 链二选一 | `[x]` 已核验防踩坑<br>（导出复核） |
| **`Bloodstalker` 施法前摇与新技能 `Jagged Edge`** | 疑问 `Bloodstalker` 面板施法时间是否影响打断手感；关注未公开新物理技能 `Jagged Edge` | 我方 `TODO_1.0_POST_JSON.md` P1-2 已登记 `Jagged Edge` 待查 | **已对齐关注**：待 1.0 JSON 落地与开服实测核验 | `[ ]` 待 JSON 核验 |
