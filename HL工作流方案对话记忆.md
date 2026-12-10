# HL 工作流方案对话记忆

> **沉淀日期**：2026-12-10  
> **配套方案文档**：`docs/HL工作流技能方案.md`（已同步到最新定稿版本）  
> **用途**：记录本轮从零梳理 HL 轻量工作流的全过程、每一项决策的取舍与否决项、以及用户的显式修正，方便在新对话中无缝继续讨论或直接落地实现。

---

## 1. 背景与原始诉求

- **出发点**：当前 MyKanBoard 仓库基于 mattpocock 全套技能流搭建，用户非常认可其核心模式——**所有中间状态落盘为仓库 Markdown，可以随时切换 Agent/模型继续工作**。
- **目标**：在 **Antigravity + Neon 强模型** 环境下，搭建一套**更轻量、零冗余、可跨项目复用**的工作流（命名为 **HL 工作流**）。
- **边界**：本次对话仅围绕工作流设计与技能规划展开，未分析或修改 MyKanBoard 业务代码。

---

## 2. 参考基线：原仓库工作流骨架盘点

对话第一步先梳理了当前 MyKanBoard 仓库的 mattpocock 式工作流结构（作为裁剪基准）：

1. **根目录入口**：`AGENTS.md`（总路由）+ `GLOSSARY.md`（领域术语表）+ `checks.py`（检查入口）。
2. **`docs/` 长期知识与适配层**：
   - `docs/agents/` 下 3 个技能协议适配文件：`issue-tracker.md`、`triage-labels.md`、`domain.md`。
   - `docs/adr/`：架构决策记录。
   - `docs/个人看板方案.md`：项目级北极星方案。
3. **`.scratch/<feature>/` 过程接力区**：`spec.md`、`prototype-brief.md`（配 `prototype/*` 隔离分支）、`issues/NN-slug.md`（一票一文件）、`walk/`（走查截图，已被 `.gitignore` 忽略）。
4. **`.githooks/pre-commit`**：提交前强制跑检查脚本的机械门禁。

---

## 3. 完整决策演进与否决项记录

以下按时间顺序记录 11 轮 `/grill-me` 访谈及后续人工修订的**拍板结果、曾被否决的备选方案及关键原因**（新对话中无需重复推翻已决项，除非用户主动重开）：

### 第一阶段：11 轮 `/grill-me` 核心定案

| 轮次 | 议题 | 最终拍板 | 被否决的选项 / 备注 |
| :--- | :--- | :--- | :--- |
| Q1 | 跨模型切换边界 | **跨工具 + 跨模型通用**（状态与协议全落在仓库纯 Markdown，Antigravity / Claude Code / Codex 均能续作） | 否决「仅 Antigravity 内部专属机制」 |
| Q2 | 载体与复用形态 | **仓库极简协议 + 少量全局入口技能**（仓库纯 Markdown 自解释，Antigravity 仅补高频全局技能） | 否决「纯仓库零技能」「纯 Antigravity 插件包」 |
| Q3 | 需求分档机制 | **双轨分档**：小改动直做并验证（零 `.scratch/` 文档）；中大/跨会话功能进入 `.scratch/` 持久化流 | 否决「三轨分档」「统一单轨」 |
| Q4 | `.scratch/` 接力结构 | **保留 `spec.md` + `issues/NN-slug.md` 一票一文件**（仅简化状态词） | **用户明确否决**了 AI 推荐的 `spec.md + tasks.md` 两文件方案；坚持一票一文件，方便严格单票会话和并行分票 |
| Q5 | 规则与适配层瘦身 | **砍掉 `docs/agents/` 3 个适配文件**，精简工单协议直接内联进 `AGENTS.md` | 否决保留 `docs/agents/` 兼容原版 mattpocock 第三方技能，也否决取消 GLOSSARY/ADR |
| Q6 | 执行校验（初版） | 初版定为「每票必跑统一检查 + 重环节按需叠加」 | 后续人工修订中进一步解耦：去掉 `AGENTS.md` 里的技术栈/检查命令硬绑定，也移除对 `tdd`、`code-review` 的提及 |
| Q7 | 闭环分流规则 | **按验收类型分流**：纯自动可验票验收通过直接 `done`；含 `人工：` 核对项的票停在 `review` 等用户确认 | 否决「全票人工拍板」「全自动连推至总验收」；且后续人工修订改为**严格一票一跑，绝不自动开下一票** |
| Q8 | `.scratch/` Git 与归档 | `spec.md` 与 `issues/*.md` 入库（`.gitignore` 仅忽略 `.scratch/*/walk/`）；特性全票 `done` 后移入 `.scratch/_archive/<feature>/` | 否决「就地平铺不归档」「整个 `.scratch/` 加入 `.gitignore`」 |
| Q9 | 全局技能划分 | **3 个单职责全局轻技能**，存放在 `C:\Users\11090\.gemini\config\skills\` | 否决「4 个技能（加 `wf-ui`）」「合并成 1 个总控技能」 |
| Q10 | 落地节奏 | **先改方案文档审阅，暂不写入全局技能或改动当前仓库代码** | 否决直接落地或同步迁移 MyKanBoard 仓库 |
| Q11 | 单票 Git 提交策略 | **按闭环分流提交**：纯自动票置 `done` 后自动 `git commit`；含 `人工：` 核对项的 `review` 票留在工作区不提交，待用户确认置 `done` 后一次性 `git commit` | 否决「完全不自动提交」「每票先交一次、验收后再补一条 `docs(issue)` 碎提交」 |

### 第二阶段：用户显式精简与修订（重要！）

1. **技能最终命名**：从 `wf-init` / `wf-spec` / `wf-next` 改为 **`hl-init` / `hl-spec` / `hl-implement`**。
2. **`hl-implement` 严格单票执行**：
   - 一票一票跑，**由用户显式指定跑哪张票**（如 `/hl-implement 01` 或 `/hl-implement 01-xxx.md`），**不要自动开下一票**。
   - 若活跃特性下匹配到多个同号票（例如多个 `01`）或未传参，列出候选清单让用户选择，绝不擅自猜测。
3. **`GLOSSARY.md` 移入 `docs/`**：不放仓库根目录，统一收口在 `docs/GLOSSARY.md`（与 `docs/adr/` 并列）。
4. **彻底去掉 `pre-commit`**：不要 `.githooks/pre-commit`，不引入钩子配置。
5. **`AGENTS.md` 极致轻量纯工作流化**：
   - 仅写中文工作流协议（约 24 行），**不包含任何技术栈约束、运行环境限制、对话语言或检查命令配置**。
   - 新项目直接创建；已有 `AGENTS.md` 的项目无损追加为独立章节。
6. **与 `tdd`、`code-review` 彻底解耦**：`tdd` 和 `code-review` 是独立技能，与 HL 工作流无关，方案与技能文档中均不提及。
7. **`/hl-init` 一次性搭齐目录框架**：
   - 创建/无损合并 `AGENTS.md`；
   - 更新 `.gitignore` 确保包含 `.scratch/*/walk/`；
   - 创建 `docs/GLOSSARY.md`（只写标题与一句定位介绍，不预设业务词条，已有不覆盖）；
   - 直接创建 `docs/adr/` 和 `.scratch/` 目录（已有跳过），词条与 ADR 内容后续按需补充。
8. **极简斜杠触发**：
   - `/grill-me` 聊完后**直接输入 `/hl-spec` 即可**，自动承接当前会话上下文与定案结论，无需附带“落盘拆票”等额外提示词。
   - 同理：初始化直接 `/hl-init`，单票执行直接 `/hl-implement 01`。

---

## 4. 当前产物与待办状态

- **已产出并同步至最新**：
  - `docs/HL工作流技能方案.md`：完整的 HL 工作流设计蓝图（含 11 项定案、裁剪对比表、目录树、Mermaid 流程图、中文 `AGENTS.md` / `spec.md` / `issue` 模板、3 技能规格与速查表）。
  - `docs/HL工作流方案对话记忆.md`：本文档。
- **尚未执行**：
  - 尚未在 `C:\Users\11090\.gemini\config\skills\` 下创建以下 3 个全局技能文件：
    - `hl-init\SKILL.md`
    - `hl-spec\SKILL.md`
    - `hl-implement\SKILL.md`
  - 未修改 MyKanBoard 原有代码及原有工作流文件。

---

## 5. 新对话接手建议（待讨论细节 / 下一步）

如果在新的对话中继续讨论，可直接让模型先读 `docs/HL工作流技能方案.md` 与本文档，再按需切入以下方向：

1. **继续微调方案细节（可选）**：
   - 空目录 `docs/adr/`、`.scratch/` 在 `/hl-init` 时是否需要放 `.gitkeep` 以便 Git 追踪空目录；
   - `review` 状态的票在用户口头确认通过后，是用自然语言闭票提交还是再敲一次 `/hl-implement 03` 闭票提交；
   - `hl-spec` 拆分 `issues/NN-slug.md` 时的粒度原则与命名约定；
   - 3 个 `SKILL.md` 的 frontmatter `description` 怎么写，确保 Antigravity 既支持 `/hl-*` 精准触发又不会在日常闲聊中误触发。
2. **直接开始落地实现**：
   - 先阅读 Antigravity 的 `agy-customizations` 技能规范，按 `docs/HL工作流技能方案.md` 编写并安装 `hl-init`、`hl-spec`、`hl-implement` 三个全局 `SKILL.md` 到 `C:\Users\11090\.gemini\config\skills\`。
