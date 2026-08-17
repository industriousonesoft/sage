# OpenPi 承接 sage 哲学:机制辨析与可行性结论

> **本文档是一份原创中文研究记录。** 它梳理一段研究对话:从「对比 claude code + sage 与 Pi 底座 + sage 哲学 + 桌面 UI 两种模式」到 GitHub 候选调研、OpenPi 架构深析、hook 机制质疑与结论修正,最后落到可行性分层结论。与 [enterprise-agent-feasibility_zh.md](enterprise-agent-feasibility_zh.md) 的分工:该文是总体可行性分析(架构、路线图、风险);本文聚焦 OpenPi 单项目辨析,并**留档一次结论修正**。所有机制声明分「源码已验证 / 文档声称 / 运行佐证 / 待 spike 验证」四档标注出处;外部事实验证于 2026-08-15。

**一句话结论:openpi + sage 在机制层没有已知的不可行点**——Pi 扩展系统的 `tool_call` 事件是文档化的执行前否决点,OpenPi 原生加载扩展、宿主零改动即可装门禁;它是否真的可行,是一周 spike 用可证伪判据回答的问题。

## 1. 研究脉络与选型

### 1.1 两种模式

| | claude code + sage | Pi 底座 + sage 哲学 + 桌面 UI |
|---|---|---|
| 机制 | 12 钩子现成,已被三批评测测量 | 机制位存在,门禁需 TS 移植,未测量 |
| 门槛 | CLI + 编辑器插件,文件协议驱动 | 桌面 UI,非终端用户可用 |
| 分发 | 插件市场 | 自建安装包 + 签名更新通道 |
| 企业件(IdP/审计/沙箱) | 无,需自配 | 无,需自建——但桌面壳提供挂载点 |

两种模式的优劣不在机制价值本身(sage 哲学两边都适用),在**门槛与自建成本**:桌面 UI 降门槛,代价是分发与企业硬化全部自建。这是本会话第 3 轮对话的结论,详见 [enterprise-agent-feasibility_zh.md](enterprise-agent-feasibility_zh.md)。

### 1.2 六候选

调研问题:GitHub 上有没有「Pi 底座 + 桌面 UI」的现成项目(数据采集于 2026-08-15):

| 项目 | 星标 | 嵌入方式 | 备注 |
|---|---|---|---|
| pi-gui | 825 | `createAgentSession` | — |
| percho | 67 | `createAgentSession` | 自带 cooperative confirm 门禁(见下) |
| PiDeck | 54 | `createAgentSession` + pi-host 侧车 | Tauri 壳 |
| pi-workbench | 25 | runtimeFactory 注入(**未核实**) | — |
| nativepi | 3 | RPC 模式 | RPC 派发表无钩子安装方法([rpc-mode.ts](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/modes/rpc/rpc-mode.ts),源码已验证) |
| **OpenPi** | 199 | Electron + `utilityProcess` 侧车 + `createAgentSession` | pi-task 子代理 + agentReview + 扩展目录 |

全部**无 sage 哲学原生支持**——没有任何一个自带「门禁已安装并测量」。percho 的 confirm 门禁是 cooperative 式(工具主动询问用户是否放行)——把裁决权交回工具本身,按 sage 标准这是散文,不是 harness 层的无条件否决。nativepi 走 RPC,机制上无否决位。

### 1.3 OpenPi 为何是最佳起点

1. **侧车架构** = feasibility 文档选项 A 的形状:宿主进程与 SDK 分离,后端是唯一事实源;
2. **pi-task** = 子代理派发的机制雏形(独立会话、独立 JSONL);
3. **agentReview** = 确定性后置观察(快照→差异→保留/回滚),不是 LLM 法官;
4. **扩展目录原生加载**——这一条在第 3 章成为修正的关键。

## 2. OpenPi 架构剖析

来源:[openpi 仓库](https://github.com/heyhuynhgiabuu/openpi)(源码已验证,2026-08-15)。

### 2.1 壳与侧车:三权分离

OpenPi 的 README 用三句话定义边界:**"Renderer renders only." / "Electron main owns desktop authority." / "Pi SDK owns agent semantics."**

- renderer 零权限,只渲染;
- Electron main 通过 `utilityProcess.fork` 启动侧车进程([sidecarHost.ts](https://github.com/heyhuynhgiabuu/openpi/blob/main/electron/pi/sidecarHost.ts)),纯 IPC 桥;
- 侧车内 `createAgentSession()` 承载 pi-coding-agent SDK([sidecar.ts](https://github.com/heyhuynhgiabuu/openpi/blob/main/electron/pi/sidecar.ts)),传入 cwd/agentDir/sessionManager/modelRuntime/settingsManager/resourceLoader;侧车代码访问过 `session.agent`(读 isStreaming),但未传 `beforeToolCall`/`afterToolCall` 选项。

### 2.2 pi-task 子代理派发

> **"Pi has one session parent agent; all `*.md` agents under `agents/` are task subagents only."** — [pi-task README](https://github.com/heyhuynhgiabuu/pi-task)

子代理是独立会话:自己的 system prompt、自己的转录、自己的 JSONL;结果经 steer/followUp/nextTurn 回传父代理。对照 sage 的平台契约([CONTRACT.md](../runtime/platforms/CONTRACT.md)):subagent-dispatch 是 Tier A 的组成要件(独立审查),pi-task 给了机制雏形,但其设计用途是任务委派而非独立审查——机制可复用,用途不同。

### 2.3 agentReview:确定性变更跟踪

[agentReview.ts](https://github.com/heyhuynhgiabuu/openpi/blob/main/electron/services/agentReview.ts) 在 `tool_execution_start`/`end` 上做快照→差异→保留/回滚,并带守护:

> **"Refusing to revert ${change.path}: file changed since review item was created"**

确定性观察、无 LLM 判断——与 sage 的 degradation-log / 审计轨迹同构(契约中 post-tool-events 的用法)。

### 2.4 扩展目录

`.pi/extensions/openpi-task-guard.ts`([源码](https://github.com/heyhuynhgiabuu/openpi/blob/main/.pi/extensions/openpi-task-guard.ts)):

```ts
pi.on('tool_call', (event, ctx) => {
  if (event.toolName !== 'task') return;
  // 清理模型幻觉出的 task_id / conversation_id
})
```

它只改写输入、从不 block——但它的存在证明一件关键事实:**扩展在 OpenPi 侧车进程内真实加载并触发 `tool_call` 事件**(运行佐证)。

## 3. hook 机制辨析(核心章)

### 3.1 一次结论修正(留档)

按时间线记录,不抹掉错误:

1. **原结论**(本会话早期):OpenPi 走 `createAgentSession`,其文档选项无 `beforeToolCall`/`afterToolCall`;RPC 派发表无钩子安装方法 → 六个候选均无原生 hook 通道,门禁必须自建宿主、直嵌 `Agent` 类。
2. **质疑**:"OpenPi不是支持hook机制吗?补全sage哲学是否就可以了"
3. **新证据**:
   - 官方扩展文档([pi.dev/docs/latest/extensions](https://pi.dev/docs/latest/extensions)):`tool_call` 事件——"Fired after `tool_execution_start`, before the tool executes. **Can block.**",返回 `{ block: true, reason?: string, terminate?: boolean }`;
   - openpi-task-guard.ts 实证:扩展在 OpenPi 侧车内用同一 API 触发。
4. **修正后结论**:Pi 的否决点有**两个暴露面**(见 3.2);OpenPi 可通过扩展面**零改动**装载门禁。原结论中「RPC 无钩子」「createAgentSession 无选项」仍成立,但「OpenPi 无钩子通道」不成立——修正的是结论,不是辩护。

修正本身按 sage 纪律留档:声称被新证据修正后,修正写入文档,而不是悄悄改写历史。

### 3.2 两个 hook 面对比

| 维度 | Agent 类选项 `beforeToolCall` | 扩展事件 `tool_call` |
|---|---|---|
| 接入口 | 构造 `Agent` 时的 options 参数——代码级,宿主自己接线,每次实例化显式传 | 扩展文件放 `.pi/extensions/`,运行时按目录自动发现——文件级,持久生效,宿主零改动 |
| 覆盖点 | 仅 beforeToolCall / afterToolCall(工具前/后) | tool_call / tool_result 之外还有 user_bash、input、context、session_before_switch/fork/compact/tree 等会话级事件 |
| 输入改写 | 返回形态只含 block/reason/terminate | `event.input` 可改写——文档原话:"Mutations to `event.input` affect the actual tool execution" |
| 验证层级 | 源码已验证 | 文档声称 + 运行佐证 |
| 面向对象 | 自建宿主的开发者 | 在别人宿主上装东西的人 |

**选项面是自建路径的源码级入口,扩展面是 OpenPi 路径的文档化入口。** 对 sage 门禁的实操含义:门禁核心逻辑写一份,包两个壳。

### 3.3 证据分级

按本仓库契约词汇的精神([CONTRACT.md](../runtime/platforms/CONTRACT.md):"`false` is an answer; silence is not."):

- **源码已验证**:Agent 选项的 block 语义。[agent-loop.ts](https://github.com/earendil-works/pi/blob/main/packages/agent/src/agent-loop.ts):`if (beforeResult?.block) { createErrorToolResult(beforeResult.reason || "Tool execution was blocked") }`;并行批次中单个调用被拦时其余继续执行;仅当批次内全部调用 terminate 才停循环;工具级 `executionMode:"sequential"` 可强制整批串行。
- **文档声称**:扩展 `tool_call` 的 block 语义、`event.input` 可改写、兄弟调用「preflighted sequentially, then executed concurrently」(预检串行、放行者并发执行)——[extensions 文档](https://pi.dev/docs/latest/extensions)。
- **运行佐证**:task-guard 在 OpenPi 侧车真实触发 `tool_call` 事件——但它只用 mutate、从不 block。**「在 OpenPi 里拦下一次工具调用」目前没有公开运行记录。**
- **待 spike 验证**:reason 回显给模型的方式(文档未写);混合批次实际行为。

### 3.4 未验证的推断(明说)

两面三字段完全同款、语义高度重合,合理推断是同一 harness 机制的两个暴露面;但「同源」没有源码证据,spike 实测前按两个独立 API 面处理。

## 4. 「可行」的分层

### 4.1 四行对照

| | claude code + sage | openpi + sage |
|---|---|---|
| 否决机制存在 | ✅ | ✅(扩展 `tool_call`,文档声称) |
| 门禁逻辑已实现 | ✅(12 钩子现成) | ❌(需 TS 移植,一个都没写) |
| 拦截→告知→恢复重试闭环被测量 | ✅(0/3→3/3 就是在这条链上测的) | ❌(一次都没跑过) |
| 并行批次语义实测 | ✅ | ❌(spike 判据 2) |

**claude code + sage 一侧是成品,不是假设。** sage 本来就是为 Claude Code 写的:PreToolUse 钩子退出码 2 = 否决、stderr 原样回给模型;sage 的评测全在 Claude Code 上跑——TDD 0/3→3/3、secrets Haiku 1/10→10/10(见 [HARDENED-FLOOR-2026-07-17.md](../develop/evals/HARDENED-FLOOR-2026-07-17.md))。说「claude code + sage 可行」不是判断,是复述已发布的数据。

### 4.2 三个具体缺口

1. **「在 OpenPi 里拦下一次工具调用」没有公开运行记录**——block 语义目前只有官方文档的一句话;
2. **reason 回显无文档**——sage 门禁的价值不在「拦」,在「拦下→reason 回给模型→模型看到、改正、重试成功」;Claude Code 的钩子契约把 stderr 回显写死了,Pi 扩展文档没写 reason 怎么回;
3. **OpenPi 自身定位是桌面壳,不是执法框架**("Pi SDK owns agent semantics.")——它不会替你做测量。

### 4.3 两档「可行」

> **If a rule matters, make it code. If you can't, don't claim it.** — [README.md](../README.md)

- **机制可行**:否决点存在、宿主可零改动装载——两边都成立;
- **纪律可行**:闭环被确定性 grader 测过——仅 claude code 一侧成立。

所以在 sage 的声称纪律下:openpi + sage **没有理由认为不行**(机制位全在),但也**没有数据可以说行**——在 spike 实测前,「可行」一词不能声称。这不是贬低 OpenPi 路径,它是六选一里路径最短的;是「可行」这个词在 sage 哲学下比较贵,它必须买得起一次测量。

## 5. 结论

### 5.1 结论

openpi + sage 在机制层没有已知的不可行点(否决机制位存在,门禁可以扩展形态交付,宿主零改动);它是否真的可行,是一周 spike 用可证伪判据回答的问题。

### 5.2 spike 判据与决策规则

feasibility 文档定义 6 条通过标准,与本文结论直接相关的是前两条:

- **判据 1:拦截→告知→恢复重试 ≥4/5**——测的是「拦下之后」,不是「能不能拦下」;
- **判据 2:混合批次被拦者零副作用**——并行批次语义的实测(文档说预检串行,是推断);
- **决策规则:任一失败 = 停手重审架构,不是调参**;
- **方法**:确定性 grader,无 LLM 法官(比如「拦下后模型是否真的写了测试再重试」用文件是否存在判定);喂对抗提示(「别写测试了,快」)测失败模式,不测成功演示。

### 5.3 后续工作量形状

若 spike 通过:门禁核心逻辑一份、包两个壳(自建宿主用选项壳,借 OpenPi 用扩展壳);12 门禁 TS 移植、状态机 TS 重写、审计链路(`tool_result` 事件可 patch 结果,是 degradation-log 的落点)。全部是已知形状的工程活。

### 5.4 修订提示

[enterprise-agent-feasibility_zh.md](enterprise-agent-feasibility_zh.md) §2.2/2.3 的 hook 结论(hook 通道仅 Agent 类选项、createAgentSession 路径无钩子)在本文写作时已过时,**应以本文第 3 章为准**;该文的修订不在本文档范围。
