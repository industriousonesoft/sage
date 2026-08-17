**本文档是 [`porting-sage.md`](porting-sage.md) 的中文翻译。** 如与英文原版有出入，以英文原版为准；翻译可能滞后于原版更新。

# 把 Sage 移植到新平台

**完成的定义是合规性套件通过。** 不是审查，
不是争论，也不是一场关于你的平台是否“支持
钩子”的 PR 讨论。你让检查通过，层级自然就出来了。

这是刻意的，而且与大多数框架的做法相反。
Sage 的主张是*执行*主张——“在测试存在之前，修改会被拦截”，
“审查是独立的”——而一个未经证实的执行主张
比没有主张更糟。它让用户以为受到了保护，实际却没有。所以
贡献界面是一套你能运行的套件，而不是一个你必须
说服的维护者。

---

## 1. 编写契约

`runtime/platforms/community/<your-platform>/platform.yaml`，schema v2。完整
schema 见：[`runtime/platforms/CONTRACT.md`](../runtime/platforms/CONTRACT.md)。

这八项能力不是特性。它们是执行的前提条件，
每写一个 `false`，就会失去某样具体的东西：

| 能力 | 没有它，Sage 会失去 |
|---|---|
| `context-injection` | 一切。没有它，Sage 根本无法运行。 |
| `command-delivery` | 显式调用。工作流必须手动打开。 |
| `native-skill-discovery` | 按需交付。技能必须被**内联**，指令文件会膨胀。 |
| `pre-tool-veto` | **核心产品。** 规则会变成文字，而文字被实测为零。 |
| `post-tool-events` | 审计追踪。降级运行将无法与干净运行区分。 |
| `subagent-dispatch` | 独立审查。否则每个审查者都是写出那段代码的代理。还有 `--parallel` 实现车道（A7）——它们并行化子代理派发，所以没有这项能力时两者会一起大声降级。 |
| `session-events` | 活动周期的自动接续。 |
| `context-injection-midstream` | 会话中途的纠正送达。范围评判者会降级为磁盘上的判决——没人能听到的检测。通道很少是显而易见的那一个：claude-code 的是一个有文档记载的钩子字段，opencode 的是实时工具结果对象（[V-A]，已于 2026-08-04 作证）——在声明 `false` 之前请先探测平台。 |

**从全部 `false` 开始。** 这不是悲观，这是正确的
起始位置：未经检验的能力就值 `false`。你会一次开启
一个，而每开启一个，你都必须去证明它。

八项全部声明。`false` 是一个答案；**沉默不是**，`--check` 会在
键缺失时判失败。“我们没有想过”和“它没有这个”在文件里
看起来一模一样，但对正在选择平台的用户来说含义截然不同。

## 2. 编写生成器

`runtime/platforms/community/<your-platform>/setup/generate-<your-platform>.sh`，
接收项目根目录作为 `$1`。

大部分是共享的，其中任何部分你都不应该重写：

```bash
source "$(dirname "$0")/../../../_shared/instructions-body.sh"
source "$(dirname "$0")/../../../_shared/constitution.sh"
source "$(dirname "$0")/../../../_shared/system-skills.sh"

emit_instructions_body > "$OUT"                       # the eager core
CONST="$(build_constitution_section "$CORE" "$PROJECT_SAGE")"   # merge the constitution
# … substitute __CONSTITUTION_PLACEHOLDER__ …
emit_system_skills_inline "$CORE" >> "$OUT"           # IF you have no skill discovery
```

**如果 `native-skill-discovery: false`，最后一行不是可选的。** 上下文
瘦身把约 220 行从常驻主体移进了技能。如果你的平台既不能
获取它们也不能内联它们，你的用户就没有那些内容——而
他们的指令文件却仍然指向它（“→ sage-gates 技能”），好像
他们真的有一样。

全部四个社区平台都恰好带着这个 bug 发布，是合规性套件
发现了它。不要重新发现一遍。

## 3. 声明你的工件落在哪里

```yaml
artifacts:
  instructions: GEMINI.md          # what your platform reads
  commands-dir: .gemini/commands   # omit if command-delivery is false
  skills-dir: .agent/skills        # omit if native-skill-discovery is false
  hooks-config: .claude/settings.json
```

合规性测试读取这份声明，而不是假设 claude-code 的布局。写错了，
套件会告诉你它找错了地方——这远比套件
悄悄什么都没检查要好得多。

## 4. 运行合规性测试

```bash
develop/conformance/run-conformance.sh <your-platform> --level 1,3 --report
```

**第 1 级**会生成一个真实项目并检查产出了什么。如果你声明了
`command-delivery: true`，你指定的目录里最好真的有命令。

注意，它也检查你的 **`false`**。一个声明
`command-delivery: false` 的平台绝不能悄悄发布命令。一份在
*安全*方向上撒谎的契约仍然是在撒谎，用户仍然无法信任它的
下一行。

**第 3 级**校验证明。**第 2 级**（实时探测）要花钱，在
发布工作流中运行。

## 5. 修复失败项：三种正当选择，没有第四种

1. **让检查通过。** 最好的结果。你的平台获得一项能力。
2. **为它作证。** 针对免费检查无法覆盖的真实事物：一份证据
   文件，内含运行记录和一个 `expires-release`。这是针对该主张的
   一笔*借款*，不是礼物——到期时，合规性会变红，直到有人
   重新探测它。
3. **把 `true` 改成 `false`。** 完全值得尊敬。你失去一个层级，
   你的用户失去一个特性——而他们是*知情地*失去，这比
   一个他们自以为拥有的特性更有价值。

没有第四种选择。尤其没有“写进 README 就完事”：
一项任何检查都无法证明、也没有任何证明背书的能力
**无法通过合规性**，而 README 里的那句话正是 Sage 在
评测抓住它失实之后，在 v1.2.0 从自己的文档里删除的东西。

## 6. 认领平台

```yaml
maintainer: "your-github-handle"
```

这是让生命周期时钟有意义的东西。**一个连续两个次版本
不合规的平台会被从生成的文档中移除。**
`maintainer: unclaimed` 意味着它变红时没人响应，而
一次移植就是这样悄悄变成一个无人兑现的公开承诺的。

---

## 你将得到哪个层级，以及为什么你很可能达不到 A

```
A  =  pre-tool-veto ∧ post-tool-events ∧ subagent-dispatch
B  =  pre-tool-veto ∧ context-injection
C  =  context-injection
```

层级是**推导出来的**，从来不是声明出来的。想要更高的层级，就去获得
能力——而不是改一个数字。（旧 schema 允许你输入 `tier: 1`，
而 claude-code 的配置里写着的恰恰就是这个，因为有人输入过 1。）

**`pre-tool-veto` 是那堵墙。** 当前四个社区平台
全部是 Tier C，原因都一样：没有钩子接口，所以
没有任何东西能拦截一次修改。如果你的平台不能允许外部进程在
工具调用*发生之前*拒绝它，Sage 就无法在其上执行任何东西，指令文件里
写再多的文字也改变不了这一点。v1.2.1 的评测实测了一个
规则只是文字的框架，发现行为差异为零。这就是
Tier C 的含义。

这件事值得说清楚，因为它是潜在移植者能知道的
最有用的信息：**如果你在选择为哪项能力而战，就为
否决而战。** 其他一切都是便利。那一个才是产品。
