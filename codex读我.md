# Codex 读我（当前工作指令）

> 这是 Codex 的**当前**工作指令。读完本文件 + 它指向的文档即可开干，不要去翻历史任务。
>
> **文件机制**：每次任务完成 → 用户删除"⏳ 当前任务"段 + 反馈区 → 粘贴下一张卡片。BUILD_PLAN.md §5 是任务卡片归档（永不删），§6 是进度日志。

---

## §A 你是谁，项目是什么（永久段，不要修改）

- 你是 **Codex**，本项目的**代码执行者**
- 项目是 **WenWu_card**：三国题材 Balatro-like 扑克 roguelike，Unity 2D 引擎
- **总指挥** = Claude（在另一个会话里）—— 负责设计文档 + 任务拆解 + 代码审查
- **决策者 + 测试者** = 用户（不写代码，不接受你跳过验收清单）
- 项目根目录：`E:\wen_wu\`
- 平台：Windows 11 + PowerShell（命令请用 PowerShell 语法，不是 bash）

## §B 必读文档（按顺序）

每次开新任务都按这个顺序读一遍，**不要跳过**：

1. **`CLAUDE.md`**（项目入口，2 分钟）
2. **`docs/BUILD_PLAN.md` §1 §2 §3**（项目目标 + 角色分工 + 任务卡片规范，5 分钟）
3. **本文件 §C 当前任务**段引用的所有上游文档（看任务再决定要不要读 scoring-spec / jokers-design / architecture）

如果是首次接触本项目，**额外读** `docs/architecture.md §2 §3 §4`（10 分钟，建立模块认知）。

## §C 工作规则（雷打不动）

1. **严格按"当前任务"的验收清单做**——超出验收清单的事**不做**（哪怕你觉得"顺手就修了"也不做）
2. **严格遵守"禁区"段**——越界 = 任务作废，重做
3. **不要主动 commit / push**——所有 git 操作归用户。你可以**建议**，但不要执行
4. **完成后不开始下一项**——等用户在本文件粘贴下一张卡片再动
5. **遇到歧义 / 缺数据 / 跟设计文档冲突 → 停下**，写在 §E 反馈区，等用户回复。**不要靠"自行补完"绕过歧义**
6. **数值占位允许调整**（详 `jokers-design.md §8.3`）；**事件 / 条件 / 触发顺序约束不允许动**——后者改动需 Claude 决议
7. **PowerShell 不是 bash**：用 `$env:VAR` 不是 `$VAR`，`if ($?) {}` 不是 `&&`，`$null` 不是 `/dev/null`
8. **本文件与 BUILD_PLAN.md §5 内容若有差异，以 BUILD_PLAN.md 为准**（本文件是工作副本）

---

## 🛑 Codex 待机中（无当前任务）

**最后任务**：Task 0.2.2 已完成（2026-05-15）—— 详见下方 §E 反馈区归档。

**为什么待机**：
- 下一步是 **Task 0.2.3（.gitignore + git init）+ Task 0.2.4（推送 GitHub）**
- 这两个任务**由用户执行**（git 操作归用户，AI 不接）
- 用户完成 0.2.3 + 0.2.4 后，Claude 会贴 **Phase 1 Task 1.0** 卡片到此处

**如果你（Codex）被误调用**：
1. **不要**重新执行 0.2.2（已完成）
2. **不要**主动开始 0.2.3 / 0.2.4（这是用户的任务，不是你的）
3. **不要**自己写 Phase 1 任务卡片（这是 Claude 的事）
4. 正确响应：回复用户"Codex 当前无任务，等待 Claude 贴下一张卡片"

**Phase 1 Task 1.0 预告**（届时正式卡片以 Claude 贴出为准）：
- 实装 `WenWu.Core` 最小内容（5 个枚举 + `IRngService` 接口）→ 让第一个 asmdef 真编译
- 实装 `WenWu.Cards.Card` 类（属性 + `GetRankChips` 方法）→ 让第二个 asmdef 编译并依赖 Core
- **届时一并完成被推迟的两个验收项**：
  1. 实跑 DAG 循环依赖检测（Core → Cards 临时反向 → Unity 报错 → 撤销）
  2. Unity Console 零 warning（empty-asmdef warning 应在此时消失）

---

## §D 完成后流程

1. 把"验收清单"逐项 ✅ 写在 §E 反馈区
2. 在 §E 列出**实际执行的步骤**（如与"步骤建议"有差异，说明原因）
3. 在 §E 贴出 Unity Console 完整输出（任何 warning 都贴原文）
4. **不要**自动开始 Task 0.2.3——等用户检查 §E 后更新本文件

> 想自动化 git commit？**不行**。git 操作归用户，你只能**建议**commit message。

---

## §E Codex 反馈区（任务执行中 / 完成后写这里）

### Task 0.2.1 收尾确认

- `2026-05-15` 用户已在 Unity Editor 中打开 `E:\wen_wu\WenWu_card` 并手动点击 `Play`。
- 用户反馈结果：`Game` 视图为黑灰色空场景背景，符合空场景预期。
- 因此 **Task 0.2.1 视为完成**。
- 保留 warning 原文（来自 0.2.1）：
  - `This project uses Input Manager, which is marked for deprecation. To manage input in your project, use the <a href="https://docs.unity3d.com/Packages/com.unity.inputsystem@latest">Input System package</a> instead.`

### 前置确认问题

1. Task 0.2.2 无新增前置确认，沿用已完成的 0.2.1 项目状态：
   - Unity：`6000.4.6f1`
   - CompanyName：`Malenia_blade`
2. 用户/Claude 已拍板修订：
   - **不接受**为通过错误验收项而向项目或探针工程中塞占位 `.cs`
   - Task 0.2.2 改按**静态结构验证**执行
   - Unity 6 下空 asmdef 的运行时 warning 与 DAG 实机验证，均不再视为本卡强制项

### 执行过程记录

已按要求阅读：
- `CLAUDE.md`
- `docs/BUILD_PLAN.md` §1 §2 §3
- `docs/architecture.md` §2.2 §3.2 §4.1 §5.2
- `codex读我.md` 当前任务卡片

Task 0.2.2 实际执行：
1. 已把当前任务卡片切换为 `Task 0.2.2`。
2. 已创建 `Assets/Scripts/` 下 13 个模块根目录与卡片要求的全部子目录：
   - `Core`
   - `Cards/Enhancements` `Cards/Seals`
   - `Scoring/Events` `Scoring/Stages`
   - `Jokers/Lord` `Jokers/Effects`
   - `Bonds`
   - `Factions`
   - `Sutras/WenTao` `Sutras/WuLue` `Sutras/QiMen`
   - `Run`
   - `GameLoop/Blinds` `GameLoop/Turns`
   - `UI/Battle` `UI/Shop` `UI/RunOverview`
   - `Theme`
   - `Editor`
   - `Tests/Scoring` `Tests/Jokers` `Tests/Bonds`
3. 已创建 13 个 `.asmdef`，文件名 / `name` / `references` / `includePlatforms` / `autoReferenced` 均按 `docs/architecture.md §5.2` 落地。
4. 已创建 13 个 `README.md`，并收紧到每个 **5 行**，符合卡片上限。
5. 已创建：
   - `Assets/ScriptableObjects/{Jokers,Lords,Bonds,Enhancements,Seals,Sutras,Themes,Blinds}`，每个含 `.gitkeep`
   - `Assets/Prefabs/UI`
   - `Assets/Prefabs/VFX`
   - `Assets/Sprites`
   - `Assets/Audio`
   - `Assets/Resources`
6. 静态核对脚本结果：
   - `AsmdefCount = 13`
   - `AllAsmdefRefsMatch = True`
   - `EditorIncludePlatforms = True`
   - `TestsIncludePlatforms = True`
   - `TestsAutoReferenced = False`
   - `AnyUnsafe = False`
   - `AnyNoEngine = False`
   - `ReadmeCount = 13`
   - `AllRequiredDirsExist = True`
   - `CsFileCount = 0`
7. 动态探针观察（仅用于发现卡片问题，不再作为本卡验收项）：
   - 主项目当前 `Editor.log` 出现 **13 条空 asmdef warning**
   - 额外观察到 `Assets/MobileDependencyResolver/` 已被 Unity 默认包后处理自动生成；**不是**本任务手工创建
   - 为避免干扰主项目，复制了临时探针工程：`E:\wen_wu\_tmp_dag_probe_project`
   - 在临时探针里临时把 `Assets/Scripts/Core/WenWu.Core.asmdef` 加入 `WenWu.Cards`
   - 用 Unity 批处理打开探针并记录日志：`E:\wen_wu\unity-dag-probe-escalated.log`
   - 探针结果：
     - **没有**得到显式 `cyclic dependency` 报错
     - 得到 13 条空 asmdef warning
     - `WenWu.Core.dll` / `WenWu.Cards.dll` / 其余 `WenWu.*.dll` 出现 `not valid. Loading of assembly skipped.`
8. 用户/Claude 后续裁定：
   - 0.2.2 的 **DAG 实机验证条目无效**
   - 不再通过占位 `.cs` 补齐该条
   - 临时探针仅保留为一次性调查证据，正式项目继续保持 `.cs = 0`
9. 已确认主项目 `E:\wen_wu\WenWu_card\Assets\Scripts\Core\WenWu.Core.asmdef` 现已恢复为**无引用**，没有把临时 cycle 留在交付项目里。

### Unity Console / 日志原文

- Task 0.2.1 保留 warning：
  - `This project uses Input Manager, which is marked for deprecation. To manage input in your project, use the <a href="https://docs.unity3d.com/Packages/com.unity.inputsystem@latest">Input System package</a> instead.`
- Task 0.2.2 调查过程中观测到的 warning 模板（共 13 条，仅 asmdef 路径不同；**已确认不属于本卡最终验收项**）：
  - `Assembly for Assembly Definition File 'Assets/Scripts/Core/WenWu.Core.asmdef' will not be compiled, because it has no scripts associated with it.`
  - `Assembly for Assembly Definition File 'Assets/Scripts/Cards/WenWu.Cards.asmdef' will not be compiled, because it has no scripts associated with it.`
  - 其余同类路径还包括：`Scoring` / `Jokers` / `Bonds` / `Factions` / `Sutras` / `Run` / `GameLoop` / `UI` / `Theme` / `Editor` / `Tests`
- Task 0.2.2 调查日志中的关键信息原文：
  - `Assembly WenWu.Cards.dll at Library/ScriptAssemblies/WenWu.Cards.dll not valid. Loading of assembly skipped.`
  - `Assembly WenWu.Core.dll at Library/ScriptAssemblies/WenWu.Core.dll not valid. Loading of assembly skipped.`

### 验收清单核对

- [x] `Assets/Scripts/` 下 13 个模块文件夹 + 子目录全部按 `architecture.md §4.1` 创建
- [x] 13 个 `.asmdef` 文件存在，`name / references` 按表配置
- [x] `Editor / Tests` 两个 asmdef 的 `includePlatforms = ["Editor"]`
- [x] 每个 `Scripts/<Module>/` 含 `README.md`（13 个）
- [x] `Assets/ScriptableObjects/{Jokers,Lords,Bonds,Enhancements,Seals,Sutras,Themes,Blinds}` 8 个子目录存在，且都有 `.gitkeep`
- [x] `Assets/Prefabs/{UI,VFX}` 2 个子目录存在
- [x] `Assets/Sprites/` / `Assets/Audio/` / `Assets/Resources/` 存在
- [x] **静态 DAG 核对**：13 个 asmdef 的依赖关系与 `architecture.md §5.2` 一致，且未人为引入反向依赖
- [x] **未创建任何 `.cs` 文件**（实际交付项目 `Assets/` 下 `.cs` 数量 = `0`）

### 建议（可选）

按修订版口径，**Task 0.2.2 可视为完成**。
下一步应由 Claude 产出下一张卡片；若后续确实需要验证 asmdef 循环依赖，应放到**首次引入真实 `.cs` 文件之后**的新任务中执行。
