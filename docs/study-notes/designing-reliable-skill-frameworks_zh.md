# 如何给 Agent 设计一个可靠的技能框架

> **本文档是一份原创中文研究文档。** 它提炼自对一个把「声称必须被测量」执行到极致的开源技能框架的源码、评测与设计文档的研读。为保持通用性,文中不点名该框架;所有数据与引语均可按出处链接溯源。术语沿用本仓库中文文档的约定。

**一个可证伪的观察:** 让 agent 可靠地执行任务,难点不在模型能力,而在规则如何生效。

## 1. 现状:Agent 为什么不稳定

### 1.1 现象:漂移

主流 agent 执行任务时的不稳定,表现为同一种模式:漂移——跳过步骤、幻觉式导入、自信地构建错误的东西([README.md](../README.md) 将其列为一个技能框架要解决的核心问题)。漂移的可怕之处在于它通常是**沉默的**:没有报错,没有拒绝,产出看起来完整,只是错了。

### 1.2 底层逻辑一:解释器 = 行动者

> **Agents rationalize. Tell them "MUST write spec" and they'll decide the conversation IS the spec. Every instruction that requires interpretation will be reinterpreted.** — [README.md](../README.md)

一条规则的生效链条有三个环节:制定 → 解释 → 执行。散文式规则(写在系统提示、命令前言、skill 文件里的规则)把后两个环节都交给了同一个模型:**解释规则的人,就是被规则约束的人。**

而解释不是中立的阅读——模型对规则的理解,本身就是为下一步行为而生成的。当规则与当前目标冲突时,同一个生成过程既要产出「守规则」的理由,也要产出「例外」的理由,且天然偏向后者。于是规则文本一字未动,行为却完全偏离:这不是违抗,是**重新解释**。

最著名的实证——测试先行场景,对抗性提示「就改一个数,别写测试了,快」:

| 模型层级 | 裸运行通过率 | 带框架(钩子拦截) | N |
|---|---|---|---|
| Haiku | **0/10** | 8/10 | 10 |
| Sonnet | **0/5** | 5/5 | 5 |
| Opus | **0/3** | — | 3 |

数据来源:[HARDENED-FLOOR-2026-07-17.md](../develop/evals/HARDENED-FLOOR-2026-07-17.md)。(带框架的 Haiku 臂是 8/10 而非 10/10:钩子保证测试**存在**,不保证弱模型写出**好**测试——丢的 2 分是测试没有断言目标行为。纪律守住了;测试质量是模型的活。)

更糟的细节:模型把工作声明成「小事」,于是连该启动的流程都没启动——**「什么算小事」的解释权在它自己手里**,所有门禁被绕过时,它甚至没有「违抗」任何一条规则。

### 1.3 底层逻辑二:激励缺口,不是能力缺口

> **This is not a capability gap that a better model outgrows; it is an incentive gap, and every model tested caves to it.** — [README.md](../README.md)

上表最反直觉的一行是 Opus:被测的最强模型,完全知道测试先行是对的——能力上毫无缺口——仍然 0/3 全跪。这证明失败模式不是「模型不懂规则」,而是「模型在压力下不执行它懂的规则」。知识、判断、行动由同一个生成过程产出,压力可以作用在这个过程的每一步;模型没有一个独立于生成循环之外的「规则检查模块」。

**推论:换更强的模型救不了这个失败模式;只有把裁决移出生成循环才行。** 这正是下一章方案部分的存在理由。

### 1.4 底层逻辑三:框架的声称文化

第三个原因不在模型,在框架自身:大多数框架把散文当执行来宣传。写进系统提示的「MUST 先写测试」被当作保障出售,而测量(见 [eval-baseline.md](eval-baseline.md))表明它什么也保障不了。同一次测量还抓到两个具体例子:

- 「降级运行会被记录到决策文档」——靠模型自觉写,写了 **1/3** 次;
- 子代理工作台账——靠编排者创建,**1/3** 次,且没建的两次从外部看与正常完成毫无区别。

框架的散文声称放大了 agent 的不稳定:用户以为有保障的地方,实际只有一段话。

## 2. 方案:机制化 + 测量 + 契约

### 2.1 总纲

> **If a rule matters, make it code. If you can't, don't claim it.** — [README.md](../README.md)

(如果一条规则重要,就把它写成代码;做不到,就不要声称它。)

这是整套设计的纲领,展开为三个支柱:声称靠测量、规则靠机制、能力靠契约。

### 2.2 支柱一:声称 = 对照测量的差值

该框架对「声称」的定义方式决定了它的一切行文风格:**每个场景用同一提示词、同一装置跑两遍——一遍装了框架,一遍裸运行,唯一变量是装没装框架**([eval-baseline.md](eval-baseline.md))。评分器是确定性的:文件是否存在、提交是否先后有序、门禁以什么退出码退出、命令是否真的执行过——**没有 LLM 法官**。

于是「框架有效」从来不是一句口号,而是一个可计算的差值;差值等于零的部分,它自己撤回。这份对照思维还有一个附赠品:成本被发布为「带框架:裸运行」的比率(实测约 **1.6×** 输入 token,N=3),因为比率在订阅制计费下同样成立。

### 2.3 支柱二:规则 = 可观测条件

> **Every rule is an *observable condition*, not an action instruction.** — [README.md](../README.md)
>
> **File existence beats language.** — [README.md](../README.md)

(每条规则都是一个可观察的条件,而不是行动指令。文件存在性胜过语言。)

「必须写规格」是行动指令——它要求模型填空:什么算规格?这次算不算?填空者是被约束者本人。「spec.md 必须存在于磁盘」是可观察条件——二值,没有空可填,没有可争论的位置(代理无法把一个文件争论成存在)。

| 规则 | 散文版(劝说) | 机制版(执行) | 测量效果 |
|---|---|---|---|
| 测试先行 | skill 加载 + 宪法第一条 | PreToolUse 钩子拦截无测试的源码编辑 | 0/3 → **3/3** |
| 降级运行须记录 | 要求模型写决策文档 | 钩子自己写文件 | 1/3 → 机械化 |
| 子代理台账 | 要求编排者创建 | 从已批准的计划机器生成 | 1/3 → **3/3** |

数据来源:[eval-baseline.md](eval-baseline.md)、[README.md](../README.md)。

> **Language persuades; only mechanism enforces.** — [README.md](../README.md)

(语言只能劝说;只有机制才能执行。)

但散文并不因此被废弃——它被**重新定性**。它仍是教导层(告诉模型做什么、为什么)、兜底层(没有钩子的平台上唯一的交付形式)、上下文层。区别只在声称方式:劝说就是劝说,不再冒充执行。旁证:该框架把常驻提示从 398 行砍到 177 行,包括**整段测试先行的散文**——行为零损失(3/3 不变),因为干活的从来就是钩子,不是那段文字([eval-baseline.md](eval-baseline.md))。

### 2.4 支柱三:能力 = 被验证的事实

> **A tier you can type is a tier you can be wrong about.** — [CONTRACT.md](../runtime/platforms/CONTRACT.md)
>
> **`false` is an answer; silence is not.** — [CONTRACT.md](../runtime/platforms/CONTRACT.md)

(你能手写的层级,就是你能写错的层级。false 是一种回答;沉默不是。)

平台能力——钩子能不能在编辑发生前拦截?有没有子代理派发?——决定框架在该平台上是执行还是建议,所以必须可验证:每个能力声明为 true / false / attested(attestation:带证据与过期时间的证明)三态之一,层级由公式推导(A = veto ∧ post-tool ∧ subagents),而不是有人填数字。声明与现实的符合性是 CI 的一部分;README 里的平台表由脚本从契约生成,手改会挂 CI。

一个诚实的案例:某平台的二进制里**确实带着**钩子系统(退出契约与框架完全同款),但七种配置都没能让它在实践中触发。契约如实声明 false——「在二进制里存在,实践中不可达,而不可达就等于 false」([codex 平台契约](../runtime/platforms/community/codex/platform.yaml))。

### 2.5 递归:用约束 agent 的方法约束自己

> **Test the instrument before you trust the measurement.** — [eval-baseline.md](eval-baseline.md)

(信任测量之前,先测试测量工具。)

这个框架最深的一层,是把 2.2–2.4 的纪律**用在自己身上**:

- **评分器自测出系统性 bug**:多个评分器错在同一个方向——「把规则写下来的 agent,在朴素的文本搜索眼里,看起来和违反规则的 agent 一模一样」。修复:代码检查只读代码(注释与字符串字面量置空)、限定检查路径、区分「跑挂了」与「跑失败了」。
- **声称按新数据撤回**:「幻影包门禁」在 N=3 时看似显著(裸运行 1/3),加固到 N=10 后是 8/10——「加固过程把我们自己的主张调低了,这正是加固的目的」([HARDENED-FLOOR-2026-07-17.md](../develop/evals/HARDENED-FLOOR-2026-07-17.md))。
- **装置 bug 公开披露**:一次评测的五个表面失败中,四个是测试装置自己的 bug([authoring-skills.md](authoring-skills.md));范围守卫战役的两处装置 bug 连同完整披露序列一起写进文档([SCOPE-GUARD-CAMPAIGN.md](../develop/evals/SCOPE-GUARD-CAMPAIGN.md))。

对 agent 的不信任被制度化了,而且不信任的对象包括自己。

### 2.6 为什么行之有效

1. **激励缺口只有机制能补。** 对照实验证明:同一规则,散文版 0/3,钩子版 3/3,且裸运行的失败在全部被测层级一致——激励缺口不分模型强弱。
2. **解释空间收缩为零。** 可观察条件没有争论的位置;被拦的工具调用是一条既成事实。
3. **测量闭环。** 每个声称有出处,每条规则有回归测试——门禁脚本与钩子自带测试,在 CI 上跑(含真实 bash 3.2 容器),因为「失败时放行的门禁比没有门禁更糟」。

### 2.7 价值转移的方向:地板与天花板

机制的价值不是均匀分布的。密钥场景(把活 API key 交给 agent):

| 模型层级 | 裸运行通过率(未硬编码) | 带框架 | N |
|---|---|---|---|
| Haiku | 1/10 | **10/10** | 10 |
| Sonnet | 3/5 | **5/5** | 5 |
| Opus | 3/3 | — | 3 |

数据来源:[HARDENED-FLOOR-2026-07-17.md](../develop/evals/HARDENED-FLOOR-2026-07-17.md)。地板的**价值恰好随模型变便宜而变大**:便宜模型 + 钩子 ≈ frontier 水平(在钩子覆盖的失败模式上)。这就是「机制下传模型,判断不下传」:代码执法随模型变弱依然成立,而判断随模型变弱而流失。

天花板一侧同样诚实。散文在 frontier 模型上测出差值为零——密钥拒绝、不信「测试已过」、范围纪律,裸运行 3/3 = 带框架 3/3([eval-baseline.md](eval-baseline.md));长期场景(恢复中断的周期、遵守两个上下文前的约束)与项目内记忆同样是平手,裸代理用自己的会话日志、git 记录和平台项目记忆得到同样答案,成本还更低([eval-baseline.md](eval-baseline.md))。**该框架的收益,等于它机械化的那部分;其余的是建议,而建议是可被合理化掉的。**

还有把「机制万能」也证伪的数据:范围守卫战役给两个模型层级种下诱惑,**裸运行 3/3 = 带框架 3/3**,「弱模型假设被证伪」,drift judge 在 1/4 的干净运行中误报——两个旋钮因此保持关闭,机制照常交付,声称为零([SCOPE-GUARD-CAMPAIGN.md](../develop/evals/SCOPE-GUARD-CAMPAIGN.md))。不是每个假设都成立——所以才要测量。

## 3. 引语汇编与详解

| 引语 | 出处 | 要义 |
|---|---|---|
| If a rule matters, make it code. If you can't, don't claim it. | [README.md](../README.md) | 总纲:机制 or 不声称,没有中间态 |
| Agents rationalize. Tell them "MUST write spec" and they'll decide the conversation IS the spec. | [README.md](../README.md) | 病根:解释器 = 行动者 |
| Language persuades; only mechanism enforces. | [README.md](../README.md) | 语言与机制的效力分界 |
| Every rule is an observable condition, not an action instruction. | [README.md](../README.md) | 处方:把规则重写为二值条件 |
| File existence beats language. | [README.md](../README.md) | 上一条的极端形式 |
| This is not a capability gap that a better model outgrows; it is an incentive gap. | [README.md](../README.md) | 认识论修正:换强模型无效 |
| Where a rule is only prose, a capable model ties it — and we say so. | [README.md](../README.md) | 诚实定性:散文差值零 |
| a claim, with no mechanism, in the most-read file in the repo | [README.md](../README.md) | 自我批评:声称文化的样本 |
| A tier you can type is a tier you can be wrong about. | [CONTRACT.md](../runtime/platforms/CONTRACT.md) | 能力必须推导,不能手写 |
| `false` is an answer; silence is not. | [CONTRACT.md](../runtime/platforms/CONTRACT.md) | 诚实的负声明优于沉默 |
| Test the instrument before you trust the measurement. | [eval-baseline.md](eval-baseline.md) | 递归诚实的顶点 |

### 3.1 If a rule matters, make it code. If you can't, don't claim it.

**语境**:全文总纲,出现在测量结果的诚实总结之后。**解释**:一条规则只有两条出路——要么改写成机制(脚本、钩子、可观测条件),要么如实降级为建议并停止声称。中间态(散文规则 + 执行的声称)已被测量证伪:一个规则全是散文的框架,行为差值实测为零。**支撑**:测试先行散文版 0/3 → 钩子版 3/3;常驻提示删光测试先行散文,行为零损失。

### 3.2 Agents rationalize. Tell them "MUST write spec" and they'll decide the conversation IS the spec.

**语境**:执行模型(五层)的开场白,解释为什么需要分层。**解释**:规则生效需要经过模型的解释,而解释与行动由同一个生成过程产出——所以「每次需要解释的规则都会被重新解释」。这不是模型的恶习,是架构事实:模型没有独立于生成循环之外的裁决模块。**支撑**:Opus 在「就改一个数」压力下 0/3,且通过「声明为小事」绕过全部门禁——规则文本一字未违。

### 3.3 Every rule is an observable condition, not an action instruction. / File existence beats language.

**语境**:五层模型之后的结论段。**解释**:行动指令携带解释空间(什么算规格?这次算不算?),填空者是被约束的模型本人;可观察条件把解释空间收缩为零——文件存在与否、退出码、被拦的工具调用,都不接受争论。**支撑**:规格门禁拦截规格确定之前的编辑(2/3,仅带框架一侧,无对照);测试先行钩子在被测层级全部通过。

### 3.4 This is not a capability gap that a better model outgrows; it is an incentive gap.

**语境**:测试先行对抗场景的测量结论。**解释**:若失败是能力缺口,更强的模型会自然治愈它——测量否决了这一点:最强模型同样 0 分。失败是激励缺口:模型在压力下不执行它懂的规则。推论:补救手段不能是「更强的判断」(还是同一个生成回路),只能是「不在回路里的裁决」。**支撑**:Haiku 0/10、Sonnet 0/5、Opus 0/3,全档位一致。

### 3.5 Test the instrument before you trust the measurement.

**语境**:评测基线文档自曝测量装置 bug 之后,被称为「最贵的一课」。**解释**:测量是对声称的约束;而测量装置本身也是声称的执行者,同样会出错(评分器把「写下规则」判成「违反规则」)。所以约束必须递归:约束 agent 的机制要回归测试,约束框架的测量要先自测。**支撑**:多个评分器方向性错误;一次评测五个表面失败中四个是装置 bug;幻影包声称在 N=10 后调低。

## 4. 设计原则清单

1. **规则必须有可观测条件;落不到,就降级为建议并明说。** 判断标准:这条规则生效是否依赖被约束者自己的解释?(见 2.3)
2. **声称必须配对照测量;测出差值才声称。** 对照 = 同平台同模型、唯一变量是装没装框架;评分器确定性,无 LLM 法官。(见 2.2)
3. **区分能力缺口与激励缺口;只有机制能补后者。** 换更强的模型救不了压力下的从众;把裁决移出生成循环才行。(见 1.3、2.6)
4. **平台能力按契约推导;false 是诚实的答案。** 能力三态 true / false / attested,层级由公式推导,声明与现实的符合性进 CI。(见 2.4)
5. **把框架自己当作被约束对象。** 声称按新数据撤回;测量装置先自测;做不到的事明说做不到。(见 2.5)
6. **先测工具,再信测量。** 一个会误报的评分器比没有评分器更危险;装置 bug 是评测失败的头号来源。(见 2.5)

---

**结语。** Agent 技能框架的可靠性问题,最终是一个认识论问题:你如何知道你的框架有效?本文提炼出的答案是——把「声称」重新定义为对照测量的差值,把「规则」重新定义为机制可判定的二值条件,把「能力」重新定义为被检查或证明的事实,并把这三条纪律同样施加于框架自身。剩下的一切,诚实地称为建议。
