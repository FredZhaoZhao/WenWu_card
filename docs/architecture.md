# 整体架构概览 v0.1（骨架版）

> **项目**：WenWu_card  
> **版本**：v0.1 — 骨架版架构  
> **上游依赖**：`scoring-spec.md`（计分流水线 + 钩子事件）+ `jokers-design.md`（小丑接口 + 阵营 API + 羁绊系统）+ `design-notes.md §1.6`（骨架版定义）  
> **下游**：Codex 据此创建 Unity 项目 + 文件夹 + asmdef（Task 0.2.1 / 0.2.2）

---

## §1 文档概述

### 1.1 本文档负责什么

- **模块图**：把代码切成 12 个职责清晰的模块，每个模块的负责 / 不负责清单
- **命名空间方案**：`WenWu.<Module>` 根命名空间，子模块层次
- **Unity 项目文件夹结构**：可直接照着 `mkdir` 的具体目录树
- **asmdef 依赖图**：编译单元 + 依赖关系（必须无环 DAG）
- **关键类签名**（伪代码，**非真实 C# 代码**）：数据类、计分引擎、EventBus、ScriptableObject 类型
- **ScriptableObject 资产类型清单**：每种 SO 字段定义 + 关系
- **关键 API 接口约定**：`HasAllyFaction`、`BondDefinition` 等跨模块 API

### 1.2 本文档**不**负责什么

- **真实 C# 代码** —— 留给 Codex 在 Phase 1+ 实现
- **具体效果脚本**（如张飞·猛攻的 effect.cs）—— 那是数据 + 极小代码量，Codex Phase 3 任务
- **UI 视觉设计**（颜色 / 排版 / 动画）—— Phase 6
- **平衡数值** —— 已在上游文档明确为占位
- **超出骨架版范围的内容**（如商店、券、特殊事件）—— 接口可预留但不实装

### 1.3 阅读路径

| 读者 | 推荐阅读顺序 |
|------|------------|
| **Codex（实装者）** | §4 文件夹结构 → §5 asmdef 依赖图 → §6 关键类签名 → §10 SO 资产类型 |
| **审查者** | §2 模块图 → §3 命名空间 → §11 事件总表 |
| **后期扩充者** | §10 SO 资产类型 → §12 EA 扩充接口预留点 |

### 1.4 上游文档引用对照

| 本文档引用 | 上游位置 |
|----------|---------|
| 8 阶段流水线 | `scoring-spec.md §3` |
| 12 事件总表 | `scoring-spec.md §3 附` |
| 8 小丑模板 T1-T8 | `scoring-spec.md §4.6` |
| 阵营 API（`HasAllyFaction`）| `jokers-design.md §5.4` |
| 羁绊接口（`BondDefinition`）| `jokers-design.md §4.4` |
| 骨架版内容矩阵 | `design-notes.md §1.6` |
| 机制 / 主题分离 | `design-notes.md §1.3` |
| 数值占位调整指南 | `jokers-design.md §8.3` |

---

## §2 模块图

### 2.1 高层模块拓扑

```
                    ┌───────────────┐
                    │  WenWu.Core   │ (枚举 / 工具 / RNG / 无依赖)
                    └───────┬───────┘
                            │
                ┌───────────┴───────────┐
                ▼                       ▼
        ┌──────────────┐         ┌──────────────┐
        │ WenWu.Cards  │         │ WenWu.Theme  │ (机制 / 主题分离)
        └──────┬───────┘         └──────────────┘
               │
               ▼
        ┌──────────────────────┐
        │   WenWu.Scoring      │ (8 阶段流水线 + EventBus + GameState 核心)
        └──────┬───────────────┘
               │
               ▼
        ┌──────────────┐
        │ WenWu.Jokers │ (含 Lord 子类型 + Effect 脚本基类)
        └──┬──────┬────┘
           │      │
     ┌─────┘      └─────┐
     ▼                  ▼
 ┌─────────┐      ┌──────────┐
 │ Bonds   │      │ Factions │ (HasAllyFaction + 6.2 协同 Resolver)
 └────┬────┘      └─────┬────┘
      │                 │
      └────┬───────┬────┘
           ▼       ▼
        ┌─────────────┐    ┌────────────┐
        │ WenWu.Run   │ ◀──│ Sutras     │ (兵法书 三分类)
        └──────┬──────┘    └────────────┘
               │
        ┌──────┴──────┐
        ▼             ▼
  ┌──────────┐   ┌──────────┐
  │ GameLoop │   │   UI     │
  └──────────┘   └──────────┘
                       ▲
                       │
                  ┌────┴─────┐
                  │  Theme   │
                  └──────────┘
```

### 2.2 12 个模块的"负责 / 不负责"清单

#### M1. `WenWu.Core`
- **负责**：项目级枚举（`Faction` / `Rank` / `Suit` / `HandType` / `Rarity`）；通用工具（RNG 接口、Math 扩展、日志）；常量
- **不负责**：任何游戏逻辑、任何 Unity-specific 依赖（应可 unit test 独立运行）
- **依赖**：无（最底层）

#### M2. `WenWu.Cards`
- **负责**：`Card` / `Deck` / `Hand` 数据类；增强（Enhancement）/ 封蜡（Seal）数据 + 触发钩子声明；`HandTypeIdentifier` 12 牌型识别
- **不负责**：计分（属于 Scoring）；卡牌渲染（属于 UI）；卡牌购买逻辑（属于 Run / GameLoop）
- **依赖**：`Core`

#### M3. `WenWu.Scoring`
- **负责**：`ScoringPipeline`（8 阶段 dispatcher）；`ScoringContext`（per-hand 状态）；`EventBus`（12 事件订阅 / 派发）；`GameState`（Run 级别 Chips / Mult / Score 共享）
- **不负责**：具体小丑 / 主公 / 羁绊效果实现（订阅者是别人）
- **依赖**：`Core`、`Cards`

#### M4. `WenWu.Jokers`
- **负责**：`JokerDefinition`（SO）+ `JokerInstance`（runtime）；`JokerEffect` 脚本基类（订阅 EventBus）；Lord 子类型（`LordDefinition` / `LordInstance`，含 last 触发顺序逻辑）；骨架版 5 张具体 effect 脚本
- **不负责**：阵营协同公式（属于 Factions）；羁绊检测（属于 Bonds）
- **依赖**：`Core`、`Cards`、`Scoring`

#### M5. `WenWu.Bonds`
- **负责**：`BondDefinition`（SO）；`BondManager`（槽位管理 + 实时检测）；Stage 6.3 派发；骨架版桃园 SO 实例
- **不负责**：单个小丑的阵营字段读取（属于 Factions / Jokers）
- **依赖**：`Core`、`Jokers`

#### M6. `WenWu.Factions`
- **负责**：`HasAllyFaction` API；`FactionSynergyResolver`（Stage 6.2）；阵营 enum 扩展（如 UI 主题色映射在 Theme）
- **不负责**：Joker 字段本身（在 JokerDefinition 中）；阵营冲突 API（暂不实装，骨架版无）
- **依赖**：`Core`、`Jokers`

#### M7. `WenWu.Sutras`
- **负责**：兵法书三分类（`WenTaoDefinition` / `WuLueDefinition` / `QiMenDefinition`，均为 SO）；使用效果（订阅 Stage 0 / 出牌前操作）；骨架版 5 张兵法书 SO 实例
- **不负责**：商店 / 背包 UI（属于 UI）
- **依赖**：`Core`、`Cards`、`Scoring`

#### M8. `WenWu.Run`
- **负责**：`RunState`（牌组、手牌、小丑槽、主公、羁绊激活、商店、当前 Blind/Ante、金钱、回合数）；Run 持久化（save / load）
- **不负责**：Blind 进阶逻辑（属于 GameLoop）；战斗结算（属于 Scoring）
- **依赖**：所有内容模块（Cards / Scoring / Jokers / Bonds / Factions / Sutras）

#### M9. `WenWu.GameLoop`
- **负责**：`BlindManager` / `AnteManager` / `TurnManager`；出牌 / 弃牌 / 摸牌循环；Blind 进阶判定；Boss Blind 限制应用
- **不负责**：UI 交互（属于 UI）；具体计分（属于 Scoring）
- **依赖**：`Run`、所有内容模块

#### M10. `WenWu.UI`
- **负责**：所有界面（牌桌、商店、Run 概览、结算面板）；动画播放接入；玩家输入路由
- **不负责**：业务逻辑（应只调用 GameLoop / Run 的 API）；主题相关字符串 / 颜色（从 Theme 读取）
- **依赖**：`Run`、`Theme`、`GameLoop`

#### M11. `WenWu.Theme`
- **负责**：主题包（`ThemePackage` SO，含字符串映射 + 颜色映射 + 图片引用）；当前主题切换；`design-notes.md §1.3` 机制 / 主题分离落地
- **不负责**：任何游戏逻辑
- **依赖**：`Core` only（**严格无业务依赖**，DLC-ready）

#### M12. `WenWu.Tests`
- **负责**：NUnit 测试（含 `scoring-spec.md §7` 三个手算示例的自动化测试）；EditMode 集成测试
- **不负责**：PlayMode 测试（Phase 6 再加）
- **依赖**：所有上述模块

---

## §3 命名空间方案

### 3.1 根命名空间

- **`WenWu`** —— 项目所有代码必在此根下
- **`WenWu_card`** 是 Unity ProductName（项目名），**不**作为代码命名空间使用

### 3.2 模块命名空间

| 模块 | 命名空间 | 子命名空间示例 |
|------|---------|---------------|
| Core | `WenWu.Core` | `WenWu.Core.Enums` / `WenWu.Core.Util` |
| Cards | `WenWu.Cards` | `WenWu.Cards.Enhancements` / `WenWu.Cards.Seals` |
| Scoring | `WenWu.Scoring` | `WenWu.Scoring.Events` / `WenWu.Scoring.Stages` |
| Jokers | `WenWu.Jokers` | `WenWu.Jokers.Lord` / `WenWu.Jokers.Effects` |
| Bonds | `WenWu.Bonds` | —— |
| Factions | `WenWu.Factions` | —— |
| Sutras | `WenWu.Sutras` | `WenWu.Sutras.WenTao` / `WenWu.Sutras.WuLue` / `WenWu.Sutras.QiMen` |
| Run | `WenWu.Run` | —— |
| GameLoop | `WenWu.GameLoop` | `WenWu.GameLoop.Blinds` / `WenWu.GameLoop.Turns` |
| UI | `WenWu.UI` | `WenWu.UI.Battle` / `WenWu.UI.Shop` |
| Theme | `WenWu.Theme` | —— |
| Tests | `WenWu.Tests` | `WenWu.Tests.Scoring` / `WenWu.Tests.Jokers` |

### 3.3 命名约定

- **PascalCase** —— 类型 / 方法 / 属性
- **camelCase** —— 字段（private）
- **SCREAMING_SNAKE_CASE** —— 常量
- **I 前缀** —— 接口（如 `IJokerEffect`）
- **SO 后缀允许但不强制** —— ScriptableObject 类（如 `JokerDefinition` 或 `JokerDefinitionSO` 均可，**项目内统一选一种**——建议 **不加 SO 后缀**，因为 ScriptableObject 性质已通过基类表明）

---

## §4 Unity 项目文件夹结构

### 4.1 完整目录树

```
WenWu_card/                          ← Unity 项目根（git 仓库根：E:\wen_wu\）
├── Assets/
│   ├── Scripts/                     ← 所有 C# 代码
│   │   ├── Core/
│   │   │   ├── WenWu.Core.asmdef
│   │   │   ├── Enums/
│   │   │   │   ├── Faction.cs
│   │   │   │   ├── Rank.cs
│   │   │   │   ├── Suit.cs
│   │   │   │   ├── HandType.cs
│   │   │   │   └── Rarity.cs
│   │   │   ├── Util/
│   │   │   │   ├── RngService.cs
│   │   │   │   └── (其他工具)
│   │   │   └── README.md
│   │   ├── Cards/
│   │   │   ├── WenWu.Cards.asmdef
│   │   │   ├── Card.cs
│   │   │   ├── Deck.cs
│   │   │   ├── Hand.cs
│   │   │   ├── HandTypeIdentifier.cs
│   │   │   ├── Enhancements/
│   │   │   │   ├── EnhancementDefinition.cs
│   │   │   │   └── (8 种 SO 实例)
│   │   │   ├── Seals/
│   │   │   │   ├── SealDefinition.cs
│   │   │   │   └── (4 种 SO 实例)
│   │   │   └── README.md
│   │   ├── Scoring/
│   │   │   ├── WenWu.Scoring.asmdef
│   │   │   ├── ScoringPipeline.cs
│   │   │   ├── ScoringContext.cs
│   │   │   ├── GameState.cs
│   │   │   ├── Events/
│   │   │   │   ├── EventBus.cs
│   │   │   │   └── (12 个事件类型)
│   │   │   ├── Stages/
│   │   │   │   ├── Stage0_PreActions.cs ~ Stage8_PostCleanup.cs（8 个 stage handler）
│   │   │   └── README.md
│   │   ├── Jokers/
│   │   │   ├── WenWu.Jokers.asmdef
│   │   │   ├── JokerDefinition.cs
│   │   │   ├── JokerInstance.cs
│   │   │   ├── JokerEffect.cs       ← effect 基类
│   │   │   ├── Lord/
│   │   │   │   ├── LordDefinition.cs
│   │   │   │   └── LordInstance.cs
│   │   │   ├── Effects/             ← 骨架版 5 张 effect 脚本
│   │   │   │   ├── ZhangfeiCharge.cs
│   │   │   │   ├── GuanyuLoyalty.cs
│   │   │   │   ├── ZhugeliangStrategem.cs
│   │   │   │   ├── FazhengInitiativeArrogance.cs
│   │   │   │   └── LiubeiHumility.cs
│   │   │   └── README.md
│   │   ├── Bonds/
│   │   │   ├── WenWu.Bonds.asmdef
│   │   │   ├── BondDefinition.cs
│   │   │   ├── BondManager.cs
│   │   │   └── README.md
│   │   ├── Factions/
│   │   │   ├── WenWu.Factions.asmdef
│   │   │   ├── FactionApi.cs        ← HasAllyFaction
│   │   │   ├── FactionSynergyResolver.cs
│   │   │   └── README.md
│   │   ├── Sutras/
│   │   │   ├── WenWu.Sutras.asmdef
│   │   │   ├── SutraDefinitionBase.cs
│   │   │   ├── WenTao/
│   │   │   ├── WuLue/
│   │   │   ├── QiMen/
│   │   │   └── README.md
│   │   ├── Run/
│   │   │   ├── WenWu.Run.asmdef
│   │   │   ├── RunState.cs
│   │   │   ├── RunPersistence.cs
│   │   │   └── README.md
│   │   ├── GameLoop/
│   │   │   ├── WenWu.GameLoop.asmdef
│   │   │   ├── Blinds/
│   │   │   ├── Turns/
│   │   │   └── README.md
│   │   ├── UI/
│   │   │   ├── WenWu.UI.asmdef
│   │   │   ├── Battle/
│   │   │   ├── Shop/
│   │   │   ├── RunOverview/
│   │   │   └── README.md
│   │   ├── Theme/
│   │   │   ├── WenWu.Theme.asmdef
│   │   │   ├── ThemePackage.cs
│   │   │   ├── ThemeRegistry.cs
│   │   │   └── README.md
│   │   ├── Editor/
│   │   │   ├── WenWu.Editor.asmdef  ← Editor-only 工具
│   │   │   └── (SO 创建菜单 / 调试面板)
│   │   └── Tests/
│   │       ├── WenWu.Tests.asmdef   ← EditMode 测试
│   │       ├── Scoring/
│   │       │   ├── PipelineTests.cs ← scoring-spec.md §7 三例子作基线
│   │       │   └── HandTypeTests.cs
│   │       ├── Jokers/
│   │       └── Bonds/
│   ├── ScriptableObjects/           ← .asset 数据资源（与代码分离）
│   │   ├── Jokers/                  (5 张骨架小丑 + Phase 5+ 候选)
│   │   ├── Lords/                   (刘备 + Phase 5+ 候选主公)
│   │   ├── Bonds/                   (桃园 + Phase 5+ 候选)
│   │   ├── Enhancements/            (2 种骨架 + 6 种 Phase 5+)
│   │   ├── Seals/                   (1 种骨架 + 3 种 Phase 5+)
│   │   ├── Sutras/                  (骨架 5 张 + Phase 5+)
│   │   ├── Themes/                  (三国主题包 + DLC 主题预留)
│   │   └── Blinds/                  (1 个骨架 Boss + Phase 5+ 候选)
│   ├── Prefabs/
│   │   ├── Card.prefab
│   │   ├── JokerCard.prefab
│   │   ├── UI/
│   │   └── VFX/                     (Phase 6)
│   ├── Scenes/
│   │   └── Main.unity
│   ├── Sprites/                     (占位资源 + Phase 6 终版)
│   ├── Audio/                       (Phase 6)
│   └── Resources/                   (运行时动态加载用)
├── Packages/
├── ProjectSettings/
├── .gitignore                       ← Unity 模板
├── .gitattributes
├── README.md
├── CLAUDE.md                        ← AI 入口文件（已存在）
└── docs/                            ← 设计文档（已存在）
    ├── BUILD_PLAN.md
    ├── design-notes.md
    ├── scoring-spec.md
    ├── jokers-design.md
    └── architecture.md              ← 本文档
```

### 4.2 关键文件夹的约定

- **每个 `Scripts/<Module>/` 必须有 `README.md`** —— 一句话说明该模块负责什么，链接到本文档 §2 的对应条目
- **`ScriptableObjects/` 与 `Scripts/` 分离** —— 数据与代码物理隔离，便于内容设计者（未来的策划角色）独立编辑 SO 而不碰代码
- **`Resources/` 只放运行时动态加载内容**（如本地化字符串）—— 大部分 SO 用 AssetReference / 直接引用，避免 Resources 全量加载
- **`Tests/` 在 `Scripts/` 下而非项目根** —— 因为测试代码也是代码，配 `WenWu.Tests.asmdef`

---

## §5 asmdef 依赖图

### 5.1 编译单元 DAG

```
                    Core
                     │
        ┌────────────┼────────────┐
        ▼            ▼            ▼
      Cards        Theme       Editor (Editor-only)
        │            │
        ▼            │
     Scoring         │
        │            │
        ▼            │
      Jokers         │
        │            │
   ┌────┴────┐       │
   ▼         ▼       │
 Bonds   Factions    │
        │            │
        └────┬───────┤
             ▼       │
          Sutras     │
             │       │
             ▼       │
            Run      │
             │       │
        ┌────┴────┐  │
        ▼         ▼  │
    GameLoop      UI ──── (UI 依赖 Theme)
             
        Tests (EditMode-only，依赖以上全部)
```

### 5.2 每个 asmdef 的依赖列表

| asmdef | 依赖 (`references`) | `includePlatforms` | `excludePlatforms` |
|--------|--------------------|--------------------|---------------------|
| WenWu.Core | （空）| 全平台 | 无 |
| WenWu.Cards | Core | 全平台 | 无 |
| WenWu.Scoring | Core, Cards | 全平台 | 无 |
| WenWu.Jokers | Core, Cards, Scoring | 全平台 | 无 |
| WenWu.Bonds | Core, Jokers | 全平台 | 无 |
| WenWu.Factions | Core, Jokers | 全平台 | 无 |
| WenWu.Sutras | Core, Cards, Scoring | 全平台 | 无 |
| WenWu.Run | Core, Cards, Scoring, Jokers, Bonds, Factions, Sutras | 全平台 | 无 |
| WenWu.GameLoop | Run | 全平台 | 无 |
| WenWu.UI | Run, GameLoop, Theme | 全平台 | 无 |
| WenWu.Theme | Core | 全平台 | 无 |
| WenWu.Editor | Core, Cards, Scoring, Jokers, Bonds, Factions, Sutras, Run, Theme | **仅 Editor** | 全 build 平台 |
| WenWu.Tests | 全部 | **仅 Editor** | 全 build 平台 |

### 5.3 依赖规则

#### 强制 DAG（无环）
若任何 PR 引入循环依赖（A → B → A），**编译会失败**——asmdef 自动报错。这是设计护栏，**不要在 .csproj 手动绕过**。

#### 严禁 UI 反向依赖业务模块
- **正确**：`UI` 调用 `GameLoop`、`Run`
- **错误**：`Run` 调用 `UI`（业务模块不知道 UI 存在）
- **如何让业务通知 UI**：通过 EventBus 派发事件，UI 订阅事件（**反向控制**）

#### Theme 隔离
- **Theme 只依赖 Core**——这是 DLC-ready 的关键约束（`design-notes.md §1.3`）
- 业务模块 **不允许直接引用 Theme**——通过 `ThemeRegistry` 单例查字符串

#### Tests 例外
- `WenWu.Tests` 是唯一允许依赖所有业务模块的 asmdef
- 但 Tests **不会被打包到 build**（excludePlatforms 设置）

### 5.4 验证清单

实装 Phase 0.2 时验证：

- [ ] 12 个 asmdef 文件存在且字段 `name` 与文件名一致
- [ ] 依赖关系按 §5.2 表配置
- [ ] `Editor` / `Tests` 的 `includePlatforms` 仅含 Editor
- [ ] Unity Console 在 fresh 打开时**无 error**
- [ ] 故意写一个循环依赖 → 应当编译失败（验证 DAG 约束生效）

---

## §6 关键数据类签名

> **重要**：本节签名全部为**伪代码**，作为契约 / 意图说明。Codex 在 Phase 1+ 实装时**字段名 / 类型保持一致**，但 **getter / setter / 验证逻辑可按 C# 习惯展开**。任何字段层面的偏离需通知 Claude。

### 6.1 状态分层澄清（修正 §2 M3 的歧义）

`§2.2 M3 Scoring` 提到的"GameState"实际拆分为**两个独立类型**——避免混淆：

| 类型 | 模块 | 生命周期 | 持有什么 |
|------|------|---------|---------|
| **`ScoringContext`** | `WenWu.Scoring` | **per-hand**（每次出牌创建一次，结算后丢弃）| `chips` / `mult` / 当前牌型 / 当前计分牌列表 |
| **`RunState`** | `WenWu.Run` | **per-Run**（整个 Run 持久）| `deck` / `hand` / `jokers` / `lord` / `bonds` / `currentBlind` / `currentAnte` / `money` / 累计 `score` |

**关系**：ScoringPipeline 执行时接收 `RunState` 作输入，创建 `ScoringContext` 作工作区，**结算完成后把 final score 累计回 `RunState.runningScore`**。

### 6.2 `Card`（`WenWu.Cards`）

```csharp
public class Card
{
    public string Id { get; }              // Run 内唯一 ID（用于 tracking / 触发记录）
    public Rank Rank { get; set; }         // 2-Ace（含 J/Q/K/A）
    public Suit Suit { get; set; }         // Spade / Heart / Diamond / Club
    public EnhancementDefinition Enhancement { get; set; }  // 可空（无增强）
    public SealDefinition Seal { get; set; }                // 可空（无封蜡）

    // 计算 rank → Chips 映射（scoring-spec.md §2 表）
    public int GetRankChips();

    // 用于 Stage 2 牌型识别 —— Wild 增强时返回"任意 suit 视为最强匹配"语义
    // 实际实现：返回 Suit? null = wild，由 HandTypeIdentifier 处理
    public Suit? GetSuitForMatching();
}
```

### 6.3 `Deck` / `Hand` / `PlayedHand`（`WenWu.Cards`）

```csharp
public class Deck
{
    public IReadOnlyList<Card> Cards { get; }   // 当前剩余牌
    public int RemainingCount => Cards.Count;

    public void Shuffle(IRngService rng);       // 用注入的 RNG，可复现
    public List<Card> DrawN(int n);             // 从顶抽 n 张
    public void Remove(Card card);              // 销毁（如 Glass 25% 概率销毁）
}

public class Hand
{
    public IReadOnlyList<Card> Cards { get; }
    public int Capacity { get; }                // 默认 8

    public void Add(Card card);
    public void Discard(IList<Card> cards);
    public bool IsFull => Cards.Count >= Capacity;
}

public class PlayedHand
{
    public IReadOnlyList<Card> PlayedCards { get; }      // 玩家出的全部（1-5 张）
    public IReadOnlyList<Card> ScoringCards { get; set; }  // Stage 2 后填充
    public HandType HandType { get; set; }                // Stage 2 后填充

    public PlayedHand(IList<Card> played);
}
```

### 6.4 `ScoringContext`（`WenWu.Scoring`）

```csharp
public class ScoringContext
{
    // 计分核心数值（流水线中持续被修改）
    public int Chips { get; set; }
    public float Mult { get; set; }

    // 当前出牌
    public PlayedHand PlayedHand { get; }

    // 当前 Run 状态（只读引用，但流水线**不**直接改 RunState；
    // 例外：Stage 8 的金蜡发钱、Glass 销毁卡牌 —— 那时通过专用 API 调用）
    public RunState RunState { get; }

    // BOSS Blind 限制（Stage 2 应用）
    public BlindConstraints ActiveConstraints { get; }

    // 当前正在处理的卡（per-card 阶段用）
    public Card CurrentCard { get; set; }

    // RNG（per-Run 种子，本上下文内只读访问）
    public IRngService Rng { get; }
}
```

### 6.5 `RunState`（`WenWu.Run`）

```csharp
public class RunState
{
    // 牌组与手牌
    public Deck Deck { get; }
    public Hand Hand { get; }

    // 小丑系统
    public List<JokerInstance> Jokers { get; }    // 当前小丑槽（≤ 5）
    public LordInstance Lord { get; set; }        // 主公（独立槽，可空但骨架版始终非空）

    // 羁绊系统
    public List<BondDefinition> ActiveBonds { get; }   // 当前激活的羁绊（骨架版 ≤ 1）

    // 兵法书背包
    public List<SutraDefinition> SutraInventory { get; }

    // Run 进度
    public int CurrentAnte { get; set; }          // 骨架版只到 1
    public BlindDefinition CurrentBlind { get; set; }
    public int HandsRemaining { get; set; }
    public int DiscardsRemaining { get; set; }
    public int Money { get; set; }
    public long RunningScore { get; set; }        // 当前 Blind 累计得分

    // 随机种子
    public int RngSeed { get; }

    // 主题（DLC-ready）
    public string ActiveThemeId { get; }
}
```

### 6.6 `HandTypeIdentifier`（`WenWu.Cards`）

```csharp
public static class HandTypeIdentifier
{
    /// <summary>
    /// 从最多 5 张出牌中识别最强牌型 + 标记计分牌。
    /// 处理 Wild 增强（同一张 Wild 可被多次视为不同 suit 选最强匹配）。
    /// </summary>
    /// <returns>(handType, scoringCards) —— scoringCards 是参与牌型的卡 list，
    /// 含 Stone（不参与牌型但占槽位）</returns>
    public static (HandType, List<Card>) Identify(IList<Card> playedCards);
}
```

#### 关键算法说明（实装时参考 `scoring-spec.md §2 + §3.3`）

- 12 种牌型按强度从高到低尝试匹配，**返回第一个成功的**
- **Stone 卡不参与牌型识别**——但**保留**在 scoringCards 中以触发 Stage 4.1 替代规则
- **Wild 卡**：尝试匹配时视为任意 suit，选 hand-type 最强的配置

### 6.7 `RngService`（`WenWu.Core`）

```csharp
public interface IRngService
{
    int NextInt(int minInclusive, int maxExclusive);  // [min, max)
    float NextFloat();                                  // [0, 1)
    void Reseed(int seed);                              // Run 开始时调用
    int CallCount { get; }                              // 调用计数（用于复现 + 调试）
}

public class RngService : IRngService { /* System.Random 包装 */ }
```

**关键约束**：
- **整个 Run 共用 1 个 RngService 实例**（保证种子 + 调用序列可复现）
- **不允许在 effect 脚本里 `new Random()`**——必须通过 ScoringContext.Rng 访问
- **测试时**：`RngService` 可被 mock，注入确定性序列

---

## §7 ScoringPipeline 8 阶段类签名

### 7.1 主入口

```csharp
public class ScoringPipeline
{
    private readonly IEventBus _eventBus;
    private readonly List<IScoringStage> _stages;  // 8 个 stage handler，按顺序排列

    public ScoringPipeline(IEventBus eventBus, IEnumerable<IScoringStage> stages);

    /// <summary>
    /// 执行完整流水线。返回 Stage 7 的 final Score。
    /// 副作用：通过 RunState API 更新 Money / Deck（如 Glass 销毁、金蜡发钱）。
    /// </summary>
    public long Execute(PlayedHand played, RunState runState);
}
```

### 7.2 IScoringStage 接口

```csharp
public interface IScoringStage
{
    int Order { get; }     // 0..8（不允许跳号，不允许重复）
    string Name { get; }   // 调试日志用

    /// <summary>
    /// 执行本阶段。允许修改 context（chips / mult / scoring cards），
    /// 允许通过 RunState API 修改 Run 级状态（仅 Stage 8 这么做）。
    /// </summary>
    void Run(ScoringContext ctx);
}
```

### 7.3 8 个 Stage 类（一对一对应 `scoring-spec.md §3`）

| Stage 类 | Order | 主要职责 | 派发事件 |
|---------|-------|---------|---------|
| `Stage0_PreActions` | 0 | 出牌前自由操作（兵法书 / 限定技 / 主公技）| 无（玩家驱动）|
| `Stage1_HandLock` | 1 | 出牌确认 → 锁定 PlayedHand | `OnHandPlayed` |
| `Stage2_TypeAndConstraints` | 2 | 牌型识别 + Boss 限制应用 | `OnHandTypeIdentified` |
| `Stage3_BaseValues` | 3 | 设定初始 Chips / Mult | `OnBaseValueSet` |
| `Stage4_ScoringCards` | 4 | 计分牌循环（4.1 rank → 4.2 增强 → 4.3 joker+lord(last) → 4.4 封蜡）| per-card `OnCardScored` + `OnJokerTriggered` |
| `Stage5_HeldCards` | 5 | 持有牌循环 | per-card `OnCardHeld` |
| `Stage6_Independent` | 6 | 6.1 独立 → 6.2 阵营 → 6.3 羁绊 → 6.4 地形 → 6.5 短板 | `OnIndependent` + `OnFlawTriggered` |
| `Stage7_Finalize` | 7 | `score = Math.Floor(chips * mult)` | `OnScoreFinalized` |
| `Stage8_PostCleanup` | 8 | 金蜡发钱 / 蓝紫蜡造消耗品 / Glass 销毁判定 | `OnBlindCleared`（条件满足）或 `OnHandResolved` + `OnRoundEnd` |

### 7.4 Stage 4 的子流水线（关键复杂度点）

```csharp
public class Stage4_ScoringCards : IScoringStage
{
    public int Order => 4;

    public void Run(ScoringContext ctx)
    {
        foreach (var card in ctx.PlayedHand.ScoringCards)
        {
            ctx.CurrentCard = card;

            // 4.1 rank → chips（Stone 替代规则）
            ApplyRankChips(ctx);

            // 4.2 增强触发
            card.Enhancement?.OnStage4_2(ctx);

            // 4.3 jokers 左→右 → 主公 last
            foreach (var joker in ctx.RunState.Jokers)
                joker.Effect.OnCardScored(ctx);

            ctx.RunState.Lord?.Effect.OnCardScored(ctx);  // last 触发

            // 4.4 封蜡触发（红蜡递归 4.1-4.3，递归上限 3）
            card.Seal?.OnStage4_4(ctx);

            ctx.CurrentCard = null;
        }
    }

    private void ApplyRankChips(ScoringContext ctx) { /* Stone 替代 / 普通 rank */ }
}
```

### 7.5 Stage 6 的子阶段顺序

```csharp
public class Stage6_Independent : IScoringStage
{
    public int Order => 6;

    public void Run(ScoringContext ctx)
    {
        // 6.1 独立加成（jokers 左→右 → 主公 last）
        foreach (var joker in ctx.RunState.Jokers)
            joker.Effect.OnIndependent(ctx);
        ctx.RunState.Lord?.Effect.OnIndependent(ctx);

        // 6.2 阵营协同
        _factionSynergyResolver.Apply(ctx);  // 注入的 FactionSynergyResolver

        // 6.3 羁绊
        _bondManager.ApplyActiveBonds(ctx);  // 注入的 BondManager

        // 6.4 地形
        ctx.RunState.CurrentBlind.Terrain?.Apply(ctx);

        // 6.5 短板技
        foreach (var joker in ctx.RunState.Jokers)
            joker.Effect.OnFlawCheck(ctx);
        ctx.RunState.Lord?.Effect.OnFlawCheck(ctx);  // 主公也可能有短板（理论上）
    }
}
```

### 7.6 阶段顺序不变量（强制）

- **8 个 stage 按 Order 排序后必须连续 0-8，无跳号无重复**——`ScoringPipeline` 构造函数应校验
- **同 Order 不允许 2 个 stage**——避免歧义
- **stage 内子阶段顺序**（如 6.1 → 6.2 → ...）由 stage 类自身保证，**不允许外部插入**

---

## §8 EventBus 接口

### 8.1 设计选择：强类型事件 vs 单一事件 + enum

**采用强类型**（每个事件一个 class，handler 签名编译期检查）。理由：
- 不同事件 payload 不同（如 `OnCardScored` 带 Card，`OnRoundEnd` 无 payload），强类型避免运行时强转
- IDE 跳转 / refactor 友好
- 性能优于反射（小丑触发频繁）

代价：每个事件一个 class（12 个）。可接受——是一次性成本。

### 8.2 接口签名

```csharp
public interface IScoringEvent { }  // 标签接口，无成员

public interface IEventBus
{
    void Subscribe<TEvent>(Action<TEvent> handler) where TEvent : IScoringEvent;
    void Unsubscribe<TEvent>(Action<TEvent> handler) where TEvent : IScoringEvent;
    void Publish<TEvent>(TEvent evt) where TEvent : IScoringEvent;
}

public class EventBus : IEventBus
{
    // 内部 Dictionary<Type, List<Delegate>>
    // ...
}
```

### 8.3 12 个事件类（一对一对应 `scoring-spec.md §3 附`）

```csharp
// 出牌阶段事件
public class OnHandPlayed : IScoringEvent
{
    public PlayedHand PlayedHand { get; }
}

public class OnHandTypeIdentified : IScoringEvent
{
    public HandType HandType { get; }
    public IReadOnlyList<Card> ScoringCards { get; }
}

public class OnBaseValueSet : IScoringEvent
{
    public int InitialChips { get; }
    public float InitialMult { get; }
}

// 计分牌循环事件
public class OnCardScored : IScoringEvent
{
    public Card Card { get; }
    public int ChipsSnapshot { get; }
    public float MultSnapshot { get; }
}

public class OnJokerTriggered : IScoringEvent
{
    public JokerInstance Joker { get; }
    public string StageLabel { get; }  // "4.3" / "6.1" 等
    public string EffectDescription { get; }
}

// 持有牌事件
public class OnCardHeld : IScoringEvent
{
    public Card Card { get; }
}

// 独立 / 短板事件
public class OnIndependent : IScoringEvent { }

public class OnFlawTriggered : IScoringEvent
{
    public JokerInstance Joker { get; }
    public string Reason { get; }  // 如 "Mult ≥ 80"、"落凤坡"
}

// 结算事件
public class OnScoreFinalized : IScoringEvent
{
    public long FinalScore { get; }
}

public class OnBlindCleared : IScoringEvent
{
    public BlindDefinition Blind { get; }
}

public class OnHandResolved : IScoringEvent { }

public class OnRoundEnd : IScoringEvent { }
```

### 8.4 订阅约定

#### 谁订阅什么（参考 `jokers-design.md §7`）

| 事件 | 骨架版订阅者 |
|------|------------|
| `OnCardScored` | 刘备（last）、关羽、张飞 |
| `OnIndependent` | 诸葛、法正 |
| `OnFlawTriggered` | 法正狂傲自检 |
| 其余 8 个 | （骨架版无订阅者，但事件类必须存在）|

#### 订阅生命周期

- **订阅时机**：JokerInstance 进入 `RunState.Jokers` 槽时（**入场即订阅**）
- **取消订阅时机**：JokerInstance 离开槽时（**退场即取消**）
- **由 `JokerInstance` 自己管理**——`OnEnter(IEventBus bus)` + `OnExit(IEventBus bus)` 两个生命周期钩子

```csharp
public class JokerInstance
{
    public JokerDefinition Definition { get; }
    public IJokerEffect Effect { get; }

    public virtual void OnEnter(IEventBus bus)
    {
        bus.Subscribe<OnCardScored>(Effect.OnCardScored);
        bus.Subscribe<OnIndependent>(Effect.OnIndependent);
        // ... 按 Effect 声明的订阅集合
    }

    public virtual void OnExit(IEventBus bus)
    {
        bus.Unsubscribe<OnCardScored>(Effect.OnCardScored);
        // ... 镜像
    }
}
```

### 8.5 触发顺序保证（同事件多订阅者）

`EventBus.Publish` 的派发顺序 = **订阅顺序**（`List<Delegate>` 的插入顺序）。

→ JokerInstance 入场顺序 = `RunState.Jokers` 槽位顺序（左→右）。
→ **主公 last 触发**通过 `Stage4_ScoringCards.Run`（§7.4）显式实现——**不**依赖 EventBus 顺序。

**关键**：EventBus 提供"广播"能力，但**触发顺序的硬约束**（如主公 last）由 ScoringPipeline 显式控制。**不要把顺序敏感的逻辑放进 EventBus 自动派发**。

### 8.6 防止无限递归

- **禁止在 `OnJokerTriggered` 的 handler 内再 dispatch `OnJokerTriggered`**——`EventBus` 应检测并 throw
- **红蜡触发的"再次 4.1-4.3"由 Stage4 内部循环实现**——不通过 EventBus 重派发
- **递归上限 3** 由 `Stage4_ScoringCards` 内部计数变量保护

---

## §9 ScriptableObject 资产类型清单

### 9.1 设计原则

- **数据 / 行为分离**：SO 持有数据 + 元信息；具体效果通过 `[SerializeReference]` 引用 plain C# 类
- **`[SerializeReference]` 模式**（Unity 2020+）：让 SO 字段存储抽象接口的具体实现实例（如 `IJokerEffect`）。Editor 用 PropertyDrawer 选具体类型，运行时反序列化得到对应实例
- **不在 SO 中存运行时状态**——SO 是不可变模板，运行时状态在 `*Instance` 类中（如 `JokerInstance.Effect.RuntimeState`）
- **所有显示文本通过 Theme map**——SO 存 `DisplayNameKey`，不存"刘备"字面量

### 9.2 SO 类型总览（9 类）

| SO 类型 | 模块 | 骨架版实例数 | EA 扩充上限（粗估）|
|---------|------|------------|-----------------|
| `JokerDefinition` | Jokers | 4（关/张/诸葛/法正）| 25-40 |
| `LordDefinition` | Jokers | 1（刘备）| 4-8 |
| `BondDefinition` | Bonds | 1（桃园三义）| 3-6 |
| `EnhancementDefinition` | Cards | 2（督粮官/督战官）| 7-8 |
| `SealDefinition` | Cards | 1（金蜡）| 4 |
| `SutraDefinitionBase` + 3 子类 | Sutras | 5（文韬 2 + 武略 2 + 奇门 1）| 35-45 |
| `BlindDefinition` | GameLoop | 3（Small/Big/Boss）| 25-30（9 Ante × 3）|
| `TerrainDefinition` | GameLoop | 1（赤壁）| 4-6 |
| `ThemePackage` | Theme | 1（三国 zh-CN）| 3+（中英日 + DLC）|

### 9.3 `JokerDefinition`（`WenWu.Jokers`）

```csharp
[CreateAssetMenu(menuName = "WenWu/Joker")]
public class JokerDefinition : ScriptableObject
{
    public string Id;                  // 全局唯一，如 "joker_zhangfei_charge"
    public string DisplayNameKey;      // Theme map key，如 "joker.zhangfei.name"
    public string DescriptionKey;
    public Sprite Artwork;             // 占位资源
    public Rarity Rarity;
    public Faction Faction;
    public List<JokerTemplate> TemplateTags;  // T1/T2/T3/T4/T5/T6/T7/T8 元数据

    [SerializeReference]
    public IJokerEffect Effect;        // 具体效果实例（多态）
}
```

### 9.4 `LordDefinition`（`WenWu.Jokers.Lord`）

```csharp
[CreateAssetMenu(menuName = "WenWu/Lord")]
public class LordDefinition : JokerDefinition  // **继承** JokerDefinition
{
    public string LordTitleKey;        // 主公专属称号，如 "汉昭烈帝"
    
    // 主公 last 触发是流水线层面的硬约束（ScoringPipeline §7.4 显式实现）
    // **不**通过 SO 字段配置——SO 中不放此字段，避免被误改
}
```

**关键说明**：Lord **继承** Joker 而非独立类型——共用 `Effect` + 事件订阅机制。**特殊触发顺序由 ScoringPipeline 显式处理**（§7.4 / §7.5 中独立调用 `Lord.Effect.OnCardScored(ctx)`），**不依赖 SO 字段**。

### 9.5 `BondDefinition`（`WenWu.Bonds`）

```csharp
[CreateAssetMenu(menuName = "WenWu/Bond")]
public class BondDefinition : ScriptableObject
{
    public string Id;
    public string DisplayNameKey;
    public List<JokerDefinition> RequiredMembers;  // 桃园 = 刘备 + 关羽 + 张飞 引用
    public int SlotCost = 1;

    [SerializeReference]
    public IBondEffect Effect;         // Stage 6.3 触发
}
```

### 9.6 `EnhancementDefinition` / `SealDefinition`（`WenWu.Cards`）

```csharp
[CreateAssetMenu(menuName = "WenWu/Enhancement")]
public class EnhancementDefinition : ScriptableObject
{
    public string Id;
    public string DisplayNameKey;
    public Color Tint;                 // 卡牌染色（占位）
    public EnhancementTriggerStage TriggerStage;  // enum

    [SerializeReference]
    public IEnhancementEffect Effect;
}

public enum EnhancementTriggerStage
{
    Stage4_1_RankReplace,   // Stone
    Stage4_2_OnScored,      // Bonus / Mult / Glass / Lucky
    Stage5_1_OnHeld,        // Steel
    Stage2_SuitWildcard,    // Wild
    Stage8_RoundEnd,        // Gold
}

[CreateAssetMenu(menuName = "WenWu/Seal")]
public class SealDefinition : ScriptableObject
{
    public string Id;
    public string DisplayNameKey;
    public Color Tint;
    public SealTriggerStage TriggerStage;

    [SerializeReference]
    public ISealEffect Effect;
}

public enum SealTriggerStage
{
    Stage4_4_Retrigger,     // 红蜡
    Stage8_OnBlindCleared,  // 蓝蜡 / 紫蜡
    Stage8_OnRoundEnd,      // 金蜡
}
```

### 9.7 `SutraDefinitionBase`（`WenWu.Sutras`）

```csharp
public abstract class SutraDefinitionBase : ScriptableObject
{
    public string Id;
    public string DisplayNameKey;
    public string DescriptionKey;
    public int Price;
    public Sprite Artwork;

    [SerializeReference]
    public ISutraEffect Effect;        // 玩家使用时触发（Stage 0 或商店外使用）
}

[CreateAssetMenu(menuName = "WenWu/Sutra/WenTao")]
public class WenTaoSutraDefinition : SutraDefinitionBase { }  // 文韬

[CreateAssetMenu(menuName = "WenWu/Sutra/WuLue")]
public class WuLueSutraDefinition : SutraDefinitionBase { }   // 武略

[CreateAssetMenu(menuName = "WenWu/Sutra/QiMen")]
public class QiMenSutraDefinition : SutraDefinitionBase { }   // 奇门
```

**关键**：3 个子类继承同一基类——商店随机抽兵法书时通过 `SutraDefinitionBase` 统一查询；UI 显示时通过 `is` 判断分类显示不同标签色。

### 9.8 `BlindDefinition` + `TerrainDefinition`（`WenWu.GameLoop`）

```csharp
[CreateAssetMenu(menuName = "WenWu/Blind")]
public class BlindDefinition : ScriptableObject
{
    public string Id;
    public string DisplayNameKey;
    public BlindType Type;             // Small / Big / Boss
    public long TargetScore;
    public int Reward;
    public TerrainDefinition Terrain;  // 可空（无地形）

    [SerializeReference]
    public BlindConstraint Constraint; // BOSS Blind 限制；可空
}

[CreateAssetMenu(menuName = "WenWu/Terrain")]
public class TerrainDefinition : ScriptableObject
{
    public string Id;
    public string DisplayNameKey;

    [SerializeReference]
    public ITerrainEffect Effect;      // Stage 6.4 触发
}

public abstract class BlindConstraint
{
    public abstract void Apply(ScoringContext ctx);  // Stage 2 应用限制
}
```

### 9.9 `ThemePackage`（`WenWu.Theme`）

```csharp
[CreateAssetMenu(menuName = "WenWu/Theme Package")]
public class ThemePackage : ScriptableObject
{
    public string ThemeId;             // "ThreeKingdoms" / DLC: "Tang"
    public string LanguageCode;        // "zh-CN" / "en-US" / "ja-JP"
    
    public List<StringEntry> Strings;  // key → 本地化字符串
    public List<ColorEntry> Colors;    // role → Color
    public List<SpriteEntry> Sprites;  // key → Sprite
    
    public string FallbackThemeId;     // 找不到 key 时回退到此主题
}
```

**关键**：游戏运行时通过 `ThemeRegistry.Active.GetString("joker.zhangfei.name")` 查询，**永远不**硬编码字符串到代码 / SO。详 `design-notes.md §1.3` 机制 / 主题分离。

### 9.10 骨架版 SO 实例命名约定

| SO 类型 | 文件命名 | 路径 |
|---------|---------|------|
| Joker | `Joker_<id>.asset` | `Assets/ScriptableObjects/Jokers/` |
| Lord | `Lord_<id>.asset` | `Assets/ScriptableObjects/Lords/` |
| Bond | `Bond_<id>.asset` | `Assets/ScriptableObjects/Bonds/` |
| Enhancement | `Enh_<id>.asset` | `Assets/ScriptableObjects/Enhancements/` |
| Seal | `Seal_<id>.asset` | `Assets/ScriptableObjects/Seals/` |
| Sutra | `Sutra_<category>_<id>.asset` | `Assets/ScriptableObjects/Sutras/<Category>/` |
| Blind | `Blind_<ante>_<type>.asset` | `Assets/ScriptableObjects/Blinds/` |
| Terrain | `Terrain_<id>.asset` | `Assets/ScriptableObjects/Terrains/` |
| Theme | `Theme_<themeid>_<lang>.asset` | `Assets/ScriptableObjects/Themes/` |

---

## §10 关键跨模块 API 接口

### 10.1 `IJokerEffect`（`WenWu.Jokers`）

```csharp
public interface IJokerEffect
{
    void OnCardScored(ScoringContext ctx);
    void OnCardHeld(ScoringContext ctx);
    void OnIndependent(ScoringContext ctx);
    void OnFlawCheck(ScoringContext ctx);
    // 其他事件 handler 按需添加，默认空实现
}

public abstract class JokerEffectBase : IJokerEffect
{
    public virtual void OnCardScored(ScoringContext ctx) { }
    public virtual void OnCardHeld(ScoringContext ctx) { }
    public virtual void OnIndependent(ScoringContext ctx) { }
    public virtual void OnFlawCheck(ScoringContext ctx) { }
}
```

#### 骨架版 5 张具体 Effect 类

```csharp
// 张飞·猛攻
public class ZhangfeiCharge : JokerEffectBase
{
    public int ChipsPerCard = 20;  // 占位，可在 Inspector 调

    public override void OnCardScored(ScoringContext ctx)
    {
        ctx.Chips += ChipsPerCard;
        // 飞字派发由 EventBus 统一
    }
}

// 关羽·忠义
public class GuanyuLoyalty : JokerEffectBase
{
    public int ChipsPerCard = 30;
    private IFactionApi _factionApi;  // 注入

    public override void OnCardScored(ScoringContext ctx)
    {
        if (_factionApi.HasAllyFaction(Faction.Han, minCount: 1, exclude: this.OwnerInstance))
            ctx.Chips += ChipsPerCard;
    }
}

// 诸葛亮·锦囊
public class ZhugeliangStrategem : JokerEffectBase
{
    public float MultMultiplier = 1.5f;

    public override void OnIndependent(ScoringContext ctx)
    {
        ctx.Mult *= MultMultiplier;
    }
}

// 法正·先手 + 狂傲
public class FazhengInitiativeArrogance : JokerEffectBase
{
    public float MultBonus = 10f;
    public float ArroganceThreshold = 80f;
    public float ArrogancePenalty = 0.5f;

    public override void OnIndependent(ScoringContext ctx)
    {
        ctx.Mult += MultBonus;
    }

    public override void OnFlawCheck(ScoringContext ctx)
    {
        if (ctx.Mult >= ArroganceThreshold)
        {
            ctx.Mult *= ArrogancePenalty;
            // EventBus 派发 OnFlawTriggered
        }
    }
}

// 刘备·仁德（继承 JokerEffectBase，但**所属 LordInstance** 在 ScoringPipeline 中 last 触发）
public class LiubeiHumility : JokerEffectBase
{
    public float MultPerCard = 5f;

    public override void OnCardScored(ScoringContext ctx)
    {
        ctx.Mult += MultPerCard;
    }
}
```

### 10.2 `IFactionApi`（`WenWu.Factions`）

```csharp
public interface IFactionApi
{
    /// <summary>
    /// 检查场上是否有 ≥ minCount 个指定阵营的小丑。
    /// </summary>
    /// <param name="exclude">排除的 JokerInstance（关羽自检时排除自己）</param>
    bool HasAllyFaction(
        Faction faction,
        int minCount,
        bool includeLord = true,
        JokerInstance exclude = null);

    int CountFaction(Faction faction, bool includeLord = true);

    Faction GetLordFaction();
}

public class FactionApi : IFactionApi
{
    private readonly RunState _runState;
    public FactionApi(RunState state);
    // ...
}
```

**禁止**：在 Joker effect 脚本里**硬编码**LINQ 查询 `runState.Jokers.Where(j => j.Faction == ...)`。**所有阵营查询必须通过 IFactionApi**（详 `jokers-design.md §5.4`）。

### 10.3 `FactionSynergyResolver`（`WenWu.Factions`）

```csharp
public class FactionSynergyResolver
{
    private readonly IFactionApi _api;
    public int K { get; set; } = 3;             // 占位，可调
    public float Multiplier { get; set; } = 1.2f;

    public FactionSynergyResolver(IFactionApi api);

    /// <summary>Stage 6.2 调用：检查主公阵营 ≥ K 个 → mult *= Multiplier</summary>
    public void Apply(ScoringContext ctx)
    {
        var lordFaction = _api.GetLordFaction();
        if (_api.CountFaction(lordFaction, includeLord: true) >= K)
        {
            ctx.Mult *= Multiplier;
            // EventBus 派发"阵营协同触发"事件（UI 用）
        }
    }
}
```

### 10.4 `BondManager`（`WenWu.Bonds`）

```csharp
public class BondManager
{
    private readonly RunState _runState;
    private readonly List<BondDefinition> _knownBonds;
    public int SlotLimit { get; set; } = 1;     // 骨架版上限

    public BondManager(RunState state, IEnumerable<BondDefinition> known);

    /// <summary>检查指定羁绊当前是否满足所有触发条件（成员全在场）。</summary>
    public bool IsConditionMet(BondDefinition bond);

    /// <summary>当前实际激活的羁绊（受 SlotLimit 限制）。</summary>
    public IEnumerable<BondDefinition> ActiveBonds { get; }

    /// <summary>玩家手动切换激活的羁绊（骨架版只有 1 套，此 API 占位）。</summary>
    public void Activate(BondDefinition bond);

    /// <summary>Stage 6.3 调用：对所有 ActiveBonds 触发效果。</summary>
    public void ApplyActiveBonds(ScoringContext ctx);
}
```

### 10.5 `ThemeRegistry`（`WenWu.Theme`）

```csharp
public static class ThemeRegistry
{
    public static ThemePackage Active { get; private set; }

    public static void SetActive(ThemePackage theme);

    public static string GetString(string key);      // 找不到 → 走 fallback theme
    public static Color GetColor(string role);
    public static Sprite GetSprite(string key);
}
```

**用法**：
```csharp
// 飞字时
var text = ThemeRegistry.GetString("joker.zhangfei.flying_text").Replace("{n}", "20");
// → 中文主题包返回 "猛攻 +20 战力"
// → 英文主题包返回 "Charge +20 Chips"
```

---

## §11 事件总表（整合三处来源）

整合 `scoring-spec.md §3 附`、`jokers-design.md §7`、`architecture.md §8` 三处的事件信息——实装者一处可查。

| # | 事件类 | 派发 Stage | Payload | 骨架版订阅者 | 实装文件 |
|---|--------|-----------|---------|------------|---------|
| 1 | `OnHandPlayed` | 1 | `PlayedHand` | — | `Scoring/Events/OnHandPlayed.cs` |
| 2 | `OnHandTypeIdentified` | 2 | `HandType`, `ScoringCards` | — | 同 |
| 3 | `OnBaseValueSet` | 3 | `InitialChips`, `InitialMult` | — | 同 |
| 4 | `OnCardScored` | 4.1 后 | `Card`, `ChipsSnapshot`, `MultSnapshot` | 刘备 / 关羽 / 张飞 | 同 |
| 5 | `OnJokerTriggered` | 任意触发后 | `Joker`, `StageLabel`, `EffectDescription` | UI（飞字）| 同 |
| 6 | `OnCardHeld` | 5.x | `Card` | — | 同 |
| 7 | `OnIndependent` | 6.1 | — | 诸葛 / 法正 | 同 |
| 8 | `OnFlawTriggered` | 6.5 | `Joker`, `Reason` | 法正狂傲自检 | 同 |
| 9 | `OnScoreFinalized` | 7 | `FinalScore` | UI（飞字 / 通关判定）| 同 |
| 10 | `OnBlindCleared` | 7 后（通关）| `Blind` | UI、蓝蜡 / 紫蜡 | 同 |
| 11 | `OnHandResolved` | 7 后（未通关）| — | UI | 同 |
| 12 | `OnRoundEnd` | 8 | — | UI、Gold / Glass 清理 | 同 |

**骨架版有效订阅者总数 = 4 个**（如 `jokers-design.md §7.3` 已声明）。其余 8 个事件代码骨架必须存在（`EventBus` 已注册），但骨架版无业务订阅者。

---

## §12 EA 扩充接口预留点

骨架版**不实装**但**代码骨架必须存在**的扩充点。Phase 5+ 实装时 **加数据不加代码** 即可激活。

### 12.1 多主公选择

- `LordDefinition` SO 已支持多实例创建
- `RunState.Lord` 字段已存在
- **预留点**：Run 启动时的主公选择 UI（骨架版直接给刘备，跳过 UI）

### 12.2 多阵营加成（Risk 1）

- `Faction` enum 5 值全部存在（即使骨架版只用 Han / Neutral）
- `IFactionApi.HasAllyFaction` 统一 API 已就位
- `FactionSynergyResolver.K` / `Multiplier` 字段公开可调
- **预留点**：阵营色 UI 主题映射在 `ThemePackage` 中预留 5 个 `Color` key（即使骨架版只显示 1 个）

### 12.3 多套羁绊

- `BondManager.SlotLimit` 字段已存在（骨架版 = 1）
- `BondManager.Activate(bond)` API 已就位（骨架版未启用）
- `BondDefinition` SO 支持多实例
- **预留点**：羁绊切换 UI（骨架版隐藏，多羁绊时显示）

### 12.4 7-8 种增强（骨架版 2 种）

- `EnhancementDefinition` SO + `EnhancementTriggerStage` enum 5 个值全部存在
- `Stage4_ScoringCards.Run` 已调用 `card.Enhancement?.OnStage4_2(ctx)`
- **预留点**：增强种类扩充 = 加 SO 实例 + 写 `IEnhancementEffect` 实现（无需改架构）

### 12.5 多 Boss Blind（骨架版 1 个）

- `BlindDefinition` 含 `BlindConstraint` 字段
- 抽象 `BlindConstraint` 已定义
- **预留点**：3 阶段 Boss（`design-notes.md §6.3`）需新增 `MultiStageBoss` 子类，9 Ante × 3 实例 = 27 个 SO

### 12.6 9 Ante × 3 Blind（骨架版 1 Ante × 3）

- `RunState.CurrentAnte` / `CurrentBlind` 字段已存在
- `AnteManager` / `BlindManager` 类已存在
- **预留点**：Ante 进阶规则、目标分增长曲线（骨架版只跳到 Ante=2 即视为"通关"——后续才有更多 Ante）

### 12.7 商店系统

- **预留点**：完整 `WenWu.Shop` 模块——骨架版不创建，Phase 5 新增 asmdef 即可（不破坏现有 DAG）

### 12.8 特殊事件（战役 + 决断）

- **预留点**：完整 `WenWu.Events` 模块——骨架版不创建，Phase 5+ 新增

### 12.9 本地化

- `ThemePackage.LanguageCode` 字段已存在
- 骨架版只做 zh-CN，但 `ThemeRegistry` API 支持运行时切换
- **预留点**：en-US / ja-JP 两个 ThemePackage 资源（Phase 7 翻译时填充字符串表）

### 12.10 联机 / 排行榜 / 成就

**明确不做**——`BUILD_PLAN.md §1` 已声明。**不预留接口**——简化架构。

---

## §13 验收追踪

### 13.1 对照 `BUILD_PLAN.md` Task 0.1.3 验收清单

| 原验收项 | 完成位置 | 状态 |
|---------|---------|------|
| 每个模块说明"负责什么、不负责什么"| §2.2（12 模块各有清单）| ✅ |
| 所有 hook 列在一处 | §11 事件总表（整合 3 处来源）| ✅ |
| 文件夹结构可直接照着创建 | §4 完整 ASCII 目录树 + §5 asmdef 配置 | ✅ |

### 13.2 对照 `BUILD_PLAN.md` Task 0.1.3 步骤建议

- [x] 1. 模块图（卡牌层 / 计分层 / 小丑层 / 游戏循环层 / UI 层）→ §2（实际 12 个模块，超出原 5 类）
- [x] 2. 关键类的接口签名（伪代码，不写实现体）→ §6 + §7 + §8 + §10
- [x] 3. ScriptableObject 资产类型清单 → §9（9 类 SO）
- [x] 4. Unity 项目文件夹结构提案 → §4
- [x] 5. 命名空间方案 → §3
- [x] 6. 关键事件（hook）总表 → §11

### 13.3 对照 §1.1 本文档负责清单

- [x] 模块图 → §2
- [x] 命名空间方案 → §3
- [x] Unity 项目文件夹结构 → §4
- [x] asmdef 依赖图 → §5
- [x] 关键类签名 → §6, §7, §8, §10
- [x] ScriptableObject 资产类型清单 → §9
- [x] 关键 API 接口约定 → §10
- 额外：§12 EA 扩充接口预留点（10 条）

### 13.4 实装路径提示（给 Codex）

**Phase 0.2.1** Task：基于 §4 创建 Unity 项目骨架
**Phase 0.2.2** Task：基于 §4 + §5 创建文件夹 + 12 个 asmdef
**Phase 1** Task：实装 §6 数据类（Card / Deck / Hand / RngService）
**Phase 2** Task：实装 §7 ScoringPipeline + §8 EventBus + `HandTypeIdentifier`（用 `scoring-spec.md §7` 三例子作回归测试基线）
**Phase 3** Task：实装 §9 SO 类型 + §10 IJokerEffect + 5 张骨架 effect + §12 接口预留点（fake / null 实现即可）
**Phase 4** Task：实装 GameLoop（Blind / Ante / Turn）+ 最朴素 UI

### 13.5 待补充到 `BUILD_PLAN.md §8 术语表` 的新词

| 中文 | 英文 / 代号 | 含义 |
|------|----------|------|
| 计分上下文 | ScoringContext | per-hand 临时状态（chips/mult/当前牌型）|
| Run 状态 | RunState | per-Run 持久状态（牌组/小丑/Blind/金钱）|
| 强类型事件 | Strongly-Typed Event | EventBus 用泛型 + 12 个事件类，编译期类型检查 |
| `[SerializeReference]` 模式 | SerializeReference Pattern | Unity 序列化抽象接口的具体实现（用于 IJokerEffect 等）|
| asmdef DAG | asmdef DAG | 编译单元依赖图必须无环（强制约束）|

---

## 文档结束

`architecture.md` v0.1（骨架版）至此完成。

**Phase 0 文档全部 3 份完成**：
- ✅ `scoring-spec.md`（计分规则规范）
- ✅ `jokers-design.md`（小丑分类设计）
- ✅ `architecture.md`（整体架构概览）—— 本文档

**下一步**：进入 **Module 0.2 Codex 任务**：
1. **Task 0.2.1** 创建 Unity 项目（Codex 执行，基于 §4）
2. **Task 0.2.2** 创建 12 个文件夹 + asmdef（Codex 执行，基于 §4 + §5）
3. **Task 0.2.3** 配置 `.gitignore` + `git init`（用户执行）
4. **Task 0.2.4** 推送 GitHub（用户执行）

**变更记录**：
- 2026-05-14 创建本文档，分 3 Block 写完
- Block 1：§1 概述 + §2 12 模块图 + §3 命名空间 + §4 文件夹结构 + §5 asmdef DAG
- Block 2：§6 数据类签名 + §7 ScoringPipeline + §8 EventBus
- Block 3：§9 SO 资产清单 + §10 跨模块 API + §11 事件总表整合 + §12 EA 扩充预留 + §13 验收追踪
