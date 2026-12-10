# hl-skill

轻量级跨模型工作流：**技能壳子轻量，工程方法论内核对齐 Matt Pocock（有意偏离与 HL 自有扩展显式列清单）；只定工作流与契约，不干扰强模型编码发挥。两者冲突时以后者为准。**

本项目借鉴 `mattpocock/skills` 的核心工程方法论（`/to-spec`、`/to-tickets`、`/tdd`、`/code-review`），裁掉外围平台适配层、Git 钩子、远端 Issue 同步与分诊标签，让小改动零摩擦，让中大型需求在任意模型与工具（Antigravity / Claude Code / Codex）间无缝保真接力。

## 核心原则

- **技能壳子轻量，方法论内核对齐**：状态与规则全落在仓库纯 Markdown（`AGENTS.md` + `.scratch/`）；保留先探代码库、`/to-spec` 7 节结构与 Seam 纪律（既有优先、尽可能高、越少越好并经用户确认）、`domain-modeling` 术语/ADR 沉淀、`/to-tickets` Tracer Bullet 垂直切片与 expand–contract、Draft→Quiz→Publish 门禁、`/tdd` 预约定 Seam 上的垂直循环、`/code-review` 双轴审查。与原版的有意偏离及 HL 自有扩展见 [HL工作流技能方案.md](HL工作流技能方案.md) §2。
- **只定工作流与契约，不干扰强模型发挥**：`hl-implement` 只管外部契约验收与 Git 闭环，内部模块设计与重构完全放权；需要 Seam 驱动垂直 TDD（Red → Green → Refactor）时由用户显式调用 `hl-tdd-implement`，需要双轴审查时显式调用 `/code-review`。
- **双轨分档**：小改动、明确 Bug 直接做并验证（零过程文档）；中大功能或需跨会话的任务进入 `.scratch/` 持久化流程。
- **一票一文件，一票一跑**：每张工单是独立文件，显式标注 `Mode: AFK | HITL`、`Blocked by` 与 `Test seam`（引用 spec 约定的 Seam 编号）。用户指定跑哪一张，agent 不会自动推进下一张。
- **特性分支 + 存档点提交**：重轨在特性分支 `feat/<feature>` 上推进。`Mode: AFK` 票通过后置 `done` 并自动 `git commit`；`Mode: HITL` 票置 `review` 并先 commit 留存档点（打回修改可清晰看 `git diff`），用户确认后用 `git commit --amend` 把 `done` 合并进同一条提交。

## 四个技能与分发方式

本仓库是技能的**源码仓库**，也是唯一源头：只在这里编写、迭代、提交。换电脑后 `git pull`，再把 `hl-*/` 目录**手动拷贝**到各 Agent 的全局技能目录：

- **Antigravity**：`~/.gemini/config/skills/`
- **Claude Code**：`~/.claude/skills/`
- **Codex**：`~/.agents/skills/`（或旧版 `~/.codex/skills/`）

目标项目里不放技能文件，只通过 `/hl-init` 落下 `AGENTS.md` 与目录骨架。

| 技能 | 作用 |
| :--- | :--- |
| `/hl-init` | 初始化仓库：生成或无损合并极简 `AGENTS.md`，更新 `.gitignore`，预建根目录 `GLOSSARY.md`、`docs/adr/`、`.scratch/` |
| `/hl-spec` | 先探代码库并承接 `/grill-me` 结论、需求描述或现成方案文档，落盘 7 节零猜测保真 `spec.md`（同步提议沉淀 Glossary/ADR），确认约定 Seam 清单并展示切片总表 Quiz，确认后再批量落盘垂直切片 `issues/NN-slug.md` |
| `/hl-implement <票号>` | 单票标准执行（**零干扰强模型发挥**）：直读 `spec`、工单与 `References` 源章节，按结果契约实现与验收，按 `AFK/HITL` 闭环提交，全票完工后归档 |
| `/hl-tdd-implement <票号>` | 单票严格 TDD 执行（**Seam 驱动垂直 Red → Green → Refactor 循环**）：在 spec 约定并经确认的 Seam 上按行为切片垂直推进、允许绿灯后即时重构，适合核心算法、状态机与复杂业务逻辑票 |

需求澄清复用内置 `/grill-me`，双轴代码审查由用户按需显式调用 `/code-review`。技能更新后需重新拷贝覆盖到各 Agent 全局目录才会生效；只改本仓库，不直接改全局副本。

### 手动拷贝示例

在仓库根目录执行（按需替换目标目录）：

```powershell
# Windows PowerShell（示例：拷贝到 Antigravity 全局技能目录）
Copy-Item -Recurse -Force hl-init, hl-spec, hl-implement, hl-tdd-implement "$HOME\.gemini\config\skills\"
```

```bash
# macOS / Linux（示例：拷贝到 Claude Code / Codex 全局技能目录）
cp -r hl-init hl-spec hl-implement hl-tdd-implement ~/.claude/skills/
# 或
cp -r hl-init hl-spec hl-implement hl-tdd-implement ~/.agents/skills/
```

## 工作流程

```text
小改动 / 明确 Bug ──► 直接修改并验证（轻轨）

中大功能 ──► /grill-me（需求不清时）──► /hl-spec（阶段一落 spec.md + Quiz 总表 → 确认 → 阶段二落全票）
                                              │
                         ┌────────────────────┴────────────────────┐
                         ▼                                         ▼
              /hl-implement <票号>                     /hl-tdd-implement <票号>
           （常规/UI，零干扰强模型发挥）         （核心逻辑，垂直 Red→Green→Refactor TDD）
                         └────────────────────┬────────────────────┘
                                              ▼
               Mode: AFK  → done + 自动 commit
               Mode: HITL → review + 存档 commit → 打回直接改（git diff）→ 确认 → done + amend 合并
               全票 done  → spec 置 done，移入 .scratch/_archive/，提示显式 /code-review main 并合并主分支
```

工单状态：`todo` | `in-progress` | `review` | `blocked` | `done`；执行模式：`AFK` | `HITL`

## 仓库结构

```text
<repo-root>/
├── AGENTS.md                 # 极简工作流协议（不含技术栈约束）
├── GLOSSARY.md               # 领域术语表，hl-spec 定案时同步沉淀
├── docs/
│   └── adr/                  # 架构决策记录，hl-spec 定案时同步沉淀
└── .scratch/
    ├── <active-feature>/     # 顶层只放进行中的特性
    │   ├── spec.md           # 7 节零猜测保真规格书（SSOT）
    │   ├── issues/NN-slug.md # 一票一文件（Mode / Blocked by / Test seam / User Stories 覆盖）
    │   └── walk/             # 可选，UI 走查截图（已 gitignore）
    └── _archive/<feature>/   # 已完工特性归档
```

## 日常速查

| 想做什么 | 怎么做 |
| :--- | :--- |
| 新项目接入工作流 | `/hl-init` |
| 小修小补 | 直接提需求 |
| 中大需求先聊清决策树 | `/grill-me`，然后 `/hl-spec` |
| 已有现成方案文档直接定案拆票 | `/hl-spec docs/方案.md`（或 `@[方案.md]`） |
| 跑常规业务 / UI / 联调工单 | `/hl-implement 01` |
| 跑核心逻辑 / 状态机工单（严格 TDD） | `/hl-tdd-implement 02` |
| 忘了上次做到哪张票 | `/hl-implement`（展示进度并推荐下一票，确认后开跑） |
| 重票复核或合并主分支前双轴审查 | 显式运行 `/code-review HEAD~1` 或 `/code-review main` |
| 在 Claude Code / Codex 中续作 | 已拷贝技能：同样 `/hl-implement 01` 或 `/hl-tdd-implement 02`；未装技能：说「读 `AGENTS.md`，按协议做 `.scratch/<feat>/issues/01-xxx.md`」 |

## 文档

- [HL工作流技能方案.md](HL工作流技能方案.md)：完整设计蓝图（双原则、与 Matt Pocock 原版的对齐/偏离/扩展清单、模板、4 技能规格）。
