# 轻量级跨模型工作流设计蓝图（轻技能壳子 × Matt Pocock 工程方法论）

> [!NOTE]
> 本蓝图已在本仓库落地（见 `hl-init/`、`hl-spec/`、`hl-implement/`、`hl-tdd-implement/`）。**技能源码统一存放在本仓库（`hl-skill`）并用 Git 同步，使用时由用户手动拷贝到各 Agent 的全局技能目录**。

---

## 0. 两条核心设计原则

1. **技能壳子轻量，工程方法论内核对齐 Matt Pocock**（有意偏离与 HL 自有扩展在 §2 显式列清单）
   - **裁壳子**：去掉平台适配层（`docs/agents/*`）、远端 Issue 托管同步与分诊标签（`/triage`）、Git 钩子、`/wayfinder` 静态地图、多 Worktree 集群调度；仓库里仅留一份极简 `AGENTS.md` 与纯 Markdown 状态目录 `.scratch/`，换工具（Antigravity / Claude Code / Codex）与换模型零摩擦续作。
   - **留内核**：先探代码库、`/to-spec` 7 节结构（详尽编号 User Stories、Testing Decisions 与 Prior Art、反脆路径约束）与 **Seam 纪律**（既有优先、尽可能高、越少越好、理想为一，并经用户确认）、`domain-modeling` 术语/ADR 沉淀（根目录 `GLOSSARY.md`，ADR 三条件同时满足）、`/to-tickets` Tracer Bullet 垂直切片 + 单上下文窗口粒度 + 阻塞边 DAG + 宽重构 expand–contract + Draft→Quiz→Publish、`/tdd` 预约定 Seam 上的垂直 Red→Green 循环（不预判后续测试、反实现耦合/同义反复/水平切片）、`/code-review` 双轴审查。
2. **只定工作流与契约，不干扰强模型编码发挥**（核心原则：与原则 1 冲突时以本条为准）
   - **工作流层**（`hl-init` / `hl-spec` / `hl-implement`）只管需求保真、外部行为与协议契约、拆票门禁、结果导向验收、Git 分支与提交闭环；**绝不锁死内部代码组织，不设伪量化行数红线或特定技术形态拆票规则**，放手让强模型按最优方式组织代码。
   - **技法与审查层**彻底正交，由用户按任务风险显式决定何时启用：
     - 常规业务 / UI / 联调票 → 用 `/hl-implement`（零干扰强模型直出）；
     - 核心算法 / 复杂状态机 / 高风险业务逻辑票 → 用 `/hl-tdd-implement`（Seam 驱动垂直 Red → Green → Refactor TDD，允许绿灯后即时整理重构）；
     - 重票复核或特性合并主分支前 → 显式调用 `/code-review`（Standards + Spec 双轴审查）。

---

## 1. 核心定案总览

| 维度 | 最终定案 |
| :--- | :--- |
| **切换边界** | 跨工具 + 跨模型通用：状态与规则全落在仓库纯 Markdown，Antigravity / Claude Code / Codex 均能直接读懂续作 |
| **载体形态** | 仓库极简自解释协议（`AGENTS.md` + `.scratch/`）+ 4 个轻量技能（`hl-init` / `hl-spec` / `hl-implement` / `hl-tdd-implement`）的**源码存放在本仓库，作为唯一源头**，换电脑 `git pull` 后手动拷贝到各 Agent 全局技能目录；目标项目里只有 `AGENTS.md` 协议，无技能机制的 Agent 退回读 `AGENTS.md` |
| **需求分档** | **双轨分档**：小改动直做并验证（零过程文档）；中大功能/跨会话任务进入 `.scratch/` 持久化流 |
| **保真标准** | **零猜测保真**：把 `spec.md` + 单张工单交给一个完全没看过前序对话的新模型，无需猜测即可交付外部行为与验收结果一致的成果（内部实现可不同）；纯对话 100% 独立落盘，仓库内源方案文档保真承接 + 超长明细精确章节锚点直读 |
| **拆票门禁** | **两阶段门禁（Draft → Quiz → Publish）**：阶段一先探代码库、沉淀新术语/ADR、落盘 7 节 `spec.md`（含约定 Seam 清单）并展示切片计划总表（含 User Stories 100% 覆盖核对），向用户确认 Seam 清单并 Quiz（粒度、依赖边、`AFK/HITL` 与执行方式），经确认后阶段二批量落盘 `issues/NN-<slug>.md` |
| **规则与知识层** | 砍掉 `docs/agents/` 与 `pre-commit`；`AGENTS.md` 极致轻量只写工作流协议（不含技术栈约束）；`hl-init` 预建根目录 `GLOSSARY.md`、`docs/adr/`、`.scratch/` 骨架；`hl-spec` 阶段即同步提议沉淀新术语与重大 ADR |
| **执行双模式** | **零干扰标准执行 vs 严格 TDD 正交分离**：`/hl-implement` 只守外部契约与验收标准，内部设计与验证层次完全放权；`/hl-tdd-implement` 按 Seam 驱动垂直 Red → Green → Refactor 循环执行；两者均不自动调用 `/tdd` 或 `/code-review` |
| **验收与推进** | **严格一票一跑 + `Mode: AFK \| HITL` 分流闭环**：由用户显式指定跑哪张票，**不自动推进下一票**；`AFK` 票验收通过直接 `done`，`HITL` 票停在 `review` 等人工确认 |
| **Git 提交策略** | **特性分支 + 存档点 + `amend` 合流**：重轨在特性分支 `feat/<feature-slug>` 上推进；`AFK` 票置 `done` 后自动 `git commit`；`HITL` 票置 `review` 后**先 `git commit` 留存档点**（打回修改直接 `git diff` 对比），用户确认通过置 `done` 后用 `git commit --amend --no-edit` 合并进本票提交（仅限未推送本地存档点） |
| **Git 与归档** | `spec` 与 `issues` 入库（仅忽略 `walk/` 截图）；特性收官后整体移入 `.scratch/_archive/<feature>/` 并提示合并前可显式运行 `/code-review main` |

---

## 2. 与 Matt Pocock 原版的关系：内核对齐 / 有意偏离 / HL 扩展 / 裁剪

> [!NOTE]
> 对照基准为最新版 `mattpocock/skills`（`to-spec`、`to-tickets`、`implement`、`implement-spec`、`tdd`、`code-review`、`domain-modeling`、`codebase-design`、`setup-matt-pocock-skills`）。

### 2.1 内核对齐

| Matt 原版 | HL 落点 |
| :--- | :--- |
| `/to-spec`：先探代码库；7 节结构（Problem / Solution / 详尽编号 User Stories / Implementation Decisions / Testing Decisions 含 Prior Art / Out of Scope / Further Notes）；不写文件路径与代码片段（原型片段例外） | `hl-spec` 阶段一 |
| `/to-spec` Seam 纪律：既有 Seam 优先、取尽可能高的 Seam、越少越好（理想为一）、与用户确认 | `hl-spec` §Testing Decisions + 阶段一门禁确认；工单 `Test seam` 引用 Seam 编号 |
| `/to-tickets`：Tracer Bullet 垂直切片、每票可独立演示/验证、单个全新上下文窗口粒度、阻塞边、宽重构 expand–contract、Quiz（粒度/阻塞边/合并拆分）通过后再 Publish、本地 `.scratch/<feature>/issues/NN-slug.md` 一票一文件 | `hl-spec` 阶段一门禁 + 阶段二 |
| `domain-modeling`：根目录 `GLOSSARY.md`（只写领域术语）+ `docs/adr/`；ADR 仅在难以逆转、缺上下文令人意外、真实权衡三条件**同时满足**时提议；与既有术语/ADR 冲突时显式指出 | `hl-spec` 第 3 步、`AGENTS.md` |
| `/tdd`：只在预约定 Seam 上测试、Red 先于 Green、不预判后续测试/不加投机特性、垂直切片、反实现耦合/同义反复/水平切片、Mock 仅限系统边界 | `hl-tdd-implement` |
| `/code-review`：Standards + Spec 双轴并行审查 | 直接复用原版，由用户显式调用 |

### 2.2 有意偏离（原则 2 优先或工具链/偏好所致）

| Matt 原版 | HL 处理 | 理由 |
| :--- | :--- | :--- |
| `/implement` 默认驱动 `/tdd`，每票完成后自动 `/code-review` 并补提交修复 | `/hl-implement` 默认不跑 TDD、不自动审查；TDD 改由 `/hl-tdd-implement` 显式启用，审查由用户显式调用 | 原则 2：TDD 约束编码节奏；逐票双子代理审查开销高 |
| `/to-spec` Implementation Decisions 列出要建/改的模块及其接口 | 只锁外部契约，既有接入点仅作非约束性参考 | 原则 2：预设模块拆分即锁死内部代码组织 |
| `/tdd` 重构不在循环内，归 review 阶段 | `hl-tdd-implement` 允许绿灯后即时重构 | 原则 2；且 HL 不自动审查，重构需有落点 |
| `/tdd` 每轮一个测试、最小实现 | 以“一个行为切片”为单位，允许干净直接的实现（仍不预写后续切片功能） | 原则 2：不机械微管理 |
| 原型片段（reducer / 状态机 / 类型形状）可内联 spec | 仅限外部契约 Schema、协议类型或业务状态机 | 原则 2：避免内部类型被当成契约 |
| `/to-tickets` 预重构（prefactor）先行 | 仅作为候选前置票在门禁中提出，经用户拍板才切票 | 原则 2：预设内部重构方案需用户授权 |
| `/to-spec` 不访谈用户 | 关键边界未拍板时允许极少量澄清 | 零猜测保真兜底 |
| `domain-modeling` 术语在讨论中即时写入、不攒批 | `hl-spec` 阶段一统一提议沉淀 | 工具链：内置 `/grill-me` 无状态 |
| `domain-modeling` 懒创建 `GLOSSARY.md` / `docs/adr/` | `hl-init` 预建骨架 | 个人偏好：开箱即见结构 |

### 2.3 HL 自有扩展（非 Matt 方法论，属工作流层）

| 扩展 | 作用 |
| :--- | :--- |
| 双轨分档（轻轨直做） | 小改动零摩擦 |
| 零猜测保真标准 + 源方案文档章节直读 | 跨模型/跨工具接力 |
| 工单 `Mode: AFK \| HITL`、`Status` 五态、`Test seam` 引用字段、`## Scope` / `## References` | 单票自包含与闭环分流 |
| User Stories 100% 覆盖校验、5 项红牌自检 | 拆票质量门禁 |
| 特性分支 + HITL 存档提交 + `amend` 合流、全票收官归档 `_archive/` | Git 闭环 |
| 一票一跑、无参进度导航 | 可控推进 |

### 2.4 裁剪

| 原版组件 | 处理 | 理由 |
| :--- | :--- | :--- |
| `setup-matt-pocock-skills` 生成的 `docs/agents/*`（issue-tracker / triage-labels / domain） | 并入极简 `AGENTS.md` | 消除多文件跳转 |
| 远端 Tracker（GitHub/GitLab）、`/triage` 标签、`/wayfinder` | 裁剪 | 纯 Markdown 零外围依赖 |
| `/implement-spec` 集成分支 + 多 Worktree 子代理并行 | 裁剪（保留单票可控推进） | 保留 DAG，必要时仍可手动多会话并行跑无阻塞 AFK 票 |
| `/prototype`、`/handoff`、`/retro` 等外围流程 | 不纳入 HL | 需要时直接使用原版 |

---

## 3. 仓库极简文件架构

### 冷启动形态（刚运行 `/hl-init`）

```text
<repo-root>/
├── AGENTS.md                 ← 极简纯工作流协议（约 30 行，零技术栈约束）
├── GLOSSARY.md               ← 仅含标题与一句定位介绍，不含具体业务词条
├── .gitignore                ← 确保包含 `.scratch/*/walk/`
├── docs/
│   └── adr/                  ← 预建空目录（后续按需存放架构决策记录）
└── .scratch/                 ← 预建空目录（后续按特性存放 spec 与 issues）
```

### 运行中形态（包含活跃特性、已归档特性与沉淀的术语/ADR）

```text
<repo-root>/
├── AGENTS.md
├── GLOSSARY.md               ← hl-spec 定案时同步沉淀标准术语
├── docs/
│   └── adr/                  ← hl-spec 定案时同步沉淀重大架构决策
│       └── 0001-xxx.md
└── .scratch/
    ├── <active-feature>/     ← 顶层只留“进行中”的特性，换模型一眼定位
    │   ├── spec.md           ← 7 节零猜测保真规格书（SSOT）
    │   ├── issues/
    │   │   ├── 01-xxx.md     ← 一票一文件（Mode: AFK, Status: done）
    │   │   ├── 02-xxx.md     ← 下一张待做（Mode: AFK, Status: todo）
    │   │   └── 03-xxx.md     ← 含人工验收项（Mode: HITL, Status: review）
    │   └── walk/             ← 可选，已 gitignore，存放浏览器/人工走查截图
    └── _archive/             ← 历史完工特性归档区，保留 Git 溯源但不干扰当前视野
        └── <done-feature>/
```

---

## 4. 端到端双轨工作流

```mermaid
flowchart TD
    Start["收到新需求 / 任务"] --> Route{"复杂度判断"}
    Route -->|"小改动 / 明确 Bug（单步可控）"| Fast["轻轨：直接修改并验证（零 .scratch 文档）"]
    Fast --> DoneFast["提交 / 结束"]

    Route -->|"中大功能 / 方案未定 / 需跨会话接力"| Grill{"需求是否已清晰？"}
    Grill -->|"否"| DoGrill["运行 Antigravity 内置 /grill-me"]
    DoGrill --> SpecS1
    Grill -->|"是（或已有方案文档）"| SpecS1

    SpecS1["/hl-spec 阶段一：探索代码库 → 沉淀 Glossary/ADR → 落盘 7 节 spec.md（含约定 Seam）→ 切片草案过 5 项自检 → 确认 Seam 清单 + 切片总表 Quiz 三问"] --> Gate{"用户评审确认？"}
    Gate -->|"调整 Seam / 粒度 / 依赖 / AFK-HITL"| SpecS1
    Gate -->|"确认"| SpecS2["/hl-spec 阶段二：批量落盘 issues/01..NN.md → 汇报并停止"]

    SpecS2 --> PickMode{"用户选择本票执行方式"}
    PickMode -->|"常规业务 / UI / 联调（零干扰）"| RunStd["/hl-implement <票号>"]
    PickMode -->|"核心逻辑 / 复杂状态机（严格 TDD）"| RunTDD["/hl-tdd-implement <票号>"]

    RunStd --> Exec["切入 feat/<feature> → 读 spec + 工单 + References 源章节 → 置 in-progress → 守外部契约、内部放权实现与验收"]
    RunTDD --> Exec

    Exec --> Mode{"本票 Mode"}
    Mode -->|"Mode: AFK（无 人工： 项）"| AutoDone["置 Status: done → 自动 git commit → 汇报完工并停止"]
    Mode -->|"Mode: HITL（含 人工： 项）"| WaitReview["置 Status: review → 先 git commit 留存档点 → 汇报待核对项并停止"]
    WaitReview -->|"打回修改"| FixReview["工作区直接修改（git diff 清晰对比）并复验 → 再等确认"]
    FixReview --> WaitReview
    WaitReview -->|"用户确认通过"| ManualDone["补勾人工项、置 Status: done → git commit --amend 合并进本票提交"]

    AutoDone --> More{"该特性是否全票 done？"}
    ManualDone --> More
    More -->|"否"| WaitNext["结束本轮，等待用户下次指定下一票"]
    More -->|"全票 done"| Archive["收官：spec 置 done → 移入 .scratch/_archive/ 并提交 → 提示显式运行 /code-review main 并合并回主分支"]
```

---

## 5. 标准模板规范

### 5.1 `AGENTS.md` 极简纯工作流模板（跨工具通用入口，不含技术栈约束）

```markdown
# 工作流协议

## 双轨分档
- **轻轨**：小修小补、明确 Bug 或单步可控改动 → 直接修改并验证，不创建 `.scratch/` 文档。
- **重轨**：多步骤、方案待定或需跨会话/换模型接力的功能 → 在 `.scratch/<feature-slug>/` 下追踪，并在特性分支 `feat/<feature-slug>` 上推进。

## 领域文档
- 设计或修改不熟悉的模块前，先查看根目录 `GLOSSARY.md` 与 `docs/adr/`（尚无具体条目或文件则直接跳过）。
- 遵循 `GLOSSARY.md` 中的标准术语；若方案与既有 ADR 冲突，必须显式提出，不得静默推翻。

## 实现边界
- 严守 `spec.md`、工单与 ADR 中的外部契约（可观察行为、业务规则、对外接口/存储协议、UI 交互口径）与验收标准；内部模块拆分、数据结构与实现手法由执行模型结合代码库惯例自主决断，标注为非约束性参考的内容不构成约束。
- 仅当外部契约缺失/二义或与既有 ADR 冲突时，才停下向用户确认。

## 特性目录（`.scratch/<feature-slug>/`）
- `spec.md`：已定案的零猜测保真规格书（SSOT）。
- `issues/NN-<slug>.md`：从 `01` 起编号的垂直切片工单，一票一文件。
- `walk/`：可选的本地走查截图目录（已被 `.gitignore` 忽略）。
- 特性全部完工后移入 `.scratch/_archive/<feature-slug>/`，保证 `.scratch/` 顶层只保留当前活跃特性。

## 工单执行与提交
合法 `Status:` 取值：`todo` | `in-progress` | `review` | `blocked` | `done`；合法 `Mode:` 取值：`AFK` | `HITL`。
1. **每次仅执行用户指定的一张工单**（严禁自动开始下一张票），开工前确保位于特性分支 `feat/<feature-slug>`，读取 `spec.md`、目标工单及 `## References` 指向的源文档章节，置 `Status: in-progress`。
2. 实现后逐项验证 `## Acceptance Criteria` 与 `## User Stories Addressed`（跑通相关测试与检查），更新勾选并在 `## Comments` 追加简明记录。
3. 闭环与提交：
   - **`Mode: AFK` 票**（无 `人工：` 项）：验证通过后置 `Status: done`，为本票改动执行 `git commit`，汇报完工并停止。
   - **`Mode: HITL` 票**（含 `人工：` 项）：自动项通过后置 `Status: review`，**先执行一次 `git commit` 作为存档点**，汇报待核对项并停止；若打回修改直接在工作区改（便于 `git diff` 对比）；用户确认通过后补勾人工项、置 `Status: done`，用 `git commit --amend --no-edit` 合并进本票提交（仅限未推送的本地存档点，否则常规提交）。
   - **特性收官**：当特性下全部工单均为 `done` 时，将 `spec.md` 标为 `Status: done`，把特性目录移入 `.scratch/_archive/<feature-slug>/` 并提交归档，再提示用户按需运行 `/code-review main` 并合并特性分支回主分支。
```

---

### 5.2 `.scratch/<feature>/spec.md` 7 节零猜测保真模板

```markdown
# <特性名称> Spec

Status: in-progress

> 来源：YYYY-MM-DD <grilling 讨论 / 仓库内源方案文档路径及本次落地范围>

## Problem Statement
严格从用户/系统使用方视角说清当前痛点与要解决的问题。

## Solution
严格从用户视角说清最终方案、交互体验与达成后的目标状态。

## User Stories
（极度详尽的编号清单，覆盖主流程、所有子功能与关键边界场景，供后续工单 100% 映射回溯）
1. As an <actor>, I want <action/feature>, so that <benefit>.
2. As an <actor>, I want <action/feature>, so that <benefit>.

## Implementation Decisions
（基于代码库探索编写；只锁外部硬契约，不锁内部代码组织——凡是新模型无法凭空推导的外部/业务细节必须写实，内部实现结构交由执行阶段自主决断）
- **已拍板决策与 ADR 关联**：关键技术选型、产品/交互拍板及其理由（防止后续模型静默推翻）
- **外部契约与业务规则**：跨边界的核心实体、字段名与枚举值（仅限持久化/Codec 格式、对外 API/RPC 载荷、URL/路由参数等外部可观察边界；纯内存态内部类型与命名、票与票之间的内部模块接口均不在此列——后续票直接读取前序票的真实代码对接）、业务公式、状态流转与权限/校验规则
- **UI 布局与交互口径**（如有 UI）：页面/面板分区、核心交互与快捷键、空态/加载态/禁用态/错误态及联动逻辑（必要时配 ASCII 草图或状态图）
- **边界条件与兼容性**：极端输入、失败降级、历史数据迁移或兼容口径
- **既有代码接入点**（可选，非约束性参考）：需复用的既有模块或惯例；仅定位真实入口，不预先锁死新代码的内部拆分

## Testing Decisions
- **验证原则**：围绕外部/公共边界验证可观察行为，不耦合私有实现细节、不写同义反复断言
- **约定测试接缝（Seams）**：编号列出本特性的 Seam（`S1`、`S2`…），每项含业务能力边界描述、“能抓什么 / 会漏什么”，并标明复用既有 Seam 还是新提议 Seam（既有优先、尽可能高、越少越好，理想为一）；自动化测试只落在这些经用户确认的 Seam 上
- **最低验证要求**：明确哪些核心业务逻辑/状态/契约至少须经约定 Seam 的自动化测试覆盖，哪些 Seam 之外的纯 UI/样式/轻交互至少须经静态检查/构建 + 人工或浏览器走查验证；此为下限而非上限，执行阶段可自主加强验证层次
- **既有测试先例（Prior Art）**：列出代码库中可供效仿的同类测试参考

## Out of Scope
- 明确本期不做的范围、已否决的替代方案与禁区（Non-Goals）

## Further Notes
- 残余上下文、跨阶段演进提示、性能/安全特别提醒（无则写“无”）
```

---

### 5.3 `.scratch/<feature>/issues/NN-<slug>.md` 垂直切片单票执行模板

```markdown
# NN: <一句话工单标题>

Status: todo
Mode: AFK | HITL
Blocked by: none
Test seam: <S1, S2 | none>

## What to Build
用 1–2 句话说清本票交付的垂直切片 / 端到端能力，以及完工后新会话可独立验证或演示的行为。

## User Stories Addressed
- 覆盖 `spec.md` User Stories：#1, #2, #5

## References
- `spec.md`：<本票强相关的具体章节，如 §Implementation Decisions、§Testing Decisions>
- （可选，仓库内源方案文档超长明细直读锚点）`<源文档路径>`：<精确章节号/小节名>

## Scope
- **外部契约（必须遵守）**：<本票必须遵守的外部接口/协议/存储格式契约，或指向 `spec.md` 对应章节>
- **既有接入点（可选，非约束性参考）**：<本票可能触达的代码库既有入口；执行阶段可按真实代码选择更合理的接入方式；不写死未创建文件路径与内部模块拆分>
- **核心行为与细则**：
  - <不限行数，以“新模型无需猜测”为准：写透本票专属外部行为、跨边界字段/枚举（持久化/对外协议层面）、业务规则、状态流转、交互态与边界异常；不预设内部代码组织，禁止贴大段逐行实现代码或伪代码>
- **本票不做（防越界，可选）**：<明确留给后续票号的能力>

## Acceptance Criteria
- [ ] 核心行为断言 1：<客观可证伪的「外部输入/动作 → 可观察结果」，不引用未创建的内部符号>
- [ ] 边界 / 异常行为断言 2：<具体边界或失败降级场景>
- [ ] 可演示 / 自动校验通过：<完工后新会话可独立验证的行为，及相关测试/类型检查/构建通过>
- [ ] 人工：<仅 Mode: HITL 时填写，写明具体走查动作、设计拍板点或肉眼核对点；Mode: AFK 严禁包含此行>

## Comments
- YYYY-MM-DD：
```

---

## 6. 本仓库内 4 技能规划与分发

本仓库（`hl-skill`）是技能的**唯一源码源头**：4 个技能在此编写、迭代、提交，按需渐进式加载：

```text
hl-skill/
├── hl-init/SKILL.md            ← 工作流骨架初始化
├── hl-spec/SKILL.md            ← 需求保真定案与两阶段门禁拆票
├── hl-implement/SKILL.md       ← 单票标准执行（零干扰强模型发挥）与收官归档
├── hl-tdd-implement/SKILL.md   ← 单票严格 TDD 执行（垂直 Red→Green→Refactor）与收官归档
├── HL工作流技能方案.md          ← 本方案
└── README.md                   ← 使用与分发说明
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
> - 每次更新技能后，重新拷贝覆盖到各 Agent 全局目录即可生效。
> - 目标项目只通过 `/hl-init` 落下 `AGENTS.md` 与目录骨架，不携带技能文件。

### 技能职责速览
1. **`hl-init`**：幂等生成/无损合并极简 `AGENTS.md`，追加 `.gitignore`（`.scratch/*/walk/`），预建根目录 `GLOSSARY.md`、`docs/adr/` 与 `.scratch/`。
2. **`hl-spec`**：
   - 先探代码库与既有测试先例（Prior Art），核对 `GLOSSARY` / `ADR` 冲突；
   - 按零猜测保真原则承接对话或仓库内方案文档；严分“外部硬契约”与“内部代码组织”，只锁外部行为/协议/ADR（字段与枚举仅锁跨持久化/对外协议边界的部分，票间内部接口不锁、后续票读真实代码对接；Seam 以业务能力边界描述而非未创建的函数签名；验收标准只以外部可观察入口表述；既有接入点仅作非约束性参考），不锁内部实现，落盘 7 节 `spec.md` 并同步提议沉淀新术语/ADR（ADR 需三条件同时满足）；
   - **Seam 纪律**：在 §Testing Decisions 编号列出约定 Seam（既有优先、尽可能高、越少越好，附“能抓什么 / 会漏什么”），工单 `Test seam` 只引用其编号；
   - **两阶段门禁**：阶段一落盘 `spec.md` 后构思 Tracer Bullet 垂直切片草案（允许将可经公共契约独立自动验证的高复杂度核心逻辑先切为 `AFK` 票；宽重构按 expand–contract 排序；预重构仅作候选前置票待用户拍板）、过 5 项高纯度自检（无伪行数红线与特定技术偏见，含 100% 故事覆盖与 Seam 引用校验），向用户确认约定 Seam 清单、展示切片计划总表并 Quiz 三问（粒度、依赖边、`AFK/HITL` 与执行方式），经确认后阶段二批量落盘 `issues/01..NN.md`。
3. **`hl-implement`**：
   - 精准定位单票（无参展示进度与推荐下一步），切入 `feat/<feature-slug>`，直读 `spec.md` + 工单 + `## References` 源方案章节；
   - **外部契约守护 + 内部完全放权**：严守外部契约、验收标准与 ADR，内部模块结构、编码/重构节奏与验证手段（不低于 spec 最低验证要求；自动化测试落在 spec 约定 Seam 上，约定外新增 Seam 需先确认）均由强模型自主决断，为完成本票对既有代码做必要重构不属越界；仅外部契约缺失/二义或 ADR 冲突时停下确认；
   - 按 `Mode: AFK | HITL` 安全提交（提交信息优先遵循仓库既有风格，无惯例时用 conventional commit）并严格单票停止；全票 `done` 后归档并提示合并前可显式运行 `/code-review main`。
4. **`hl-tdd-implement`**：
   - 独立自包含，完整复用定位、分支、源章节直读、外部契约边界、`AFK/HITL` 提交与归档协议；
   - 实现阶段先执行 Seam 门禁（只在预约定 Seam 上测试：工单引用 spec 约定 Seam 时直接开跑，Seam 视为业务能力边界、可映射到更合理的公共接口；`none` 时暂停确认是否临时定 Seam 或改用 `/hl-implement`；省略、旧票 `auto` 或过程中需新增 Seam 时，先列出拟测 Seam 及“能抓什么 / 会漏什么”经用户确认），随后执行 Seam 驱动垂直 **Red → Green → Refactor** 循环（按行为切片先测后写、Green 只实现当前切片不预写后续功能、允许绿灯后即时重构整理、禁止水平批量写测与同义反复断言、禁止耦合内部实现的脆弱 Mock，但 I/O、非确定性因素与架构端口边界可用 Fake/Stub/Mock）；`HITL` 打回时仅逻辑/契约缺陷先补失败测试，纯视觉/文案/体验微调直接修改并回归。

---

## 7. 日常使用心智速查表

| 你想做什么 | 怎么触发 |
| :--- | :--- |
| 新项目接入这套工作流 | `/hl-init` |
| 小修小补 / 明确小 Bug | 直接提需求（轻轨，零 `.scratch` 文档） |
| 中大需求想先聊清决策树 | `/grill-me` → 聊完直接输入 `/hl-spec` |
| 已有现成方案文档直接定案拆票 | `/hl-spec docs/方案.md`（阶段一落 `spec.md` + Quiz 草案，确认后再落全票） |
| 跑常规业务 / UI / 联调工单（零干扰） | `/hl-implement 01` |
| 跑核心逻辑 / 状态机 / 高风险算法工单（严格 TDD） | `/hl-tdd-implement 02` |
| 忘了上次跑到哪张票 | `/hl-implement`（不跟票号，自动展示进度并推荐下一步） |
| 重票复核或合并主分支前双轴审查 | 显式运行 `/code-review HEAD~1` 或 `/code-review main` |
| 在 Claude Code / Codex 里接着干 | 已拷贝技能：同样 `/hl-implement 01` 或 `/hl-tdd-implement 02`；未装技能：说「读 `AGENTS.md`，按协议做 `.scratch/<feat>/issues/01-xxx.md`」 |
