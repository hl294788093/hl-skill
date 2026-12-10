# hl-skill

轻量级跨模型工作流：**只定工作流与契约，不干扰强模型编码发挥；技能壳子极致轻量，内容说明少而精；工程方法论内核取精对齐 Matt Pocock，与前两条冲突时果断舍弃。**

本仓库仅保留 3 个极薄工作流技能（`hl-init` / `hl-spec` / `hl-implement`），全部标记 `disable-model-invocation: true`（零常驻上下文税）；TDD（`/tdd`）、需求深挖（`/grill-me`）与双轴审查（`/code-review`）完全正交，由用户按需显式调用。

## 核心原则

- **只定工作流与契约，不干扰强模型发挥**：`spec.md` 与工单只锁外部行为、业务规则、对外协议与验收标准；内部模块拆分、数据结构、重构节奏与验证层次完全放权。
- **壳子极致轻量，零常驻税**：3 个技能全设 `disable-model-invocation: true`；`AGENTS.md` 压到 10 行级极简协议；`GLOSSARY.md`、`docs/adr/` 与 `.scratch/` 均按需懒创建，不预建空壳。
- **内核取精对齐 Matt Pocock**：保留先探代码库、7 节 `spec.md`（外部契约 SSOT + Seam 纪律 + Prior Art）、Tracer Bullet 垂直切片与 expand–contract、Quiz 门禁与 `domain-modeling` 术语/ADR 沉淀；舍弃工单级 Seam 审批、5 项形式自检、多平台适配层与重复的 TDD 包装壳。
- **双轨分档 + 一票一跑**：小改动直接做并验证（零 `.scratch` 文档）；中大功能在特性分支 `feat/<feature>` 上逐票推进，`Mode: AFK` 自动 `done` 提交，`Mode: HITL` 先 `review` 留存档提交、人工确认后 `--amend` 合流。

## 三个技能与分发方式

本仓库是技能的**唯一源码源头**：只在这里编写、迭代、提交。换电脑后 `git pull`，再把 `hl-*/` 目录**手动拷贝**到各 Agent 的全局技能目录：

- **Antigravity**：`~/.gemini/config/skills/`
- **Claude Code**：`~/.claude/skills/`
- **Codex**：`~/.agents/skills/`（或旧版 `~/.codex/skills/`）

目标项目里不放技能文件，只通过 `/hl-init` 落下极简 `AGENTS.md` 与 `.gitignore` 规则。

| 技能 | 作用 |
| :--- | :--- |
| `/hl-init` | 无损写入极简 `AGENTS.md` 协议，并在 `.gitignore` 追加 `.scratch/*/walk/`（领域文档与 `.scratch/` 按需懒创建） |
| `/hl-spec` | 探索代码库并承接对话/需求/方案文档，落盘 7 节外部契约 `spec.md`（同步提议 Glossary/ADR），经 Seam 与切片总表 Quiz 确认后再落盘极简垂直切片 `issues/NN-slug.md` |
| `/hl-implement <票号>` | 单票零干扰执行：切入特性分支、直读 `spec` / 工单 / `References`，守外部契约实现验收，按 `AFK/HITL` 提交，全票完工后归档至 `.scratch/_archive/` |

需求澄清复用 `/grill-me`，核心逻辑需严格 TDD 时按需调用 `/tdd`（或在 `/hl-implement` 时显式要求走 `/tdd`），双轴审查按需显式调用 `/code-review`。技能更新后重新拷贝覆盖全局目录即可生效（如全局目录曾拷贝旧版 `hl-tdd-implement`，可一并删除）。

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

中大功能 ──► /grill-me（需求不清时）──► /hl-spec（阶段一落 spec.md + Quiz → 确认 → 阶段二落全票）
                                              │
                                              ▼
                       /hl-implement <票号>（需要严格 TDD 时按需配合 /tdd）
                                              │
                                              ▼
               Mode: AFK  → done + 自动 commit
               Mode: HITL → review + 存档 commit → 打回直接改（git diff）→ 确认 → done + amend 合流
               全票 done  → spec 置 done，移入 .scratch/_archive/，提示显式 /code-review main 并合并主分支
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
    │   ├── spec.md           # 7 节外部契约规格书（SSOT）
    │   ├── issues/NN-slug.md # 极简垂直切片工单（一票一文件）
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
| 跑单张工单（零干扰） | `/hl-implement 01` |
| 核心逻辑票需要严格 TDD | `/hl-implement 02`（附一句按 `/tdd` 执行）或直接调用 `/tdd` |
| 忘了上次做到哪张票 | `/hl-implement`（展示进度并推荐下一票，确认后开跑） |
| 重票复核或合并主分支前双轴审查 | 显式运行 `/code-review HEAD~1` 或 `/code-review main` |
| 在未装技能的 Agent 中续作 | 说「读 `AGENTS.md`，按协议做 `.scratch/<feat>/issues/01-xxx.md`」 |

## 文档

- [HL工作流技能方案.md](HL工作流技能方案.md)：精简设计蓝图（核心原则、与 Matt Pocock 的对齐与舍弃清单、模板与 3 技能规格）。
