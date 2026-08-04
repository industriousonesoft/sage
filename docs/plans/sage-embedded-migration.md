# Sage Embedded 迁移方案

## 决策

Sage 是嵌入式固件工作的唯一生命周期与命令入口。领域资产以独立版本化的 `sage-embedded` 扩展交付；安装后的工程只使用 Sage 命令和 Sage 项目状态。

## 扩展包与项目目录

扩展包完整保留嵌入式工具 skill 及其脚本、离线知识库、专项 modes，以及 architecture、conventions、hardware、guides、governance 模板。

`sage add` 安装时将扩展资产写入 `sage/extensions/sage-embedded/`，将可发现的 skills 写入项目的 `sage/skills/`。包管理器记录源文件哈希；升级遇到用户已修改的受管资产时写入同级 `.new` 文件，不覆盖用户内容。

执行 `sage embedded init` 后，项目专属状态位于 `.sage/embedded/`：

- `hw-lock.yaml`：引脚、DMA、IRQ、定时器的机器可读资源分配表。
- `profile.yaml`：探测到的芯片、构建系统和 RTOS 信号。
- 规范模板和 `evidence.md`：团队维护的项目资产。

扩展包的完整内容始终安装；profile 只决定暴露给 Agent 的相关 skills 与路由索引，避免将所有资料塞入每次上下文。

不兼容 Sage 生命周期的遗留脚本不会随扩展发行或部署，避免产生第二套命令入口或状态运行时。

## 工作流与验证

Sage 的 build、fix、review、continue 是唯一主流程。嵌入式任务首先判断是否改动引脚、DMA、IRQ、定时器、时钟或外设实例；若涉及资源变更，必须先冻结资源，再进入实现和计划审批。纯算法或文档改动不会被无关硬件锁阻塞。

质量链依次执行 Sage 核心门禁，以及嵌入式硬件锁、架构和工具/目标机证据门禁。验证结果统一为三态：

- `PASS`：提供实际执行的命令与关键输出。
- `FAIL`：验证失败，必须修复或升级处理。
- `UNVERIFIABLE`：缺少开发板、探针、串口设备或仪器等前置条件；必须给出待执行命令和交接清单，不能宣称任务“已验证完成”。

## 平台与兼容策略

Claude Code 与 OpenCode 沿用 Sage 已有的机械门禁能力。Codex、Gemini CLI、Antigravity、Cursor、Copilot 与 Windsurf 按 Sage 实际能力层级降级；generic 路径只生成可手动执行的检查说明，不宣称不存在的拦截能力。

此扩展仅面向新的 Sage 项目；不提供自动转换，也不维护双运行时。

## 验收标准

- 工具 skills、refs、modes、模板和工具文件都有可核对的完整资产清单。
- 覆盖包安装、哈希感知升级和安全卸载的测试。
- 覆盖 STM32/CMake、ESP-IDF、Keil、PlatformIO、RT-Thread、显式 profile 和无探测信号场景。
- 覆盖有效硬件锁、重复 pin/DMA/IRQ/timer、缺失硬件锁，以及目标机不可用时的 `UNVERIFIABLE`。
- 覆盖 Sage 原生门禁平台与 generic 降级平台的行为差异。
