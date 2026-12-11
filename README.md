# hl-skill

轻量级跨模型工作流：**只定工作流与契约，不干扰强模型编码发挥；技能壳子极致轻量，内容说明少而精；工程方法论内核取精对齐 Matt Pocock，与前两条冲突时果断舍弃。**

本仓库仅保留 3 个极薄工作流技能（`hl-init` / `hl-spec` / `hl-implement`），全部标记 `disable-model-invocation: true`（零常驻上下文税）；TDD（`/tdd`）、需求深挖（`/grill-me`）与双轴审查（`/code-review`）完全正交，由用户按需显式调用。

## 核心原则

- **只定工作流与契约，不干扰强模型发挥**：`spec.md` 与工单只锁外部行为、业务规则、对外协议与验收标准；内部模块拆分、数据结构、重构节奏与验证层次完全放权，单票执行时由各平台模型自行规划发挥。
- **壳子极致轻量，零常驻税**：3 个技能全设 `disable-model-invocation: true`；`AGENTS.md` 压到 10 行级极简协议；`GLOSSARY.md`、`docs/adr/` 与 `.scratch/` 均按需懒创建，不预建空壳。
- **内核取精对齐 Matt Pocock**：保留先探代码库、纯需求外部契约（4 节轻全局 `spec.md` + `R1/R2` 编号 + 1–3 行 Seam）、Tracer Bullet 垂直切片与迁移期 expand–contract、Artifact 评审门禁与 `domain-modeling` 术语/ADR 沉淀；舍弃 `User Stories` / `Prior Art` 八股、预重构前置票、工单级 Seam 审批、5 项形式自检、多平台适配层与重复的 TDD 包装壳。
- **三轨分流 + 规划前早拦截 + 一票一跑**：小改动直接做并验证；常规需求在 Antigravity 原生 `/plan` + `Proceed`/`/goal` 单对话闭环（零 `.scratch` 文档）；仅明确需拆 3+ 独立阶段、跨天或跨 Agent 的大需求在 `/plan` 探库后早拦截转 `/hl-spec` 落盘，在 `feat/<feature>` 上逐票推进（`Mode: AFK` 自动 `done` 提交，`Mode: HITL` 先 `review` 留存档提交、人工确认后 `--amend` 合流）。

## 三个技能与分发方式

本仓库是技能的**唯一源码源头**：只在这里编写、迭代、提交。**前期定票（`hl-spec`）优先利用 Antigravity 原生 Artifact 交互，执行期（`hl-implement`）保持跨平台通用**（落盘的 `AGENTS.md` 与 `.scratch/` 为纯 Markdown 契约）。换电脑后 `git pull`，按需将技能目录**手动拷贝**到各 Agent 的全局技能目录：

- **Antigravity**：`~/.gemini/config/skills/`（拷贝全部 3 个：`hl-init`、`hl-spec`、`hl-implement`）
- **Claude Code**：`~/.claude/skills/`（至少拷贝 `hl-init`、`hl-implement`；`hl-spec` 亦内置纯文本兜底）
- **Codex**：`~/.agents/skills/`（或旧版 `~/.codex/skills/`，同上）

目标项目里不放技能文件，只通过 `/hl-init` 落下极简 `AGENTS.md` 与 `.gitignore` 规则。

| 技能 | 作用 |
| :--- | :--- |
| `/hl-init` | 无损写入极简 `AGENTS.md` 协议（含三轨分流与规划前容量早拦截规则），并在 `.gitignore` 追加 `.scratch/**/walk/`（领域文档与 `.scratch/` 按需懒创建） |
| `/hl-spec` | 承接对话（尤其是 `/grill-me` 结论）、早拦截探库结论、原生 `/plan`（自动剥离内部实现细节）或方案文档，在 Antigravity 可执行 Artifact 中以「4 节轻全局 `spec` + 单行拓扑总表 + 分块单票独占细节」统一评审，经行内批注并点 `Proceed` 后一次性无损落盘 `spec.md` 与 `issues/NN-slug.md` |
| `/hl-implement <票号>` | 跨平台单票执行：先只读核查状态与读齐契约（组合 `/plan` 或 Plan Mode 时可停在单票施工图门禁），放行后切入特性分支（首票自动落契约基线）、零干扰实现验收、按 `AFK/HITL` 提交，全票完工后归档至 `.scratch/_archive/` |

需求澄清复用 `/grill-me`，中档单对话任务直接用 Antigravity 原生 `/plan` + `Proceed`/`/goal`，核心逻辑需严格 TDD 时按需调用 `/tdd`（或在 `/hl-implement` 时显式要求走 `/tdd`），双轴审查按需显式调用 `/code-review`。技能更新后重新拷贝覆盖全局目录即可生效（如全局目录曾拷贝旧版 `hl-tdd-implement`，可一并删除）。

### 手动拷贝示例

在仓库根目录执行（按需替换目标目录）：

```powershell
# Windows PowerShell（示例：拷贝到 Antigravity 全局技能目录）
Copy-Item -Recurse -Force hl-init, hl-spec, hl-implement "$HOME\.gemini\config\skills\"
```

```bash
# macOS / Linux（示例：拷贝到 Claude Code / Codex 全局技能目录）
cp -r hl-init hl-spec hl-implement ~/.claude/skills/
# 或
cp -r hl-init hl-spec hl-implement ~/.agents/skills/
```

## 工作流程

```text
小改动 / 明确 Bug ──► 直接修改并验证（轻轨）

中上需求 ──► /grill-me（需求不清时）──► /plan（探库后按 AGENTS.md 做容量早拦截）
                                           ├─ 常规单对话（放行）──► Plan Artifact → Proceed / /goal 一次干完（零 .scratch）
                                           └─ 明确 3+ 独立阶段 / 跨天 / 跨 Agent ──► 聊天 3–5 行早拦截（可强制覆盖）
                                                                                         │
一眼确定的跨天大功能 ──► /grill-me ──────────────────────────────────────────────────────▼
                                                /hl-spec（Antigravity Artifact 统一评审 + 行内批注 → Proceed 一次性落盘）
                                                                │
                                                                ▼（跨平台：Antigravity / Claude Code / Codex）
                                                /hl-implement <票号>（复杂票：/plan /hl-implement <票号>；重型 AFK：配合 /goal；需 TDD：配合 /tdd）
                                                                │
                                                                ▼
                                Mode: AFK  → done + 自动 commit
                                Mode: HITL → review + 存档 commit → 打回直接改（git diff）→ 确认 → done + amend 合流
                                全票 done  → spec 置 done，移入 .scratch/_archive/ 提交，提示显式 /code-review main
```

工单状态：`todo` | `in-progress` | `review` | `blocked` | `done`；执行模式：`AFK` | `HITL`

## 仓库结构

```text
<repo-root>/
├── AGENTS.md                 # 极简纯工作流协议（约 10 行，零技术栈约束）
├── GLOSSARY.md               # 按需懒创建：纯领域术语表
├── docs/
│   └── adr/                  # 按需懒创建：重大架构决策记录
└── .scratch/                 # 按需懒创建
    ├── <active-feature>/     # 顶层只放进行中的特性
    │   ├── spec.md           # 4 节轻全局需求契约（R1/R2 + 1–3 行 Seam）
    │   ├── issues/NN-slug.md # 自包含纯需求垂直切片工单（一票一文件）
    │   └── walk/             # 可选，UI 走查截图（已 gitignore）
    └── _archive/<feature>/   # 已完工特性归档
```

## 日常速查

| 想做什么 | 怎么做 |
| :--- | :--- |
| 新项目接入工作流 | `/hl-init` |
| 小修小补 | 直接提需求 |
| 中等或不确定大小的需求 | `/grill-me`（按需）→ `/plan`（探库后自动容量评估，常规单对话直接 `Proceed` / `/goal`，超载则早拦截提示转 `/hl-spec`） |
| 明确跨天大需求定案拆票 | `/grill-me` → `/hl-spec`（Artifact 侧栏批注后点 `Proceed` 一次性落盘） |
| 已有现成方案文档直接定案拆票 | `/hl-spec docs/方案.md`（或 `@[方案.md]`） |
| 跑单张常规工单（零干扰） | `/hl-implement 01` |
| 复杂单票先出内部计划再执行 | `/plan /hl-implement 02`（或 Claude Code 开 Plan Mode 跑 `/hl-implement 02`） |
| 重型 `AFK` 票持续自动跑通全部验证 | `/goal 执行 /hl-implement 02 直至本票 AC 自动验证全绿并完成 AFK 提交`（**仅限 `Mode: AFK`**，Antigravity） |
| 核心逻辑票需要严格 TDD | `/tdd /hl-implement 02`（或 `/hl-implement 02` 附一句按 TDD 执行） |
| 忘了上次做到哪张票 | `/hl-implement`（展示进度并推荐下一票，确认后开跑） |
| 重票复核或合并主分支前双轴审查 | 显式运行 `/code-review HEAD~1` 或 `/code-review main` |
| 在未装技能的 Agent 中续作 | 说「读 `AGENTS.md`，按协议做 `.scratch/<feat>/issues/01-xxx.md`」 |

## 文档

- [HL工作流技能方案.md](HL工作流技能方案.md)：精简设计蓝图（核心原则、与 Matt Pocock 的对齐与舍弃清单、模板与 3 技能规格）。
