# hl-skill

轻量级跨模型编码工作流：**只锁外部需求契约，内部实现完全放权给强模型；零常驻上下文税，按大 / 中 / 小需求三轨分流。**

- **本仓内置技能（3 个）**：`/hl-init`、`/hl-spec`、`/hl-implement`（均设 `disable-model-invocation: true`，零常驻上下文税）
- **平台原生指令**：Antigravity `/plan`、`/goal`、`/boost`（或 Claude Code `Plan Mode`）
- **正交可选技能**（按需独立安装与显式调用）：`/grill-me`（需求深挖）、`/tdd`（红绿重构）、`/code-review`（双轴审查）

---

## 1. 大 / 中 / 小需求怎么选？（三轨分流）

| 需求体量 | 判定特征 | 推荐路径 | 落盘产物 |
| :--- | :--- | :--- | :--- |
| **小需求** | 小修小补、单点明确 Bug | 直接对话修改并验证（轻轨，免规划） | 零 `.scratch` 文档 |
| **中需求**<br>（或大小不明） | 单会话可闭环；不确定体量时也优先走此轨 | 按需 `/grill-me` → 原生 `/plan`（探库后自动评估容量：常规直接 `Proceed` 或 `/goal`；超载则 3–5 行早拦截提示转大需求） | 常规零 `.scratch` 文档 |
| **大需求** | 明确 3+ 独立阶段，或跨天/多会话推进（单会话装不下） | `/grill-me` → `/hl-spec`（Artifact 侧栏批注 → `Proceed` 一次性落盘）→ `/hl-implement <票号>` 逐票推进 | `.scratch/<feat>/spec.md`<br>+ `issues/NN-slug.md` |

---

## 2. 工作流全景

```text
收到新需求
 ├─ 小需求：直接修改并验证（零文档）
 │
 ├─ 中需求：按需 /grill-me → /plan 容量评估
 │   ├─ 单会话可闭环 → Proceed / /goal 完成
 │   └─ 3+ 阶段/跨天/多会话 → 早拦截提示转 /hl-spec
 │
 └─ 大需求：按需 /grill-me → 进入下方拆票闭环
     │
     ▼
/hl-spec（Artifact 行内批注 → Proceed 落盘契约与工单）
     │
     ▼
/hl-implement <票号>（跨平台，首票自动落契约基线）
 ├─ Mode: AFK  → AC 全绿 → done + commit → 停
 └─ Mode: HITL → 自动项绿 → review + 存档 commit → 停
      ├─ 打回修改 → 工作区直改（保留净 git diff）
      └─ 确认通过 → done + amend 合流 → 停
     │
     ▼
全票 done → 自动归档至 .scratch/_archive/ → 选择框询问下一步
 ├─ （推荐）收官总审：给出 /code-review 命令 + 合并指令，新开会话运行审查
 │   ├─ 有问题 → 在 feat/<feat> 上直接对话修复并提交 → 可再审
 │   └─ 通过 → 任意会话说「把 feat/<feat> 合并进 main」
 ├─ 直接合并 → 合并进主分支（走 PR 的仓库则推送并提示发 PR）
 └─ 稍后处理 → 保留分支
```

> **不会擅自合并，但不会让你漏掉**：最后一票收官时，`/hl-implement` 会明确告知「改动仍在 `feat/<feat>`，尚未合并」，并用选择框让你选下一步（没有选择框的平台改为编号选项）；只有你选了合并才会合并。选审查时会同时给出带完整分支名的合并指令，审完在任意会话（包括审查会话）发送即可，不用新开工单。选了「稍后处理」也没关系，下次 `/hl-implement` 新建特性分支时会检查并再次提醒仍未合并的 `feat/*` 分支。

- **工单状态**：`todo` | `in-progress` | `review` | `blocked` | `done`
- **执行模式**：`AFK`（纯自动验收提交） | `HITL`（提测存档等人工确认）

---

## 3. 日常指令速查

### 3.1 项目接入与大需求拆票

| 场景 | 指令 / 做法 |
| :--- | :--- |
| 新项目首次接入工作流 | `/hl-init`（无损写入约 10 行 `AGENTS.md` 协议与 `.gitignore`） |
| 跨天/多会话大需求从零深挖并拆票 | `/grill-me` 拍板边界 → `/hl-spec`（侧栏批注后点 `Proceed` 落盘） |
| 已有现成方案文档直接拆票 | `/hl-spec docs/方案.md`（或 `@[方案.md]`） |
| `/plan` 早拦截后转正式拆票 | 直接在同一会话输入 `/hl-spec`（自动复用探库结论并剥离代码细节） |
| 拆票完成后、开始执行前（可选） | 可自行切换更强的模型（如 Carbon Astra 等），评审并修改拆票方案，确认无误后再开始执行 |

### 3.2 单票执行与进阶组合

> `/hl-spec` 落盘后的工单总表会逐票给出 `推荐执行` 指令与简短理由，可直接复制运行；也可按需自由替换组合：

| 场景 | 指令 / 做法 |
| :--- | :--- |
| 查看当前进度 / 忘了做到哪张票 | `/hl-implement`（只读展示进度并推荐下一票，确认后再跑） |
| 跑单张常规工单（零干扰） | `/hl-implement 01` |
| 复杂单票先审内部施工图再改 | `/plan /hl-implement 02`（Claude Code 可开 Plan Mode 跑 `/hl-implement 02`） |
| 重型 `AFK` 票无人值守跑通 | `/goal /hl-implement 02`（**仅限 `AFK` 票**；也可附「直至本票 AC 自动验证全绿并完成 AFK 提交」） |
| 核心逻辑票要求严格走 TDD | `/tdd /hl-implement 02`（或附言要求按红绿重构循环执行） |
| 高难核心/高风险票深度攻坚 | `/boost /hl-implement 02`（深度思考 + 多视角严格验证；克制使用，仅给最难核心票） |
| 在未装技能的裸 Agent 续作 | 直接说：「读 `AGENTS.md`，按协议执行 `.scratch/<feat>/issues/01-xxx.md`」 |

### 3.3 `HITL` 验收、审查与跨端续作

| 场景 | 指令 / 做法 |
| :--- | :--- |
| `HITL` 票走查发现问题打回 | `/hl-implement 02 打回：<具体问题>`（工作区直改复验，不新建提交以保留净 `diff`） |
| `HITL` 票人工走查确认通过 | `/hl-implement 02 确认通过`（补勾人工项、置 `done` 并与本地存档点 `--amend` 合流） |
| 整个 spec 收官总审（推荐） | 在 `feat/<feat>` 分支上运行 `/code-review main @[.scratch/_archive/<feat>/spec.md]` |
| 核心 / 重型单票复核（可选） | `/code-review <本票提交>~1 @[.scratch/<feat>/issues/02-xxx.md]` |
| 更严格的代码评审（可选） | 可切换更强的模型（如 Carbon Astra 等），再用 `/code-review` 技能评审代码 |

**`/code-review` 参数说明**：
- **第一个参数是比较基点**（分支、提交或标签）。审查范围是基点与 `HEAD` 分叉之后的全部提交加上未跟踪文件；后面可以附 spec 或工单路径作为「需求对照」（Antigravity 里直接 `@` 选文件即可）。不附路径时会按分支名到 `.scratch/` 自动查找，找不到会问你。
- **整个 spec 怎么圈范围**：整个特性都在 `feat/<feat>` 上推进，所以在该分支上以 `main`（或你的主分支）为基点，就正好覆盖本特性的全部工单。全票 `done` 后 spec 已归档到 `.scratch/_archive/<feat>/`，建议显式 `@` 指定。如果已经合并进主分支，改用契约基线提交 `docs(<feat>)` 的父提交 `<基线哈希>~1` 作基点。
- **单票基点用 `<本票提交>~1`，不要用 `HEAD~1`**：最后一票提交后会紧跟一笔归档提交，`HEAD~1` 只能审到归档。
- **要不要审**：每票 `/hl-implement` 已经逐条验证过 AC，单票审查不是必需的，只给核心或重型票按需使用。整个 spec 的收官总审建议在合并前固定跑一次（单票都没审过时更要跑），一次就覆盖全部改动，还能抓到单票视角看不到的问题：跨票 `R#` 规则是否一致、跨票重复代码或散弹式修改、超出 spec 的范围蔓延。
- **审出问题怎么办**：工单已全部归档，不用重开票；小问题直接在 `feat/<feat>` 上对话修复并提交，必要时再审一次。问题大到需要重新设计时，按新需求重新走三轨分流。

---

## 4. 三个技能与安装

| 技能 | 核心职责 |
| :--- | :--- |
| `/hl-init` | 幂等写入极简 `AGENTS.md`（三轨分流 + 容量早拦截 + 一票一跑）与 `.gitignore`（`.scratch/**/walk/`） |
| `/hl-spec` | 以「4 节轻全局 `spec` + 单行拓扑总表 + 分块单票明细」生成可执行 Artifact 供批注，点 `Proceed` 后一次性落盘并输出含逐票推荐指令的工单总表 |
| `/hl-implement` | 只读核查与可选单票规划 → 切入 `feat/<feat>`（首票自动落契约基线）→ 零干扰实现验收 → `AFK/HITL` 提交与归档 |

将 `hl-init`、`hl-spec`、`hl-implement` 手动拷贝到所用 Agent 的全局技能目录即可（迭代更新后重新拷贝覆盖）。以 Antigravity（`~/.gemini/config/skills/`）为例：

```powershell
Copy-Item -Recurse -Force hl-init, hl-spec, hl-implement "$HOME\.gemini\config\skills\"
```

---

## 5. 目标项目落盘结构与设计文档

业务项目内不放技能源码，所有契约与领域文档均按需懒创建：

```text
<target-project-root>/
├── AGENTS.md                 # /hl-init 生成：约 10 行纯工作流协议（零技术栈绑定）
├── GLOSSARY.md               # 懒创建：纯领域术语表（无实现细节）
├── docs/adr/                 # 懒创建：满足三条件的重大架构决策记录
└── .scratch/                 # 懒创建：仅大需求使用
    ├── <active-feature>/     # 进行中特性（对应 feat/<active-feature> 分支）
    │   ├── spec.md           # 4 节轻全局需求契约（R1/R2 共享规则 + 1–3 行高层 Seam）
    │   ├── issues/NN-slug.md # 自包含纯需求垂直切片工单（一票一文件）
    │   └── walk/             # 可选：UI 走查截图（已被 .scratch/**/walk/ 忽略）
    └── _archive/<feature>/   # 全票 done 后自动归档至此
```

- 设计原则、方法论取舍与契约标准模板详见 [HL工作流技能方案.md](HL工作流技能方案.md)。