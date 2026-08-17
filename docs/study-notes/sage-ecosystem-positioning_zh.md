# sage 在 Agent Harness 生态中的位置:分层、邻居与战略后果

> **本文档是一份原创中文研究记录。** 它回答一个问题:sage 技能框架在 Agent Harness 生态里占据哪个生态位——它的层、它的邻居、以及这个位置带来的战略后果。本文是底座选型系列的综合定位文档,与 [enterprise-agent-feasibility_zh.md](enterprise-agent-feasibility_zh.md)(总体可行性)、[opencode-sage-analysis_zh.md](opencode-sage-analysis_zh.md)(已测底座结论)、[deepseek-harness-sage-analysis_zh.md](deepseek-harness-sage-analysis_zh.md)(理论候选辨析)、[deepseek-harness-sage-framework-route_zh.md](deepseek-harness-sage-framework-route_zh.md)(路线设计)的关系:那些文档回答「选哪个底座、怎么挂载」,本文回答「sage 站在生态的哪里,以及那个位置意味着什么」。证据三档同前:**源码已验证 / 文档声称(外部调研 2026-08-17)/ 待 spike 验证**。

**一句话结论:sage 是 Agent Harness 生态的「质量/控制面」(quality/control plane)——不做底座、不做模型、不做 UI,做的是「纪律的可移植、可测量、机械化」;它位于底座层与工作层之间的 L1.5,是一个目前没有邻居同时占据的位置。**

## 1. 分层图:sage 在哪个层

```
L0  模型层        DeepSeek / Anthropic / OpenAI / …      ← 智力与价格的战场
─────────────────────────────────────────────────────────
L1  底座层        Claude Code · opencode · Kilo · dsh    ← Agent Harness:
     (harness)    Cline 家族 · gemini-cli · hermes …       运行 agent loop、
                                                            调模型、给工具、给钩子
─────────────────────────────────────────────────────────
L1.5 纪律层      ★ sage                                   ← 本文的主题
─────────────────────────────────────────────────────────
L2  工作层        产品工程、企业工作流、交付物              ← 价值兑现处
```

sage 在 **L1 与 L2 之间**:它不跑 agent loop、不调模型、没有自己的 UI——它是一个**横跨多个 L1 的执法/质量控制面**。这解释了「sage 技能框架」这个名称容易引起的误会:sage 不是「底座候选」,底座候选是 Kilo、opencode、dsh;sage 是底座**之上**的一层,和它们不是竞争关系(第 4 节展开)。

> **备注(Agent Harness)**:直译「代理挽具」,行业里指运行 agent 的宿主程序——负责模型调用循环、工具执行、上下文管理的那层软件(CC、opencode、Kilo、dsh 都是)。「底座」是本文系列对它的中文称呼。

## 2. 生态位定义:三条件的交集

sage 的生态位由三个条件同时成立定义,三者缺一即掉出该位置:

| 条件 | 内容 | 出处 |
|---|---|---|
| **机械执法** | 规则是代码不是指令——门禁在 `pre-tool` 拦截编辑/密钥/未经测试的改动,agent 无法自行关掉 | [README.md](../../README.md)「Mechanical where it counts」;三档模型 0-for-0 妥协的对照评测(源码已验证) |
| **跨底座可移植** | one brain, many wires:决策逻辑单源,平台适配器翻译宿主方言 | [CONTRACT.md](../../runtime/platforms/CONTRACT.md)、[sage-plugin.js](../../runtime/platforms/community/opencode/setup/sage-plugin.js)(源码已验证) |
| **主张被测量** | measured, not asserted:对抗性场景 + 确定性打分器、无 LLM 裁判;公开回撤过自己的 claim | [eval-baseline.md](../eval-baseline.md)、[HARDENED-FLOOR-2026-07-17.md](../../develop/evals/HARDENED-FLOOR-2026-07-17.md)(源码已验证) |

第三条是 sage 与「prompt 工程类技能包」的本质区别:技能包的卖点是内容,sage 的卖点是**诚实的测量**。第 3 节会看到,四类邻居各自最多占两条。

## 3. 四类邻居:都差一层

| 邻居 | 位置 | 与 sage 的差别 |
|---|---|---|
| 平台原生钩子(CC hooks、opencode 插件、Cline hooks) | 单一 L1 内部 | 不跨平台,且本身没有纪律内容——它们是 sage 的**建材**,不是同类 |
| 技能合集(skills.sh 生态、awesome-claude-skills) | 纯 prose 层 | sage 自己的评测结论:prose 可被模型理性化掉(「就改一个数字,跳过测试」场景三档模型 0-for-0 妥协)——sage 恰好把它们降级为「建议层」,自己主打机械层 |
| 护栏产品(LLM guardrails 一类) | 模型输出侧,绑定 L0 | 拦 token 输出,不拦工作流纪律;sage 拦的是「编辑前无测试」「硬编码密钥」这类**工具行为** |
| 评测框架 | 只测不拦 | sage 内建评测(develop/evals),但评测只是它的证据装置,不是产品本体 |

三条件交集目前无邻居:原生钩子有机械无跨底座无测量;技能合集有跨底座无机械无测量;护栏有机械有测量但绑 L0;评测框架有测量无拦截。**sage 独占的交叉点是「机械 ∧ 跨底座 ∧ 被测量」三者的同时成立。**

## 4. 三个战略后果

### 4.1 sage 与所有 L1 是共生关系,不是竞争关系

这解释了底座选型系列对话的形状:Kilo、dsh、opencode 的讨论全部收敛到「sage 能否挂载」,而不是「sage vs 它们」。harness 拼能力面与模型接入,sage 拼纪律向下传导——「便宜模型 + sage = 前沿级的钩子覆盖失败率」(HARDENED-FLOOR 的核心结论:安全地板随模型变便宜而变强)。**任何 L1 变强(更多钩子、更稳契约),sage 变强;任何 L1 想补纪律短板,反而需要 sage 这类层。** 直接推论:做底座的人与做 sage 的人不是对手,是上下游。

### 4.2 sage 真正的 API 是「宿主钩子能力」,生态位绑定在 L1 的契约质量上

Tier 公式(`A = pre-tool-veto ∧ post-tool-events ∧ subagent-dispatch`)是 sage 对外部世界的接口。选哪个 L1,决定 sage 在你手里是 Tier A、Tier B 还是 prose fallback。**sage 的价值不是它自己的代码量,是它把每个宿主的执法能力换算成诚实的层级。** 这就是底座选型如此承重的原因:它直接决定 L1.5 层以什么形态落地——opencode 上是已测的机械层(attested),Kilo 上是待探针的未知数(fork 不继承),dsh 上是理论最全的空白(预览期)。

### 4.3 护城河是「信任资产」,且这是唯一能跨底座转移的东西

评测结论(0-for-0、安全地板)、CONTRACT 的诚实分级、适配器套件的字节级 parity、公开回撤过的 claim——这套信任资产在 CC 上挣到,在 opencode 上通过重探针部分继承,在 Kilo/dsh 上**不继承**(必须重挣)。这解释了三个衍生结论:

- 换底座 = 信任资产清零重挣——这是「新造 dsh 原生框架(路线 B)证据归零」的致命根因(见 [deepseek-harness-sage-framework-route_zh.md](deepseek-harness-sage-framework-route_zh.md));
- 「先移植后新造(先 A 后 B)」之所以自洽,正因为 A 先把信任资产在 dsh 上重新挣到手,再把测量装置交给 B;
- 这个生态位的进入壁垒不是代码,是**测量成本与诚实记录**——任何后来者都可以抄门禁逻辑,但抄不走 0-for-0 的评测档案和「公开回撤过什么 claim」的记录。

## 5. 与底座选型系列的关系

| 文档 | 回答的问题 | 状态 |
|---|---|---|
| [enterprise-agent-feasibility_zh.md](enterprise-agent-feasibility_zh.md) | 企业专属 Agent 总体可行性(Pi 底座路径) | 底座结论已被 opencode 文档取代 |
| [openpi-sage-analysis_zh.md](openpi-sage-analysis_zh.md) | OpenPi 单项目辨析 | 候选之一 |
| [opencode-sage-analysis_zh.md](opencode-sage-analysis_zh.md) | **唯一已测路径**:opencode Tier A 契约与执法适配器 | 现役结论 |
| [deepseek-harness-sage-analysis_zh.md](deepseek-harness-sage-analysis_zh.md) | dsh 理论候选辨析 | 待 spike |
| [deepseek-harness-sage-framework-route_zh.md](deepseek-harness-sage-framework-route_zh.md) | 在 dsh 上构建纪律层的路线与顺序 | 待 spike 结果 |
| 本文 | sage 在生态中的位置与战略后果 | 综合定位 |

一句话总结整个系列:**底座选型选的不是「谁的功能多」,而是「哪个 L1 能让 sage 的信任资产以最低的重挣成本落地」——L1 越多越碎片,L1.5 的位置越值钱;L1 契约越稳定,这个位置的持有成本越低。**

## 6. 备注(生僻概念)

- **control plane / 控制面**:与 data plane(数据面)相对的系统架构概念。数据面是实际干活的路径(agent 的模型调用与工具执行),控制面是决定「什么可以做、什么不可以」的策略层。sage 在 L1.5 扮演的是控制面角色;
- **生态位(niche)**:生态学术语借用到商业/技术生态:一个物种/产品在生态系统中占据的、不与竞争者直接重叠的位置。本文用它强调「sage 的邻居都差一层」;
- **信任资产**:由诚实记录积累的声誉资本——评测档案、契约分级、公开回撤。特点:难挣、易损、不能复制只能重挣;
- **harness / 底座**:见第 1 节备注;
- **Tier**:见 [deepseek-harness-sage-analysis_zh.md](deepseek-harness-sage-analysis_zh.md) 第 9 节备注(A/B/C 三档执法层级)。

## Sources

- sage 侧:[README.md](../../README.md)、[eval-baseline.md](../eval-baseline.md)、[CONTRACT.md](../../runtime/platforms/CONTRACT.md)、[HARDENED-FLOOR-2026-07-17.md](../../develop/evals/HARDENED-FLOOR-2026-07-17.md)
- 底座侧(dsh/Kilo,外部调研 2026-08-16~17):[deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)、[Kilo Code](https://github.com/Kilo-Org/kilocode)
