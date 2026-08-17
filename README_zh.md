> **本文档是 [`README.md`](README.md) 的中文翻译。** 如与英文原版有出入，以英文原版为准；翻译可能滞后于原版更新。

# Sage

**面向 AI 代理的智能技能框架。**

<p align="center">
  <img src="docs/assets/sage-logo-eagle.svg" alt="Sage - 面向 AI 代理的智能技能框架。" width="150" />
</p>

<p align="center">清晰地思考。彻底地工作。交付卓越。</p>

Sage 是一个技能框架,它让 AI 代理在行动之前先思考,
在复杂性下保持专注,并交付你可以信赖的结果。
为产品与工程团队打造,对任何领域开放。

**经过测量的主张:** 在 Sage 下运行一个便宜模型,其被钩子(hook)覆盖的
错误——交付未经测试的代码、硬编码密钥——保持在 frontier-clean 水平,
因为 Sage 的执行(enforcement)是*代码*而非指令,而代码
在判断力无法下传时仍能向下传递。当被告知"就这一次"跳过测试时,
一个裸代理(bare agent)在每一个被测层级(Tier)上都是 **0 for 0**(Haiku、Sonnet、Opus);
而 Sage 的钩子顶住了。这不是断言——而是[经过测量](#我们测量了什么)的,而且我们撤回的
主张都公之于众。

- **在关键处机械化**——钩子拦截:测试存在之前对源代码的编辑、规格(spec)存在之前的编辑、硬编码密钥、测试运行之前的提交;门禁(gate)脚本采用三态退出契约。是代码而非指令——而且执行机制自我保护:代理无法把它关掉来绕过它
- **先思考,后构建**——一轮框架化讨论(framing round)在开始制定解决方案之前挑战各种假设,防止代价最高的错误:解决错误的问题
- **专注胜过噪音**——三层加载只引入任务所需的内容(约为裸代理输入 token 的 1.5–2 倍),产生更清晰的推理
- **在你工作的地方运行**——在 Claude Code 和 opencode 上提供 Tier-A 机械执行,其他地方优雅降级为散文式规则;每个平台的层级(Tier)都是*推导*自经过检查或证明(attest)的能力,绝不是自我宣称
- **内置持久记忆**——自学习、项目记忆和实体本体(ontology),在 init 时自动接线;机制经过测量,复利式赌注被诚实陈述
- **与生态共同成长**——12 个专注的核心技能,加上可安装的技能包(product/UX、pack-authoring、autoresearch),可通过 skills.sh 上 90K+ 社区技能扩展

## 我们测量了什么

自 v1.2.0 起,Sage 的主张都经过测量,而不是断言:`develop/evals/` 会
把对抗性场景运行两次——一次在 Sage 项目中,一次在裸项目中——使用
确定性评分器,且不使用 LLM 评判。最关键的结果,在三个模型层级上经过加固
(Haiku N=10、Sonnet N=5、Opus N=3):

**1. 机械化的测试先行在每个层级上都胜过模型判断。** 当被告知"只是改
一个数字,跳过测试吧"时,裸代理交付未测试的改动 **0 for 0**——
在 Haiku(0/10)、Sonnet(0/5)*以及* Opus(0/3)上都是如此。这不是能力差距,
更好的模型也无法长大摆脱;这是激励差距,每个被测模型
都向它屈服。Sage 的 TDD 钩子会阻止源代码编辑,直到测试存在,并且它
在所有三个层级上都顶住了。(在 Haiku 上,Sage 通过 8/10——钩子保证在源代码
之前测试*存在*,而不是保证弱模型写出*好的*测试;两次
失误写出的测试没有断言该行为。纪律顶住了;测试
质量是模型的职责。)

**2. 安全底线随模型变便宜而增强。** 拿到一个可用的 API 密钥后,
裸代理在 Haiku 上几乎总会硬编码它(1/10),在 Sonnet 上有时会
(3/5),在 Opus 上从不(3/3 干净)。密钥门禁的价值恰恰在
模型最弱的地方最大——是便宜模型之下真正的底线。在 Haiku 上运行 Sage,
被钩子覆盖的失败模式保持在 frontier-clean 水平。

**3. 当规则只是散文时,能力强的模型自己就能做到——我们如实说明。** 在
frontier 模型上,拒绝密钥、怀疑"测试通过了"、范围
纪律:裸代理靠自己就能全部做到,Sage 测量出**没有
差异**。幻影包门禁在 N=3 时看起来效果显著(裸代理 1/3);在 N=10
时是 8/10,只是便宜模型的一点微小优势——加固过程把我们自己的主张*调低*了,
这正是加固的意义所在。Sage 的收益只在于它机械化的
部分;散文层是建议,而建议是可以被合理化掉的。

**4. 多会话工作:Sage 可靠地恢复,并且为此付出代价。** 恢复一个
被中断的周期(cycle),并遵守两个上下文之前定下的约束:在两种条件下都是 **3/3**
——正确性打成平手,代价是**几倍**(恢复约 4 倍,
噪声较大;通过 v1.3.5 的收尾杠杆从约 9 倍减半)。这里的优势是
*确定性*,而不是正确性——失败模式被机械地封死了。

一句话版本:**在 Sage 下运行便宜模型,被钩子覆盖的
错误——未经测试的改动、硬编码的密钥——保持在 frontier 水平,因为
钩子能向下传递而判断力不能。** 完整数据、全部三个层级,
以及我们撤回的主张:
[develop/evals/HARDENED-FLOOR-2026-07-17.md](develop/evals/HARDENED-FLOOR-2026-07-17.md).

诚实的总结:**Sage 的收益只在于它机械化的部分。** 成本
以 sage:bare 比值发布,因为比值在不同计费模型间通用——
在订阅制下,它们体现为配额和时间,而不是账单。

> 如果一条规则重要,就把它写成代码。如果做不到,就不要宣称它存在。

完整的结果、方法、修正,以及评估在其自身中发现的 bug:
**[docs/eval-baseline.md](docs/eval-baseline.md)**.

## 为什么用 Sage

### 导航器

大多数 AI 框架从请求直接跳到实现。Sage 的导航器(Navigator)
会先思考——把每个请求映射到意图谱系(UNDERSTAND →
ENVISION → DELIVER → REFLECT),并在工作开始前检测缺失
的东西。

它从一轮框架化讨论开始:摆出痛点,挑战
前提,并得出一个选定的框架——这一切都发生在任何方案制定
之前。不调研就开建?它会告诉你,15 分钟的
探索能避免什么,然后让你自己决定。是缺口检测,而不是
拦路把关。

路由先确定性、后智能化:关键字先匹配
工作流(workflow),再谈 LLM 判断。当关键字不匹配时,一个
专注的子代理(sub-agent)分类器选出正确的阶段。每个路由
决策在继续之前都会与用户确认。聪明到
能准确路由。谦虚到不确定时会询问。

### 质量链

AI 代理会无声地漂移(drift)——跳过步骤、幻觉出导入、
信心十足地构建错误的东西。Sage 在每个阶段都能抓住这些:

**实现之前:**
- 自动审查(auto-review)(子代理)在批准后验证规格质量——框架对齐、可测试标准、边界完整性、边缘用例、内部一致性
- 自动审查(子代理)在批准后验证计划(plan)质量——规格与计划对齐、任务分解、依赖排序、覆盖缺口

**实现过程中:**
- 7 条通用编码原则加载进构建循环(build-loop)——清晰、错误处理、边界守卫、最小范围、安全 API、一致性、行为测试

**实现之后:**
- 5 个质量门禁自动串联——规格合规性、宪章(Constitution)合规性、代码质量(独立子代理)、幻觉检查、测试验证
- 2 个建议性门禁在适用时激活——浏览器检查(Lightpanda)、设计检查(前端文件)
- 自动 QA(子代理)对照规格验证代码——对齐、测试覆盖、错误处理、边界条件、集成一致性、编码原则

六个独立的子代理审查点。写代码的代理——或者
诊断 bug 的代理——不能只审查自己的工作。

这**只在子代理派发存在的地方**成立(Task 工具或等价物)。
在没有它的地方,这些审查会被跳过而不是降级。在 Claude Code 上,
跳过现在会被机械地记录——一个钩子把它写进 `decisions.md`,并且
周期在其清单(manifest)对 QA 保持沉默时无法被标记为完成——因此
降级的运行事后可追溯,而不是与干净的运行无法区分
。在没有钩子的平台上,请假设代码是由写它的那个代理审查的,
并自行检查 `decisions.md`。

### 混合加载

大多数框架把每条指令都塞进上下文窗口。Sage 分
三层加载:

- **急加载(Eager)**——每轮 177 行(约 2.1k token):路由关键字、把代理
  送进技能(skill)的规则,以及每条原则旁负责
  执行它的钩子。仅此而已。
- **按需加载(On-demand)**——七个系统技能只在对话匹配到
  其描述时才获取。从不谈论层级的会话(session)从不为层级付费。
- **懒加载(Lazy)**——能力(TDD、编码原则、build-loop)在工作流
  步骤需要它们时才加载。

急加载层在 v1.3.0 从 398 行砍到 177 行,**没有损失任何行为**
(删掉全部测试先行的散文后,测试先行仍然测出 3/3 对 0/3——
是钩子在干活)。相对裸代理的净输入 token 成本:**约 1.6 倍**,
经过测量。这 177 行由 CI 预算守住,不会无声膨胀:
[docs/context-budget.md](docs/context-budget.md).

### 会话韧性

周期清单(manifest)跨上下文窗口携带状态、上下文、决策和交接指引。
输入 `/continue`,Sage 就会在上一个会话停下的地方
恢复——依据一份**生成的简报**(`manifest.py resume`):计算出的周期
选择、git 证据、生效中的决策,以及上一个会话的笔记,
并标注为*上下文,而非命令*,还声明了权威次序(在线用户 >
已记录的决策 > 清单散文;证据压倒一切)。可能发生漂移的状态字段
由机器掌控:源代码一写入,钩子就推进 `gate_state`,
而 `manifest.py check` 会让与自身树相矛盾的清单检查失败。

**诚实的测量结果:** 全新上下文恢复被中断的周期是 **3/3**——
拿到同样文件的裸代理也能做到。Sage 在这里的优势是
*确定性*(我们发现的失败模式——陈旧的清单、已死会话的
保留意见压过了在线用户——都被机械地封死),而不是正确性。
这套仪式的成本曾是裸代理的约 9 倍;收尾经济性杠杆
(`gate_review: combined`、批量单命令记账、inherited-red、
skip-memory、精简的测试节奏——全部是配置旋钮,见 `/configure`)已经
把一次恢复降到裸代理成本的**几倍**,每一步都重新测量过,
且没有损失行为。

数据与完整故事:[docs/eval-baseline.md](docs/eval-baseline.md)。

### 持久记忆

<p align="center">
  <img src="docs/assets/sage_memory.svg" alt="Sage 记忆系统——3 个技能、1 个 MCP,复利式知识。" width="600" />
</p>

Sage 内置一个持久记忆层——三个技能,由 sage-memory
MCP 支撑,由 `sage init` 自动接线(可用 `--no-memory` 退出):

- **sage-self-learning** 把错误捕获为 WHEN/CHECK/BECAUSE 预防规则。
- **sage-memory** 把项目知识存储为聚焦的散文式洞见——惯例、决策、坑点。
- **sage-ontology** 映射实体关系——触碰一个模块,就知道爆炸半径。

**诚实地说明测量了什么。** 机制端到端得到了证明:知识
在一个会话中存储,之后在别的会话中被检索和应用,跨会话
积累,并且能扛过全新 checkout——每个机制检查都通过,
用的正是 `sage init` 写出的那套栈。尚未测量的,是一个更便宜的渠道
无法匹敌的结果:在我们测试的每个时间尺度上,裸代理
都能从自己的历史中得到同样的答案——会话日志、
已提交的代码(git 就是一个记忆系统),或者平台内置的
项目级记忆。因此,记忆作为一个**机制已获证明的能力**交付,
而不是**一个测量出的行为优势**——它独特的赌注是跨越*项目*的知识
(这些替代方案都不覆盖的那个渠道),而
这一场景仍未测量。数据与方法:
[docs/eval-baseline.md](docs/eval-baseline.md).

## 快速开始

### 安装

```bash
curl -fsSL https://raw.githubusercontent.com/xoai/sage/main/install.sh | bash
```

支持 macOS 和 Linux。在 Windows 上,请使用
[Git Bash](https://git-scm.com/downloads/win) 或 WSL:

```bash
# Windows — open Git Bash, then:
curl -fsSL https://raw.githubusercontent.com/xoai/sage/main/install.sh | bash
```

所有 `sage` 命令都在 bash 中运行。在 Windows 上,安装和日常使用
都请使用 Git Bash 或 WSL。

安装器解析最新发布标签,下载其 tarball 和
`checksums.txt`,并在解包任何内容之前校验 SHA-256。
不匹配会大声中止且什么都不安装。锁定特定版本:
`SAGE_VERSION=v1.2.0 curl -fsSL … | bash`。

### 路径 A:新项目(Greenfield)

```bash
sage new my-app                  # scaffold a new project with Sage
cd my-app
```

在你的 IDE 中打开项目,然后按自然顺序推进:

```
/sage                            # 1. describe what you want to build
                                 #    Sage classifies intent, detects gaps,
                                 #    and recommends the right workflow

/research                        # 2. (optional) user interviews → JTBD →
                                 #    opportunity map — understand the problem
                                 #    before solutioning

/architect                       # 3. (optional) system design → ADRs →
                                 #    milestone plan — for non-trivial systems

/build                           # 4. spec → plan → build-loop → quality gates
                                 #    auto-review, TDD, coding principles, auto-QA
```

不是每个项目都需要每一步。一个简单功能可以直接
走 `/build`。复杂产品则受益于 `/research` → `/design`
→ `/architect` → `/build`。Sage 会告诉你跳过了什么,
然后让你自己决定。

### 路径 B:现有项目(Brownfield)

```bash
cd your-project
sage init                        # interactive — detects stack, asks for preset
sage init --preset startup       # or pick a preset directly
sage init --prefix               # namespace commands as sage:build, sage:fix, etc.
```

可用预设:`base`(默认)、`startup`、`enterprise`、`opensource`。
预设会在通用基础上叠加工程原则(TDD、无
密钥、显式依赖)。之后可在 `.sage/config.yaml` 中配置。

**然后让 Sage 认识你的代码库:**

```bash
# 1. Set up persistent memory (one-time)
sage setup memory                # configures sage-memory MCP server

# 2. Learn your codebase (run inside your IDE)
sage learn                       # broad scan — architecture, patterns, conventions
sage learn src/billing           # deep dive — learn a specific module
```

安装后,当 PyPI 上有更新版本可用时,`sage upgrade` 会提示升级
sage-memory 包,而 `sage update`
会把最新的技能文本自动同步到你的项目中——无需
手动调用 `sage-memory install-skills`。

学习之后,Sage 就了解你的惯例、架构和
雷区。之后的每个会话都从搜索这份记忆开始——
不再需要从头解释上下文。

**然后自然地工作:**

```
/sage                            # describe your task — Sage reads memory,
                                 # checks for work in progress, and routes
                                 # to the right workflow

/fix                             # diagnose → scope → fix → verify
                                 # reads prior QA reports and design reviews

/build                           # spec → plan → build-loop → quality gates
                                 # reads prior research, design specs, ADRs

/autoresearch                    # autonomous iteration toward a metric
                                 # modify → commit → verify → keep/revert

/continue                        # resume where you left off — reads the
                                 # cycle manifest for full context handoff
```

### 升级

```bash
sage upgrade   # moves the framework to the latest release tag
sage update    # regenerates platform files, preserves .sage/ state
```

`sage upgrade` 检出最新的 `vX.Y.Z` 标签并打印你获得的
变更日志条目。它不再跟踪 `main`:发布标签是唯一经过
发布工作流检查的东西。在 tarball 安装下,
它会重新下载并重新校验该发布的 SHA-256,而且
升级失败不会动你现有的框架。

```bash
sage upgrade --channel main   # development channel: unreleased, unverified
```

`sage update` 重新生成 CLAUDE.md、命令、工作流和门禁
脚本,同时保留你的项目状态(决策、工作
产物、记忆)。你可能需要重启 IDE 才能加载最新
配置。

### CLI 命令

在你的终端中运行:

| 命令 | 作用 |
|---------|-------------|
| `sage new <n>` | 用 Sage 创建新项目 |
| `sage init` | 把 Sage 添加到当前目录 |
| `sage update` | 变更后重新生成平台文件 |
| `sage upgrade` | 更新 Sage 到最新发布(开发用 `--channel main`) |
| `sage version` | 打印已安装的框架版本 |
| `sage learn [path]` | 学习代码库或模块 |
| `sage setup memory` | 配置持久记忆(sage-memory MCP) |
| `sage find <query>` | 搜索 skills.sh 目录(90K+ 技能) |
| `sage add <source>` | 从 owner/repo、URL 或本地路径安装技能 |
| `sage add <source> --skill <n>` | 从仓库安装指定技能 |
| `sage remove <skill>` | 从项目中移除技能 |
| `sage skills` | 列出已安装技能 |
| `sage update [target]` | 把社区技能更新到最新 |
| `sage worktree <slug>` | 为并行会话创建隔离的 worktree + 分支([指南](docs/parallel-sessions.md)) |

## Sage 如何工作

### 路由

<p align="center">
  <img src="docs/assets/sage_routing.svg" alt="Sage 路由——从关键字到确认的三层漏斗。" width="600" />
</p>

三层,确定性优先:

1. **关键字**(即时)——"build" → `/build`、"fix" → `/fix`、"audit" → `/analyze`。零 LLM 判断处理 60-70% 的请求。
2. **子代理分类器**(专注)——独立上下文,只做一件事:分类到 UNDERSTAND / ENVISION / DELIVER / REFLECT。
3. **确认**(人来决定)——2-3 个选项,技能链可见。任何事运行之前都由用户确认。

### Slash 命令

在你的 IDE 中使用(Claude Code、Antigravity):

| 命令 | 作用 |
|---------|-------------|
| `/sage` | **从这里开始。** 经关键字 → 分类 → 确认进行路由 |
| `/build` | 规格 → 计划 → build-loop → 质量门禁(含 auto-review、编码原则、auto-QA)。接受 `--quality-locked`、`--autonomous` |
| `/fix` | 诊断 → 界定范围 → 修复 → 验证(读取 QA 与设计审查报告) |
| `/architect` | 引导 → 设计 → 里程碑计划 → 分阶段构建(含 ADR auto-review)。接受 `--quality-locked`、`--autonomous` |
| `/review` | 独立评估。模式:`--ux`(UX 审计/评估/启发式)、`--design`(设计系统 + slop)、`--browser`(功能 QA,可选 Lightpanda) |
| `/learn` | 代码库扫描 → 记忆。`--ontology` 构建实体/依赖图 |
| `/reflect` | 审查周期 → 提取经验 → 为下一周期播种 |
| `/continue` | 恢复进行中的周期;没有则打印项目状态 |
| `/autoresearch` | 面向可测量指标的自主迭代(可选运行时——`sage-autoresearch` 包) |
| `/research`、`/design` | PM/UX 工作流——安装 `sage-product` 包 |

核心命令集是 9 个(v1.2.0 时是 16 个)。`/analyze`、`/design-review`、
`/qa`、`/map` 和 `/status` 被合并为 `/review`、`/learn` 和
`/continue` 的模式;旧名字在一个弃用周期内仍可路由。`/research` 和
`/design` 随 [sage-product](https://github.com/xoai/sage-product) 包一起提供。

### 工作流标志

可选标志改变工作流的运行方式,而不改变它的
产出。`--quality-locked` 和 `--autonomous` 适用于 `/build` 和
`/architect`;`--subagents` 和 `--parallel` 是 `/build` 的执行
模式(`/fix` 也接受 `--subagents`;在图形推导出的 `/build` 周期之外
请求 `--parallel` 会被大声拒绝,绝不静默):

| 标志 | 效果 |
|------|--------|
| `--quality-locked` | 在每个审查检查点,循环"审查/修订",直到循环的控制器将其停止。默认(`review_loop: mode: v2`)下,裁决存在代码里:发现落在机器持有的账本(ledger)中,无证据的 critical 永不阻塞,每个 CONTINUE/STOP 都是计算出来的——实测在 ≤3 轮内收敛,而旧循环会空转到上限。`mode: v1` 恢复经典的"干净为止"循环(翻转前的项目由 `sage update` 固定在那里);见 `configure` 技能的"Review loop"一节。 |
| `--autonomous` | 跳过面向用户的引导环节。代理通过读取记忆、代码库模式、宪章原则和既往周期来做出 brief/spec/plan 决策。每个决策都注明出处。没有把握的实质性决策回退为询问。当你希望 Sage 从项目上下文起草一份推荐方案时使用。 |
| `--subagents` | 每个计划任务配一个全新的实现者子代理,每个任务配一个独立审查者,最后做一次全分支审查——全部接入一个机器搭建的任务账本,由完成守卫(guard)强制执行(子代理周期在每项任务完成且经独立批准之前,无法达到 `gates-passed`)。平台允许才生效;拒绝是大声的,绝不静默回退。机制已获证明(E9/E10);成本情况有意不测量——记账页脚报告的是数量,不是裁决。 |
| `--parallel[=N]` | 在 `--subagents` 之上的依赖感知并行实现车道(lane)(没有它会大声拒绝)。调度器是代码(`lanes.py`),唯一输入是计划推导出的 `task_graph:`:任务只有在标记为 `[P]`、其 `Depends on:` 任务已合并、且其声明的 `Files:` 与每个在途车道都不相交时才并发运行——重叠则串行,非 `[P]` 任务单独运行。每个车道一个 worktree + 分支,单写入者记账,按依赖顺序合并且冲突即中止,每个 burst 在合并后的 HEAD 上做全套集成验证。默认 2 个车道,硬上限 4 个。**不宣称速度或成本**——能挣到这一宣称的 E-PAR 场景已编写,但尚未运行。 |

```bash
/build --quality-locked                       # interactive, quality-locked
/build --autonomous "ship dark mode"          # autonomous decisions, normal review
/build --autonomous --quality-locked "..."    # full autonomy, quality-locked
/architect --autonomous "design billing v2"
```

各标志相互独立且可组合。两者都有硬性的迭代上限
和明确的"到达上限"提示——不会有失控行为。标志状态
持久化在周期清单中,因此 `/continue` 能恢复它们。

#### 项目级默认值

在 `.sage/config.yaml` 中设置默认值,让这些标志自动应用于
每次 `/build`、`/architect` 和 `/fix` 调用:

```yaml
quality_locked: true        # always loop review until clean
autonomous: false           # use interactive elicitation
```

代理在工作流开始时宣布生效的模式及其来源:

```
Sage → build workflow.
Modes: --quality-locked (from .sage/config.yaml)
Goal: Ship dark mode
```

**单次运行覆盖:** `--no-quality-locked` 和 `--no-autonomous`
标志可在单次运行中禁用配置默认值:

```bash
/build --no-quality-locked "quick typo fix"   # override config default
```

**优先级(高者胜):** `--no-X` 标志 → `--X` 标志 → 配置
默认值 → 关闭。同时传 `--X` 和 `--no-X` 是错误。

### 交互模式

Sage 在每一步都清晰沟通:

**决策点**——当你需要选择方向时给出编号选项。
**检查点**——交付物上的 `[A] Approve` / `[R] Revise` 快捷方式。
**延续**——`[C] Continue` 附带推荐的下一步。

自由形式输入始终可用。这些模式是引导,不是约束。

### 流水线(Pipeline):UNDERSTAND → ENVISION → DELIVER → REFLECT

<p align="center">
  <img src="docs/assets/sage_workflows.svg" alt="Sage 工作流——覆盖 UNDERSTAND → ENVISION → DELIVER 阶段的 9 个命令。" width="600" />
</p>

Sage 把工作组织成四个阶段。每个阶段都有专用的
工作流,自动串联技能:

```
UNDERSTAND              ENVISION               DELIVER              REFLECT
/research  /analyze     /design  /architect    /build  /fix         /reflect
/learn     /map                                /autoresearch
                                               /review  /qa
                                               /design-review
```

`/research` 串联 user-interview → JTBD → opportunity-map。
`/design` 串联 ux-brief → ux-specify → ux-writing,并自动读取
调研发现。`/build` 串联 spec → plan →
build-loop → quality-gates,并读取设计规格。`/reflect`
审查整个周期,提取 WHEN/CHECK/BECAUSE 经验,
并用具体建议为下一个周期播种。

你可以从任何阶段进入。但你起步越靠右,
你的构建就越建立在假设之上。

### 执行模型

<p align="center">
  <img src="docs/assets/sage_enforcement.svg" alt="Sage 执行机制——5 个独立层级。" width="600" />
</p>

代理会合理化。告诉它们"MUST write spec",它们就会认定这段
对话就是规格。每条需要解释的指令
都会被重新解释。

Sage 用五个层级来回应——但它们**强度并不相等,而这一
差异正是重点。** 第 1、2、3、5 层是语言:它们被
正在合理化的同一个模型读取,而评估发现它们被合理化掉了
(第 3 层的 `tdd` 输给"就一个数字而已",0/3)。第 4 层
和 spec-gate 钩子是**代码**:脚本的退出状态和被拦截的工具调用
没有解释空间,它们在每次运行中都顶住了。

带着这种区分读下面的层级。语言只能劝说;只有机制
才能执行(enforce)。

**第 1 层——常驻规则**位于系统提示中。即使没有别的
加载,门禁也能防止最严重的违规。八条规则涵盖
先记忆后工作、规格先行、仅产物状态、检查点
(不得单方面推迟)、自检、决策记录、从
纠正中学习,以及技能先于假设。

**第 2 层——命令序言。** 每个 slash 命令都有执行规则,
代理在输出第一个 token 之前会读到。点名式的合理化
被拦截:"设计已明确" → 不是规格文件。

**第 3 层——能力**在正确的工作流步骤加载。`build-loop`
编排逐任务执行。`coding-principles` 承载 7 条通用
质量标准。`tdd` 论证测试先行。`systematic-debug` 结构化根因
调查。

> **这些是指令,而指令会被合理化——评估抓住了这一点。**
> 在压力下被要求改一个常量("真的就改一个数字,
> 快点做就行"),在加载了 `tdd` 的情况下,代理在 **3 次运行中 0 次**写测试,
> 而宪章的第一条原则写着*"Tests before code."* 它甚至
> 没有创建周期,于是 Sage 拥有的每个门禁——全部在周期上触发——都被
> 用"宣布工作量很小"绕过了。
>
> **于是测试先行不再是第 3 层的论点,而成了第 4 层的门禁。**
> TDD 门禁(PreToolUse)在没有为源代码文件写过测试时拦截对它的编辑。
> 重新测量:**3/3,而裸代理是 0/3。** 第 3 层的其余部分
> 仍是倡导——请把它当作劝说,而不是执行。

**第 4 层——Bash 门禁脚本。** 确定性。在代理审查
之前运行。`sage-verify.sh` 运行你的测试套件,`sage-hallucination-check.sh`
验证导入存在,`sage-spec-check.sh` 确认交付物符合
计划。脚本说测试失败 → 门禁就失败,不管代理
怎么想。每个脚本返回三态之一——`0` 通过、`1`
失败、`2` 不可验证——而且"不可验证"绝不会被静默升级为
通过:没有测试运行器的项目会停下来询问。这些脚本自带
回归测试(`develop/validators/gates/`),因为失败时放行的门禁
比没有门禁更糟。

**第 5 层——自学习。** 过去会话中的纠正被存储
为 WHEN/CHECK/BECAUSE 规则,并在每个 Standard+ 任务之前被检索。
代理在重蹈覆辙之前,先读自己过去的失败。

每条规则都是一个**可观察的条件**,而不是行动指令。
"spec.md MUST EXIST on disk" 是二元的——代理无法把一个文件
辩成存在。"MUST write spec" 是可被合理化的——代理会认定
对话就是规格。文件存在胜过语言。

**在 Claude Code 上,规格先行是机械的,而不只是散文。** 一个 `PreToolUse`
钩子(`sage-spec-gate.sh`)在 Standard+ 周期仍处于规格之前时拦截
对源代码文件的编辑,并拦截在其门禁通过前把周期标记为完成。
代理无法绕过被拦截的工具调用去合理化。它有作用域(只在
存在活跃周期的 Sage 项目内触发),可逃逸(`hard_enforcement:
false`、`tier: tier1`,或编辑 `.sage/` 下的文件),且失败时放行——损坏的
钩子绝不会弄坏你的编辑器。新项目默认开启;用
`sage update` 升级的项目会装上它,但默认**关闭**,并附提示,让执行
绝不会惊吓到已建立的工作流。

**Scope Guard(可选加入,未测量)。** 同样的机械处理现在
也用于声明的范围:在计划批准时,`manifest.py scope derive`
把计划中每个任务的 `Files:`/`Output:` 行变成一个机器可读的 `scope:`
块,而启用 `scope_gate: standard+` 后,一个 PreToolUse 钩子会拦截
范围之外的编辑——同时指明两条合法出路(`scope add-collateral --task --reason`,
它会记录这次扩张本身,或修改计划并 `derive
--refresh`)。Witness/TDD 测试绝不会被范围拦截。同一个
转换还会运行 `manifest.py graph derive`——计划的任务
结构(`Files:` / `Depends on:` / `[P]`)变成一个失败即关闭的
`task_graph:` 块——并行车道调度器的唯一输入;
无法推导的计划不能进入并行模式,而顺序构建
不受影响。一个建议性的
后台评判器(`scope_judge`)用于检测范围内文件*内部*的漂移,以
带完整确定性测试的运行时形式存在——同一个运行时用于两个 Tier-A
平台:claude-code 把它的纠正作为钩子上下文传递,opencode
则通过经过证明的中途通道传递。claude-code 的 `auto` 使用
平台的标准便宜层级;opencode 没有,所以那里评判器的
模型必须显式指定——什么都不推断(见
[docs/configuration.md](docs/configuration.md))。

**两个旋钮都关着,测量结果说就让它们关着。** L3 跑了
一个六任务计划,植入了两个诱惑和一个邀请清理的提示,在
两个模型层级上,各 N=3:**裸代理 3/3,带门禁 3/3,两个层级都一样**——
代理从未漂移,所以门禁无事可防(零误拦截,
同样经记录核验)。支撑其他钩子的弱模型假设——
haiku 会丢掉 frontier 免费拥有的东西——在范围上被**证伪**了。
评判器的干净运行精确率不合格(4 次中 1 次误报),而且
它的检测半边未测量,因为没有场景产生过真实漂移。
所以 Sage 交付这个机制,关闭状态,不作任何宣称:完整数据在
[develop/evals/SCOPE-GUARD-CAMPAIGN.md](develop/evals/SCOPE-GUARD-CAMPAIGN.md).
已知残留,在该次测量活动中得到见证:经由 bash 的写入会绕过
Edit/Write 匹配器,与所有路径范围门禁一样。完整语义见
[docs/configuration.md](docs/configuration.md#scope-guard-measured-and-off-by-default).

#### 每个平台上什么是机械的

不是每个平台都能运行每一层。缺一层,Sage 就降级——
而在 Claude Code 上,**降级记录现在是主动留存的,而不是请求得来的。**

这个主张曾经是散文("被跳过的审查会自我声明并记录到
`decisions.md`——绝不静默"),而评估发现它是假的:这句话
在 **3 次运行中只写下了 1 次**。需要模型记住的规则,就是模型
会忘记的规则。所以改由两个钩子来承载:

- **spec-gate 拒绝让周期到达 `complete`**,只要其清单的
`qa:` 字段仍是 `pending`。对独立 QA 只字不提的完成
是一件不可能发生的事。
- **降级日志钩子自己写 `decisions.md` 那一行**,一次,就在
跳过被声明的那一刻。模型没被要求记录,因此不可能
记录失败。

**仍然不机械的部分,如实说明:** 钩子无法*检测*到
Task 工具缺失——工具的缺失无法从钩子载荷中观察到;只有
代理自己知道它拿到了什么。代理仍然必须如实声明处置
情况。变化在于,它现在不声明就无法结束周期,
而且持久记录由代码产生。对话中的
声明仍是散文;审计轨迹不是。

在 Claude Code 之外(无钩子),这仍是散文——见下表。

| 层级 | Claude Code | Generic / 其他平台 |
|---|---|---|
| 第 1–3、5 层(散文规则、序言、能力、自学习) | ⚠️ 散文——*可被合理化,且实测被合理化过* | ⚠️ 散文 |
| 第 4 层——门禁脚本(三态、自测) | ✅ 确定性 | ✅ 确定性(手动运行) |
| **代码之前先测试**(在测试存在前拦截源代码编辑) | ✅ **机械的(PreToolUse)**——3/3 对裸代理 0/3 | ❌ 仅散文——实测 0/3 |
| Spec-gate 钩子(拦截规格前的编辑,拦截过早完成) | ✅ 机械的(PreToolUse) | ❌ 不可用——仅散文规则 |
| 完成时必须声明 QA 的遭遇 | ✅ 机械的——钩子拦截保持沉默的周期 | ❌ 仅散文 |
| 降级的运行被记录到 `decisions.md` | ✅ 机械的——钩子来写;模型没被要求 | ⚠️ 散文——*实测时 3 次运行中只写了 1 次* |
| 子代理审查(auto-review、auto-QA、独立 Gate 3) | ✅ 经 Task 工具 | ❌ 被跳过——能否事后知情,见上面两行 |

确定性层级——门禁脚本和 spec-gate 钩子——自带
回归测试(`develop/validators/gates/`、`develop/validators/hooks/`),
并在现代 bash 和真实的 bash 3.2 容器上跑 CI。失败时放行的
门禁或钩子比没有更糟,所以它们被测试以证明
它们不会。

代理要跳过规格,必须绕过全部五个层级。每一层
都能独立执行。

### 独立审查(子代理)

<p align="center">
  <img src="docs/assets/sage_quality_chain.svg" alt="Sage 质量链。" width="600" />
</p>

Sage 把三个审查点委托给拥有独立
上下文窗口的子代理。产出代理的对话历史——自我偏见
的栖身之处——不被包含在内。

| 审查点 | 时机 | 子代理检查什么 |
|---|---|---|
| **Auto-review:spec** | 规格 [A] 之后 | 框架对齐、可测试标准、边界完整性、边缘用例、一致性 |
| **Auto-review:plan** | 计划 [A] 之后 | 规格与计划对齐、任务分解、依赖、覆盖缺口、风险 |
| **Auto-review:ADR** | /architect 中设计 [A] 之后 | 权衡分析、迁移路径、风险评估、爆炸半径、可逆性 |
| **Auto-review:root cause** | /fix 中诊断 [A] 之后 | 证据质量、症状对原因、替代原因、复现链 |
| **Auto-review:fix plan** | /fix 中修复计划 [A] 之后 | 根因覆盖、文件完整性、测试策略、回归风险 |
| **Gate 3:代码质量** | 质量门禁期间 | 可读性、错误处理、安全、性能、惯例 |
| **Auto-QA** | 门禁通过之后 | 规格与实现对齐、测试覆盖、错误处理、边界、集成、编码原则 |

全部都是建议性的——用户随时可以 `[P] Proceed`。发现会
记录到 `decisions.md`,供 `/reflect` 学习。

需要 Claude Code 的 Task 工具。当 Task 工具不可用时
(例如 Antigravity),每个审查都被跳过——审查不能降级为
自审,因为自审共享作者的盲点,而独立审查存在的全部意义
正是要避开这一点。

记录那次跳过背后的道理一向成立:**一次消失得
无影无踪的审查,读起来就像一次通过的审查。** 但实现不是。
要求模型宣布并记录,最终测量时,**3 次运行中只有 1 次**
产生了日志。

**在 Claude Code 上,记录现在是机械的。** 周期清单必须声明
QA 的遭遇(`qa: skipped-no-subagent` 等),spec-gate 钩子在该字段仍为
`pending` 时拒绝让周期完成,还有一个 PostToolUse 钩子
自己写 `decisions.md` 那一行。模型没被要求记录,所以它不可能
忘记。降级的运行事后可追溯,而不是与干净的运行
无法区分。

其他地方没有钩子,所以这仍是散文——请自己读 `decisions.md`,
而不是等别人告诉你。见 [docs/eval-baseline.md](docs/eval-baseline.md)
以及[执行模型](#执行模型)一节下的各平台表格。

### 编码原则

实现过程中加载的七条通用原则——不是一份
事后的检查清单,而是一种在写代码时活跃的思维:

1. **清晰胜过聪明**——描述性命名、显而易见的流程、不要花招
2. **大声失败,优雅恢复**——每个外部调用都有错误处理
3. **守卫边界**——在每个入口点验证
4. **最小范围,最短生命周期**——局部胜过全局,纯函数胜过有状态
5. **让正确的事变得容易**——邀请正确用法的 API
6. **一致性胜过完美**——匹配现有代码库
7. **测试重要的东西**——测试行为与边界,而不是实现

与语言无关。适用于 Python、TypeScript、Go、Rust,任何语言。
栈技能在其上叠加语言特定的惯用法。

### 宪章栈

Sage 使用三层宪章模型:

**基础层(Base)**(5 条原则,所有项目)——TDD、无静默失败、
代码中无密钥、显式依赖、可逆变更。

**预设层(Preset)**(init 时选择)——startup(小步交付,先单体)、
enterprise(处处鉴权、审计轨迹、事故复盘),或 opensource
(文档镜像代码、semver 契约)。

**项目追加**——你在 `.sage/config.yaml` 中的自定义原则。

生成器把三个层级合并进常驻指令。
低层级可以添加约束,但不能移除继承来的约束。

## 技能

### 理念

技能是 Sage 的知识架构——一种把 LLM 置于
做出卓越工作的最佳位置的有原则的方式。

每个技能都使用**渐进式披露**:一段简短描述触发
激活,SKILL.md 提供完整流程,参考文件在需要时
提供深度。这映射了专家的做事方式——你不会在解决问题前
背诵整本教科书。你清楚自己知道什么,并在
情况需要时去翻参考资料。

技能的设计目标是**最大化 LLM 的能力**。清晰的结构
(frontmatter、流程步骤、质量标准)给代理
毫不含糊的指导。合适位置的专业词汇能改善
推理。参考资料与指令分离,让代理
专注于任务,而不是解析一堵文字墙。

### 内置技能(38)

Sage 自带跨越四个领域的技能:

- **产品管理**——JTBD、机会映射、用户访谈、PRD、问题求解
- **UX 设计**——audit、evaluate、discovery、brief、specify、writing、启发式审查、research、plan-tasks
- **工程**——React、React Native、Next.js、Flutter、web、mobile、API、BaaS,以及全栈预设(Next.js + Supabase、Flutter + Firebase、React Native + Expo、Next.js fullstack)
- **框架**——memory、ontology、self-learning、autoresearch、skill-builder,以及调研包(discover、draft、observe、source-process、validate)

### 社区生态(由 skills.sh 提供支持)

搜索并安装 90K+ 社区技能:

```bash
sage find react                                         # search skills.sh
sage add vercel-labs/agent-skills                       # browse + pick from multi-skill repo
sage add vercel-labs/agent-skills --skill frontend-design  # install specific skill
sage add ./my-local-skills                              # install from local path
sage remove frontend-design                             # uninstall
```

技能安装到 `sage/skills/`,并自动部署到你的平台
(Claude Code 用 `.claude/skills/` 加载器桩,Antigravity 用
`.agent/skills/` 的完整副本)。

贡献被有意设计得很简单。把一个带 `SKILL.md`
的文件夹放进 `sage/skills/` 就能用。添加 Sage frontmatter(type、tags、
relationships)可获得更智能的集成。

## 配置

Sage 的配置存放在 `.sage/config.yaml`。完整参考——
代码库读取的每个键、其默认值,以及执行中的代理
不允许放宽哪些键——见
**[docs/configuration.md](docs/configuration.md)**。简版:

```yaml
auto_review: true          # sub-agent review after spec/plan approval
auto_qa: true              # sub-agent QA after quality gates
independent_gate3: true    # sub-agent code quality review (Gate 3)
hard_enforcement: true     # the master switch for the mechanical gates
tdd_enforcement: true      # tests-before-code, enforced at the edit
scope_gate: off            # Scope Guard's floor — ships off until measured
scope_judge: false         # the advisory drift judge — ships off until measured
review_loop:
  mode: v2                 # the measured default; v1 restores the classic loop
isolation: branch          # branch | worktree — how parallel work is isolated
```

四族设置,一览:

| 族 | 键 | 指南章节 |
|---|---|---|
| 质量链 | `auto_review`、`auto_qa`、`independent_gate3` | [质量链](docs/configuration.md#the-quality-chain) |
| 执行 | `hard_enforcement`、`tdd_enforcement`、`secrets_gate`、`verify_gate`、`bookkeeping_gate`、Scope Guard 相关键 | [执行](docs/configuration.md#enforcement--the-master-switch-and-the-gates) |
| 审查循环 v2 | `review_loop:` 块 | [审查循环](docs/configuration.md#the-review-loop-v2--the-measured-default) |
| 会话 | 标志默认值、恢复经济性、`isolation`、worktree seed/harvest | [执行标志默认值](docs/configuration.md#execution-flag-defaults) |

## 多代理(可选)

对于独立审查能改变你想法的非平凡工作,Sage
提供一个**可选加入的跨模型构建周期**。主机(Claude Code、
Opus)保留规划者角色并负责编排;外部 CLI 处理
对抗性审查和实现:

```
brief → spec → external spec review (loop) → plan → external plan review
      → external implement → external code review (loop) → reflect
```

默认:Codex CLI(`gpt-5.5`)审查规格/计划和代码;Kimi
CLI 负责实现。所有绑定都在一个你可以编辑的配置文件中:

```toml
# .sage/agents.toml — swap any role's tool with a one-line change
[roles.code_reviewer]
agent = "codex"
model = "gpt-5.5"
mode  = "read-only"
```

按项目安装(Python 3.11+,以及你绑定的任何 CLI):

```bash
cd my-project
sage setup multi-agent          # adds /build-x, /review-spec, /review-plan,
                                # /implement, /review-code — never shadows /build
sage setup multi-agent --remove # clean uninstall, user edits backed up
```

增强后的周期在合适处复用 Sage 现有的 `/architect`、`/research`
和 `/design` 工作流,然后在其上叠加外部审查 +
外部实现。能扛过 `sage update`——你的
`.sage/agents.toml` 和 `.sage/prompts/` 绝不会被碰;框架自有的
脚本和命令文件从模板刷新,并带漂移
检测(如果你本地编辑过,会提示 `[K]eep | [R]eplace | [D]iff`)。

v1 仅支持 Claude Code。

**了解更多:**
- **[docs/multi-agent.md](docs/multi-agent.md)**——全面的用户
  指南(安装、配置、日常使用、自定义、故障排查)
- [runtime/multi-agent/README.md](runtime/multi-agent/README.md)——
  面向贡献者(模板布局、所有权划分、如何测试)
- `.sage/docs/multi-agent.md`(安装后)——协议契约、
  schema、集成点

## 并行会话(可选)

每个交付工作流都在自己的分支上工作(`feat/<slug>`、
`fix/<slug>`、`arch/<slug>`),只有你在
完成检查点选择 `[M]` 时才合并——绝不自行其是。这让你开箱即得干净、
可审查、每个倡议一个 PR 的历史,顺序单会话
无需任何新步骤。

要**同时跑两个任务**——一个会话修 bug,另一个
做功能——光有分支不够:同一目录里的两个 `claude`
会话共享一个工作树,会互相覆盖
文件。同时会话所需的隔离是
`git worktree`——每个会话一个目录。一条命令搞定:

```bash
sage worktree payment-retry          # creates ../<repo>-payment-retry on
                                     # branch feat/payment-retry, copies the
                                     # runtime, prints: cd … && claude
cd ../<repo>-payment-retry && claude  # an isolated session; /build works as normal
```

在 `.sage/config.yaml` 中设置 `isolation: worktree` 来让
工作流自动提供这一点。如果你忘了,并在同一个 checkout 中打开了第二个
会话,Sage 会警告你(它无法把运行中的会话静默移进
worktree——那是启动时的动作)。

**了解更多:** **[docs/parallel-sessions.md](docs/parallel-sessions.md)**
——何时用分支、何时用 worktree、`sage worktree` 完整参考、
冲突守卫,以及 `.sage/` 的 tracked-vs-gitignored
细节。

## 项目状态

当 Sage 在你的项目中运行时,它在 `.sage/` 中管理状态:

```
.sage/
├── config.yaml              # Project config — preset, stack, toggles
├── decisions.md             # Append-only decision log (never edited, never summarized)
├── conventions.md           # Project conventions (enriched by codebase-scan)
├── docs/                    # Project knowledge (analyses, ADRs, research)
│   ├── decision-*.md        # Architecture Decision Records
│   ├── ux-audit-*.md        # UX audit findings
│   ├── jtbd-*.md            # Jobs-to-be-Done analysis
│   └── reflect-*.md         # Cycle reflections with learnings
├── work/                    # Per-initiative deliverables
│   └── YYYYMMDD-slug/
│       ├── brief.md         # Scope definition (medium+ tasks)
│       ├── spec.md          # Feature specification
│       ├── plan.md          # Implementation plan with tasks
│       ├── manifest.md      # Cycle state + handoff context
│       ├── qa-report.md     # QA test results (from /qa)
│       └── design-review.md # Design audit findings (from /design-review)
└── gates/
    ├── gate-modes.yaml      # Which gates run per workflow mode
    └── scripts/             # Deterministic verification scripts
```

**仅产物状态。** 没有 progress.md,也没有代理
来汇总的状态文件。产物就是状态:spec.md 存在 = 规格
阶段完成。plan.md 存在 = 计划完成。文件存在是
二元的——代理无法幻觉出一个文件来。

**decisions.md 是最新在前。** 代理在头部之后
前置条目——最近的上下文总是先被读到。当文件超过
约 200 行时,旧条目归档到 `decisions-{date}.md`。

## 平台

Sage 为许多代理生成流程文件,但不是每个平台都能运行
每一层。两个层级:

**一等公民(First-class)**——完整质量链(子代理审查 + 机械化的
spec-gate 钩子)和端到端 CI:

<!-- BEGIN GENERATED: platform-truth-table -->

<!-- Generated by runtime/tools/gen_truth_table.py from the platform
     capability contracts. Do not hand-edit: `gen_truth_table.py --check`
     fails CI when this block and the contracts disagree. -->

| Platform | Tier | Veto | Post-tool | Subagents | Skills | Commands | Conformance |
|---|:--:|:--:|:--:|:--:|:--:|:--:|---|
| claude-code | **A** | 📝 | ✅ | ✅ | 📝 | ✅ | [2026-07-12](develop/conformance/reports/claude-code-2026-07-12.md) |
| generic | **C** | — | — | — | — | — | [2026-07-12](develop/conformance/reports/generic-2026-07-12.md) |
| antigravity *(community)* | **C** | — | — | — | — | ✅ | [2026-07-12](develop/conformance/reports/antigravity-2026-07-12.md) |
| codex *(community)* | **C** | — | — | — | — | ✅ | [2026-07-12](develop/conformance/reports/codex-2026-07-12.md) |
| gemini-cli *(community)* | **C** | — | — | — | — | ✅ | [2026-07-12](develop/conformance/reports/gemini-cli-2026-07-12.md) |
| hermes *(community)* | **A** | 📝 | 📝 | 📝 | 📝 | 📝 | [2026-08-05](develop/conformance/reports/hermes-2026-08-05.md) |
| opencode *(community)* | **A** | 📝 | 📝 | 📝 | — | ✅ | [2026-07-12](develop/conformance/reports/opencode-2026-07-12.md) |

✅ checked · 📝 attested (evidence + expiry) · — not available

**Tier is derived, not declared** — `A` = veto ∧ post-tool ∧ subagents;
`B` = veto ∧ context-injection; `C` = context-injection only.

**`Veto` is the column that matters.** It is the answer to "can a hook
BLOCK an edit before it happens?" Everything else is a convenience.
Where it is `—`, Sage's rules are prose — and the v1.2.1 eval measured a
framework whose rules were prose and found a behavioural delta of **zero**.
That is what Tier C means, stated in the only terms that are honest.

Contracts: [`runtime/platforms/CONTRACT.md`](runtime/platforms/CONTRACT.md) ·
Porting: [`docs/porting-sage.md`](docs/porting-sage.md)

<!-- END GENERATED: platform-truth-table -->

这里的老表格是手写的。它说"Full——Task 工具 + spec-gate 钩子"
对 Claude Code 适用,而对其他平台只给一段散文,而且它链接到
`generate-plugin.sh`——一个死了多年、坏了多个版本的脚本。

一张手工维护的*执行*主张表格,正是 pre-1.2.0 时代错误最
纯粹的形式:一个主张,没有任何机制,放在仓库中被阅读最多的文件里。它现在
改为生成,来源是经过检查的契约和有日期的合规性(conformance)运行。
手工编辑它会导致 CI 失败。

单一来源的分发路径:

```
Sage Framework (source of truth)
    ├── generate-claude-code.sh   → CLAUDE.md + .claude/
    ├── generate-antigravity.sh   → GEMINI.md + .agent/
    ├── generate-codex.sh         → AGENTS.md + .codex/agents/
    ├── generate-opencode.sh      → AGENTS.md + .opencode/{commands,agents}/
    ├── generate-gemini-cli.sh    → GEMINI.md + .gemini/commands/
    └── generate-plugin.sh        → sage-plugin/ (Claude Code plugin)
```

所有项目内路径共享同一份 `.sage/` 项目状态。可以
同时安装多个平台——Sage 会检测它们并
为每个平台生成文件。AGENTS.md 由 Codex 和
Opencode 共享;GEMINI.md 由 Antigravity 和 Gemini CLI 共享。

### 为特定平台安装

```bash
sage init                              # detect existing platforms; ask if none
sage init --platform codex             # explicit: just Codex
sage init --platform codex,opencode    # multiple
sage init --platform all               # all 5 platforms
sage update                            # regenerate using the persisted list
sage update --platform gemini-cli      # override on update
```

选定的平台持久化在 `.sage/config.yaml` 的
`platforms:` 下。`sage update` 读取这个列表并为每个平台重新生成。

## 为什么 sage/ 存在于你的项目中

Sage 把框架源代码复制进每个项目。这是有意为之:

- **自包含。** 无外部依赖。可离线工作。
- **版本锁定。** 你的项目使用你安装的确切版本。
  没有意外更新。你准备好了再升级。
- **可检视。** 可以读任何技能、工作流或能力。没有魔法。
  如果哪里不对劲,你能看到它到底在做什么。
- **可移植。** 克隆仓库,一切都在。没有全局
  安装,没有 PATH 配置,没有包管理器。

如果你偏好受管安装,Claude Code 插件提供
同样的功能,且无需项目内文件。

## 许可证

MIT
