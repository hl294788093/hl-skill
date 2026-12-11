---
name: hl-implement
description: "按 AGENTS.md 协议执行单张 HL 工单（跨平台通用：只读核查与按需单票规划、零干扰实现、单票提交与收官归档）。"
disable-model-invocation: true
---

# hl-implement：单票执行与收官归档

严格按仓库 `AGENTS.md` 执行**用户指定的单张工单**（跨平台通用），最多闭环这一张票，不自动推进下一票。

## 1. 定位与核查目标工单（只读）

1. 读取根目录 `AGENTS.md`（若存在），扫描 `.scratch/` 顶层活跃特性目录（跳过 `_archive/`）下的 `issues/*.md`。
2. **未传参、未匹配或多特性重名歧义**：按活跃特性展示进度与未完成工单（票号、标题、`Status`、`Mode`、`Blocked by`），按 `in-progress` → `review` → 依赖已就绪的最小 `todo` 推荐下一步后**停止等待确认**。
3. 命中单票后先报出票号与标题，再核查状态：
   - `done`：提示已完成并停止。
   - `blocked` 或 `Blocked by` 存在未 `done` 前置票：指出阻塞项并停止等待确认。
   - `review`：用户已明确确认通过则直接跳至第 4 步合流闭票；用户给出打回意见则直接在工作区修改并复验后汇报复核；否则汇报待核对的 `人工：` 项与最近存档提交状态，等待指示。
   - `in-progress`：结合 `## Comments` 与 `git diff` 续作。

## 2. 读取契约与可选单票规划门禁（只读）

1. **纯只读收集上下文**（此时不切分支、不改工单状态，保持与各平台只读规划模式兼容）：读取 `spec.md`、目标工单、`## References` 指向的源文档章节，以及存在的根目录 `GLOSSARY.md` 与 `docs/adr/`。
2. **按需单票规划**：
   - 默认直接进入第 3 步零干扰执行。
   - 若用户与 `/plan` / Plan Mode 组合调用（如 `/plan /hl-implement 01`）或显式要求先出计划：基于当前最新代码库与外部契约，仅针对**本票**输出内部实施计划（涵盖后续切分支、实现、AC 验收与 `AFK/HITL` 提交闭环），并暂停等待确认或批注（针对已有工单规划豁免 `/hl-spec` 拆票拦截，仅当本票自身明显过粗时顺口提醒）。收到确认 / `Proceed` 后无缝进入第 3 步。

## 3. 切入分支、零干扰实现与契约验收

1. 确保位于特性分支 `feat/<feature-slug>`（当前在主分支则创建或切换过去），并将目标工单置为 `Status: in-progress`。
2. **只守外部契约，内部完全放权**：严守 `spec.md`、工单与 ADR 的外部行为契约和验收标准，遵守 `GLOSSARY.md` 术语，不越界实现其他工单；内部模块拆分、数据结构、重构节奏与验证手段由模型结合代码库惯例自主决断（参考 `spec.md` §Testing Decisions，围绕外部可观察行为验证）。若用户要求本票走 TDD，调用 `tdd` 技能执行实现。
3. 仅当发现外部契约缺失/二义或与既有 ADR 冲突时，才停下向用户确认。
4. 逐项验证 `## Acceptance Criteria`（跑通相关测试、类型检查与构建；需走查截图可存至 `.scratch/<feature>/walk/`），勾选通过项并在 `## Comments` 追加当日简明记录。不自动调用 `/code-review`。

## 4. 按 `Mode` 闭环提交并停止

提交前确认 `git status`，仅暂存本票改动与目标工单文件：

- **`Mode: AFK`**：全部验收通过 → 置 `Status: done` → `git commit` → 检查第 5 步 → 汇报并停止（在 Antigravity 中重型 `AFK` 票可由用户组合 `/goal` 驱动直至全部 AC 通过）。
- **`Mode: HITL`**：
  - 自动项通过 → 保持 `人工：` 未勾选、置 `Status: review` → `git commit` 留存档点 → 汇报存档哈希与待核对项并停止。
  - 用户确认通过 → 补勾 `人工：`、追加确认记录、置 `Status: done` → 若 `HEAD` 为本票未推送存档点则 `git commit --amend --no-edit`，否则常规提交 → 检查第 5 步 → 汇报并停止。

## 5. 特性收官归档（全票 `done` 时触发）

扫描同一特性下全部 `issues/*.md`，仅当全部为 `done` 时执行：
1. 将 `spec.md` 置 `Status: done`，将 `.scratch/<feature>/` 移入 `.scratch/_archive/<feature>/` 并独立提交归档（确保忽略的 `walk/` 不进暂存区）。
2. 汇报特性分支 `feat/<feature-slug>` 收官，提示合并主分支前可按需显式运行 `/code-review main`，不自动 merge。
