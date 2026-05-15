---
name: wenwu-card-build-plan
type: project-commander
version: 0.1
project: WenWu_card
last_updated: 2026-05-14
---

# WenWu_card 项目总指挥手册

> 本文件是项目的"总图"。
> 每次新会话开始，Claude 和 Codex 都应先读这份文档。
> 所有重大决定记录在此，所有日常任务从此派发。

---

## §1 项目目标 & 范围

**项目类型**：Balatro-like 扑克 Roguelike 卡牌构筑游戏，三国主题
**引擎**：Unity（2D）
**发布平台**：Steam（PC + Steam Deck 兼容）
**本地化**：中 / 英 / 日 三语
**目标玩家**：大众化（Ante 9 通关率目标 50-60%）
**发布策略**：**骨架版（内部 demo）→ 重新规划 EA → Steam Early Access → 每月内容更新 → 退出 EA = 完整版 1.0**
**预期周期**（2026-05-14 修订）：
- **骨架版完成（内部技术验证 demo，仅自己/朋友测试）：3-4 个月** ← Phase 0-4 终点
- 重新规划 EA 范围 + 内容扩充：4-8 个月
- 先行版 EA day 1 上线：累计 7-12 个月（取代原 10-12 月，骨架版反馈让范围更精确）
- 完整版退出 EA：累计 18-24 个月
- 每周节奏 10-15 小时

> 详细骨架版定义见 `docs/design-notes.md §1.6`。

### 做的事

> ⚠ **以下范围按"骨架版 → EA 扩充"两阶段读**。骨架版只做最小集，EA 扩充才回到完整 Balatro-like 体量。

**骨架版阶段（Phase 0-4，3-4 月）**：
- 标准 52 张扑克 + 完整 12 种牌型识别
- 出牌 / 弃牌 / 摸牌循环
- **1 Ante × 3 Blind**（Small / Big / Boss）+ 1 个基础 Boss
- **5 张骨架小丑**（刘备 + 关张 + 诸葛法正）
- 2 种增强（Bonus + Mult）+ 1 种封蜡（金蜡）
- 5 张兵法书（文韬 2 + 武略 2 + 奇门 1）
- 桃园 1 套羁绊（带触发代价）
- 赤壁 1 种地形
- 1 个短板技样本
- 最朴素 UI（够玩，不追求手感）

**EA 扩充阶段（Phase 5+，重新规划）**：
- 25 张小丑、4 阵营、9 Ante × 3-Stage Boss、7-8 增强、4 封蜡、商店、券（Voucher，少量）、地形 4 种、特殊事件、本地化中日英
- 视觉反馈（动画、音效、屏幕震动）、主题美术替换占位

### 明确不做的事
- 不做 Planet / Spectral 牌（除非 Phase 5 余力充足）
- 不做 15 种 Deck，先只做 1-2 种
- 不做 8 级 Stake 难度系统
- 不做成就 / 解锁 / 统计系统
- 不做联机 / 排行榜
- 不追求 Balatro 全部 150+ 小丑

### 成功标准

**骨架版成功标准**（Phase 0-4 终点）：
- 玩家可从空白盘面打通 1 Ante × 3 Blind 完整流程
- §7 三个手算示例的 Score 数值能在游戏内复现
- 5 张小丑 + 主公 last 触发 + 短板技 + 阵营协同 + 桃园羁绊全部代码骨架可工作
- 朋友/小黑屋实测至少 5 局，反馈"核心循环成立"

**EA 版本成功标准**（Phase 5+ 终点）：
- 玩家可从空白盘面玩到通关 9 Ante × 3 Blind 完整流程
- 通关率 50-60%（大众化定位）
- 朋友愿意连续玩 1 小时不退出

---

## §2 角色与工作流

### Claude（我）— 总指挥
- 维护本手册
- 把模块拆解为日任务
- 审查 Codex 提交的代码
- 提出修改意见（Must / Should / Nice-to-have）
- 控制架构一致性
- 写 ADR（架构决策记录）
- 写设计文档（不是代码的部分）

### Codex — 执行者
- 接收"日任务卡片"
- 实现具体代码
- 提交时必须附带：
  - 我做了什么
  - 我跳过了什么（以及为什么）
  - 我不确定什么
- 不主动扩大任务范围

### 你 — 决策者 + 测试者
- 批准 / 否决任务卡片
- 批准 / 否决 Codex 的产出
- 玩游戏给反馈
- 调整大方向
- 执行所有 git commit / push 操作

### 标准回合流程

```
每天（或每个工作回合）:
1. Claude 从 §5（当前阶段任务）取出下一个未完成任务
2. Claude 生成"任务卡片"（按 §3 格式）发给你
3. 你审阅，批准或调整
4. 你把任务卡片喂给 Codex
5. Codex 执行，产出代码
6. 你把 Codex 的产出回报给 Claude
7. Claude 审查，输出:
   - 通过项 (Pass)
   - 必须修改项 (Must)
   - 建议修改项 (Should)
   - 后续待办 (Nice-to-have)
8. 你让 Codex 按 Must 项修改
9. 你 commit + push
10. Claude 在 §6（进度日志）追加一行
```

---

## §3 任务卡片规范

**每个任务卡片必须包含 6 个字段**：

```markdown
### Task X.Y.Z: <一句话目标>

**目标**：<这个任务做完后，项目里多了什么？>
**输入**：<Codex 需要知道的前置条件 / 文件 / 数据>
**步骤建议**：<粗略步骤，Codex 可自行调整顺序>
**验收清单**：
- [ ] <可验证的具体条件 1>
- [ ] <可验证的具体条件 2>
- [ ] Unity 编译无 error 无 warning
**禁区**（明确不要做）：
- 不要 <X>
- 不要 <Y>
**预估时间**：<0.5h / 1h / 2h>
```

> ⚠️ **没有"验收清单"和"禁区"的任务不准发给 Codex**。这是控制 AI 越界的关键。

---

## §4 项目阶段地图（2026-05-14 修订：引入骨架版前置阶段）

### 总体路径

```
Phase 0-4：骨架版（内部技术验证 demo）
              ↓
       骨架版完成（5 小丑 + 1 Ante + 1 阵营 + 1 羁绊 + 1 地形 + 0 事件）
              ↓
       朋友/小黑屋实测 → 反馈收集
              ↓
       重新规划 EA 范围（基于骨架版数据）
              ↓
Phase 5-7：EA 内容扩充 + 平衡 + 上架
```

### 阶段详细

| 阶段 | 名称 | 产出 | 估时 |
|------|------|------|------|
| **Phase 0** | 地基 | 3 份设计文档（scoring-spec ✅ / jokers-design 薄版 / architecture）+ 空 Unity 项目 + git | 1-2 周 |
| Phase 1 | 卡牌数据层 | Card / Deck / Hand 数据结构，无 UI | 1 周 |
| Phase 2 | 计分引擎 | 牌型识别 + 计分流水线，控制台输出可验证（§7 三手算示例自动化测试通过）| 2-3 周 |
| Phase 3 | 小丑骨架 | EventBus + ScriptableObject + **5 张骨架小丑**（刘备/关羽/张飞/诸葛亮/法正）| 2-3 周 |
| Phase 4 | 游戏循环 | **1 Ante × 3 Blind 完整跑通** + 1 Boss + 1 地形 + 桃园羁绊 + 法正短板，最朴素 UI | 3-4 周 |
| ⭐ **骨架版完成** | 内部 demo | 朋友/小黑屋实测，验证骨架是否成立。**详见 design-notes.md §1.6 退出条件** | — |
| **重新规划期** | EA 范围规划 | 基于骨架反馈，重定 Phase 5+ 范围（小丑数量、阵营数、Ante 数）| 1-2 周 |
| Phase 5 | 内容扩充 | 5 → 25 张小丑、阵营 1 → 4、Ante 1 → 9、增强 2 → 7-8、Boss 1 → 9 | 2-3 月 |
| Phase 6 | UI 与手感 | 动画、音效、屏幕反馈、卡牌拖拽、分数飞字、主题美术替换占位资源 | 1-2 月 |
| Phase 7 | 完整化 | Bug 修复、平衡、本地化（中日英）、Steam EA 上架 | 1 月 |

**当前阶段：Phase 0**——目标骨架版（不是完整 EA 版）。任务卡片范围以骨架版需求为准。

---

## §5 当前阶段详细：Phase 0 — 地基

### Module 0.1: 设计文档（Claude 产出，不发给 Codex）

#### Task 0.1.1: 写《计分规则规范》  ✅ 已完成（2026-05-14）
**目标**：产出 `docs/scoring-spec.md`，描述从"玩家出 5 张牌"到"最终分数"的完整流水线。
**输入**：无（基于 Balatro 已知规则 + §8 术语表）
**步骤建议**：
1. 列出所有 9 种牌型（高牌 → 五条 → 同花五条 → 同花顺）及其基础 Chips/Mult
2. 描述计分主循环的伪代码（按阶段：识别→基础值→计分牌循环→手持牌循环→独立小丑循环→最终乘算）
3. 列出所有可介入的"钩子点"（hook）
4. 给出 3 个手算示例：纯牌型、+1 张小丑、+2 张小丑（含 Blueprint 类复制效果）
**验收清单**：
- [x] 牌型表完整且基础数值与 Balatro 一致（实际 12 种，超出原计划 9 种）
- [x] 伪代码可被一个不懂 Balatro 的开发者照着实现（§3 8 阶段流水线，逐 Stage 描述）
- [x] 至少 3 个手算示例，分数可逐步验证（§7 E1=60 / E2=736 / E3=4636）
- [x] 所有用到的术语都已在 §8 登记（同会话补充 15+ 新词到 §8 术语表）
**实际产出**：
- §1 概述 + §2 12 牌型表 + §3 8 阶段流水线 + §4 12 钩子事件 + §4.6 8 小丑模板
- §5 8 增强 + 4 封蜡精确规则 + §6 文武语义层 + §7 3 个手算示例 + §8 与 Balatro 差异附录
- 分 5 Block 写完，便于审查
**禁区**：
- 不要写任何 Unity / C# 代码
- 不要规定具体类名（这是架构文档的事）
**实际耗时**：约 1 个完整会话（Block 1-5 + 主题深化讨论 + 三国机制原创设计）

---

#### Task 0.1.2: 写《小丑分类设计》（骨架版薄版，2026-05-14 修订）  ✅ 已完成（2026-05-14）
**目标**：产出 `docs/jokers-design.md`，专注**骨架版 5 张小丑**的精确设计 + 扩充接口约定。
**输入**：`docs/scoring-spec.md` §4.6 8 个模板 + `design-notes.md §1.6` 骨架版内容矩阵
**步骤建议**：
1. **5 张实装小丑精确设计**（刘备/关羽/张飞/诸葛亮/法正）——每张写：名字、稀有度、阵营、订阅事件、效果伪代码、数值、触发条件、文案
2. **3-4 个短板技候选设计**（防止"法正短板"成为唯一原型偏见）——即使骨架版只实装 1 个，也要给出设计空间样本
3. **桃园羁绊触发代价机制**（解决 design-notes §1.6 Risk 3）
4. **阵营扩充接口约定**（解决 Risk 1）：写明加魏/吴/晋时需要的接口字段、阵营协同公式、主公-阵营匹配规则
5. **Phase 5+ 扩充候选名单**（粗略 20-25 张，仅名字+大致定位，不细化）
**验收清单**：
- [x] 5 张骨架小丑完整设计（含数值占位）—— `jokers-design.md §2`
- [x] 3-4 个短板技候选 —— `§3`（4 张：法正狂傲实装 + 吕布骄兵/周瑜盛年/庞统风险纸面设计）
- [x] 桃园羁绊触发代价机制定义 —— `§4`（结构性代价 + `BondDefinition` 接口）
- [x] 阵营扩充接口约定（≥3 条具体约定）—— `§5`（5 条 + 验证清单，超量）
- [x] Phase 5+ 扩充候选名单（20-25 张，浅描述）—— `§6`（25 张 + 模板/阵营/稀有度三重核对）
- [x] 所有用到的术语已在 §8 登记 —— 同会话补登 6 个新词到本手册 §8
**实际产出**：
- §1 概述 + §2 5 张骨架完整规格 + §3 4 短板候选 + §4 桃园触发代价 + §5 阵营接口（5 约定）+ §6 25 候选 + §7 钩子对照表 + §8 验收追踪
- 分 3 Block 写完，含数值占位汇总表（10 项可由 Codex 实测调整）+ 调整不可改清单（事件/条件/顺序约束需通知 Claude）
- 8 模板全覆盖（骨架 + 候选）：T1-T8 在候选名单中都有 ≥ 2 张代表
**禁区**：
- 不要扩展到 30-50 张完整设计（骨架版不需要）
- 不要写 Unity / C# 代码
- 不要规定具体类名
**实际耗时**：约 1 个完整会话（Block 1-3）

---

#### Task 0.1.3: 写《整体架构概览》  ✅ 已完成（2026-05-14）
**目标**：产出 `docs/architecture.md`，定义模块、关键类、命名空间、文件夹结构。
**输入**：上面两份文档
**步骤建议**：
1. 模块图（卡牌层 / 计分层 / 小丑层 / 游戏循环层 / UI 层）
2. 关键类的接口签名（伪代码，不写实现体）
3. ScriptableObject 资产类型清单
4. Unity 项目文件夹结构提案
5. 命名空间方案
6. 关键事件（hook）总表
**验收清单**：
- [x] 每个模块说明"负责什么、不负责什么" —— §2.2（12 模块各有清单，**实际超出原 5 类规划**）
- [x] 所有 hook 列在一处 —— §11 事件总表（整合 3 处来源）
- [x] 文件夹结构可直接照着创建 —— §4 完整 ASCII 目录树 + §5 asmdef 配置
**实际产出**：
- §1 概述 + §2 12 模块图 + §3 命名空间 + §4 文件夹结构 + §5 asmdef DAG（含验证清单）
- §6 数据类签名（状态分层澄清 ScoringContext / RunState）+ §7 ScoringPipeline 8 阶段（含 Stage 4 / 6 子流水线）+ §8 EventBus 12 强类型事件
- §9 9 类 SO 资产清单 + §10 跨模块 API（IJokerEffect / IFactionApi / FactionSynergyResolver / BondManager / ThemeRegistry）
- §11 事件总表整合 + §12 EA 扩充接口预留点 10 条 + §13 验收追踪 + 实装路径提示
- 分 3 Block 写完，5 个新术语已同步补登 §8 术语表
**禁区**：
- 不要写真实代码
- 不要规划 §1 不做事项里的功能
**实际耗时**：约 1 个完整会话（Block 1-3）

---

#### Task 0.1.4: 写 CLAUDE.md（已在本次完成）
**目标**：项目根目录有 `CLAUDE.md`，作为 AI 进入项目的入口。
**状态**：✅ 已完成（与本手册同批产出）

---

### Module 0.2: 项目初始化（Codex 执行）

#### Task 0.2.1: 创建 Unity 项目（Codex 执行）

**目标**：在 `E:\wen_wu\WenWu_card\` 创建空的 Unity 2D 项目骨架，PlayerSettings 已配置，能打开能 Play，没有任何业务代码。

**输入**：
- `docs/architecture.md §4.1`（完整目录树的根布局——本任务只创建项目壳，不建子文件夹）
- 项目根目录已确定：`E:\wen_wu\`（已有 `docs/` 和 `CLAUDE.md`）

**前置确认**（开干前先问用户）：
1. Unity 版本：**Unity 6 LTS**（`6000.0.x LTS`，截至 2026-05-15 稳定）还是 **2022.3 LTS**？
2. CompanyName 字段填什么？（建议 "Fred" 或个人 handle；将出现在 PlayerSettings 里）

**步骤建议**：
1. 在 Unity Hub 选 **2D Core** 模板，**不**用 URP / HDRP 模板
   - ⚠ **Unity 6 注意（详 ADR-005）**：Unity 6 自带 2D 模板实际是 **2D URP Template**（含 `com.unity.render-pipelines.universal`），违反"不要 URP"禁区。**正确做法**：改用 Unity Editor 命令行 `& "<UnityPath>\Unity.exe" -createProject "E:\wen_wu\WenWu_card"` 创建**空项目**（默认 Built-in Render Pipeline），项目打开后手动把 Main Camera 改 Orthographic
2. 项目位置：`E:\wen_wu\WenWu_card\` — 注意 Unity Hub 会在你给的"位置 + 项目名"下创建子文件夹，所以**位置填 `E:\wen_wu`、项目名填 `WenWu_card`**，不要让它创建 `E:\wen_wu\WenWu_card\WenWu_card\`
3. 项目创建后打开，确认 Editor 启动无报错
4. `Edit > Project Settings > Player`：
   - ProductName = `WenWu_card`
   - CompanyName = （前置确认的值）
   - **保留**默认 Color Space、API Level 等
5. `File > Save Project`
6. 默认场景保留为 `Assets/Scenes/SampleScene.unity`，**重命名**为 `Main.unity`（对应 architecture.md §4.1）
7. Console 应该是空的——任何 warning 都记录到 commit message 里报告

**验收清单**：
- [ ] `E:\wen_wu\WenWu_card\` 下有完整 Unity 项目（含 `Assets/` `Packages/` `ProjectSettings/`）
- [ ] **没有**额外的 `E:\wen_wu\WenWu_card\WenWu_card\` 嵌套层
- [ ] 能 Open Project 不报错
- [ ] 能 Play 默认场景（看到 Game 视图清空背景）
- [ ] `Assets/Scenes/Main.unity` 存在并是当前场景
- [ ] PlayerSettings：ProductName = `WenWu_card`，CompanyName 已填
- [ ] Console 无 error 无 warning（如有 warning 记录原文）
- [ ] **不**创建 `Scripts/` 子目录（Task 0.2.2 才做）
- [ ] **不**创建任何 .cs 文件

**禁区**（明确不要做）：
- 不要安装任何第三方 package（Unity 默认装的留着）
- 不要导入任何资源包（Asset Store / .unitypackage 都不行）
- 不要创建 Scripts/ 或任何 Code 文件夹（属于 0.2.2）
- 不要写任何 C# 代码
- 不要碰 Project Settings 里 Player 之外的页（Graphics / Quality / Physics 留默认）
- 不要切换 Color Space / Rendering Pipeline / Scripting Backend
- 不要改 `.gitignore` 或做 git 操作（属于 0.2.3）
- 不要建 Render Pipeline Asset、不要安装 URP/HDRP

**预估时间**：0.5h

---

#### Task 0.2.2: 建立 12 模块文件夹 + asmdef（Codex 执行）

**目标**：按 `docs/architecture.md §4` 完整目录树和 `§5` asmdef 依赖图，搭出 12 模块代码骨架。**只搭壳、不写业务代码**——每个模块只放 `.asmdef` + `README.md` 占位，不放任何 `.cs` 业务文件。

**输入**：
- `docs/architecture.md §4.1`（完整 ASCII 目录树）
- `docs/architecture.md §5.2`（asmdef 依赖列表表）
- `docs/architecture.md §3.2`（命名空间方案：`WenWu.<Module>`）
- 前置：Task 0.2.1 已完成，Unity 项目能打开

**步骤建议**：

**1. 创建 Scripts 子目录**（严格按 architecture.md §4.1）：
```
Assets/Scripts/
├── Core/
├── Cards/  (含 Enhancements/ Seals/ 两个子目录)
├── Scoring/  (含 Events/ Stages/ 两个子目录)
├── Jokers/  (含 Lord/ Effects/ 两个子目录)
├── Bonds/
├── Factions/
├── Sutras/  (含 WenTao/ WuLue/ QiMen/ 三个子目录)
├── Run/
├── GameLoop/  (含 Blinds/ Turns/ 两个子目录)
├── UI/  (含 Battle/ Shop/ RunOverview/ 三个子目录)
├── Theme/
├── Editor/
└── Tests/  (含 Scoring/ Jokers/ Bonds/ 三个子目录)
```

**2. 创建 13 个 asmdef**（12 个模块 + Editor）

每个 asmdef 文件命名格式：`WenWu.<Module>.asmdef`，放在对应模块根目录。配置严格按 `architecture.md §5.2`：

| asmdef 文件 | name 字段 | references | includePlatforms | autoReferenced |
|---|---|---|---|---|
| `Scripts/Core/WenWu.Core.asmdef` | `WenWu.Core` | （空数组）| （空 = 全平台）| true |
| `Scripts/Cards/WenWu.Cards.asmdef` | `WenWu.Cards` | `["WenWu.Core"]` | （空 = 全平台）| true |
| `Scripts/Scoring/WenWu.Scoring.asmdef` | `WenWu.Scoring` | `["WenWu.Core", "WenWu.Cards"]` | （空 = 全平台）| true |
| `Scripts/Jokers/WenWu.Jokers.asmdef` | `WenWu.Jokers` | `["WenWu.Core", "WenWu.Cards", "WenWu.Scoring"]` | （空 = 全平台）| true |
| `Scripts/Bonds/WenWu.Bonds.asmdef` | `WenWu.Bonds` | `["WenWu.Core", "WenWu.Jokers"]` | （空 = 全平台）| true |
| `Scripts/Factions/WenWu.Factions.asmdef` | `WenWu.Factions` | `["WenWu.Core", "WenWu.Jokers"]` | （空 = 全平台）| true |
| `Scripts/Sutras/WenWu.Sutras.asmdef` | `WenWu.Sutras` | `["WenWu.Core", "WenWu.Cards", "WenWu.Scoring"]` | （空 = 全平台）| true |
| `Scripts/Run/WenWu.Run.asmdef` | `WenWu.Run` | `["WenWu.Core", "WenWu.Cards", "WenWu.Scoring", "WenWu.Jokers", "WenWu.Bonds", "WenWu.Factions", "WenWu.Sutras"]` | （空 = 全平台）| true |
| `Scripts/GameLoop/WenWu.GameLoop.asmdef` | `WenWu.GameLoop` | `["WenWu.Run"]` | （空 = 全平台）| true |
| `Scripts/UI/WenWu.UI.asmdef` | `WenWu.UI` | `["WenWu.Run", "WenWu.GameLoop", "WenWu.Theme"]` | （空 = 全平台）| true |
| `Scripts/Theme/WenWu.Theme.asmdef` | `WenWu.Theme` | `["WenWu.Core"]` | （空 = 全平台）| true |
| `Scripts/Editor/WenWu.Editor.asmdef` | `WenWu.Editor` | `["WenWu.Core", "WenWu.Cards", "WenWu.Scoring", "WenWu.Jokers", "WenWu.Bonds", "WenWu.Factions", "WenWu.Sutras", "WenWu.Run", "WenWu.Theme"]` | `["Editor"]`（仅 Editor）| true |
| `Scripts/Tests/WenWu.Tests.asmdef` | `WenWu.Tests` | 全部 12 个 + `nunit.framework` | `["Editor"]`（仅 Editor）| **false**（手动引用）|

Editor 与 Tests 的 `excludePlatforms` 应为空数组（用 `includePlatforms` 锁 Editor 比 excludePlatforms 更明确）。

**3. 每个 Scripts/<Module>/ 创建 `README.md`**（13 个 README，含 Editor）：

每个 README.md 不超过 5 行：
```markdown
# WenWu.<Module>

参见 `docs/architecture.md §2.2 M<n>. WenWu.<Module>`。

**负责**：<从 §2.2 摘抄一句>
**不负责**：<从 §2.2 摘抄一句>
**依赖**：<从 §5.2 摘抄>
```

**4. 创建 ScriptableObjects + Prefabs + Scenes 等顶级文件夹**（按 architecture.md §4.1）：
```
Assets/ScriptableObjects/
├── Jokers/
├── Lords/
├── Bonds/
├── Enhancements/
├── Seals/
├── Sutras/
├── Themes/
└── Blinds/

Assets/Prefabs/
├── UI/
└── VFX/

Assets/Sprites/         (空)
Assets/Audio/           (空)
Assets/Resources/       (空)
Assets/Scenes/Main.unity  (已存在，Task 0.2.1 创建)
```

每个 ScriptableObjects 子目录放一个 `.gitkeep` 空文件（防止 git 不收录空目录）。

**5. 静态结构核对**（**2026-05-15 修订**，详 ADR-006）：
- 本任务只做**目录结构 + asmdef 配置 + README 占位**的静态落地
- **不做**运行时 / 编译期 DAG 实机验证
- 原因：Unity 6 下空 asmdef（无 `.cs` 文件）会被直接跳过编译，因此 0.2.2 阶段无法对 DAG 做有效实机检测
- **DAG 实机验证 + Console 零 warning** 已推迟至 Phase 1 Task 1.0（届时各 asmdef 已有 .cs，Unity 才会真做 DAG 校验）

**验收清单**（**2026-05-15 修订**）：
- [ ] `Assets/Scripts/` 下 13 个模块文件夹 + 子目录全部按 architecture.md §4.1 创建
- [ ] 13 个 `.asmdef` 文件存在，name / references 按上表配置
- [ ] Editor / Tests 两个 asmdef 的 `includePlatforms = ["Editor"]`
- [ ] 每个 Scripts/<Module>/ 含 README.md（13 个）
- [ ] `Assets/ScriptableObjects/{Jokers,Lords,Bonds,Enhancements,Seals,Sutras,Themes,Blinds}` 8 个子目录存在，每个有 `.gitkeep`
- [ ] `Assets/Prefabs/{UI,VFX}` 2 个子目录存在
- [ ] `Assets/Sprites/` / `Assets/Audio/` / `Assets/Resources/` 存在（可空）
- [ ] **静态 DAG 审查**：13 个 asmdef 的 references 字段逐行核对 `architecture.md §5.2` 表，目视确认无环
- [ ] **Warning 记录**：贴出 Unity Console 当前所有 warning 原文。若全部是 "Assembly for Assembly Definition File '...' will not be compiled, because it has no scripts associated with it"，标注为"预期，将在 Phase 1 加入首个 .cs 后自动消失"
- [ ] **未创建任何 .cs 文件**（除 asmdef 外）

**禁区**（明确不要做）：
- 不要写任何业务代码（任何 .cs 文件，含枚举、含 stub class、含 partial class）
- 不要创建 architecture.md §4.1 之外的文件夹
- 不要装 Unity Test Framework 之外的任何包
- 不要碰 ProjectSettings 文件
- 不要在 asmdef 里启用 `allowUnsafeCode` 或 `noEngineReferences`
- 不要为了通过 DAG 验证人为添加占位 `.cs` 文件（违反 Walking Skeleton 清洁度）
- 不要 commit（git 操作属于 Task 0.2.3）

**预估时间**：1h（13 个 asmdef + 13 个 README + 静态结构核对；运行时验证已推迟）

---

#### Task 0.2.3: 配置 .gitignore + 初始化 git（用户执行）

**目标**：仓库可正确 commit Unity 工程，忽略 Library/Temp 等本地缓存。

**前置**：Task 0.2.1 / 0.2.2 都已完成，Unity 项目已搭好骨架。

**步骤**（在 PowerShell 中按顺序执行）：

**1. 在 `E:\wen_wu\` 创建 `.gitignore`** —— 内容如下（基于 https://github.com/github/gitignore/blob/main/Unity.gitignore，**但去掉所有开头的 `/`**，详 ADR-007）：

```gitignore
# Unity .gitignore — patterns intentionally NOT anchored to root,
# so they match at any depth (this repo has Unity project at WenWu_card/).
#
# Based on https://github.com/github/gitignore/blob/main/Unity.gitignore
#
[Ll]ibrary/
[Tt]emp/
[Oo]bj/
[Bb]uild/
[Bb]uilds/
[Ll]ogs/
[Uu]ser[Ss]ettings/

# MemoryCaptures can get excessive in size.
[Mm]emoryCaptures/

# Recordings can get excessive in size
[Rr]ecordings/

# Uncomment this line if you wish to ignore the asset store tools plugin
# /[Aa]ssets/AssetStoreTools*

# Autogenerated Jetbrains Rider plugin
[Aa]ssets/Plugins/Editor/JetBrains*

# Visual Studio cache directory
.vs/

# Gradle cache directory
.gradle/

# Autogenerated VS/MD/Consulo solution and project files
ExportedObj/
.consulo/
*.csproj
*.unityproj
*.sln
*.suo
*.tmp
*.user
*.userprefs
*.pidb
*.booproj
*.svd
*.pdb
*.mdb
*.opendb
*.VC.db

# Unity3D generated meta files
*.pidb.meta
*.pdb.meta
*.mdb.meta

# Unity3D generated file on crash reports
sysinfo.txt

# Builds
*.apk
*.aab
*.unitypackage
*.app

# Crashlytics generated file
crashlytics-build.properties

# Packed Addressables
[Aa]ssets/[Aa]ddressable[Aa]ssets[Dd]ata/*/*.bin*

# Temporary auto-generated Android Assets
[Aa]ssets/[Ss]treamingAssets/aa.meta
[Aa]ssets/[Ss]treamingAssets/aa/*

# Claude / AI session files (don't commit local AI state)
.claude/
```

**2. 执行 git 初始化**（在 `E:\wen_wu\` 目录下）：

```powershell
cd E:\wen_wu
git init -b main
git status   # 应只显示 .gitignore / CLAUDE.md / docs/ / WenWu_card/ 部分内容；不应显示 Library/ Temp/
```

**3. 检查 `.gitignore` 是否生效**：

```powershell
git status --short | Select-String -Pattern "Library|Temp|Logs|obj" -NotMatch
# 应不输出任何带这些目录的行
git status --ignored
# 确认 Library/ Temp/ Logs/ 显示为 ignored
```

**4. 配置 git LFS（可选但推荐）** —— Unity 项目常有大资源，提前装：

```powershell
git lfs install
# 创建 .gitattributes 处理二进制资源
```

`.gitattributes` 内容：
```
# Unity binary assets via LFS
*.psd filter=lfs diff=lfs merge=lfs -text
*.png filter=lfs diff=lfs merge=lfs -text
*.jpg filter=lfs diff=lfs merge=lfs -text
*.tga filter=lfs diff=lfs merge=lfs -text
*.fbx filter=lfs diff=lfs merge=lfs -text
*.wav filter=lfs diff=lfs merge=lfs -text
*.mp3 filter=lfs diff=lfs merge=lfs -text
*.ogg filter=lfs diff=lfs merge=lfs -text
*.unity filter=lfs diff=lfs merge=lfs -text  # 大场景文件，骨架版无所谓
```

> 骨架版基本无大资源，LFS 装上即可，不强求 push 时分流。

**5. 首次 commit**：

```powershell
git add .gitignore .gitattributes
git commit -m "chore: add Unity .gitignore and .gitattributes"

git add CLAUDE.md docs/
git commit -m "docs: add Phase 0 design documents (CLAUDE.md + 3 design docs)"

git add WenWu_card/
git commit -m "chore: initial Unity project skeleton (12 asmdef modules)"
```

→ 这样分 3 个 commit 而不是 1 个 big commit，便于回滚某一层。

**验收清单**：
- [ ] `E:\wen_wu\.gitignore` 存在且为上面 Unity 模板内容
- [ ] `E:\wen_wu\.gitattributes` 存在（含 LFS 配置）
- [ ] `git status` 不显示 `Library/`、`Temp/`、`obj/`、`Logs/`、`UserSettings/`
- [ ] `git status --ignored` 显示这些目录为 ignored
- [ ] `Assets/` `Packages/` `ProjectSettings/` 已被 tracked
- [ ] `git log` 至少 3 个 commit，主分支名 = `main`（不是 `master`）
- [ ] `.claude/` 在 .gitignore 中（避免 AI session 文件入仓）

**禁区**：
- 不要 commit `Library/` `Temp/` `obj/`（任意一个 = 重做）
- 不要用通用 `.gitignore`，必须 Unity 专用
- 不要在 .gitignore 加 `Assets/*.meta` 或 `*.meta` —— **meta 文件必须 commit**（Unity 项目核心规则，否则团队会丢引用）
- 不要 push（Task 0.2.4 才做）

**预估时间**：0.5h

---

#### Task 0.2.4: 推送到 GitHub（用户执行）

**目标**：把 `E:\wen_wu\` 仓库同步到你的 GitHub **私有**仓库，作为远程备份。

**前置**：
- Task 0.2.3 完成，本地有 3 个 commit
- 你有 GitHub 账号 + 已配置 SSH key 或 PAT（Personal Access Token）

**步骤**：

**1. 在 GitHub 网页创建私有仓库**：
- 仓库名：`WenWu_card`（或 `wen_wu`，按你喜好）
- **务必勾选 Private**（私有）
- **不要勾选** "Initialize this repository with README / .gitignore / license" —— 这些本地都已有了，否则 push 时会冲突
- 创建后 GitHub 会给你仓库 URL，形如：
  - SSH：`git@github.com:<你的用户名>/WenWu_card.git`
  - HTTPS：`https://github.com/<你的用户名>/WenWu_card.git`

**2. 在 PowerShell 中执行**（在 `E:\wen_wu\` 目录）：

```powershell
cd E:\wen_wu

# 添加远程（用 SSH 推荐；如果用 HTTPS 替换 URL）
git remote add origin git@github.com:<你的用户名>/WenWu_card.git

# 验证 remote 配置
git remote -v
# 应显示：
# origin  git@github.com:<你>/WenWu_card.git (fetch)
# origin  git@github.com:<你>/WenWu_card.git (push)

# 推送 main 分支并设置 upstream
git push -u origin main
```

**3. 如果用 LFS（Task 0.2.3 步骤 4 装了）**：

```powershell
git lfs push --all origin main
# 把 LFS 对象推送到 GitHub LFS 存储
```

**4. 浏览器验证**：
- 打开你的 GitHub 仓库页面
- 应能看到：`WenWu_card/`、`docs/`、`CLAUDE.md`、`.gitignore`、`.gitattributes`
- 检查 `WenWu_card/Assets/Scripts/` 下 12 个模块文件夹完整出现

**验收清单**：
- [ ] GitHub 上仓库为 **Private**（不是 Public）
- [ ] GitHub 仓库页面能看到 `WenWu_card/`、`docs/`、`CLAUDE.md`
- [ ] `git status` 显示 `On branch main / Your branch is up to date with 'origin/main'`
- [ ] `git log --oneline` 本地与 `git log origin/main --oneline` 一致
- [ ] GitHub 上能浏览到 `Assets/Scripts/Core/WenWu.Core.asmdef` 等 12 个 asmdef

**禁区**：
- ❌ **绝不**推到 Public 仓库——Code 是你的，不要泄漏
- 不要用 `git push --force`（首次推送不需要 force）
- 不要 push `Library/` `Temp/`（应已被 .gitignore 拦截，但若漏拦了**立即**rollback）
- 不要 push 前忘记验证 `git status` —— push 前最后看一眼，没漏文件 / 没多文件

**预估时间**：0.25h（不含 GitHub 网页操作时间）

**⚠ 故障排查**：
- 推送报错 `Permission denied (publickey)` → SSH key 没配，参考 https://docs.github.com/en/authentication/connecting-to-github-with-ssh
- 推送报错 `Updates were rejected because remote contains work` → 你在 GitHub 创建仓库时勾选了初始化文件，要么删除仓库重建（**不勾选**初始化），要么 `git pull --rebase origin main` 合并
- LFS 推送失败 → GitHub 免费账号 LFS 配额 1GB，骨架版应远低于；如有问题先跳过 LFS（`git lfs uninstall`）

---

## §6 进度日志

| 日期 | Task | 状态 | 备注 |
|------|------|------|------|
| 2026-05-14 | — | 项目启动 | 手册 v0.1 完成 |
| 2026-05-14 | Task 0.1.4 | ✅ 完成 | CLAUDE.md 写完 |
| 2026-05-14 | — | 设计讨论 | 主题确定：三国（暂定）。核心比喻：文武 = Mult × Chips。建立 `docs/design-notes.md` 收集设计灵感 |
| 2026-05-14 | — | 设计讨论 (扩展) | 完成 12 条 Idea 评估（Idea-01 至 Idea-12）：三分类小丑、多技能体系、东南西北方位制、主公系统、稀有度四级、AI 生成美术、9 Ante 结构 + 特殊事件、兵法书替代消耗品、羁绊系统、战场地形等。全部整理进 design-notes.md。13 个开放问题挂起，等待用户后续想法和最终确认 |
| 2026-05-14 | — | 设计讨论 (收尾) | 锁定 Q1=A（9 Ante × 3 Blind）、Q2=折中（副将→BOSS 一阶段→二阶段）、Q3=B（仅稀有/传奇有缺陷）、Q4=B（3 类技能：觉醒技砍）、Q5=接受（主公→对手池联动）、Q6=B（事件 2 类）、Q7/Q8/Q9 ✅、Q10=A（仅三国）。新增 **Idea-13: 设计哲学·做减法**（项目元规则）。剩余 Q11/Q12/Q13 推迟到正式写 jokers-design.md 时决定。回顾性"做减法审视"待所有内容确认后再做 |
| 2026-05-14 | — | 项目定位定型 | 新增 **Idea-14 设计边界**（哪些照搬 Balatro / 微调 / 独创）、**Idea-15 机制-主题分离**（DLC-ready 架构）、**Idea-16 项目定位升级**（大众 + Steam + 中日英）、**Idea-17 增量开发原则**（先行版 → EA → 内容更新）。预期周期重定为：先行版 EA 10-12 月，完整版退出 EA 累计 18-24 月。完成率回升至 65-70%（先行版）/ 45-55%（完整版） |
| 2026-05-14 | Task 0.1.1 | ✅ 完成 | `docs/scoring-spec.md` 写完，分 5 Block：§1 概述 + §2 12 种牌型表（**实际超出原 9 种规划**，对齐 Balatro 真实牌型） + §3 8 阶段计分流水线 + §4 12 钩子事件 + 8 小丑模板 + §5 8 增强 + 4 封蜡精确介入规则 + §6 文武语义层 + §7 3 个手算示例（Score = 60 / 736 / 4636，可作回归测试基线） + §8 与 Balatro 差异附录。Idea-18 主公 last 触发已嵌入 §3.5 / §7.3。下一步：Task 0.1.2（jokers-design.md）|
| 2026-05-14 | — | **重大决策：骨架版前置阶段** | 用户提出"全方位极简"——只做主公刘备 + 武将关张 + 文臣诸葛法正 = **5 张小丑**完成内部技术验证 demo（不对外发布）。等同 walking skeleton 模式。**§4 阶段图重构**：插入"骨架版完成"里程碑 + "重新规划期"。Phase 5+ 重定义为"骨架版后的 EA 扩充期"。骨架版完整内容矩阵 + 3 Risk + 退出条件全部记入 `design-notes.md §1.6`。"做减法"5 候选审视由此一次性合并解决（§1.5 标 ✅）。预期周期重定为：骨架版 3-4 月，EA day 1 累计 7-12 月，完整版累计 18-24 月。**Task 0.1.2 范围大幅缩小**：5 张实装设计 + 3-4 个短板候选 + 阵营扩充接口约定 |
| 2026-05-14 | — | Q11/Q12/Q13 全部锁定 | **Q11 花色↔方位**：♠北骑 / ♥南水 / ♦西山 / ♣东弓（颜色 / 历史地理 / 兵种 / 阵营暗示四层映射连贯，♣ 留中立/晋避免与魏争夺骑兵语义）。**Q12 Rank 2-10**：方案 A 军衔系分组命名——民兵（2-4）/ 步卒（5-7）/ 精锐（8-10），数值层不变。**Q13 J/Q/K/A**：偏将 / 军师 / 主帅 / 神将——"军师"取代 Queen 避性别问题，"主帅"取代"主公"避与主公牌独立槽位概念混淆。开放问题表 13 个全部 ✅。详见 design-notes.md §3.1 / §3.2 |
| 2026-05-14 | Task 0.1.2 | ✅ 完成 | `docs/jokers-design.md` 写完，分 3 Block。**§2 骨架版 5 张完整规格**（刘备 T1+主公 last / 关羽 T5 条件 / 张飞 T1 / 诸葛 T4 / 法正 T3+短板）。**§3 4 短板候选**（法正狂傲实装 + 吕布骄兵阵容型 / 周瑜盛年回合型 / 庞统风险概率型纸面，覆盖 4 种短板机制类型）。**§4 桃园羁绊**结构性代价机制 + `BondDefinition` 多羁绊接口预留。**§5 阵营扩充接口** 5 条约定（Faction enum 5 值 / 协同公式 K=3 ×1.2 / `HasAllyFaction` 统一 API 禁止硬编码 / 主公-阵营 build path / 冲突暂不实装）。**§6 Phase 5+ 候选 25 张**，8 模板全覆盖，但普通/罕见缺口需 EA 期补 15-26 张。**§7 钩子对照**+ **§8 验收追踪** 含 10 项数值占位调整指南。下一步：Task 0.1.3（architecture.md）|
| 2026-05-14 | Task 0.1.3 | ✅ 完成 | `docs/architecture.md` 写完，分 3 Block。**Phase 0 设计文档 3/3 全部完成**。**§2** 12 模块拓扑 DAG（Core → Cards → Scoring → Jokers → {Bonds, Factions} → Run → {GameLoop, UI}，Theme 隔离）。**§3+§4** 命名空间 `WenWu.<Module>` + 完整 Unity 文件夹结构 ASCII 树。**§5** asmdef 依赖图 + 4 条强制规则（DAG / UI 反向控制 / Theme 隔离 / Tests 例外）。**§6** 数据类签名 + **状态分层澄清**（ScoringContext per-hand / RunState per-Run）。**§7** ScoringPipeline 8 阶段类（含 Stage 4 子流水线 + Stage 6 子阶段顺序 + 3 条不变量）。**§8** EventBus 强类型 12 事件 + 订阅生命周期 + 主公 last 由 Pipeline 显式控制（非 EventBus 自动派发）+ 防递归约束。**§9** 9 类 SO 资产清单（`[SerializeReference]` 模式）。**§10** 跨模块 API（IJokerEffect 含 5 张骨架 effect 伪代码、IFactionApi、FactionSynergyResolver、BondManager、ThemeRegistry）。**§11** 事件总表整合三处来源。**§12** EA 扩充接口预留点 10 条 + 明确"联机/排行/成就不预留"。**§13** Codex 实装路径提示（Phase 0.2-4 各阶段任务）。下一步：进入 Module 0.2 Codex 任务（Task 0.2.1 创建 Unity 项目）|
| 2026-05-15 | — | **Phase 0 一致性审视** | 跨 3 份文档审视发现 3 处不一致：①（高）`scoring-spec.md §7.3 Example 3` 中刘备/法正/凤雏的设计与 `jokers-design.md §2 / §6` 骨架版实装不一致——已在 Example 3 顶部加 Disclaimer 块，声明该例子仅作教学演算用、不作 Codex 实装目标；②（中）`scoring-spec.md §3.7 6.4` 描述"地形 Voucher 在 Stage 4.1 累加"与 `architecture.md §7.5` 的"Stage 6.4 主动 Apply"不一致——已统一为 architecture 方案（骨架版无 Voucher 系统，地形通过 `ITerrainEffect.Apply(ctx)` 在 6.4 触发）；③（低）法正占位数值 +12 vs +10、凤雏 T7 vs 庞统 T3+短板 已在 Disclaimer 中一并覆盖。**无重大架构变动**，3 份文档可直接喂给 Codex |
| 2026-05-15 | Task 0.2.1-0.2.4 | 📋 卡片扩充 | `BUILD_PLAN.md §5` 中 Task 0.2.1-0.2.4 草卡扩充为完整 Codex / 用户任务卡片：**0.2.1**（Codex）含前置确认（Unity 版本 / CompanyName）+ Unity Hub 嵌套层防坑提示 + 8 项验收 + 9 项禁区；**0.2.2**（Codex）含 13 个 asmdef 完整 references 表（按 architecture.md §5.2）+ ScriptableObjects 8 子目录 + DAG 故意循环测试步骤 + .gitkeep 防空目录；**0.2.3**（用户）含完整 Unity .gitignore 模板（含 `.claude/` 隔离）+ .gitattributes LFS 配置 + 分 3 commit 策略；**0.2.4**（用户）含 GitHub Private 仓库创建指南 + SSH/HTTPS 双方案 + 3 项常见故障排查。**预估总耗时**：Codex 2h（0.2.1 + 0.2.2）+ 用户 0.75h（0.2.3 + 0.2.4）|
| 2026-05-15 | Task 0.2.1 | ✅ 完成 | Codex 执行：Unity 项目创建。**关键发现**：Unity 6 自带"2D 模板"实际是 **2D URP Template**（含 `com.unity.render-pipelines.universal`），违反原卡片"不要 URP/HDRP"禁区。Codex 停在歧义点报告冲突。Claude 拍板选**路径 1：empty project + Built-in Render Pipeline**——用 `Unity.exe -createProject` 命令行创建空项目，手动 Orthographic 主摄。前置确认：Unity `6000.4.6f1`，CompanyName = `Malenia_blade`。Editor 启动无报错，能 Play 空场景。1 个 warning：`Input Manager deprecated`（非阻塞，Phase 1+ 视情况切 Input System）。**教训写入 ADR-005** |
| 2026-05-15 | Task 0.2.2 | ✅ 完成（修订版） | Codex 执行：12 模块 + Editor + Tests = 13 个 asmdef + 13 个 README + 8 个 ScriptableObjects 子目录（各 .gitkeep）+ Prefabs/UI VFX + 空 Sprites/Audio/Resources。**暴露原卡片设计缺陷**：原验收清单同时要求"无 .cs"+"Console 零 warning"+"实跑 DAG 循环依赖验证"——Unity 6 空 asmdef 跳过编译，三者**无法一次满足**。Codex 临时建探针工程后停下报冲突，Claude 拍板**修订验收清单**：去掉运行时 DAG 实跑 + 零 warning 项（推迟至 Phase 1 Task 1.0），改为"静态 DAG 审查"。Codex 清理探针工程、按修订版完成。**教训写入 ADR-006**：未来任务卡片必须分离"静态结构验证"和"运行时/编译期验证"项 |
| 2026-05-15 | Task 0.2.3 | ✅ 完成（含恢复） | **用户当时有紧急事，授权 Claude 一次性代劳 git 操作**。过程中遇到两次大坑：**①** 原 `.gitignore` 用 `/Library/` 等开头斜杠（GitHub Unity 模板默认假设仓库根 = Unity 项目根），但本项目仓库根 = `E:\wen_wu\`，Unity 项目在 `WenWu_card/` 子目录 → 规则不生效 → commit 3 一次性塞入 13856 个 Library/Logs/Temp/UserSettings 缓存文件。**②** Claude 用 `git reset --hard 8f5619e` 回退（错以为只动 git 索引），实际**删除了工作树里所有 commits 2+3 新增的磁盘文件**（CLAUDE.md、codex读我.md、docs/、WenWu_card/ 全没了）→ 用 `git reflog` 找到坏 commit hash `ab92232` → `git reset --hard ab92232` 恢复 → 改用 `git reset --mixed`（不删工作树）+ Write 工具重写 `.gitignore`（去掉开头斜杠让规则在任何深度生效）+ `git commit --amend` 替换 commit 1 → 重做 commit 2 / commit 3。最终 3 commit：`c574855` `.gitignore` / `7310620` docs / `8399d98` Unity skeleton（156 files，正确排除 Library/Temp/Logs/UserSettings）。**教训写入 ADR-007**：`.gitignore` 在仓库根 ≠ Unity 项目根的双层结构下必须**全部去掉开头斜杠**；以及 `git reset --hard` 真的会删工作树文件，反悔用 `--mixed`（默认）|
| 2026-05-15 | Task 0.2.4 | ✅ 完成 | 用户执行：在 GitHub 建 `FredZhaoZhao/WenWu_card`（初始误建为 Public，已提醒改 Private——用户出门前确认改 Private 但 Claude 无 `gh` CLI 无法代操作，留作用户回来后手动改）。HTTPS push origin main 成功：190 objects / 425.71 KiB / `[new branch] main -> main` / `branch 'main' set up to track 'origin/main'`。**Phase 0 整体闭环**：4 份设计文档 + Unity 骨架（13 asmdef）+ git 历史（3 commit）+ 远端备份。下一步：Phase 1 Task 1.0（待 Claude 写卡片：实装第一行 `WenWu.Core` 代码 + 同时实跑 DAG / Console 零 warning 验收）|
| 2026-05-15 | — | **Phase 0 完成** | 设计 + 项目骨架 + git + GitHub 全闭环。3 条 ADR（005 Built-in / 006 静态运行时分离 / 007 .gitignore 双层结构）已写入 §7。下一阶段进入 **Phase 1：核心循环 + 基础数据类**——首张卡片 Task 1.0 由 Claude 拟，让 Codex 实装 `WenWu.Core` 5 枚举 + `IRngService` 接口，同时收掉 Phase 0 推迟的两个验收项（实跑 DAG / Console 零 warning）|

---

## §7 架构决策记录（ADR）

### ADR-001：项目命名 WenWu_card
- 日期：2026-05-14
- 决策：项目正式名 `WenWu_card`；C# 命名空间根 `WenWu`；Unity ProductName 同名。
- 理由：用户指定。

### ADR-002：小丑系统采用 ScriptableObject + 事件订阅
- 日期：2026-05-14
- 决策：每张小丑 = 一个 ScriptableObject asset + 一个 effect 脚本（可复用）；所有小丑通过 EventBus 订阅游戏事件。
- 理由：避免 150 个独立类；"加新小丑"应是配数据，不是写代码。
- 代价：初期架构搭建成本高，但回报巨大（一个晚上能加 5 张新小丑而不是 1 张）。

### ADR-003：文档优先，先规范再代码
- 日期：2026-05-14
- 决策：Phase 0 必须先完成 3 份设计文档（scoring-spec / jokers-design / architecture），再开始任何代码。
- 理由：计分流水线和小丑系统设计错的代价 = 重写。文档强制把决策摆到台面上。

### ADR-004：双 AI 分工 — Claude 总指挥 / Codex 执行
- 日期：2026-05-14
- 决策：Claude 负责设计、拆任务、审查；Codex 负责具体代码实现。
- 理由：分摊上下文压力；每个 AI 单次只处理一小块，准确度更高。

### ADR-005：Unity 6 + Built-in Render Pipeline（不用 URP）
- 日期：2026-05-15
- 背景：Unity 6 自带 2D 模板已演化为 `2D URP Template`，自动包含 `com.unity.render-pipelines.universal`。沿用此模板会引入 RP Asset / 2D Renderer Data / sample scene 等骨架版用不上的资产。
- 决策：用 `Unity.exe -createProject <path>` 命令行创建**空项目**（默认 Built-in Render Pipeline），手动设置 Main Camera Orthographic + Project Settings。**不安装** URP / HDRP / Render Pipeline Asset。
- 理由：
  1. Walking Skeleton 清洁度——骨架版只装真正用得上的东西
  2. 2D 卡牌游戏不需要渲染管线层的复杂度，Built-in 渲染 sprite 完全够用
  3. URP 在 Unity 6 是"默认"不等于"必须"——Built-in 在 Unity 6 仍完全受支持
  4. 避免后期"为什么用 URP / 为什么 2D Renderer Data 这样配"等额外学习负担
- 代价：未来若需要 URP 特性（2D 灯光、Sprite Shape 高级渲染等），需迁移成本。但骨架版 → EA 期间不需要这些特性。
- 推迟：Phase 5+ EA 期若实际需要 URP 特性再评估迁移。

### ADR-006：任务卡片验收清单 — 静态结构验证与运行时/编译期验证必须分离
- 日期：2026-05-15
- 背景：Task 0.2.2 原验收清单同时包含"只建 .asmdef 不建 .cs"、"Console 零 warning"、"实跑 DAG 循环依赖检测"三项。Unity 6 下空 asmdef（无 .cs）会被直接跳过编译，导致：(a) "无 .cs" 和 "实跑 DAG" 物理冲突——没代码 Unity 不编译就不会触发 DAG 校验；(b) "无 .cs" 和 "零 warning" 物理冲突——空 asmdef 必然报 "no scripts associated" warning。Codex 临时建占位 .cs 探针工程绕过，违反 Walking Skeleton 清洁度。
- 决策：未来所有任务卡片的验收清单按以下两类分离：
  - **静态结构验证**：文件存在、文件内容、依赖字段配置、命名约定等——可在不编译的情况下核对
  - **运行时 / 编译期验证**：Console 输出、编译结果、循环依赖检测、单元测试通过——必须有真实代码才能验证
- **不允许在同一任务的验收清单中同时要求"零代码"和"运行时验证通过"**。两类要么分别属于不同任务、要么是后续任务的验收项。
- 理由：任务卡片是契约，必须可一次性满足。模糊或自相矛盾的契约会让 Codex 选择"绕过"（如临时塞占位代码），破坏项目清洁度。
- 应用：Task 0.2.2 修订版去掉运行时 DAG / 零 warning，改为"静态 DAG 审查"+"warning 原文记录"；Phase 1 Task 1.0 在添加首个 `.cs` 后承接运行时 DAG 验证。

### ADR-007：.gitignore 模式在多层项目结构下必须去掉开头斜杠
- 日期：2026-05-15
- 背景：GitHub 官方 Unity .gitignore 模板（`/Library/`、`/Temp/` 等）**默认假设仓库根 = Unity 项目根**。本项目仓库根 `E:\wen_wu\`，Unity 项目在 `WenWu_card/` 子目录——这种双层结构下，开头 `/` 表示"只匹配仓库根"，导致 `WenWu_card/Library/`、`WenWu_card/Temp/` 等不被忽略。Task 0.2.3 首次 commit 一次性塞入 13856 个 Unity 缓存文件，必须 reset + 修复 .gitignore 重做。
- 决策：本项目 `.gitignore` 所有路径模式**去掉开头 `/`**，使规则匹配任何深度。完整 .gitignore 见 `Task 0.2.3 §5` 步骤。
- 理由：
  1. 仓库根设在 `E:\wen_wu\` 是有意的——为容纳 `docs/`、`CLAUDE.md`、`codex读我.md` 等非 Unity 工程内容
  2. 改成"仓库根 = Unity 项目根"需要把 docs 等移到子目录，破坏项目入口文档的可见性
  3. 去掉开头 `/` 让 GitHub Unity 模板规则在任何深度生效，副作用极小（不会误伤——`Library/` 字面就是 Unity 缓存目录的标准命名）
- 副教训（不立 ADR，写入 §6 进度日志）：`git reset --hard` 真的会删工作树文件——只动 git 索引的是 `git reset --mixed`（默认）或 `--soft`。回退要保留磁盘内容时**绝不要 `--hard`**。

---

## §8 术语表

| 中文 | 英文 / 代号 | 含义 |
|------|----------|------|
| 出牌 | Played Hand | 玩家选中并打出的最多 5 张牌 |
| 计分牌 | Scoring Cards | 出的牌中实际被牌型识别为有效的牌 |
| 手牌 | Hand | 玩家当前手上的所有牌（默认 8 张） |
| 牌组 | Deck | 整个 run 的牌库（默认 52 张） |
| 弃牌 | Discard | 把手牌中的一些丢弃后重新摸 |
| 筹码 | Chips | 计分公式左半部分 |
| 倍率 | Mult | 计分公式右半部分（最终分数 = Chips × Mult） |
| Blind | Blind | 一关，需要打到目标分数 |
| Ante | Ante | 一组 Blind（3 个：Small / Big / Boss） |
| Boss Blind | Boss Blind | Ante 的最后一关，带特殊限制 |
| 小丑 | Joker | 提供加成的常驻卡（手牌区外，最多 5 张） |
| 增强 | Enhancement | 卡牌本身的修饰（金 / 玻璃 / 钢 / 石…） |
| 封蜡 | Seal | 卡牌右上角的徽记，按颜色触发不同效果 |
| 钩子 | Hook | 计分流水线中可被介入的时机点 |
| 触发器 | Trigger | 小丑订阅某个游戏事件的方式 |
| 事件总线 | EventBus | 全局事件广播系统 |
| 计分流水线 | Scoring Pipeline | 从出牌到分数落地的完整处理链 |
| 券 | Voucher | 商店中可购买的永久增益（暂保留，可能改名"诏书"）|
| 塔罗 | Tarot | 一次性使用、修改卡牌或资源的消耗卡（项目主题化为"文韬书"）|
| 主公 | Lord | 独立于小丑槽的核心 Joker，同阶段内**最后触发**，提供阵营协同枢纽 |
| 阵营协同 | Faction Synergy | 主公在场时同阵营小丑获得的额外加成（Stage 6.2）|
| 短板技 | Flaw Skill | 仅稀有/传奇 Joker 携带的负面技能（Stage 6.5 独立触发）|
| 常驻技 | Passive Skill | Joker 持续生效的技能（订阅 OnCardScored 等高频事件）|
| 限定技 | Conditional Skill | 满足特定条件才触发的 Joker 技能 |
| 觉醒技 | Awakened Skill | 第 4 类技能槽，**Phase 5+ 才评估实装**（做减法砍）|
| 兵法书 | Sutra | 三国主题化的消耗品总称（替代 Balatro 的 Tarot/Planet/Spectral）|
| 文韬书 | Wen-Tao Sutra | 修改卡牌或资源的消耗品（替代 Tarot）|
| 武略书 | Wu-Lue Sutra | 升级牌型数值的消耗品（替代 Planet）|
| 奇门书 | Qi-Men Sutra | 罕见且强力的消耗品（替代 Spectral，规模削减至约 10 张）|
| 武功 / 文治 | Martial / Civil | Chips × Mult 的叙事层别名（机制层仍是 Chips/Mult）|
| 北骑 / 南水 / 西山 / 东弓步阵 | N/S/W/E suits | ♠/♥/♦/♣ 的主题化命名（机制层仍 4 花色）。**绑定**：♠北骑（魏）/ ♥南水（吴）/ ♦西山（蜀）/ ♣东弓（中立/晋）|
| Rank 命名分组 | Rank Tiers | 2-4 民兵 / 5-7 步卒 / 8-10 精锐（命名层分组，数值层仍按单 rank 独立）|
| 偏将 / 军师 / 主帅 / 神将 | J/Q/K/A naming | 普通卡 J/Q/K/A 的军衔命名。"军师"避 Queen 性别问题；"主帅"≠"主公"（主公是独立槽位的 Joker）|
| 桃园三义 | Taoyuan Bond | 骨架版唯一羁绊（刘备+关羽+张飞），Stage 6.3 触发 ×Mult |
| 羁绊槽 | Bond Slot | 同一时刻最多激活的羁绊数（骨架版上限 1）|
| 阵营协同公式 K | Faction Synergy Threshold | 触发 Stage 6.2 所需的同阵营小丑数（含主公；骨架版默认 K=3）|
| HasAllyFaction | Faction Query API | 阵营条件检查统一 API（禁止硬编码 LINQ 查询，详 `jokers-design.md §5.4`）|
| BondDefinition | Bond SO | 羁绊配置 ScriptableObject 类型 |
| 原型偏见 | Prototype Bias | 唯一样本成为整个系统设计基准的风险（短板技 Risk 2）|
| 计分上下文 | ScoringContext | per-hand 临时状态（chips/mult/当前牌型/计分牌），结算后丢弃。在 `WenWu.Scoring` |
| Run 状态 | RunState | per-Run 持久状态（牌组/手牌/小丑/主公/羁绊/Blind/Ante/金钱/累计 score）。在 `WenWu.Run` |
| 强类型事件 | Strongly-Typed Event | EventBus 用泛型 + 12 个事件类，编译期类型检查（详 `architecture.md §8.1`）|
| `[SerializeReference]` 模式 | SerializeReference Pattern | Unity 序列化抽象接口的具体实现实例（用于 IJokerEffect 等多态字段）|
| asmdef DAG | asmdef DAG | 编译单元依赖图必须无环；引入循环 = 编译失败（设计护栏，不要手动绕过）|
| 计分流水线 8 阶段 | Pipeline Stages 0-8 | 详见 `scoring-spec.md §3`，主公永远在同阶段内 last |

---

## §附录: 下一阶段预览（Phase 0 完成后再细化）

**Phase 1: 卡牌数据层**
- 实现 `Card` / `Suit` / `Rank` 数据结构
- 实现 `Deck`（洗牌、抽牌、放回、查询）
- 实现 `Hand`（容量限制、选中、出牌、弃牌）
- EditMode 单元测试覆盖

**Phase 2: 计分引擎**
- `HandEvaluator`（牌型识别）
- `ScoringPipeline`（按规范实现）
- 控制台 demo：输入 5 张卡 + 0 张小丑，输出可手算验证的分数

（其他阶段当前不细化，避免提前过期）

---

## §使用说明

**新会话起手：**
1. 先读本文件（特别是 §1、§2、§4、§5、§6）
2. 看 §6 进度日志，确认当前位置
3. 看 §5 找下一个未完成任务
4. 按 §3 格式生成任务卡片

**任务完成后：**
1. 更新 §6 进度日志
2. 如有架构决定，加 ADR 到 §7
3. 如有新术语，加到 §8

**手册版本：**
- 每次结构性修改，更新 frontmatter 的 `version` 和 `last_updated`
- 重大调整在 §6 用一行说明

---

**手册结束。当前应执行的下一个任务：Task 0.2.1（Codex 创建 Unity 项目）。**

**Phase 0 已 100% 就绪**（2026-05-15 夜审视通过）：
- 3 份设计文档完整且互相一致（详 §6 进度日志 2026-05-15 一致性审视条目）
- 4 张 Task 0.2.x 任务卡片完整可执行（详 §5 Module 0.2）

**用户下一步动作**（醒后按顺序执行）：
1. **复制 §5 Task 0.2.1 完整内容**（"目标"到"预估时间"全部）→ 喂给 Codex → 等 Codex 完成 → 验收清单逐项核对
2. **复制 §5 Task 0.2.2 完整内容** → 喂给 Codex → 等完成 → 验收
3. **用户自己**按 §5 Task 0.2.3 步骤执行（PowerShell 命令已逐条列出）
4. **用户自己**按 §5 Task 0.2.4 步骤执行（含 GitHub 私有仓库创建）

→ Phase 0 完整闭环后进入 Phase 1（Codex 实装 §6 数据类 + §7 ScoringPipeline）。
