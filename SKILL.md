---
name: take-it-kun
description: "Self-contained personal workflow. Takes a request and streams it through the right prefix of brainstorm → grill → spec → tickets → build, stopping at the step that matches what the user actually wants (just refine an idea, produce a requirements/design doc, transform an existing doc, or build a program). Every requirement, design, spec, and ticket is written under the project's docs/ directory. No external skills are needed: all instructions live in this skill's references/. Use when the user says 'take it', '走流程', '按我的工作流来', or invokes /take-it-kun."
disable-model-invocation: true
metadata:
  author: kun
  version: 2.0.0
  self_contained: true
  chain: "brainstorm → grill → spec → tickets → build"
---

# take-it-kun

把你的需求串进个人工作流，并且**只走到需要的那一步**为止。你是路由器和流水线：每一步都读本 skill 内置的指令并执行，**不依赖任何外部 skill**。

## 自包含结构

所有步骤的完整指令都在本目录的 `references/` 下（路径相对本 skill 目录）：

```
take-it-kun/
├── SKILL.md                  # 本文件：路由 + 总规则
├── take-it-kun-update.md     # 版本、来源、修改记录与后续更新方法（维护用，不参与执行）
└── references/
    ├── 1-brainstorming/      # 步骤 1：澄清想法、定设计
    ├── 2-grill-with-docs/    # 步骤 2：深挖需求、建领域文档
    ├── 2-grilling/           #   └ 步骤 2 的子流程：设计树访谈
    ├── 2-domain-modeling/    #   └ 步骤 2 的子流程：术语表 / ADR
    ├── 3-to-spec/            # 步骤 3：综合成 spec
    ├── 4-to-tickets/         # 步骤 4：拆成工单
    ├── 5-do-it-kun/          # 步骤 5：实现、提交、审查
    ├── 5-tdd/                #   └ 步骤 5 的子流程：测试先行
    ├── 5-code-review/        #   └ 步骤 5 的子流程：代码审查
    └── shared-codebase-design/  # 深模块词汇表（tdd 需要时查阅）
```

执行某一步时：读 `references/<该步目录>/SKILL.md`，按它的完整指令做事；它内部再引用的文件（脚本、模板、子流程）也都在同一目录树下，路径都相对本 skill 目录。**不要调用外部 skill**，也不要把工作交给本 skill 之外的东西。

## 链路（步骤编号固定，后面都按这个编号引用）

| # | 步骤 | 内置指令 | 产出 |
|---|------|----------|------|
| 1 | 澄清想法、定设计 | `references/1-brainstorming/SKILL.md` | 设计文档（经用户批准） |
| 2 | 深挖需求、建领域文档 | `references/2-grill-with-docs/SKILL.md` | `docs/CONTEXT.md`、`docs/GLOSSARY.md`、`docs/adr/`、需求要点 |
| 3 | 综合成 spec | `references/3-to-spec/SKILL.md` | `docs/specs/` 下的 spec |
| 4 | 拆成工单 | `references/4-to-tickets/SKILL.md` | `docs/tickets/` 下的工单 |
| 5 | 实现、提交、审查 | `references/5-do-it-kun/SKILL.md` | 可运行、已提交、已审查的改动 |

## 铁律：文档一律落在项目的 docs/ 下

项目根目录（Git 仓库根，没有就用当前工作目录）下的 `docs/`：

```
docs/
├── CONTEXT.md      # 领域上下文（步骤 2 产出）
├── GLOSSARY.md     # 术语表（步骤 2 产出）
├── adr/            # 架构决策记录（步骤 2 产出）
├── specs/          # 设计文档与 spec（步骤 1、3 产出）
└── tickets/        # 工单（步骤 4 产出）
```

- 内置指令里出现的任何默认路径、根目录文件、issue tracker 行为，一律**改写为写入 `docs/` 下的本地文件**。
- 步骤 1 的设计文档写到 `docs/specs/YYYY-MM-DD-<topic>-design.md`。
- 步骤 4 的工单写到 `docs/tickets/<feature-slug>/<NN>-<slug>.md`。
- 术语表写 `docs/GLOSSARY.md`，ADR 写 `docs/adr/`，上下文写 `docs/CONTEXT.md`。
- 头脑风暴的临时会话文件写 `docs/.brainstorm/`，用完可删。
- 只写 `docs/`（以及步骤 5 实际修改的代码）。不改别的目录。
- 目录不存在就创建；已存在的 `docs/` 结构先读再写，沿用已有命名。

## 第一步：路由（决定从哪进、到哪停）

先读项目现状（`docs/` 内容、README、相关代码），再用下表判断。**交付物类型决定停在哪一步。**

| 用户实际想要的 | 停在第几步 | 执行链 |
|---|---|---|
| 只是想完善/讨论一个想法、要个设计（"帮我完善下"、"你觉得该怎么设计"） | 1 | 步骤 1 |
| 要一份需求/设计文档（"输出需求文档"、"写个设计文档"） | 2 | 步骤 1 → 2 |
| 已有需求文档，要转成另一份文档（提炼、改写、拆解成文字） | 5（跳过前四步） | 步骤 5 |
| 要一个能跑的程序/功能/脚本 | 5 | 步骤 1 → 2 → 3 → 4 → 5 |
| 只要 spec 或只要工单 | 3 或 4 | 走到对应步骤为止 |

补充规则：

- **需求文档的歧义**：如果用户说的"需求文档"其实是正式 spec（要进 tracker、要拆工单），继续走到 3；如果只是梳理需求，停在 2。判断不清时用一句话确认，不要猜。
- **从中途进入**：`docs/` 里已有产物就从中途开始。已有获批设计 → 从 2 进；已有 spec → 从 3 或 4 进；已有工单 → 从 5 进。不要重复已经批准的步骤。
- **中途升级**：一开始只是"完善想法"，聊着聊着发现是一个完整程序项目，就在设计获批后继续往后走，并说明"范围变大了，继续走 3→5"。
- **中途降级**：如果用户说"先到这"，立刻停，把已有产物写进 `docs/` 并报告。

## 第二步：一行报路线，然后开跑

路由定了就用一行说明，然后直接开始：

> 这次走：步骤 1 → 2（停在 2），文档写到 docs/。

只有当"交付物类型"判断不清、或会覆盖已有文档时才问。其余不问，边做边报。

## 每一步怎么执行

1. **步骤 1（brainstorming）**：读 `references/1-brainstorming/SKILL.md`。遵守它的 HARD-GATE，设计没获批就绝不进入实现。获批后按本 skill 的路径规则把设计写进 `docs/specs/`。路由决定停在 1 时，写完并汇报即结束。
2. **步骤 2（grill-with-docs）**：读 `references/2-grill-with-docs/SKILL.md`；它要求同时执行 `grilling` 与 `domain-modeling`，对应 `references/2-grilling/SKILL.md` 与 `references/2-domain-modeling/SKILL.md`。按"设计树"逐轮提问，直到 frontier 为空。ADR、术语表、上下文写进 `docs/`。停在 2 就结束。
3. **步骤 3（to-spec）**：读 `references/3-to-spec/SKILL.md`。不做访谈，直接把对话与代码理解综合成 spec，写入 `docs/specs/`。
4. **步骤 4（to-tickets）**：读 `references/4-to-tickets/SKILL.md`。把 spec 拆成 tracer-bullet 工单，每个声明阻塞边，写入 `docs/tickets/`。
5. **步骤 5（do-it-kun）**：读 `references/5-do-it-kun/SKILL.md`。按它的流程实现、测试、提交、审查、修复再提交；它需要 `tdd` 时读 `references/5-tdd/SKILL.md`，需要审查时读 `references/5-code-review/SKILL.md`，需要深模块词汇时读 `references/shared-codebase-design/SKILL.md`。它需要的 spec/工单就在 `docs/` 里，直接读。若本次是"文档变换"而不是代码，也照它的纪律执行（先读全部相关文档、最小改动、改完自审），产物写进 `docs/`。

## 输出

结束时用几行汇报：

1. **路线**：实际走了哪几步，停在哪，为什么停在那。
2. **docs/ 产物**：新增/修改了哪些文件（路径列表）。
3. **代码改动**（如有）：改了哪些文件、测试结果。
4. **没做的**：跳过的步骤和原因。

## 红牌

| 想法 | 现实 |
|---|---|
| "反正最后要写代码，直接从步骤 5 开始" | 先路由。用户可能只想要一份文档。 |
| "设计聊得差不多了，直接开写" | 设计没获批，不能进实现（步骤 1 的 HARD-GATE）。 |
| "我需要 tdd，去调用外部 tdd skill" | 不调用外部 skill。读 `references/5-tdd/SKILL.md`。 |
| "这个文档放在默认路径也一样" | 不一样。只写 `docs/specs/`、`docs/tickets/`、`docs/adr/`、`docs/CONTEXT.md`、`docs/GLOSSARY.md`。 |
| "用户只说完善想法，但我顺手把代码也写了" | 停在第 1 步。多做的是没被要求的。 |
| "已有 spec 了，但我再 brainstorm 一遍更稳" | 从已有产物处进入，不重复已批准的步骤。 |
