# PoE2 1.0 · 陷阱充能（Cooldown Charges）机制解析

> **数据来源**：poe2brain 1.0.0 gamedata（已同步 1.0.0）+ 官方 Patch Notes + poe2db 1.0.0 技能抓取
> **适用**：刺客 / 渗透者的陷阱流派
> **验证状态**：充能数值、基底词缀、CDR 公式均为 poe2brain 实测；陷阱技能本体数值来自 poe2db 抓取（新技能尚未进 gamedata）

---

## 一、先厘清：「充能」是什么

PoE2 陷阱技能描述里的 **`Cooldown Time: 3.00s (4 uses)`**，其中 `4 uses` 就是**充能次数（Cooldown Charges）**。

官方在榴弹改动里用词可交叉印证（PN 原文）：

> `Gas Grenade: Now gains additional Cooldown charges as it levels, scaling up to 6 Cooldown charges at gem level 20 (previously 3 at all gem levels)`

**所以 `uses` = `Cooldown charges` = 充能。**

### 运作方式

```
充能上限 = 4
投 1 个   → -1 充能
每 3.00s → +1 充能
```

陷阱是**「弹匣式」资源**：可以短时间连续投满，之后受冷却速率限制。

> ⚠️ **不是**耐力/狂怒/暴击球。`Charges` 关键词明确：「They do not grant any inherent benefits」——那是另一套系统。

---

## 二、陷阱的装备槽真相：双手武器

这是 1.0 最容易被忽略的结构性事实。官方关键词原文：

> **Traps are Two-Handed ranged weapons** that require **Dexterity and Intelligence** to equip.
> Traps **cannot be used to Attack directly**.
> Throwing a Trap places it on the ground, where it can either be **detonated manually** or **triggered by Close by enemies** depending on the Trap type.

| 事实 | 含义 |
|---|---|
| 类别 = `TrapTool`，路径 `TwoHandWeapons/Traps` | 占用**双手武器槽** |
| 需求 Dex + Int | 与刺客/渗透者的 7/11/11 属性契合 |
| 不能直接攻击 | 所有陷阱技能都是「投掷」而非「挥击」 |
| 手动 or 自动引爆 | 决定充能是否会被浪费 |

### 装备槽冲突

装上陷阱 = **不能使用盾牌 / 副手 / 主手武器**。

这会直接冲突的构筑：
- 需要盾牌格挡的（`Raise Shield` / Parry）
- 需要主手武器施法的（法杖 / 魔杖）
- 需要双持的（双匕首）

---

## 三、13 个陷阱基底与唯一的充能隐性

### 完整基底表

| 基底 | 掉落等级 | 充能相关隐性 |
|---|---|---|
| Clay Trap | 2 | 无 |
| Clamping Trap | 6 | 无 |
| Shrapnel Trap（基底） | 10 | 无 |
| Urn Trap | 16 | 无 |
| **Incense Trap** | **22** | **`(20-30)% increased Cooldown Recovery Rate for throwing Traps`** |
| Bladed Trap | 27 | 无 |
| Dart Trap（基底） | 33 | 无 |
| Spike Trap | 38 | 无 |
| Coiled Trap | 45 | 无 |
| Lead Trap | 49 | 无 |
| Medallion Trap | 52 | 无 |
| Intricate Trap | 56 | 无 |
| Refined Trap | 65 | 无 |

> **关键发现**：13 个基底里**只有 Incense Trap（lvl 22）**带充能回复隐性。
> 后期基底（Refined lvl 65）反而**没有**这个词缀。

### 这对构筑意味着什么

**对充能向构筑，Incense Trap 可能是毕业基底。**

因为：
1. 隐性词缀是**基底固定**的，不随物等变化
2. 隐性可与**全局 CDR** 叠加（不是替代关系）
3. 物等 82 的 Incense Trap 一样能出 T1 词缀——基底掉落等级低只影响**掉落频率**，不影响**词缀上限**

> ⚠️ 但需注意：`increased Cooldown Recovery Rate for throwing Traps` **只作用于投掷陷阱**，不是全局 CDR。
> 它**不会**帮到药水、位移技能或其他非陷阱技能。

---

## 四、各陷阱技能的充能档案

| 陷阱 | 冷却 | 充能 | 满充恢复 | 触发方式 | 阶级 |
|---|---|---|---|---|---|
| **Shrapnel Trap** | 3.00s | **4** | 12s | **手动引爆** | 1 阶（Level 1） |
| **Poison Trap** | 3.00s | 3 | 9s | 敌人靠近 | 7 阶（22 级） |
| **Electrocution Trap** | 4.00s | 3 | 12s | 敌人靠近 | 9 阶（31 级） |
| **Null Trap** | 5.00s | 1 | 5s | 敌人靠近 | 11 阶（41 级） |
| **Fire Trap** | 6.00s | 2 | 12s | 敌人靠近 | 5 阶（14 级） |
| **Freezing Trap** | 6.00s | 2 | 12s | 敌人靠近 | 1 阶（Level 90 满级） |
| **Concussive Trap** | 6.00s | 3 | 18s | 敌人靠近 | 3 阶（Level 90 满级） |
| **Cluster Trap** | 8.00s | 1 | 8s | 敌人靠近 | 13 阶（52 级） |

> **Shrapnel Trap 是充能效率标杆**：3 秒回一次、可存 4 个，且是**唯一手动引爆**型（`Detonation Type: Manual`），意味着**放完不会因敌人不踩而浪费**。

---

## 五、充能回复的五类来源

### ① 陷阱基底隐性（唯一来源）

**仅 Incense Trap**：`(20-30)% increased Cooldown Recovery Rate for throwing Traps`

### ② 全局冷却恢复率词缀

| 来源 | 数值 |
|---|---|
| 珠宝（Abyssal_Unveiled T1 后缀） | (8-12)% increased Cooldown Recovery Rate |
| Unique Heart 前缀 | (10-18)% |
| Unique Heart 后缀 | (2-3)% |

### ③ 辅助宝石

#### 充能上限类（+1 Cooldown Use）

| 辅助 | 阶级 | 需求等级 | 效果 |
|---|---|---|---|
| **Second Wind I** | Tier 1 | 1 | **额外使用次数 +1** |
| **Second Wind II** | Tier 2 | 25 | **额外使用次数 +1** |
| **Second Wind III** | Tier 3 | 52 | **额外使用次数 +1** + 使用技能进入冷却时回复生命 |

> 官方描述（poe2brain 实测）：
> `Supports Skills which have a cooldown, giving them extra uses of that cooldown.`
>
> **限制**：不能支持 Meta / 瞬发（instant）/ 触发（Triggered）技能，不能修改召唤物技能。
>
> **代价**：数据里带冷却速度修正（`base_cooldown_speed_+%_final` 为负值，II/III 的惩罚小于 I）。
> 即**用「充能 +1」换「冷却变慢 + 占 1 个辅助孔」**。具体百分比需游戏内确认。

#### 冷却恢复类

| 辅助 | 阶级 | 效果 |
|---|---|---|
| **Cooldown Recovery I** | Tier 1 | 提高冷却恢复率 |
| **Cooldown Recovery II** | Tier 2 | 提高冷却恢复率 |

> PN 1.0 改动：`Cooldown Recovery I: 30% increased CRR (previously 25%)`、`II: 40% (previously 30%)`

### ④ 渗透者升华：Expert Planning

> **30% increased Cooldown Recovery Rate**
> **Non-Instant Skills have +1 Cooldown Use**

**这是升华里唯一的「充能上限 +1」来源**（辅助侧还有 Second Wind I/II/III，见 ③）。

对 Shrapnel Trap：**4 充能 → 5 充能**。

> 成本：**2 点**（分支前置 1 小点 + 节点本身）。

### ⑤ 技能级的充能重置 / 绕过

| 技能 | 阶级 | 机制 |
|---|---|---|
| **Contingency Plan** | 11 阶（41 级） | **刷新所有陷阱的冷却** + 36% 提高冷却恢复速度 + 被强化的陷阱 +22% 伤害。冷却 **50s**，**不打破潜行** |
| **Scrap Collector** | 4 阶（10 级），30 Spirit | 陷阱/手雷引爆时 **58% Surpassing Chance** 产废料；集 **4 个废料 = 1 Ordnance**；**Ordnance 绕过陷阱/手雷冷却**；上限 **3**；残响持续 8s |
| **Detonate** | 9 阶（31 级） | 不回复充能，但**按放置顺序引爆全部已放置陷阱**，更多伤害与范围；从潜行使用则全部算伏击并吃 Darkness 加成 |

---

## 六、CDR 的实际换算

### 官方公式

> `Cooldown Recovery Rate modifies the speed at which your Skill cooldowns are restored. With 100% increased Cooldown Recovery Rate your Skill cooldowns will effectively be halved.`

```
实际冷却 = 基础冷却 / (1 + CDR / 100)
```

### Shrapnel Trap（3.00s 基础）换算表

| CDR 来源组合 | 总 CDR | 实际回 1 个 |
|---|---|---|
| 无 | 0% | 3.00s |
| Incense Trap 隐性 25% | 25% | **2.40s** |
| + Expert Planning 30% | 55% | **1.94s** |
| + Contingency Plan 36%（窗口内） | 91% | **1.57s** |
| 以上 + 珠宝 10% | 101% | **1.49s** |

> **注意**：Contingency Plan 的 36% 只在 50 秒冷却的 buff 窗口内生效，不是常驻。

### 其他陷阱的 CDR 收益

| 陷阱 | 基础 | 0% CDR | 50% CDR | 100% CDR |
|---|---|---|---|---|
| Shrapnel | 3.00s | 3.00s | 2.00s | 1.50s |
| Poison | 3.00s | 3.00s | 2.00s | 1.50s |
| Electrocution | 4.00s | 4.00s | 2.67s | 2.00s |
| Fire / Freezing | 6.00s | 6.00s | 4.00s | 3.00s |
| Cluster | 8.00s | 8.00s | 5.33s | 4.00s |

---

## 七、「+1 充能」vs「CDR」的取舍

两者性质完全不同：

| | **+1 Cooldown Use** | **CDR** |
|---|---|---|
| 效果 | 充能**上限** +1 | 每个充能**回得更快** |
| 爆发提升 | **+25%（4→5）** | 无变化 |
| 持续提升 | 无 | 线性提升 |
| 来源 | **Expert Planning**（升华，+1）<br>**Second Wind I/II/III**（辅助，+1 但冷却变慢） | 多来源可叠加（基底/珠宝/辅助/升华） |
| 隐性成本 | Expert Planning 需 2 点；Second Wind 占 1 辅助孔 | 通常占词缀位或辅助孔 |

### Shrapnel Trap 满循环对比

| 配置 | 充能上限 | 冷却 | 「投完 → 回满」周期 |
|---|---|---|---|
| 无加成 | 4 | 3.00s | 12.0s |
| + Expert Planning | **5** | 3.00s | 15.0s（但多 1 个可用） |
| + 55% CDR | 4 | 1.94s | **7.8s** |
| 两者兼得 | 5 | 1.94s | 9.7s |

**结论**：
- **清图 / 打群**（短时间连续投放）→ **+1 充能 = +25% 爆发上限**
- **持久战 / Boss**（长时间稳定输出）→ **CDR 更优**，缩短循环周期

---

## 八、三个「充能」的辨析（易混）

| 系统 | 是什么 | 与陷阱的关系 |
|---|---|---|
| **Cooldown Charges**（本文主题） | 技能自带的**使用次数** | ✅ 陷阱的核心资源 |
| **Charges**（耐力 / 狂怒 / 暴击球） | 独立 buff 资源，默认 15 秒 | ❌ 无关（关键词明确「无固有收益」） |
| **手雷的 Cooldown Charge** | 榴弹类，**每发消耗 1 充能** | ⚠️ 同类机制，但 1.0 改成「齐射逐发扣」 |

### 1.0 榴弹的改动（对照参考）

PN 原文：

> `Grenades now consume 1 cooldown charge per grenade that is fired from the crossbow, and additional grenades are now fired as a quick barrage of grenades instead alongside each other.`

**以前**：额外手雷并列发射，**只花 1 充能**
**现在**：**逐发扣充能**

这是与陷阱同类的「充能」设计，但方向相反（更耗）。**玩手雷的不要按 0.5.x 习惯配**。

---

## 九、陷阱触发详细机制

> **本节定位**：回答「陷阱放下去之后，到底怎么响」。充能决定**能放几个**，触发机制决定**何时、以何种方式结算**。两者是独立系统，不要混淆。
>
> **证据口径**：Hazard 四条新规与 Rearm/Delayed Reaction 数值来自 1.0 PN 原文；各陷阱的触发描述来自 poe2db 1.0.0 抓取（新技能未进 gamedata 详表，置信度见第十一节）。

### 9.1 完整生命周期：投掷 → 装填 → 武装 → 触发 → （可能）重新武装

```
投掷（消耗 1 充能）
  ↓
落地 / 生成危险物
  ↓
┌─ 装填期（Arming）────────────────────────────┐
│  · 不可被任何方式触发                          │
│  · 持续时间不倒数                              │
│  · 时长因技能而异（官方未逐个公布）              │
└──────────────────┬─────────────────────────────┘
                   ↓ 装填完成
┌─ 武装期（Armed）────────────────────────────┐
│  · 可以被触发（见 9.2 五种入口）                │
│  · 持续时间开始倒数                            │
│  · 部分技能：武装越久伤害越高（如 Ice Shards）  │
└──────────────────┬─────────────────────────────┘
                   ↓ 触发结算
        ┌──────────┴──────────┐
        ↓                     ↓
   销毁（默认）          Rearm 成功？
                             ↓（短暂延迟后）
                       回到装填期 → 再次武装
                       ※ 定时型在此不重置持续时间（见 9.4）
```

**1.0 的四条硬规则**（PN 原文逐字）：

| # | 规则 | 对操作的含义 |
|---|---|---|
| ① | `Hazards can now only be triggered while they are armed.` | 没装填好之前，敌人踩上去、按 Detonate、甚至图腾脉冲都**不能**结算它（Izaro 图腾是技能自带例外，见 9.5） |
| ② | `Hazard duration now only ticks down while they are armed.` | 装填期不烧持续时间。提前布雷不会因为放太早而过期——但**一武装就开始倒数** |
| ③ | `Hazards that trigger at the end of their duration no longer ignore arming time.` | 定时型危险物的总等待 = 装填时间 + 持续时间，不能再「无视装填瞬间引爆」 |
| ④ | `Hazards that trigger at the end of their duration now no longer reset that duration when rearming, meaning that they will trigger as soon as they are armed again.` | 定时型 Rearm 后**持续时间不重置**，一重新武装就立刻到时触发（见 9.4） |

> **与 0.5.x 的区别**：旧版里未装填的危险物可能被触发、持续时间从投掷起就倒数、定时型无视装填时间。按旧习惯「提前铺满等 Boss 进场」在 1.0 会**浪费掉装填后那段持续时间**——布雷时机要贴着 Boss 到达时间算。

#### 投掷时间（Throw Time）≠ 装填时间（Arming Time）

两者不要混为一谈：

| 参数 | 含义 | 已知数据 |
|---|---|---|
| **Throw Time** | 投掷动作本身的耗时（动画/出手时间） | 仅 Shrapnel Trap 抓取到明确数值：**0.80 秒** |
| **Arming Time** | 落地后到「可触发」之间不能触发的窗口 | 各陷阱未逐个公布；Conductive Runes 品质每 1% -5ms（20% 品质 -100ms，可反推它有独立的装填/引爆时间） |

> ⚠️ **未知**：除 Conductive Runes 外，各陷阱的装填时间官方未公布。不要把爆炸半径或投掷时间当成装填时间。

---

### 9.2 五种触发入口

| 入口 | 谁触发 | 代表技能 | 说明 |
|---|---|---|---|
| **① 敌人靠近 / 踩入** | 敌人 | 绝大多数陷阱本体 | 官方关键词：Trap 可由 **Close by enemies** 触发（依陷阱类型）；Hazard 定义为「被敌人 traverse 时销毁并结算」。**触发半径各技能未公布，爆炸半径 ≠ 触发半径，禁止互推** |
| **② 手动 Detonate** | 玩家 | `Detonate`（9 阶） | 一次触发**全部已放置陷阱**，按**放置顺序**结算，带额外伤害与范围（抓取到 **26% more AoE**）；从潜行中使用时全部算 **Ambushing** 并获得 Darkness 加成 |
| **③ 定时到时** | 计时器 | Cluster 炸弹、Poison 毒云后的二次爆炸等 | 见「Detonation Time」：时间到即爆，**不受持续时间词缀影响** |
| **④ Detonator 接触** | 引爆类技能/效果 | Poison Trap 云、Pestilent Volley 毒云 | 毒云被 Detonator 技能或 **Ignited Ground（被点燃地面）** 触及时爆炸 |
| **⑤ 图腾脉冲** | Izaro's Prototype | 渗透者专用（见 9.5） | 图腾静止持有危险物，每 2.5 秒脉冲「引爆（30% less 伤害）+ 重新武装」 |

#### 入口②细节：Detonate（手动总引爆）

| 项目 | 数值 |
|---|---|
| 阶级 / 需求 | Tier 9 / 31 级 / 需 **Trap** 武器 |
| 效果 | 触发**全部已放置陷阱**，按**放置顺序**逐个引爆，并带来更多伤害与范围 |
| 已量化加成 | 被 Detonate 触发的陷阱 **26% more 效果范围** |
| 潜行联动 | 从 **Stealth** 使用时，所有引爆都计为 **Ambushing**，并获得 Darkness 伤害加成 |
| 孔位 | **Has no Sockets**（不能镶辅助宝石） |

**布雷顺序的操作含义**：

```
放置顺序 = 引爆顺序
例：先放 Poison Trap（毒云） → 再放 Fire Trap（火焰 Detonator）
    → Detonate：先出毒云，后续火焰引爆时可能连环（同一次施放内能否连锁，见 9.7 未知项）
```

建议把**前置型陷阱（毒云、控制）先放，爆发型（Fire/Cluster）后放**，让总引爆按这个顺序走。

#### 入口③细节：Detonation Time 与持续时间是两回事

官方关键词原文：

> `Skills with a Detonation Time Detonate once this time has elapsed. This time is not affected by duration modifiers.`

| 概念 | 受持续时间词缀影响？ | 例 |
|---|---|---|
| **Detonation Time**（引爆计时） | ❌ 不受影响 | Cluster Trap 炸弹 **2 秒**、Pestilent Volley 刀 **0.6 秒** |
| **Hazard Duration**（危险物持续） | ✅ 随武装期倒数 | Poison Trap 毒云持续 **8 秒**、Ice Shards 持续 **10 秒**（1.0 由无限改为 10s） |

> **实战区别**：堆持续时间词缀能让毒云挂更久，但**不会**让 Cluster 炸弹晚 2 秒爆，也不会让引爆倒计时变慢。

---

### 9.3 各陷阱逐个的触发方式

> 爆炸半径是**效果范围**，不是触发半径。触发半径官方未逐个公布。

| 陷阱 | 本体触发 | 二次 / 连锁触发 | 效果半径 |
|---|---|---|---|
| **Shrapnel Trap** | **手动型**（抓取标注 `Detonation Type: Manual`） | 命中时 **3 次穿刺**（250% more 穿刺幅度是 Cluster 的数值，此技能为 **200% more**） | 1.8 米 |
| **Fire Trap** | 敌人触发 | 自身带 **Detonator** 标签：可引爆毒云等可燃物 | 2.4 米 |
| **Poison Trap** | 敌人触发 → 喷出毒云（不直接 Hit，改为施加**坏死性中毒**） | 毒云被 **Detonator 技能或 Ignited Ground** 触及时爆炸；毒云每秒 +10% 半径（上限 +40%） | 云 1.6 米 / 持续 8 秒 |
| **Cluster Trap** | 敌人触发 → 发射 **15 个**环形炸弹投射物 | 炸弹在 **Detonation Time 2 秒**后爆炸，**或被 Detonated 提前引爆**；本体与炸弹爆炸都施加穿刺 | 本体 2.4 米 / 炸弹 1.2 米 |
| **Freezing Trap** | 敌人触发 → 冰爆 + 一连串小爆炸 | **抽取目标的 Impale 时触发 Ice Fragment 飞出并延时爆炸**；且「额外抽取 1 层穿刺」 | 本体见技能描述 |
| **Concussive Trap** | 敌人触发 → 冲击波（500% more 眩晕累积、击退） | 命中**冰冻**目标时碎冰爆炸；命中**点燃**目标时以 Ignited Ground 形式 Spread 点燃；**扩张区域内毒云** | 见技能描述 |
| **Electrocution Trap** | 敌人触发 → 电击并 **Electrocute** | 命中目标身上的 **Impale 被 Electrified**：额外闪电伤害，抽取时同时 Electrocute | 2.4 米 |
| **Null Trap** | 敌人触发 → 混沌爆炸（471%） | 对每个命中目标触发 **Engulf in Darkness**（6 秒；死亡或被定身时爆炸，留 Remnant +5 Darkness；对其施加穿刺再 +1 Darkness） | 3.2 米 |

**阅读要点**：

- **本体触发**几乎全是「敌人靠近/踩入（①）」——只有 Shrapnel 是手动型。
- 真正的复杂度在**二次触发**：Poison→Detonator、Cluster→定时炸弹、Freezing→抽穿刺碎片、Electrocution→穿刺电化、Null→Engulf。
- 带 **Detonator 标签**的：`Fire Trap`、`Poison Trap`（自身云可被引爆）、`Detonate` 技能本身。`Leave No Trace`（渗透者分支）还能把**非持续范围火焰技能**变成 Detonator（见渗透者升华树文档）。

---

### 9.4 Rearm（重新武装）：触发后可能「复活」

| 辅助 | 阶级 | 1.0 数值 |
|---|---|---|
| **Rearm I** | Tier 1（原 Tier 3） | **25% Surpassing Chance**（原 20%）触发后重新武装 |
| **Rearm II** | Tier 2 | **35% Surpassing Chance**（原 30%） |

**Surpassing Chance 的含义**（官方关键词）：几率可超过 100%，每满 100% 必定发生一次，余数再按普通几率判定。
即 **125% = 必定 1 次 + 25% 再来一次**。同一技能同类辅助一般只能插一个，勿假设 I+II 可叠加在同一技能上。

**Rearm 的完整流程**：

```
触发结算 → 按 Surpassing Chance 判定
         ├─ 未中：危险物销毁
         └─ 中：短暂延迟后重新武装
               → 必须重新走一遍装填期（不可跳过）
               → 武装完成后才能再次被触发
```

| 陷阱类型 | Rearm 后行为 |
|---|---|
| **敌人触发型**（Fire / Poison 本体等） | 重新装填 → 等敌人再次靠近 → 再次触发。**不消耗新的冷却充能**（陷阱已投出，只是复活） |
| **定时到时型** | **持续时间不重置**（规则④）：一重新武装就立刻到时触发。循环周期 ≈ 装填时间，接近连发 |
| **Cluster 炸弹** | 炸的是投射物本体；Rearm 针对的是**陷阱本体**，炸弹不会因 Rearm 复活（投射物已爆即消失） |

> ⚠️ **注意**：Rearm 不退还投掷时消耗的冷却充能。充能仍按第四节的规则随时间恢复。

---

### 9.5 Izaro's Prototype：渗透者的「状态机接管者」

这是升华授予的图腾技能（来源：升华树 `The Grand Heist` 三选一之二）。

| 项目 | 数值 |
|---|---|
| 类型 | Totem（AoE, Duration, Nova），Lv 18，78 魔力 |
| 图腾持续 | **10 秒**，上限 **1 个** |
| 脉冲半径 | **4 米** |
| 脉冲频率 | **每 2.5 秒一次**（1.0.0 官方 JSON `42151` 终版；早期预告图为 2 秒） |
| **引爆伤害修正** | **被引爆 Hazards 造成 `30% less Damage`**（1.0.0 JSON 新增） |
| 图腾抗性 | **+55% 全元素抗性**、**+25% 混沌抗性** |
| 频率修正 | **Cooldown Recovery Rate 词缀同样作用于脉冲频率**（含 `Expert Planning` 支线 38% CDR → **~1.81 秒**） |
| 品质 | +0-2 秒图腾持续时间 |

**技能描述原文要点**：

> 将你的 Hazards 保持在**静止状态（stasis）**，防止其被敌人 Triggered；周期性释放 Pulse，**引爆并 Rearming** 这些 Hazards。

**它如何改写 9.1 的生命周期**：

| 环节 | 无图腾 | 有 Izaro 图腾 |
|---|---|---|
| 装填后 | 敌人一靠近就触发，可能浪费在小怪身上 | 图腾**静止持有**，敌人无法触发 |
| 结算时机 | 敌人决定 | **图腾每 2.5 秒脉冲**决定（吃 CDR 加速） |
| 结算后 | 默认销毁（除非 Rearm 概率） | 脉冲**同时引爆（30% less 伤害）并重新武装** |
| 周期 | 受敌人走位限制 | 受**脉冲频率**限制（吃 CDR） |

> **这不是「绕过四条规则」**，而是图腾技能自带的一套循环定义：它把「敌人触发」替换为「图腾脉冲触发」。
> 定时型危险物在该循环下的持续时间处理，官方未单独说明（见 9.7）。

**与 Dart Traps 的联动**：升华节点 `Target: The Lord's Labyrinth` 使「任一 Hazard 引爆时触发 Dart Traps」（1.0.0 JSON 终版为 **0.30s / 6 次**，`Expert Planning` 后 **7 次**，Lv 18 120% 攻击伤害，4 发环形飞镖，中毒+致残）。
图腾每 2.5 秒（吃 CDR 加速）制造一次引爆事件 → 每轮脉冲可喂 Dart Traps 一轮齐射。

---

### 9.6 两个「延迟触发」辅助（目的相反，别混）

| 辅助 | 效果 | 用途 |
|---|---|---|
| **Controlled Hazard**（Support Tier 4） | 危险物创建后 **3 秒内不能被触发** | 把陷阱「冻」在原地，等 Boss 或怪群到位再放行；防提前被小怪踩掉 |
| **Delayed Reaction**（Support Tier 4） | 危险物**只能在创建瞬间或持续时间结束时**触发，持续大幅降低、伤害提高；1.0 新增：**无持续时间的危险物获得 2 秒基础持续** | 把靠近触发型改成**定时炸弹**（近似）；Conductive Runes 已于 1.0 修复为正确受其持续时间修正影响 |

> **Controlled Hazard vs Delayed Reaction**：
> - 前者是「**装填后再多锁 3 秒**」——锁定期内谁踩都不响，锁定期后恢复正常靠近触发。
> - 后者是「**只准在头尾两个时刻响**」——中间时段敌人踩过也不触发，只能等结束（或创建瞬间）。
> - 两者不要在同一技能上预期叠加成「更精确的定时器」——锁定期与持续时间是否并发倒数，官方未公布（见 9.7）。

**Conductive Runes 的装填参考**（非陷阱物品，但同为 Hazard，助于理解装填概念）：
- 描述：消耗 Runic Ward 在前方锥形区域生成，**装填一段时间后**，敌人踩上才激活并施加 Electrocution buildup。
- 品质每 1% 同时减少装填时间与引爆时间各 5ms（20% 品质共 -100ms）。

---

### 9.7 未知项（不要臆测）

| 问题 | 状态 |
|---|---|
| 各陷阱本体的**触发半径**（敌人多近算触发） | 官方未逐个公布；爆炸半径不能当触发半径 |
| 各陷阱的**装填时间**基准值 | 未公布（仅 Conductive Runes 有品质修正可反推） |
| Controlled Hazard 的 3 秒锁定期内，持续时间是否倒数 | 未公布 |
| Izaro 静止状态下，定时型危险物的持续时间是否暂停 | 未公布 |
| 一次 `Detonate` 内，先触发的 Poison Trap 毒云能否被同次后续引爆 | 顺序机制存在，但同次连锁未确认 |
| Shrapnel Trap「手动」指再点技能键还是只能用 Detonate | 抓取标注 Manual，未给出操作定义 |
| Rearm 的「short duration」延迟具体秒数 | 官方只写 a short duration |

---

## 十、实战结论

### 陷阱充能的「三条腿」

```
1. 基底隐性 —— Incense Trap (20-30%)   ← 唯一，且是低物等基底
2. 升华/技能 —— Expert Planning (+1 充能) + Contingency Plan (刷新 +36%)
3. 装备词缀 —— 珠宝 / Heart 的全局 CDR
```

### 具体建议

| 目标 | 做法 |
|---|---|
| **最大化充能循环** | Incense Trap 基底 + 珠宝 CDR + Cooldown Recovery 辅助 |
| **最大化爆发上限** | Expert Planning（+1）+ Shrapnel Trap（已是 4 充能）→ 5 充能；<br>再加 Second Wind → 6 充能（但冷却变慢，注意别反向拖累） |
| **Boss 战准备窗口** | Contingency Plan 开 → 全部陷阱充能刷新 → 一次性铺满 |
| **免冷却应急** | Scrap Collector 攒 3 层 Ordnance，可连绕 3 次冷却 |

### 两个必须知道的坑

> ⚠️ **坑 1：陷阱占用双手武器槽**
> 装陷阱 = 不能用盾 / 副手 / 主手武器。与格挡流、双持流、法杖施法流直接冲突。

> ⚠️ **坑 2：陷阱词缀的 CDR 是「局部」的**
> `increased Cooldown Recovery Rate for throwing Traps` **只作用于投掷陷阱**。
> 它不帮药水、不帮位移、不帮其他技能。想全局加速只能靠珠宝 / Heart 的 `GlobalCooldownRecovery`。

---

## 十一、数据可信度

| 数据 | 来源 | 置信度 |
|---|---|---|
| 陷阱 = 双手武器（TrapTool） | poe2brain 1.0.0 关键词页 + 基底数据 | **高** |
| 13 个基底的掉落等级 | poe2brain `inspect_base` | **高** |
| Incense Trap 充能隐性 (20-30%) | poe2brain `inspect_base` | **高** |
| 各陷阱技能冷却与充能数 | poe2db 1.0.0 抓取 | **中高**（新技能未进 gamedata） |
| CDR 公式（100% = 减半） | poe2brain 关键词页（官方定义） | **高** |
| Cooldown Recovery I/II 数值 | PN 原文 | **高** |
| Expert Planning（+1 充能 / 30% CDR） | 官方升华树说明 | **高** |
| **Second Wind I/II/III（+1 Cooldown Use）** | poe2brain 实测（1.0.0 宝石） | **高** |
| Second Wind 的冷却速度惩罚具体数值 | 数据字段为 `base_cooldown_speed_+%_final` 负值，幅度需游戏内确认 | **中** |
| Contingency Plan / Scrap Collector 数值 | poe2db 1.0.0 抓取 | **中高** |
| **Hazard 四条新规（装填/倒数/计装填/不重置）** | **1.0 PN 原文逐字** | **高** |
| **Trap 关键词（手动/敌人靠近二分）** | poe2brain 1.0.0 关键词页 | **高** |
| **Detonation Time 不受持续时间词缀影响** | poe2brain 1.0.0 关键词页 | **高** |
| Rearm I/II（25%/35% Surpassing） | 1.0 PN 原文 | **高** |
| Delayed Reaction 1.0 新增（无持续→2 秒基础） | 1.0 PN 原文 | **高** |
| Controlled Hazard（3 秒禁触发） | poe2brain 1.0.0 宝石描述 | **高** |
| Detonate 按放置顺序 / 潜行伏击 | poe2db 1.0.0 抓取 | **中高**（新技能未进 gamedata 详表） |
| **各陷阱触发半径 / 装填时间基准** | 未公布 | **无** |
| 陷阱武器词缀池（Trap Damage / +5 技能等级 / Trap Crit） | poe2brain `inspect_base` | **高** |
| `LocalTrapThrowSpeed7` 的文本为 "TBD" | poe2brain（字段缺失） | **低** |

> ⚠️ **PoB2 限制**：本地 PoB2 引擎树仍为 `0_5`（`pob2_tree_lag`），陷阱相关计算未经 PoB2 验证。
> **陷阱技能本身尚未进 1.0.0 gamedata**，其冷却/充能数值来自 poe2db 抓取，需游戏内最终确认。

---

## 十二、未解问题

| 问题 | 状态 |
|---|---|
| `LocalTrapThrowSpeed7`（投掷速度 T1）的具体数值 | 数据字段为空（"TBD"），需游戏内看 |
| 各陷阱基底之间除了隐性还有无其他差异 | `properties` 只返回图标路径，未见攻速/伤害差异 |
| 「投掷速度」是否影响充能消耗节奏 | 推测只影响投掷动作速度，不影响冷却，需验证 |
| **Second Wind 能否支持陷阱技能** | 描述称支持「有冷却的非瞬发技能」，陷阱符合；但数据 `compatible_gems` 未列陷阱（陷阱未进 gamedata），需游戏内确认 |
| 各陷阱触发半径 / 装填时间基准值 | 官方未逐个公布，见第九章 9.7 节 |
| Second Wind 品质的负冷却速度是「惩罚」还是「减少惩罚」 | 字段为 20% 品质时 -50/-40，方向需确认 |
| Trap 是否能被 Weapon Set 2 的第二把陷阱替换 | 双手武器，理论可分别装备两把，需验证 |
