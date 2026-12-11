# PoE2 1.0.0 仓库 Day 1 实战就绪度审查报告（Xbox 暗影方向）

> **审查日期**：2026-12-09（**2026-12-11 开服前终审封板**：已接入 1.0 暗影天赋树路线与同名避坑、修正过滤器 `Rune of Liberation` 更名与 3 处传奇截胡、同步 `Plague Bearer` 精神预留 / `Lethal Venom` 硬锁层取舍 / 潜行 `EK + Brutality I` 待测项，`poe2_filter_validate` 复检 `56 blocks / 0 errors / 0 warnings`）
> **审查基线**：`poe2_notes/` 全库（`README.md`、`02-analysis/`、`03-builds/`、`05-filters/`、`TODO_1.0_POST_JSON.md`）+ `poe2brain` `1.0.0` 规则数据库（`Conquerors of Wraeclast`）。
> **目标画像**：Xbox 主机手柄玩家、暗影（Shadow）开局、已排除高操作切换负担的 ③ 刺客陷阱，采用「**Lv.1–21 双持匕首 + 双手陷阱双修试玩 → Lv.22 一试炼三选一拍板（④ 渗透者陷阱 / ① 刺客毒匕首 / ② 渗透者毒匕首）**」零沉没成本路线。

---

## 一、全库就绪度审查总览

| 审查维度 | 对应目录 / 文件 | 审查状态 | 发现的问题与缺口 | 本次修复与落盘动作 |
| :--- | :--- | :--- | :--- | :--- |
| **1. 决策与分流框架** | `03-builds/poe2_1.0.0_shadow_leveling_matrix_zh.md` | ✅ **已就绪** | 已明确将手柄 / Steam Deck 玩家导向 **① 刺客毒匕首** 或 **④ 渗透者陷阱**，并直接排除 ③ 刺客陷阱；但缺少 Xbox 主机端实操适配（官网云同步过滤器、远程键盘短正则）。 | 在 `06-day1/README.md` 中落地 Xbox 专属操作与键位映射规范。 |
| **2. 物品过滤器覆盖与 1.0 语法合规** | `05-filters/poe2_1.0.0_assassin_poison_leveling.filter` | ⚠️ **高风险缺口** | ① 现有开荒过滤器仅针对匕首编写，**完全没有 `Class == "Traps"` 高亮规则**；<br>② 继承自 `0.5.5` 模板的 `Class "Shields"`（1.0 已拆分为 `Tower Shields / Crest Shields / Targes`）及已移除的 `Vision Rune` / 4 种 `Omen of Chaotic *` 会导致 **PoE2 1.0 客户端加载报错**。 | 新建双修开荒过滤器 [poe2_1.0.0_xbox_shadow_day1_leveling.filter](poe2_1.0.0_xbox_shadow_day1_leveling.filter)，新增全部 13 种双手陷阱与 `Incense Trap` 高亮，剔除已移除物品并修正盾牌分类，已通过 `poe2_filter_validate`（`valid: true`, `0 errors`, `0 warnings`；`05-filters/` 下两份旧过滤器亦已同步完成 1.0 规则修复并通过校验）。 |
| **3. 商店检索正则** | `03-builds/*cheatsheet_zh.md` | ⚠️ **主机端偏长** | 现有速查卡的陷阱检索正则长达 130+ 字符，匕首正则长达 118 字符，Xbox 手柄直接输入成本过高。 | 调用 `poe2_regex`（`1.0.0`）压缩出 **4 条 28–93 字符短正则**（跑速鞋 46 字符、匕首 33 字符、生命抗性 28 字符、双手陷阱 93 字符），均通过零漏判校验。 |
| **4. 战前双修属性与技能对齐** | `03-builds/poe2_1.0.0_assassin_leveling_wheelchair_zh.md`<br>`03-builds/poe2_1.0.0_infiltrator_trap_leveling_zh.md` | ✅ **完全兼容** | 暗影初始属性 `7 力 / 11 敏 / 11 智`，`Viper Strike` 与 `Freezing Trap` / `Concussive Trap` 20 级满级均需 **86 敏 / 86 智**（13 级需 `51 敏 / 51 智`），前 21 级**敏智对半点** 100% 通用，零洗点切换。 | 已写入 Day 1 手册第三节双修执行表。 |
| **5. 1.0 未知数与开服首测项** | `TODO_1.0_POST_JSON.md` | ⚠️ **开服必测 5 项** | ① **① 刺客毒匕首 `Lethal Venom` 硬锁层取舍**：1.0 JSON 已实锤普通毒锁定 1 层（与前期双持 + `Escalating Poison` 共 3 层冲突），换取 30% 更快出伤 + 50% 转 16s 不占上限坏死毒，开服实测该硬取舍的开荒手感节奏；<br>② **`Plague Bearer` 精神保留面板确认**：数据库快照 `spirit_cost=null` 但属持续精神技能，不可断言为 0，需开服看面板实际保留值（暂按 ~30 精神预留预算）；<br>③ **潜行 `Ethereal Knives` 连 `Brutality I` 验证**：潜行飞刀不命中、不造成伤害仅挂幽魂穿刺，`Brutality I`（+25% 额外物理伤 / 50% less 元素伤）仅确认作用于非潜行直伤，是否放大潜行幽魂穿刺幅度待实机；<br>④ **跨升华切换（刺客 ↔ 渗透者）**：官方 1.0.0 PN 未写明具体入口 NPC 与金币消耗，需在 Act 2–3 确认切换成本；<br>⑤ **`Prospero's Blade` 硬币词缀池**：开服确认完整硬币词缀表与交易规则。 | 已在 `06-day1/README.md` 与 `03-builds/` 毒匕首文档同步修正口径：点 `Lethal Venom` 后换掉 `Escalating Poison`（不习惯慢起手则改点 `Reaper's Touch` 或切渗透者）；`Plague Bearer` 暂按 ~30 精神预留；潜行 `EK` 第 3 孔默认改插攻速/手感辅助。 |
| **6. 暗影 1.0 天赋树与洗点路线** | `03-builds/poe2_1.0.0_assassin_passive_tree_zh.md` | ✅ **已就绪** | 官方 1.0.0 preview `data.json`（`73854d1`）已提取完毕，需将 Lv.1–21 零洗点起手与 2 大基石雷区直连进 Day 1 手册，避免开服查多份文档。 | 已在 `06-day1/README.md` 顶部、第三节与第五节拍板表接入直达入口与起手速查。 |

---

## 二、Xbox 商店短正则校验明细（`poe2brain` `1.0.0` 实测）

| 用途 | 正则字符串 | 字符数 | 校验结果 |
| :--- | :--- | :--- | :--- |
| **跑速鞋** | `"item class: boots" "increased movement speed"` | 46 | `within_client_limit: true`, `false_negatives: 0`, `false_positives: 0` |
| **物理/攻速匕首** | `"class: daggers" "hysi\|d ph\|peed"` | 33 | `within_client_limit: true`, `false_negatives: 0`（覆盖 `Adds Physical` / `increased Physical` / `Attack Speed`） |
| **双手陷阱武器** | `"class: traps" "adds physical damage\|adds cold damage\|adds fire damage\|adds lightning damage"` | 93 | `within_client_limit: true`, `false_negatives: 0`, `false_positives: 0` |
| **生命与抗性防具** | `"to maximum life\|resistance"` | 28 | `within_client_limit: true`, `false_negatives: 0`, `false_positives: 0` |

---

## 三、开服后（Day 1 → Day 2）闭环动作清单

1. **Pre-Launch（`12-11 15:00 CST` 预下载后）**
   - [x] 已于 `2026-12-11` 完成双修过滤器开服前终检：将 `Tier S_PLUS` 中 `Rune of Acrobatics` 同步更名为 1.0 正式名 **`Rune of Liberation`**，为模块 2T-C / 5 / 8 补齐 `Rarity <= Rare` 防止截胡传奇武器与传奇护符，并确认全规则覆盖（`Crone Knife / Simple Dagger / Skinning Knife`、全 `Traps` + `Incense Trap`、`Frayed Shoes` 传奇与机会石白底、`Storm/Glacial/Iron/Body/Mind Rune`、`Lesser Essence of Abrasion`、Lv.16 做装 5 种通货与 `Katla's Gloom`），`poe2_filter_validate` 通过（`valid: true`, `56 blocks`, `0 errors`, `0 warnings`）。
   - [x] 工具链边界已确认（`2026-12-11`）：`poe2brain` `0.4.2` + `1.0.0` 基础规则/天赋树数据已就绪；上游 `PoB2` 引擎树（`0_5`）与 1.0 暗影技能/武器白字面板待上游同步，Day 1 战役执行与过滤/正则均不受阻塞。
   - [ ] 将 [poe2_1.0.0_xbox_shadow_day1_leveling.filter](poe2_1.0.0_xbox_shadow_day1_leveling.filter) 上传至 PoE 官网个人主页并设为绑定同步。
   - [ ] 若 1.0 完整 JSON 解包放出 20+ 新增匕首/陷阱基底名称，可按需追加至过滤器模块 2 / 模块 2T 高亮列表（当前模块 4 与模块 2T-B 已内置全基底兜底高亮，不更新也不漏掉）。
2. **Lv.1–21（Act 1 实战验证）**
   - [ ] 测试海滩 1 级捡刀不装备 → 检查点复活白嫖双 `Glass Shank`。
   - [ ] 6 级拿到 `Concussive Trap` 后，对比 Xbox 手柄下「双持 `Viper Strike` 自动冲刺」与「`Freezing Trap` + `Concussive Trap` 丢雷碎冰」的真实操作舒适度。
   - [ ] 10 级用 4 阶精神宝石切出 `Plague Bearer` 后，第一时间查看技能面板实际 Spirit 保留值（确认是否为 0 或 ~30 Spirit，以定 Act 3 60 精神光环组合）。
   - [ ] 潜行释放 `Ethereal Knives` 时，实测连 `Brutality I` 是否放大幽魂穿刺幅度（验证前第 3 孔默认改插攻速/手感辅助）；顺手验证赶路按 `Shroud` 是否必须手动普攻破隐才能正常跑冷却。
3. **Lv.22（Act 2 第一次塞克玛试炼）**
   - [ ] 选 **④ 渗透者陷阱**：点 `周密计划（Expert Planning）`，验证震荡陷阱由基础 3 发升至 4 发充能并省下 `Second Wind I（助力之风 I）` 孔位。
   - [ ] 选 **① 刺客毒匕首**：点 `剧毒（Lethal Venom）` 后立刻把 `Escalating Poison` 换为 `Swift Affliction I/II` 等纯增伤辅助，对稀有怪实测「普通毒锁 1 层 + 50% 转 16s 坏死毒」的真实出伤节奏；若慢起手不顺手，当场改点 `收割者之触（Reaper's Touch）`。
   - [ ] 顺路确认试炼/城镇内**跨升华切换**的实际条件与金币费用，回填至 `03-builds/poe2_1.0.0_shadow_leveling_matrix_zh.md`。
