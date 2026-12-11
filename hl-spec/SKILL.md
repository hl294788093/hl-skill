---
name: hl-spec
description: "探索代码库，以可执行 Artifact 统一评审外部契约 spec 与垂直切片草案，确认后一次性落盘 spec.md 与 issues/NN-slug.md。"
disable-model-invocation: true
---

# hl-spec：需求定案与门禁拆票

前期定票面向 Antigravity 原生交互优化，落盘产物保持跨平台纯 Markdown 契约。将当前对话、需求描述或指定方案文档提炼为外部契约 `spec` 与垂直切片草案，经用户审阅确认后，一次性落盘 `.scratch/<feature-slug>/spec.md` 与 `issues/NN-<slug>.md`。

## 1. 探索与上下文收集

- 查看根目录 `GLOSSARY.md` 与 `docs/adr/`（不存在则跳过）；遵守既有术语，发现 ADR 冲突时显式指出。
- 探索代码库现状、复用入口与既有测试先例（Prior Art）；若承接当前会话中刚完成的规划早拦截探库结论，直接复用，不重复盲扫。
- 承接当前会话结论、用户输入或指定源方案文档（源文档只读；大段原始明细/字段字典可在 `References` 中精确指向源文档章节，其余关键口径须独立落盘）。**若上游对话包含原生 `/plan` 产出的代码级施工图，须主动剥离具体文件路径、内部类/函数命名与代码改动细节**，只提炼外部契约、业务规则、Seam 与验收标准。关键边界未拍板时，只问极少量关键澄清问题（或建议先 `/grill-me`）。
- 若本轮确立了新领域术语，或产生了同时满足**难以逆转 + 缺上下文令人意外 + 真实权衡**的架构决策，在阶段一评审中一并提议沉淀至根目录 `GLOSSARY.md`（纯术语，无实现细节）或 `docs/adr/NNNN-<slug>.md`。

## 2. 阶段一：统一评审 Artifact 与门禁暂停（不写仓库）

`<feature-slug>` 使用简洁英文 kebab-case；若 `.scratch/<feature-slug>/` 已存在先向用户确认。**本阶段先不写入 `.scratch/`、`GLOSSARY.md` 或 `docs/adr/`，保持工作区干净。**

**契约边界**：`spec.md` 是外部契约的唯一真相（SSOT）——新模型仅凭 `spec.md` 与单票即可交付一致的外部行为、跨边界协议/存储格式、UI 交互口径与异常边界，无须猜测；**不锁内部代码组织**（内部模块拆分、纯内存类型命名留给实现期自主决断），不写死易过期的文件路径或代码片段（仅原型中比散文更精确的外部 Schema / 状态机可内联并注明出处）。

### 2.1 起草内容

1. **7 节 `spec.md` 草案**：

```markdown
# <特性名称> Spec

Status: in-progress

> 来源：YYYY-MM-DD <讨论上下文 / 源方案文档路径及本次范围>

## Problem Statement
从用户视角说清当前痛点与要解决的问题。

## Solution
从用户视角说清最终方案与达成后的目标状态。

## User Stories
（详尽编号清单，覆盖主流程、子功能与关键边界）
1. As an <actor>, I want <feature>, so that <benefit>.

## Implementation Decisions
- 已拍板决策与 ADR 关联
- 外部契约与业务规则（跨持久化/对外协议边界的数据与状态流转；不锁内部拆分）
- UI 布局与交互口径（如有）
- 边界条件与兼容性

## Testing Decisions
- 只通过公共边界验证外部可观察行为，不耦合实现细节、不写同义反复断言
- 约定测试接缝（Seams）：列出拟测公共边界（既有优先、尽可能高、越少越好），每项附一行「能抓什么 / 会漏什么」
- 既有测试先例（Prior Art）：代码库中可效仿的同类测试

## Out of Scope
- 本期不做范围与已否决方案

## Further Notes
- 其余提醒（无则写「无」）
```

2. **拟沉淀的 `GLOSSARY.md` / `docs/adr/`**（如有）。
3. **垂直切片总表**（列明票号、标题、`Mode`、`Blocked by`、交付行为）：
   - **Tracer Bullet 垂直切片**：每票切出一条窄而完整、可独立验证/演示的端到端链路，体量适配单个全新上下文窗口，显式声明 `Blocked by` 依赖边。
   - **宽重构例外（expand–contract）**：波及全库的机械改动按 Expand（新旧并存）→ 分批 Migrate（均 `Blocked by` Expand）→ Contract（`Blocked by` 全部 Migrate）拆分。
   - **预重构**：发现能让后续改动明显变容易的预重构机会时，作为候选前置票列出待确认。
   - **`Mode: AFK | HITL`**：尽量解耦为纯自动可验的 `AFK`；仅需人工视觉/体验走查或设计拍板时设为 `HITL`（含 `人工：` 验收项）。
4. **审阅核对点**：
   - 约定 Seam 与切片粒度是否合适（偏粗/偏细、是否合并或拆分）？
   - `Blocked by` 依赖边是否精准？
   - `AFK / HITL` 划分是否合理？

### 2.2 呈现与暂停

- **Antigravity（支持可执行 Artifact 的环境）**：将上述 4 部分合并写入一个可执行评审 Artifact（例如 `spec-review-<feature-slug>.md`，设置 `UserFacing: true`、`RequestFeedback: true`），供用户在侧栏划词行内批注或点击 **Proceed** 确认；收到批注时更新该 Artifact 并继续暂停。
- **非 Artifact 环境兜底**：直接在对话中输出上述内容并等待用户回复确认。

**在此停止，等待用户批注或点击 Proceed。**

## 3. 阶段二：一次性落盘并停止

收到 Proceed / 确认后，一次性将已审定定稿写入仓库：

1. 写入 `.scratch/<feature-slug>/spec.md`（仅含 7 节 `spec` 正文，不含切片总表与审阅问题）。
2. 按依赖序从 `01` 起一票一文件落盘 `.scratch/<feature-slug>/issues/NN-<slug>.md`（同步按需懒创建/更新已确认的 `GLOSSARY.md` 与 `docs/adr/`）。工单只做轻量索引与外部验收契约，不与 `spec.md` 双份复述：

```markdown
# NN: <一句话标题>

Status: todo
Mode: AFK | HITL
Blocked by: none

## What to Build
1–2 句话说清本票交付的端到端行为，以及完工后可独立验证/演示的结果。

## References
- `spec.md`：<相关章节>（User Stories: #1, #2）
- （可选）`<源文档路径>`：<精确章节>

## Acceptance Criteria
- [ ] <客观可证伪的外部行为断言：输入/动作 → 可观察结果>
- [ ] <边界/异常行为断言>
- [ ] <自动验证：相关测试、类型检查与构建通过>
- [ ] 人工：<仅 HITL 填写具体核对点；AFK 省略此行>

## Comments
- YYYY-MM-DD：
```

汇报已落盘的 `spec.md` 与工单清单、推荐推进顺序，提示在任意平台使用 `/hl-implement <票号>` 逐票执行（复杂票可组合 `/plan /hl-implement <票号>`，重型 `AFK` 票可搭配 `/goal`，核心逻辑需严格 TDD 时可配合 `/tdd`），**在此停止，不写业务代码**。
