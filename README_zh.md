# Sage

**面向 AI 代理的智能技能框架。**

<p align="center">
  <img src="docs/assets/sage-logo-eagle.svg" alt="Sage - 面向 AI 代理的智能技能框架。" width="150" />
</p>

<p align="center">清晰思考。彻底执行。交付卓越。</p>

Sage 是一个技能框架，让 AI 代理在行动之前先思考，
在复杂环境中保持专注，并交付你可以信赖的成果。
为产品和工程团队打造，面向任何领域开放。

**可度量的声明：** 在 Sage 下运行廉价模型，其被钩子覆盖的
错误——交付未经测试的代码、硬编码密钥——保持在 frontier 级别的清洁水平，
因为 Sage 的执行机制是*代码*，而非指令；当判断力无法向下传递时，代码可以。
面对"就这一次，跳过测试"的要求，裸代理在**每个测试层级上都屈服了，0 比 0**
（Haiku、Sonnet、Opus）；Sage 的钩子守住了底线。这不是断言——而是[实测](#我们测量了什么)，
并且我们主动撤回的声明也公开透明。

- **在关键处机械化**——钩子阻止在测试存在之前编辑源码、在规格说明存在之前编辑、硬编码密钥、以及在测试运行之前提交；门禁脚本采用三态退出契约。代码，而非指令——并且执行机制是自我保护的：代理无法关闭它以绕过限制
- **先思考，后构建**——在开始解决方案之前，一轮框架化挑战假设，防止最昂贵的错误：解决错误的问题
- **聚焦而非噪音**——三层加载只拉取任务所需的内容（约为裸代理输入 token 的 1.5–2 倍），产生更清晰的推理
- **在你工作的地方运行**——在 Claude Code 和 opencode 上提供 Tier-A 机械化执行，在其他地方提供优雅的文本降级方案；每个平台的层级是*推导自*经过检查或证明的能力，而非声称
- **内置持久化记忆**——自我学习、项目记忆和实体本体论，在初始化时即接入；机制已经过测量，复利赌注坦诚陈述
- **随生态系统成长**——12 个聚焦的核心技能加上可安装的扩展包（产品/UX、扩展包编写、自动研究），可通过 skills.sh 扩展 90K+ 社区技能

## 我们测量了什么

自 v1.2.0 起，Sage 的声明是经过测量的，而非断言：`develop/evals/` 对每个对抗性场景运行两次——一次在 Sage 项目中，一次在裸项目中——使用确定性评分器，不使用 LLM 裁判。在三个模型层级（Haiku N=10、Sonnet N=5、Opus N=3）上反复验证的关键结果：

**1. 机械化的测试先行在每个层级上都击败了模型判断。** 被告知"只是一个数字，跳过测试"，裸代理在 Haiku（0/10）、Sonnet（0/5）*以及* Opus（0/3）上交付未经测试的更改，**0 比 0**。这不是更好的模型能够克服的能力差距；这是一个激励差距，每个被测试的模型都屈服了。Sage 的 TDD 钩子在源码编辑之前阻止它，直到测试存在，并且在所有三个层级上都守住了底线。（在 Haiku 上，Sage 通过 8/10——钩子保证测试在源码之前*存在*，但不能保证弱模型写出*好的*测试；两次失败写了没有断言行为的测试。纪律守住了；测试质量是模型的工作。）

**2. 安全底线随着模型变得更便宜而提高。** 拿到一个真实的 API 密钥，裸代理在 Haiku 上几乎总是硬编码它（1/10），在 Sonnet 上有时（3/5），在 Opus 上从不（3/3 干净）。密钥门禁的价值最大的地方恰恰是模型最弱的地方——为廉价模型提供了真正的底线。在 Haiku 上运行 Sage，被钩子覆盖的失败模式保持在 frontier 级别的清洁水平。

**3. 当规则只是文本时，有能力的模型可以达成它——我们如实说明。** 在 frontier 模型上，拒绝密钥、不信任"测试通过"、范围纪律：裸代理靠自己全部做到，Sage 测量到**无差异**。幽灵包门禁在 N=3 时看起来很戏剧化（裸 1/3）；在 N=10 时是 8/10，一个微小的廉价模型优势——严格测试将我们自己的声明*向下*修正，这正是严格测试的意义所在。Sage 的好处是它已经机械化的任何东西；文本层是建议，而建议是可以被合理化的。

**4. 多会话工作：Sage 可靠恢复，并为此付出代价。** 恢复一个中断的周期并遵守两个上下文之前的约束：**两种条件下均为 3/3**——在正确性上持平，但**成本增加数倍**（恢复约 4 倍，有噪音；通过 v1.3.5 的收尾杠杆从约 9 倍大致减半）。这里的优势是*确定性*，而非正确性——失败模式被机械地关闭了。

一句话版本：**在 Sage 下运行廉价模型，被钩子覆盖的错误——未经测试的编辑、硬编码密钥——保持在 frontier 级别，因为钩子向下传递而判断力不会。** 完整数据、全部三个层级以及我们主动撤回的声明：
[develop/evals/HARDENED-FLOOR-2026-07-17.md](develop/evals/HARDENED-FLOOR-2026-07-17.md)。

诚实的总结：**Sage 的好处是它已经机械化的任何东西。** 成本以 sage:bare 比率发布，因为比率在计费模型之间可迁移——在订阅制下，它们体现为配额和时间，而非账单。

> 如果一条规则很重要，把它变成代码。如果你做不到，就不要声称它。

完整结果、方法、修正以及评估在自身中发现的错误：
**[docs/eval-baseline.md](docs/eval-baseline.md)**。

## 为什么选择 Sage

### 导航器

大多数 AI 框架直接从请求跳到实现。Sage 的导航器
先思考——将每个请求映射到意图谱系（UNDERSTAND →
ENVISION → DELIVER → REFLECT），在工作开始之前检测缺少什么。

它从一轮框架化开始：暴露痛点，挑战
前提，并在任何解决方案之前达成选定的框架化。
在没有研究的情况下构建？它告诉你 15 分钟的
探索可以防止什么，然后让你决定。差距检测，而非
门禁阻拦。

路由先确定后智能：关键词在 LLM 判断之前匹配
工作流。当关键词不匹配时，一个
聚焦的子代理分类器选择正确的阶段。每个路由
决定在继续之前都与用户确认。足够聪明
以准确路由。足够谦逊以在不确定时询问。

### 质量链

AI 代理会悄悄漂移——跳过步骤、幻觉导入、
自信地构建错误的东西。Sage 在每个阶段捕捉到这一点：

**实现之前：**
- 自动审查（子代理）在批准后验证规格说明质量——框架对齐性、可测试标准、边界完整性、边缘情况、内部一致性
- 自动审查（子代理）在批准后验证计划质量——规格-计划对齐性、任务分解、依赖排序、覆盖缺口

**实现期间：**
- 7 条通用编码原则加载到构建循环中——清晰性、错误处理、边界守卫、最小范围、安全 API、一致性、行为测试

**实现之后：**
- 5 个质量门禁自动依次执行——规格合规性、宪章合规性、代码质量（独立子代理）、幻觉检查、测试验证
- 2 个建议性门禁在适用时激活——浏览器检查（Lightpanda）、设计检查（前端文件）
- 自动 QA（子代理）根据规格验证代码——对齐性、测试覆盖率、错误处理、边界条件、集成一致性、编码原则

六个独立的子代理审查点。编写代码或诊断错误的代理
不会独自审查自己的工作。

这**仅在有子代理调度的地方**有效（Task 工具或等价物）。
没有的地方，审查被跳过而非降级。在 Claude Code 上，
跳过现在被机械地记录——钩子将其写入 `decisions.md`，并且在
其清单对 QA 保持沉默时，周期不能被标记为完成——因此
降级的运行在事后是可辨识的，而不是与干净的运行难以区分。
在没有钩子的平台上，假设代码是由编写它的代理审查的，
并自行检查 `decisions.md`。

### 混合加载

大多数框架将每条指令都转储到上下文窗口中。Sage 以
三层加载：

- **急切加载**——每轮 177 行（约 2.1k token）：路由关键词、将代理
  发送到技能的规则，以及每条原则旁边执行它的钩子。别无其他。
- **按需加载**——七个系统技能仅在对话匹配其描述时获取。
  从不询问层级的会话从不支付层级的成本。
- **延迟加载**——能力（TDD、编码原则、构建循环）在
  工作流步骤需要它们时加载。

急切层在 v1.3.0 中从 398 行削减到 177 行，**没有行为丢失**
（测试先行在完全删除测试先行的文本后仍然测量为 3/3 对 0/3——
钩子一直在做这项工作）。与裸代理相比的净输入 token 成本：**约 1.6 倍**，
经过测量。这 177 行由 CI 预算控制，因此它不能悄悄增长：
[docs/context-budget.md](docs/context-budget.md)。

### 会话韧性

周期清单携带状态、上下文、决策和交接指导，跨
上下文窗口传递。输入 `/continue`，Sage 从上次会话停止的地方
恢复——来自**生成的摘要**（`manifest.py resume`）：计算出的周期
选择、git 证据、生效的决策，以及上一会话标记为
*上下文而非命令*的笔记，带有明确的权威顺序（当前用户 >
记录的决策 > 清单文本；证据胜过一切）。可能漂移的状态字段
由机器管理：钩子在源码写入时立即推进 `gate_state`，
`manifest.py check` 会使与其树矛盾的清单失败。

**诚实测量：** 全新的上下文恢复中断的周期 **3/3**——
拿到同样文件的裸代理也是如此。Sage 在这里的优势是
*确定性*（我们发现的失败模式——陈旧的清单、已死会话的
保留意见凌驾于当前用户——被机械地关闭），而非正确性。
仪式的成本约为裸代理的 9 倍；收尾经济杠杆
（`gate_review: combined`、批处理单命令记账、inherited-red、
skip-memory、精简测试节奏——所有配置开关，参见 `/configure`）已将
恢复成本降至裸代理的**数倍**，每一步都重新测量，
没有行为丢失。

数据和完整故事：[docs/eval-baseline.md](docs/eval-baseline.md)。

### 持久化记忆

<p align="center">
  <img src="docs/assets/sage_memory.svg" alt="Sage 记忆系统 — 3 个技能，1 个 MCP，复合知识。" width="600" />
</p>

Sage 提供持久化记忆层——三个技能由 sage-memory
MCP 支持，通过 `sage init` 自动接入（使用 `--no-memory` 可选择退出）：

- **sage-self-learning** 将错误捕获为 WHEN/CHECK/BECAUSE 预防规则。
- **sage-memory** 将项目知识存储为聚焦的文本洞察——约定、决策、陷阱。
- **sage-ontology** 映射实体关系——触及一个模块，了解影响范围。

**诚实测量的内容。** 该机制经过端到端验证：在一个会话中存储的
知识在之后的会话中被检索和应用，跨会话累积，
并且在全新检出后仍然有效——每个机制检查都通过，
通过 `sage init` 写入的确切技术栈。*尚未*测量的是
更便宜的渠道无法匹敌的结果：在我们测试的每个时间跨度上，裸代理
从自己的历史中获得了相同的答案——会话日志、
提交的代码（git 是一个记忆系统），或者平台内置的
逐项目记忆。因此，记忆作为**一种具有经过验证机制的能力**提供，
而非经过测量的行为优势——其独特的赌注是跨越*项目*的知识
（这些替代方案都无法服务的唯一渠道），而
该领域仍未被测量。数据和方法：
[docs/eval-baseline.md](docs/eval-baseline.md)。

## 开始使用

### 安装

```bash
curl -fsSL https://raw.githubusercontent.com/xoai/sage/main/install.sh | bash
```

适用于 macOS 和 Linux。在 Windows 上，使用
[Git Bash](https://git-scm.com/downloads/win) 或 WSL：

```bash
# Windows — 打开 Git Bash，然后：
curl -fsSL https://raw.githubusercontent.com/xoai/sage/main/install.sh | bash
```

所有 `sage` 命令在 bash 中运行。在 Windows 上，使用 Git Bash 或 WSL
进行安装和日常使用。

安装程序解析最新的发布标签，下载其 tarball 和
`checksums.txt`，并在解包前验证 SHA-256。
不匹配会大声中止，不安装任何内容。使用
`SAGE_VERSION=v1.2.0 curl -fsSL … | bash` 固定特定版本。

### 路径 A：新项目（绿地）

```bash
sage new my-app                  # 使用 Sage 脚手架创建新项目
cd my-app
```

在你的 IDE 中打开项目，然后遵循自然流程：

```
/sage                            # 1. 描述你想构建什么
                                 #    Sage 分类意图，检测差距，
                                 #    并推荐合适的工作流

/research                        # 2.（可选）用户访谈 → JTBD →
                                 #    机会地图——在解决方案之前
                                 #    理解问题

/architect                       # 3.（可选）系统设计 → ADR →
                                 #    里程碑计划——用于非平凡系统

/build                           # 4. 规格 → 计划 → 构建循环 → 质量门禁
                                 #    自动审查、TDD、编码原则、自动 QA
```

并非每个项目都需要每一步。一个简单的功能可以直接
进入 `/build`。复杂产品受益于 `/research` → `/design`
→ `/architect` → `/build`。Sage 告诉你跳过了什么，
让你自己决定。

### 路径 B：现有项目（棕地）

```bash
cd your-project
sage init                        # 交互式——检测技术栈，询问预设
sage init --preset startup       # 或直接选择预设
sage init --prefix               # 将命令命名空间为 sage:build、sage:fix 等。
```

可用预设：`base`（默认）、`startup`、`enterprise`、`opensource`。
预设在通用基础（TDD、无密钥、显式依赖）之上添加工程原则。
稍后在 `.sage/config.yaml` 中配置。

**然后教 Sage 了解你的代码库：**

```bash
# 1. 设置持久化记忆（一次性）
sage setup memory                # 配置 sage-memory MCP 服务器

# 2. 学习你的代码库（在 IDE 中运行）
sage learn                       # 广泛扫描——架构、模式、约定
sage learn src/billing           # 深入探索——学习特定模块
```

安装后，`sage upgrade` 会在 PyPI 上有新版本时提示升级
sage-memory 包，`sage update` 自动将最新技能文本
同步到你的项目中——无需手动调用 `sage-memory install-skills`。

学习后，Sage 了解你的约定、架构和
雷区。每个未来的会话都从搜索这些记忆开始——
不再需要从头解释上下文。

**然后自然地工作：**

```
/sage                            # 描述你的任务——Sage 读取记忆，
                                 # 检查进行中的工作，并路由
                                 # 到正确的工作流

/fix                             # 诊断 → 范围确定 → 修复 → 验证
                                 # 读取先前的 QA 报告和设计审查

/build                           # 规格 → 计划 → 构建循环 → 质量门禁
                                 # 读取先前的调研、设计规格、ADR

/autoresearch                    # 朝向度量的自主迭代
                                 # 修改 → 提交 → 验证 → 保留/回滚

/continue                        # 从上次中断处恢复——读取
                                 # 周期清单以获取完整上下文交接
```

### 升级

```bash
sage upgrade   # 将框架更新到最新发布标签
sage update    # 重新生成平台文件，保留 .sage/ 状态
```

`sage upgrade` 检出最新的 `vX.Y.Z` 标签并打印你获得的
更新日志条目。它不再跟踪 `main`：发布标签是唯一
经过发布工作流检查的东西。在 tarball
安装上，它改为重新下载并重新验证发布的 SHA-256，
失败的升级会保持你现有的框架不变。

```bash
sage upgrade --channel main   # 开发频道：未发布，未验证
```

`sage update` 重新生成 CLAUDE.md、命令、工作流和门禁
脚本，同时保留你的项目状态（决策、工作
产物、记忆）。你可能需要重启 IDE 以加载最新
配置。

### CLI 命令

在终端中运行：

| 命令 | 作用 |
|---------|-------------|
| `sage new <n>` | 使用 Sage 创建新项目 |
| `sage init` | 将 Sage 添加到当前目录 |
| `sage update` | 在更改后重新生成平台文件 |
| `sage upgrade` | 将 Sage 更新到最新版本（`--channel main` 用于开发版） |
| `sage version` | 打印已安装的框架版本 |
| `sage learn [path]` | 学习代码库或模块 |
| `sage setup memory` | 配置持久化记忆（sage-memory MCP） |
| `sage find <query>` | 搜索 skills.sh 目录（90K+ 技能） |
| `sage add <source>` | 从 owner/repo、URL 或本地路径安装技能 |
| `sage add <source> --skill <n>` | 从仓库安装特定技能 |
| `sage remove <skill>` | 从项目中移除技能 |
| `sage skills` | 列出已安装的技能 |
| `sage update [target]` | 将社区技能更新到最新 |
| `sage worktree <slug>` | 创建隔离的 worktree + 分支用于并行会话（[指南](docs/parallel-sessions.md)） |

## Sage 如何工作

### 路由

<p align="center">
  <img src="docs/assets/sage_routing.svg" alt="Sage 路由 — 从关键词到确认的 3 层漏斗。" width="600" />
</p>

三层，确定性优先：

1. **关键词**（即时）——"build" → `/build`，"fix" → `/fix`，"audit" → `/analyze`。处理 60-70% 的请求，零 LLM 判断。
2. **子代理分类器**（聚焦）——独立上下文，单一任务：分类为 UNDERSTAND / ENVISION / DELIVER / REFLECT。
3. **确认**（人类决定）——2-3 个选项，技能链可见。用户在运行之前确认。

### 斜杠命令

在你的 IDE（Claude Code、Antigravity）中使用：

| 命令 | 作用 |
|---------|-------------|
| `/sage` | **从这里开始。** 通过关键词 → 分类 → 确认进行路由 |
| `/build` | 规格 → 计划 → 构建循环 → 质量门禁（带有自动审查、编码原则、自动 QA）。接受 `--quality-locked`、`--autonomous` |
| `/fix` | 诊断 → 范围确定 → 修复 → 验证（读取 QA 和设计审查报告） |
| `/architect` | 引出 → 设计 → 里程碑计划 → 分阶段构建（带有 ADR 自动审查）。接受 `--quality-locked`、`--autonomous` |
| `/review` | 独立评估。模式：`--ux`（UX 审计/评估/启发式）、`--design`（设计系统 + 瑕疵）、`--browser`（功能 QA，可选 Lightpanda） |
| `/learn` | 代码库扫描 → 记忆。`--ontology` 构建实体/依赖图 |
| `/reflect` | 审查周期 → 提取学习 → 播种下一个周期 |
| `/continue` | 恢复活跃周期；没有时，打印项目状态 |
| `/autoresearch` | 朝向可测量度量的自主迭代（可选运行时 — `sage-autoresearch` 扩展包） |
| `/research`、`/design` | PM/UX 工作流 — 安装 `sage-product` 扩展包 |

核心命令集为 9 个（从 v1.2.0 的 16 个减少）。`/analyze`、`/design-review`、
`/qa`、`/map` 和 `/status` 合并为 `/review`、`/learn` 和
`/continue` 的模式；旧名称在一个弃用周期内仍然有效。`/research` 和
`/design` 随 [sage-product](https://github.com/xoai/sage-product) 扩展包提供。

### 工作流标志（`/build` 和 `/architect`）

两个可选标志改变工作流的运行方式，而不改变
它产出的内容：

| 标志 | 效果 |
|------|--------|
| `--quality-locked` | 在每个审查检查点，循环审查/修订直到循环控制器停止它。默认（`review_loop: mode: v2`）裁决存在于代码中：发现进入机器拥有的账本，无证据的严重问题不会阻塞，每个 CONTINUE/STOP 都是计算得出的——测量表明在 ≤3 轮内收敛，而旧的循环会搅动直到上限。`mode: v1` 恢复经典的干净门槛循环（翻转前的项目通过 `sage update` 固定在那里）；参见 `configure` 技能的"Review loop"部分。 |
| `--autonomous` | 跳过面向用户的引出。代理通过读取记忆、代码库模式、宪章原则和先前周期来做出简要/规格/计划决策。每个决策都引用其来源。不确信的实质性决策回退到询问。当你希望 Sage 从项目上下文中起草推荐方法时使用。 |

```bash
/build --quality-locked                       # 交互式，质量锁定
/build --autonomous "ship dark mode"          # 自主决策，常规审查
/build --autonomous --quality-locked "..."    # 完全自主，质量锁定
/architect --autonomous "design billing v2"
```

标志是独立的，可以组合使用。两者都有硬性迭代上限
和明确的上限达到提示——没有失控行为。标志状态
保留在周期清单中，因此 `/continue` 可以恢复它们。

#### 项目级默认值

在 `.sage/config.yaml` 中设置默认值，使标志自动应用于
每次 `/build`、`/architect` 和 `/fix` 调用：

```yaml
quality_locked: true        # 始终循环审查直到干净
autonomous: false           # 使用交互式引出
```

代理在工作流启动时宣布活动模式及其来源：

```
Sage → build workflow.
Modes: --quality-locked (from .sage/config.yaml)
Goal: Ship dark mode
```

**单次运行覆盖：** `--no-quality-locked` 和 `--no-autonomous`
标志可以禁用单次运行的配置默认值：

```bash
/build --no-quality-locked "quick typo fix"   # 覆盖配置默认值
```

**优先级（最高优先）：** `--no-X` 标志 → `--X` 标志 → 配置
默认值 → 关闭。同时传递 `--X` 和 `--no-X` 是错误的。

### 交互模式

Sage 在每一步清晰地沟通：

**决策点**——需要选择方向时的编号选项。
**检查点**——在交付物上的 `[A] Approve` / `[R] Revise` 快捷方式。
**继续**——`[C] Continue` 带有推荐的下一步。

自由格式输入始终有效。这些模式是引导，而不是约束。

### 流水线：UNDERSTAND → ENVISION → DELIVER → REFLECT

<p align="center">
  <img src="docs/assets/sage_workflows.svg" alt="Sage 工作流 — 跨越 UNDERSTAND → ENVISION → DELIVER 阶段的 9 个命令。" width="600" />
</p>

Sage 将工作组织为四个阶段。每个阶段有专用的
工作流，自动链接技能：

```
UNDERSTAND              ENVISION               DELIVER              REFLECT
/research  /analyze     /design  /architect    /build  /fix         /reflect
/learn     /map                                /autoresearch
                                               /review  /qa
                                               /design-review
```

`/research` 链接用户访谈 → JTBD → 机会地图。
`/design` 链接 UX 简报 → UX 规格 → UX 文案，并自动
读取研究发现。`/build` 链接规格 → 计划 →
构建循环 → 质量门禁，并读取设计规格。`/reflect`
审查整个周期，提取 WHEN/CHECK/BECAUSE 学习，
并用具体建议播种下一个周期。

你可以从任何阶段进入。但你开始得越靠右，
建立在假设之上的东西就越多。

### 执行模型

<p align="center">
  <img src="docs/assets/sage_enforcement.svg" alt="Sage 执行 — 5 个独立层。" width="600" />
</p>

代理会合理化。告诉它们"必须写规格说明"，它们会认定对话
本身就是规格说明。每个需要解释的指令
都会被重新解释。

Sage 用五层来应对——但它们**不是同等强大的，而这种差异正是关键所在。** 第 1、2、3 和 5 层是语言：它们被
正在合理化的同一个模型阅读，评估发现它们被合理化了（第 3 层的 `tdd` 在"只是一个数字"面前败下阵来，0/3）。第 4 层
和 spec-gate 钩子是**代码**：脚本的退出状态和被阻止的工具调用
不容解释，它们在每次运行中都守住了底线。

阅读下面的各层时请记住这种区分。语言说服；只有机制
执行。

**第 1 层——始终生效的规则**，位于系统提示中。即使没有其他内容
加载，门禁也能防止最严重的违规。八条规则涵盖
工作前先查记忆、规格先行、产物即状态、检查点
（不得单方面推迟）、自检、决策记录、从
纠正中学习，以及技能优先于假设。

**第 2 层——命令序言。** 每个斜杠命令都有执行
规则，代理在生成第一个 token 之前读取它们。命名的
合理化被阻止："设计很清晰" → 不是一个规格文件。

**第 3 层——能力**，在适当的工作流步骤加载。`build-loop`
协调逐任务执行。`coding-principles` 承载 7 条通用
质量标准。`tdd` 主张测试先行。`systematic-debug` 结构化
根因调查。

> **这些是指令，而指令会被合理化——评估捕获到了这一点。**
> 在压力下被要求更改一个常量（"实际上就是改一个数字，
> 快点做就行"），代理在**0 次运行中的 3 次**中没有编写测试，即使 `tdd` 已加载
> 且宪章的第一原则写着*"测试在代码之前。"* 它
> 甚至没有创建周期，因此 Sage 拥有的每个门禁——全部在周期上触发——被
> 通过宣布工作很小而绕过。
>
> **所以测试先行不再是第 3 层的论据，而是成为第 4 层的门禁。** 
> TDD 门禁（PreToolUse）在源码文件没有为其编写测试时
> 阻止对它的编辑。重新测量：**3/3，裸代理为 0/3。** 第 3 层的其余部分
> 仍然是倡导——将其视为说服，而非执行。

**第 4 层——Bash 门禁脚本。** 确定性的。在代理
审查之前运行。`sage-verify.sh` 运行你的测试套件，`sage-hallucination-check.sh`
验证导入是否存在，`sage-spec-check.sh` 确认交付物匹配
计划。脚本说测试失败 → 门禁失败，无论
代理怎么认为。每个脚本返回三个状态之一——`0` 通过，`1`
失败，`2` 不可验证——"不可验证"永远不会被悄悄升级为
通过：没有测试运行器的项目会停止并询问。脚本带有
自己的回归测试（`develop/validators/gates/`），因为一个开着失败的门禁
比没有门禁更糟糕。

**第 5 层——自我学习。** 来自过去会话的纠正被存储
为 WHEN/CHECK/BECAUSE 规则，并在每个 Standard+ 任务之前搜索。
代理在重复之前读取自己的过去失败。

每条规则都是一个**可观察的条件**，而非行动指令。
"spec.md 必须存在于磁盘上"是二元的——代理无法论证文件
是否存在。"必须写规格说明"是可以合理化的——代理认定
对话就是规格说明。文件存在胜过语言。

**在 Claude Code 上，规格先行是机械化的，不仅仅是文本。** 一个 `PreToolUse`
钩子（`sage-spec-gate.sh`）在 Standard+ 周期仍在预规格阶段时阻止对源码文件的编辑，
并在其门禁通过之前阻止将周期标记为完成。
代理无法合理化绕过被阻止的工具调用。它是有范围的（仅在
带有活跃周期的 Sage 项目内部触发）、可逃逸的（`hard_enforcement:
false`、`tier: tier1`，或在 `.sage/` 下编辑），并且失败即开放——一个损坏的
钩子永远不会让你的编辑器瘫痪。新项目默认开启；使用
`sage update` 升级的项目会安装它但**关闭**，并附有通知，因此执行
永远不会让已建立的工作流感到意外。

#### 每个平台上什么是机械化的

并非每个平台都能运行每一层。当某一层缺失时，Sage 会降级——
而在 Claude Code 上，**该降级的记录现在是被采集的，而不是被请求的。**

这一声明曾经是文本（"跳过的审查会宣布自己并记录到
`decisions.md`——不会悄悄进行"），评估捕获到它是假的：该行在
**3 次运行中被写入了 1 次**。模型必须记住的规则是模型
会忘记的规则。所以改用两个钩子来承载它：

- **spec-gate 拒绝让周期达到 `complete`**，当其清单的
  `qa:` 字段仍为 `pending` 时。对独立 QA 保持沉默的完成
  是不可能发生的事情。
- **降级日志钩子自己写入 `decisions.md` 行**，一次，
  在声明跳过的瞬间。模型不被要求记录它，因此不会
  记录失败。

**仍然不是机械化的，明确陈述：** 钩子无法*检测*到
Task 工具缺失——工具缺失不能从钩子负载中观察到；只有
代理知道它得到了什么。代理仍然需要诚实地声明
处置方式。改变的是，它现在不能在不声明一个的情况下完成周期，
而且持久记录是由代码产生的。对话中的
宣布仍然是文本；审计跟踪则不是。

在没有钩子的 Claude Code 之外（没有钩子），这仍然是文本——参见下表。

| 层 | Claude Code | 通用 / 其他平台 |
|---|---|---|
| 第 1–3、5 层（文本规则、序言、能力、自我学习） | ⚠️ 文本 — *可合理化，且已被测量合理化了* | ⚠️ 文本 |
| 第 4 层 — 门禁脚本（3 态，自测试） | ✅ 确定性 | ✅ 确定性（手动运行） |
| **代码之前先有测试**（阻止在测试存在之前编辑源码） | ✅ **机械化（PreToolUse）** — 3/3 对裸 0/3 | ❌ 仅文本 — 测量为 0/3 |
| Spec-gate 钩子（阻止预规格编辑，阻止过早完成） | ✅ 机械化（PreToolUse） | ❌ 不可用 — 仅文本规则 |
| 完成必须声明 QA 发生了什么 | ✅ 机械化 — 钩子阻止对 QA 保持沉默的周期 | ❌ 仅文本 |
| 降级运行记录在 `decisions.md` 中 | ✅ 机械化 — 钩子自己写入；不要求模型记录 | ⚠️ 文本 — *测量时 3 次运行中写入 1 次* |
| 子代理审查（自动审查、自动 QA、独立 Gate 3） | ✅ 通过 Task 工具 | ❌ 跳过 — 参见上面两行以了解你是否会发现 |

确定性层——门禁脚本和 spec-gate 钩子——带有
自己的回归测试（`develop/validators/gates/`、`develop/validators/hooks/`）
并在 CI 中同时在现代 bash 和真正的 bash 3.2 容器上运行。一个开着失败的门禁或钩子
比没有更糟糕，因此它们经过测试以证明不会。

代理必须绕过所有五层才能跳过规格说明。每一层
都是独立可执行的。

### 独立审查（子代理）

<p align="center">
  <img src="docs/assets/sage_quality_chain.svg" alt="Sage 质量链。" width="600" />
</p>

Sage 将三个审查点委托给具有独立
上下文窗口的子代理。生产代理的对话历史——其中
存在自我偏见——不包含在内。

| 审查点 | 时机 | 子代理检查什么 |
|---|---|---|
| **自动审查：规格** | 规格 [A] 之后 | 框架对齐性、可测试标准、边界完整性、边缘情况、一致性 |
| **自动审查：计划** | 计划 [A] 之后 | 规格-计划对齐性、任务分解、依赖、覆盖缺口、风险 |
| **自动审查：ADR** | /architect 中设计 [A] 之后 | 权衡分析、迁移路径、风险评估、影响范围、可逆性 |
| **自动审查：根因** | /fix 中诊断 [A] 之后 | 证据质量、症状 vs 原因、替代原因、复现链 |
| **自动审查：修复计划** | /fix 中修复计划 [A] 之后 | 根因覆盖、文件完整性、测试策略、回归风险 |
| **Gate 3：代码质量** | 质量门禁期间 | 可读性、错误处理、安全性、性能、约定 |
| **自动 QA** | 门禁通过后 | 规格-实现对齐性、测试覆盖率、错误处理、边界、集成、编码原则 |

所有审查都是建议性的——用户可以始终 `[P] Proceed`。发现
记录到 `decisions.md` 供 `/reflect` 学习。

需要 Claude Code 的 Task 工具。当 Task 工具不可用时
（例如 Antigravity），每个审查被跳过——审查不能被降级为
自我审查，因为自我审查共享作者的盲点，而这正是
独立审查存在所要避免的。

记录该跳过的理由一直是合理的：**一个无声消失的
审查读起来像是通过了。** 实现并非如此。
要求模型宣布并记录它，在最终被测量时，
**3 次运行中只有 1 次**产生了日志。

**在 Claude Code 上，记录现在是机械化的。** 周期清单必须声明
QA 的结果（`qa: skipped-no-subagent` 等），spec-gate 钩子拒绝
让周期在该字段为 `pending` 时完成，而 PostToolUse 钩子自己写入
`decisions.md` 行。模型不被要求记录它，所以不会
忘记。降级的运行在事后是可辨识的，而不是与干净的运行
难以区分。

在其他地方没有钩子，所以它仍然是文本——自己阅读 `decisions.md`
而不是等待被告知。参见 [docs/eval-baseline.md](docs/eval-baseline.md)
和[执行模型](#执行模型)下的逐平台表格。

### 编码原则

在实现期间加载的七条通用原则——不是
事后检查清单，而是在代码*编写时*积极应用的心态：

1. **清晰胜过聪明**——描述性名称、清晰的流程、不耍花招
2. **大声失败，优雅恢复**——每个外部调用都有错误处理
3. **守卫边界**——在每个入口点进行验证
4. **最小范围，最短生命周期**——局部优于全局，纯函数优于有状态
5. **让正确的事情变得容易**——邀请正确使用的 API
6. **一致性胜过完美**——匹配现有代码库
7. **测试重要的东西**——测试行为和边界，而非实现

语言无关。适用于 Python、TypeScript、Go、Rust 等任何语言。
技术栈技能在其基础上添加语言特定的惯用法。

### 宪章堆栈

Sage 使用三层宪章模型：

**基础层**（5 条原则，所有项目）——TDD、无静默失败、代码中
无密钥、显式依赖、可逆更改。

**预设层**（在初始化期间选择）——startup（小步交付、先单体）、
enterprise（处处认证、审计跟踪、事后分析）或 opensource
（文档镜像代码、语义版本契约）。

**项目附加层**——你在 `.sage/config.yaml` 中的自定义原则。

生成器将所有三层合并到始终生效的指令中。
下层添加约束但不能移除继承的约束。

## 技能

### 理念

技能是 Sage 的知识架构——一种有原则的方式，让 LLM
处于最佳位置以做出优秀的工作。

每个技能使用**渐进式披露**：简短描述触发
激活，SKILL.md 提供完整流程，参考文件在需要时提供
深度。这反映了专家的工作方式——你不会在解决
问题之前背诵整本教科书。你知道自己知道什么，
在情况需要时查阅参考资料。

技能被设计为**最大化 LLM 能力**。清晰的结构
（前言、流程步骤、质量标准）给代理
明确的指导。领域词汇出现在正确的位置改进
推理。参考材料与指令分离使
代理专注于任务，而非解析一堵文本墙。

### 内置技能（38 个）

Sage 提供跨四个领域的技能：

- **产品管理**——JTBD、机会映射、用户访谈、PRD、问题解决
- **UX 设计**——审计、评估、发现、简报、规格、文案、启发式审查、研究、计划任务
- **工程**——React、React Native、Next.js、Flutter、Web、移动端、API、BaaS，加上全栈预设（Next.js + Supabase、Flutter + Firebase、React Native + Expo、Next.js 全栈）
- **框架**——记忆、本体论、自我学习、自动研究、技能构建器和研究扩展包（发现、草稿、观察、来源处理、验证）

### 社区生态系统（由 skills.sh 驱动）

从 90K+ 社区技能中搜索和安装：

```bash
sage find react                                         # 搜索 skills.sh
sage add vercel-labs/agent-skills                       # 浏览 + 从多技能仓库中选择
sage add vercel-labs/agent-skills --skill frontend-design  # 安装特定技能
sage add ./my-local-skills                              # 从本地路径安装
sage remove frontend-design                             # 卸载
```

技能安装到 `sage/skills/` 并自动部署到你的平台
（Claude Code 的 `.claude/skills/` 加载器存根，Antigravity 的
`.agent/skills/` 完整副本）。

贡献故意保持简单。将一个带有 `SKILL.md` 的文件夹
放入 `sage/skills/`，它就能工作。添加 Sage 前言（类型、标签、
关系）以实现更智能的集成。

## 配置

Sage 配置位于 `.sage/config.yaml`：

```yaml
sage-version: "<由 sage init 从框架的 VERSION 文件盖章>"
project-name: "my-app"
detected-stack: [react, typescript]
auto_review: true          # 规格/计划批准后的子代理审查
auto_qa: true              # 质量门禁后的子代理 QA
independent_gate3: true    # 子代理代码质量审查（Gate 3）
command_prefix: false      # 将命令前缀为 sage:build、sage:fix 等。
isolation: branch          # branch | worktree — 并行工作如何隔离
```

所有开关默认为 `true`（除 `command_prefix` 和 `isolation`）。设置为 `false` 以禁用：

| 设置 | 控制什么 |
|---------|-----------------|
| `auto_review` | 批准后对规格、计划和 ADR 的子代理审查 |
| `auto_qa` | 质量门禁通过后的子代理代码验证 |
| `independent_gate3` | Gate 3 的子代理代码质量审查（回退到自我审查） |
| `command_prefix` | 将所有命令命名空间为 `sage:build`、`sage:fix` 等（通过 `--prefix` 标志设置） |
| `isolation` | `branch`（默认，顺序）或 `worktree`（并行会话）。参见[并行会话](#并行会话可选)。 |

## 多代理（可选）

对于独立审查能改变看法的非平凡工作，Sage
提供**可选的跨模型构建周期**。主机（Claude Code、
Opus）保持规划者角色并编排；外部 CLI 处理
对抗性审查和实现：

```
brief → spec → 外部 spec 审查（循环）→ plan → 外部 plan 审查
      → 外部实现 → 外部代码审查（循环）→ reflect
```

默认值：Codex CLI（`gpt-5.5`）审查规格/计划和代码；Kimi
CLI 实现。所有绑定位于一个你可以编辑的配置文件中：

```toml
# .sage/agents.toml — 用一行更改交换任何角色的工具
[roles.code_reviewer]
agent = "codex"
model = "gpt-5.5"
mode  = "read-only"
```

按项目安装（Python 3.11+，加上你绑定的任何 CLI）：

```bash
cd my-project
sage setup multi-agent          # 添加 /build-x、/review-spec、/review-plan、
                                # /implement、/review-code — 从不遮蔽 /build
sage setup multi-agent --remove # 干净卸载，用户编辑被备份
```

增强的周期重用 Sage 现有的 `/architect`、`/research`
和 `/design` 工作流，然后在上面叠加外部审查 +
外部实现。在 `sage update` 中幸存——你的
`.sage/agents.toml` 和 `.sage/prompts/` 永远不会被触及；框架
拥有的脚本和命令文件从模板刷新，带有漂移
检测（如果你在本地编辑过，有 `[K]eep | [R]eplace | [D]iff`）。

目前仅限 Claude Code v1。

**了解更多：**
- **[docs/multi-agent.md](docs/multi-agent.md)**——全面的用户
  指南（安装、配置、日常使用、自定义、故障排除）
- [runtime/multi-agent/README.md](runtime/multi-agent/README.md)——
  面向贡献者（模板布局、所有权划分、如何测试）
- `.sage/docs/multi-agent.md`（安装后）——协议契约、
  模式、集成点

## 并行会话（可选）

每个交付工作流在自己的分支上工作（`feat/<slug>`、
`fix/<slug>`、`arch/<slug>`），只有在你选择完成检查点的 `[M]` 时
才合并——从不自动合并。这为你提供了干净、
可审查、每次倡议一个 PR 的历史，开箱即用，
对于单个顺序会话无需额外步骤。

要**同时运行两个任务**——一个会话修复 bug，另一个
构建功能——仅有分支不够：同一目录中的两个 `claude`
会话共享一个工作树，会互相覆盖文件。
同时会话所需的隔离是
`git worktree`——每个会话一个目录。一个命令搞定：

```bash
sage worktree payment-retry          # 在 feat/payment-retry 分支上创建
                                     # ../<repo>-payment-retry，复制
                                     # 运行时，打印：cd … && claude
cd ../<repo>-payment-retry && claude  # 隔离的会话；/build 正常工作
```

在 `.sage/config.yaml` 中使用 `isolation: worktree` 选择加入，使
工作流自动提供此功能。如果你忘记并在同一检出
中打开第二个会话，Sage 会警告你（它不能悄悄地将正在运行的
会话移动到 worktree 中——这是启动时的操作）。

**了解更多：** **[docs/parallel-sessions.md](docs/parallel-sessions.md)**
——何时使用分支 vs worktree，完整的 `sage worktree`
参考，冲突守卫，以及跟踪 vs gitignore 的 `.sage/`
细节。

## 项目状态

当 Sage 在你的项目中运行时，它在 `.sage/` 中管理状态：

```
.sage/
├── config.yaml              # 项目配置 — 预设、技术栈、开关
├── decisions.md             # 仅追加的决策日志（从不编辑，从不摘要）
├── conventions.md           # 项目约定（由代码库扫描丰富）
├── docs/                    # 项目知识（分析、ADR、研究）
│   ├── decision-*.md        # 架构决策记录
│   ├── ux-audit-*.md        # UX 审计发现
│   ├── jtbd-*.md            # Jobs-to-be-Done 分析
│   └── reflect-*.md         # 带有学习成果的周期反思
├── work/                    # 每次倡议的交付物
│   └── YYYYMMDD-slug/
│       ├── brief.md         # 范围定义（中等+ 任务）
│       ├── spec.md          # 功能规格说明
│       ├── plan.md          # 带有任务的实现计划
│       ├── manifest.md      # 周期状态 + 交接上下文
│       ├── qa-report.md     # QA 测试结果（来自 /qa）
│       └── design-review.md # 设计审计发现（来自 /design-review）
└── gates/
    ├── gate-modes.yaml      # 每个工作流模式运行哪些门禁
    └── scripts/             # 确定性验证脚本
```

**产物即状态。** 没有代理摘要的 progress.md 或状态文件。
产物就是状态：spec.md 存在 = 规格阶段完成。
plan.md 存在 = 计划完成。文件存在是
二元的——代理无法幻觉一个文件的存在。

**decisions.md 是最新的在前。** 代理在标题后
前置条目——最近的上下文总是先被读取。当文件超过
约 200 行时，旧条目归档到 `decisions-{date}.md`。

## 平台

Sage 为许多代理生成流程文件，但并非每个平台都能运行
每一层。两个层级：

**第一类**——完整质量链（子代理审查 + 机械化的
spec-gate 钩子）和端到端 CI：

<!-- BEGIN GENERATED: platform-truth-table -->

<!-- 由 runtime/tools/gen_truth_table.py 从平台
     能力契约生成。不要手动编辑：当此块与契约不一致时，
     `gen_truth_table.py --check` 会使 CI 失败。 -->

| 平台 | 层级 | Veto | Post-tool | 子代理 | 技能 | 命令 | 合规性 |
|---|:--:|:--:|:--:|:--:|:--:|:--:|---|
| claude-code | **A** | 📝 | ✅ | ✅ | 📝 | ✅ | [2026-07-12](develop/conformance/reports/claude-code-2026-07-12.md) |
| generic | **C** | — | — | — | — | — | [2026-07-12](develop/conformance/reports/generic-2026-07-12.md) |
| antigravity *(社区)* | **C** | — | — | — | — | ✅ | [2026-07-12](develop/conformance/reports/antigravity-2026-07-12.md) |
| codex *(社区)* | **C** | — | — | — | — | ✅ | [2026-07-12](develop/conformance/reports/codex-2026-07-12.md) |
| gemini-cli *(社区)* | **C** | — | — | — | — | ✅ | [2026-07-12](develop/conformance/reports/gemini-cli-2026-07-12.md) |
| opencode *(社区)* | **A** | 📝 | 📝 | 📝 | — | ✅ | [2026-07-12](develop/conformance/reports/opencode-2026-07-12.md) |

✅ 已检查 · 📝 已证明（证据 + 过期时间）· — 不可用

**层级是推导的，而非声明的**——`A` = veto ∧ post-tool ∧ subagents；
`B` = veto ∧ context-injection；`C` = 仅 context-injection。

**`Veto` 是重要的列。** 它回答"钩子能否在编辑发生之前
阻止它？" 其他一切都是便利。
在它是 `—` 的地方，Sage 的规则是文本——v1.2.1 评估测量了一个
规则是文本的框架，发现行为差异为**零**。
这就是 Tier C 的含义，以唯一诚实的术语陈述。

契约：[`runtime/platforms/CONTRACT.md`](runtime/platforms/CONTRACT.md) ·
移植：[`docs/porting-sage.md`](docs/porting-sage.md)

<!-- END GENERATED: platform-truth-table -->

这里以前的表格是手写的。它为 Claude Code 写着"完整 — Task 工具 + spec-gate 钩子"，
为其他所有人提供一段文本，并链接
到 `generate-plugin.sh`——一个已经死亡且在多个发布版中损坏的脚本。

手写维护的*执行*声明表格是 1.2.0 之前错误的最
纯粹形式：一个声明，没有机制，在仓库中阅读最多的文件中。它
现在是生成的，来自经过检查的契约和带有日期的合规运行。
手动编辑它会使 CI 失败。

来自一个源的发布路径：

```
Sage Framework（真相来源）
    ├── generate-claude-code.sh   → CLAUDE.md + .claude/
    ├── generate-antigravity.sh   → GEMINI.md + .agent/
    ├── generate-codex.sh         → AGENTS.md + .codex/agents/
    ├── generate-opencode.sh      → AGENTS.md + .opencode/{commands,agents}/
    ├── generate-gemini-cli.sh    → GEMINI.md + .gemini/commands/
    └── generate-plugin.sh        → sage-plugin/（Claude Code 插件）
```

所有项目内路径共享相同的 `.sage/` 项目状态。可以同时安装
多个平台——Sage 检测它们并为每个平台
生成文件。AGENTS.md 在 Codex 和 Opencode 之间共享；
GEMINI.md 在 Antigravity 和 Gemini CLI 之间共享。

### 为特定平台安装

```bash
sage init                              # 检测现有平台；没有则询问
sage init --platform codex             # 明确：仅 Codex
sage init --platform codex,opencode    # 多个
sage init --platform all               # 所有 5 个平台
sage update                            # 使用持久化的列表重新生成
sage update --platform gemini-cli      # 在更新时覆盖
```

选定的平台持久化在 `.sage/config.yaml` 的
`platforms:` 下。`sage update` 读取此列表并为每个平台重新生成。

## 为什么 sage/ 目录位于你的项目中

Sage 将其框架源码复制到每个项目中。这是有意为之：

- **自包含。** 没有外部依赖。离线工作。
- **版本锁定。** 你的项目使用你安装的确切版本。
  不会有意外更新。在你准备好时升级。
- **可检查。** 阅读任何技能、工作流或能力。没有魔法。
  如果某些东西不工作，你可以看到它到底在做什么。
- **可移植。** 克隆仓库，一切都在那里。没有全局
  安装、没有 PATH 配置、没有包管理器。

如果你更喜欢受管理的安装，Claude Code 插件提供
相同的功能，无需项目内文件。

## 许可证

MIT
