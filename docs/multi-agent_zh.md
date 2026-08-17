> **本文档是 [`multi-agent.md`](multi-agent.md) 的中文翻译。** 如与英文原版有出入，以英文原版为准；翻译可能滞后于原版更新。

# Sage Multi-Agent 全面指南

Sage 可选**跨模型构建周期**的完整参考：
它是什么、如何安装、日常怎么用、如何自定义，
以及出错时如何排查。

如果你只是浏览，[快速上手](#3-快速上手)一节就足以完成安装
并运行你的第一个周期。其余内容适用于你想调整
循环、添加新代理、更换模型，或了解框架
在底层做了什么的时候。

> **状态：** v1.1.6，仅支持 Claude Code。
> **要求：** Sage v1.1.6+、Python 3.11+、以及你绑定的
> 各角色所需的 CLI（默认：Codex CLI + Kimi CLI）。

---

## 目录

1. [为什么需要多代理](#1-为什么需要多代理)
2. [一张图看懂整个周期](#2-一张图看懂整个周期)
3. [快速上手](#3-快速上手)
4. [前置条件](#4-前置条件)
5. [安装](#5-安装)
6. [配置 `agents.toml` 深入剖析](#6-配置-agentstoml-深入剖析)
7. [日常使用 斜杠命令](#7-日常使用-斜杠命令)
8. [`/build-x` 周期逐阶段详解](#8-build-x-周期逐阶段详解)
9. [自定义](#9-自定义)
10. [文件布局：框架所有与用户所有](#10-文件布局框架所有与用户所有)
11. [升级 `sage update` 行为详解](#11-升级-sage-update-行为详解)
12. [卸载](#12-卸载)
13. [审查者输出契约](#13-审查者输出契约)
14. [成本、延迟与容量](#14-成本延迟与容量)
15. [安全模型](#15-安全模型)
16. [故障排查](#16-故障排查)
17. [从独立原型迁移](#17-从独立原型迁移)
18. [常见问题](#18-常见问题)

---

## 1. 为什么需要多代理

Sage 的标准 `/build` 周期完全在一个模型会话内运行。
该模型既负责规划又负责写代码，然后审查自己的 diff。
这很快，但它有一些已知的失败模式：

- **规划者（planner）会合理化缺口。**"对话即规格"是
  LLM 规划者的经典失败模式。spec.md 永远追不上
  讨论过的内容。
- **实现者会漂移。**没有外部视角，小的
  走捷径会累积成规格偏差，直到
  审查时才暴露——而那时 diff 已经很大，审查者也很疲惫。
- **自我审查会系统性地漏掉自我偏差掩盖的问题。**模型
  审查自己的产出时，通过率明显高于
  审查同一工件的独立审查者。

多代理周期通过把*不同的模型*分别绑定到
规划者、审查者和实现者角色上，并强制所有
交接都通过**磁盘上的文件**进行（不共享会话内存），从而解决这三个问题。
宿主模型（Claude Code、Opus）保留规划者角色，并且仍是
你与之交互的唯一接口；外部 CLI 负责审查和
实现。

适用场景：

- 非琐碎的工作（多文件、涉及安全、迁移类），
  这类工作中审查者的分歧能真正改变你的想法。
- 规格严谨程度很重要的场景——对抗式规格审查能发现
  规划者一带而过的歧义。
- 当你想要一个*深思熟虑*、留痕充分的循环时：每一次审查者
  审查都会打上时间戳并保存。

不适用场景：

- 琐碎的工作——一行配置调整、改个拼写错误、批量重命名。
  这类工作的开销（每个周期多次外部 CLI 调用）得不偿失。
- 还在摸索要构建什么的探索性尝试。
  请先用 `/research` 或 `/architect`。

---

## 2. 一张图看懂整个周期

```
┌──────────────────────── Claude Code (host) ────────────────────────┐
│                                                                    │
│   /build-x  ──────►  planner (Opus)                                │
│                          │                                         │
│                          ▼                                         │
│                      brief.md                                      │
│                          │                                         │
│       (optional)   ┌─────┴──────┐                                  │
│                    │            │                                  │
│                /architect    /research    /design                  │
│                    │            │            │                     │
│                    └─────┬──────┘            │                     │
│                          ▼                                         │
│                       spec.md                                      │
│                          │                                         │
│                          ▼                                         │
│       ┌──────────────────┴──────────────────┐                      │
│       │  Phase 3 — external spec review     │  ◄── Codex CLI       │
│       │  (loop up to 3, BLOCKER/MAJOR)      │      (read-only)     │
│       └──────────────────┬──────────────────┘                      │
│                          ▼                                         │
│                       plan.md                                      │
│                          │                                         │
│                          ▼                                         │
│       ┌──────────────────┴──────────────────┐                      │
│       │  Phase 5 — external plan review     │  ◄── Codex CLI       │
│       │  (loop up to 2, SCOPE_DRIFT)        │      (read-only)     │
│       └──────────────────┬──────────────────┘                      │
│                          ▼                                         │
│       ┌──────────────────┴──────────────────┐                      │
│       │  Phase 6 — external implement       │  ◄── Kimi CLI        │
│       │  (writes diff + implementer-notes)  │      (--yolo)        │
│       └──────────────────┬──────────────────┘                      │
│                          ▼                                         │
│       ┌──────────────────┴──────────────────┐                      │
│       │  Phase 7 — external code review     │  ◄── Codex CLI       │
│       │  (loops until APPROVE or escalate)  │      (read-only)     │
│       └──────────────────┬──────────────────┘                      │
│                          ▼                                         │
│                      /reflect                                      │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

所有交接都是 `.sage/work/<slug>/` 下的文件。任何代理都不会读取
其他代理的会话内存。由宿主负责编排；你全程留在
Claude Code 中。

---

## 3. 快速上手

```bash
# 1. Make sure you're in a Sage-initialized project on the claude-code platform.
cd my-project
sage init                           # if not already initialized

# 2. Install the multi-agent capability.
sage setup multi-agent              # adds 5 slash commands, ~16 files

# 3. (One-time) install the external CLIs you bound. Defaults:
#    - codex (OpenAI): https://github.com/openai/codex
#    - kimi  (Moonshot): https://github.com/MoonshotAI/Kimi-CLI
#    Both need their respective API keys in your environment.

# 4. Open the project in Claude Code, then run the augmented cycle:
#    /build-x  add a retry-with-exponential-backoff helper

# 5. (When you're done) uninstall, leaving no trace except your work tree:
sage setup multi-agent --remove
```

整个循环就是这样。如果你想更换模型、调整提示词，
或了解某些行为背后的原因，请继续阅读。

---

## 4. 前置条件

### 硬性要求（缺失将阻止安装）

| 要求                            | 原因                                                       |
|--------------------------------|-------------------------------------------------------------|
| Sage v1.1.6+                   | `sage setup multi-agent` 子命令自 1.1.6 起存在。           |
| `PATH` 上有 Python 3.11+       | 调度器使用了 `tomllib`（3.11 起进入标准库）。              |
| 已初始化 `.sage/`              | 若不存在，请先运行 `sage init`。                           |
| `platforms:` 中有 `claude-code` | 斜杠命令和子代理都是按 Claude Code 的形态设计的。          |

### 软性要求（安装时警告；可推迟满足）

| 要求         | 默认绑定的角色                 | 获取方式                                     |
|---------------|--------------------------------|----------------------------------------------|
| `codex` CLI | `spec_reviewer`、`code_reviewer` | OpenAI Codex CLI（gpt-5.5）             |
| `kimi`  CLI | `implementer`                | Moonshot Kimi CLI                            |

你不*一定*要用这些默认值。安装后编辑 `.sage/agents.toml`，
即可把任意角色绑定到你已可用的任意 CLI——详见
[第 6 节](#6-配置-agentstoml-深入剖析)。

### 平台范围

**v1 仅支持 Claude Code。**斜杠命令、子代理隔离
模式以及 `Bash(...)` 权限模式都依赖 Claude Code
原语。Antigravity、Codex 作宿主、Opencode 和 Gemini CLI
明确不在 v1 的目标范围内。

如果你在同一项目中为多个平台安装了 Sage
（例如 `claude-code` + `antigravity`），多代理只会接入
`.claude/`，其他平台仍只使用 `/build`。

---

## 5. 安装

### 步骤 1：安装

```bash
cd my-project
sage setup multi-agent
```

你会先看到预检检查，然后是一个确认提示，其中列出将要
安装的内容：

```
  Sage — Setup Multi-Agent

  Pre-flight checks
  ✓ .sage/ exists
  ✓ Python 3.12 (≥3.11)
  ✓ claude-code platform configured
  ✓ codex CLI on PATH
  ⚠ kimi CLI not on PATH (install before first /build-x)

  This will install (sage v1.1.6):

  ↻ .sage/agents.toml            (yours — edit freely)
  ↻ .sage/prompts/_shared.md     (yours — edit freely)
  ↻ .sage/prompts/planner.md     (yours — edit freely)
  ↻ .sage/prompts/spec_reviewer.md  (yours — edit freely)
  ↻ .sage/prompts/implementer.md (yours — edit freely)
  ↻ .sage/prompts/code_reviewer.md  (yours — edit freely)
  ↻ .sage/scripts/run-role.sh    (framework — refreshed by sage update)
  ↻ .sage/scripts/validate-review.sh  (framework)
  ↻ .sage/docs/multi-agent.md    (framework)
  ↻ .claude/commands/build-x.md  (framework)
  ↻ .claude/commands/review-spec.md  (framework)
  ↻ .claude/commands/review-plan.md  (framework)
  ↻ .claude/commands/implement.md    (framework)
  ↻ .claude/commands/review-code.md  (framework)
  ↻ .claude/agents/codex-reviewer.md (framework)
  ↻ .claude/agents/kimi-implementer.md  (framework)
  ↻ .claude/settings.json        (merged, not overwritten)
  ↻ .sage/config.yaml            (multi_agent block added)
  ↻ CLAUDE.md                    (multi-agent section appended)

  [A] Proceed  |  [C] Cancel:
```

输入 `A`（或直接回车——`A` 是默认值）。无人值守运行：

```bash
sage setup multi-agent --yes
```

### 步骤 2：验证

```bash
sage setup multi-agent --status
# → multi-agent: enabled=true version=1.1.6
```

### 步骤 3：安装外部 CLI（如尚未完成）

如果预检警告缺少某个 CLI，现在就安装。默认配置：

```bash
# Codex CLI (OpenAI gpt-5.5)
npm install -g @openai/codex          # or whatever the install path is
export OPENAI_API_KEY=...

# Kimi CLI (Moonshot)
# Follow the upstream install instructions.
export MOONSHOT_API_KEY=...
```

然后验证：

```bash
codex --version
kimi  --version
```

如果你绑定了不同的代理，就安装对应的 CLI。预检
纯粹是健全性检查，它不会校验 CLI 版本。

### 步骤 4：试用

在项目中打开 Claude Code，然后运行：

```
/build-x  add a /healthz endpoint that returns 200 OK
```

观察增强周期运行。如有任何报错，请跳到
[第 16 节](#16-故障排查)。

---

## 6. 配置 `agents.toml` 深入剖析

所有工具绑定都位于 `.sage/agents.toml`。这是你
想更换模型、更改模式或添加新代理时
要编辑的唯一文件。调度器每次调用时都会读取它；
更换绑定无需编辑任何脚本。

### 两大部分：`[roles.*]` 与 `[agents.*]`

```toml
# WHO does WHAT
[roles.planner]
agent = "claude"
model = "claude-opus-4-7"
mode  = "interactive"

[roles.spec_reviewer]
agent = "codex"
model = "gpt-5.5"
mode  = "read-only"

# HOW each agent is invoked
[agents.codex]
kind            = "cli"
command         = "codex"
exec_subcommand = "exec"
prompt_style    = "argv"
flags           = ["--skip-git-repo-check"]
model_flag      = "--model"
output_flag     = "--output-last-message"

[agents.codex.modes]
read-only = ["--sandbox", "read-only"]
workspace = ["--sandbox", "workspace-write"]
yolo      = ["--full-auto"]
```

这种划分是有意为之：角色代表*你的项目需要完成什么*；
代理代表*某个 CLI 具体如何被调用*。你通常
只需编辑角色绑定（一行）；很少需要编辑代理调用块
（每个 CLI 数行）。

### 角色字段

每个 `[roles.<name>]` 块都有三个字段：

| 字段     | 是否必填 | 含义                                                                  |
|---------|----------|--------------------------------------------------------------------------------|
| `agent` | 是       | `[agents.<name>]` 下的键——此角色要调用哪个 CLI。               |
| `model` | 是       | 通过该代理的 `model_flag` 传给 CLI 的模型标识符。               |
| `mode`  | 是       | `[agents.<agent>.modes]` 下的键——调用时追加的额外 CLI 标志。   |

随附的四个角色：

| 角色              | 数量             | 职责                                                          |
|-----------------|------------------|-------------------------------------------------------------|
| `planner`       | 仅宿主           | 撰写 brief/spec/plan；编排整个周期。                         |
| `spec_reviewer` | 外部（CLI）      | 对 `spec.md` 和 `plan.md` 做对抗式审查。只读。           |
| `implementer`   | 外部（CLI）      | 编写代码 + 测试 + `implementer-notes.md`。允许编辑。       |
| `code_reviewer` | 外部（CLI）      | 对未提交的 diff 做对抗式审查。只读。                         |

你可以重命名现有角色绑定，也可以新增（例如
规划者对敏感 diff 调用的 `security_reviewer` 角色）——
调度器会动态读取角色名称。

### 代理字段

每个 `[agents.<name>]` 块都有：

| 字段               | 是否必填           | 含义                                                                              |
|-------------------|--------------------|------------------------------------------------------------------------------------|
| `kind`            | 是                 | `"host"`（Claude Code 本身）或 `"cli"`（任意外部二进制）。                |
| `command`         | 仅 cli             | `PATH` 上的二进制文件名。                                                        |
| `exec_subcommand` | cli，可选          | 插入到所有参数之前的第一个位置参数（例如 Codex 的 `"exec"`）。                |
| `prompt_style`    | 仅 cli             | `"argv"`（最后一个位置参数）、`"flag"`（`--prompt "..."`）、`"stdin"`（管道）。 |
| `flags`           | cli，可选          | 每次调用都会应用的标志。                                                            |
| `model_flag`      | cli，可选          | 用于传模型名的标志（空字符串 = 跳过）。                                             |
| `output_flag`     | cli，可选          | 将最终消息重定向到文件的标志（为空 = 重定向 stdout）。                              |
| `modes.<name>`    | cli，可选          | 角色选择此模式时追加的额外标志。                                                    |

### 实战示例

#### 把代码审查者换成 Kimi

```toml
[roles.code_reviewer]
agent = "kimi"
model = "kimi-k2.6"
mode  = "read-only"
```

就这么简单。下一次 `/review-code` 调用就会派发到 Kimi。
无需编辑任何脚本。

#### 让 Codex 同时负责规格审查与实现

```toml
[roles.implementer]
agent = "codex"
model = "gpt-5.5"
mode  = "workspace"      # Codex's edit-permitting mode

[roles.spec_reviewer]
agent = "codex"
model = "gpt-5.5"
mode  = "read-only"

[roles.code_reviewer]
agent = "codex"
model = "gpt-5.5"
mode  = "read-only"
```

这样你完全不需要安装 Kimi。周期只用单个 CLI，但
仍是跨进程的（每次调用都有沙箱，只通过文件交接）。

#### 添加一个假设的 Gemini CLI 作为备选审查者

```toml
[agents.gemini]
kind         = "cli"
command      = "gemini"
prompt_style = "stdin"
flags        = ["--no-color"]
model_flag   = "--model"
output_flag  = "-o"

[agents.gemini.modes]
read-only = ["--read-only"]
yolo      = ["--auto-approve"]

# Then point a role at it:
[roles.code_reviewer]
agent = "gemini"
model = "gemini-2.5-pro"
mode  = "read-only"
```

无需修改调度器——脚本完全由这些字段
数据驱动。只要 CLI 接受提示词并把最终消息
写到某个可读的位置，调度器就能驱动它。

### 不可配置的部分（有意设计）

- **规划者不能是外部的。**它必须是 `kind = "host"` 的代理，
  因为它需要调用子代理和派发斜杠命令，
  而这些只有宿主模型具备。预检会发现这一点。
- **角色之间不能共享会话内存。**每次交接都是
  `.sage/work/<slug>/` 下的一个文件。这是审计追踪和沙箱
  保证——你无法绕过它。

---

## 7. 日常使用 斜杠命令

多代理随附五个 Claude Code 斜杠命令。它们与
Sage 内置命令并存（不会遮蔽 `/build`、`/architect`、`/fix`
等）：

### `/build-x <task description>`

运行完整增强周期：brief → spec → 外部规格审查 →
计划 → 外部计划审查 → 外部实现 → 外部代码审查
→ reflect。需要完整循环时使用。

```
/build-x  refactor the auth middleware to use signed cookies instead of session tokens
```

### `/review-spec <slug>`

对指定工作目录的 `spec.md` 运行 `spec_reviewer`
角色。当你编辑过 `spec.md`，想在继续做计划之前
听听第二意见时使用。

```
/review-spec  20260517-auth-refactor
```

未给出 slug 时，默认使用最新的 `.sage/work/` 目录。

### `/review-plan <slug>`

对 `plan.md` 运行 `spec_reviewer` 角色。形态与
`/review-spec` 相同。计划审查者专门检查 SCOPE_DRIFT
（计划做了规格没要求的事）和 CONTRADICTIONS（计划步骤
与规格要求相矛盾）。

### `/implement <slug>`

把实现交给 `implementer` 角色。前置条件：
`spec.md` + `plan.md` 已存在，且工作树干净
（未提交的 diff 会污染代码审查步骤）。

实现者会写出：
- 源代码（未提交——*不*做 `git add` 或 `git commit`）
- `implementer-notes.md`，包含步骤日志、规格覆盖矩阵，以及
  标记为给规划者的问题的规格歧义

### `/review-code <slug>`

对未提交的 diff 运行 `code_reviewer` 角色。在
`/implement` 之后、提交之前使用。审查者检查：

1. 规格一致性（每条需求 → 一行实现）
2. 计划符合度（每个计划步骤 → 一行实现）
3. 正确性（差一错误、异步竞态、资源泄漏等）
4. 边界（输入校验、密钥、鉴权）
5. 测试（是否诚实？是否覆盖失败路径？是否确定性？）
6. 原则（清晰、大声失败、最小范围）

输出是带结论的结构化审查文件。是否提交
由你决定。

---

## 8. `/build-x` 周期逐阶段详解

本节解释 `/build-x` 内部发生的事，让你能预判
行为、在正确的步骤介入，并理解磁盘上的
工件。

### 阶段 1：建立工作目录

规划者创建 `.sage/work/YYYYMMDD-<slug>/`，
从你的任务描述中选一个简短且有描述性的 slug，并写入 `brief.md`（
问题界定）。

**工件：** `brief.md`

### 阶段 2：规格（可选复用工作流）

在起草 `spec.md` 之前，规划者先对任务分类：

| 任务形态                                             | 首先调用的工作流       |
|------------------------------------------------------|------------------------|
| 架构类（新模块、横切改动）                          | `/architect`           |
| 知识缺口 / 不熟悉的领域                            | `/research`            |
| UX 类（新流程、新页面、无障碍）                     | `/design`              |
| 机械性工作（配置调整、批量重命名）                  | 无——直接写 spec.md |

如果先运行了 Sage 工作流，`spec.md` 会引用其工件（ADR
位于 `.sage/work/<slug>/` 下，研究文件位于 `.sage/docs/` 下）。

规划者随后按照 `.sage/prompts/planner.md` 中的
章程撰写 `spec.md`。**会停下来**等你批准，然后才
继续：

```
[A] Approve · [R] Revise · [X] Cancel
```

**工件：** `spec.md`（+ 可选的架构 / 研究工件）

### 阶段 3：外部规格审查（按严重级别门控的循环）

宿主调用 `/review-spec <slug>`，派发到已配置的
`spec_reviewer`。审查者读取 `spec.md`（以及同级
工件），按 AMBIGUITIES / MISSING_CASES / UNTESTABLE /
UNSTATED_ASSUMPTIONS / CONTRADICTIONS / SCOPE_DRIFT 检查清单进行审查，
并把带时间戳的审查写入 `.sage/work/<slug>/reviews/`。

该循环是**按严重级别门控**的，而非按结论门控。每次审查后，
宿主统计 `### [BLOCKER]` / `### [MAJOR]` 发现项，然后：
- **0 个 BLOCKER / 0 个 MAJOR**（结论为 `APPROVE` 或 `REVISE`）→ 继续进入
  阶段 4；未关闭的 MINOR 记录为延后处理。循环不会因
  只有 MINOR 的审查而重新运行。
- **`REJECT`**、结论与计数相矛盾的审查，或
  未通过模式校验的审查 → 停止并上报给你。
- **仍有 BLOCKER/MAJOR** → 规划者修补 `spec.md` 后重新运行，
  直到达到风险层级上限（`prototype` 为 2 次，`production` 为 3 次）
  ——届时宿主停下来询问你。用户批准加跑的一轮
  恰好只有一轮；上限重新生效。
- 会观察收敛轨迹：一旦已存在三次审查，
  `BLOCKER + MAJOR` 计数不再下降，说明循环不再收敛
  ——宿主会升级上报，而不是继续耗费轮次。

从第 2 轮迭代起，调度器会把上一次审查注入
提示词：确认先前发现已解决、继续寻找新问题、不得
放宽标准——但同样不要为了维持循环运转
而升级琐碎问题。

每次迭代都会记录到 `.sage/decisions.md`：

```
## 2026-05-17T10:42:18 · spec review iteration 2
- Verdict: REVISE
- BLOCKERs addressed: B1, B2
- Intentional non-changes: B3 (out of scope, see spec §3 non-goals)
```

**工件：** `.sage/work/<slug>/reviews/spec-spec_reviewer-*.md`

### 阶段 4：计划

规划者按照章程撰写 `plan.md`。每个步骤都
引用它所满足的规格章节，并且结束时测试通过。

**工件：** `plan.md`

### 阶段 5：计划审查（循环，最多 2 轮迭代）

运行 `/review-plan <slug>`。结论语义与阶段 3 相同，
但常见发现是 SCOPE_DRIFT 和 PLAN_ADHERENCE 问题。

**工件：** `.sage/work/<slug>/reviews/plan-spec_reviewer-*.md`

### 阶段 6：实现

运行 `/implement <slug>`。前置条件：工作树干净（diff
必须能明确归因于实现者的工作）。
`kimi-implementer` 子代理包装器把 stdout 与主
上下文隔离开，只返回简短摘要：改动文件、计划符合度、
新增测试、标记出的规格歧义。

如果实现者报告有未解决的规格歧义，把它们当作
晚绑定发现来处理：修补 `spec.md`，重新运行 `/review-spec`，
只重新实现受影响的步骤。

**工件：** 未提交的源代码 diff + `implementer-notes.md`

### 阶段 7：代码审查（循环）

对未提交的 diff 运行 `/review-code <slug>`。结论：

- **APPROVE** → 进入阶段 8（是否提交由你决定）
- **FIX_BEFORE_MERGE** → 把发现呈现给你，并给出选项：
  - `[F]` 自己修复小问题（仅限琐碎修正）
  - `[K]` 把修复清单发回 `/implement`
  - `[D]` 查看完整审查后再决定
- **REWORK** → 回到阶段 4（计划），必要时回到阶段 2（规格）

多代理**从不自动提交**。即便是 APPROVE 也只意味着"没有
阻塞性发现"——提交哪些内容由你决定。

连续 3 轮 FIX_BEFORE_MERGE 之后，编排者会向你提示"考虑
重做计划"——到了这个地步，问题很可能
出在实现的上游。

**工件：** `.sage/work/<slug>/reviews/diff-code_reviewer-*.md`

### 阶段 8：反思

运行 Sage 内置的 `/reflect`。它会读取 `.sage/decisions.md`、
审查文件和 `implementer-notes.md`，提取 WHEN/CHECK/BECAUSE
学习成果，写入 `.sage/docs/reflect-*.md`，供下一个周期使用。

**工件：** `.sage/docs/reflect-<slug>.md`

---

## 9. 自定义

### 更换模型 / 代理（最常见）

编辑 `.sage/agents.toml`——见[第 6 节实战示例](#实战示例)。
改动在下一次调用时生效。无需编辑任何脚本。

### 调整角色提示词

提示词位于 `.sage/prompts/` 下，并且属于**你**——`sage update`
永远不会动它们。跑过几个周期后，回顾你的审查：

- BLOCKER 是否真实，还是审查者在喊狼来了？收紧
  `spec_reviewer.md` 或 `code_reviewer.md` 中审查者
  关于"什么算 blocker"的表述。
- 实现者是否在写"表演式测试"（`assert result is not None`）？
  收紧 `implementer.md` 中"测试必须断言行为产生了
  什么，而不是断言它产生了某个东西"的规则。
- 规划者是否跳过了对抗式自检？加强
  `planner.md` 中"自检一无所获才算
  规划完成"这句话。

把提示词当作**活的代码**。它们与项目其余部分一起
进入 git diff；像审查重构一样审查其改动。

### 添加新角色

例如，添加一个只在敏感
diff 上运行的 `security_reviewer` 角色：

1. 编写 `.sage/prompts/security_reviewer.md`（可以先复制
   `code_reviewer.md`，把范围收窄到 BOUNDARIES + 注入 +
   密钥）。
2. 在 `.sage/agents.toml` 中添加 `[roles.security_reviewer]` 块，
   指向你想用的任意 CLI。
3. 可选：在 `.claude/commands/review-security.md` 处新增一个斜杠命令，
   参照 `review-code.md` 的模式——或者让
   规划者在启发式判断识别出敏感 diff 时，
   直接通过调度器调用该角色。

调度器（`run-role.sh`）能处理任意角色名——它从
`agents.toml` 中读取角色名。除非新角色的
输出模式不同于审查者模式（这种情况下需要同步
扩展 `validate-review.sh`），否则无需改脚本。

### 添加新代理（CLI）

见[第 6 节实战示例：添加一个假设的 Gemini CLI](#添加一个假设的-gemini-cli-作为备选审查者)。

通用模式：

1. 在 `.sage/agents.toml` 中添加一个 `[agents.<name>]` 块，
   描述 CLI 如何被调用。
2. 针对它支持的沙箱模式添加 `[agents.<name>.modes]`。
3. 通过 `[roles.<role>].agent = "<name>"` 把某个角色指向它。

调度器的调用逻辑是数据驱动的。无需
修改任何脚本。

### 调整循环预算

`/build-x` 命令文件（`.claude/commands/build-x.md`）声明了
迭代上限：

- 阶段 3（规格审查）：上限由风险层级决定——2 次（`prototype`）
  或 3 次（`production`）；用户批准加跑后重新生效
- 阶段 5（计划审查）：最多 2 轮迭代
- 阶段 7（代码审查）：无固定上限，3 轮后软性升级

这些是对宿主模型的指导方针，而非脚本执行的
硬性限制。要提高或降低它们，编辑相应阶段
章节的表述即可。（记住：`build-x.md` 归框架所有。如果你编辑了
它，`sage update` 在刷新前会先提示。）

### 让框架自我检验

独立原型位于 `/mnt/e/Codes/sage-multi-agent/`。
集成进 Sage 之后，`runtime/multi-agent/` 处的
框架副本是唯一事实来源——而且 Sage 本身也可以
作为一个多代理项目。在 Sage 仓库内运行 `sage setup multi-agent`，
即可自我检验（dogfood）这个循环。

---

## 10. 文件布局：框架所有与用户所有

这种划分由 `sage setup multi-agent`（安装）和
`sage update`（刷新）强制执行。改错栏会有
可预见的后果。

### 用户所有（`sage update` 绝不触碰）

| 部署路径                        | 用途                                            |
|--------------------------------|--------------------------------------------------|
| `.sage/agents.toml`            | 你的工具绑定——你编辑得最多的文件。              |
| `.sage/prompts/_shared.md`     | 前置到每个角色提示词的通用规则。                |
| `.sage/prompts/planner.md`     | 宿主（Claude Code、Opus）的章程。               |
| `.sage/prompts/spec_reviewer.md` | 对抗式规格/计划审查者提示词。                  |
| `.sage/prompts/implementer.md` | 实现者行为契约。                                |
| `.sage/prompts/code_reviewer.md` | 代码审查者提示词。                              |
| `.sage/work/`                  | 你进行中的任务。Sage 已有状态的一部分。         |

这些文件的存在就是为了让你调整循环。一旦安装，
它们就永远属于你。

### 框架所有（由 `sage update` 刷新）

| 部署路径                                  | 用途                                          |
|------------------------------------------|------------------------------------------------|
| `.sage/scripts/run-role.sh`              | 调度器——读取 agents.toml，调用各 CLI。         |
| `.sage/scripts/validate-review.sh`       | 审查者输出模式检查。                            |
| `.sage/docs/multi-agent.md`              | 面向最终用户的协议参考（随安装部署）。          |
| `.claude/commands/build-x.md`            | `/build-x` 斜杠命令。                          |
| `.claude/commands/review-spec.md`        | `/review-spec` 斜杠命令。                      |
| `.claude/commands/review-plan.md`        | `/review-plan` 斜杠命令。                      |
| `.claude/commands/implement.md`          | `/implement` 斜杠命令。                        |
| `.claude/commands/review-code.md`        | `/review-code` 斜杠命令。                      |
| `.claude/agents/codex-reviewer.md`       | 隔离审查者 stdout 的子代理包装器。              |
| `.claude/agents/kimi-implementer.md`     | 隔离实现者 stdout 的子代理包装器。              |

如果你编辑了其中某个文件后运行 `sage update`，在改动前
会提示 `[K]eep | [R]eplace | [D]iff`。见
[第 11 节](#11-升级-sage-update-行为详解)。

### 合并写入（不覆盖）

| 路径                            | 多代理贡献的内容                                      |
|---------------------------------|-------------------------------------------------------|
| `.claude/settings.json`         | 13 条 `Bash(...)` 权限模式。你原有的模式保留。      |
| `.sage/config.yaml`             | 一个 `multi_agent: { enabled, installed_version }` 块。 |
| `CLAUDE.md`                     | 一个 "Multi-Agent build cycle (optional)" 小节，用 HTML 注释标记包裹，便于干净移除。 |

---

## 11. 升级 `sage update` 行为详解

在安装了多代理的项目中运行 `sage update` 时，
每个多代理文件的具体处理如下：

```
For each framework-owned deployed file:
  1. Hash the deployed copy (SHA-256).
  2. Compare against the manifest's expected hash for the installed_version.

  3a. Hashes match the new template? → "up to date", no action.
  3b. Deployed hash matches the prior-version's manifest hash? → safe
      to overwrite (you haven't edited it locally). Refresh from
      template. Log "refreshed".
  3c. Deployed hash differs from both template AND prior-version's
      hash? → DRIFT (you've edited it locally). Prompt:
        [K]eep yours  |  [R]eplace with template  |  [D]iff first
      On [R], save a timestamped backup at <file>.replaced-<STAMP>
      before overwriting.

For each user-owned file (agents.toml, prompts/*):
  Never touched. Print "preserved".
```

所有文件处理完毕后，
`.sage/config.yaml` 中的 `installed_version` 会更新为框架版本。

### 非交互式更新（CI / 脚本）

默认情况下 `sage update` 是交互式的——遇到漂移时会提示。
非交互式用法：

```bash
# Preserves locally-modified framework files (safe default — drift kept).
sage update           # equivalent to --yes for the multi-agent step

# Force-replace locally-modified framework files (backup saved).
SAGE_UPDATE_FORCE_MULTI_AGENT_REPLACE=1 sage update
```

强制替换路径会在被替换文件旁保存
`<file>.replaced-<STAMP>` 备份，所以什么都不会丢——你只需要
从备份中找回你的改动并手动重新应用。

### 查看版本

```bash
sage setup multi-agent --status
# → multi-agent: enabled=true version=1.1.6
```

版本号跟随 Sage 框架版本（取自
`.claude-plugin/plugin.json`），记录安装或上次刷新的时间点。

---

## 12. 卸载

```bash
sage setup multi-agent --remove
```

行为：

1. **用户所有文件**（`agents.toml`、`prompts/*.md`）会被*移动*到
   `.sage/.removed-multi-agent-<STAMP>/`，而不是删除。你的
   提示词调优成果不会丢失。
2. **框架所有文件**（脚本、命令文件、子代理）会被
   直接删除。
3. **空目录**（`.sage/prompts/`、`.sage/scripts/`、
   以及移除后为空的 `.sage/docs/`）会被清理。
4. **`.claude/settings.json`** 中 13 条多代理 `Bash(...)`
   模式会被移除。你的自定义模式保留。
5. **`.sage/config.yaml`** 中的 `multi_agent:` 块会被移除。
6. **`CLAUDE.md`** 中的多代理小节会被移除（HTML 注释
   标记使移除很干净）。
7. **`.sage/work/`** **绝不被**触碰。你进行中的任务
   是安全的。

无人值守：

```bash
sage setup multi-agent --remove --yes
```

幂等性：在没有安装多代理的项目上运行 `--remove`，
会打印 "nothing to remove" 并以 0 退出。

### 卸载后重新安装

如果你改变主意，想以后再重新安装：

```bash
sage setup multi-agent
```

全新安装会向 `.sage/prompts/` 写入新的默认值。要
找回你调优过的提示词，从备份目录复制回来：

```bash
ls .sage/.removed-multi-agent-*/
cp .sage/.removed-multi-agent-<STAMP>/.sage/prompts/*.md .sage/prompts/
```

---

## 13. 审查者输出契约

每个审查者输出（`.sage/work/<slug>/reviews/*.md`）都必须满足：

1. **最后一个非空行是结论。**以下之一：
   - `APPROVE`、`REVISE`、`REJECT`（用于规格/计划审查）
   - `APPROVE`、`FIX_BEFORE_MERGE`、`REWORK`（用于代码审查）
2. 存在 `## Findings` H2 小节。
3. 每个发现的子标题匹配 `^### \[(BLOCKER|MAJOR|MINOR)\] `。
4. 每个发现都有 `- **Where:**` 行和 `- **Quote:**` 行。

这由 `.sage/scripts/validate-review.sh` 强制执行，
调度器在每次审查者调用后自动运行它。
校验失败会向 stderr 打印警告，但**不会**改变
调度器的退出码——把格式错误的输出呈现给你是编排者的
职责，而不是乐观地解析
结论。

### 为什么模式如此严格

多代理是一个有着机器可读交接的循环。如果审查者
写的是 "looks good to me" 而不是 `APPROVE`，调度器就无法
判断该继续、重试还是停止。模式就是
让循环在每一环都无需人工介入的契约。

如果你在调整审查者提示词，而校验器开始
在以前不报错的地方报错，那很可能是你的提示词改动
放宽了输出格式。要修的是提示词，而不是校验器。

### 结论语义

| 结论              | 含义                                                        | 用于            |
|-------------------|--------------------------------------------------------------|-----------------|
| `APPROVE`         | 无阻塞性发现，可安全继续。                                  | spec/plan/code  |
| `REVISE`          | 存在发现项；修复后重新审查。                                | spec/plan       |
| `REJECT`          | 工件有根本性错误；退回上一层。                              | spec/plan       |
| `FIX_BEFORE_MERGE` | diff 有问题；修复后重新审查，但计划本身没问题。           | code            |
| `REWORK`          | diff 问题可追溯到计划或规格；重新做计划 / 重写规格。        | code            |

审查者只能输出对应列中的结论。如果
规格审查者输出了 `FIX_BEFORE_MERGE`，校验器会发现。

---

## 14. 成本、延迟与容量

一次 `/build-x` 调用会触发**4 到 9 次外部 CLI
调用**：

| 阶段            | 最少 | 最多 |
|-----------------|-----|-----|
| 规格审查        | 1    | 3    |
| 计划审查        | 1    | 2    |
| 实现            | 1    | 1    |
| 代码审查        | 1    | 3+   |
| **总计**        | **4** | **~9** |

单次调用的 token 用量主要由以下构成：

- 提示词（约 2–5k token——角色提示词 + 共享规则 + 占位符）
- 被审查的工件（spec.md 通常 3–8k；plan.md
  类似；代码审查中的 diff 是变量——从
  500 到 20k+ token 不等）
- 审查者迭代到第 2 轮及以后，还会注入上一次审查
  （额外 1–5k token）
- 输出就是审查文件本身（约 1–3k token）

**一个中等规模功能的典型完整周期：所有外部调用合计
30k–100k token**，分摊在你绑定的各个模型上。

延迟主要由外部 CLI 决定（每次调用耗时取决于
底层模型，每次 CLI 调用通常 10s–60s）。
调度器本身每次调用的开销小于 200ms。单个周期内**没有
并行执行**——阶段串行运行，
文件交接也是同步的。这是有意为之（确定性
排序、干净的审计追踪）。

如果你觉得这个周期对快速迭代的工作太慢，这说明
这类任务该用 `/build`（单会话），把 `/build-x`
留给审查者分歧真正能改变结果的工作。

无 SLA——多代理如实呈现所绑定 CLI 呈现的一切。

---

## 15. 安全模型

### API 密钥与凭据

你通过**带外**方式为所绑定的 CLI 提供 API 密钥（通常是
环境变量：`OPENAI_API_KEY`、`MOONSHOT_API_KEY` 等）。
Sage 不处理、存储或显示这些密钥。调度器
以子进程方式调用 CLI，并继承你的环境——
由 CLI 自己完成认证。

如果你给自定义 CLI 绑定添加了密钥处理，那是你的
责任。Sage 不保管密钥。

### 沙箱执行

每个角色的 `mode` 字段选择一个沙箱配置：

- `spec_reviewer` 和 `code_reviewer` 使用 **`read-only`**。具体来说：
  - Codex：`--sandbox read-only`
  - Kimi：`--plan`（计划模式，不做编辑）
  - 任意自定义 CLI：你在其 `modes.read-only` 块里写的任何内容

审查者确实无法修改工作区或提交。Codex
沙箱在操作系统层面强制执行（文件系统只读）；Kimi 的
`--plan` 模式在 CLI 层面强制执行。

- `implementer` 使用 **`yolo` / `workspace`**。允许编辑，但
  提示词和 `kimi-implementer` 子代理包装器都禁止
  `git commit` 和 `git add`。合规性在代码审查时
  通过"diff 必须未提交"这一前置条件来验证——如果
  实现者提交了，代码审查者会看到干净的工作树，
  并给出一个 BLOCKER。

### Settings.json 权限模式

`sage setup multi-agent` 会向 `.claude/settings.json`
添加 13 条 `Bash(...)` 模式：

```
Bash(.sage/scripts/run-role.sh:*)
Bash(.sage/scripts/validate-review.sh:*)
Bash(codex exec:*)
Bash(codex review:*)
Bash(kimi --print:*)
Bash(git diff:*)
Bash(git status:*)
Bash(git diff --stat)
Bash(git diff --stat:*)
Bash(ls -1t .sage/work/*)
Bash(ls -1t .sage/work/)
Bash(cat .sage/work/*)
Bash(mkdir -p .sage/work/*)
```

这些只放行循环所需的特定子进程调用。
不多不少。如果你绑定了新的 CLI（例如 `gemini`），你需要
手动添加对应的 `Bash(gemini ...)` 模式——否则
调度器会拒绝运行该 CLI。

### 代理间不共享记忆

按设计，任何代理都不会读取其他代理的会话内存。所有
上下文都经由 `.sage/work/<slug>/` 下的文件流动。这意味着：

- 被攻破的审查者可以写误导性的审查文件，但该文件
  就在磁盘上，你可以直接阅读。
- 被攻破的实现者可以写恶意代码，但 diff
  就在 `git diff` 里，代码审查者会针对它进行审查。
- 代理之间不存在隐蔽信道。

这与人类代码审查的安全模型相同——
工件即契约。

---

## 16. 故障排查

### 安装："Multi-agent requires Python 3.11+ (for tomllib)"

Sage Multi-Agent 使用标准库（3.11+）中的 `tomllib`。更早的 Python
没有它。

```bash
python3 --version
# If <3.11, install a newer Python:
#   macOS:   brew install python@3.12
#   Ubuntu:  sudo apt install python3.12
#   Windows: download from python.org
```

### 安装："❌ .sage/ missing — run `sage init` first"

你所在的目录不是 Sage 项目。要么初始化它：

```bash
sage init
```

……或者切换到已有 `.sage/` 的目录。

### 安装："❌ claude-code platform not configured"

该项目是为其他平台初始化的。多代理在 v1 中
仅支持 Claude Code。要把 Claude Code 添加为附加平台：

```bash
sage init --platform claude-code,<existing-platform>
```

### 预检："⚠ codex CLI not on PATH"

安装（或完成安装）你绑定到该角色的 CLI。或者把该角色
重新绑定到你已有的 CLI——编辑 `.sage/agents.toml`：

```toml
[roles.spec_reviewer]
agent = "kimi"      # was "codex"
model = "kimi-k2.6"
mode  = "read-only"
```

### `/build-x` 退出并提示 "Unknown role: X"

`agents.toml` 引用了没有对应 `[roles.<name>]`
块的角色名，或者反过来。打开 `.sage/agents.toml` 并确认：

- 每个 `[roles.<X>]` 都有对应的 `agent = "<Y>"`，且
  `[agents.<Y>]` 存在。
- 反之不要求——你可以有未被使用的代理块（例如
  `gemini` 示例块），而不绑定任何角色。

### `/build-x` 退出并提示 "Agent CLI not on PATH: codex"

该角色绑定的代理配置了 `command = "codex"`，但 `codex` 运行时
不在 PATH 上。要么：

1. 把它加入 PATH（检查你的 shell 配置，而不只是
   Sage 当前所在的终端）。
2. 把角色重新绑定到 PATH 上的某个 CLI。

### 审查者输出未通过模式校验

调度器会打印类似这样的警告：

```
WARN: review output failed schema validation: .sage/work/.../reviews/spec-spec_reviewer-20260517-104500.md
```

打开该文件，查看最后一个非空行。它必须恰好是
`APPROVE | REVISE | REJECT | FIX_BEFORE_MERGE | REWORK` 之一——
不能有句号、尾随文本或 Markdown 格式。

如果审查者一直产出格式错误的输出，很可能是提示词
被放宽了。把你的 `.sage/prompts/<role>.md` 与 Sage 框架中
`runtime/multi-agent/prompts/<role>.md` 处的模板
进行对比——恢复严格的 "## Verdict" 结尾部分。

### `/implement` 拒绝运行："tree is dirty"

代码审查者的前置条件是 diff 必须能
明确归因于实现者。预先存在的未提交改动
会污染审查。

```bash
git status                # see what's dirty
git stash                 # set it aside
# …or…
git commit -a -m "WIP"    # commit it
# then re-run /implement
```

### `sage update` 对同一个文件反复提示

已部署文件被本地编辑过，*并且*当前
与上次发布的内容不同。每次你有三个选择：

- `[K]eep yours`——接受你的编辑会进一步偏离。适合
  长期自定义。
- `[R]eplace`——接受模板；你的编辑会被备份。
- `[D]iff`——查看差异，然后选择 K 或 R。

如果你想把自己的编辑永久固化进模板，请给
Sage 仓库提交 PR。否则每次刷新都会提示。

### "Multi-agent refresh exited non-zero"

Python 辅助脚本遇到了意外错误。直接运行它以查看
完整回溯：

```bash
python3 ~/.sage/framework/runtime/tools/multi_agent_setup.py refresh \
  ~/.sage/framework \
  $(pwd) \
  --yes
```

可能的原因：格式错误的 `.sage/config.yaml`、格式错误的
`.claude/settings.json`、文件权限问题。

### CLAUDE.md 被重新生成，多代理小节丢失

Sage 的平台生成器有时会重写 CLAUDE.md（例如在
预设变更时）。下一次 `sage update` 会自动重新追加多代理
小节——这是一个内置的安全网。

手动重新追加：

```bash
sage setup multi-agent --refresh
```

---

## 17. 从独立原型迁移

如果你之前在使用 `/mnt/e/Codes/sage-multi-agent/` 的
独立原型（或类似的手动安装），
下面介绍如何迁移到框架集成版。

### 步骤 1：备份你调优过的提示词

你的 `.sage/prompts/*.md` 和 `.sage/agents.toml` 很可能有
你想保留的编辑。

```bash
cp -r .sage/prompts /tmp/my-prompts-backup
cp .sage/agents.toml /tmp/my-agents-backup
```

### 步骤 2：移除原型安装（手动）

```bash
rm .sage/scripts/run-role.sh .sage/scripts/validate-review.sh
rm .sage/docs/external-tools.md   # the prototype's docs file
rm .claude/commands/{build-x,review-spec,review-plan,implement,review-code}.md
rm .claude/agents/{codex-reviewer,kimi-implementer}.md
# Don't delete .sage/agents.toml or .sage/prompts/ — they're yours.
```

手动编辑 `.claude/settings.json`，移除原型添加的
多代理 `Bash(...)` 模式。

### 步骤 3：安装框架版本

```bash
sage upgrade               # get Sage 1.1.6+ on your machine
sage setup multi-agent     # install in your project
```

安装程序会检测到 `.sage/agents.toml` 和 `.sage/prompts/*`
已存在并**保留它们**（逐文件：你保留过的提示词
仍归你所有；仍是默认值的提示词文件因已存在
而不会被改动）。

### 步骤 4：重新应用你的自定义

如果备份中有被安装覆盖的自定义提示词
（不太可能，因为用户所有文件会被保留，但如果你编辑的
文件恰好被框架版本重命名，则有可能）：

```bash
diff -r /tmp/my-prompts-backup .sage/prompts/
# Cherry-pick anything you want to restore.
```

### 步骤 5：验证

```bash
sage setup multi-agent --status
# → multi-agent: enabled=true version=1.1.6
```

打开 Claude Code，在一个小的测试任务上运行 `/build-x`，
确认循环能完整跑通。

### 与原型的差异

框架版本在功能上与原型等价，但
增加了：

- `sage update` 集成（漂移检测、替换前提示）
- `--remove` 标志（带备份的干净卸载）
- `--status` 标志
- CLAUDE.md 增强（宿主模型知道何时优先使用 `/build-x`）
- 工作流复用提示（规划者在合适时调用 `/architect`、`/research`、
  `/design`）
- 能在 `sage update` 后正确保留（原型在升级后需要手动
  重新安装）

---

## 18. 常见问题

### 多代理能与 Cursor / Aider / Continue / Cline 一起使用吗？

v1 中不行。斜杠命令、子代理隔离和 `Bash(...)`
权限模式都依赖 Claude Code 原语。调度器
本身（`run-role.sh`）是平台无关的——如果你有一个能
调用 shell 脚本并读取文件的宿主，原则上你可以编写
自己的宿主端命令集。但那属于分叉，不是受支持的路径。

多平台支持在远期路线图上，但明确
不在 v1 范围内。

### 为什么没有 `/security-review` 命令？

因为还没有人写它。调度器能处理任意角色
名——如果你想要，在 `agents.toml` 里添加一个
`[roles.security_reviewer]` 块，编写 `.sage/prompts/security_reviewer.md`，
然后添加一个斜杠命令，或让规划者通过调度器
直接调用。见[第 9 节：添加新角色](#添加新角色)。

### 规划者可以用 Opus 以外的模型吗？

原则上，任何能做到以下事情的宿主模型：
- 读取斜杠命令文件并派发
- 运行 Bash 子进程
- 调用子代理（用于 stdout 隔离）

……都可以扮演规划者角色。实际上，
`.sage/prompts/planner.md` 中的提示词是针对 Opus 的特定优势调优的
（长文规划、对抗式自我批评、章程遵循）。
其他 Claude 模型（Sonnet 4.6 等）也能用，但产出的规格
草案不那么严谨。配置方式：

```yaml
# .sage/agents.toml
[roles.planner]
agent = "claude"
model = "claude-sonnet-4-6"
mode  = "interactive"
```

### 多代理支持 Sage 的 quality_locked 和 autonomous 标志吗？

支持。`/build-x` 与 `/build` 构建在同一 Sage 核心之上，并遵循
相同的标志：

```
/build-x --quality-locked  add foo
/build-x --autonomous --no-autonomous  …  # config defaults respected
```

标志默认值契约见 `CHANGELOG.md` 的 [1.1.5]。

### 如果某个 CLI 的 API 宕机了会怎样？

调度器以子进程方式调用 CLI，并把它的
退出码 / stderr 原样呈现。编排者（宿主模型）
看到失败后停止周期，并把错误呈现给你。不会
静默降级为单模型行为——这是一条有意为之的
规格要求（见 `.sage/docs/multi-agent.md` §4.6）。

### 可以锁定特定模型版本吗？

可以。`[roles.<name>]` 中的 `model` 字段会原样传给
CLI 的 `--model` 标志（或你配置的任意 `model_flag`）。
如果你的 CLI 接受带日期的版本号，如 `gpt-5-codex-2026-01-15`，
直接使用即可。

### 多代理与 `/build` 共享 `.sage/work/<slug>/` 吗？

是的——它们写入相同的工件（`brief.md`、`spec.md`、`plan.md`、
`implementer-notes.md`）。你可以对一个 slug 运行 `/build`，中途放弃，
再用 `/build-x` 继续（它会读取现有
工件并接着做）。增强周期只会新增
`reviews/` 子目录。

### 如何查看已经跑过哪些审查？

```bash
ls -lt .sage/work/<slug>/reviews/
```

文件带时间戳（`-YYYYMMDD-HHMMSS.md`）且从不被覆盖。
迭代历史天然得到保留。

### 可以删除旧的审查文件吗？

可以。周期完成后，没有任何东西会再读取它们
（`/reflect` 除外，它会读取近期的）。删除它们的
唯一后果是失去审计追踪。如果不想提交它们，
把 `.sage/work/*/reviews/` 加入 `.gitignore`；否则
它们放在 PR 历史中很有用。

### 循环把决策记录在哪里？

`.sage/decisions.md`（Sage 的标准决策日志）会从规划者那里
得到每次迭代的一条记录。审查者输出本身写入
`.sage/work/<slug>/reviews/`。周期结束后，`/reflect` 会把
两者整合进 `.sage/docs/reflect-<slug>.md`。

### 多代理与 Claude Code 的子代理有何不同？

Claude Code 内置的子代理共享宿主模型。它们擅长
并行化工作或隔离上下文——但它们不能给你
*由不同模型进行的独立审查*。多代理的价值
恰恰在于跨模型的对抗式审查。两者可以共存：
`/build-x` 内部使用子代理，把外部 CLI 的
stdout 与宿主主上下文隔离开。

### 可以在全新的 git 仓库中运行 `/build-x` 吗？

可以，但实现者的前置条件是干净的工作树。如果
仓库还没有任何提交，先运行一次 `git commit --allow-empty`
`-m init`，这样 `git status` 才有意义。

### 离线时能工作吗？

调度器本身可离线运行。所绑定的 CLI（Codex、Kimi）会向
它们的服务商发起网络调用。如果你离线，周期会在
第一次外部调用时失败，报出 CLI 产生的
错误（通常是连接超时）。

如果你有本地模型的 CLI（例如 `ollama run`），可以
把角色绑定到它——按照[第 6 节](#6-配置-agentstoml-深入剖析)中的模式
写一个 `[agents.ollama]` 块。

---

## 附录：命令参考

### `sage setup multi-agent`

| 子命令 / 标志              | 作用                                                  |
|---------------------------|-------------------------------------------------------|
| （无标志）                | 安装（交互式）。                                      |
| `--yes`                   | 安装且不提示（CI）。                                  |
| `--force`                 | 安装时覆盖本地修改过的框架文件。                      |
| `--remove`                | 卸载（交互式）。用户文件会被备份。                    |
| `--remove --yes`          | 卸载且不提示。                                        |
| `--refresh`               | 重新应用模板（幂等）。                                |
| `--status`                | 打印安装状态 + 版本。                                 |

### 环境变量

| 变量                                      | 作用                                                                |
|-------------------------------------------|---------------------------------------------------------------------|
| `SAGE_UPDATE_FORCE_MULTI_AGENT_REPLACE=1` | `sage update` 强制替换本地修改过的框架文件。                 |
| `SAGE_HOME`                               | 覆盖 Sage 查找框架的位置（测试 / 开发用）。                  |

### 斜杠命令

| 命令                          | 调用的角色       | 参数                |
|-------------------------------|-----------------|---------------------|
| `/build-x <task>`             | planner（宿主）  | 任务描述            |
| `/review-spec <slug>`         | `spec_reviewer` | slug（可选）         |
| `/review-plan <slug>`         | `spec_reviewer` | slug（可选）         |
| `/implement <slug>`           | `implementer`   | slug（可选）         |
| `/review-code <slug>`         | `code_reviewer` | slug（可选）         |

### 调度器退出码（`.sage/scripts/run-role.sh`）

| 码   | 含义                                                  |
|------|--------------------------------------------------------|
| 0    | 成功；审查或实现已写入磁盘                             |
| 2    | 调用不当（缺少参数、未知种类）                         |
| 3    | 角色绑定到了宿主代理（调用方错误）                     |
| 4    | 缺少提示词模板                                        |
| 5    | 需要 Python 3.11+ 但未找到                            |
| 6    | `agents.toml` 中有未知角色或代理                      |
| 7    | 代理 CLI 不在 `PATH` 上                               |
| 8    | 未知的 `prompt_style`                                 |

---

**下一步：**

- 刚接触 Sage？从[主 README](../README.md)开始。
- 想扩展框架本身？见
  [runtime/multi-agent/README.md](../runtime/multi-agent/README.md)。
- 卡住了？到 https://github.com/xoai/sage/issues 提交 issue。
