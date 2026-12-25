# 完整安装目录

本文件定义当前仓库的完整能力、稳定 ID、平台支持和作者推荐；安装与维护直接使用当前内容。最后一列是作者推荐，所有 agent 共用同一套。推荐的来源与调整见[推荐依据](#recommendations)。当前共 16 个 ID，推荐 9 项。

本文件供 agent 读取。面向用户时，按用户语言直接在当前对话展示目标 agent 的完整目录：保留分类，跨分类连续编号，只读当前目标的平台列，附用途、作者推荐和实际已安装状态。平台列“—”的项不进入该目标选择。依赖未准备时显示前提；不要隐藏受支持的选装项。按 [INSTALL 的选型交互](INSTALL.md#choose-options)优先使用真实多选问答，或在对话接收多个编号；未要求导出时不另建选型文档。其余安装行为由 [INSTALL.md](INSTALL.md) 定义；修改目录和来源按 [MAINTAIN.md](MAINTAIN.md) 同步两份 README 与操作说明。

“原生插件”使用该 agent 的原生命令；兼容包仍需核实当前 manifest、所需 hooks/MCP 与 client 支持。目录并不宣称每个外部包已在所有 OS 验收。共用名字也不意味着两平台必须选同一渠道。

第三方原版由上游分发，这里记录安装方式；本仓库只保存作者自有或明确维护的定制 skills。handoff 只来自 Matt 上游，不单独编号或维护副本。代码审查使用 agent 自带的审查功能，不提供安装项。

## Core · 基础配置

| ID | 安装项与用途 | Claude | Codex | 推荐 |
| --- | --- | --- | --- | --- |
| instructions | 全局指令（Claude 的 CLAUDE.md / Codex 的 AGENTS.md） | [平台配置](platforms/claude/README.md#configuration) | [平台配置](platforms/codex/README.md#configuration) | 推荐 |
| rules-writing-style | 清晰、准确的写作规则；完整英文要求及示例 | [平台配置](platforms/claude/README.md#configuration) | [平台配置](platforms/codex/README.md#configuration) | 推荐 |
| lessons | 空白全局纠错记录；保留现有真实记录 | [平台配置](platforms/claude/README.md#configuration) | [平台配置](platforms/codex/README.md#configuration) | 推荐 |

## Workflow · 工作流

| ID | 安装项与用途 | Claude | Codex | 推荐 |
| --- | --- | --- | --- | --- |
| pstack | poteto（Lauren Tan）的工程工作流包，作为主要开发流程使用，主入口 poteto-mode；Codex 使用非官方移植版 open-pstack | [原生插件](platforms/claude/README.md#pstack) | [原生插件（非官方移植）](platforms/codex/plugins.md#pstack) | 推荐 |
| matt-core | Matt Pocock 合集中推荐的 grill-me、grill-with-docs、handoff，以及它们调用的 grilling、domain-modeling | [固定源码](platforms/sources.md#matt) | [固定源码](platforms/sources.md#matt) | 推荐 |
| matt-workflow | Matt Pocock 的整套合集，27 个 skill，已包含 matt-core；成员见下方 | [原生插件](platforms/claude/README.md#plugins) | [原生插件](platforms/codex/plugins.md) | — |
| neat-freak | 知识、文档与工作区收尾 | [上游安装](platforms/sources.md#writing) | [上游安装](platforms/sources.md#writing) | 推荐 |
| edit-config | 查询、增删改、修复与更新配置；两端共用，跟踪 main | [共享 skill](platforms/claude/README.md#local-skills) | [共享 skill](platforms/codex/README.md#local-skills) | 推荐 |

## Design & Content · 设计与内容

| ID | 安装项与用途 | Claude | Codex | 推荐 |
| --- | --- | --- | --- | --- |
| frontend-design | 前端视觉设计 | [原生插件](platforms/claude/README.md#plugins) | [原生插件](platforms/codex/plugins.md)；[固定源码](platforms/sources.md#anthropic) | — |

## Slides · 演示文稿

| ID | 安装项与用途 | Claude | Codex | 推荐 |
| --- | --- | --- | --- | --- |
| frontend-slides | HTML slides 与 PPT 转换 | [原生插件](platforms/claude/README.md#plugins) | [原生兼容插件](platforms/codex/plugins.md)；[源码后备](platforms/sources.md#slides) | — |
| ppt-master | 可编辑 PPTX；Codex 仅安装必要 skill 源码 | [原生插件](platforms/claude/README.md#plugins) | [固定源码](platforms/sources.md#slides) | — |

## Storage · 存储分析

| ID | 安装项与用途 | Claude | Codex | 推荐 |
| --- | --- | --- | --- | --- |
| storage-analyzer | 只读存储分析与交互报告 | [本地 skill](platforms/claude/README.md#local-skills) | [本地 skill](platforms/codex/README.md#local-skills) | — |

## Academic Research · 学术研究

| ID | 安装项与用途 | Claude | Codex | 推荐 |
| --- | --- | --- | --- | --- |
| asd-ste100 | ASD-STE100 简化技术英语写作规则与 linter | [上游安装](platforms/sources.md#asd-ste100) | [上游安装](platforms/sources.md#asd-ste100) | 推荐 |
| good-paper-taste | 以独立科研合作者的身份判断选题、精简方法、解读结果和提炼论文主线 | [上游安装](platforms/sources.md#good-paper-taste) | [上游安装](platforms/sources.md#good-paper-taste) | 推荐 |
| researchstudio-idea | idea_spark、paper_search、scoop_check；最小源码 | [固定源码](platforms/sources.md#researchstudio) | [固定源码](platforms/sources.md#researchstudio) | — |
| researchstudio-reel | paper2assets、paper2poster、paper2video、paper2blog、paper2reel | — | [固定源码](platforms/sources.md#researchstudio) | — |

<a id="members"></a>
## 整包成员

原生插件安装前重新读取上游 manifest。如果成员与下面快照不同，完整告知用户后按其选择继续，不能在更新时静默扩大范围。

- **pstack（Claude，0.15.51 快照）**：60 个 skill，其中 59 个仅手动触发，setup-pstack 可由模型触发。首次使用先运行 `/pstack:setup-pstack`，日常入口为 `/pstack:poteto-mode`。
- **pstack（Codex，open-pstack 1.23.0 快照）**：66 个 skill，全部出现在模型可见的 skill 列表中，会占用列表的字符预算。
- **matt-core**：共 5 个 skill，两端相同。直接使用 grill-me、grill-with-docs、handoff，三者仅手动触发。grilling 与 domain-modeling 是依赖：grill-me 调用 grilling，grill-with-docs 调用 grilling 和 domain-modeling，两个依赖也可由模型触发。
- **matt-workflow（1.3.2 快照）**：两端均为上游完整插件，共 27 个。同一个 agent 在 matt-core 与 matt-workflow 中只选一个，否则 matt-core 的五个 skill 会重复。开发流程以 pstack 为主：TDD、调试、实现、原型、审查、架构设计、PR、复盘和讲解在 pstack 中都有对应的 skill 或 playbook。
  - 可由模型触发 11 个：codebase-design、code-review、diagnosing-bugs、domain-modeling、grilling、pr、prototype、research、tdd、wizard、writing-for-agents。
  - 仅手动触发 16 个：ask-matt、grill-me、grill-with-docs、handoff、implement、implement-spec、improve-codebase-architecture、retro、setup-matt-pocock-skills、teach、to-questionnaire、to-spec、to-tickets、triage、wait-what、wayfinder。
- **researchstudio-idea**：idea_spark、paper_search、scoop_check。
- **researchstudio-reel**：paper2assets、paper2poster、paper2video、paper2blog、paper2reel。

历史来源及条目迁移见 [迁移说明](docs/migration.md)，这些记录不限制当前能力的正常维护。

<a id="recommendations"></a>
## 推荐依据

推荐名单由作者指定，Claude 与 Codex 共用同一套。初始名单来自两个历史分支的交互安装菜单默认项（2026-09-13 核对，Bash 与 PowerShell 一致）。安装、更新与查询不需要获取历史分支。

| Agent | 初始来源快照 |
| --- | --- |
| Claude | main · d65cbda0058be09e4771f4603ccf45b3a589583b |
| Codex | codex · fdd3e50aca09d1b80ac416f320f42bc0ecef5faa |

- Claude 原 `rules-common` 默认项对应 `rules-writing-style`；两端的旧更新项对应 `edit-config`。
- 2026-09-17 移除 Codex 的三个自定义角色预设和两端的 GitHub MCP。2026-10-09 `asd-ste100` 接替 `paper-reading`。
- 2026-12-24 作者根据实际使用情况精简目录：退役 26 个 ID，包括基础配置中的 `settings`、`permissions`、`statusline`；Matt 合集保留，只推荐其中的 grill-me、grill-with-docs、handoff，因此新增 `matt-core`，`matt-workflow` 取消推荐；`frontend-design` 取消推荐；新增 `pstack` 和 `good-paper-taste`。两端推荐合并为同一套，`pstack` 与 `rules-writing-style` 在 Codex 上同样推荐；`pstack` 的 Codex 渠道是非官方移植版。旧 ID 按[迁移说明](docs/migration.md#catalogue-slimming)处理。
