---
name: hl-spec
description: "探索代码库，落盘零猜测外部契约 spec.md，经 Quiz 确认后拆分为垂直切片工单 issues/NN-slug.md。"
disable-model-invocation: true
---

# hl-spec：需求定案与门禁拆票

将当前对话、需求描述或指定方案文档落盘为 `.scratch/<feature-slug>/spec.md`，经用户确认 Seam 与切片草案后，再批量落盘垂直切片工单 `issues/NN-<slug>.md`。

## 1. 探索与上下文收集

- 查看根目录 `GLOSSARY.md` 与 `docs/adr/`（不存在则跳过）；遵守既有术语，发现 ADR 冲突时显式指出。
- 探索代码库现状、复用入口与既有测试先例（Prior Art）。
- 承接当前会话结论、用户输入或指定源方案文档（源文档只读；大段原始明细/字段字典可在 `References` 中精确指向源文档章节，其余关键口径须独立落盘）。关键边界未拍板时，只问极少量关键澄清问题（或建议先 `/grill-me`）。
- 若本轮确立了新领域术语，或产生了同时满足**难以逆转 + 缺上下文令人意外 + 真实权衡**的架构决策，在阶段一汇报时一并提议沉淀至根目录 `GLOSSARY.md`（纯术语，无实现细节）或 `docs/adr/NNNN-<slug>.md`。

## 2. 阶段一：落盘 `.scratch/<feature-slug>/spec.md`

`<feature-slug>` 使用简洁英文 kebab-case；目录已存在时先向用户确认。

**契约边界**：`spec.md` 是外部契约的唯一真相（SSOT）——新模型仅凭 `spec.md` 与单票即可交付一致的外部行为、跨边界协议/存储格式、UI 交互口径与异常边界，无须猜测；**不锁内部代码组织**（内部模块拆分、纯内存类型命名留给实现期自主决断），不写死易过期的文件路径或代码片段（仅原型中比散文更精确的外部 Schema / 状态机可内联并注明出处）。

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

## 3. 阶段一门禁：起草切片并 Quiz（强制暂停）

先不创建 `issues/*.md`。基于 `spec.md` 起草垂直切片：

- **Tracer Bullet 垂直切片**：每票切出一条窄而完整、可独立验证/演示的端到端链路，体量适配单个全新上下文窗口，显式声明 `Blocked by` 依赖边。
- **宽重构例外（expand–contract）**：波及全库的机械改动按 Expand（新旧并存）→ 分批 Migrate（均 `Blocked by` Expand）→ Contract（`Blocked by` 全部 Migrate）拆分。
- **预重构**：发现能让后续改动明显变容易的预重构机会时，作为候选前置票列出待确认。
- **`Mode: AFK | HITL`**：尽量解耦为纯自动可验的 `AFK`；仅需人工视觉/体验走查或设计拍板时设为 `HITL`（含 `人工：` 验收项）。

向用户汇报：`spec.md` 路径、拟沉淀的 Glossary/ADR（如有）、约定 Seam 清单，以及切片总表（票号、标题、`Mode`、`Blocked by`、交付行为），并确认三问：
1. 约定 Seam 与切片粒度是否合适（偏粗/偏细、是否合并或拆分）？
2. `Blocked by` 依赖边是否精准？
3. `AFK / HITL` 划分是否合理？

**在此停止，等待用户确认。**

## 4. 阶段二：落盘 `issues/NN-<slug>.md` 并停止

收到确认后，按依赖序从 `01` 起一票一文件落盘（同步写入已确认的 Glossary/ADR）。工单只做轻量索引与外部验收契约，不与 `spec.md` 双份复述：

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

汇报已落盘的 `spec.md` 与工单清单、推荐推进顺序，提示使用 `/hl-implement <票号>` 逐票执行（核心逻辑需严格 TDD 时可配合 `/tdd`），**在此停止，不写业务代码**。
