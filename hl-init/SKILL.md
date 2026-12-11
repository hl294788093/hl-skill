---
name: hl-init
description: "初始化或无损追加 HL 轻量工作流协议到当前仓库（AGENTS.md 与 .gitignore）。"
disable-model-invocation: true
---

# hl-init：初始化 HL 工作流协议

以当前 Git 根目录（无 Git 则工作区根目录）为准，幂等写入轻量工作流协议。`GLOSSARY.md`、`docs/adr/` 与 `.scratch/` 均在首次需要时懒创建，不预建空文件。

## 步骤

1. **生成或无损追加 `AGENTS.md`**
   - 已包含 `# 工作流协议` 或 `.scratch/<feature-slug>/` 时跳过。
   - 不存在则新建并写入下方模板；已存在则保留原内容，在末尾追加 `---` 分隔线与下方模板（不写入技术栈约束或构建命令）。

```markdown
# 工作流协议

- **三轨与规划前容量评估**：小修小补、明确 Bug 直接修改并验证；常规需求在单对话内规划并闭环；跨多阶段的大功能在 `.scratch/<feature-slug>/`（`spec.md` + `issues/NN-<slug>.md`）追踪，并在特性分支 `feat/<feature-slug>` 上推进。对新需求做实施规划时，探库摸清波及面后、展开细粒度施工图前先做容量评估（针对已有工单规划时豁免，仅单票明显过粗时顺口提醒）：仅当明确需拆为 3+ 独立阶段、跨天/多会话推进或需跨 Agent 接力时，不展开细粒度计划，直接在聊天中用 3–5 行给出波及摘要、拆票理由与粗粒度阶段轮廓，提示改走 `/hl-spec`（用户要求继续则按单对话规划）；其余正常出单对话计划。
- **领域文档**：设计或修改前先查看根目录 `GLOSSARY.md` 与 `docs/adr/`（不存在则跳过）。遵守标准术语；与既有 ADR 冲突时显式提出。
- **外部契约优先**：严守 `spec.md`、工单与 ADR 中的外部行为、业务规则与对外协议；内部模块拆分、数据结构与实现手法由执行模型自主决断。仅外部契约缺失/二义或冲突既有 ADR 时停下确认。
- **一票一跑**：工单 `Status` 为 `todo | in-progress | review | blocked | done`，`Mode` 为 `AFK | HITL`。每次只执行用户指定的一张票（不自动推进下一张），首次切入特性分支且 `spec.md` 未追踪时先提交契约基线，开工置 `in-progress`，验证通过后勾选验收项并追加 `## Comments`：
  - `AFK`：通过后置 `done` 并 `git commit` 停止。
  - `HITL`：自动项通过后置 `review` 并以正式提交标题先 `git commit` 存档；打回直接在工作区改；人工确认后暂存本票改动与工单、补勾人工项并置 `done`，本地未推送存档点用 `git commit --amend --no-edit` 合流（已推送则常规提交）。
  - 全票 `done`：`spec.md` 置 `done`，特性目录移入 `.scratch/_archive/<feature-slug>/` 并提交归档。
```

2. **更新 `.gitignore`**
   - 确保包含 `.scratch/**/walk/`（已存在则跳过）。

3. **汇报并结束**
   - 列出新建、更新与跳过的路径；不自动执行 `git commit`。
