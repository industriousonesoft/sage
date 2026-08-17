# 企业专属 Agent 可行性分析:Pi 底座 + sage 哲学 + 桌面 UI

> **本文档是一份原创中文可行性分析。** 它回答一个问题:能否基于开源 Agent 工具包 [Pi](https://github.com/earendil-works/pi) 与本仓库的 [sage 设计哲学](../README.md),打造一个企业独有的 Agent,并用桌面 UI 降低使用门槛。所有关于两个项目的机制声明均标注验证状态——**源码已验证** / **文档声称** / **待 spike 验证**——并给出处链接。未被测量的结论不进入本文。

**一句话结论:合理且可落地。** Pi 的 Agent 内核恰好提供了 sage 哲学所需的全部关键机制位——其中最重要的 pre-tool-veto(执行前否决)在 pi-agent-core 中**原生存在**(源码已验证)。Tauri + Bun sidecar 是可行的集成路径;主要风险集中于 Pi 的成熟度与并行批次门禁语义,而这两点都可用一周内的 Phase-0 spike 证伪。可落地性因此是「有条件成立」:判据明确,一周见分晓。

## 1. 问题的两面:哲学深刻 vs 使用门槛

### 1.1 sage 哲学的精髓

三条纲领已在本仓库被反复测量验证:

> **If a rule matters, make it code. If you can't, don't claim it.** — [README.md](../README.md)
>
> **Language persuades; only mechanism enforces.** — [README.md](../README.md)

- **声称 = 对照测量的差值**:同一场景「裸运行 vs 带框架」对照,确定性评分器、无 LLM 法官([eval-baseline.md](eval-baseline.md))。
- **规则 = 可观测条件**:测试先行原则在散文形态下 **0/3**,机械化为钩子后 **3/3**(全模型层级一致)([README.md](../README.md)、[HARDENED-FLOOR-2026-07-17.md](../develop/evals/HARDENED-FLOOR-2026-07-17.md))。
- **能力 = 被验证的事实**:平台能力按契约三态声明(true / false / attested),层级由公式推导,声明与现实的符合性进 CI([CONTRACT.md](../runtime/platforms/CONTRACT.md))。

更深一层的整理见本仓库中文文档[《如何给 Agent 设计一个可靠的技能框架》](designing-reliable-skill-frameworks_zh.md),此处不重复。

### 1.2 sage 门槛高在哪

对 sage 架构的逐目录调研(2026-08-15)结论:**sage 没有 UI,而且它本来就不打算有**。它不是 agent 本体,而是「脚手架 CLI + 一套教现有 agent CLI 守规矩的文件」:安装后用户的实际界面是终端里的 Claude Code,交互靠斜杠命令与 `.sage/` 文件协议(`.sage/config.yaml`、`.sage/work/<slug>/manifest.md` 前端元数据、`.sage/decisions.md`)。机械引擎是 stdlib-only 的 Python 3 CLI(如 [manifest.py](../runtime/tools/manifest.py) 的周期状态机),由钩子以子进程方式调用。这套形态对个人开发者与 CI 友好,但对企业场景有三处硬门槛:

1. **界面门槛**:终端 + 编辑器插件,排除了不熟悉命令行的人;
2. **依赖门槛**:钩子在 `python3` 缺失时**静默放行**——`if ! command -v python3 ...; then echo "... allowing edit"; exit 0`([sage-secrets-gate.sh](../runtime/platforms/claude-code/hooks/sage-secrets-gate.sh) 第 31-34 行)。这在开发者机器上是合理妥协,在企业标准化桌面(尤其 Windows)上是不可接受的静默失效;
3. **分发门槛**:插件市场 + curl 安装脚本,没有签名更新通道、审计留存、IdP 接入。

### 1.3 企业场景的需求差

企业内部开发提效场景需要的东西,恰恰是门槛问题而非能力问题:业务用户点按钮而非敲命令;合规要求每一次拦截、降级、模型切换都有**不可删除的审计轨迹**;密钥进 OS 密钥链而非配置文件;更新走签名通道。**桌面 UI 因此是产品本体的一部分,不是装饰**:它同时解决界面门槛与审计可视化。

## 2. 为什么选 Pi 做底座

### 2.1 Pi 是什么

Pi 是一个 TypeScript monorepo(90k+ stars,活跃维护),各包职责如下(引自其 [README](https://github.com/earendil-works/pi/blob/main/README.md)):

| 包 | 职责(原文) |
|---|---|
| `pi-ai` | Unified multi-provider LLM API (OpenAI, Anthropic, Google, etc.) |
| `pi-agent-core` | Agent runtime with tool calling and state management |
| `pi-coding-agent` | Interactive coding agent CLI |
| `pi-tui` | Terminal UI library with differential rendering |
| `pi-telemetry` | Vendor-neutral telemetry contracts, reference adapter, conformance tests, and typed schemas |

为什么不直接把 sage 包进桌面壳:sage 的门禁挂在 Claude Code 的钩子协议上,桌面应用不是 Claude Code;移植意味着把 12 个钩子的检查逻辑全部重写(其自身在 Hermes 平台也是复制移植而非共享代码)。而 Pi 的进程内钩子天然是**单一实现、共享代码**。选 Pi 的核心理由是它与 sage 哲学在机制层面的对位关系,见下一节。

### 2.2 机制位对照:sage 的 8 项能力在 Pi 上的真值

sage 的平台契约把「执行」分解为 8 项能力([CONTRACT.md](../runtime/platforms/CONTRACT.md))。逐项对照 Pi:

| sage 契约能力 | Pi 对应机制 | 真值 |
|---|---|---|
| context-injection | `Agent` 的 `initialState.systemPrompt` | ✅ true(文档声称) |
| command-delivery | 无斜杠命令;由桌面应用的会话/按钮提供显式调用 | ✅ 应用层提供 |
| native-skill-discovery | Pi 官方支持 [Skills](https://pi.dev/docs/latest/skills) | ✅ true(文档声称) |
| **pre-tool-veto** | **`Agent` 选项 `beforeToolCall`,可返回 `{block, reason}`** | ✅ **true(源码已验证)** |
| post-tool-events | `afterToolCall` + `tool_execution_start/update/end` 事件流 | ✅ true(文档声称) |
| subagent-dispatch | 无原生能力;可用多个 `Agent` 实例自建 | ❌ false,需自建 |
| session-events | `agent_start/end`、`turn_start/end` 事件;JSONL 会话 + SessionManager 可恢复 | ✅ true(文档声称) |
| context-injection-midstream | `agent.state.messages` 直接赋值 / `transformContext` | ⚠️ 机制存在(文档声称),中游注入的时机语义待 spike 验证 |

最关键的一行是 pre-tool-veto。sage 的整个执行模型建立在这一个能力上——契约原文:「**The product.** Rules 3 and 5 become prose, and the v1.2.1 eval measured what prose alone is worth: nothing.」([CONTRACT.md](../runtime/platforms/CONTRACT.md))。Pi 的对应物签名如下(文档声称,[packages/agent/README.md](https://github.com/earendil-works/pi/blob/main/packages/agent/README.md));其执行行为在源码级验证:

```
beforeToolCall: async ({ toolCall, args, context }) => { block?, reason?, terminate? } | undefined
```

被拦调用不执行,以错误结果回给模型——`if (beforeResult?.block) { createErrorToolResult(beforeResult.reason || "Tool execution was blocked") }`([agent-loop.ts](https://github.com/earendil-works/pi/blob/main/packages/agent/src/agent-loop.ts),**源码已验证**)——与 sage 钩子 exit-2 + stderr reason 的「拦截→告知→恢复重试」模式**逐字对应**。

### 2.3 两个关键否决:锁定集成形态

调研中否决了两条看起来更省事的路径:

1. **RPC 模式(JSON-RPC over stdio)**:派发表含 `prompt / steer / follow_up / abort / set_model / compact / fork / switch_session / ...` 共三十余个方法,**没有任何安装钩子的方法**,也无法配置工具执行模式([rpc-mode.ts](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/modes/rpc/rpc-mode.ts),**源码已验证**)。走这条路,pre-tool-veto 直接归零——按 sage 自己的标准,这是不合格的平台。
2. **高层 SDK `createAgentSession()`**:其选项文档不含 `beforeToolCall`(文档声称)——钩子能力只在 pi-agent-core 的 `Agent` 类上。依赖未文档化的透传,属于 sage 明确禁止的「未经验证的执行声称」。

结论:集成形态锁定为**在进程内直嵌 pi-agent-core 的 `Agent` 类**(Tauri sidecar 中),门禁逻辑与 agent 同进程。

### 2.4 Pi 的缺口——恰是 sage 哲学要补的位置

Pi 的 README 直言(**源码已验证**):

> **Pi does not include a built-in permission system for restricting filesystem, process, network, or credential access. By default, it runs with the permissions of the user and process that launched it.** — [README](https://github.com/earendil-works/pi/blob/main/README.md)

两个缺口需要正视:

- **无 OS 级权限系统**:官方建议容器化/沙箱化(「If you need stronger boundaries, containerize or sandbox Pi」)。这由 Phase 3 的 OS 级沙箱 + sage 风格门禁共同解决——门禁管「该不该做」,沙箱管「做得过不过界」。
- **并行批次门禁语义**(**源码已验证**):一个并行批次中部分调用被拦,其余**继续执行**——被拦者即时返回错误结果,其余经 `Promise.all` 照常执行;循环仅在**批次内全部**调用终止时停止(`finalizedCalls.every(... terminate === true)`)。sage 的否决是逐编辑原子的。缓解:对被门禁工具设 `executionMode: "sequential"`(一个串行工具强制整批串行),逐条原子否决。**该缓解的正确性列入 spike 必测项**。

## 3. 架构设计

### 3.1 总体架构:选项 A(推荐)

```
┌─ Tauri 壳 ─────────────────────────────┐
│  webview(无状态)                         │
│  前端:会话、周期、门禁、审计视图           │
│  localhost HTTP 控制 / WS 事件流          │
│  per-launch token 鉴权(Tauri command 下发) │
└──────────────┬──────────────────────────┘
               │
┌─ Bun sidecar(编译为单文件可执行)──────────┐
│  直嵌 pi-agent-core Agent 类              │
│  ├─ 门禁层:beforeToolCall/afterToolCall   │
│  │   (TS 移植:tdd / spec / secrets / …)   │
│  ├─ 状态机:周期 manifest(TS 版)           │
│  ├─ 模型路由:public / internal / sensitive│
│  └─ 审计 JSONL(append-only)              │
└──────────────┬──────────────────────────┘
               │
   pi-ai ──► 云 API(Anthropic / OpenAI …)
         └─► 私有模型(vLLM / llama.cpp,OpenAI 兼容)
```

三选项对比:

| 选项 | 形态 | 钩子控制 | 判定 |
|---|---|---|---|
| **A** | Tauri sidecar 内嵌 Bun 编译的 Node 服务,进程内直嵌 `Agent` 类 | **完整**(门禁层与应用同进程) | ✅ **推荐** |
| B | sidecar 跑 Pi RPC 模式(JSON-RPC stdio) | **无**(派发表无钩子方法,源码已验证) | ❌ 否决 |
| C | pi-server(Unix socket,CBOR) | 同样无钩子安装面;且标为实验性 | ❌ 不作主路径 |

要点:**后端是唯一事实源**——JSONL 会话、审计日志全部由 sidecar 持有,webview 无状态、可随时重连;watchdog 自动重启 sidecar;Bun 单文件可执行(约 60-90 MB,对比 Electron 约 200 MB 基线)随 Tauri 一起走签名更新通道,企业 Windows 桌面无需预装 Node / Python。

### 3.2 门禁移植映射表

sage 的钩子族向 Pi 机制的移植,按「直译 / 需设计」分级:

| sage 钩子 | Pi 机制 | 分级 | 说明 |
|---|---|---|---|
| tdd-gate | `beforeToolCall` 拦编辑 + 检查 git 工作区 | **直译** | 决定性条件(测试文件是否脏/在最近提交中) |
| spec-gate | `beforeToolCall` 拦「周期未建立先编辑」 | **直译** | 拦的是编辑动作本身,与 harness 无关 |
| secrets-gate | `beforeToolCall` + 高精度正则 | **直译** | 正则直接复用 [sage-secrets-gate.sh](../runtime/platforms/claude-code/hooks/sage-secrets-gate.sh) |
| degradation-log | `afterToolCall` + 会话事件 → 追加审计文件 | **直译** | 审计轨迹在 Pi 上天然更完整(事件流) |
| manifest-sync | `afterToolCall` + `agent_start/turn_end` 事件驱动状态机 | **直译** | 状态机本身见 3.3 |
| bookkeeping | `beforeToolCall` 拦过早状态迁移 + `shouldStopAfterTurn` | 需设计(中) | |
| scope-gate / scope-judge | `beforeToolCall` 否决 + 中游注入 | **需设计** | 中游注入通道需自建,列入 Phase 2 |
| verify 类(独立评审) | 无原生对应;第二 `Agent` 实例充当评审子代理 | **需设计** | 列入 Phase 2 |

(未列入的 config-gate / session-init 属应用自有配置守卫与会话初始化,由桌面应用层实现,不依赖 harness 机制。)

一期取 Top 3,理由各一条:

1. **tdd-gate**:sage 测量过的旗舰——散文 0/3 → 钩子 3/3,全模型层级一致([sage-tdd-gate.sh](../runtime/platforms/claude-code/hooks/sage-tdd-gate.sh) 第 5-12 行);决定性条件是一行 git 检查,可靠性/代码量比最高。
2. **spec-gate**:开发类 agent 的头号失败模式是未定计划先动手;tdd-gate 的教训(「声明为小事」绕过全部流程)证明必须先有周期后有编辑。
3. **secrets-gate**:弱模型 1/10 → 10/10([HARDENED-FLOOR-2026-07-17.md](../develop/evals/HARDENED-FLOOR-2026-07-17.md));在企业里硬编码密钥是事故,不是 bug;高精度正则使误报趋近于零。

### 3.3 状态机:TS 重写,不做 Python 子进程

sage 的周期状态机在 [manifest.py](../runtime/tools/manifest.py)(stdlib-only Python)。**决策:TS 重写为进程内模块**,理由:

- **Python 依赖即静默失效**:企业桌面不预装 Python 3,而 sage 自己的钩子在无 python3 时 `exit 0` 放行([sage-secrets-gate.sh](../runtime/platforms/claude-code/hooks/sage-secrets-gate.sh) 第 31-34 行)。把执法链挂在 Python 上,等于承诺了一个我们无法保证的依赖——这正是 sage 禁止的声称。
- **热路径成本**:`beforeToolCall` 是每次工具调用的进程内函数,子进程调用把新失败类引入最热路径。
- **端口规模可控**:状态机约 1.7k 行确定性逻辑(advance / check / resume / close-out / scope derive),TS 直译约 3-5 天;其退出码契约(「不会把周期推进到 gates-passed——证据只能报告已开始,绝不报告已批准」)就是规格。
- **差分一致性测试**:CI 中与 `manifest.py` 用同一组 fixture 对拍,防移植漂移——这也是 sage「先测工具,再信测量」的移植。

### 3.4 混合模型路由

| 桶 | 判定(一期:确定性规则,无 LLM 分类器) | 模型 |
|---|---|---|
| public | 无敏感标记 | 云强模型 |
| internal | 路径前缀 / 主机名 / 环境变量名正则命中 | 云 API(租户合规协议下) |
| sensitive | 分类标记 / 来源敏感 | **仅私有模型**;会话文件钉在受管存储 |

要点:`pi-ai` 对「任何 OpenAI 兼容 API:Ollama、vLLM、LM Studio」原生支持(`createProvider` + `baseUrl`,文档声称,[packages/ai/README.md](https://github.com/earendil-works/pi/blob/main/packages/ai/README.md)),llama.cpp 亦原生——混合接入无需自研 provider 层。一期分类器用确定性规则而非 LLM:正则层可观测,LLM 层是我们得先建起来的评分器(sage 教训:不声称未经测量的能力)。切换在会话创建时选模型 + `setModel()`;密钥经 `getApiKey` 钩子从 OS 密钥链解析,**永不落盘于配置文件或会话 JSONL**。降级策略:云失败 → 换私有模型(切换前先做一次压缩,家族边界);私有失败 → 暂停并呈现给用户,**永不静默降级**——静默降级正是 degradation-log 存在的理由。

### 3.5 企业缺口清单(两者都不提供)

| 缺口 | 由谁补 | 桌面 UI 相关性 |
|---|---|---|
| IdP/SSO 登录 + 设备信任 | 自建(OIDC) | ✅ UI 承载登录流 |
| 审计留存 + 防篡改 + SIEM 导出 | 自建(append-only JSONL) | ✅ UI 承载审计视图 |
| 签名更新通道 + 灰度 + 熔断 | Tauri updater | ✅ 产品内更新 |
| **OS 级沙箱**(Pi 与启动进程同权) | 自建(Windows Job Object / 受限令牌) | 与 UI 无关 |
| 密钥存储 | OS 密钥链(Windows 凭据管理器) | 与 UI 无关 |
| 数据分级策略 + 留存规则 | 自建(策略文件 + 3.4 规则引擎) | ✅ UI 承载分级标注 |
| 私有模型运维(vLLM 容量 / HA) | 企业 IT | 与 UI 无关 |
| seat 级用量/许可统计 | 自建(telemetry 契约) | ✅ UI 承载报表 |

## 4. 风险与对策

| # | 风险 | 后果 | 对策 |
|---|---|---|---|
| 1 | Pi 成熟度(截至 2026-08 有 93 个未决 issue、server 标实验性) | 升级破坏门禁 | 锁精确版本(lockfile-as-truth,Pi 自身姿态);门禁契约测试(间谍探针断言钩子被调用),升级不能静默丢执法 |
| 2 | 钩子能力仅在进程内(2.3 已证) | 集成形态无退路 | 锁定选项 A;RPC 若未来暴露钩子再评估 |
| 3 | **并行批次语义**(被拦者之外照常执行,源码已验证) | 门禁漏拦 | 被门禁工具 `executionMode:"sequential"` 强制整批串行;混合批次恢复列 spike 必测 |
| 4 | Tauri + sidecar 双进程运维(端口/令牌/崩溃) | 状态丢失、体验差 | 后端唯一事实源 + JSONL 可恢复 + watchdog + 仅回环端口 + per-launch token |
| 5 | Bun 二进制在 Windows(60-90 MB、EDR 扫描、签名) | 启动慢、部署受阻 | spike 测冷启动(< 2s);应用与 sidecar 同签名;AV 豁免文档化 |

## 5. 路线图

| 阶段 | 内容 | 出口判据 |
|---|---|---|
| **Phase 0**(≤ 1 周) | headless Bun 脚本 + `Agent` 类 + tdd/secrets 两门禁 | 6 条通过标准见下 |
| Phase 1 | 核心循环 + Top 3 门禁 + TS 状态机 | 状态机与 manifest.py 差分对拍通过 |
| Phase 2 | Tauri 壳 + 会话/周期/门禁视图;scope 类门禁设计 | 非开发者可独立完成一次被门禁保护的任务 |
| Phase 3 | 企业硬化:IdP、审计留存、OS 沙箱、签名更新 | 通过一次安全评审 |
| Phase 4 | 业务技能包:extensions/packages 机制承载业务场景 | 一个业务场景技能包上线 |

**Phase-0 spike 的 6 条通过标准**(1-2 任一失败 = 停手重审架构,不是调参):

1. **执法触达模型**:≥4/5 次运行中,首次编辑被拦、reason 文本回显给模型、模型先补测试再重试(复刻 sage 的 tdd 测量协议:同模型同场景、确定性评分器、无 LLM 法官);
2. **混合批次**:被拦调用零磁盘副作用,放行调用恰好执行一次,拦截原因作为错误结果出现在转录中,会话继续不终止;
3. **可恢复性**:会话中途杀进程,从 JSONL 恢复后不重复劳动;
4. **延迟预算**:每个门禁 p50 < 100 ms(无子进程);
5. **审计**:每次拦截追加一条结构化审计行;
6. **打包**:Linux/Windows Bun 单文件构建成功,Windows 冷启动 < 2s。

## 6. 结论与产出建议

**合理性:成立。** 三个条件全部满足——①哲学可移植:sage 的执行模型(可观测条件、门禁、审计轨迹)对 harness 的要求恰好是 Pi 进程内钩子已提供的能力;②底座可靠:关键机制(pre-tool-veto 的 block+reason 语义、事件流、会话恢复)均已在 pi 源码级验证;③门槛问题可解:Tauri + Bun sidecar 用一次下载解决界面、分发、审计可视化三重门槛,且不引入 Python 依赖。

**可落地性:有条件成立。** 条件就是 Phase-0 spike 的第 1-2 条:模型能否在 Pi 的 blocked-result 语义下完成「拦截→告知→恢复重试」(这是 sage 模式在 Pi 上唯一未经实测的一环),以及 sequential 缓解是否真正实现逐条原子否决。判据明确,一周出结果。

**建议下一步**:实施 Phase-0 spike。它不依赖 UI、不依赖企业环境,一个人一周内可完成;通过后,后续产出物(原型/产品计划)才值得立项。

---

**结语。** 本文的分析方法就是它推荐的产品的分析方法:sage 把「框架有效」从口号重定义为对照测量的差值,本文把「能否打造」从直觉重定义为机制位的逐项验证——验证到源码级,验证不到的就标出来,交给一周的实验去裁决。这是本文最想传达的一点:这套哲学的约束对象不只该是 agent,也应该是做决定的人。
