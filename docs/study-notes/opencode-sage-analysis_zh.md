# opencode 底座集成 sage:企业 Agent 的路径辨析

> **本文档是一份原创中文研究记录。** 它梳理企业 Agent 底座选型的第三段对话:从 Pi 底座(feasibility)到 OpenPi 壳(机制辨析),再到本段——查证 sage 仓库内 opencode 平台的 Tier A 契约与已发货的执法适配器。与已有文档的分工:[enterprise-agent-feasibility_zh.md](enterprise-agent-feasibility_zh.md) 是总体可行性分析(其底座结论已被本文取代),[openpi-sage-analysis_zh.md](openpi-sage-analysis_zh.md) 是 OpenPi 单项目辨析;本文给出**底座选型的最新结论**。机制声明按「源码已验证 / attested(带证据与到期)/ 外部调研(2026-08-15)」三档标注出处。

**一句话结论:在 Pi/OpenPi 与 opencode 两条底座路径之间,opencode 是唯一一条「执行层已被 sage 自己测量过」的路径**——Tier A 契约 + 13/13 确定性适配器测试 + 探针实证「throw → 编辑被拦」;桌面 UI 以官方 Beta 起步,二次开发收敛为企业层(IdP/审计/沙箱/签名/seat),不 fork、不重写门禁、不自建 UI。

## 1. 路径演进的三个阶段

| 阶段 | 结论 | 核心未知 |
|---|---|---|
| ① feasibility 文档 | Pi 底座 + sage 哲学 + Tauri UI:合理但待 spike | 拦截→告知→恢复闭环未测;UI 自建 |
| ② openpi 辨析文档 | OpenPi 壳 + 扩展门禁:机制位齐备,宿主零改动 | 同上——spike 判据 1/2 待测 |
| ③ 本文 | **opencode + sage:执行层已测,UI 已有(Beta)** | 只剩桌面 Beta 稳定性与企业层集成 |

阶段 ③ 的触发事实:用户指出 sage 已确认 opencode 是 Tier A。查证结果比「确认」更强——sage 仓库里不仅有契约,还有**已发货的执法适配器**和**确定性测试套件**。opencode 不是候选底座,是现成答案。

## 2. sage × opencode:契约与适配器(源码级)

来源:[platform.yaml](../runtime/platforms/community/opencode/platform.yaml)、[sage-plugin.js](../runtime/platforms/community/opencode/setup/sage-plugin.js)、[adapter-test.mjs](../runtime/platforms/community/opencode/setup/adapter-test.mjs)、[Tier A 证明](attestations/opencode-tier-a-2026-07-17.md)(均源码已验证,2026-08-15)。

### 2.1 契约能力表

| 能力 | 值 | 备注 |
|---|---|---|
| context-injection | true | AGENTS.md 在项目根 |
| command-delivery | true | `.opencode/commands/` → `/` 菜单 |
| **pre-tool-veto** | **attested** | `tool.execute.before` → 门禁退出 2 → throw → 编辑被拦 |
| **post-tool-events** | **attested** | `tool.execute.after` 携带 {tool, callID, args, output} |
| **subagent-dispatch** | **attested** | task 工具派发独立 reviewer 会话 |
| context-injection-midstream | attested | [V-A]:结果对象按引用传递,追加 `output.output` 对模型可见 |
| session-events | false | 事件钩子存在,但适配器未发会话初始化 |
| native-skill-discovery | false | 无描述触发发现;技能内联进 AGENTS.md |

Tier A = veto ∧ post-tool ∧ subagents,由公式推导([CONTRACT.md](../runtime/platforms/CONTRACT.md))。三项承重能力全是 **attested 而非 true**——平台行为无文档化保证,可能静默回归,所以带证据与到期(1.5),到期必须重探。

### 2.2 适配器如何送达执行

`sage init`(opencode)写入 `.opencode/plugin/sage.js` 并把门禁脚本复制到 `.opencode/sage-hooks/`。适配器做三件事,工具映射是关键翻译层(opencode 工具名与参数形态不同于 Claude Code,而门禁只认 Claude Code 的载荷):

| opencode 工具 | 映射为 | 路径来源 |
|---|---|---|
| edit / patch / apply_patch | Edit | apply_patch 无 filePath 字段,**从 patchText 正则解析**——七月调查发现的缺口,探针闭掉的就是这一环 |
| write | Write | filePath |
| bash / shell | Bash | command |

门禁链与 claude-code 同序:**编辑类 6 门**(spec → tdd → bookkeeping → secrets → config → scope)、**bash 类 2 门**(verify → config)、**事后 3 记录器**(verify-tracker → degradation-log → manifest-sync,只写副作用、永不拦截)。feasibility 文档选定的 Top-3 门禁(tdd/spec/secrets)**全部已经在这个适配器里运行**。

拦截语义有探针实录([Tier A 证明](attestations/opencode-tier-a-2026-07-17.md)):

> `tool.execute.before fires → sage-spec-gate.sh exit 2 → throw → EDIT BLOCKED`

### 2.3 子代理不是逃逸口

task 工具派发 reviewer 进入**自己的会话**;子会话里 reviewer 自己的工具调用照常触发钩子(证明实录中「child session」的 before/after 日志)。适配器用会话记录的 `parentID` 判别子代理(parentID 只出现在 task 派生子会话,1.18.12 直播验证),judge 对子代理事件只标记不纠正(SG-11)。这是 ADR-10 质量论证的承重墙,opencode 上成立。

### 2.4 scope judge 同源:一个大脑,两条线

> one brain, one journal schema (byte-parity pinned in the adapter suite), two delivery wires — [platform.yaml](../runtime/platforms/community/opencode/platform.yaml)

`scope_judge.py` 与 claude-code 侧**逐字节共享**:journal schema、节奏、锁、pending 文件交接、SG-17 反唠叨规则全在同一脚本内;适配器只是它的「线」。交付靠 [V-A] 通道(attested 2026-08-04):结果对象按引用传递,追加字符串对模型可见。守卫完整:`SAGE_JUDGE` 环境变量跨进程隔离 judge 自己的 headless 会话;`CLAUDE_PROJECT_DIR` 钉死在项目根,防跨项目重定向。

### 2.5 fail-open 与 claude-code 同款

> Guards are guards: the cost of a false block is a broken session, so every uncertainty resolves to allow. — [sage-plugin.js](../runtime/platforms/community/opencode/setup/sage-plugin.js)

门禁缺失、spawn 异常、参数不可解析、15 秒超时——一律放行;门禁脚本自身也 fail open(见 [sage-secrets-gate.sh](../runtime/platforms/claude-code/hooks/sage-secrets-gate.sh) 的 python3 检查)。**企业 Windows 部署时 python3 依赖问题依旧存在**,与 claude-code 路径同款:捆绑运行时即可,不是重写状态机。

### 2.6 诚实边界

- **探针期间 opencode 模型后端 flaky**(启动挂起)——所以承重证明放在确定性测试(adapter-test.mjs,13/13,驱动真实门禁、独立于模型后端)上,直播会话只提供「opencode 兑现 throw」这一环;
- 能力缺口两处:session-events、native-skill-discovery 为 false(技能内联,AGENTS.md 相应变大);
- platform.yaml 自注:「Undocumented platform behaviour that can regress silently, so it expires and is re-probed」——opencode 大版本升级要重探。

## 3. opencode 产品面(外部调研,2026-08-15)

来源:[anomalyco/opencode](https://github.com/anomalyco/opencode)、[安装页](https://mintlify.wiki/anomalyco/opencode/installation)、[Issue #28686](https://github.com/anomalyco/opencode/issues/28686)。

| 维度 | 现状 |
|---|---|
| 形态 | TUI / **desktop Beta**(V2 UI,三平台安装包:mac dmg、Windows exe、Linux deb/rpm/AppImage)/ IDE 插件(多款)/ client-server |
| 模型 | 75+ provider,含本地模型(Ollama/LM Studio);**per-agent 模型绑定**(sage-reviewer 绑定即靠它) |
| 治理 | **MIT** 许可;**约 198k★**;anomalyco 维护 |
| 架构 | client/server——桌面只是「一种可能的客户端」,可远程驱动,企业品牌前端可自建在其上 |

Desktop Beta 的真实成熟度案例:2026-05 引入的 V2 UI 曾隐藏 agent/模型选择器等基础控件([Issue #28686](https://github.com/anomalyco/opencode/issues/28686)),2026-07 修复。Beta 就是 Beta——这是本路径最大的单项风险,见第 6 章。

## 4. 路径对比

### 4.1 三路径对照

| 维度 | Pi / OpenPi 底座 | claude-code + sage | **opencode + sage** |
|---|---|---|---|
| 否决闭环 | 待 spike(无公开 block 记录) | 已测量(0/3→3/3 等) | **已测量**(探针 + 13/13 确定性测试) |
| 门禁移植 | 12 门禁 TS 移植 | 零 | **零**(同一套平台无关脚本,读 `.sage/`) |
| 子代理独立审查 | 自建(pi-task 是委派用途) | 已证 | **已证**,且子代理内钩子生效 |
| 桌面 UI | 自建 Tauri / 借 OpenPi | 无 | **官方 Beta**,client-server 可换企业前端 |
| 混合模型 | 自建分类器路由 | 依赖 Claude Code 生态 | **原生** 75+ provider + per-agent 绑定 |
| 社区 / 许可 | OpenPi 199★ | — | **198k★ / MIT** |
| 主风险 | 闭环未测、宿主小众 | 无 UI、门槛高 | desktop Beta、attestation 到期 |

### 4.2 三个未知变成已知

Pi 路径的三大未知——闭环未测、门禁要移植、UI 要自建——在 opencode 路径上分别是:已被 sage-core 测过(且以确定性测试为承重证明)、零移植、Beta 已存在。二次开发的工作量从「自建 enforcement + 自建 UI」收敛为**企业层**(见第 5 章)。

### 4.3 顺带观察:手写声称会过期

[community/README.md](../runtime/platforms/community/README.md) 的手写平台表(2026-07-12 状态)仍列 opencode 为 Tier C / unclaimed;而 [README.md](../README.md) 由 `gen_truth_table.py` 从契约生成的表已是 A——手写声称过期,生成的不会,以契约为准。这是 sage 纪律的现场示范,也是本段调研优先读 platform.yaml 而非 README 表格的原因。

### 4.4 hermes:第三家 Tier A,待补的对照项

[hermes 契约](../runtime/platforms/community/hermes/platform.yaml)(2026-08-05,Nous Research 的 Hermes Agent,Tier A,maintainer: rei-stewart)是第三家 Tier A 平台,且 session-events 也是 attested。其产品面(UI 形态、模型生态)本次未调研——**不掩盖,列为待补**:若 hermes 同样有桌面端与多模型支持,它就是 opencode 之外的第二个已测量选项。

## 5. 二次开发形态(推荐)

### 5.1 不 fork

198k★ 的快速演进项目,fork 是持续的合并成本;sage 的接入方式是**插件**(`.opencode/plugin/sage.js`),不需要 fork。企业独有性由「技能包 + 企业中间件 + 品牌前端」构成,不靠分支。

### 5.2 推荐架构

```
┌─ 客户端层(三档可选,消费同一 server API)──────────────┐
│ ① 官方 desktop(Beta) / web —— 零自建                │
│ ② 轻包壳:官方 web + SSO 反代(品牌化最小成本)         │
│ ③ 完全自建企业 GUI —— OpenAPI/SDK 自写渲染层         │
└────────────────────────┬─────────────────────────────┘
                         │ HTTP/OpenAPI + SSE(端口 4096)
┌─ opencode server —— agent 语义层(100% opencode)─────┐
│ ├─ agent 循环 / 会话管理(session / messages / SSE)   │
│ ├─ 工具层:edit / bash / task / MCP / LSP             │
│ └─ 模型接入:75+ provider,per-agent 绑定(本地兜底)    │
│                                                      │
│   插件系统:tool.execute.before / after               │
│ ┌────────────────────────────────────────────────┐   │
│ │ sage 执法适配器(已发货 · Tier A · 13/13)        │   │
│ │  门禁:spec / tdd / secrets / config / scope     │   │
│ │  记录:verify-tracker / degradation / sync       │   │
│ │  judge:scope_judge.py(与 claude-code 同源)      │   │
│ └──────────────────────┬─────────────────────────┘   │
└────────────────────────┼─────────────────────────────┘
                         │ 读写
                    ┌────▼────┐
                    │ .sage/  │
                    └─────────┘
┌─ 企业治理层(100% 自建,组装成熟开源件)───────────────┐
│ IdP/SSO(Keycloak) · 审计留存(Langfuse)              │
│ OS 沙箱(Firecracker) · 签名更新 · seat(LiteLLM)      │
│ python3 捆绑(门禁脚本运行时)                         │
└─────────────────────────────────────────────────────┘
```

三层分工:agent 语义层 100% 由 opencode 承担,企业治理层 100% 自建,客户端层三档可选——两层之间用 server API 与插件系统对接,谁也不重写谁。企业治理层的开源候选(Keycloak/LiteLLM/Langfuse/Firecracker 等)为本会话外部调研所得(2026-08-15),未逐一核实,选型前需自行验证。

### 5.3 Phase-0 重定义

从「执行闭环 spike」变为「desktop Beta 稳定性 + 企业层集成验证」:

1. desktop Beta 关键流程可用性(会话/模型选择/插件加载/多平台安装包);
2. 企业层 MVP:SSO 登录 + 审计留存 + 门禁行为回归(重跑 `adapter-test.mjs`,13/13 必须保持);
3. 失败判据与旧 spike 同款:任一失败 = 停手重审,不是调参。

## 6. 风险与诚实代价

1. **desktop Beta**:V2 UI 曾回归基础控件(2026-07 修复);TUI 兜底存在,企业前端路径(§5.2)是 Beta 失败时的出口;
2. **attestation 到期**(1.5/1.4):undocumented 平台行为可能静默回归,opencode 大版本升级必须重探——重探是 sage-core 的节奏,企业侧要跟;
3. **模型后端 flaky**(探针期间实测):承重证明在确定性测试,但端上体验要靠 desktop 实测;
4. **能力缺口**:session-events、skill-discovery 为 false——影响的是自动续跑与技能按需加载,不动摇执行层;
5. **企业层自建量**:在任何路径上都存在,不是 opencode 路径的增量成本。

## 7. 结论与下一步

**结论**:底座选型从「Pi + 自建」收敛为「**opencode + sage 适配器 + 官方 desktop Beta + 企业中间件**」——这是当前唯一一条执行层已被 sage 自己测量过、且 UI 已存在的路径。Pi/OpenPi 路径降级为备选(在 opencode desktop Beta 或 attestation 重探失败时启用)。

**修订提示**:[enterprise-agent-feasibility_zh.md](enterprise-agent-feasibility_zh.md) 的 §2-5 与 [openpi-sage-analysis_zh.md](openpi-sage-analysis_zh.md) 的 §5 的底座结论应以本文为准;两份文档的修订不在本文档范围,待用户确认。

**建议下一步**:①desktop Beta 实测(下载安装 → 装 sage 适配器 → 重跑 adapter-test);②hermes 产品面调研补位;③按 §5.3 定义 Phase-0 判据。
