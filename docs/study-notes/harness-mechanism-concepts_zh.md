# 理解 Sage 的前提与核心概念:harness 机制理解、veto、midstream

> **本文档是一份原创中文学习笔记。** 它汇总最近三轮对话:①创建和理解 Sage 的前提是不是要对 Agent Harness 的机制有足够的理解;②veto 是什么意思;③midstream 如何理解。三个问题依次递进——先回答「前提」(需要什么样的理解),再拆解前提落地后最核心的两个执行层词汇(veto 与 midstream)。与系列文档的关系:[deepseek-harness-sage-analysis_zh.md](deepseek-harness-sage-analysis_zh.md) 与 [sage-ecosystem-positioning_zh.md](sage-ecosystem-positioning_zh.md) 是分析与定位文档,本文是概念学习笔记,引用它们但不重复其论证。证据三档:**源码已验证 / 文档声称(外部调研)/ 待 spike 验证**。

**一句话结论:理解 Sage 需要三步递进——先具备「可验证编码的」harness 机制理解(前提),再掌握执行层词汇的精确语义:veto 是「叫停的权力」、midstream 是「会话中途的注入通道」;三者齐备,才能读懂 Sage 的构件(门禁、契约、适配器)为什么如此设计。**

## 1. 前提:对 Agent Harness 机制的理解

**结论:是——而且要比「理解」更严格。** Sage 的构件史就是证据:门禁 ABI 是对 CC 钩子契约的理解被冻成代码,opencode 适配器是对 `tool.execute.before`、`apply_patch` 无 file_path 的理解被写成翻译层,CONTRACT 的八项能力每一项都是「宿主机制的一个可验证问题」。

但「理解」要拆成三层,只有两层承重:

| 理解类型 | 承重? | 对应 Sage 构件 |
|---|---|---|
| **钩子语义**:veto 点在哪、载荷形状、退出码契约、子代理内是否触发 | 承重 | 门禁脚本、Tier 公式的 veto 项 |
| **生命周期语义**:事后事件、会话事件、midstream 注入通道 | 承重 | 审计链、scope judge 的 SG-16 通道、自动接管 |
| **泛化印象**:「现在的 agent 都有钩子」这类未经验证的平台观 | **不承重,是毒药** | 正是 CONTRACT 要消灭的东西——「declared supported-os: windows because nobody checked」那一类失败 |

四个递进的要点:

1. **前提不是「足够理解」,是「把理解编码成可验证的声明」**——理解只存在人脑里没用,必须变成 platform.yaml 的行、探针实录、attestation 证据;否则 v1 时代的教训(「feature list nobody read」)会重演;
2. **理解是双向的**:哲学先行(「If a rule matters, make it code」是一个关于任何 veto 机制都成立的假设,不需要先理解具体 harness)+ 机制兑现(只有机制没有纪律 = 平台原生钩子,「建材不是同类」)。缺一必败:哲学无机制 = 纯散文(评测 0-for-0 妥协),机制无纪律 = 空钩子;
3. **这份理解不跨底座转移,是每平台的重复成本**:opencode 上挣到的(13/13、探针实录)对 Kilo 不继承(fork 改动钩子语义未知)、对 dsh 不继承(全部归零待 spike)。所以底座选型如此承重——选哪个 L1,本质是选「在哪个机制上重新挣这份理解」的代价;
4. **Sage 把「前提」本身产品化了**:CONTRACT 八能力 = 机制理解的最小知识清单(否决点及其子代理覆盖、载荷形状、事后观察、midstream 注入、会话生命周期、上下文注入、命令送达、技能发现);三档证据 = 理解程度的诚实分级。这就是它与技能合集的分水岭:**技能合集只需要理解 LLM(内容层),Sage 需要理解执行层(钩子/事件/子代理)——前者可以凭知识写出,后者必须靠探针挣到。**

## 2. veto:叫停的权力

词源:拉丁语「我禁止」(I forbid)——古罗马保民官拥有的那种权力:**单方面叫停一项决议,叫停即生效**。

核心语义是**「停」的权力,不是「看」的权力**。CONTRACT.md 的原话点破了这个词的承重性:

> It had `hooks: true` — which conflates "we can watch" with "we can stop", and those are the two different things that decide whether Sage is a framework or a suggestion.

| | 能做 | 不能做 | Sage 契约里的位置 |
|---|---|---|---|
| 观察(post-tool-events) | 记录发生过什么 | 阻止它发生 | 审计链 |
| **否决(pre-tool-veto)** | **在发生之前叫停,并给出理由** | 事后补救 | **「The product」——产品本身** |

各平台的否决形态(本会话已查证):

| 平台 | Veto 的机制形态 |
|---|---|
| Claude Code | PreToolUse 钩子 `exit 2` → 调用被拦,stderr 作为理由喂回模型 |
| opencode | `tool.execute.before` → 门禁 exit 2 → throw → 编辑被拦 |
| dsh(文档级) | waterfall 监听者**不调用 `next()` 直接返回**(短路)= 否决;`agent/pre-step` 还有「authoritative reject」形态 |

与相邻概念的区别:

- **观察(observe)**:事后记录,不拦;
- **审批(approval)**:也是事前拦截,但行使者是**人**(权限弹窗);veto 在 Sage 语境里行使者是**代码**(门禁脚本按规则自行决定)。Sage 的价值主张恰恰是:agent 会用理性化绕开人写的规则,但绕不开行使否决权的代码;
- **短路(short-circuit)**:veto 在中间件链里的技术实现形态(不调用 `next()`,链条截断)。

注意 veto 的完整形态是**拦 + 理由**:拦得住但模型不知道为什么,只满足了一半——这正是 dsh 的 spike 判据 (a) 写的「编辑被拦**且模型看到原因**(闭环)」。

## 3. midstream:会话中途的注入通道

字面意思:**中途、中流**(mid = 中间,stream = 流)。在 Sage 契约里是 `context-injection-midstream` 的简称,含义:**会话进行到中途时,还能不能给模型注入新的上下文**——与「会话开始时注入」相对。CONTRACT 的定义问题问得最直白:「Can a post-tool hook hand the model context DURING a session?」

**为什么需要它——两类只有中途才知道的信息:**

1. **scope judge 的纠正(SG-16)**:scope 裁判在事后钩子里跑,判决出来时会话已进行到中途,必须有一条通道把「你越界了」送进模型正在进行的上下文。没有这条通道,判决只能写盘,模型永远看不见——「detection without it is verdicts-on-disk」;
2. **中途才可检测的触发器(E11)**:CONTRACT 因此把 midstream 列为**契约行而非特性开关**——它是承重能力,不是锦上添花。

各平台的注入形态:

| 平台 | Midstream 注入怎么实现 | 证据 |
|---|---|---|
| Claude Code | PostToolUse 钩子输出 `hookSpecificOutput.additionalContext`(2.1.196 起文档化) | attested:canary token 埋入后原样回现 |
| opencode | 事后钩子的**结果对象按引用传递**——向 `output.output` 追加字符串对模型可见([V-A],2026-08-04) | attested;[V3] 方案(stdout 通道)被探针证伪——stdout 实际被丢弃 |
| dsh(文档级) | `agent/pre-step` 的「Steering and injected context pass through the same waterfall」+ `tools/result` emit | 文档声称,待 spike |

opencode 那行的故事值得记住:[V3] 假设 stdout 是注入通道,探针证明它是死的,才改走 [V-A] 结果对象。**中途注入通道正是「机制印象」和「机制理解」分道扬镳的地方**——每个平台的形态都不同,且必须靠运行时探针确认,文档说不清楚。

与「会话开始注入」的对照:

| | context-injection(会话开始) | context-injection-midstream(中途) |
|---|---|---|
| 时机 | 会话启动时 | 会话进行中,通常在工具调用之后 |
| 内容 | 一开始就知道的:eager core、技能、宪法 | 只有跑到中途才知道的:scope 判决、降级告警、纠正信息 |
| 缺失的后果 | Sage 根本跑不起来(Tier C 以下) | 检测与纠正脱节——**静默失效**,比没有检测更危险 |

静默失效那一格是这项能力的要害:没有 midstream,门禁照样拦、日志照样写,看起来一切正常——但纠正信息从未到达模型,「拦」与「教」断成两截。

## 4. 备注(术语)

- **harness / 底座**:运行 agent 的宿主程序——负责模型调用循环、工具执行、上下文管理的那层软件(CC、opencode、Kilo、dsh 都是);
- **veto**:否决权,「代码说了算,说不行就不行」——见第 2 节;
- **midstream**:会话中途——见第 3 节;
- **attested**:契约三值之一。真实存在但无法由 CI 免费证明的能力,以「证据文件 + 到期日」背书,到期未重证即失效;
- **canary token**:金丝雀令牌。在无法直接观测的通道里埋入唯一随机串,另一端是否回现即证明通道通断——sage 的 attested 证据标准做法;
- **SG-16 / E11**:sage 规则编号(scope judge 的纠正通道 / 中途触发可靠性缺口),具体见仓库 core/constitution;
- **[V-A] / [V3]**:opencode 侧 midstream 注入通道的候选方案编号——[V3]（stdout）被探针证伪,[V-A]（结果对象按引用传递）实证有效;
- **waterfall / 短路**:Cordis 的环绕中间件模式,不调用 `next()` 即截断链条——veto 的实现形态;
- **prose fallback**:散文回退。平台没有机械否决时,sage 规则退化为指令文本——评测结论是散文「什么都不值」;
- **Tier A/B/C**:平台执法层级。A = 否决 ∧ 事后 ∧ 子代理;B = 否决 ∧ 上下文注入;C = 仅上下文注入。

## Sources

- sage 侧:[CONTRACT.md](../../runtime/platforms/CONTRACT.md)、[README.md](../../README.md)、[claude-code/platform.yaml](../../runtime/platforms/claude-code/platform.yaml)、[opencode/platform.yaml](../../runtime/platforms/community/opencode/platform.yaml)
- 本系列:[deepseek-harness-sage-analysis_zh.md](deepseek-harness-sage-analysis_zh.md)、[deepseek-harness-sage-framework-route_zh.md](deepseek-harness-sage-framework-route_zh.md)、[sage-ecosystem-positioning_zh.md](sage-ecosystem-positioning_zh.md)
