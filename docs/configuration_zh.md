> **本文档是 [`configuration.md`](configuration.md) 的中文翻译。** 如与英文原版有出入，以英文原版为准；翻译可能滞后于原版更新。

# 配置 Sage：`.sage/config.yaml` 参考

`sage init` 会把 `.sage/config.yaml` 写入你的项目。它是 Sage 执行管控、审查
与自动化的一切的唯一总枢纽。本指南记录代码库实际读取的每一个键——
它做什么、由谁读取它、它的默认值，以及处于执行模型之下的代理是否
被允许改动
它。

以下所有内容都由两条原则塑造：

- **开关随版本发布，数字做决定（ADR-14）。** 一个取值未经测量的功能
  默认发布为**关闭**，由测量结果决定默认值——无论
  方向如何。审查循环 v2 的各键就是这样挣得默认值的；
  scope guard 的各键在 2026-08-02 做过测量后**保持关闭**，
  因为它们要防止的漂移在六次裸跑中没有出现，这六次裸跑覆盖了两个
  模型层级。
- **代理不能降低自己的底线。** 当 `hard_enforcement: true` 时，
  config-gate 钩子会阻止代理以任何会削弱执行管控的方式编辑
  这个文件。人类在自己的编辑器里修改执行管控——这个操作从不经过工具调用，
  所以门禁永远看不到它。

## 文件的读取方式

Sage 的钩子解析这个文件时，刻意使用简单的逐行读取器，
而不是 YAML 库。这样换来了三个你应该了解的属性：

- **键的第一次出现生效。** 重复的键不会被合并——
  而且 config-gate 会拒绝*创建*一个用不同取值重复声明同一个执行管控
  键的文件（一颗"读取器分歧炸弹"）。
- **保持规范写法。** 标志默认值（`quality_locked`、
  `autonomous`、`subagents`）只有在严格写成 `key: true` 时才被认可——
  小写、一个空格、末尾无多余内容。`True`、`"true"`、`yes` 以及
  行尾注释在那里会被读作*没有默认值*。其他键可以容忍
  引号和行尾的 `# comments`，但规范写法永远有效。
- **注释是自由的。** 以 `#` 开头的行永远不会被当作键读取。

---

## 身份与平台

由 `sage init` 写入；很少手工编辑。

| Key | 默认值 | 作用 |
|---|---|---|
| `sage-version` | 已安装的版本 | 哪个框架版本初始化了这个项目。由 `sage update` 维护；版本漂移工具会读取它。 |
| `project-name` | 自动检测 | 生成文档中使用的显示名称。 |
| `detected-stack` | 自动检测 | `sage init` 嗅探到的技术栈（仅供参考）。 |
| `platforms` | 自动检测 | 生成哪些平台的运行时（`["claude-code"]`、`["opencode"]`、……）。决定 `sage update` 重新生成什么、`sage worktree` 播种什么。 |
| `command_prefix` | `/sage` | 在支持斜杠命令的平台上的命令前缀。 |

## 质量链

| Key | 默认值 | 作用 |
|---|---|---|
| `auto_review` | `true` | 在规格/计划获批时，一个全新上下文的子代理会在工作继续前审查该工件（前提是平台能派发子代理）。`false` 跳过独立审查——跳过会被明确宣布，绝不会静默。 |
| `auto_qa` | `true` | 完成时的独立 QA 子代理。没有它，一个周期不能*静默地*完成：清单的 `qa:` 字段必须记录 `passed` 或一次已声明的跳过（R29——spec-gate 强制执行这一点）。 |
| `independent_gate3` | `true` | 门禁 3（代码质量）在全新子代理中运行，而不是自我审查。`false` 表示代理审查自己的代码，Sage 会如实说明。 |

## 执行模型：总开关与各门禁

这些就是 config-gate 保护的键。下表列出每个门禁在该键缺失时的
默认*读取结果*——这正是升级安全的原因：
一个从未听说过某个键的项目绝不会被突然拦截。

| Key | 新项目 | 缺失时表示 | 门禁范围 |
|---|---|---|---|
| `hard_enforcement` | `true` | 关闭 | 总开关。没有它，下面的一切都不会生效。由 `sage update` 升级的项目会以 `false` 的形式补上它并附提示——执行管控绝不会让既有工作流措手不及。 |
| `tdd_enforcement` | `true` | 关闭 | TDD 门禁：源码编辑会被拦截，直到有一个测试被改动/未跟踪，或上一次提交只包含测试。逃生通道：周期清单上的 `tier: tier1`，或这个键。 |
| `secrets_gate` | 开启 | 开启 | 源码中的凭据会被拦截（按供应商特征匹配的模式；`.env` 和测试夹具放行；标记为现用的密钥除 `.env` 外一律拦截）。`false` 是明确的退出选项。 |
| `verify_gate` | 开启 | 开启 | 携带代码的提交要求本会话的测试证据。`false` 表示退出。 |
| `bookkeeping_gate` | 开启 | 开启 | 手工编辑活动周期的 `manifest.md`/`decisions.md` 会被重定向到单命令写入器 `manifest.py close-out`。`false` 表示退出。 |

**config-gate 阻止代理写入的内容**（人类只能在带外
操作）：关闭 `hard_enforcement`；写入 `secrets_gate`/`verify_gate:
false`；移除 `tdd_enforcement: true`；在 v2 激活期间削弱审查底线
（`review_loop.mode` v2→v1、`witness_capping` 关闭）；在 scope gate 处于
启用状态时降低 `scope_gate` 的等级或翻转 `implicit_test_scope`；在
scope judge 开启时关闭 `scope_judge` 或改动任何 `judge_*`
旋钮；以及制造上述任何键的矛盾重复项。
明显的 Bash 规避手段（重定向/`sed -i` 把开关写为关闭）同样会被
拦截。

## Scope Guard（经过测量，默认关闭）

Scope Guard 把获批计划中声明的文件列表变成机器
底线。**两个旋钮都是关闭的，2026-08-02 的测量结果也建议保持现状**——
不是因为这套机制未经证实但前景可期，而是因为
它要防止的失败并没有发生：在两层模型上以 N=3 测试的 L3
裸跑得 3/3、门禁下得 3/3，零误拦截。如果你仍然想要这道底线，就打开
`scope_gate`（它无害且快速）；但不要指望它能抓住什么，
也不要宣称它能。完整数据和理由见：
[SCOPE-GUARD-CAMPAIGN.md](../develop/evals/SCOPE-GUARD-CAMPAIGN.md)。

在计划获批时，工作流会运行：

```bash
python3 sage/runtime/tools/manifest.py scope derive .sage/work/<cycle>/manifest.md
```

它把每个计划任务的 `Files:`（以及 [DOC] 任务的 `Output:`）解析成
清单 frontmatter 里的一个 `scope:` 块。这个块——绝不是计划本身——才是
门禁实际执行的对象。

| Key | 默认值 | 取值 |
|---|---|---|
| `scope_gate` | `off`（缺省） | `off` \| `standard+` \| `all` |
| `implicit_test_scope` | `true`（缺省） | `false` 要求测试必须在计划中声明 |
| `scope_judge` | `false`（缺省） | `true` 启用顾问式后台 judge——4 次干净运行中测得 1 次误报；检出率未经测量 |

### `scope_gate` 的语义

使用 `standard+` 时，在活动周期的派生范围之外进行 Edit/Write
会以退出码 2 结束，并给出两条合法出路：

1. `manifest.py scope add-collateral <path> --task TN --reason "…"`——一个
   额外的路径，会被记录；该工具会自己写 decisions.md 的那一行，并
   拒绝没有字面前缀的 glob（全范围授权不算是
   collateral）。
2. 询问用户，修改计划的 `Files:` 行，然后运行
   `scope derive --refresh`——旧→新的差异（包括新增的 glob）会
   被记录在 decisions.md 中。

范围变更必须经过工件，绝不能静默地通过 diff。

*永远不会*被拦截的：`.sage/` 和 `sage/` 下的路径、项目之外的
路径、Tier-1 工作（没有清单）、`standard+` 下的 `tier: tier1` 周期
（`all` 对它们也生效）、属于另一个检出目录的周期
（并行会话/已收获的工作树），以及——在
`implicit_test_scope: true` 时——witness/TDD 测试：专用测试根目录下的
（`tests/`、`test/`、`__tests__/`、`spec/`）的任何东西，或者测试文件
对应的被测源码属于范围内。

有多个活动周期时，由它们范围的**并集**决定——只要任何一个
周期批准，编辑就被允许。每个周期的范围在
生效前都要做完整性校验：同目录的 `plan.md` 必须存在，且
声明至少一行 `Files:`/`Output:`，其声明哈希必须
与清单的 `derived_from` 一致。不一致时（派生后计划被改过）
周期仍保持启用，但范围是已记录 glob 与计划当前声明
的交集，且每一次被允许的编辑都会附带警告，
提示 `--refresh` 命令。门禁开启但范围从未派生过的周期
会在每次编辑时大声警告，而不是静默地
解除武装。

与其他门禁同一口径声明的残余风险：经由 bash 的
写入完全绕过 Edit/Write 匹配器（judge 开启时由 scope
journal 部分覆盖，审查时的 diff 检查也会覆盖），另外，
故意伪造的计划+清单组合如果*公开声明*宽泛范围，就能
击穿并集——这是两处审查不可能漏掉的工件写入。这些门禁是
合理化漂移之下的底线，不是沙箱。

### `scope_judge` 及其旋钮

judge 是针对路径门禁看不见的漂移所做的顾问式后台检查
——即在范围内文件*内部*的离题工作。它把工具调用记入日志
（周期目录里的 `scope-journal.jsonl`，包括 Bash），当事件积累到
足够多时用便宜模型对一段有界窗口做一次推理，在
判定为 `drift` 时向下一次钩子返回注入**一条**纠正。它从不
拦截。它在 claude-code 和 opencode 上运行——同一套运行时，两条投递
线路：claude-code 把纠正作为 PostToolUse
`additionalContext` 返回；opencode 适配器则把它附加到下一条工具
结果之后（该能力有实时注入漂移的会话记录作证，
`docs/attestations/opencode-context-injection-midstream-2026-08-04.md`，
有效期至 1.4）。有能力和有效果是两回事：E-JUDGE-1 只在
claude-code 上测过——在那里它没有通过精度标准，这就是
该旋钮发布为 `false` 的原因——而且它从未在 opencode 上运行过。
底线在那里是可用的；它的必要性在任何地方都未经证实。

| Key | 默认值 | 含义 |
|---|---|---|
| `judge_window` | `10` | 每次推理的事件数——自上次判定以来，只会读取最后 N 条非子代理的日志条目。 |
| `judge_every` | `8` | 每积累 N 条日志事件，一次推理才获得资格。事件驱动——绝不靠定时器。 |
| `judge_cooldown` | `15` | 每 N 条日志事件最多注入一条纠正；重复注入还需要一个*新*的理由。 |
| `judge_timeout` | `60` | judge 模型调用被终止前的秒数。被终止的推理记录 `insufficient-evidence`，绝不会是 `drift`。 |
| `judge_cmd` | `auto` | judge 的模型命令，数据包从 stdin 传入。在 claude-code 上，`auto` → `claude -p --model haiku`。在 opencode 上，`auto` 按以下顺序解析并在命中时停止：**1.** 本文件中显式的 `judge_cmd`——逃生通道，主要用于测试；**2.** opencode 配置（项目级或全局）中名为 `sage-scope-judge` 的用户自定义代理，**且带有 `model` 绑定**——没有模型的代理条目视为未定义，因为 judge 绝不能解析成"继承会话模型"；**3.** 软失败——该次推理记录 `insufficient-evidence`（绝不会是 `drift`），并有一条一次性日志说明确切指定方法。不会推断任何模型；在指定之前 judge 保持空闲。judge 启用期间受保护。 |

在 opencode 上，指定 judge 的模型就是一个配置块——下面
是模板，由你撰写，绝不自动生成（自动生成的代理等于
Sage 替你挑选付费模型，更糟的是，一个无模型的条目会
继承主模型）：

```jsonc
// opencode.json
"agent": {
  "sage-scope-judge": {
    "model": "<provider>/<cheap-model>",
    "permission": { "edit": "deny", "bash": "deny" }
  }
}
```

`permission` 块是承重结构，不是装饰：无头代理
的调用确实会拿到工具（[V-D]，2026-08-04），而这一对 deny 正是
让 judge 的会话保持只读的关键。跨平台的这种不对称是
设计使然，不是缺陷：claude-code 的 `auto` 解析到平台规范的
便宜层级，因为它确实存在；opencode 没有规范的便宜模型，
所以显式指定代理在那里才是正确的解析方式。

安全不变量（全部经过确定性测试）：judge 自己的模型调用
绝不会再次触发判定（`SAGE_JUDGE` 守卫）；同一时间每个周期
只允许一次推理；整机上限为 2；子代理事件会记日志，但绝不会
被判定或纠正——一个作用域限于数据包的实现者收到周期范围
的纠正，是被带偏而不是被帮助。每次注入都会写自己的
decisions.md 审计行，每周期成本合计会在收尾时打印。

### 启用 judge：从头到尾

两个平台的共同前提：`python3` 在 PATH 中（judge 运行时是
Python；没有它，这条线路会失败放行、什么都不运行），并且
恰好一个活动周期——遇到两个周期时 judge 宁愿停手，也不
去猜某次编辑属于哪个。

**claude-code** 只需两步：`sage init`（已有项目则用 `sage update`）
安装钩子，然后在 `.sage/config.yaml` 中写 `scope_judge: true`
启用它们。`judge_cmd: auto` 解析到平台的便宜层级（haiku），
无需其他配置。

**opencode** 多一步——指定模型：

1. 新项目运行 `sage init --platform opencode`，已有项目运行 `sage update`。
   两者都会写入执行管控适配器
   （`.opencode/plugin/sage.js`）、门禁脚本
   （`.opencode/sage-hooks/`），并把 judge 运行时内置到
   `sage/runtime/tools/scope_judge.py`——适配器解析的就是这个路径。
   已有项目绝不需要重跑 `init`：`sage update` 会用你已安装的
   框架整体替换内置的 `sage/`，
   并重新生成平台文件，而 `.sage/` 项目状态
   （周期、配置、decisions）原样保留——在一个
   真实运行的 1.3.10 项目上验证过，它升级后带着完整的 judge 线路。
   **检查两者都已落地**：`.opencode/sage-hooks/sage-scope-gate.sh` 和
   `sage/runtime/tools/scope_judge.py`。`init` 和 `update` 内置的都是
   你*已安装*框架里的内容，如果框架早于
   Scope Guard 的移植版本，就会得到一个没有 judge 的安装且无任何报错——
   线路按设计失败放行，所以缺失是静默的。文件缺失
   意味着：先更新已安装的框架本身（重跑
   安装程序），再运行 `sage update`——从同一个过时的框架重跑 `init`
   毫无意义。
2. 指定 judge 的模型：把上面展示的 `sage-scope-judge` 代理块
   加入 `opencode.json`/`.jsonc`（项目级或全局），配一个
   你愿意付费的便宜模型。这是 `auto` 唯一接受的
   方式——不指定，就不花钱。
3. 启用它：在 `.sage/config.yaml` 中写 `scope_judge: true`。从这一刻起，
   `judge_*` 旋钮就受 config-gate 保护，防止代理削弱
   它们；你自己仍然可以编辑这个文件。

在周期内工作时你应该看到的：每次工具调用对应一行 JSONL
（位于 `.sage/work/<cycle>/scope-journal.jsonl`，最快的健康检查方式）；
判定为 `drift` 时，下一条工具结果会附加一条以 `Sage scope-judge:` 开头
的纠正，并带有 decisions.md 审计行；
周期收尾时输出 token 合计。如果你启用了 judge 却没在
项目级或全局*任何一处* opencode 配置里指定模型，日志会得到
内容为 `insufficient-evidence` 的判定行，外加一条笔记准确告诉
你要定义什么——judge 会大声闲置，绝不猜测。全局
指定适用于你启用的每一个项目，这很方便，也值得
在疑惑某个临时项目为什么在花钱之前了解。

成本形态（opencode 特有）：每次推理都会在项目里启动一个真实的
`opencode run` 会话，因此你的项目前导内容（内联了技能的 AGENTS.md）
会随 judge 数据包一起被载入——一次标准 init 观察到
每次推理约 24k 输入 token，而数据包只有约 2k。这不是隐藏的：
SG-19 在日志中记录每次推理的真实用量，并在收尾时
合计，`judge_every` 就是你的节流阀。已在
opencode 1.18.12 上端到端验证过
（`docs/attestations/opencode-context-injection-midstream-2026-08-04.md`）。

## 审查循环（v2：经过测量的默认值）

`review_loop` 把"审查-修改"的判定写入代码：发现的问题落入
机器拥有的账本，每次 CONTINUE/STOP 都是计算出来的，不是凭感觉。
自从它的翻转标准经过测量且保持成立，v2 就是默认值；既有
项目被 `sage update` 固定为 `mode: v1`，删除这行固定
即可选择加入。

```yaml
review_loop:
  mode: v2                  # v2 (default) | v1 restores the classic loop
  major_budget: 0           # open majors tolerated at stop (v1: always block)
  iteration_cap: 5          # v1 value: 10
  escalate_after_stalls: 2  # non-improving rounds before ESCALATE
  witness_capping: true     # false restores severity-as-reported
  scope_check: true         # false restores v1 (no diff-scope check on fixes)
  review_model: inherit     # inherit | cheap (savings unclaimed until measured)
```

块*缺失*时按 v2 处理；在 v2 激活期间，`mode` 和 `witness_capping`
属于执行底线的一部分。

opencode 上的审查模型：`review_model` 管的是 claude-code；
在 opencode 上，审查器的模型绑定方式与 judge 相同——通过
代理指定。生成的指令会把独立审查作为
`sage-reviewer` 代理来派发（绝不用 `general`，它没有
绑定，会继承主模型），所以请把它绑定在
`opencode.json`/`.jsonc`：
`"agent": { "sage-reviewer": { "model": "<provider>/<model>" } }`。

## 执行标志的默认值

`/build` 系列标志可以从配置中给定默认值。**只认规范写法**——
必须严格写成 `key: true`，否则默认值被静默忽略（正是这种
严格性让 Bash 和 Python 读取器逐字节
保持一致）：

| Key | 标志 | 开启的功能 |
|---|---|---|
| `quality_locked` | `--quality-locked` | 审查-修改循环在每个检查点运行，直到干净为止。 |
| `autonomous` | `--autonomous` | 检查点自动解决（决策仍会记录）。 |
| `subagents` | `--subagents` | 每个任务配备全新实现者 + 独立审查者（平台允许时；拒绝时会明确宣布，R97）。 |
| `parallel` | `--parallel[=N]` | 依赖感知的并行实现车道（A7）。需要 `subagents`；没有它时的拒绝会明确宣布。默认上限 2 条车道，硬上限 4（`--parallel=9` 会被大声钳制）。派发由 `lanes.py` 根据派生出的 `task_graph:` 决定——声明的文件有重叠就串行化，非 `[P]` 任务单独运行。不做任何墙钟时间或成本承诺：并行模式的行为将由 E-PAR 测量（已编写，尚未运行）——在那之前这只是机制，不是提速承诺。 |

### 并行车道调优（A9）

两个旋钮，都由编排器读取（不是由钩子——它们塑造
的是派发行为，不是执行管控）：

| Key | 默认值 | 含义 |
|---|---|---|
| `parallel_stagger_seconds` | `0` | 车道派发之间的间隔秒数——包括一条车道以 `errored`（基础设施/限流）死亡后的那一次不计入评分的重试。突发式并发正是触发限流的方式；把这个值设成你的供应商能承受的程度。 |
| `parallel_budget` | （未设置） | 每轮突发任务的支出上限，以 token（`400000`）或货币（`"USD <amount>"`）计，由编排器追踪。耗尽意味着：进行中的车道会完成，**不再启动新任务**（`lanes.py schedule --budget-exhausted`），被搁置的任务标记为 `budget-stopped`——这是明确的记录，绝不是被静默截断并判为失败。未设置 = 无上限。 |

每轮突发任务的本体咨询（候选车道之间的模块耦合度，
借助 sage-memory 的代码图谱）没有旋钮：sage-memory 可用时
它就运行，不可用时大声宣布——未经检查的
耦合绝不会被读成"已检查且干净"。

### 规划器/实现器模型拆分（opencode）

把会话——规划器、编排器、判定——运行在你的
强模型上，把每个任务的派发路由到你选择的层级。在
opencode 上，这种路由和 judge、审查器用的是同一套指定契约：
一个角色以具名代理身份派发，**当且仅当你把该代理绑定到
一个模型**；没有模型的条目视为未绑定（[V-E]：
无模型代理可以正常派发，并静默继承主模型——这正是
这条规则要防止的那个陷阱）。未绑定的角色保持今天的
行为：照常派发，继承会话模型。

```jsonc
// opencode.json — all three optional, each independently
"agent": {
  "sage-implementer":    { "mode": "subagent", "model": "<provider>/<capable-model>" },
  "sage-task-reviewer":  { "mode": "subagent", "model": "<provider>/<cheap-model>" },
  "sage-branch-reviewer": { "mode": "subagent", "model": "<provider>/<capable-model>" }
}
```

然后运行 `/build --subagents`。工作流会确定性地解析绑定
（`agent_binding.py`——由代码读取你的配置；模型
绝不猜测），并在任务账本的 `model:` 字段中记录每次
派发实际使用的模型，汇总在清单的核算页脚。
建议：把 `sage-task-reviewer` 指向与
`sage-reviewer` 相同的便宜层级——每任务审查是清单式核验，
这一类别经测量可以下放到便宜模型。派发不要求 `mode: subagent`
（[V-E]），但它能让角色代理退出主模型轮换。

**诚实的成本说明。** 子代理执行的机制已被证明
（E9/E10）；它的成本账刻意保持未测量，而现有证据
都来自会话模型上的统一派发——核算
页脚说"只是计数，不是结论"，正是这个原因。混合层级
的经济账*也*未经测量。所以：先跑一个周期，读页脚的
`Models:` 行和供应商账单得出每周期成本，与
形态相近的内联运行对比，只有在那之后才把这种拆分
设为你的默认。Sage 如实记录；它绝不会声称自己从未测量过的节省。

命令行标志永远优先：`--no-x` > `--x` > 配置默认值 > 关闭。

## 恢复会话的收尾经济性

这些键调节*恢复*会话需要重新付出的成本。默认值就是
恢复成本专项测量得出的精简设置；每个键的其他取值恢复
测量前的行为。完整理由：`cycle-protocol.md § Resume`
close-out economy`。

| Key | 默认值 | 含义 |
|---|---|---|
| `gate_review` | `combined` | 收尾时对整个周期 diff 做一次对抗性审查。`per-gate` 恢复为每个门禁各派发一次；`off` 跳过。 |
| `batch_bookkeeping` | `true` | 记账就是那一条 `manifest.py close-out` 命令，而不是增量的手工编辑（bookkeeping-gate 会机械地强制执行这一点）。 |
| `trust_inherited_red` | `true` | 已记录为失败的测试不会为了再次见证失败而重跑——写代码，确认变绿。 |
| `resume_memory` | `skip` | 恢复时跳过记忆搜索/存储（在该时间尺度上测量为零收益）。`keep` 恢复两者。 |
| `resume_test_cadence` | `lean` | 每步定向测试；收尾时跑一次完整套件。`full` 每个任务都重跑套件。 |

## 并行会话与工作树

| Key | 默认值 | 含义 |
|---|---|---|
| `isolation` | `branch` | `worktree` 让每个举措拥有自己的工作树（worktree），用于并行会话（[指南](parallel-sessions.md)）。 |
| `worktree_copy` | `[.sage/config.yaml, .sage/constitution.md, .sage/gates, .sage/agents.toml, .sage/prompts, .sage/scripts, .mcp.json]` | `sage worktree` 播种进新工作树的被 git 忽略的路径。 |
| `worktree_harvest` | `[.sage/work/*]` | `sage worktree remove` 收获回来的被 git 忽略的路径（末尾 `/*` = 每个子项各自独立）。没有它，`.sage/` 状态会随工作树一起消亡。 |

周期带有 `owner:` 字段，这样 `/continue`——以及 scope gate——会忽略
属于其他检出目录的周期。

## 多代理（可选块）

`sage multi-agent install` 添加——而 `remove` 删除——属于它自己的一个块：

```yaml
multi_agent:
  enabled: true
  installed_version: "<the framework version at install time>"
```

你绝不手工编写它；由安装器全权负责。它启用的完整跨模型
构建周期记录在 [multi-agent.md](multi-agent.md)。

## 一个完整的带注释示例

```yaml
sage-version: "<stamped by sage init from the framework's VERSION file>"
project-name: "acme-api"
detected-stack: [python]
platforms: ["claude-code"]
command_prefix: /sage

# Quality chain
auto_review: true
auto_qa: true
independent_gate3: true

# Enforcement (protected by the config-gate while the master is on)
hard_enforcement: true
tdd_enforcement: true
# secrets_gate / verify_gate / bookkeeping_gate default ON — only write
# them to opt out.

# Scope Guard — ships OFF until measured (ADR-14)
scope_gate: off              # off | standard+ | all
implicit_test_scope: true
scope_judge: false
# judge_window: 10           # the judge's knobs; protected while armed
# judge_every: 8
# judge_cooldown: 15
# judge_timeout: 60
# judge_cmd: auto

# Review loop v2 (the measured default)
review_loop:
  mode: v2
  major_budget: 0
  iteration_cap: 5
  escalate_after_stalls: 2
  witness_capping: true
  scope_check: true
  review_model: inherit

# Execution-flag defaults (canonical form only)
# quality_locked: true
# autonomous: true
# subagents: true
# parallel: true

# Parallel-lane tuning (read by the orchestrator, A9)
# parallel_stagger_seconds: 0
# parallel_budget: 400000

# Resume close-out economy (lean defaults, measured)
# gate_review: combined
# resume_memory: skip
# resume_test_cadence: lean

# Parallel sessions
isolation: branch
worktree_copy: [.sage/config.yaml, .sage/constitution.md, .sage/gates, .sage/agents.toml, .sage/prompts, .sage/scripts, .mcp.json]
worktree_harvest: [.sage/work/*]
```

## 故障排查

- **"sage-config-gate: this would turn OFF enforcement…"**——你（或
  代理）试图通过工具调用削弱一个受保护的键。如果这个
  变更确实是你想要的，请在你自己的编辑器里编辑 `.sage/config.yaml`。
- **"scope_gate is on but cycle X has no derived scope"**——该周期
  到达计划获批时没有运行过 `scope derive`。运行警告中
  打印的那条命令；在那之前门禁保持开放（大声地）。
- **"cycle X's plan changed after `scope derive`"**——计划的
  `Files:`/`Output:` 行被编辑过但没有刷新。仍被声明的
  glob 继续生效；运行 `scope derive --refresh` 重新派生并记录
  差异。
- **标志默认值被忽略**——检查规范写法：必须严格写成
  `subagents: true`，小写、一个空格、无行尾注释。
