> **本文档是 [`parallel-sessions.md`](parallel-sessions.md) 的中文翻译。** 如与英文原版有出入，以英文原版为准；翻译可能滞后于原版更新。

# 并行运行多个会话：综合指南

一份用 Sage 同时开发多件事的完整参考：
分支何时足够、何时需要工作树（worktree），以及
`sage worktree` 启动器如何工作、冲突守卫如何保护你，
还有那些会咬人的细节（被 git 忽略的 `.sage/`、WSL、清理）。

如果你只是粗略浏览，看[快速上手](#快速上手)就足以启动
你的第一个并行会话了。其余内容供你想了解
它*为什么*这样工作，或需要调试时阅读。

> **状态：** 会话级机制随 v1.1.8 发布（配置开关和
> `sage worktree` 启动器是平台无关的；会话内的冲突
> 警告属于 Claude Code，是一个会话启动钩子）。文档末尾记录的
> 任务级 `--parallel` 层是**未发布**的机制——
> 只有确定性测试，没有实测运行。
> **前提：** 需要一个 git 仓库。在非 git 项目中这一切
> 都不适用——每个工作流的行为与没有它时完全一样。

---

## TL;DR

- **一次一个任务 → 一个分支就够了。** 每个 `/build`、`/fix`、
  `/architect`、`/build-x` 已经按举措分支，并且只在
  你同意时才合并。无需任何配置。
- **同时两个任务 → 使用工作树。** 运行 `sage worktree <slug>`，
  然后 `cd` 进打印出来的目录，在那里启动 `claude`。每个
  并行任务都有自己的目录 + 分支 + 会话。
- **唯一一条规则：** 绝不在*同一个*目录里运行两个 `claude` 会话。
  它们共享一个工作树，会互相踩踏。如果你这么做，Sage
  会警告你。

---

## 为什么分支不足以支撑并行工作

一个 git **分支**是历史之上的一个标签。它记录*哪些提交*
属于哪条工作线*。这正是你一次只做一件事时想要的：
你的功能的提交不会与 `main` 交错，
你会得到一个干净的 PR。

但分支**不会**给你第二个工作区。在一个克隆里只有一个
**工作树**（磁盘上的文件）和一个 **HEAD**（你所在的分支）。
所以如果你在同一个目录里打开两个 `claude` 会话，
会发生下面这些事：

- 两者读写的是**同一批文件**。会话 A 对
  `payment.ts` 的编辑和会话 B 对同一文件的编辑会在磁盘上竞争。
- 在会话 B 里运行 `git checkout -b feat/b` 会把**会话 A 的 HEAD 也
  移走**——A 的未提交工作突然就"在"B 的分支上了。

再多分支纪律也修不了这个问题，因为冲突发生在
工作树上，不在历史里。git 原生地同时拥有两个
活跃工作区的唯一办法是**工作树**（或第二个克隆）。

| | 隔离的内容 | 适用场景 |
|---|---|---|
| **分支** | 历史（提交） | 一次一个会话，顺序推进的举措 |
| **工作树** | 工作树（磁盘上的文件） | 多个会话**同时**运行 |

工作树*包含*一个分支——`git worktree add -b` 会一次
创建两者——所以"使用工作树"绝不意味着"放弃分支卫生"。它
意味着"增加第二个工作区"。

---

## 塑造一切的约束

**Claude Code 会话绑定在它启动时所在的目录上。**
它的文件工具、`.sage/work/` 路径、启动时加载的 `CLAUDE.md`、
`.claude/commands/`——一切都以那个目录为根。一个
运行中的会话可以*创建*工作树（它可以运行任何 git 命令），
但它**无法把自己搬进去**。

实际后果：不存在"在你的仓库打开 `claude`、运行
`/build`，然后它静默地把你隔离进工作树"这样的路径。要把
一个会话放进工作树*内部*，就必须在那里*启动*它——
而在某个目录里启动交互式程序，是只有
你能从自己的 shell 里做的事。

这不是 Sage 的局限。用原生 git 你也要 `git worktree add`
然后 `cd` 进去打开编辑器。Sage 的职责是把那一个
无法避免的动作变成**一条命令**（`sage worktree`），并且让
忘记它这件事变得**响亮**（冲突守卫），而不是静默。

---

## 快速上手

在你的仓库里：

```bash
sage worktree payment-retry
```

你会看到类似这样的输出：

```
  Sage — Worktree
  Branch: feat/payment-retry  from main
  Dir:    /path/to/your-repo-payment-retry
  Preparing worktree (new branch 'feat/payment-retry')
  ✓ Copied gitignored runtime into the worktree.

  Open an isolated session there:
    cd "/path/to/your-repo-payment-retry" && claude
```

打开那个会话正常干活即可——`/build`、`/fix` 等会在原地
分支和提交，因为会话*已经*被隔离。当你
做完并准备合并时，从工作树（或主检出目录）执行，
使用工作流的 `[M]` 选项。

想开多少就开多少——每个并发任务一个工作树：

```bash
sage worktree fix-login --prefix fix     # ../your-repo-fix-login on fix/fix-login
sage worktree new-dashboard              # ../your-repo-new-dashboard on feat/new-dashboard
```

---

## 把它设为默认：`isolation: worktree`

默认情况下 `.sage/config.yaml` 里有：

```yaml
isolation: branch        # sequential — branch in place
```

如果你通常一次只开一个会话，就保持 `branch`：
工作流原地分支，一切不变。

如果你经常运行并行会话，就设为 `worktree`：

```yaml
isolation: worktree
```

现在，当一个交付工作流（`/build`、`/fix`、`/architect`、
`/build-x`）在**主检出目录**启动时，它会在原地分支之前
提供一个引导菜单：

```
This project uses isolation: worktree.
[1] Set up an isolated worktree (recommended for parallel) — run sage worktree <slug>
[2] Proceed here in the shared checkout (not isolated)
[3] Sequential, this once
```

它是一个**菜单，绝不是拒绝**——一个单独的串行会话
总能选 `[2]` 继续。当工作流已经在工作树*内部*运行时，
就没有菜单；它直接原地分支，因为
会话已经被隔离了。

`isolation` 的读取带有安全默认值：键缺失、值为空、
或任何不是 `worktree` 的值都解析为 `branch`。没有这个键的
既有项目行为与以前完全一致。

---

## `sage worktree` 参考

```
sage worktree <slug> [--from <ref>] [--prefix feat|fix|arch] [--launch]
sage worktree list
sage worktree prune
```

**创建**（`sage worktree <slug>`）：

1. **Git 门禁。** 如果你不在 git 仓库里，会干净地报错（退出码 2）。
2. **默认分支。** 通过工作流使用的同一条链解析基线：
   `origin/HEAD` → `init.defaultBranch`（如果该分支
   在本地存在）→ 本地 `main`/`master` → 否则就是当前
   分支（附提示）。可以用 `--from <ref>` 覆盖。
3. **分支名。** `<prefix>/<slug>`——`--prefix` 可选择
   `feat`（默认）、`fix` 或 `arch`。名字冲突会追加
   `-2`、`-3`、……
4. **目录。** 一个同级目录：`../<repo>-<slug>`。路径冲突
   会追加 `-2`、`-3`、……；已存在的目录**绝不**删除。
5. **创建。** `git worktree add -b <branch> <dir> <base>`——分支和
   工作树一步原子完成。
6. **运行时复制**（仅在需要时——见
   [两个 `.sage/` 世界](#两个-sage-世界)）。
7. **启动命令。** 打印 `cd <dir> && claude`。加 `--launch` 时，
   它会替你 `cd`s 并 `exec`s `claude`（当你在一个全新终端里运行
   这条命令、并希望该终端变成那个会话时，就用它）。

| 标志 | 效果 |
|---|---|
| `--from <ref>` | 让工作树基于 `<ref>` 而不是解析出的默认分支 |
| `--prefix feat\|fix\|arch` | 分支前缀（默认 `feat`） |
| `--launch` | `cd` 进工作树并 `exec claude`，而不只是打印那行命令 |

**`sage worktree list`**——显示你的工作树（`git worktree list`）。

**`sage worktree prune`**——运行 `git worktree prune`（清理
你手工删除的目录的记账信息），并提醒你
有未提交更改的工作树绝不会被自动删除。

退出码：`0` 成功，`2` 非 git 仓库/参数错误，`3`
`git worktree add` 失败（半成品工作树会被清理掉）。

---

## 冲突守卫

如果你忘了工作树这回事，直接在一个已有活动会话的目录里
打开**第二个** `claude`，Sage 的会话启动钩子会
在新会话顶部注入一条警告：

```
⚠ Another Sage session appears active in this checkout. Parallel
sessions in one directory clobber each other. For an isolated
session: sage worktree <name>
```

简要说明它怎么知道：每个会话的钩子会写一个小的
`.sage/.session-lock`，记录钩子的父进程 id（`$PPID`，
也就是 Claude 会话进程）和检出路径。新会话
只有在锁属于**同一个**检出目录里的一个**不同的、仍在运行的**
进程（`kill -0`）时才会警告。已退出会话留下的锁
会被忽略（6 小时的过期兜底覆盖 pid 被复用的情况）。
锁永远被 git 忽略，也从不拦截任何东西——守卫
只*警告*。在非 git 项目中守卫被完全跳过。

这条警告是 Claude Code 的功能（一个 `SessionStart` 钩子）。在其他
平台上，你能得到配置开关和启动器，但没有
注入的警告。

---

## 两个 `.sage/` 世界

启动器是否会往新工作树里复制任何东西，取决于
你的 `.sage/`（以及平台运行时）是被 **git 跟踪**还是
被 **git 忽略**。

**被跟踪的 `.sage/`**（你提交了 `.sage/`）。工作树通过 git
自动获得一切——`.sage/`、`.claude/`、`CLAUDE.md`
都存在于新检出目录中。启动器**什么都不**复制。

**被 git 忽略的 `.sage/`**（常见——例如 Sage 自己的仓库就忽略
`.sage/`、`.claude/` 和 `CLAUDE.md`）。这些文件不会随检出
一起走，所以全新工作树里会没有它们。启动器会
把它们复制进去——共享运行时（`.sage/config.yaml`、
`.sage/constitution.md`、`.sage/gates/`），多代理运行时（
如果有，`.sage/agents.toml`、`.sage/prompts/`、`.sage/scripts/`——仅
在运行过 `sage setup multi-agent` 之后），再加上 `platforms:` 配置中
各平台的平台目录和指令文件
（Claude Code 对应 `.claude/` + `CLAUDE.md`，等等）。`.sage/work/` 下
每个举措自己的状态**不**整体复制——新工作树开始一个新
举措，做完之后 `sage worktree remove` 会把这些状态收获
回来（见*合并与清理*）。

**这两组都可在配置中定制。** `.sage/config.yaml` 里的 `worktree_copy`
列出播种进新工作树的内容；`worktree_harvest` 列出
`sage worktree remove` 带回来的内容（末尾的 `/*` 表示每个子项
各自独立收获）。默认值就是上面那些列表 / `.sage/work/*`；
可以按你项目的 git 忽略状态编辑——例如把
`.sage/decisions.md` 加进 `worktree_harvest`。平台运行时
（`.claude/`、`CLAUDE.md`、……）无论如何都会播种，因为
没有它 harness 无法加载。被跟踪的路径在两个方向上
都会跳过——git 已经带着它们了。

有两个值得了解的细节：

- **真实复制，绝不使用符号链接。** 复制用的是 `cp -R`。这是
  有意为之：在 WSL 上，如果仓库在 Windows 盘（`/mnt/...`、
  drvfs）上，POSIX 符号链接会失败，所以符号链接的运行时在那里
  无法工作。普通复制永远可以。
- **复制不会自动同步。** 如果你之后在主检出目录里改了某个技能或命令，
  长寿工作树的副本就会过期。请把
  工作树当作**短命的**——每个任务建一个，合并后
  删掉，下次重建。（当 `.sage/` 被跟踪时这就不成问题；
  git 会带来更新。）

### 记忆是共享的，不是复制的

`sage-memory` 的数据库（`.sage-memory/`）是"复制进/收获回"的例外：
SQLite 文件无法合并，每个工作树分叉一份会
丢掉最后写入的那一边的数据。所以工作树直接使用**主
检出目录的**存储。有两点让它可行：

- `.mcp.json`（被 git 忽略）在默认的 `worktree_copy` 里，所以
  sage-memory 服务器真的在工作树里完成了配置——没有它，
  工作树里根本没有记忆工具。
- 会话启动钩子会检测关联工作树，并让会话调用
  `sage_memory_set_project(<main checkout root>)`，于是每次读取和
  写入都落在同一个共享存储里。删除时无需收获任何东西——
  记忆本来就是主检出目录的。

一个注意点：真正同时写入的多个会话共享 SQLite 存储，依赖
WAL 锁，这在 WSL 访问 Windows 盘（drvfs）时可能不稳定。对于
高强度的并行记忆写入，建议错开会话；普通
交错使用没有问题。

---

## 每个举措独立的状态，让并行分支互不冲突

两个并行分支同时往一个共享文件里追加，必然
产生合并冲突。所以检查点决策写入**该举措的**日志
`.sage/work/<slug>/decisions.md`，而不是全局的 `.sage/decisions.md`
（后者留给跨举措的决策，比如宪章
选择）。读取方先查举措日志，查不到再回退到
全局日志，这样旧项目和进行中的举措都能继续工作。

这就是为什么两个分支上的两个工作树可以同时运行，而它们的
记账互不打架：各自写入自己的工作目录。

---

## 典型的一天并行开发

```bash
# In your main checkout, on main / your default branch.

# Bug came in — spin up an isolated session for it:
sage worktree login-timeout --prefix fix
cd ../myapp-login-timeout && claude
#   → in that session: /fix, work the bug, [M] Merge when green.

# Meanwhile, in another terminal, start the feature you were planning:
sage worktree saved-views
cd ../myapp-saved-views && claude
#   → in that session: /build, spec → plan → implement, [M] when done.

# The two sessions never touch the same files — separate directories.
# Merge each from its own worktree when ready (always user-gated).

# Clean up after merging (harvests .sage/work back into the main checkout first):
sage worktree remove login-timeout
sage worktree remove saved-views
sage worktree prune     # tidy bookkeeping for any you rm'd by hand
```

---

## 合并与清理

合并永远是**你**的操作。在工作流的完成
检查点，`[M] Merge to <default>` 会运行协议：测试套件
（以其自身退出码为准）、干净的工作树、非空分支、
`--no-ff`。冲突会停下并把控制权交还给你。不会自动推送，
也不会自动开 PR。

合并之后，Sage 会**提议**删除分支（绝不自动执行），而且
只在举措完成时提议——这样多里程碑的 `/architect` 运行
可以在里程碑之间保留它的分支。

至于工作树目录本身，做完后删除它——请用
`sage worktree remove`，不要用裸的 `git worktree remove`：

```bash
sage worktree remove saved-views   # harvests .sage/work back, then removes
sage worktree prune                # clears bookkeeping for any you rm'd by hand
```

**为什么不用原生的 `git worktree remove`？** 因为 `.sage/` 被 git 忽略，
它从不随合并一起走（它是未跟踪的），而 `git worktree remove` 会
**不带通常的拒绝提示**就删除它——git 把被忽略文件当作可丢弃的，所以
写在 `.sage/work/<slug>/` 下的 brief/spec/plan 会随目录
一起消失，而且无法通过 git 找回。`sage worktree remove` 会先把
`.sage/work/<slug>/` 复制回你的主检出目录（保留在本地，仍然
未推送），然后删除工作树。有脏的*被跟踪*文件时它仍然会拒绝，
除非你传 `--force`。你也可以传目录路径而不是
slug：`sage worktree remove ../myapp-saved-views`。

---

## 故障排查

**"I ran two `claude` in the same folder and they conflicted."**
这就是唯一不该做的事。第二个任务请用 `sage worktree <slug>`。
冲突守卫会警告你，但它拦不住你，也
无法搬走一个运行中的会话。

**警告没有出现。** 它是 Claude Code 的 `SessionStart` 钩子——
只在 Claude Code 上触发，且只在 git 项目中触发。一个
退出时没有触发的会话会留下过期锁，6 小时后被忽略，
所以很久之后的第二个会话可能不警告；这会退化为今天
的行为（没有误拦截）。

**`sage worktree` 提示 "Not a git repository."** 工作树需要 git。
先运行 `git init`（并至少提交一次），或者不带隔离
地工作。

**新工作树里没有 `/build` 命令 / 没有 `CLAUDE.md`。** 你的
`.sage/`/`.claude/` 被 git 忽略，*而且*复制内容没包含你的
平台。重新运行，把平台列进 `.sage/config.yaml` 的
`platforms:`，或者在工作树里运行 `sage update`，在那里重新
生成平台文件。

**工作树的技能/命令过期了。** 副本不会
自动同步。删除并重建工作树，或者（`.sage/` 被跟踪时）
拉取最新内容。保持工作树短命。

**在 WSL 上，复制到 `/mnt/...` 里很慢但能用；符号链接会失败。**
这是预期行为——启动器正是为了让它在 drvfs 上可用才用 `cp -R`。
为了最佳性能，尽量把仓库放在原生 Linux 文件系统
（`~/...`）上。

---

## 任务级并行车道（`--parallel`）：另一层

以上一切都是**会话级**并行：你，用户，同时运行
几个*举措*，每个在自己的工作树里，每个有自己的
Claude 会话。Sage 还有**任务级**并行——一个
举措、一个编排会话、多个*计划任务*被并发
实现。两者只共享工作树机制，别无其他，
值得精确区分你想要的是哪一种：

| | 会话级（`sage worktree`） | 任务级（`/build --subagents --parallel`） |
|---|---|---|
| 并行单位 | 一个举措（`/build`、`/fix` 周期） | 一个周期内的一个计划任务 |
| 由谁驱动 | 你，在 N 个终端里 | 编排器，在一个会话里 |
| 隔离方式 | 每个会话一个工作树 + 分支 | 每条**车道**一个工作树 + 分支 |
| 协调 | 不需要——举措相互独立 | 派生出的 `task_graph:`（A8） |
| 合并 | 你，每个举措由 `[M]` 把关 | 编排器，按依赖顺序，冲突即中止 |

任务级车道是**在 `--subagents` 之上的可选项**（它们并行化的是
子代理派发；内联循环无可并行）并且
有上限：默认 2 条车道，硬上限 4。资格由代码
（`lanes.py schedule`）根据计划派生出的任务图决定：一个任务
只有在规划器把它标记为 `[P]`、它的
`Depends on:` 任务已 MERGED、且它声明的 `Files:` 与所有
进行中的车道都不相交时才会并发派发——声明的重叠会让任务串行化，
而不是更用力地隔离它。非 `[P]` 任务永远单独运行。

每条车道获得一个工作树 + 分支（与会话级相同的 `worktree_copy` 播种和
冲突守卫），实现器/任务审查器的
派发按车道运行，使用 A6 模型绑定，而且只有
编排器写记账——车道汇报，清单里的 `lanes:` 块
记录，其余一切由 bookkeeping-gate 重定向。
每轮突发之后，编排器按依赖顺序合并各车道，并
在合并后的 HEAD 上运行一次完整套件 + 门禁序列——车道变绿
只是车道自身的证据。如果会话在突发中途死掉，`manifest.py resume`
会列出未完成的车道和收获清理路径。

**它（还）不是什么：经过测量的提速。** 以上机制是
确定性的、由测试钉死的；它相对串行子代理的墙钟时间和成本账，
正是 E-PAR 场景存在的意义——要去
测量，而它们还没有跑过。在那之前，把 `--parallel` 当作
可以一试的机制，而不是推荐。

## 它如何融入 Sage 的其余部分

- **单一事实来源。** 命名、用户把关的合并协议、
  工作树和清理都只在一处定义：
  `core/capabilities/execution/git-discipline/SKILL.md`；工作流
  引用它。
- **没有 git 时静默降级。** 每个行为都以
  `git rev-parse --git-dir` 为前提。
- **并行是可选的。** `isolation: branch`（默认值）让
  串行工作原封不动；`isolation: worktree` 开启跳转流程。
- **与多代理协同工作。** `/build-x` 周期在 Phase 1 分支，
  并以同样方式把关它的合并；当 `.sage/` 被 git 忽略时，
  `sage worktree` 也会把多代理运行时
  （`.sage/agents.toml`、`.sage/prompts/`、`.sage/scripts/`）复制进
  工作树，让派发器在那里也能工作——只有你运行过
  `sage setup multi-agent` 才会有。
