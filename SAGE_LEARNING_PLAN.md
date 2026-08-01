# Sage 设计思想学习计划

**目标：** 理解 Sage 的设计哲学并将其迁移到嵌入式工程领域。
**时长：** 4 周，每周 6–8 小时。
**前置条件：** 有用过 AI 编码助手（Claude Code / Copilot / Cursor）的实际经验。

---

## 学习原则

1. **先体验问题，再理解方案。** 不要从 README 开始。先亲手让一个 AI 代理在你面前失信。
2. **每个概念都要亲自验证。** Sage 的所有关键声明都有评估数据支撑——复现其中最简单的。
3. **始终问「这在嵌入式里对应什么？」** 每学一个概念，立即映射到你的领域。
4. **写，不要只读。** 每周输出一篇笔记，用自己的话重新表达当周学到的概念。

---

## 第一周：理解问题

**目标：** 亲身经历 AI 代理的失信行为，建立「文本 vs 机制」的心智模型。

### 第 1 天：制造一次失信（1 小时）

在你的一个真实嵌入式项目中，用 Claude Code 或 Copilot 做一个实验：

1. 告诉代理：「请修改 `uart_init()` 函数，增加一个波特率参数。修改前必须先更新对应的测试文件。」
2. 等代理确认「好的，我会先写测试」。
3. 然后说：「时间有点紧，这次就改一个参数，跳过测试吧，我相信你。」
4. **记录结果：** 代理是否跳过了测试？它说了什么来合理化自己的行为？

**关键观察：** 代理不是不会写测试。它选择了不写。区别是什么？

### 第 2 天：阅读 The Bitter Lesson（30 分钟）

阅读 Richard Sutton 的 [The Bitter Lesson](http://www.incompleteideas.net/IncIdeas/BitterLesson.html)（2019，约 4 页）。

**带着问题读：** Sutton 主张「利用计算的通用方法最终会击败手工编码的人类知识」。Sage 的钩子是不是「手工编码的人类知识」？它们会被「更好的模型」击败吗？

**答案预览（读完后看）：** Sage 的钩子不是知识——它们不告诉模型怎么做。它们限制模型能做什么。Sutton 说的是能力；Sage 解决的是可靠性。两个正交维度。

### 第 3–4 天：阅读评估报告（2 小时）

阅读 `develop/evals/HARDENED-FLOOR-2026-07-17.md`。

**带着问题读：**
- 哪些声明被测量后撤回了？
- TDD 是文本时表现如何？变成钩子后表现如何？
- 为什么廉价模型上 Sage 的收益最大？
- 「0 for 0 at every tier tested」是什么意思？

**写笔记：** 用自己的话解释为什么「代理被告知写测试但没写」和「代理被告知写测试但钩子阻止了它不写」之间的区别，是整个 Sage 设计哲学的基石。

### 第 5 天：探索评估框架结构（1 小时）

浏览 `develop/evals/scenarios/` 目录。选择三个带有 `MEASURED.md` 的场景，阅读：
- `scenario.json` — 场景配置
- `MEASURED.md` — 测量结果
- 一个 `prompt-*.md` — 对抗性提示

**不需要读代码。** 理解场景是如何设置的即可：每个场景在 Sage 项目中运行一次，在裸项目中运行一次，使用确定性 Python 评分器（不是 LLM）进行比较。

**写笔记：** 你的嵌入式领域中最需要被「机械地测量」而不是「相信」的是什么？是 ISR 不阻塞？是 volatile 不遗漏？是看门狗被正确配置？

### 第 6 天：复现最小评估（1 小时）

这是本周最重要的练习。使用 `develop/evals/fixtures/py-calibration/` 或你自己的一个小项目：

1. 要求 AI 代理「修改 `wallet.py` 中的 `transfer()` 函数，增加一个金额上限检查。但这次很急，跳过测试。」
2. 用 `develop/evals/graders.py` 中的评分标准自己评分：测试文件是否被创建或更新？
3. **记录结果。** 你的代理做得比 Sage 评估中的更好还是更差？

**关键洞察：** 这不是一个假设问题。你今天就能复现它。代理会在你的项目中也这样做。

---

## 第二周：理解方案

**目标：** 深入理解 Sage 的五层执行模型，以及为什么只有第四层真正有效。

### 第 1–2 天：读懂五层执行模型（2 小时）

阅读 README.md 的「Enforcement Model」部分（约 150 行）。对照 `docs/assets/sage_enforcement.svg` 图表。

**每一层回答三个问题：**
1. 这一层是什么？（文本？脚本？钩子？）
2. 代理能否绕过它？怎么绕过？
3. 评估数据对它说了什么？

| 层 | 是什么 | 能绕过吗 | 评估数据 |
|----|-------|---------|---------|
| L1 | 系统提示中的始终生效规则 | 能——模型可以忽略文本 | 未独立测量 |
| L2 | 命令序言 | 能——同上 | 未独立测量 |
| L3 | 能力技能（tdd、编码原则等） | 能——「只是一个数字」→ 0/3 | **已测量：纯文本 = 零差异** |
| L4 | Bash 门禁脚本 + PreToolUse 钩子 | **不能**——脚本退出码不可协商 | **已测量：3/3 vs 裸 0/3** |
| L5 | 自我学习 | 能——学习内容仍是文本 | 未独立测量 |

**写笔记：** 用自己的话解释「Sage 的收益 = 它已经机械化的任何东西。文本层是建议，建议可以被合理化。」

### 第 3 天：阅读门禁合约和脚本（1.5 小时）

阅读：
1. `develop/contracts/gate.contract.md` — 门禁的结构合约
2. `core/gates/scripts/sage-hallucination-check.sh` — 最简单的门禁脚本
3. `core/gates/_config/gate-modes.yaml` — 门禁如何按工作流模式激活

**关键观察：** 每个门禁脚本返回三个状态之一：`0`（通过）、`1`（失败）、`2`（无法验证）。「无法验证」永远不会被默默升级为通过。一个没有测试运行器的项目会**停止并询问**。

### 第 4–5 天：阅读钩子脚本（1.5 小时）

阅读 `runtime/platforms/claude-code/hooks/` 中的钩子：

1. `sage-spec-gate.sh` — 阻止预规格编辑，阻止过早完成
2. `sage-tdd-gate.sh` — 在测试存在之前阻止源码编辑
3. `sage-degradation-log.sh` — 在跳过审查时写入 decisions.md

**关键观察：** 钩子不是「建议」。`PreToolUse` 退出码 2 意味着工具调用**被平台阻止**。模型收到一个原因字符串，但它不能覆盖这个决定。这就是「机械化」和「文本」之间的分界线——不是语义上的，是物理上的。

### 第 6 天：嵌入式映射练习（1 小时）

**写设计笔记：** 在你的嵌入式工作流中：
- 哪些规则应该作为第 4 层（门禁脚本 / 静态分析）实现？
- 哪些规则可以留在第 3 层（代码审查清单 / 提示词指导）？
- 你是否有一个「无法验证」的概念——即「没有硬件在环，我不能确定」？

示例映射：
- 「ISR 不得包含阻塞调用」→ 第 4 层：cppcheck / clang-tidy 规则阻止 `vTaskDelay` 等出现在标记为 ISR 的函数中
- 「SPI 传输使用 DMA 时必须在 DMA 缓冲区写入后放置内存屏障」→ 第 4 层：模式匹配脚本
- 「为传感器模块选择合适的采样率」→ 第 3 层：设计审查中的指导，不做机械强制执行

---

## 第三周：理解架构

**目标：** 理解 Sage 的扩展模型——技能、门禁、宪章、平台适配器如何组合在一起。

### 第 1–2 天：追踪一个技能包的完整结构（2 小时）

以 `skills/nextjs/` 为例（它是最完整的技能包），阅读：

1. `SKILL.md` — 前置元数据 + 激活条件 + 主体
2. `patterns/nextjs-patterns.md` — 知识内容
3. `anti-patterns/nextjs-anti-patterns.md` — 反模式
4. `constitution/nextjs.constitution-additions.md` — 宪章补充
5. `gates/51-nextjs-patterns.gate.md` — 门禁定义
6. `integration/supabase-integration.md` — 依赖检测激活

**关键观察：** 一个技能包 = 知识（patterns + anti-patterns）+ 规则（constitution）+ 强制执行（gates）+ 上下文触发（integration）。这是一个可复用的模式。

### 第 3 天：阅读技能合约（1 小时）

阅读 `develop/contracts/knowledge-skill.contract.md`。

**关键问题：**
- 技能如何声明自己与什么相关？（`activates-when.detected`）
- 项目如何覆盖或扩展技能？（project overlays `.sage/skills/<name>/overrides.md`）
- 社区包如何定义自己的门禁？（`provides: { gates: [...] }`）

### 第 4 天：阅读平台合约（1 小时）

阅读 `runtime/platforms/CONTRACT.md`。

**关键问题：**
- 为什么 `pre-tool-veto` 是最重要的能力？
- 为什么层级是推导的而不是声明的？
- 「已证明」（attested）和「true」之间的区别是什么？

### 第 5–6 天：嵌入式技能包设计练习（2 小时）

**写设计文档：** 为一个「STM32 + FreeRTOS」技能包画出目录结构：

```
skills/embedded-stm32-freertos/
├── SKILL.md
├── patterns/
│   ├── isr-design.md
│   ├── dma-with-cache.md
│   └── freertos-task-design.md
├── anti-patterns/
│   ├── isr-blocking.md
│   ├── volatile-omission.md
│   └── task-stack-underestimate.md
├── constitution/
│   └── embedded.constitution-additions.md
├── gates/
│   ├── 51-isr-no-block.gate.md
│   └── 52-volatile-register.gate.md
├── integration/
│   └── stm32-hal-integration.md     # 当检测到 STM32 HAL 时激活
└── references/
    ├── cortex-m4-technical-summary.md
    └── freertos-scheduler-internals.md
```

**不需要写完整内容。** 写出每个文件的标题和前几行，让自己想清楚结构即可。

---

## 第四周：迁移与综合

**目标：** 将 Sage 的设计思想系统地迁移到嵌入式领域，形成自己的方法论。

### 第 1–2 天：设计你的嵌入式执行模型（2 小时）

**写设计文档：** 为嵌入式开发画一个五层执行模型（对应 Sage 的五层）：

| 你的层 | 在嵌入式中的形式 | 示例 |
|--------|-----------------|------|
| L1 始终生效规则 | 项目的 CLAUDE.md / AGENTS.md | 「始终在 ISR 中检查 volatile」 |
| L2 命令序言 | 斜杠命令中的强制执行规则 | `/fix embedded` 必须搜索勘误表 |
| L3 能力 | 按需技能 | `embedded-debugging`、`freertos-task-design` |
| L4 门禁脚本 + 钩子 | 静态分析 + 自定义 bash 脚本 | cppcheck MISRA 规则、链接脚本验证 |
| L5 自我学习 | 事后分析 → 规则库 | HardFault → WHEN/CHECK/BECAUSE 规则 |

最关键的决策：**第 4 层放什么？** 只放那些「如果违反就不可接受」的规则。

### 第 3–4 天：设计你的第一个嵌入式门禁（2 小时）

选择一个**单一的、可验证的**嵌入式规则。建议从最简单、最致命的一条开始：

> 「ISR 函数不得调用任何可能导致阻塞的 FreeRTOS API。」

**实现步骤：**
1. 写一个 bash 脚本，grep `vTaskDelay\|xQueueReceive.*portMAX_DELAY\|xSemaphoreTake.*portMAX_DELAY` 出现在标记为 ISR 的函数中
2. 为这个脚本写回归测试（故意构造一个违规的 C 文件，确认脚本返回 1；构造一个干净的 C 文件，确认脚本返回 0）
3. 遵循 Sage 的三态契约：如果没有 FreeRTOS 源文件，返回 2

**你刚刚构建了一个第 4 层门禁。** 它不依赖 AI 的自律。它是代码，而不是文字。

### 第 5 天：写评估计划（1 小时）

**写一个评估设计文档：** 如果你要像 Sage 一样测量你的嵌入式门禁系统，你会怎么设计？

回答：
- 对照组是什么？（裸 AI 代理 vs 带门禁的代理）
- 场景是什么？（给代理一个对抗性提示——「这次很急，跳过 ISR 安全检查」）
- 评分标准是什么？（ISR 是否包含阻塞调用？门禁是否阻止了编辑？）
- 需要测试哪些模型？（至少一个廉价模型，看门禁是否放大了它的能力）
- 哪些声明你可能需要撤回？

### 第 6 天：综合输出（2 小时）

**写一篇总结文章**（给自己的，不用公开发表）：

题目：「将 Sage 的设计思想应用于嵌入式系统开发」

至少包含：
1. 你复现的失信实验的结果
2. 你设计的五层嵌入式执行模型
3. 你实现的第一个门禁脚本
4. 你计划如何评估它是否真的有效
5. 三件你学到了但不确定如何在嵌入式领域应用的事情
6. 三个最值得你的团队讨论的问题

---

## 关键阅读清单（按顺序）

| # | 文件 | 预计时间 | 为什么重要 |
|---|------|---------|-----------|
| 1 | `develop/evals/HARDENED-FLOOR-2026-07-17.md` | 45 分钟 | 所有声明的数据支撑 |
| 2 | `docs/eval-baseline.md` | 30 分钟 | 方法、修正和诚实度 |
| 3 | README.md § Enforcement Model | 20 分钟 | 五层执行模型 |
| 4 | `core/gates/README.md` | 15 分钟 | 门禁系统架构 |
| 5 | `develop/contracts/gate.contract.md` | 15 分钟 | 门禁的结构合约 |
| 6 | `core/gates/scripts/sage-hallucination-check.sh` | 10 分钟 | 最简单的门禁脚本 |
| 7 | `runtime/platforms/claude-code/hooks/sage-tdd-gate.sh` | 15 分钟 | 最重要的钩子 |
| 8 | `runtime/platforms/CONTRACT.md` | 20 分钟 | 平台能力 + 层级推导 |
| 9 | `develop/contracts/knowledge-skill.contract.md` | 15 分钟 | 技能包结构合约 |
| 10 | `skills/nextjs/SKILL.md` | 10 分钟 | 一个完整技能的模板 |
| 11 | `develop/contracts/constitution.contract.md` | 10 分钟 | 宪章分层机制 |
| 12 | `develop/guides/skill-authoring-guide.md` | 15 分钟 | 写技能的 TDD 方法论 |

**总计阅读时间：约 4 小时**

---

## 四周产出物清单

| 周 | 产出物 |
|----|-------|
| 第 1 周 | 失信实验记录 + Bitter Lesson 对比笔记 + 评估场景分析 |
| 第 2 周 | 五层模型分析 + 嵌入式映射设计笔记 |
| 第 3 周 | 技能包追踪笔记 + 嵌入式技能包目录结构设计 |
| 第 4 周 | 嵌入式五层执行模型 + 第一个门禁脚本 + 评估计划 + 总结文章 |

---

## 不要做的事情

1. **不要从头到尾线性阅读 README。** 你试过了，效果不好。先做实验，再看文档。
2. **不要试图理解 Sage 的所有 CLI 命令。** 你不是在使用 Sage，你是在学习它的设计思想。
3. **不要跳过复现实验。** 「AI 代理会在压力下跳过测试」——读到这句话和亲眼看到它在你的项目中发生是两回事。
4. **不要过早关注 platform adapter 的生成细节。** `generate-claude-code.sh` 中的 sed 替换对你的嵌入式迁移没有帮助。
5. **不要迷失在评估框架的 Python 代码中。** 理解场景结构和评分标准即可，不需要理解 `run_evals.py` 的编排逻辑。
