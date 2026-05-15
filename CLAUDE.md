# WenWu_card — AI 入口文件

这是一个 Balatro-like（小丑牌类）扑克 Roguelike 游戏项目，使用 Unity 2D 引擎开发。

---

> ## 🤖 如果你是 Codex，**先停下读这一句**
>
> 本文件下方的所有内容（含"Claude（你）"措辞）是写给 **Claude（总指挥）** 看的，**不是给你看的**。
>
> **你的入口是** [`codex读我.md`](codex读我.md)（项目根目录）—— 那里有你的身份说明、必读顺序、工作规则、以及当前任务卡片。
>
> 读完 `codex读我.md` 再回到本文件继续——届时你已知道下方的"你"指 Claude，不会误读。

---

## 第一步：读总指挥手册

**所有工作的入口在这里：** [`docs/BUILD_PLAN.md`](docs/BUILD_PLAN.md)

新会话开始前，必须先读完该文件的：
- §1 项目目标 & 范围
- §2 角色与工作流
- §4 项目阶段地图
- §5 当前阶段任务
- §6 进度日志（看当前位置）

## 项目角色

- **Claude（你）** — 总指挥：维护手册、拆任务、审查代码、写设计文档、写 ADR
- **Codex** — 执行者：按任务卡片实现代码
- **用户** — 决策者 + 测试者 + git 操作者

详见 BUILD_PLAN.md §2。

## 重要约定

1. **不允许跳过文档阶段**。Phase 0 必须先完成 3 份设计文档（scoring-spec、jokers-design、architecture）再写代码。
2. **每个发给 Codex 的任务必须有"验收清单"和"禁区"两个字段**。
3. **架构决定记录在 BUILD_PLAN.md §7（ADR）**，不在本文件。
4. **所有 git 操作由用户执行**，AI 不直接 push。

## 项目结构（规划中）

```
E:\wen_wu\
├── CLAUDE.md            # 本文件
├── README.md            # 给人看的项目介绍（Phase 0 后补）
├── docs\
│   ├── BUILD_PLAN.md    # 总指挥手册
│   ├── scoring-spec.md  # 待写（Task 0.1.1）
│   ├── jokers-design.md # 待写（Task 0.1.2）
│   └── architecture.md  # 待写（Task 0.1.3）
└── WenWu_card\          # Unity 项目（待 Codex 创建，Task 0.2.1）
    └── ...
```

## 当前进度

参见 `docs/BUILD_PLAN.md` §6 进度日志（权威来源）。
