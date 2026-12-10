# hl-skill

轻量级跨模型工作流：**状态落盘为纯 Markdown，随时换模型、换工具无缝续作。**

本项目借鉴 mattpocock 技能流的核心资产，针对 **Antigravity + 强模型** 环境大幅瘦身：去掉多文件适配层、Git 钩子和分诊标签，让小改动零摩擦，让大需求可跨会话接力。

## 核心理念

- **双轨分档**：小改动、明确 Bug 直接做并验证（零过程文档）；中大功能或需跨会话的任务进入 `.scratch/` 持久化流程。
- **纯 Markdown 协议**：所有状态与规则都在仓库里（`AGENTS.md` + `.scratch/`）。Antigravity、Claude Code、Codex 都能直接读懂并续作。
- **一票一文件，一票一跑**：每张工单是独立文件。用户指定跑哪一张，agent 不会自动推进下一张。
- **特性分支 + 存档点提交**：重轨在特性分支 `feat/<feature>` 上推进。纯自动可验票通过后置 `done` 并自动 `git commit`；含 `人工：` 核对项的票置 `review` 并先 commit 留存档点（打回修改可清晰看 `git diff`），用户确认后用 `git commit --amend` 把 `done` 合并进同一条提交。

## 三个技能与分发方式

本仓库是技能的**源码仓库**，也是唯一源头：只在这里编写、迭代、提交。换电脑后 `git pull`，再把 `hl-*/` 目录**手动拷贝**到各 Agent 的全局技能目录：

- **Antigravity**：`~/.gemini/config/skills/`
- **Claude Code**：`~/.claude/skills/`
- **Codex**：`~/.agents/skills/`（或旧版 `~/.codex/skills/`）

目标项目里不放技能文件，只通过 `/hl-init` 落下 `AGENTS.md` 与目录骨架。

| 技能 | 作用 |
| :--- | :--- |
| `/hl-init` | 初始化仓库：生成或合并极简 `AGENTS.md`，更新 `.gitignore`，预建 `docs/GLOSSARY.md`、`docs/adr/`、`.scratch/` |
| `/hl-spec` | 承接 `/grill-me` 定案结论、需求描述或现成方案文档（如 `/hl-spec docs/方案.md`），生成 `spec.md` 并拆成垂直、可独立验证的 `issues/NN-slug.md` |
| `/hl-implement <票号>` | 执行指定的一张工单：实现、逐项验证、更新状态，并按闭环规则提交。特性全部完成后归档 |

需求澄清复用 Antigravity 内置的 `/grill-me`。技能更新后需重新拷贝覆盖到各 Agent 全局目录才会生效；只改本仓库，不直接改全局副本。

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

中大功能 ──► /grill-me（需求不清时）──► /hl-spec ──► /hl-implement 01（自动切 feat/<feature>）──► ...
                                                      │
                          纯自动可验 → done + 自动 commit
                          含人工核对 → review + 存档 commit → 打回直接改（git diff）→ 确认 → done + amend 合并
                          全票 done → spec 置 done，移入 .scratch/_archive/，提示合并回主分支
```

工单状态：`todo` | `in-progress` | `review` | `blocked` | `done`

## 仓库结构

```text
<repo-root>/
├── AGENTS.md                 # 极简工作流协议（不含技术栈约束）
├── docs/
│   ├── GLOSSARY.md           # 领域术语表，按需补充
│   └── adr/                  # 架构决策记录，按需补充
└── .scratch/
    ├── <active-feature>/     # 顶层只放进行中的特性
    │   ├── spec.md           # 需求与定案决策（SSOT）
    │   ├── issues/NN-slug.md # 一票一文件
    │   └── walk/             # 可选，UI 走查截图（已 gitignore）
    └── _archive/<feature>/   # 已完工特性归档
```

## 相比原版的取舍

- **保留**：`spec.md` + 分票 `issues/`、`GLOSSARY` 与 `adr/`，以及纯 Markdown 状态落盘。
- **裁剪**：`docs/agents/*`（并入 `AGENTS.md`）、`pre-commit` 钩子、`/wayfinder` 与 `map.md`、复杂的分诊标签。
- **新增**：`.scratch/_archive/` 归档、按闭环分流的提交策略、同名票歧义时让用户选择。

## 日常速查

| 想做什么 | 怎么做 |
| :--- | :--- |
| 新项目接入工作流 | `/hl-init` |
| 小修小补 | 直接提需求 |
| 中大需求先聊清方案 | `/grill-me`，然后 `/hl-spec` |
| 已有现成方案文档直接拆票 | `/hl-spec docs/方案.md`（或 `@[方案.md]`） |
| 开新会话或换模型做某张票 | `/hl-implement 01` |
| 忘了上次跑到哪张票 | `/hl-implement`（展示进度并推荐下一票，确认后开跑） |
| 在 Claude Code / Codex 中续作 | 已拷贝技能：`/hl-implement 01`；未安装技能：说「读 `AGENTS.md`，按协议做 `.scratch/<feat>/issues/01-xxx.md`」 |

## 文档

- [HL工作流技能方案.md](HL工作流技能方案.md)：完整设计蓝图（定案、模板、技能规格）。
