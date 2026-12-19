# 轻量级跨模型工作流设计蓝图

> [!NOTE]
> 本蓝图已落地为仓库内 3 个极简技能（`hl-init/`、`hl-spec/`、`hl-implement/`）。**本仓库是唯一源码源头**，迭代后手动拷贝到各 Agent 全局技能目录使用。

---

## 1. 三条设计原则（按优先级排序）

1. **只定工作流与契约，不干扰强模型编码发挥**
   - `spec.md` 与工单只锁外部可观察行为、业务规则、跨边界协议与验收标准；内部模块拆分、数据结构、重构节奏与验证层次完全放权，单票执行前由各平台模型自行规划发挥。唯一例外是用户明确拍板的跨票架构契约（模块物理隔离目录与依赖方向、跨票共享的核心归一化 Schema / 状态机），须落位 `R#` / `Seam` / `ADR`。
   - `/tdd`、`/code-review` 与原生 `/plan`、`/goal`、`/boost` 正交组合，由用户按需显式调用，绝不内置捆绑或自动触发。
2. **最大化原生能力，壳子极致轻量**
   - 遵循 Matt Pocock `writing-for-agents` 的反膨胀原则：消除跨文件重复（SSOT）、消除否定式废话与强模型默认已懂的 No-ops、清理历史兼容沉积。
   - **前期定票优先吃满 Antigravity 原生能力**（单对话中档任务直接走 `/plan` + `Proceed`/`/goal`，零 `.scratch` 文档；`hl-spec` 借用可执行 Artifact 侧栏行内批注 + `Proceed` 门禁）；**执行期保持跨平台通用**（`AGENTS.md` 与 `.scratch/` 为纯 Markdown 契约）。
   - 3 个技能全设 `disable-model-invocation: true`（零常驻上下文税）；仓库 `AGENTS.md` 压到 10 行级；`GLOSSARY.md`、`docs/adr/`、`.scratch/` 按需懒创建。
   - **让渡仓库约定**：目标仓库 `AGENTS.md` 另有分支、提交格式、`--amend` 禁用或必选门禁等规定时，技能默认行为让位于仓库约定。
3. **工程方法论内核取精对齐 Matt Pocock（与 1、2 冲突时果断舍弃）**
   - **保留内核**：先探代码库、纯需求外部契约（4 节轻全局 `spec.md` + `R1/R2` 全局锚点 + 1–3 行高层 Seam）、Tracer Bullet 垂直切片 + 单上下文窗口粒度 + `Blocked by` DAG + 破坏性迁移期 expand–contract、Artifact 评审门禁、`domain-modeling` 术语与三条件 ADR、按需 `/tdd` 与 `/code-review`。
   - **基于原则 1 & 2 舍弃**：
     - 舍弃 `User Stories` / `Prior Art` /「能抓什么/会漏什么」八股、`Implementation Decisions` 实现向标题与常规需求的预重构前置票；
     - 舍弃独立 `hl-tdd-implement` 技能（不再复制整套工单闭环，需要 TDD 时直接组合 `/tdd`）；
     - 舍弃工单级 `Test seam` 字段与 `hl-implement` 内的 Seam 变更审批门禁（Seam 精简为 `spec.md` 内 1–3 行验证边界）；
     - 舍弃 5 项红牌形式自检与 User Stories 100% 编号对账表；
     - 舍弃膨胀的四段式工单 `## Scope`（实行三层零重复：跨票进 `spec.md` 的 `R#`、单票独占进工单 `## 需求细节` 且可省略、AC 保持 3–5 条端到端断言）；
     - 舍弃 `hl-init` 预建空 `GLOSSARY.md` / `.gitkeep`（改为懒创建）；
     - 舍弃多平台 Tracker 适配层（`docs/agents/*`）、`/triage`、`/wayfinder`、多 Worktree 调度。

---

## 2. 端到端三轨工作流

```mermaid
flowchart TD
    Start["收到新需求 / 任务"] --> Route{"初步判断"}
    Route -->|"小改动 / 明确 Bug"| Fast["轻轨：直接修改并验证（零 .scratch 文档）"]
    Fast --> DoneFast["提交 / 结束"]

    Route -->|"中上需求"| Grill{"需求是否清晰？"}
    Grill -->|"否"| DoGrill["/grill-me"]
    DoGrill --> BigCheck{"是否一眼确定为跨天/多会话大需求？"}
    Grill -->|"是（或已有方案文档）"| BigCheck

    BigCheck -->|"否（中档/不确定）"| NativePlan["/plan 探库 → 按 AGENTS.md 早拦截容量评估"]
    NativePlan --> Cap{"明确 3+ 独立阶段 / 跨天/多会话（单会话装不下）？"}
    Cap -->|"否（宽松放行）"| SingleConv["单对话原生闭环：Plan Artifact → Proceed / /goal（零 .scratch）"]
    SingleConv --> DoneFast
    Cap -->|"是（聊天 3–5 行早拦截）"| Override{"用户强制单对话？"}
    Override -->|"是"| SingleConv
    Override -->|"否"| SpecS1

    BigCheck -->|"是"| SpecS1
    SpecS1["/hl-spec 阶段一：复用探库（剥离代码细节）→ 可执行 Artifact 统一评审 spec + Seam + 切片"] --> Gate{"侧栏批注 / Proceed？"}
    Gate -->|"行内批注"| SpecS1
    Gate -->|"Proceed"| SpecS2["/hl-spec 阶段二：一次性落盘 .scratch/spec.md + issues/01..NN.md → 停止"]

    SpecS2 --> Exec["跨平台 /hl-implement <票号>（先只读核查与读契约；复杂票配 /plan，重型 AFK 配 /goal，需 TDD 配 /tdd，高难核心配 /boost）"]
    Exec --> Mode{"本票 Mode"}
    Mode -->|"AFK"| AutoDone["Status: done → git commit → 停止"]
    Mode -->|"HITL"| WaitReview["Status: review → 存档 commit → 等确认"]
    WaitReview -->|"打回"| FixReview["工作区直接修改（git diff 清晰对比）并复验"]
    FixReview --> WaitReview
    WaitReview -->|"确认通过"| ManualDone["补勾人工项、Status: done → git commit --amend 合流"]

    AutoDone --> More{"全票 done？"}
    ManualDone --> More
    More -->|"否"| WaitNext["停止，等待指定下一票"]
    More -->|"是"| Archive["spec 置 done → 移入 .scratch/_archive/ 提交 → 告知未合并"]
    Archive --> Ask{"选择框：下一步？"}
    Ask -->|"（推荐）收官总审"| FinalReview["给出 /code-review 与合并指令，用户新开会话显式审查"]
    FinalReview -->|"有问题"| FinalFix["特性分支直接修复提交（无须重开工单）"]
    FinalFix --> FinalReview
    FinalReview -->|"通过，任意会话发送合并指令"| Merge["合并进主分支（PR 流程则推送并提示发 PR）"]
    Ask -->|"直接合并"| Merge
    Ask -->|"稍后处理"| Later["保留分支；下次新建特性分支时再提醒"]
```

---

## 3. 核心契约模板

### 3.1 `AGENTS.md`（约 10 行，跨工具通用）

由 [`hl-init/SKILL.md`](hl-init/SKILL.md) 幂等写入，仅含三轨分流与规划前容量早拦截（高门槛 3+ 独立阶段/跨天/多会话、单票规划豁免；`hl-spec` 对称反向拦截）、领域文档懒读与 ADR 冲突必提、外部契约优先、一票一跑与 AFK/HITL/归档闭环，零技术栈约束。

### 3.2 `.scratch/<feature>/spec.md`（4 节轻全局需求契约）

由 [`hl-spec/SKILL.md`](hl-spec/SKILL.md) 经阶段一可执行 Artifact（表块分离：4 节 `spec` + 单行拓扑总表 + 分块单票明细）评审确认后，在阶段二随工单一次性无损落盘：`背景与目标` / `全局规则与外部契约`（`R1` / `R2` 编号，仅放跨票共享规则与用户拍板的跨票架构契约，不锁单票内部实现）/ `验证边界 (Seam)`（1–3 行）/ `不做范围与已否决项`。

### 3.3 `.scratch/<feature>/issues/NN-<slug>.md`（自包含纯需求垂直切片工单）

由 [`hl-spec/SKILL.md`](hl-spec/SKILL.md) 阶段二经 `Proceed` 确认后随 `spec.md` 一次性无损拆盘：

```markdown
# NN: <一句话标题>

Status: todo
Mode: AFK | HITL
Blocked by: none

## 需求目标
1–2 句话说清本票交付的用户可见端到端行为，以及完工后可独立验证/演示的结果。

## 需求细节
（仅承载本票独占的 /grill-me 交互口径、业务规则与边界约定，逐条无损落位、不写实现；若已被 R# 与 AC 完整覆盖则省略本节）
- ...

## References
（两项均无时省略本节）
- `spec.md`：R1, R2（无跨票引用可省略）
- `<源文档路径>`：<精确章节>（无源文档引用可省略）

## Acceptance Criteria
- [ ] <客观可证伪的外部行为断言：输入/动作 → 可观察结果>
- [ ] <边界/异常行为断言>
- [ ] <自动验证：相关测试、类型检查与构建通过>
- [ ] 人工：<仅 HITL 填写具体核对点；AFK 省略此行>

## Comments
- YYYY-MM-DD：
```

---

## 4. 仓库结构与分发

```text
hl-skill/
├── hl-init/SKILL.md        ← 极简 AGENTS.md（含三轨与容量早拦截）与 .gitignore 初始化
├── hl-spec/SKILL.md        ← Antigravity Artifact 统一评审 + Proceed 一次性落盘 spec.md 与极简单票
├── hl-implement/SKILL.md   ← 跨平台单票执行（只读按需规划、零干扰实现、AFK/HITL 闭环与收官归档）
├── HL工作流技能方案.md      ← 本方案
└── README.md               ← 使用与分发说明
```

分发方式：在任意电脑 `git pull` 本仓库，手动拷贝技能目录至各 Agent 全局技能目录（Antigravity `~/.gemini/config/skills/` 拷贝全部 3 个；Claude Code `~/.claude/skills/` 与 Codex `~/.agents/skills/` 至少拷贝 `hl-init` 与 `hl-implement`）。
