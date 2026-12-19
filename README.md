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

## 来源与许可证

`take-it-kun` 的路由层和自包含适配由 **kun** 编写；`references/` 中包含来自多个上游项目的内容及本地修改。本节区分**本地原创部分**与**第三方内容**：第三方内容经过复制或修改后，仍适用其原有许可证和版权声明。

更详细的文件级适配记录见 [take-it-kun-update.md](take-it-kun-update.md)。

### 上游快照

| 上游项目 | 本项目使用的快照 | 许可证 |
| --- | --- | --- |
| [mattpocock/skills](https://github.com/mattpocock/skills) | [`349eb10`](https://github.com/mattpocock/skills/tree/349eb10)（维护记录标注为 2026-12-18） | [MIT](https://github.com/mattpocock/skills/blob/349eb10/LICENSE)，Copyright (c) 2026 Matt Pocock |
| [obra/superpowers](https://github.com/obra/superpowers) | [`522986d`](https://github.com/obra/superpowers/tree/522986d)（v7.1.0，维护记录标注为 2026-12-11） | [MIT](https://github.com/obra/superpowers/blob/522986d/LICENSE)，Copyright (c) 2025 Jesse Vincent |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 本地记录未注明具体 commit；许可证已于 2026-12-19 按上游 `main` 分支核对 | [MIT](https://github.com/DietrichGebert/ponytail/blob/main/LICENSE)，Copyright (c) 2026 DietrichGebert |

### 各内置目录的具体来源

下表中的“本地适配”只说明本仓库做了什么，不改变上游内容的版权归属。

| 本地目录 | 上游来源与路径 | 原作者 / 版权归属 | 协议 | 本地适配 |
| --- | --- | --- | --- | --- |
| `references/1-brainstorming/` | `obra/superpowers` 的 [`skills/brainstorming/`](https://github.com/obra/superpowers/tree/522986d/skills/brainstorming)，快照 `522986d` | Jesse Vincent / superpowers contributors | MIT | 调整文档路径，移除对 `writing-plans` 的外部依赖；保留相关脚本和模板 |
| `references/2-grill-with-docs/` | `mattpocock/skills` 的 [`skills/engineering/grill-with-docs/`](https://github.com/mattpocock/skills/tree/349eb10/skills/engineering/grill-with-docs)，快照 `349eb10` | Matt Pocock | MIT | 将外部 skill 调用改为读取本仓库内部目录 |
| `references/2-grilling/` | `mattpocock/skills` 的 [`skills/productivity/grilling/`](https://github.com/mattpocock/skills/tree/349eb10/skills/productivity/grilling)，快照 `349eb10` | Matt Pocock | MIT | 作为 `grill-with-docs` 的内置子流程 |
| `references/2-domain-modeling/` | `mattpocock/skills` 的 [`skills/engineering/domain-modeling/`](https://github.com/mattpocock/skills/tree/349eb10/skills/engineering/domain-modeling)，快照 `349eb10` | Matt Pocock | MIT | 术语表和 ADR 输出路径统一到项目 `docs/` |
| `references/3-to-spec/` | `mattpocock/skills` 的 [`skills/engineering/to-spec/`](https://github.com/mattpocock/skills/tree/349eb10/skills/engineering/to-spec)，快照 `349eb10` | Matt Pocock | MIT | spec 改为写入 `docs/specs/`，移除 tracker 配置依赖 |
| `references/4-to-tickets/` | `mattpocock/skills` 的 [`skills/engineering/to-tickets/`](https://github.com/mattpocock/skills/tree/349eb10/skills/engineering/to-tickets)，快照 `349eb10` | Matt Pocock | MIT | 工单改为写入 `docs/tickets/`，使用本地文本描述依赖关系 |
| `references/5-tdd/` | `mattpocock/skills` 的 [`skills/engineering/tdd/`](https://github.com/mattpocock/skills/tree/349eb10/skills/engineering/tdd)，快照 `349eb10` | Matt Pocock | MIT | `codebase-design` 和 `code-review` 引用改为内部路径 |
| `references/5-code-review/` | `mattpocock/skills` 的 [`skills/engineering/code-review/`](https://github.com/mattpocock/skills/tree/349eb10/skills/engineering/code-review)，快照 `349eb10` | Matt Pocock | MIT | spec 和工单查找路径改为本地 `docs/` 结构 |
| `references/shared-codebase-design/` | `mattpocock/skills` 的 [`skills/engineering/codebase-design/`](https://github.com/mattpocock/skills/tree/349eb10/skills/engineering/codebase-design)，快照 `349eb10` | Matt Pocock | MIT | 作为 TDD 和设计步骤共用的内置词汇资料 |
| `references/5-do-it-kun/` | 本地 [`do-it-kun`](https://github.com/918K/do-it-kun) v1.2.0；核心流程衍生自 `mattpocock/skills` 的 [`skills/engineering/implement/`](https://github.com/mattpocock/skills/tree/349eb10/skills/engineering/implement)，并吸收 `DietrichGebert/ponytail` 的最少实现与收尾审查约束 | 本地改编：kun；上游版权：Matt Pocock、DietrichGebert | `implement`：MIT；`ponytail`：MIT；本地改编部分未单独声明许可证 | 将 `tdd`、`code-review` 等调用改为内部引用，并适配本工作流 |

### 本地原创部分的许可状态

本仓库当前**没有单独提供覆盖整个项目的 `LICENSE` 文件**。因此：

- 上表列出的第三方内容按其各自的 **MIT License** 使用，原版权声明和许可证正文保留在下方。
- `take-it-kun` 的路由层、自包含适配及 `do-it-kun` 的本地改编部分，目前**未单独声明开源许可证**；公开仓库不等于这些本地原创部分已获得额外授权。
- 上游项目的许可证仅适用于对应上游内容，不表示上游作者对本修改版提供担保或背书。

### 外部参考与远程资源

以下内容不是上述内置 skill 代码的上游来源，单独列明以避免混淆：

- `references/2-domain-modeling/SKILL.md` 链接到 Martin Fowler 的 [Bounded Context](https://martinfowler.com/bliki/BoundedContext.html) 文章，作为领域建模概念参考；本仓库未声明该文章的许可证，也未将其整篇文章作为内置内容复制。
- `references/1-brainstorming/scripts/server.cjs` 会从 `primeradiant.com` 加载 [Prime Radiant 品牌图片](https://primeradiant.com/brand/superpowers-visual-brainstorming-logo.png)。图片是运行时引用的远程资源，并未作为图片文件捆绑在本仓库中；其品牌与图片权利不因上游代码采用 MIT 而转移。

### 第三方版权声明与 MIT 许可证正文

以下来源均采用 MIT License，但必须分别保留其版权声明：

- **mattpocock/skills**：Copyright (c) 2026 Matt Pocock
- **obra/superpowers**：Copyright (c) 2025 Jesse Vincent
- **DietrichGebert/ponytail**：Copyright (c) 2026 DietrichGebert

三个上游项目的 MIT 正文如下；它分别与上述对应版权声明共同适用：

```text
MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 版本

当前版本：`2.0.0`
