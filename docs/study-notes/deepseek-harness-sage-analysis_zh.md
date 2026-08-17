# deepseek-harness 承接 sage:机制面辨析与 Tier A 可行性

> **本文档是一份原创中文研究记录。** 它回答一个问题:DeepSeek 官方的 agent harness [deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)(下称 dsh)在理论上能否承载 sage 的 Tier A 执法——以及为什么「理论可行」离「契约成立」还有多远。与已有文档的分工:[opencode-sage-analysis_zh.md](opencode-sage-analysis_zh.md) 给出底座选型的已测结论(opencode 是唯一一条执行层已被 sage 自己测量过的路径);本文是理论候选辨析,不取代该结论。所有机制声明分三档标注出处:**源码已验证**(本仓库内实读)/ **文档声称**(dsh 官方文档与生成目录,外部调研 2026-08-17)/ **待 spike 验证**(两档之外、只有运行时探针能回答的)。未被测量的结论不进入本文。

**一句话结论:理论面,Tier A 的三项承重能力在 dsh 上全部有对应机制面,且它自带一个 opencode/Kilo 都没有的结构性优势(原生 Claude Code 钩子协议适配);证据面,现在连 attested 都算不上——按 sage 自己的契约规则,dsh 此刻是一个「README sentence」。**

## 1. dsh 是什么

[deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)(`dsh`)是 DeepSeek AI 开源的 agent harness(文档声称):

- **定位**:「Everything is a Plugin」——一个插件原生的 agent 运行底座,由 [Cordis](https://cordis.js.org) 框架驱动,其设计理念出自论文 *A Programming Paradigm for Spatiotemporal Composability*;
- **启动方式**:`npx @deepseek-ai/dsh web` 一行命令起 Web UI(默认 `http://127.0.0.1:3080`);
- **技术栈**:pnpm monorepo,TypeScript,`packages/`、`apps/`、`native/`、`website/` 分层,另有 `python/` 目录与 pytest 配置;工具链 tsdown / vitest / oxlint / knip / lefthook;
- **规模与协议**:约 131k stars / 13k forks / 12.3k commits,MIT 协议;
- **关键风险声明**:仓库自述处于 **developer preview**,明示「THERE WILL BE COMPATIBILITY-BREAKING CHANGES」(将有破坏兼容性的变更)——这一句对后文第 9 节的证据账有决定性影响;
- **文档结构**:`docs/` 下的 [architecture.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/architecture.md)、[capability-seams.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/capability-seams.md)、[agent-lifecycle.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/agent-lifecycle.md)、[event-producer-consumer.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/event-producer-consumer.md)、[cordis-primer.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/cordis-primer.md) 即本文机制面证据的主要来源。其中事件矩阵「由仓库 TypeScript Program 静态生成」(maintenance mode 声明),证据等级高于普通散文——但仍是「文档声称」,不是运行时实证。

## 2. Tier A 契约回顾:标准是什么

sage 的平台契约定义在 [CONTRACT.md](../../runtime/platforms/CONTRACT.md)(源码已验证):

```
A = pre-tool-veto ∧ post-tool-events ∧ subagent-dispatch
B = pre-tool-veto ∧ context-injection
C = context-injection
```

三个要点,后文反复用到:

1. **Tier 由公式推导,不可手写**——「A tier you can type is a tier you can be wrong about.」`contract.py` 从能力值推导层级,想升级必须获得能力,不能改数字;
2. **能力三值**:`true`(CI 免费证明)/ `false`(诚实)/ `attested`(真实但无法免费证明,靠证据文件 + 到期日背书)——attested 是「贷款」,不是礼物;
3. **八项能力全部必须显式声明**——「false is an answer; silence is not」,缺声明即失败,因为「没想过」和「没有」在文件里长得一样,对选型者意义完全不同。

因此「dsh 能否 Tier A」的精确问法是:**三项承重能力在 dsh 上各对应什么机制面,且各处于哪一档证据**。

## 3. 八项能力逐项对照(dsh 文档级)

| sage 能力 | dsh 的对应机制面 | 判读 |
|---|---|---|
| **pre-tool-veto** | `tools/pre-execute`(waterfall,可短路);`fs/write-intent`、`fs/edit-intent`(waterfall,由 tool-fs / tool-str-replace-editor 派发);`agent/pre-step`(「authoritative reject or enter(messages)」) | **两层否决面**:工具级 + 文件意图级——比 opencode 的 `tool.execute.before` 更细,edit/write 有独立 seam;step 级否决可携带 enter(messages) |
| **post-tool-events** | `tools/post-execute`(waterfall)+ `session/event` 持久重放流 | 成立;`session/event` 是「durable replay facts」,自带审计轨迹 |
| **subagent-dispatch** | `subagent-inprocess`、`tool-subagent`、`subagent/start`\|`subagent/end`、`subagent/provider-added/removed` | 成立;且是 in-process 子代理,可能共享 ctx——门禁覆盖面可能比 opencode 的独立子会话更「自动」(待 spike 验证,见第 9 节) |
| context-injection | `system-prompt/assemble` waterfall + `agent-instructions` 包(仓库自带 AGENTS.md) | 成立 |
| command-delivery | `ctx.commands`(「Human command registry」) | 成立 |
| native-skill-discovery | `ctx.skills`(「Skill provider registry」)+ `skill-filesystem` provider + `skills/change` 事件 | 成立——且是注册表一等公民;对比:CC 上的 discovery 是 attested,靠 canary 探针养着(见第 8 节) |
| session-events | `session/created`\|`session/disposed`、`agent/session-start` | 成立 |
| context-injection-midstream | `agent/pre-step` 的「Steering and injected context pass through the same waterfall」+ `tools/result` emit(`agent-instructions` 监听) | 成立——scope judge 的 SG-16 纠正通道有结构对应面 |

对照的判读依据是事件矩阵的 mode 列:凡标 `waterfall` 的事件,监听者可短路的语义见下一节。

## 4. Cordis waterfall 语义:为什么「短路」就是否决

Cordis 的事件系统有四种派发模式([cordis-primer.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/cordis-primer.md),文档声称):

| 模式 | 等待? | 派发顺序 | 有返回值? |
|---|---|---|---|
| `emit` | 否 | 注册顺序观察 | 否 |
| `waterfall` | 否 | 注册顺序观察 | **是** |
| `parallel` | 是 | 全部并行 | 否 |
| `serial` | 是 | 注册顺序 | 是 |

`waterfall` 是 **around-middleware**(环绕中间件):监听者收到 `(...args, next)`,调用 `next()` 即委托给下一个监听者;**不调用 `next()` 直接返回即短路**;值经 `next()` 的返回值传播。对 sage 最关键的是 primer 里的这段原话:

> For single-decision events, short-circuiting is the design. A policy listener can return without `next()` when it owns the decision, while a listener that only annotates or observes must delegate.

——「对单一决策类事件,短路就是设计本身;拥有决策权的 policy listener 不调用 `next()` 即否决」,这正是 sage 门禁需要的形态:门禁是一个 policy listener,放行则委托,拦截则短路。

配套原则还有一条:「Prefer events for interception and policy; prefer service methods for direct capability calls.」——dsh 自己把「拦截与政策」定位为事件层的职责。这与 sage 的「If a rule matters, make it code」在架构上同构。

> **备注(waterfall)**:环绕中间件模式,命名来自水流瀑布的接力意象。监听者包裹 `next()` 形成洋葱式调用链:最外层先执行、最内层最后执行,返回值逐层传出。短路 = 水流在某一层被截断,后面的监听者不再执行。Web 框架(如 Koa)的中间件是同族概念。

## 5. 最有利的发现:`hooks-claude-code` 包

dsh 自带 **Claude Code 钩子协议适配包**(`packages/hooks/hooks-claude-code`,另有 `hooks-codex`;文档声称)。事件矩阵显示它监听:

`tools/pre-execute`、`tools/post-execute`、`agent/session-start`、`agent/turn-stopping`、`subagent/start`、`subagent/end`

即 dsh 内部把 CC 风格的钩子脚本接到自己的 waterfall 上——CC 的 PreToolUse / PostToolUse / SessionStart / Stop 语义在 dsh 里有翻译层。

这直接打中 sage 的架构痛点(下一节详述):sage 的门禁链只认 Claude Code 载荷。**如果 `hooks-claude-code` 的 PreToolUse block 语义保真**(退出码契约 + 拒绝原因送达模型),sage 适配器就是「把 .sage 门禁注册成 CC hooks」——比 opencode 适配器的工具名映射层(含 `apply_patch` 无 file_path 的正则解析坑)薄一个数量级,近乎零翻译挂载。这是 dsh 相对 opencode/Kilo 独有的结构性优势。

**但保真度未知**(待 spike 验证,第 9 节判据 c)。

## 6. 为什么 sage 的门禁链只认 Claude Code 载荷

上一节的优势建立在「CC 载荷是 sage 门禁的 ABI」这一事实上。这个事实本身值得记录(源码已验证):

**门禁 ABI 三件套**([sage-tdd-gate.sh](../../runtime/platforms/claude-code/hooks/sage-tdd-gate.sh)):

```python
tool = payload.get("tool_name") or ""
if tool not in ("Edit", "Write", "MultiEdit"):   # ← Claude Code 工具名
    allow()
file_path = tool_input.get("file_path") or tool_input.get("path") or ""
project_root = ... environ.get("CLAUDE_PROJECT_DIR") or payload.get("cwd") ...
```

即:CC 的 PreToolUse stdin JSON(`tool_name`/`tool_input`)+ CC 的环境变量(`CLAUDE_PROJECT_DIR`)+ CC 的退出码契约(`exit 0 allow | 2 block,reason on stderr,stderr 作为错误喂回模型`)。「只认」要精确化为:**门禁不是拒绝其他方言,而是只持有一个固定的输入 ABI——恰好是 CC 钩子载荷形状——其他平台在适配器边缘被翻译成这个 ABI 后再进门禁。**

三个原因:

1. **历史起源**:sage 的第一个 Tier A 平台是 CC,门禁出生在 `runtime/platforms/claude-code/hooks/` 下,输入方言在出生时被冻成 CC 形状;之后所有平台(hermes 刚合的 Tier A 适配器同理)都是往这个既有 ABI 上接,门禁不改口音;
2. **架构决策:one brain, many wires**——决策逻辑只写一份(brain),平台适配器只是「线」(wires)。opencode 适配器的源码注释直说([sage-plugin.js](../../runtime/platforms/community/opencode/setup/sage-plugin.js) 第 12-17 行):`edit/patch/apply_patch → Edit(apply_patch 无 file_path,从 patchText 正则解析)`、`write → Write`、`bash → Bash`,「hands each gate {tool_name, tool_input, cwd} on stdin, reading exit 2」;
3. **成本账**:如果门禁要理解每个平台的方言,决策逻辑就有 N 份拷贝,而拷贝会漂移——**跨平台执法不一致**正是 sage 项目存在的意义所对抗的失败类。单一大脑 + 适配器测试套件钉死 journal schema 的字节级 parity,漂移被测试抓住而不是靠审计。边缘翻译成本是每平台 O(1) 且可测试的;门禁复制是 O(N) 的漂移风险,且没法保持诚实。

一句话:**门禁只认一种载荷,不是因为只认识一种,而是「只认一种」本身就是设计目标——它让决策逻辑只有一份,让执法一致性成为可测试的性质,而不是可审计的承诺。**

## 7. Claude Code 是参考平台,不是标准

上一节的事实容易滑向一个错误结论:「CC 是 sage 的 Tier A 标准」。要拆成两个命题:

| 命题 | 判定 |
|---|---|
| 载荷/ABI 层面:CC 钩子契约是事实标准 | **是**——所有适配器朝它翻译 |
| Tier 层面:CC 是 Tier A 的标准 | **不是**——标准是能力公式,平台中立 |

两条硬证据(源码已验证):

1. **opencode 以不同画像达标**:它的 [platform.yaml](../../runtime/platforms/community/opencode/platform.yaml) 里 `native-skill-discovery: false`(技能内联进 AGENTS.md)、`session-events: false`——两个能力与 CC 相反,但公式要求的三个承重能力齐了,于是 2026-07-17 起它就是 Tier A。如果标准是「CC 长什么样」,opencode 不会以一个不同画像达标;
2. **CC 自己也不是全 `true`**:它的 `pre-tool-veto` 是 **attested**——承重的一半(子代理内否决)是无文档化的平台行为,靠探针证据 + 到期日养着。CC 是「最接近全 true 的平台」,不是「定义 Tier A 的平台」。

仓库自己的用词最精确:[claude-code/platform.yaml](../../runtime/platforms/claude-code/platform.yaml) 第一行写的是「Claude Code — **the reference platform**」——**参考实现**:执法第一次被机械化、门禁 ABI 的出生地、CI 能免费证明最多能力的平台。新平台移植以它为参照做等价物,但**等价的判据是能力公式,不是相似度**。套用 CONTRACT.md 的精神:**一个你可以「看起来像 CC」的 Tier,就是一个你可以搞错的 Tier**——所以 Tier 只能由能力推导,「像不像参考平台」不参与判断。

## 8. 为什么现在不能叫 Tier A

按 sage 自己的规则,dsh 距离 Tier A 不是一步之遥,是三档证据之遥:

1. **证据层级归零**:CONTRACT.md 原话——「The fix is a check, an attestation, or an honest `false` — never a sentence in a README asserting it works.」dsh 的全部能力目前就是那个 README sentence:没有任何一条有 CI 检查(无法写 `true`),没有任何一条有证据文件 + 到期日(无法写 `attested`)。诚实的起始值是**全 `false`**(Tier C)——这是正常起点,不是失败;
2. **三个未验证细节决定成败**(全部待 spike 验证):
   - **拒绝理由如何送达模型?** opencode 靠 throw → 错误进上下文;dsh 的 `agent/pre-step` 有明确「authoritative reject or enter(messages)」,但工具级的 `tools/pre-execute` 短路后 driver 做什么,文档没说。拦得住但模型不知道原因 = 只满足了一半 veto;
   - **子代理内的门禁覆盖**:inprocess 子代理是否共享 ctx 与 waterfall,结构上可能反而比 opencode 顺,但未证实。CC 的教训在此:子代理内 veto 恰是 CC 上要 attested 养着的「承重的一半」;
   - **`hooks-claude-code` 的 block 保真度**:permissionDecision 语义、退出码契约是否与 CC 一致,全未知;
3. **preview 期变更风险**:仓库自述将有破坏性变更。对比 Kilo 的「fork 漂移」(fork 与上游的分歧由 Kilo 吸收),dsh 是**上游自己在变**——attested 的到期税会放大成每版重探针。

## 9. 底座候选三向对照

| | 执行层证据 | 机制丰富度 | 漂移风险 |
|---|---|---|---|
| opencode | **sage 已测**(Tier A attested,13/13 适配器测试 + 探针实证) | 够用 | 上游稳定 |
| Kilo | 零(fork 不继承;CLI 是 opencode 增强 fork,VS Code 侧 v7 重建于 opencode server、legacy v5 仍是 Roo 血缘) | 产品面成熟 | fork 漂移 |
| **dsh** | 零(理论最全) | **最高**(文件意图级 seam、skill registry 一等公民、CC hooks 原生适配) | preview 期自变 |

dsh 与 opencode 不是竞争关系,是次序关系:opencode 是现在唯一已测的路径;dsh 值得一条 spike 探针——探针通过的话,它可能是候选里适配器最薄、机制最全的那个,但它永远需要比 opencode 更频繁的重探针来养 attestation。

> **备注(attested / Tier / prose fallback)**:
> - **attested**:sage 契约三值之一。真实存在但无法由 CI 免费证明的能力,以「证据文件(探针实录)+ 到期版本号」背书;到期未重证即判定失效。原则:「a loan against a capability, not a gift」;
> - **Tier A/B/C**:平台执法层级。A = 否决 ∧ 事后 ∧ 子代理(完整质量链);B = 否决 ∧ 上下文注入(门禁在,评审是 agent 自评);C = 仅上下文注入(纯散文 + 手动跑门禁脚本,什么都不拦);
> - **prose fallback**:散文回退。平台没有机械否决时,sage 的规则退化为指令文本——sage 自己的评测结论是散文「什么都不值」(0-for-0 妥协),因此 sage 的收益被定义为「凡是它机械化的部分」。

## 10. 落地路径(若要验证)

按 [porting-sage_zh.md](../porting-sage_zh.md) 体例,porting 是「让 conformance 套件通过」,不是向核心请愿:

1. 写 `runtime/platforms/community/deepseek-harness/platform.yaml`,schema v2,**全 `false` 起步**;
2. **spike 三判据**(一周内可证伪):
   - (a) `tools/pre-execute` 短路 → **编辑被拦且模型看到原因**(闭环,不是单侧);
   - (b) 子代理会话内门禁照常触发(子代理不是逃逸口);
   - (c) `hooks-claude-code` 对 PreToolUse block 的保真度——(c) 若通过,适配器几乎零新代码;
3. `develop/conformance/run-conformance.sh` 跑到绿,把探针实录写成 attestation(带证据与到期);
4. 升级路径:preview 每版重跑探针,attestation 到期即重证。

## 11. 备注(生僻概念)

- **spike**:软件工程术语(源自极限编程)。有时间盒限制的试探性验证,产出是一个答案(可不可行、怎么做)而非交付物;写抛弃型代码,到期即停。本文档的「spike 三判据」即:用最小代价买「dsh 的 veto 语义是否真的可用」这个承重答案;
- **waterfall**:见第 4 节备注;
- **around-middleware**:waterfall 的别名,强调监听者包裹 `next()` 的洋葱式调用链;
- **thin client**:瘦客户端。opencode 官方 VS Code 扩展的模式:扩展不打包 agent 逻辑,只 spawn/连接本机 CLI 起的 HTTP server。dsh 的 Web UI 与 SDK 同族;
- **fork 漂移**:fork 型项目与上游的持续分歧(合并冲突、特性取舍)。Kilo 对 opencode 的增强改动 hook 语义的风险属于此类;
- **byte-parity**:字节级一致。sage 适配器套件钉死 journal schema 跨平台逐字节相同,使「同一门禁」是可测试性质;
- **canary token**:金丝雀令牌。在无法直接观测的通道(如 CC 的 additionalContext)里埋入唯一随机串,另一端是否回现即证明通道通断——sage 的 attested 证据标准做法;
- **one brain, many wires**:sage 的适配器架构原则。决策逻辑(大脑)单源,平台适配(线)多份且薄;
- **policy listener**:Cordis 语境下的决策型监听者,与「只注解/观察」的监听者相对:前者拥有决策权,可短路。

## Sources

- dsh 事件矩阵(由 TS Program 生成):[event-producer-consumer.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/event-producer-consumer.md)
- dsh agent 生命周期:[agent-lifecycle.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/agent-lifecycle.md)
- dsh 服务与能力缝隙:[capability-seams.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/capability-seams.md)
- Cordis 语义(waterfall 等):[cordis-primer.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/cordis-primer.md)
- dsh 仓库主页(预览声明、规模):[github.com/deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)
- sage 侧:[CONTRACT.md](../../runtime/platforms/CONTRACT.md)、[claude-code/platform.yaml](../../runtime/platforms/claude-code/platform.yaml)、[opencode/platform.yaml](../../runtime/platforms/community/opencode/platform.yaml)、[sage-tdd-gate.sh](../../runtime/platforms/claude-code/hooks/sage-tdd-gate.sh)、[sage-plugin.js](../../runtime/platforms/community/opencode/setup/sage-plugin.js)
