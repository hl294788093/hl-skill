---
name: hl-init
description: >-
  为当前项目初始化或无损接入 HL 轻量工作流骨架（生成/合并 AGENTS.md、更新 .gitignore、
  预建 GLOSSARY.md、docs/adr/ 与 .scratch/）。
  仅在用户显式调用 /hl-init 或明确要求初始化 HL 工作流时使用，切勿在日常开发中自动触发。
---

# hl-init：初始化 HL 工作流骨架

为目标仓库一键搭好 HL 轻量工作流基础结构，保持幂等、零入侵、无技术栈绑定。

## 执行步骤

### 1. 定位仓库根目录
以当前项目的 Git 根目录为准；若尚未初始化 Git，则使用当前工作区根目录并在结束时简短提示。

### 2. 生成或无损合并 `AGENTS.md`
- **若根目录无 `AGENTS.md`**：直接创建并写入下方标准模板（保持纯工作流协议，**禁止**写入技术栈约束、检查命令或语言限制）。
- **若根目录已有 `AGENTS.md`**：
  - 先检查是否已包含 `# 工作流协议` 或 `.scratch/<feature-slug>/`。若已包含，视为已初始化并跳过，避免重复写入；但若其中仍引用旧路径 `docs/GLOSSARY.md`，仅将该路径更新为 `GLOSSARY.md`。
  - 若尚未包含，保留原有全部内容不动，在文件末尾添加空行、`---` 分隔线和空行后，无损追加下方完整模板。

#### `AGENTS.md` 标准模板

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

### 3. 更新 `.gitignore`
- 若无 `.gitignore`，新建文件并写入：
  ```gitignore
  .scratch/*/walk/
  ```
- 若已有 `.gitignore`，检查是否已包含 `.scratch/*/walk/`（或 `.scratch/*/walk`）。未包含则在文件末尾确保换行后追加 `.scratch/*/walk/`；已包含则跳过。

### 4. 预建 `GLOSSARY.md`、`docs/adr/` 与 `.scratch/` 骨架
- **根目录 `GLOSSARY.md`**（与 Matt Pocock `domain-modeling` 及原版 `/tdd`、`/code-review` 的读取路径一致）：
  - 若已存在则**绝不覆盖**；
  - 若不存在但存在旧路径 `docs/GLOSSARY.md`：向用户提议用 `git mv docs/GLOSSARY.md GLOSSARY.md` 迁移（经确认后执行），不另建空文件；
  - 否则创建，仅写入标题与一句定位介绍（不预设具体业务词条）：
  ```markdown
  # 领域术语表

  记录本项目的核心业务概念、标准命名与禁用同义词，按需持续补充；只写领域术语，不写实现细节。
  ```
- **`docs/adr/`**：若不存在则创建目录并放入空文件 `docs/adr/.gitkeep`（以便 Git 追踪骨架）；若目录已存在则跳过。
- **`.scratch/`**：若不存在则创建目录并放入空文件 `.scratch/.gitkeep`；若目录已存在则跳过。

### 5. 汇报并结束
- 清晰列出本次新建、追加更新和跳过的路径。
- **不自动执行 `git commit`**，交由用户确认后再决定是否提交。
