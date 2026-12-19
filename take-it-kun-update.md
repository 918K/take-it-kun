# take-it-kun — 版本、来源与修改记录

> 最后更新：2026-12-19
> 当前版本：**2.0.0**（自包含体系）
> 用途：记录 take-it-kun 的来源、改动点和更新方法，方便日后同步上游或改路由逻辑时有据可查。

---

## 1. 位置

| 角色 | 路径 |
|------|------|
| 开发/存放位置 | `D:/Ai_mission/skills/take-it-kun/` |
| 本记录文档 | `take-it-kun/take-it-kun-update.md`（随 skill 一起分发） |
| pi 安装位置（用户级，安装后） | `C:/Users/kunhome/.pi/agent/skills/take-it-kun/` |
| 安装方式 | 整目录复制：`cp -r D:/Ai_mission/skills/take-it-kun "$HOME/.pi/agent/skills/"` |

当前状态：**未安装**，只在开发目录中。

## 2. 定位与链路

个人工作流路由器，一条链路按需走前缀：

```
用户需求
  → 步骤1 brainstorm（澄清想法、定设计）
  → 步骤2 grill（深挖需求、领域文档）
  → 步骤3 spec（综合成规格）
  → 步骤4 tickets（拆工单）
  → 步骤5 build（实现、提交、审查）
```

**核心思想**：交付物类型决定停点。

| 用户实际想要的 | 停点 |
|---|---|
| 只完善/讨论想法 | 1 |
| 需求/设计文档 | 2（若是正式 spec 则到 3） |
| 已有需求文档转另一份文档 | 直接 5 |
| 完整程序项目 | 全链路 5 |
| 只要 spec / 只要工单 | 3 / 4 |

**全局路径铁律**：所有需求、设计、文档只落在项目 `docs/` 下：
`docs/specs/`、`docs/tickets/`、`docs/adr/`、`docs/CONTEXT.md`、`docs/GLOSSARY.md`、临时文件 `docs/.brainstorm/`。

## 3. 内容来源（快照）

上游快照：
- **mattpocock/skills**：`349eb10`（2026-12-18），https://github.com/mattpocock/skills
- **obra/superpowers**：`522986d`（v7.1.0，2026-12-11），https://github.com/obra/superpowers

| 内部目录 | 来源 | 上游路径 |
|---|---|---|
| `references/1-brainstorming/` | superpowers v7.1.0 | `skills/brainstorming/` |
| `references/2-grill-with-docs/` | mattpocock/skills | `skills/engineering/grill-with-docs/` |
| `references/2-grilling/` | mattpocock/skills | `skills/productivity/grilling/` |
| `references/2-domain-modeling/` | mattpocock/skills | `skills/engineering/domain-modeling/` |
| `references/3-to-spec/` | mattpocock/skills | `skills/engineering/to-spec/` |
| `references/4-to-tickets/` | mattpocock/skills | `skills/engineering/to-tickets/` |
| `references/5-tdd/` | mattpocock/skills | `skills/engineering/tdd/` |
| `references/5-code-review/` | mattpocock/skills | `skills/engineering/code-review/` |
| `references/shared-codebase-design/` | mattpocock/skills | `skills/engineering/codebase-design/` |
| `references/5-do-it-kun/` | **本地自制**（见 `do-it-kun/SKILL.md` 的 metadata） | 衍生自 implement 上游 `349eb10` + ponytail 约束，本地版本 1.2.0，来源目录 `D:/Ai_mission/skills/do-it-kun_new/` |

## 4. 相对上游的修改点

### 4.1 路由层 `SKILL.md`（本地原创）

- 链路编号、路由表、停点规则、从中途进入/升级/降级规则。
- `docs/` 路径铁律与 docs 目录布局。
- 执行规则：读 `references/<step>/SKILL.md`，禁止调用外部 skill。
- 输出格式与"红牌"反模式表。
- `disable-model-invocation: true`：只能由用户显式触发。

### 4.2 各内置副本的适配（全部为消除外部依赖 / 收拢路径）

| 文件 | 改动 |
|---|---|
| `1-brainstorming/SKILL.md` | 删除收尾的 `superpowers:writing-plans`（设计获批后直接进入下一步）；`docs/superpowers/specs/` → `docs/specs/` |
| `1-brainstorming/scripts/*.sh`、`visual-companion.md` | 会话目录 `.superpowers/brainstorm/` → `docs/.brainstorm/` |
| `2-grill-with-docs/SKILL.md` | "Call the Skill tool twice, for grilling and domain-modeling" → 读 `references/2-grilling/` 与 `references/2-domain-modeling/` |
| `2-domain-modeling/SKILL.md` | 开头加路径覆盖说明：术语表/ADR 写 `docs/GLOSSARY.md`、`docs/adr/` |
| `3-to-spec/SKILL.md` | 去掉 `/setup-matt-pocock-skills` 与 triage 标签；spec 发布到 tracker → 写 `docs/specs/` |
| `4-to-tickets/SKILL.md` | 同上；工单发布 → 本地 `docs/tickets/<feature-slug>/<NN>-<slug>.md`；删除真实 tracker 分支 |
| `5-code-review/SKILL.md` | 去掉 tracker 配置提示；查找 spec 的路径改为 `docs/specs/`、`docs/tickets/`、`docs/` |
| `5-tdd/SKILL.md` | `codebase-design` 外部调用 → 读 `references/shared-codebase-design/SKILL.md`；`code-review` 引用 → 内部路径 |
| `5-do-it-kun/SKILL.md` | `tdd`/`code-review` 外部调用 → 内部引用；`grill-with-docs`/`brainstorming` 建议 → 内部路径；`implement-spec` 并行 → 一次一个、按依赖顺序 |

### 4.3 保留未改的内容

- 各上游 skill 的正文逻辑、模板、脚本（除上表列出的路径/外部调用）。
- 本地额外文件：`1-brainstorming/spec-document-reviewer-prompt.md`、`2-grill-with-docs/ADR-FORMAT.md`、`2-domain-modeling/GLOSSARY-FORMAT.md`、各目录的 `agents/openai.yaml`、`5-tdd/tests.md`、`5-tdd/mocking.md`、`shared-codebase-design/DEEPENING.md`、`DESIGN-IT-TWICE.md`。

## 5. 验证（改完后跑）

```bash
cd D:/Ai_mission/skills/take-it-kun

# 1) 不应再有外部 skill 调用
grep -rn "Call the Skill tool" . || echo "OK: no external skill calls"

# 2) 不应残留 tracker / writing-plans
grep -rn "setup-matt-pocock-skills\|superpowers:writing-plans" . || echo "OK"

# 3) 不应把文档写到 docs/ 之外
grep -rn "docs/superpowers\|\.scratch/\|\.superpowers/" . || echo "OK"

# 4) 结构检查
find references -maxdepth 1 -type d | sort
```

## 6. 后续更新方法

1. 重新克隆上游到临时目录（浅克隆即可）：
   ```bash
   git clone --depth 1 https://github.com/mattpocock/skills.git /tmp/mp-skills
   git clone --depth 1 https://github.com/obra/superpowers.git /tmp/sp-skills
   git -C /tmp/mp-skills log -1 --format='%h %ad %s' --date=short
   git -C /tmp/sp-skills log -1 --format='%h %ad %s' --date=short
   ```
2. 对照第 3 节的来源表，逐个 `diff -rq` 内部副本与上游新版本，确认哪些有更新。
3. 有更新时，**先备份**：`cp -r take-it-kun take-it-kun.bak-$(date +%Y%m%d)`。
4. 复制新文件覆盖，再**重新执行第 4.2 节的适配**（上游更新常会重新引入外部 skill 调用、tracker 操作或默认路径）。
5. 跑第 5 节的验证命令，全部通过后更新本文件：日期、版本号、上游快照 commit、改动表。
6. 安装（如需）：复制到 `~/.pi/agent/skills/`，新会话生效。

### 版本历史

| 版本 | 日期 | 说明 |
|---|---|---|
| 1.0.0 | 2026-12-19 | 初版：路由 + docs 铁律，依赖外部 skill |
| 2.0.0 | 2026-12-19 | 重构为自包含体系：全部步骤内置于 `references/`，消除外部依赖，docs 路径全部收拢 |

## 7. 已知取舍 / 风险

- **brainstorming 的收尾计划步骤被移除**：上游在获批后要求调用 `writing-plans`；take-it-kun 用步骤 2–4（grill → spec → tickets）代替，因此不生成单独的计划文件。若要恢复计划，从 superpowers 引入 `writing-plans`（及其依赖的 worktrees/executing-plans 等，链条较长）。
- **issue tracker 功能被禁用**：to-spec / to-tickets / code-review 中与真实 tracker（GitHub、Linear 等）交互的部分不生效，全部改为 `docs/` 本地文件。若某项目要接真实 tracker，需在项目里单独说明，并自行恢复相应段落。
- **do-it-kun 为本地定制版**：与上游 implement 的关系见 `do-it-kun_new/SKILL.md` 的 metadata（`core_version: implement upstream 2026-12-18 (349eb10)`）。
- **上游更新可能引入新依赖**：更新后务必跑第 5 节的 grep 验证，防止外部 skill 引用悄悄回来。
