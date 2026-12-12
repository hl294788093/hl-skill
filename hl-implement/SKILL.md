---
name: hl-implement
description: "按 AGENTS.md 协议执行单张 HL 工单（跨平台通用：只读核查与按需规划、零干扰实现、单票提交与收官归档）。"
disable-model-invocation: true
---

# hl-implement：单票执行与收官归档

按仓库 `AGENTS.md`（有分支、提交格式、禁 `--amend`、PR 流程或门禁约定时优先从之）执行**用户指定的单张工单**。单次运行达任一**合法终态**即停止：本票达 `done`（`AFK`）或 `review`（`HITL`）并提交，或因前置阻塞 / 外部契约缺失二义 / ADR 冲突显式挂起待拍板；禁脑补二义契约、代勾 `人工：` 项或自动续跑下一票。

## 1. 定位与核查目标工单（只读）

1. 读取根目录 `AGENTS.md`（若存在），扫描 `.scratch/` 顶层活跃特性（跳过 `_archive/`）下的 `issues/*.md`。
2. **未传参、未匹配或多特性重名歧义**：按活跃特性展示进度与未完成工单（票号、标题、`Status`、`Mode`、`Blocked by`），按 `in-progress` → `review` → 依赖就绪的最小 `todo` 推荐下一步待确认。
3. 命中单票先报票号与标题，再核查 `Status`：
   - `done`：提示已完成。
   - `blocked` 或 `Blocked by` 含未 `done` 前置票：指出阻塞项待确认。
   - `review`：用户明确确认通过 → 跳至第 4 步合流闭票；给出打回意见 → 工作区直接修改、复验后汇报复核；否则汇报待核对 `人工：` 项与最近存档提交状态待指示。
   - `in-progress`：结合 `## Comments` 与 `git diff` 续作。
4. 以上任意核查未放行时，直接在对话回复并停止，**不进入规划或生成 Plan Artifact**。

## 2. 读取契约与按需单票规划（只读）

1. **纯只读收集上下文**（不切分支、不改工单状态，兼容各平台只读规划模式）：读取 `spec.md`、目标工单、`## References` 所指源文档章节，及存在的根目录 `GLOSSARY.md`、`docs/adr/`。
2. **按需单票规划**：默认直入第 3 步。组合 `/plan`（Plan Mode，如 `/plan /hl-implement 01`）或显式要求先出计划时，基于最新代码库与契约仅就**本票**输出内部实施计划（涵盖切分支与基线检查、实现、AC 验收、`AFK/HITL` 提交及归档检查；豁免 `/hl-spec` 拆票拦截，仅本票明显过粗时顺口提醒）并暂停。收到批注则修订计划并继续等待，**仅在用户明确确认或点击 `Proceed` 后进入第 3 步**。

## 3. 分支基线、零干扰实现与契约验收

1. **切入分支与契约基线**：
   - 确保位于 `feat/<feature-slug>`。新建或切分支前查 `git status`：`.scratch/<feature-slug>/`、`GLOSSARY.md`、`docs/adr/` 以外的**已跟踪文件**有未提交改动时停下待确认（禁强切或擅自 `stash`，无关未跟踪文件不碰）；目标分支未建且当前不在主分支时停下确认基准分支；新建时查 `git branch --no-merged <主分支> --list "feat/*"`，有其他未合并特性分支则在汇报中提醒（不阻塞）。
   - 若 `.scratch/<feature-slug>/spec.md` 未被追踪，精确路径暂存 `.scratch/<feature-slug>/`（不含 `walk/`）及本特性新增/更新的 `GLOSSARY.md`、`docs/adr/`，独立提交契约基线（默认 `docs(<feature-slug>)`）；随后将本票置 `Status: in-progress`。
2. **只守外部契约，内部完全放权**：严守 `spec.md`、工单与 ADR 的外部契约及 AC，遵守 `GLOSSARY.md` 术语，不越界实现他票；内部模块拆分、数据结构、重构节奏与验证手段结合代码库惯例自主决断，参考 Seam 验证外部可观察行为。组合 `/tdd` 或要求 TDD 时，遵循已加载 `/tdd` 规约（未加载则按单外部行为「红 → 绿 → 重构」垂直循环）。
3. 仅外部契约缺失/二义或冲突既有 ADR 时停下确认；拍板结论若变更/补充跨票规则、术语或架构决策，同步回写 `spec.md`（及对应 `GLOSSARY.md` / `docs/adr/`）。
4. 逐项验证 `## Acceptance Criteria` 及 `AGENTS.md` 必选门禁（测试、类型检查、衍生资源同步与构建；前端/UI 票有浏览器工具时可自检渲染与控制台零报错，走查截图可存 `.scratch/<feature-slug>/walk/`），勾选通过项并在 `## Comments` 追加当日记录。不自动调 `/code-review`。

## 4. 按 `Mode` 闭环提交并停止

查 `git status` / `git diff`，**仅按精确路径暂存**本票修改/新增文件（含打回修改、同步回写的契约/领域文档）与目标工单（禁 `git add -A` / `.`，无关未跟踪文件不碰）：

- **`Mode: AFK`**：全部验收通过 → 置 `Status: done` → `git commit` → 查第 5 步 → 汇报并停止（在 Antigravity 中重型 `AFK` 票可由用户组合 `/goal` 驱动直至全部 AC 通过）。
- **`Mode: HITL`**：
  - 自动项通过 → 留 `人工：` 未勾、置 `Status: review` → 以本票正式提交标题 `git commit` 存档 → 汇报存档哈希与待核对项并停止。
  - 用户确认通过 → 补勾 `人工：`、追加确认记录、置 `Status: done` → 按上述规则一并暂存 → `HEAD` 为本票未推送存档点且未禁 `--amend` 则 `git commit --amend --no-edit`，否则常规提交 → 查第 5 步 → 汇报并停止。

## 5. 特性收官归档（全票 `done` 时触发）

重新扫描同特性下的 `issues/*.md`，仅当全部为 `done` 时执行：
1. `spec.md` 置 `Status: done`，`.scratch/<feature-slug>/` 移入 `.scratch/_archive/<feature-slug>/`（忽略的 `walk/` 不进暂存区）并独立提交归档。
2. 汇报 `<feature-slug>` 收官，提示「⚠️ 全部改动仍在 `feat/<feature-slug>`，尚未合并进 `<主分支>`」（非特性分支模式略过合并内容，仅推荐收官总审）。
3. **以选择题询问下一步**（支持提问/选择框工具时用选择框，否则末尾列编号选项并停止等待；未经明确选合并严禁 `merge`；合并命令：`git switch <主分支>; git merge --no-ff feat/<feature-slug>`）：
   - **（推荐）先做收官总审**：给出可复制的 `/code-review <基点> .scratch/_archive/<feature-slug>/spec.md`（基点：特性分支模式为 `<主分支>`，否则为契约基线父提交）、合并指令「把 `feat/<feature-slug>` 合并进 `<主分支>`」及上述合并命令后停止（不自调 `/code-review`）；提示建议新会话审查，发现问题在特性分支直接修复提交（无须重开工单），审完在任意会话发该合并指令或跑合并命令。
   - **直接合并进主分支**：`AGENTS.md` 规定走 PR 时只推送特性分支并提示发 PR；否则跑上述合并命令，遇冲突立即停下待确认（禁擅自解冲突、推送或删分支）。
   - **稍后处理**：保留特性分支，再附上述合并命令后停止。
