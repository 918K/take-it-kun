# take-it-kun

`take-it-kun` 是一个自包含的个人工作流 skill。它根据你真正需要的交付物，把请求串联到合适的工作流节点：**澄清想法 → 深挖需求 → 生成 spec → 拆分工单 → 实现与审查**，并在满足需求后及时停止。

它既可以直接执行完整流程，也可以从已有设计、spec 或工单的中途继续，避免重复已经完成的工作。

## 特性

- **按需路由**：只讨论想法时不会直接写代码；需要程序时才走完整链路。
- **支持中途进入**：可以复用项目里已有的设计、spec 和工单。
- **自包含**：所有步骤的指令和引用资料都位于本仓库的 `references/` 中，不依赖外部 skill。
- **统一文档管理**：需求、设计、spec、工单、ADR 等产物统一写入项目的 `docs/` 目录。
- **完整实现闭环**：实现阶段包含测试、提交、代码审查和修复。

## 工作流

| 步骤 | 内容 | 主要产物 |
| --- | --- | --- |
| 1 | 澄清想法、确定设计 | 经确认的设计文档 |
| 2 | 深挖需求、建立领域文档 | `docs/CONTEXT.md`、`docs/GLOSSARY.md`、`docs/adr/` |
| 3 | 综合需求并生成 spec | `docs/specs/` |
| 4 | 拆分为可执行工单 | `docs/tickets/` |
| 5 | 实现、测试、提交、审查与修复 | 可运行且已审查的改动 |

不同需求对应的执行范围：

- 只想完善或讨论一个想法：执行步骤 1。
- 想获得需求或设计文档：执行步骤 1 → 2。
- 只要 spec 或工单：执行到步骤 3 或 4。
- 要一个可运行的程序或功能：执行步骤 1 → 2 → 3 → 4 → 5。
- 已有设计、spec 或工单：从对应步骤继续。

## 安装

将仓库克隆到 Pi 的 skills 目录。Windows PowerShell 示例：

```powershell
git clone https://github.com/918K/take-it-kun.git "$HOME\.pi\agent\skills\take-it-kun"
```

如果目标目录已经存在，可以进入目录后更新：

```powershell
cd "$HOME\.pi\agent\skills\take-it-kun"
git pull
```

## 使用

安装后，可以直接调用：

```text
/take-it-kun
```

也可以使用自然语言，例如：

```text
走流程，帮我做一个任务管理工具。
```

```text
按我的工作流来，先只输出需求和设计文档。
```

```text
这里已经有 spec，从拆工单开始继续。
```

开始执行后，skill 会先说明本次路线和停止位置，再按路线执行。除非交付物不清楚或可能覆盖已有文档，否则不会反复询问已经明确的内容。

## 文档目录

工作流产物保存在目标项目的 `docs/` 下：

```text
docs/
├── CONTEXT.md          # 领域上下文
├── GLOSSARY.md         # 项目术语表
├── adr/                # 架构决策记录
├── specs/              # 设计文档与 spec
└── tickets/            # 拆分后的工单
```

头脑风暴的临时会话文件位于 `docs/.brainstorm/`。除实现阶段需要修改的项目代码外，流程文档不会散落到其他目录。

## 仓库结构

```text
take-it-kun/
├── SKILL.md                  # 路由规则与总执行规则
├── take-it-kun-update.md     # 版本、来源和维护记录
└── references/               # 各步骤的完整内置指令
    ├── 1-brainstorming/
    ├── 2-domain-modeling/
    ├── 2-grill-with-docs/
    ├── 2-grilling/
    ├── 3-to-spec/
    ├── 4-to-tickets/
    ├── 5-code-review/
    ├── 5-do-it-kun/
    ├── 5-tdd/
    └── shared-codebase-design/
```

完整执行规则请参阅 [SKILL.md](SKILL.md)。

## 版本

当前版本：`2.0.0`
