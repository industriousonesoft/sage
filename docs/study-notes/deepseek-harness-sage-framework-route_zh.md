# 在 deepseek-harness 上构建 sage 类纪律层:两条路线与顺序论证

> **本文档是一份原创中文研究记录。** 它回答一个问题:参考 sage 与 Claude Code 的关系,若要针对 deepseek-harness(dsh)构建一套 sage 类纪律层,该怎么走——以及路线 A(移植)与路线 B(新造)应该以什么顺序推进。与已有文档的分工:[deepseek-harness-sage-analysis_zh.md](deepseek-harness-sage-analysis_zh.md) 给出机制面结论(理论可行、证据为零);本文承接该结论,回答「怎么做」。证据三档同前:**源码已验证 / 文档声称(外部调研 2026-08-17)/ 待 spike 验证**。

**一句话结论:先 A 后 B 是唯一自洽顺序——A 与 B 不是「两条路线二选一」,是同一框架的「线(wire)」与「大脑换底(substrate migration)」;A 是 B 的验证前置、测量装置与差分基准。**

## 1. dsh 作为原生底子的优势:对照参考平台

「值不值得在 dsh 上做」的前提是它比参考平台(CC)好在哪。逐项对照(CC 侧源码已验证,dsh 侧文档声称):

| sage 需要什么 | CC 怎么给(参考平台) | dsh 原生怎么给 |
|---|---|---|
| 编辑前否决 | PreToolUse 钩子,stdin JSON + exit 2 | `tools/pre-execute` waterfall + **`fs/edit-intent`、`fs/write-intent` 文件意图级 waterfall**(比工具级更细,且与门禁面向 file_path 的形态天然对齐) |
| 原因送达模型 | stderr 喂回错误 | `agent/pre-step` 的「authoritative reject or enter(messages)」——否决与上下文注入在同一个 seam |
| 事后审计 | PostToolUse 钩子 | `tools/post-execute` + `session/event` 持久重放流 |
| 技能发现 | **attested**(靠 canary 探针养) | `ctx.skills` provider registry + `skill-filesystem`——**一等公民,不是平台行为** |
| 类型安全 | 无——bash 脚本手解 JSON | TypeScript 类型事件(声明合并)+ 生成目录静态校验 `@mode` 与派发点 |

最后一行是决定性的一条:sage 门禁是 **bash 脚本解析 stdin JSON**——那是 CC 的约束,不是美德。dsh 上同样的门禁会变成带类型的 TS policy 插件:没有 JSON 解析、没有 shell 脆弱性、vitest 直接测。opencode 适配器那个 `apply_patch` 无 file_path 的正则解析坑([sage-plugin.js](../../runtime/platforms/community/opencode/setup/sage-plugin.js) 第 71-74 行),在 dsh 原生路线里**这类 bug 类别整体消失**。

> **备注(参考平台 / reference platform)**:sage 契约里的用词([claude-code/platform.yaml](../../runtime/platforms/claude-code/platform.yaml)):执法第一次被机械化、门禁 ABI 的出生地、CI 能免费证明最多能力的平台。新平台以它为参照做等价物,但等价的判据是能力公式,不是相似度。

## 2. 路线 A:移植(adapter)

把 sage 的门禁大脑不动,写一个 dsh 插件把工具载荷翻译成 CC 方言再进门禁——照 [sage-plugin.js](../../runtime/platforms/community/opencode/setup/sage-plugin.js) 模板。

- **收益**:拿到的是**同一套已测量的执法**——13/13 同源的门禁、journal schema 的字节级 parity 可延续,评测结论(HARDENED-FLOOR、0-for-0 妥协数据)可援引。你在 dsh 上当天就有 Tier A 级执法;
- **成本**:翻译层(每平台 O(1),可测试)+ preview 期的 attestation 重探负担;
- **失败成本**:一个插件文件。spike 三判据((a) `tools/pre-execute` 短路 → 编辑被拦且模型看到原因;(b) 子代理内门禁照常触发;(c) `hooks-claude-code` 的 PreToolUse block 保真度)就是 A 的验收测试——判据 (c) 通过的话,适配器几乎零新代码,直接把 .sage 门禁注册成 CC hooks。

## 3. 路线 B:新造(dsh 原生,CONTRACT-first)

用 Cordis seam 重写门禁为 policy 插件,不经过 CC 方言。

- **收益**:工程上更优(typed、无翻译层、技能原生);可作为 dsh 插件生态(`dsh-plugin` topic)的一等公民分发;
- **代价一:证据归零**。sage 的全部价值主张是「measured, not asserted」——新框架的评测、对抗性场景、0-for-0 结论全部要重做,不能援引 sage 的数字;
- **代价二:第二个大脑**。sage×CC 与新框架×dsh 的执法逻辑开始漂移,「跨平台一致性」从可测试性质退化成需审计承诺。

设计草图(一屏版):

| 层 | 做法 |
|---|---|
| 门禁插件 | 在 `fs/edit-intent` / `tools/pre-execute` 注册 policy listener,waterfall 短路即否决——sage 的三态退出契约变成 TS 返回值(block 携带 reason,经 enter(messages) 送达模型) |
| 审计链 | `tools/post-execute` + `session/event` 写 degradation log 与 verify tracker——dsh 的持久事件流本身就是 audit trail,不用自己造 |
| 技能层 | 注册进 `ctx.skills` 作 provider——sage 在 CC 上要靠 attested 的 discovery,在 dsh 上是注册表一等公民 |
| 评测迁移 | 对抗性场景与确定性打分器(no LLM judge)方法论原样搬,harness 换掉,数字重测 |
| 子代理面 | inprocess 子代理共享 ctx 的假设**靠探针闭环,不靠假设**——这是与 CC 的 attested 痛点同构的那一环 |

## 4. 从 sage×CC 关系带走的教训:别把 ABI 冻在宿主上

sage 的架构史就是一个坑:**门禁出生时把 ABI 冻在了宿主的钩子契约上**(CC 的 stdin JSON / exit 2 / `CLAUDE_PROJECT_DIR`),后来每个新平台都要付翻译层的税(详见 [deepseek-harness-sage-analysis_zh.md](deepseek-harness-sage-analysis_zh.md) 第 6 节)。sage 花了 v2 才把契约平台中立化(CONTRACT.md 的能力公式 + 三值语义)。

如果新造 dsh 框架,**第一天就写自己的 CONTRACT**(平台中立的能力公式 + seam 映射),把 dsh 当 reference implementation #1,而不是把框架冻在 Cordis 的 event 名字上。这样将来 hermes、Kilo、下一个 harness 出现时,你手里是「一个大脑,多条线」,而不是第二个 sage 式的移植债。

> **备注(ABI)**:Application Binary Interface,应用二进制接口——这里借指「组件之间互相说话时约定的载荷形状」。冻 ABI = 把这个形状写死为永久约定;sage 门禁的 ABI(CC 钩子载荷)一旦冻住,所有新宿主都要翻译成它,翻译层就是「冻 ABI」的税。

## 5. 顺序论证:为什么先 A 后 B

### 5.1 先 A 的四个理由

1. **廉价**:A 就是一个插件文件,门禁大脑逐字节复用。spike 三判据就是 A 的验收测试,失败成本 = 一条线;
2. **探针的答案是两条路线共用的承重墙**:waterfall 短路是否真能拦编辑、拒绝理由是否送达模型、子代理内门禁是否触发——这三个答案对 B 同样决定成败。如果 preview 期的 dsh 在这些点上是坏的,A 用一份适配器的价钱告诉你「B 现在不可做」;
3. **立即拿到已测量的执法**:复用 13/13 同源的门禁与 journal schema,评测结论可援引,底座选型决策当天就有数据,而不是停留在文档级理论;
4. **最小暴露面**:preview 平台的破坏性变更,打中 A 是一行翻译映射的修复;打中 B 是整个框架追着事件改名跑。地基还在动的时候,站上去的面积越小越好。

### 5.2 A 给 B 的三个不可替代的产出

- **探针实录**:seam 的真实语义——文档不会告诉你 `tools/pre-execute` 短路后 driver 做什么,B 的原生门禁写的正是这些行为,没有实录就是盲写;
- **预热好的评测 harness**:裸-vs-门禁的对抗性场景已经在 dsh 上跑通——B 的门禁造出来时,测量机器是热的。sage 的全部主张是 measured,不是 asserted;B 没有测量装置就不配叫框架,而 A 恰好把测量装置先装好了;
- **差分 oracle**:B 的门禁必须对 A 的门禁**行为等价**(同样场景、同样判决、同样 journal)。有了 A,「第二个大脑漂移」从担忧变成可测试性质——parity 套件钉死,就像今天的适配器套件钉死字节级 parity。

### 5.3 「先 A」要带的三个条件,否则会烂尾或误导

1. **A 自带 shelf-life**:第一天就写明「A 是 wire 版,大脑换底是既定后续」——否则「能用就行」会让 B 永远不发生;
2. **B 的启动判据现在定死**:spike 三判据全过 **∧** dsh 出现稳定信号(预览期结束或事件契约冻结)**∧** 原生 seam 真能提供 A 给不了的东西。第三条很重要:如果 `fs/edit-intent` 级 veto 和 typed gates 没有实质增益,B 就不该发生——A 就是终点,这同样是正确答案;
3. **B 带 parity 套件起步**:B 不是「新造框架」,是「门禁大脑从 bash/CC-方言迁移到 TS/Cordis 类型系统」,等价性由差分测试证明,证据由重跑评测补测。这样 B 继承 A 的论据链,而不是归零。

### 5.4 什么情况下不该先 A

只有一种:从第一天就确定只想要 dsh 生态里的原生插件产品,且接受证据从零重测。但这条路径与 sage 的「measured, not asserted」哲学直接冲突——对一个以诚实测量为卖点的框架,先造产品后补测量等于先把卖点扔掉。在底座选型语境里,**先 A 是唯一自洽的顺序**。

## 6. 决策判据总表

| 目标 | 路线 | 启动判据 |
|---|---|---|
| 在 dsh 上获得**已测量的执法** | A(移植) | 立即;spike 三判据即验收 |
| 探索 typed-seam 原生纪律层 | B(大脑换底) | spike 全过 ∧ dsh 稳定信号 ∧ 原生 seam 有实质增益;带 parity 套件起步 |
| 只想要 dsh 生态原生产品,接受证据重测 | 直接 B | 与 sage 哲学冲突,不推荐 |
| 两路线共享件 | — | journal schema、scope judge 节奏规则、eval 场景与打分器——只有「线」不同,大脑逻辑可同源 |

最后一个诚实的提醒:sage 对 CC 的关系里有一条隐含前提——CC 是**稳定契约**的平台,即便如此,子代理内否决仍要 attested 养着。dsh 现在是 preview 且明示破坏性变更,在它上面新造框架,等于把 attestation 的到期税换成「每个 release 追改」的税,这笔税由框架作者永久承担,直到 dsh 稳定。**底子更好,但地基还在动**——这就是时机上的全部风险。

## 7. 备注(生僻概念)

- **wire / brain**:sage 适配器架构的隐喻。线 = 平台适配(薄、每平台一份);大脑 = 决策逻辑(厚、单源)。「one brain, many wires」;
- **substrate migration**:底层迁移。路线 B 的精确性质:门禁大脑从「bash + CC 方言 ABI」迁移到「TS + Cordis 类型事件」,决策逻辑不变,承载介质换掉;
- **differential oracle / 差分基准**:用旧实现(已测的 A)作判定基准,新实现(B)在同一批场景上必须给出同样判决——「行为等价」由差分测试证明;
- **parity**:等价性。byte-parity = 字节级一致;journal schema 的 parity 被适配器套件钉死,漂移即测试失败;
- **shelf-life**:保质期。给方案 A 预先写明失效/升级条件,防止临时方案因为「能用」而永久化;
- **ossify**:僵化。临时方案的制度化——「先 A 后 B」最常见的失败方式就是 A 从此不再动;
- **no LLM judge**:sage 评测方法论的一条:打分器是确定性代码,不用 LLM 当裁判——避免「裁判和被裁判者同源」的评价偏差。

## Sources

- dsh 事件矩阵与生命周期:[event-producer-consumer.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/event-producer-consumer.md)、[agent-lifecycle.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/agent-lifecycle.md)
- dsh 服务与能力缝隙:[capability-seams.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/capability-seams.md)
- Cordis 语义:[cordis-primer.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/cordis-primer.md)
- sage 侧:[CONTRACT.md](../../runtime/platforms/CONTRACT.md)、[claude-code/platform.yaml](../../runtime/platforms/claude-code/platform.yaml)、[sage-plugin.js](../../runtime/platforms/community/opencode/setup/sage-plugin.js)、[porting-sage_zh.md](../porting-sage_zh.md)
- 机制面结论(本文的前置):[deepseek-harness-sage-analysis_zh.md](deepseek-harness-sage-analysis_zh.md)
