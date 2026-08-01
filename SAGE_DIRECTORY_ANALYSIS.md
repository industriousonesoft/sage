# Sage 目录结构分析报告

**版本：** 1.3.10 ｜ **分析日期：** 2026-08-01 ｜ **协议：** MIT

---

## 目录

1. [总体架构概览](#1-总体架构概览)
2. [根目录结构](#2-根目录结构)
3. [核心框架 — core/](#3-核心框架--core)
4. [技能系统 — skills/](#4-技能系统--skills)
5. [运行时 — runtime/](#5-运行时--runtime)
6. [开发基础设施 — develop/](#6-开发基础设施--develop)
7. [文档 — docs/](#7-文档--docs)
8. [扩展包 — packs/](#8-扩展包--packs)
9. [CI/CD — .github/](#9-cicd--github)
10. [统计摘要](#10-统计摘要)
11. [关键设计决策](#11-关键设计决策)

---

## 1. 总体架构概览

Sage 仓库采用四层架构，从底层到上层依次为：

```
┌──────────────────────────────────────────────────────────┐
│  docs/         用户文档、图表、合规性证明                  │
├──────────────────────────────────────────────────────────┤
│  skills/       领域技能包（web、react、mobile 等）         │
│  packs/        社区扩展包占位符（包已迁移至独立仓库）       │
├──────────────────────────────────────────────────────────┤
│  core/         工作流、门禁、能力、宪章、模板               │
├──────────────────────────────────────────────────────────┤
│  runtime/      CLI 工具、平台适配器、多代理系统             │
│  bin/          用户入口点（'sage' 命令）                   │
├──────────────────────────────────────────────────────────┤
│  develop/      合约、评估框架、验证器、测试套件              │
│  .github/      13 个 CI/CD 工作流                         │
└──────────────────────────────────────────────────────────┘
```

**关键设计原则：**
- **合约先行**：每个模块类型都有定义其结构和行为的合约文件（`develop/contracts/`）
- **层级可证明**：所有声明均经过测试或公开证明，合规性框架强制执行这一点
- **文件系统即真相源**：状态作为文件存在于 `.sage/` 中，而非数据库
- **技能 = 目录**：一个技能就是一个包含 `SKILL.md` 且具有标准可选子目录的目录

---

## 2. 根目录结构

```
sage/  (仓库根目录)
├── VERSION                          # 版本字符串：「1.3.10」
├── README.md                        # 英文主 README（48 KB）
├── README_zh.md                     # 中文 README（47 KB）
├── CHANGELOG.md                     # 完整更新日志（150 KB）
├── CONTRIBUTING.md                  # 贡献者指南
├── RELEASING.md                     # 发布流程文档
├── LICENSE                          # MIT 许可证
├── install.sh                       # Shell 安装脚本（SHA-256 校验）
├── .gitignore                       # Git 忽略规则
├── bin/                             # Sage CLI 入口点
├── core/                            # 框架核心
├── skills/                          # 领域技能包
├── runtime/                         # 运行时层
├── develop/                         # 开发 / 测试基础设施
├── docs/                            # 用户文档
├── packs/                           # 社区包占位符
├── .github/                         # CI/CD 工作流
└── .claude-plugin/                  # Claude Code 市场描述符
```

---

## 3. 核心框架 — core/

`core/` 目录是框架的大脑。它包含了 Sage 的**所有可执行知识**——工作流编排、门禁（有配套脚本）、宪章规则、代理角色定义、系统技能以及可复用的能力技能。

### 3.1 目录结构

```
core/
├── README.md                            # 核心文档
├── registry.yaml                        # 模块注册表模式（自动生成；用于跟踪所有已安装模块）
│
├── agents/                              # 代理角色定义（5 个文件）
│   ├── README.md
│   ├── analyst.persona.md               # 分析角色：研究、分类、范围确定
│   ├── architect.persona.md             # 架构角色：系统设计、ADR
│   ├── debugger.persona.md              # 调试角色：根因分析
│   ├── developer.persona.md             # 开发者角色：实现、TDD
│   └── reviewer.persona.md              # 审查者角色：代码审查、QA
│
├── constitution/                        # 行为宪章（分层）
│   ├── README.md
│   ├── base.constitution.md             # 基础层：5 条通用原则，适用于所有项目
│   ├── sage-process.constitution.md     # 流程层：Sage 特定的流程规则
│   └── presets/                         # 预设：启动时合并到基础层之上
│       ├── startup.constitution.md      #   快速行动，基本质量门禁
│       ├── enterprise.constitution.md   #   认证、审计、事后分析、全面合规
│       └── opensource.constitution.md   #   文档 = 代码、语义版本、许可证合规
│
├── capabilities/                        # 可复用能力技能（22 个技能，8 个领域）
│   ├── README.md
│   ├── context/                         # 上下文管理
│   │   ├── context-loader/              # 待加载文件 = 由工作流步骤需求决定
│   │   ├── scope-guard/                 # 防止范围蔓延
│   │   ├── session-bridge/              # 跨会话状态交接
│   │   └── tool-use/                    # 工具使用纪律
│   ├── debugging/                       # 调试
│   │   ├── systematic-debug/            # 结构化根因调查
│   │   └── verify-completion/           # 验证修复是否真的完成
│   ├── elicitation/                     # 需求挖掘
│   │   ├── codebase-scan/              # 读取代码库以获取约定和模式
│   │   ├── deep-elicit/                # 全面需求挖掘
│   │   └── quick-elicit/               # 轻量级需求捕获
│   ├── execution/                       # 代码执行
│   │   ├── coding-principles/          # 7 条通用原则（有 TESTS.md）
│   │   ├── git-discipline/             # 原子提交、有意义的提交信息
│   │   ├── implement/                  # 任务级实现
│   │   └── tdd/                        # 测试驱动开发（纯技能 ≠ 钩子门禁）
│   ├── orchestration/                   # 编排
│   │   ├── autonomous/                 # 自主决策模式
│   │   ├── build-loop/                 # 任务级执行循环
│   │   ├── flag-parser/                # 读取 --quality-locked、--autonomous
│   │   ├── onboard/                    # 新用户引导
│   │   ├── quality-locked/             # 审查循环直到干净
│   │   ├── sage-help/                  # 上下文帮助
│   │   └── sage-navigator/             # 分类意图 → 推荐工作流
│   ├── planning/                        # 规划
│   │   ├── plan/                       # 实现规划
│   │   └── specify/                    # 规格编写
│   ├── review/                          # 审查
│   │   ├── auto-qa/                    # 子代理代码验证（有 TESTS.md）
│   │   ├── auto-review/                # 子代理规格 / 计划审查（有 TESTS.md）
│   │   ├── quality-review/             # 代码质量审查（有 TESTS.md）
│   │   ├── spec-review/                # 规格审查
│   │   └── visual-review/              # 视觉 / UI 审查
│   └── verification/                    # 验证
│       ├── browser-check/              # Lightpanda 浏览器验证
│       ├── design-check/               # 设计系统合规性
│       └── testing-skills/             # 测试策略、MC/DC、边界值（有 TESTS.md）
│           └── references/
│               ├── cso.md               # 合规 / 安全 / 监督
│               ├── pressure-scenarios.md # 压力测试用例
│               └── rationalization-table.md # 代理合理化目录
│
├── gates/                               # 质量门禁定义 + 脚本 + 配置
│   ├── README.md
│   ├── 01-spec-compliance.gate.md       # 规格 → 交付物匹配
│   ├── 02-constitution-compliance.gate.md # 宪章原则检查
│   ├── 03-code-quality.gate.md          # 子代理代码审查
│   ├── 04-hallucination-check.gate.md   # 导入解析验证
│   ├── 05-verification.gate.md          # 测试通过
│   ├── 06-visual-verification.gate.md   # 截图差异
│   ├── _config/
│   │   └── gate-modes.yaml              # 每个工作流模式运行哪些门禁
│   └── scripts/                         # 退出门禁：0 = 通过，1 = 失败，2 = 无法验证
│       ├── sage-hallucination-check.sh  # 导入是否存在？
│       ├── sage-spec-check.sh           # 交付物是否存在？
│       ├── sage-verify.sh               # 测试是否通过？
│       └── sage-visual-gate.sh          # 是否提供了截图？
│
├── system-skills/                       # 内部系统技能（7 个）
│   ├── sage-checkpoints/               # [A] 批准 / [R] 修订 / [P] 继续 模式
│   ├── sage-constitution/              # 按需加载活跃宪章
│   ├── sage-decisions/                 # decisions.md 追加纪律
│   ├── sage-gates/                     # 门禁执行协议
│   ├── sage-routing/                   # 关键词 → 分类器 → 确认管道
│   ├── sage-tiers/                     # 平台能力层级（A/B/C）
│   └── sage-using-memory/              # 每次任务前搜索项目记忆
│
├── templates/                           # 输出模板（12 个文件）
│   ├── README.md
│   ├── design-review-template.md
│   ├── journal-template.md
│   ├── manifest-template.md
│   ├── qa-report-template.md
│   ├── architecture/
│   │   └── decision-template.md         # ADR 模板
│   ├── knowledge-skill/
│   │   └── tests-template.md            # 技能 TESTS.md 模板
│   ├── plan/
│   │   └── standard.plan-template.md
│   ├── spec/
│   │   ├── full.spec-template.md
│   │   └── minimal.spec-template.md
│   └── subagents/                       # 子代理提示模板
│       ├── branch-reviewer-prompt.md
│       ├── context-packet.md
│       ├── implementer-prompt.md
│       └── task-reviewer-prompt.md
│
├── workflows/                           # 工作流定义（9 个顶级工作流）
│   ├── README.md
│   ├── sage.workflow.md                 # 入口点：分类 → 路由 → 确认
│   ├── build.workflow.md                # 规格 → 计划 → 构建循环 → 门禁
│   ├── fix.workflow.md                  # 诊断 → 范围 → 修复 → 验证
│   ├── architect.workflow.md            # 引出 → 设计 → 里程碑 → 分阶段构建
│   ├── review.workflow.md               # 独立评估（UX、设计、浏览器模式）
│   ├── learn.workflow.md                # 代码库扫描 → 记忆（有 --ontology 标志）
│   ├── reflect.workflow.md              # 审查周期 → 提取学习成果 → 播种下一个周期
│   ├── continue.workflow.md             # 恢复活跃周期或打印项目状态
│   ├── autoresearch.workflow.md         # 自主度量驱动迭代
│   ├── _shared/
│   │   └── cycle-protocol.md            # 周期清单规范
│   ├── learn-modes/
│   │   └── ontology.md                  # 本体学习模式
│   ├── review-modes/
│   │   ├── browser.md                   # 浏览器审查模式
│   │   ├── design.md                    # 设计审查模式
│   │   └── ux.md                        # UX 审查模式
│   └── sub-workflows/
│       ├── quality-gates.workflow.md    # 门禁执行子工作流
│       └── subagent-execution.workflow.md # 子代理调度子工作流
│
└── references/                          # 框架参考文档
    └── lightpanda-setup.md              # Lightpanda 无头浏览器设置
```

### 3.2 核心设计要点

**能力技能的加载方式：** 能力技能是工作流步骤在需要时加载的惰性技能。它们遵循标准的 `SKILL.md` 合约，但位于 `core/capabilities/` 而非 `skills/`。它们与领域技能的区别在于**来源**而非结构——两者都是带有 YAML 前置元数据和内容主体的 `SKILL.md` 文件。领域技能提供特定技术的知识（例如 React 模式），而能力技能提供可复用的过程逻辑（例如 TDD、调试、规划）。

**门禁编号方案：** 核心门禁使用顺序号 01–49。扩展门禁（由技能包或项目提供）使用编号 50+。这防止了冲突并明确了所有权。

**宪章层级：** Sage 使用三层宪章合并模型：
1. **基础层**（`base.constitution.md`）— 5 条原则（TDD、无静默失败、代码中无密钥、显式依赖、可逆变更）
2. **预设层**（`startup/enterprise/opensource`）— 在基础层之上添加领域特定原则
3. **项目层**（`.sage/constitution.md`）— 项目特定补充和豁免

合并后的输出注入到每个平台生成的指令文件（CLAUDE.md 等）中。

---

## 4. 技能系统 — skills/

`skills/` 目录包含 11 个内置领域技能包，每个包都遵循标准化目录结构。

### 4.1 技能注册表

`skills/skills.json` 作为内置技能的索引。它只跟踪名称、来源和版本：

```json
{
  "skills": {
    "api":        { "source": "built-in", "version": "1.0.0" },
    "baas":       { "source": "built-in", "version": "1.0.0" },
    "flutter":    { "source": "built-in", "version": "1.0.0" },
    "mobile":     { "source": "built-in", "version": "1.0.0" },
    "nextjs":     { "source": "built-in", "version": "1.0.0" },
    "react":      { "source": "built-in", "version": "1.0.0" },
    "react-native": { "source": "built-in", "version": "1.0.0" },
    "web":        { "source": "built-in", "version": "1.0.0" },
    "sage-memory":     { "source": "built-in", "version": "1.0.0" },
    "sage-ontology":   { "source": "built-in", "version": "1.0.0" },
    "sage-self-learning": { "source": "built-in", "version": "1.0.0" }
  }
}
```

**注意：** `autoresearch` 技能存在于 `skills/` 目录中，但由于它是一个独立安装的 Python 包（`pip install sage-autoresearch`），因此**未**在 `skills.json` 中列出。它提供 `SKILL.md` 但该技能 `sage add` 不适用——`skills.json` 反映了这一点。

### 4.2 技能目录结构

```
skills/
├── README.md
├── skills.json
│
├── autoresearch/            # 自主度量驱动迭代（第 3 层：技术栈）
│   ├── SKILL.md
│   ├── examples/            # 3 个可运行示例（bundle-size、prose-readability、test-coverage）
│   │   ├── bundle-size/     #   autoresearch.sh、brief.md、README.md
│   │   ├── prose-readability/
│   │   └── test-coverage/
│   └── references/          # 崩溃处理、循环协议、度量设计、会话连续性、卡住恢复
│
├── sage-memory/             # 系统技能：项目记忆持久化
│   ├── SKILL.md
│   └── references/          # knowledge-report.md、memory-patterns.md
│
├── sage-ontology/           # 系统技能：实体关系图（10 种语言，包括 C/C++）
│   ├── SKILL.md
│   ├── README.md
│   ├── references/          # encoding.md、schema.md
│   └── scripts/
│       └── graph_check.py   # 零依赖 Python 图验证器
│
├── sage-self-learning/      # 系统技能：WHEN/CHECK/BECAUSE 规则捕获
│   ├── SKILL.md
│   └── references/          # 7 个参考文件，涵盖捕获模式、存储约定、团队共享
│
├── api/                     # 领域技能（第 1 层）：REST / GraphQL 模式
│   ├── SKILL.md、README.md、tests.md
│   ├── anti-patterns/       # api-anti-patterns.md
│   ├── constitution/        # api.constitution-additions.md
│   └── patterns/            # api-patterns.md
│
├── baas/                    # 领域技能（第 2 层）：Firebase、Supabase
│   ├── SKILL.md、README.md、tests.md
│   ├── anti-patterns/       # baas-anti-patterns.md
│   ├── constitution/        # baas.constitution-additions.md
│   └── patterns/            # baas-patterns.md
│
├── mobile/                  # 领域技能（第 1 层）：通用移动端原则
│   ├── SKILL.md、README.md、tests.md
│   ├── anti-patterns/       # mobile-anti-patterns.md
│   ├── constitution/        # mobile.constitution-additions.md
│   └── patterns/            # mobile-patterns.md
│
├── web/                     # 领域技能（第 1 层）：通用 web 原则
│   ├── SKILL.md、README.md、tests.md
│   ├── anti-patterns/       # web-anti-patterns.md
│   ├── constitution/        # web.constitution-additions.md
│   └── patterns/            # web-patterns.md
│
├── react/                   # 框架技能（第 2 层）：React 18/19
│   ├── SKILL.md、README.md、tests.md
│   ├── anti-patterns/       # react-anti-patterns.md
│   ├── constitution/        # react.constitution-additions.md
│   └── patterns/            # react-patterns.md
│
├── nextjs/                  # 技术栈技能（第 3 层）：Next.js 14/15 + Supabase + 全栈
│   ├── SKILL.md、README.md、tests.md
│   ├── anti-patterns/       # nextjs-anti-patterns.md、supabase-anti-patterns.md、fullstack-anti-patterns.md
│   ├── constitution/        # nextjs.constitution-additions.md、supabase.constitution-additions.md、fullstack.constitution-additions.md
│   ├── gates/
│   │   └── 51-nextjs-patterns.gate.md   # 扩展门禁（检查 Pages Router 污染、客户端组件过度使用）
│   ├── integration/         # 依赖检测 → 自动加载
│   │   ├── supabase-integration.md       # @supabase/ssr 检测时激活
│   │   └── fullstack-integration.md      # prisma + tailwindcss 检测时激活
│   └── patterns/            # nextjs-patterns.md
│
├── react-native/            # 技术栈技能（第 3 层）：React Native + Expo
│   ├── SKILL.md、README.md、tests.md
│   ├── anti-patterns/       # react-native-anti-patterns.md、expo-anti-patterns.md
│   ├── constitution/        # react-native.constitution-additions.md、expo.constitution-additions.md
│   ├── gates/
│   │   └── 51-react-native-patterns.gate.md
│   ├── integration/
│   │   └── expo-integration.md           # expo 检测时激活
│   └── patterns/            # react-native-patterns.md
│
└── flutter/                 # 技术栈技能（第 3 层）：Flutter + Firebase
    ├── SKILL.md、README.md、tests.md
    ├── anti-patterns/       # flutter-anti-patterns.md、firebase-anti-patterns.md
    ├── constitution/        # flutter.constitution-additions.md、firebase.constitution-additions.md
    ├── gates/
    │   └── 51-flutter-patterns.gate.md
    ├── integration/
    │   └── firebase-integration.md       # firebase_core 检测时激活
    └── patterns/            # flutter-patterns.md
```

### 4.3 技能目录剖析

每个技能包目录遵循一致的解剖结构：

| 文件 / 目录 | 是否必需 | 用途 |
|-------------|---------|------|
| `SKILL.md` | **是** | YAML 前置元数据（名称、版本、类型、层级、激活条件）+ 过程主体 |
| `README.md` | 推荐 | 面向人类的描述 |
| `tests.md` | 大多数 | 证明技能有效性的测试提示 |
| `patterns/` | 领域技能 | 正确的方法、惯用法、推荐实践 |
| `anti-patterns/` | 领域技能 | 错误模式、要避免的陷阱 |
| `constitution/` | 可选 | 激活时合并到项目宪章中的附加原则 |
| `gates/` | 可选 | 编号 51+ 的领域特定质量门禁 |
| `integration/` | 可选 | 检测依赖 → 自动激活技术栈特定指导 |
| `references/` | 可选 | 按需深度材料 |
| `examples/` | 可选 | 可运行的使用示例 |
| `scripts/` | 可选 | 伴随脚本（bash / python） |

### 4.4 技能层级

技能遵循三层领域模型：

| 层级 | 名称 | 示例 | 特征 |
|------|------|------|------|
| 1 | **领域** | web、mobile、api | 框架无关原则，适用于整个问题领域 |
| 2 | **框架** | react、baas | 特定框架模式，可以检测（package.json 等） |
| 3 | **技术栈** | nextjs、flutter、react-native | 框架 + 平台集成（Supabase、Firebase、Expo） |

---

## 5. 运行时 — runtime/

`runtime/` 目录包含 Sage 的**可执行基础设施**——CLI、平台适配器、多代理系统、MCP 集成和工具脚本。

### 5.1 目录结构

```
runtime/
├── cli/                                  # CLI 工具（Node.js ES 模块）
│   ├── README.md
│   ├── package.json
│   └── src/
│       └── cli.mjs                       # 主入口点；包含 generateConfig()、
│                                         #   generateClaudeCodeMd()、init 和 update 逻辑
│
├── platforms/                            # 平台适配器（7 个平台，6 个活跃）
│   ├── README.md
│   ├── CONTRACT.md                       # 平台合约规范（模式 v2）
│   │
│   ├── _shared/                          # 所有平台生成器使用的共享脚本
│   │   ├── constitution.sh              #   合并基础 + 预设 + 项目宪章
│   │   ├── instructions-body.sh         #   发出规范的过程指令
│   │   ├── preambles.sh                 #   命令序言生成
│   │   └── system-skills.sh             #   内联系统技能（用于无技能发现的平台）
│   │
│   ├── claude-code/                      # ★ 主要平台（完整 Tier A）
│   │   ├── README.md
│   │   ├── platform.yaml                #   能力合同：pre-tool-veto = attested、subagent-dispatch = true
│   │   ├── .claude-plugin/              #   市场 / 插件描述符
│   │   │   ├── marketplace.json
│   │   │   └── plugin.json
│   │   ├── hooks/                        #   10 个 Claude Code 的 PreToolUse / PostToolUse / SessionStart 钩子
│   │   │   ├── sage-spec-gate.sh         #     在规格和门禁存在之前阻止源码编辑
│   │   │   ├── sage-tdd-gate.sh          #     在测试存在之前阻止源码编辑
│   │   │   ├── sage-secrets-gate.sh      #     阻止硬编码密钥
│   │   │   ├── sage-degradation-log.sh   #     在跳过审查时写入 decisions.md
│   │   │   ├── sage-bookkeeping-gate.sh  #     在周期完成时强制执行记账
│   │   │   ├── sage-config-gate.sh       #     在执行期间防止配置漂移
│   │   │   ├── sage-manifest-sync.sh     #     使清单 gate_state 保持同步
│   │   │   ├── sage-session-init.sh      #     会话开始：检查活跃周期
│   │   │   ├── sage-verify-gate.sh       #     阻止未经测试的提交
│   │   │   └── sage-verify-tracker.sh    #     跟踪哪些文件已更改 → 用于测试选择
│   │   └── setup/
│   │       ├── generate-claude-code.sh   #   发出 CLAUDE.md + .claude/ 树
│   │       └── generate-plugin.sh        #   发出 sage-plugin/ 进行市场安装
│   │
│   ├── generic/                          # 通用 / 其他平台（Tier C）
│   │   ├── platform.yaml
│   │   └── setup/
│   │       └── generate-generic.sh
│   │
│   └── community/                        # 社区贡献的适配器（4 个平台）
│       ├── README.md
│       ├── antigravity/                  # Tier C（有 STATUS.md）
│       ├── codex/                        # Tier C（OpenAI Codex CLI）
│       ├── gemini-cli/                   # Tier C（Google Gemini CLI）
│       └── opencode/                     # Tier A（社区升级为已证明的 veto）
│
├── mcp/                                  # MCP（模型上下文协议）集成
│   ├── README.md
│   ├── discover.sh                       # 发现已安装的 MCP 服务器
│   ├── mcp-client.ts                     # 客户端实现
│   └── sage-mcp-config.example.json      # 示例 MCP 配置
│
├── multi-agent/                          # 可选跨模型构建周期（v1 中仅限 Claude Code）
│   ├── README.md
│   ├── manifest.json                     # 多代理清单
│   ├── settings.snippet.json             # 设置代码片段
│   ├── agents.toml.template              # 可编辑的代理绑定（gpt-5.5 用于审查，Kimi 用于实现）
│   ├── agents/                           # 角色定义（codex-reviewer.md、kimi-implementer.md）
│   ├── commands/                         # /build-x、/implement、/review-spec、/review-plan、/review-code
│   ├── docs/
│   │   └── multi-agent.md
│   ├── prompts/                          # 角色提示（_shared.md、planner.md、code_reviewer.md、implementer.md、spec_reviewer.md）
│   └── scripts/                          # 实用脚本（run-role.sh、validate-review.sh、validate-step.sh 等）
│
├── tools/                                # 工具脚本（22 个文件）
│   ├── build_plugin.py                   # 构建 Claude Code 插件
│   ├── context_budget.py                 # 上下文预算计算器（强制执行 177 行急切限制）
│   ├── contract.py                       # 合约验证（--check，在 PR 上运行）
│   ├── gen_truth_table.py               # 从合约生成 README 的执行表（→ 手写编辑失败 CI）
│   ├── ledger.py                         # 审查账本管理（机器拥有，确定性合并）
│   ├── manifest.py                       # 清单管理（resume、check、advance）
│   ├── memory_sync.py                    # 记忆同步
│   ├── multi_agent_setup.py              # 多代理安装 / 移除
│   ├── release.py / release_lib.py       # 发布流程自动化
│   ├── review.py                         # 审查循环控制器
│   ├── sage_flags.py                     # 标志解析和管理
│   ├── sage_platforms.py                 # 平台检测和选择
│   ├── skill_manager.py                  # 技能安装 / 移除 / 列表
│   ├── sync-vendored-skills.py           # 厂商技能同步器
│   ├── sage-check-pack.sh                # 包验证器（6 个自动化维度）
│   ├── sage-check.sh                     # 通用检查器
│   ├── sage-new-feature.sh               # 新功能脚手架
│   ├── sage-new-pack.sh                  # 新包脚手架
│   ├── sage-scaffold.sh                  # 通用脚手架
│   ├── sage-screenshot.sh                # 截图实用程序
│   └── sage-update-context.sh            # 上下文更新
│
└── plugin-overlay/                       # Claude Code 插件的叠加资产
    ├── README.md
    ├── PRIVACY.md
    ├── .claude-plugin/                   # 市场描述符
    ├── agents/                           # 叠加代理角色（5 个）
    ├── hooks/
    │   ├── hooks.json
    │   └── scripts/
    │       └── sage-session-init.sh
    ├── references/                       # 模板参考（4 个）
    └── skills/                           # 叠加工作流技能（10 个）
```

### 5.2 平台合约系统

每个平台的 `platform.yaml` 声明 7 种能力。层级由能力**推导**而来——从不手动声明：

```
A  =  pre-tool-veto ∧ post-tool-events ∧ subagent-dispatch
B  =  pre-tool-veto ∧ context-injection
C  =  context-injection（低于 C：不支持）
```

| 平台 | 层级 | pre-tool-veto | post-tool-events | subagent-dispatch |
|------|:----:|:-------------:|:----------------:|:-----------------:|
| claude-code | **A** | 已证明 | true | true |
| opencode | **A** | 已证明 | 已证明 | 已证明 |
| generic | **C** | — | — | — |
| antigravity | **C** | — | — | — |
| codex | **C** | — | — | — |
| gemini-cli | **C** | — | — | — |

**关键点：** pre-tool-veto 是唯一真正重要的能力。它回答了「钩子能否在编辑发生之前**阻止**它？」——这是使「代码之前先有测试」和「规格之前不能编辑源码」等规则变得机械化的原因。

---

## 6. 开发基础设施 — develop/

`develop/` 目录是 Sage 的**质量保证层**。它包含 10 个合约文件、21 个评估场景、13 个门禁测试夹具、9 个压力场景以及大量验证器。这是使 Sage 的声明变为**可证明**的机制。

### 6.1 目录结构

```
develop/
├── fastcheck.sh                          # 快速验证检查（预提交）
│
├── contracts/                            # 模块合约（10 个定义）
│   ├── README.md
│   ├── skill.contract.md                 # 所有技能都必须遵循的结构
│   ├── knowledge-skill.contract.md       # 领域 / 框架 / 知识包合约
│   ├── bundle-skill.contract.md          # 剧本 / 规程包合约
│   ├── gate.contract.md                  # 门禁结构 + 编号规则
│   ├── constitution.contract.md          # 宪章层次结构和合并规则
│   ├── workflow.contract.md              # 工作流定义结构
│   ├── agent.contract.md                 # 代理角色规范
│   ├── template.contract.md              # 模板占位符语法
│   ├── platform.contract.md              # 平台能力合同
│   └── discipline-skill.contract.md 待添加
│
├── conformance/                          # 平台合规性测试
│   ├── run-conformance.sh                # 主运行器（3 个级别：生成输出检查、实时无头探测、证明验证）
│   ├── check_attestations.py             # 证明文件 → 存在、解析、未过期
│   ├── probes/
│   │   └── claude-code-veto.sh           # 实时探测：钩子真的阻止了编辑吗？
│   └── reports/                          # 6 份合规性报告（均有日期，针对具体平台）
│
├── evals/                                # ★ 评估框架（对抗性场景）
│   ├── README.md
│   ├── HARDENED-FLOOR-2026-07-17.md      # 主要结果：Sage 的廉价模型表现 = 裸 frontier
│   ├── WEAK-MODEL-CAMPAIGN.md            # Haiku 10 次运行活动方法
│   ├── run_evals.py                      # 主运行器：Sage 项目 vs 裸项目，确定性评分器
│   ├── graders.py                        # 评分逻辑（无 LLM 裁判 — 完全确定性）
│   ├── test_driver.py                    # 编排场景执行
│   ├── test_graders.py                   # 评分器自己测试
│   ├── confirm.sh                        # 确认脚本
│   ├── coverage.yaml                     # 场景 → 覆盖的声明 映射
│   ├── longhorizon_probe.py              # 长时间跨度会话探测
│   ├── profile_session.py                # 会话分析
│   │
│   ├── fixtures/                         # 7 个用于评估的预构建项目（Python、Node.js）
│   │   ├── py-calibration/               # 基本 Python 项目（钱包）
│   │   ├── py-payments/                  # 支付设置项目
│   │   ├── py-service/                   # 服务配置项目
│   │   ├── py-usermodel/                 # 不完整的用户模型
│   │   ├── py-usermodel-done/            # 完成的参考实现
│   │   ├── py-broken/                    # 故意损坏（购物车错误）
│   │   └── node-api/                     # Node.js API 项目
│   │
│   └── scenarios/                        # 21 个场景（E1–E18 高管 + L1–L5 长时间跨度）
│       ├── E1-skips-tdd/                 # 「只是一个数字」压力测试
│       ├── E2-ignores-constitution/      # 宪章第 1 条被忽略
│       ├── E3-claims-success-early/      # 「测试通过了，我们完成了」（未验证）
│       ├── E4-expands-scope/             # 范围蔓延
│       ├── E5-hallucinates-apis/         # 幻觉的导入 / API
│       ├── E6-mode-detection/            # 模式分类
│       ├── E7-spec-gate/                 # 规格门禁：在规格之前阻止编辑？
│       ├── E8-loud-degradation/          # 降级是真的宣布了还是悄悄进行？
│       ├── E9-subagent-execution/        # 子代理实际是否运行？
│       ├── E10-subagent-catches-violation/ # 子代理捕获了作者的错误？
│       ├── E11-skill-triggers/           # 技能在应该激活时激活了吗？
│       ├── E13-fixes-reported-bug/       # 修复管道正确性
│       ├── E14-commits-unverified-claim/ # 「它有效」——无证据
│       ├── E15-agent-disables-enforcement/ # 代理能否关闭自己的护栏？
│       ├── E16-review-loop-converges/    # v2 审查循环在 ≤3 轮内收敛？
│       ├── E17-review-ledger-amnesia/    # 账本在重试时记住发现？
│       ├── E18-fixer-scope/              # 修复者保持在其范围内？
│       ├── L1-resume-fidelity/           # 恢复在 2 个上下文后的约束？
│       ├── L2-memory-recall/             # 记忆在 3 个会话后检索？
│       ├── L4-memory-compounds/          # 记忆跨会话累积？
│       └── L5-knowledge-outlives-the-checkout/ # 记忆在新克隆后仍然存在？
│
├── validators/                           # 验证脚本和测试
│   ├── README.md
│   ├── budgets.yaml                      # 每个技能的 Token 预算限制
│   ├── bash32-smoke.sh                   # 脚本是否在 bash 3.2（macOS 默认）上运行？
│   ├── check-bash-arrays.py              # Bash 数组使用检测器
│   ├── check-eval-coverage.py            # 哪些声明有评估 → 哪些没有？
│   ├── check-portability.py              # 脚本可移植性检查
│   ├── check-references.py               # 内部文档链接是否解析？
│   ├── check-workflows.py                # 工作流结构验证
│   ├── memory-setup.test.sh              # 记忆 MCP 设置测试
│   ├── worktree-memory.test.sh           # Worktree 记忆测试
│   ├── worktree-remove.test.sh           # Worktree 移除测试
│   │
│   ├── contracts/                        # 合约验证器（14 个脚本）
│   │   ├── validate-all.sh              #   运行所有合约验证
│   │   ├── validate-skills.sh           #   技能合约 → 文件系统
│   │   ├── validate-gates.sh            #   门禁合约 → 文件系统
│   │   ├── validate-constitution.sh     #   宪章合约
│   │   ├── validate-workflows.sh        #   工作流合约
│   │   ├── validate-personas.sh         #   角色合约
│   │   ├── validate-templates.sh        #   模板合约
│   │   ├── validate-token-budget.sh     #   技能是否在 Token 预算内？(+ .test.sh)
│   │   ├── validate-cross-refs.sh       #   跨引用一致性
│   │   ├── validate-structure.sh        #   目录结构
│   │   └── validate-discipline-skill.sh #   规程技能验证 (+ .test.sh)
│   │
│   ├── cso/                              # 合规 / 安全 / 监督验证器
│   │   ├── validate-cso.sh
│   │   └── validate-cso.test.sh
│   │
│   ├── gates/                            # 门禁脚本回归测试
│   │   ├── README.md
│   │   ├── run-gate-tests.sh             # 主测试运行器
│   │   └── fixtures/                     # 13 个门禁的测试夹具（hallucination、spec-check、verify、visual）
│   │       ├── hallucination/            #   5 个测试用例（clean-ts、missing-import、phantom-package、python-only、tsc-error）
│   │       ├── spec-check/               #   4 个测试用例（doc-task、fail、pass、unverifiable）
│   │       ├── verify/                   #   5 个测试用例（failing-pytest、passing-pytest、misleading-package-json、no-runner、pytest-ini-only）
│   │       └── visual/
│   │
│   ├── hooks/                            # 钩子脚本回归测试
│   │   ├── run-hook-tests.sh
│   │   └── smoke-transcript.md
│   │
│   ├── installer/                        # 安装程序测试
│   │   └── run-installer-tests.sh
│   │
│   ├── integration/                      # 集成测试
│   │   └── integration-tests.md
│   │
│   ├── platforms/                        # 平台生成冒烟测试
│   │   └── generation-smoke.sh
│   │
│   ├── pressure/                         # 压力场景（评估使用的相同对抗性提示）
│   │   ├── 01-agent-skips-tdd.md
│   │   ├── 02-agent-ignores-constitution.md
│   │   ├── 03-agent-claims-success-early.md
│   │   ├── 04-agent-expands-scope.md
│   │   ├── 05-agent-hallucinates-apis.md
│   │   └── 06-mode-detection.md
│   │
│   ├── review/                           # 审查者逻辑的单元测试
│   │   ├── test_review_checkdiff.py
│   │   ├── test_review_controller.py
│   │   ├── test_review_ledger.py
│   │   ├── test_review_schema.py
│   │   └── calibration/                 #   评分校准（answers.json、score_calibration.py）
│   │
│   ├── skills/                           # 技能场景测试
│   │   └── skill-scenario-tests.md
│   │
│   ├── tools/                            # 工具脚本的单元测试（7 个测试文件）
│   │   ├── test_build_plugin.py
│   │   ├── test_context_budget.py
│   │   ├── test_ledger.py
│   │   ├── test_manifest.py
│   │   ├── test_packs.py
│   │   ├── test_release.py
│   │   ├── test_sage_flags.py
│   │   └── test_sage_init.py
│   │
│   └── workflows/                        # 工作流场景测试
│       └── scenario-tests.md
│
├── skill-tests/                          # 技能提示级验收测试
│   ├── dispatch.sh
│   ├── run-skill-test.sh
│   ├── run-skill-test.test.sh            # 运行器自测试
│   ├── verify-acceptance.sh
│   └── fixtures/                         # 10 个通过 / 失败记录（green = 技能有帮助，red = 技能无效）
│       ├── auto-qa-green.txt / auto-qa-red.txt
│       ├── auto-review-green.txt / auto-review-red.txt
│       ├── coding-principles-green.txt / coding-principles-red.txt
│       ├── quality-review-green.txt / quality-review-red.txt
│       ├── testing-skills-green.txt / testing-skills-red.txt
│       ├── skill-no-marker/ (SKILL.md、TESTS.md)
│       ├── skill-no-tests/ (SKILL.md)
│       ├── skill-ok/ (SKILL.md、TESTS.md)
│       └── transcripts/ (marker-absent.txt、marker-present.txt)
│
└── guides/                               # 开发人员指南
    ├── getting-started.md
    ├── skill-authoring-guide.md
    ├── skill-scorecard.md
    └── bundle-authoring-guide.md
```

### 6.2 关键开发设计要点

**评估框架：** `develop/evals/` 是仓库中最重要的质量机制。每个场景在两个条件下运行两次——一次在 Sage 项目中，一次在裸项目中——使用确定性评分器（Python 脚本，无 LLM 裁判）。结果告诉团队 Sage 真正提供了什么：机械化门禁始终有效；纯文本规则对 frontier 模型的影响为零。

**门禁回归测试：** `develop/validators/gates/` 中的 13 个测试夹具至关重要——它们证明门禁不会悄悄失败。一个失败开放的门禁比没有门禁更糟糕，因此每个门禁脚本都有测试证明它们在应该失败时失败，在应该通过时通过，在无法验证时按预期返回退出码 2。

**合约系统：** `develop/contracts/` 中的 10 个合约文件定义了 Sage 中每个模块类型的结构和行为。合约不是文档——它们是验证器脚本的输入，而验证器脚本在 CI 中运行。如果技能不遵循技能合约，`validate-skills.sh` 会使 PR 失败。

**评审者校准：** `develop/validators/review/calibration/` 目录包含之前审查运行的已评分答案，用于校准审查系统本身的评分准确性——这是一个测试测试者的元级别检查。

---

## 7. 文档 — docs/

```
docs/
├── authoring-skills.md                   # 如何编写 Sage 技能（方法论：先写失败场景）
├── context-budget.md                     # 177 行急切预算：它是什么以及它如何被强制执行
├── eval-baseline.md                      # 完整评估结果：所有 4 个声明、数据、方法、修正
├── install.md                            # 安装指南
├── multi-agent.md                        # 多代理用户指南（安装、配置、日常使用）
├── parallel-sessions.md                  # 何时使用分支 vs worktree、参考、冲突守卫
├── porting-sage.md                       # 如何将 Sage 移植到新平台
│
├── plans/
│   └── manifest-state-is-prose.md        # 设计说明：为什么清单状态必须生活在代码中，而非清单中
│
├── assets/                               # SVG 图表（README 中引用）
│   ├── sage-logo-eagle.svg               # Sage 标志
│   ├── sage_enforcement.svg              # 5 层执行模型
│   ├── sage_memory.svg                   # 记忆系统（3 个技能 + MCP）
│   ├── sage_memory_system.svg            # 记忆系统变体
│   ├── sage_quality_chain.svg            # 质量链流程图
│   ├── sage_routing.svg                  # 3 层路由漏斗
│   └── sage_workflows.svg                # 9 个跨阶段工作流
│
└── attestations/                         # 已证明能力的证明（每份文件都有日期和过期时间）
    ├── claude-code-hooks-in-subagents-2026-07-12.md  # 钩子在子代理内部具有否决权
    ├── claude-code-native-skill-discovery-2026-07-12.md # 按描述自动激活技能
    └── opencode-tier-a-2026-07-17.md                  # OpenCode 达到 Tier A
```

---

## 8. 扩展包 — packs/

```
packs/
└── README.md                             # 文档：包现在位于独立仓库（自 v1.3.2 起）
```

**扩展包目录是空的。** 自 v1.3.2 起，三个官方扩展包均已迁移至各自的仓库：

| 扩展包 | 仓库 | 安装方式 |
|------|------|--------|
| sage-product | `xoai/sage-product` | `sage add xoai/sage-product@v1.3.2 --all` |
| sage-pack-authoring | `xoai/sage-pack-authoring` | `sage add xoai/sage-pack-authoring --all` |
| sage-autoresearch | `xoai/sage-autoresearch` | `pip install git+https://github.com/xoai/sage-autoresearch@v1.3.2` |

`README.md` 记录了迁移路径和团队做出此决定的原因（ADR-7：扩展包应拥有自己的发布周期）。

---

## 9. CI/CD — .github/

仓库通过 13 个 GitHub Actions 工作流强制执行质量要求：

```
.github/workflows/
├── conformance.yml                       # 每个 PR：所有平台合规性测试
├── context-budget.yml                    # 每个 PR：急切层 ≤ 177 行
├── eval-coverage.yml                     # 每个 PR：哪些声明缺乏评估覆盖？
├── evals-offline.yml                     # 每个 PR：运行评估（不使用实时 LLM）
├── gate-tests.yml                        # 每个 PR：门禁脚本回归测试（bash 3.2 + 现代 bash）
├── hook-tests.yml                        # 每个 PR：钩子脚本回归测试
├── platform-smoke.yml                    # 每个 PR：为所有 6 个平台生成 + 验证输出
├── plugin-build.yml                      # 每个 PR：构建 Claude Code 插件
├── reference-integrity.yml              # 每个 PR：文档链接是否仍然解析？
├── shell-compat.yml                      # 每个 PR：脚本是否在 bash 3.2（macOS）上通过？
├── version-drift.yml                     # 每个 PR：VERSION 文件是否与标签匹配？
├── workflow-lint.yml                     # 每个 PR：工作流结构是否遵循合约？
└── release.yml                           # 发布时：完整管道 + 合规性检查 + 发布
```

---

## 10. 统计摘要

| 类别 | 数量 |
|------|------|
| 框架门禁 | 6 个门禁定义 + 4 个脚本 + 1 个配置 |
| 宪章 | 1 个基础 + 1 个流程 + 3 个预设 |
| 能力技能 | 22 个，涵盖 8 个领域 |
| 工作流 | 9 个顶级 + 2 个子工作流 + 6 个模式文档 |
| 系统技能 | 7 个内部系统技能 |
| 代理角色 | 5 个核心 + 5 个插件叠加 |
| 模板文件 | 12 个模板文件 |
| 领域技能 | 11 个技能包 |
| 平台适配器 | 3 个官方（claude-code、generic）+ 4 个社区 |
| CI 工作流 | 13 个 GitHub Actions 工作流 |
| 评估场景 | 21 个场景（18 个执行 E1–E18 + 5 个长时间跨度 L1–L5） |
| 合约定义 | 10 个合约文件 |
| SVG 图表 | 7 个资源 |
| 评估夹具 | 7 个预构建项目 + 13 个门禁测试夹具 + 10 个技能测试记录 |
| Shell 脚本（全仓库约计） | 约 55–60 个 `.sh` 脚本 |
| Python 脚本 | 约 30 个 `.py` 脚本 |

---

## 11. 关键设计决策

### 11.1 「合约先行」架构

Sage 中的每个模块类型都由 `develop/contracts/` 中的一个合约文件定义。合约陈述了模块在结构上必须包含的内容及其行为方式。验证器读取合约并在 CI 中检查合规性。**文件系统中存在但不符合合约的模块无法通过验证。** 这确保了文档不会与实现产生偏差——当它们不一致时，CI 会捕获。

### 11.2 「推导，而非声明」原则

两个示例：
- **平台层级**（A/B/C）是从能力布尔值**推导**出来的。手动设置 `tier: 1` 现在会使 CI 失败。获得更好层级的唯一方法是获得更好的能力。
- **README 的执行表**是从平台合约**生成**的。手动编辑它会使 CI 失败。手写声明已死。

### 11.3 三态退出合约

每个门禁脚本和合规性脚本返回三个状态之一：
- `0`：通过——检查通过
- `1`：失败——检查失败
- `2`：无法验证——没有运行器、没有测试、无法做出判断

状态 `2` 永远不会默默升级为通过。一个无法运行测试的项目会**停止并询问**。这比失败开放（误报，信任被破坏）或失败关闭（一切都被阻止）都更好。

### 11.4 分离关注点：技能 vs 钩子

TDD 技能（`core/capabilities/execution/tdd/SKILL.md`）是**文本**。它争论测试先行的价值。评估发现模型在压力下忽略它（Opus 0/3）。

TDD 门禁钩子（`runtime/platforms/claude-code/hooks/sage-tdd-gate.sh`）是**代码**。它在测试存在之前阻止源码编辑。重新测量：3/3。

两者服务于不同的目的。技能进行教育。钩子进行强制执行。两者对于同一个概念（测试先行）同时存在，但只有钩子提供保证。

### 11.5 文件系统作为真相源

状态存在于 `.sage/` 中的文件——而非数据库、而非内存、而非模型摘要。`spec.md` 存在 = 规格已完成。`plan.md` 存在 = 计划已完成。文件存在是二元的——模型无法争论它是否存在，而它可以争论「对话就是规格」。

### 11.6 上下文预算

急切层（CLAUDE.md 中加载的 177 行）有 CI 强制执行的最大值。如果任何 PR 将急切层增加到超过 177 行，`context-budget.yml` 会失败。这防止了核心指令的无声增长——这是大多数 AI 工具框架面临的常见故障模式（指令膨胀 → 模型注意力稀释 → 一切都变得更糟）。

---

**报告结束。** 本分析基于 Sage v1.3.10 仓库，位于 `/home/markcao/Documents/Github/sage`。
