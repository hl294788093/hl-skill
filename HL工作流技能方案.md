# 轻量级跨模型工作流设计蓝图（Antigravity + 强模型版）

> [!NOTE]
> 本蓝图基于 11 轮 `/grill-me` 需求对齐定稿并经后续修订：**技能源码统一存放在本仓库（`hl-skill`）并用 Git 同步，使用时由用户手动拷贝到各 Agent 的全局技能目录**。已在本仓库落地（见 `hl-init/`、`hl-spec/`、`hl-implement/`）。

---

## 1. 设计目标与 11 项核心定案

这套工作流保留了原版 mattpocock 技能流最核心的资产——**状态落盘为纯 Markdown、随时换模型/换工具无缝续作**，同时针对 **Antigravity + Neon 强模型** 环境做了大幅瘦身，消除小改动的流程摩擦与多文件适配层的维护负担。

| 维度 | 最终定案 |
| :--- | :--- |
| **切换边界** | 跨工具 + 跨模型通用：状态与规则全落在仓库纯 Markdown，Antigravity / Claude Code / Codex 均能直接读懂续作 |
| **载体形态** | 仓库极简自解释协议（`AGENTS.md` + `.scratch/`）+ 3 个轻量技能（`hl-init` / `hl-spec` / `hl-implement`）的**源码存放在本仓库，作为唯一源头**，换电脑 `git pull` 即可更新，再手动拷贝到各 Agent 的全局技能目录；目标项目里只有 `AGENTS.md` 协议，无技能机制的 Agent 退回读 `AGENTS.md` |
| **需求分档** | **双轨分档**：小改动直做并验证（零过程文档）；中大功能/跨会话任务进入 `.scratch/` 持久化流 |
| **接力结构** | 保留 `.scratch/<feature>/spec.md` + `issues/NN-slug.md` **一票一文件**，仅简化状态词 |
| **规则与知识层** | 砍掉 `docs/agents/` 与 `pre-commit`；`AGENTS.md` 极致轻量只写工作流协议（不含技术栈约束）；`hl-init` 一次性搭好 `docs/GLOSSARY.md`、`docs/adr/`、`.scratch/` 目录框架，词条与 ADR 内容按需补充 |
| **执行校验** | 每票完成后逐项验证验收清单 + 更新工单勾选与简短交接备注；UI 改动可按需走查截图 |
| **验收与推进** | **严格一票一跑 + 按验收类型闭环**：由用户显式指定跑哪张票，**不自动推进下一票**；纯自动可验票验收通过直接 `done`，含 `人工：` 核对项的票停在 `review` 等确认 |
| **Git 提交策略** | **特性分支 + 存档点 + `amend` 合流**：重轨在特性分支 `feat/<feature-slug>` 上推进；纯自动票验收置 `done` 后自动 `git commit`；含 `人工：` 核对项的票置 `review` 后**先 `git commit` 留存档点**（打回修改时可直接 `git diff` 对比），用户确认通过置 `done` 后用 `git commit --amend --no-edit` 合并进本票提交（仅限未推送本地存档点，既有存档点又零 `close ticket` 碎提交） |
| **Git 与归档** | `spec` 与 `issues` 入库（仅忽略 `walk/` 截图）；特性收官后整体移入 `.scratch/_archive/<feature>/` |
| **技能位置** | `hl-init`、`hl-spec`、`hl-implement` 共 3 个轻技能的**源码放在本仓库并提交 Git，作为唯一源头**（需求澄清复用内置 `/grill-me`）。**分发方式为手动拷贝**：换电脑后 `git pull`，再把技能目录复制到各 Agent 的全局技能目录（Antigravity、Claude Code、Codex 等各自的目录）。目标项目仓库内不放技能文件 |
| **技能写法** | 技能保持薄：只负责触发与参数解析，工单协议以 `AGENTS.md` 为唯一事实来源，避免多份副本漂移 |
| **本次落地** | 先审阅本蓝图，确认后再在本仓库创建技能并提交；拷贝到各 Agent 全局目录由用户手动完成 |

---

## 2. 对比原版 mattpocock 体系：保留 vs 裁剪

| 原版组件 | 新版处理 | 理由 |
| :--- | :--- | :--- |
| `AGENTS.md` | **极简纯工作流化**（约 25 行） | 只定义工作流与交接协议，不掺杂技术栈约束，任何项目/工具零摩擦复用 |
| `docs/agents/issue-tracker.md` | **砍掉**（精简后并入 `AGENTS.md`） | 消除多文件跳转，强模型一页读完即懂 |
| `docs/agents/triage-labels.md` | **砍掉**（收敛为 5 个直观状态） | 个人/小团队开发无需 `needs-triage` / `wontfix` 等 Issue 托管平台分诊词 |
| `docs/agents/domain.md` | **砍掉**（2 行纪律并入 `AGENTS.md`） | “读 `docs/GLOSSARY.md` / `docs/adr/`，冲突显式提出” 2 行即可说清 |
| `GLOSSARY.md`（原根目录） | **移至 `docs/GLOSSARY.md`，`hl-init` 预建标题骨架** | 保持仓库根目录清爽，与 `docs/adr/` 统一收口在 `docs/` 下，词条内容按需补充 |
| `docs/adr/` | **保留，`hl-init` 预建目录** | 框架一次搭好，后续出现重大技术拍板时直接落盘 |
| `.scratch/<feat>/spec.md` | **保留** | 需求与定案口径的唯一事实来源（SSOT） |
| `.scratch/<feat>/issues/NN-slug.md` | **保留**（简化模板） | 一票一文件，兼顾单会话聚焦、跨模型精准交接与多子代理并行分票 |
| `.scratch/_archive/<feat>/` | **新增** | 收官后移入归档，确保 `.scratch/` 顶层永远只剩“当前活跃特性” |
| `.scratch/<feat>/walk/` | **保留（按需 + gitignore）** | 仅 UI/交互验收时存放截图佐证，不污染 Git 历史 |
| `.githooks/pre-commit` | **砍掉** | 不引入 Git 钩子与额外配置，保持极简 |
| `/wayfinder` 协议 | **砍掉** | 强模型下直接用 `/grill-me` + 探索研究即可，无需维护 `map.md` |

---

## 3. 仓库极简文件架构

### 冷启动形态（刚运行 `/hl-init`）

```text
<repo-root>/
├── AGENTS.md                 ← 极简纯工作流协议（约 24 行，零技术栈约束）
├── .gitignore                ← 确保包含 `.scratch/*/walk/`
├── docs/
│   ├── GLOSSARY.md           ← 仅含标题与一句定位介绍，不含具体业务词条
│   └── adr/                  ← 预建空目录（后续按需存放架构决策记录）
└── .scratch/                 ← 预建空目录（后续按特性存放 spec 与 issues）
```

### 运行中形态（包含活跃特性、已归档特性与逐步沉淀的 `docs/`）

```text
<repo-root>/
├── AGENTS.md
├── docs/
│   ├── GLOSSARY.md           ← 按需补充标准术语
│   └── adr/                  ← 按需补充架构决策记录
│       └── 0001-xxx.md
└── .scratch/
    ├── <active-feature>/     ← 顶层只留“进行中”的特性，换模型一眼定位
    │   ├── spec.md           ← 稳态规格与定案决策
    │   ├── issues/
    │   │   ├── 01-xxx.md     ← 一票一文件（Status: done）
    │   │   ├── 02-xxx.md     ← 下一张待做（Status: todo）
    │   │   └── 03-xxx.md     ← 含人工验收项（Status: review）
    │   └── walk/             ← 可选，已 gitignore，存放浏览器/人工走查截图
    └── _archive/             ← 历史完工特性归档区，保留 Git 溯源但不干扰当前视野
        └── <done-feature>/
```

---

## 4. 端到端双轨工作流

```mermaid
flowchart TD
    Start["收到新需求 / 任务"] --> Route{"复杂度判断"}
    Route -->|"小改动 / 明确 Bug（单步可控）"| Fast["轻轨：直接修改并验证"]
    Fast --> DoneFast["提交 / 结束（零过程文档）"]

    Route -->|"中大功能 / 方案未定 / 需跨会话接力"| Grill{"需求是否已清晰？"}
    Grill -->|"否"| DoGrill["运行 Antigravity 内置 /grill-me"]
    DoGrill --> Spec["直接输入 /hl-spec：承接上下文生成 spec.md + issues/NN.md"]
    Grill -->|"是"| Spec

    Spec --> Impl["用户指定票号运行 hl-implement（如 01 或 01-xxx.md）"]
    Impl --> Resolve{"定位工单"}
    Resolve -->|"匹配多张同名票（如多个 01）或未传参"| PickList["列出清单由用户选择目标票"]
    PickList --> Exec["切入特性分支 feat/<feature> → 置 in-progress 并实现本票"]
    Resolve -->|"唯一匹配"| Exec
    Exec --> Check["逐项验证验收清单 + 更新勾选与 ## Comments"]
    Check --> Verify{"票内是否含「人工：」核对项？"}
    Verify -->|"否（纯自动可验）"| AutoDone["置 Status: done → 自动 git commit → 汇报完工并停止"]
    Verify -->|"是（需人工/UI 体验确认）"| WaitReview["置 Status: review → 先 git commit 留存档点 → 汇报待核对项并停止"]
    WaitReview -->|"打回修改"| FixReview["工作区直接修改（git diff 清晰对比）并复验 → 再等确认"]
    FixReview --> WaitReview
    WaitReview -->|"用户确认通过"| ManualDone["补勾人工项、置 Status: done → git commit --amend 合并进本票提交"]

    AutoDone --> More{"该特性是否全票 done？"}
    ManualDone --> More
    More -->|"否"| WaitNext["结束本轮，等待用户下次指定 /hl-implement 下一票"]
    More -->|"全票 done"| Archive["收官：spec 置 done → 移入 .scratch/_archive/ 并提交 → 提示合并特性分支与按需沉淀 GLOSSARY/ADR"]
```

---

## 5. 标准模板规范

### 5.1 `AGENTS.md` 极简纯工作流模板（跨工具通用入口，约 25 行，不含技术栈约束）

```markdown
# 工作流协议

## 双轨分档
- **轻轨**：小修小补、明确 Bug 或单步可控改动 → 直接修改并验证，不创建 `.scratch/` 文档。
- **重轨**：多步骤、方案待定或需跨会话/换模型接力的功能 → 在 `.scratch/<feature-slug>/` 下追踪，并在特性分支 `feat/<feature-slug>` 上推进。

## 领域文档
- 设计或修改不熟悉的模块前，先查看 `docs/GLOSSARY.md` 与 `docs/adr/`（尚无具体条目或文件则直接跳过）。
- 遵循 `docs/GLOSSARY.md` 中的标准术语；若方案与既有 ADR 冲突，必须显式提出，不得静默推翻。

## 特性目录（`.scratch/<feature-slug>/`）
- `spec.md`：已定案的需求、关键决策与行为边界（SSOT）。
- `issues/NN-<slug>.md`：从 `01` 起编号的原子工单，一票一文件。
- `walk/`：可选的本地走查截图目录（已被 `.gitignore` 忽略）。
- 特性全部完工后移入 `.scratch/_archive/<feature-slug>/`，保证 `.scratch/` 顶层只保留当前活跃特性。

## 工单执行与提交
合法 `Status:` 取值：`todo` | `in-progress` | `review` | `blocked` | `done`。
1. **每次仅执行用户指定的一张工单**（严禁自动开始下一张票），开工前确保位于特性分支 `feat/<feature-slug>` 并置为 `Status: in-progress`。
2. 实现后逐项验证工单验收清单（如有相关测试或检查一并跑通），更新勾选并在 `## Comments` 追加简明记录。
3. 闭环与提交：
   - **纯自动可验票**（无 `人工：` 项）：验证通过后置 `Status: done`，为本票改动执行 `git commit`，汇报完工并停止。
   - **含人工核对票**（含 `人工：` 项）：自动项通过后置 `Status: review`，**先执行一次 `git commit` 作为存档点**，汇报待核对项并停止；若打回修改直接在工作区改（便于 `git diff` 对比）；用户确认通过后补勾人工项、置 `Status: done`，将修改与状态更新用 `git commit --amend --no-edit` 合并进本票提交（仅限未推送的本地存档点，否则常规提交）。
   - **特性收官**：当特性下全部工单均为 `done` 时，将 `spec.md` 标为 `Status: done`，把特性目录移入 `.scratch/_archive/<feature-slug>/` 并提交归档，再提示用户将特性分支合并回主分支。
```

> [!TIP]
> 这份模板只包含纯工作流协议，不绑定任何技术栈或项目私有约束：新项目可直接作为 `AGENTS.md` 使用，已有 `AGENTS.md` 的项目则无损追加为独立章节。切到 Claude Code、Codex 或其他任意模型时，只要说“按 `AGENTS.md` 执行 `.scratch/<feature>/issues/01-xxx.md`”即可无缝续作。

---

### 5.2 `.scratch/<feature>/spec.md` 零猜测保真模板

```markdown
# <特性名称> Spec

Status: in-progress

> 来源：YYYY-MM-DD <grilling 讨论 / 源方案文档路径及本次落地范围>

## Problem & Goal
说清现状痛点、目标状态与成功标准。

## Key Decisions & Non-Goals
- **已拍板决策**：列出关键技术、产品、交互拍板及其理由（防止后续模型反复推翻或自作主张）
- **明确不做（Out of Scope / Non-Goals）**：明确排除的功能边界与禁区

## Architecture & Contracts
（按需展开以下子节；凡是新模型无法凭空推导的细节必须写实，禁止为追求简短而省略）
- **领域模型与数据结构**：核心实体、字段名、类型/枚举值、存储/Codec 格式、命名口径
- **接口、状态机与业务规则**：API/Store 契约、状态流转条件、公式、排序/权限/校验规则
- **UI 布局与交互口径**：页面/面板分区、核心交互动作与快捷键、空态/加载态/禁用态/错误态及联动逻辑（必要时配 ASCII 草图或状态图）
- **边界条件与兼容性**：极端输入、错误处理与降级策略、历史数据兼容或迁移规则

## Verification Strategy
- 自动化校验范围（单测 / 集成 / 接口 / 静态检查 / E2E 重点）
- 人工或浏览器走查重点（若无 UI 改动则写“无”）
```

---

### 5.3 `.scratch/<feature>/issues/NN-<slug>.md` 单票执行模板

```markdown
# NN: <一句话工单标题>

Status: todo
Blocked by: none

## References
- `spec.md`：<本票强相关的具体章节，如 §Key Decisions、§领域模型与数据结构、§UI 布局与交互口径>
- （可选，有仓库内源方案文档明细需直读时填写）`<源文档路径>`：<精确章节号/小节名>

## Scope
- **目标模块 / 落点**：<明确涉及的模块、组件、Store、接口或文件范围>
- **核心行为与口径**：
  - <逐条写清本票具体功能行为、字段/契约约束、交互态与边界处理；不限行数，以“新模型无需猜测”为准，不贴大段伪代码>
- **本票不做（防越界，可选）**：<明确留给后续票号的能力，避免本票顺手写超范围>

## Acceptance
- [ ] <可证伪的主路径/边界断言 1（动作或输入 → 预期结果）>
- [ ] <可证伪的主路径/边界断言 2>
- [ ] <相关单测 / 静态检查 / 构建通过（如有）>
- [ ] 人工：<仅含 UI/体验核对时才加此行，写明具体走查动作与肉眼核对点；纯逻辑票不写>

## Comments
- YYYY-MM-DD：
```

---

## 6. 本仓库内 3 技能规划与分发

本仓库（`hl-skill`）是技能的**源码仓库**：3 个技能在此编写、迭代、提交，按需渐进式加载（平时不占上下文窗口）。具体子目录布局在落地时再定，逻辑结构如下：

```text
hl-skill/
├── hl-init/SKILL.md         ← 工作流骨架初始化
├── hl-spec/SKILL.md         ← 需求定案与拆票
├── hl-implement/SKILL.md    ← 按指定票号单票实现、提交与收官归档
└── HL工作流技能方案.md       ← 本方案
```

### 分发流程（手动）

```text
本仓库 git pull（任意电脑）
   └─ 手动拷贝 hl-*/ 目录 → 各 Agent 的全局技能目录
        ├─ Antigravity：~/.gemini/config/skills/
        ├─ Claude Code：~/.claude/skills/
        └─ Codex：~/.agents/skills/（或旧版 ~/.codex/skills/）
```

> [!NOTE]
> - 本仓库是唯一源头，**只改这里，不直接改全局目录里的副本**，避免多台电脑、多个 Agent 之间漂移。
> - 每次更新技能后，需要重新拷贝覆盖到各 Agent 全局目录才会生效。
> - 目标项目只通过 `/hl-init` 落下 `AGENTS.md` 与目录骨架，不携带技能文件。别人或未安装技能的 Agent 在该项目里仍可靠 `AGENTS.md` 协议续作（见第 7 节）。
> - 三者均采用标准 `<skill-name>/SKILL.md` + `name`/`description` YAML frontmatter 格式，一份源码直接通用。

### 技能 1：`hl-init`（工作流骨架初始化）
- **何时使用**：新建项目、或想把一个已有仓库接入这套轻量工作流时，直接输入 `/hl-init`。
- **执行动作**：
  1. **生成/合并 `AGENTS.md`**：若仓库无 `AGENTS.md`，按 5.1 模板创建极简纯工作流 `AGENTS.md`；若已存在，检查是否已含工作流协议，未含则无损追加对应章节（不覆盖原有内容，也不写入技术栈约束）。
  2. **更新 `.gitignore`**：确保包含 `.scratch/*/walk/`（不存在则创建，已存在则按需追加一行）。
  3. **直接搭好目录与初始骨架**：
     - 创建 `docs/GLOSSARY.md`（若已存在则不覆盖）：仅写标题与一句定位说明（如 `# 领域术语表` + “记录本项目的核心业务概念、标准命名与禁用同义词，按需持续补充。”），不预设具体词条。
     - 创建 `docs/adr/` 与 `.scratch/` 目录（若已存在则跳过）。
  4. 汇报已创建的目录与文件，结束（不生成任何 git hook）。

### 技能 2：`hl-spec`（需求定案与拆票）
- **何时使用**：刚跑完 `/grill-me` 后，**直接输入 `/hl-spec` 即可**（无需追加“落盘拆票”等额外提示词）；也可以直接输入 `/hl-spec <需求描述>`，或指向现成方案文档（如 `/hl-spec docs/方案.md` / `@[方案.md]`）。
- **执行动作**：
  1. 遵循**零猜测保真原则**承接输入：纯对话 / `/grill-me` / 临时粘贴文本须 100% 独立保真落盘；仓库内现成方案文档保持只读，在 `spec.md` 保真承接本次范围的核心口径与变更，超长明细表/原型图可通过精确章节锚点引用源文档。若文档含多阶段或未决项则先确认本次拆票范围。
  2. 若 `docs/GLOSSARY.md` 或 `docs/adr/` 已有内容，先快速核对术语与既有架构决策；发现冲突显式提醒。
  3. 创建 `.scratch/<feature-slug>/spec.md`，按复杂度自适应详略，完整记录问题目标、已拍板决策与 Non-Goals、架构/数据/接口/交互/边界口径及验证策略，不人为压缩字数。
  4. 将实现拆分为垂直、独立可验证且自包含的 `issues/01..NN-<slug>.md`：
     - 工单通过 `## References` 指向 `spec.md`（及仓库内源文档）对应章节，`## Scope` 不限行数写透本票专属口径与边界（仅禁止贴大段伪代码），`## Acceptance` 落到可证伪的具体场景断言。
     - 严格区分**纯自动可验票**与**含 `人工：` 核对项的票**，尽量把纯逻辑切片和 UI 验收切片解耦，减少不必要的中断。
     - 遵循**反超载红线**（单票目标 300–800 行、一核心界面 ≤ 一票、复杂画布与重型 CRUD 分离、底座分层且按阶段就近前置、收官打磨与 E2E 门禁分票），并在落盘前对 `spec.md` 与草案执行 5 项粒度与零猜测保真自检。
     - 若存在先后依赖，用 `Blocked by: 01` 标注。
  5. 汇报工单清单与推荐推进顺序，等待用户指定票号运行 `/hl-implement`。

### 技能 3：`hl-implement`（指定单票执行与收官归档）
- **何时使用**：明确要推进某一张具体工单时，由用户指定票号或文件名（例如 `/hl-implement 01`、`/hl-implement 01-xxx.md` 或完整路径），适合跨会话/换模型精准接力。
- **执行动作**：
  1. **精准定位目标票**（仅扫描 `.scratch/` 顶层活跃目录，自动跳过 `_archive/`）：
     - 接受票号（如 `01`）、文件名（如 `01-xxx.md`）或相对路径。
     - 若匹配到多个活跃特性下的同名/同号工单（例如两个活跃特性里都有 `01-...md`），**停止并列出候选清单让用户选择**，绝不擅自猜测。
     - 若用户未传参（直接输入 `/hl-implement`），展示各活跃特性进度概览与未完成工单状态清单，按 `in-progress` → `review` → 依赖已就绪的最小 `todo` 优先级高亮推荐下一步，**停止等待用户确认**后再开工。
  2. **分支与上下文检查**：若当前在主分支（`main` / `master`），自动创建/切换到特性分支 `feat/<feature-slug>`；读取对应特性的 `spec.md`、目标票文件（若 `## References` 或 `spec.md` 指向了仓库内源方案文档的具体章节，开工前一并直读原文），以及已有内容的 `docs/GLOSSARY.md` / `docs/adr/`；若 `Blocked by` 中有前置票未 `done`，先提醒用户确认后再决定是否继续。
  3. **单票执行与验证**：将目标票置为 `Status: in-progress` → 核对本票口径（遇缺失、二义性或冲突先显式确认，不静默猜测）并编码实现 → 逐项验证 Acceptance（跑项目相关测试/检查；若含 UI 改动且需走查，可按需调用浏览器子代理截图至 `walk/`）→ 更新勾选与 `## Comments`。
  4. **单票闭环、提交并停止（绝不自动开下一票）**：
     - 纯自动可验票：验证通过后直接置 `Status: done`，自动 `git commit`（仅提交本票改动，遵循简明 conventional commit 格式），汇报结果后**结束本轮**。
     - 含 `人工：` 核对项的票：自动项通过后置 `Status: review`，**先执行一次 `git commit` 作为存档点**，向用户汇报待核对项并停止；打回修改时直接在工作区改（方便 `git diff` 对比）；待用户确认通过后，补勾人工项、置 `Status: done`，将修正与状态更新用 `git commit --amend --no-edit` 合并进本票提交（仅限未推送本地存档点，否则常规提交）。
  5. **收官归档**：若本票（或用户确认 `review` 票）置为 `done` 后，该特性下全部工单均已 `done`：
     - 将 `spec.md` 标为 `Status: done`，把 `.scratch/<feature>/` 移入 `.scratch/_archive/<feature>/` 并提交归档，同时提示用户将特性分支合并回主分支；
     - 检查本轮是否引入了需要沉淀到 `docs/GLOSSARY.md` 或 `docs/adr/` 的新术语/重大决策，有则给出简短建议（按需补充）。

---

## 7. 日常使用心智速查表

| 你想做什么 | 怎么触发 |
| :--- | :--- |
| 新项目接入这套工作流 | 直接输入 `/hl-init` |
| 小修小补 / 明确小 Bug | 直接提需求（走轻轨，零 `.scratch` 文档） |
| 中大需求想先聊清方案 | 先 `/grill-me`，聊完直接输入 `/hl-spec`（无需额外提示词） |
| 已有现成方案文档直接拆票 | 输入 `/hl-spec docs/方案.md`（或 `@[方案.md]`），原文档只读并溯源拆票 |
| 开新会话 / 换模型做指定工单 | 直接输入 `/hl-implement 01` 或 `/hl-implement 01-xxx.md`（每次只跑这一票） |
| 忘了上次跑到哪张票 | 直接输入 `/hl-implement`（不跟票号，自动展示进度并推荐下一票，确认后开跑） |
| 在 Claude Code / Codex 里接着干 | 已拷贝技能到该 Agent 全局目录：同样输入 `/hl-implement 01`；未安装技能：直接说「读 `AGENTS.md`，按协议做 `.scratch/<feat>/issues/01-xxx.md`」 |
