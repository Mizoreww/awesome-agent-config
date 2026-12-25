<!-- 用户表格与 catalog.md、README.md 同步维护。 -->

[English](README.md) | **中文** | [更新日志](CHANGELOG.zh-CN.md)

# Awesome Agent Config

一个仓库维护 [Claude Code](https://claude.com/claude-code) 和 [Codex](https://developers.openai.com/codex/) 的全局指令、写作规则、插件、共享 skills 与纠错记忆。已有 agent 负责识别平台、解释选项并安装你选择的内容。macOS、Linux、Windows、WSL 共用这套对话流程，具体命令按本机 client 核实。

## 快速开始

当前发布主线为 [Mizoreww/awesome-agent-config](https://github.com/Mizoreww/awesome-agent-config) 的 `main`。从旧仓库名或开发分支升级时，请按 [v4 迁移说明](docs/migration.md#repository-identity)处理。

在 Claude 或 Codex 中打开这份 checkout，或把**当前正在阅读的仓库页面 URL**与下面这段请求一起发给 agent。分享分支页面时保留 URL 中的 branch/ref。

> 请读取我提供的 checkout 或仓库页面中的 INSTALL.md，使用与这份 README 相同的分支/revision。默认配置当前对话使用的 agent。检查系统、client 和已有配置，直接在当前对话中按分类完整列出这个 agent 支持的安装项，连续编号，附上具体用途、作者推荐与已安装状态。优先使用可用的原生多选问答；没有时让我在对话里选择多个编号或名称。选项直接显示在对话中，不生成单独的 Markdown 文档或报告。根据我的选择安装和验证，保留已有定制。

Agent 会在当前对话中只展示目标 agent 支持的完整选项，附上用途与推荐。客户端有真正的多选问答工具时，按分类勾选；没有时，直接回复多个编号、名称或自然语言选择。Agent 会遵守工具的实际限制，并沿用你已经明确的选择。插件整包占一个编号并列出成员，包内已有能力不会再重复安装。目录共 16 个 ID，作者推荐 9 项，Claude 与 Codex 共用同一套，依据见[推荐依据](catalog.md#recommendations)。推荐标记不代表你已同意安装。

之后直接说“添加 asd-ste100”“更新我上次选择的内容”或“移除 storage-analyzer”。已有选择会沿用，没有提到的已安装项不会被卸载。两端统一使用 `edit-config` 查询、增删改、修复和更新配置，跟踪本仓库的 `main` 分支。查询只读；未安装 skill 时，全局指令提供同一工作流的读取入口。

优先使用原生插件命令；所选范围或 client 需要时，agent 再按仓库说明采用源码安装。你无需自己判断 npx、插件和 skill 复制渠道。Codex 安装会关闭外部 agent 自动导入，使安装内容遵循你的选择。Windows 与 WSL 分别检测配置，共用 home 的 App/CLI 会复用已有安装。

Codex 会先复用已有的同等能力，再核实上游 Codex 包与兼容插件。[插件说明](platforms/codex/plugins.md)集中记录具体渠道和限制。

[安装流程](INSTALL.md) · [Claude 操作说明](platforms/claude/README.md) · [Codex 操作说明](platforms/codex/README.md) · [完整目录与整包成员](catalog.md)

## 分类目录

下表同时列出 Claude 与 Codex 的能力。第三方原版从上游安装，本仓库保存自有 skill 与保留署名的定制版。handoff 只来自 Matt 的上游合集。`—` 表示本仓库未为该 agent 提供该项，agent 展示选择时会过滤它。**★** 表示作者推荐，两端使用同一套推荐。准确渠道、稳定 ID 与推荐标记以 [catalog.md](catalog.md) 为准。

### Core · 基础配置

| 项目 | 来源 | 功能 | Claude | Codex |
| --- | --- | --- | --- | --- |
| **CLAUDE.md / AGENTS.md** | [本仓库](platforms/claude/README.md#configuration) | 各 agent 独立的全局指令 | 模板 ★ | 模板 ★ |
| **Writing style rule** | [本仓库](platforms/claude/README.md#configuration) | 完整英文写作要求与示例 | 规则 ★ | AGENTS.md 段落 ★ |
| **Lessons** | [本仓库](platforms/codex/README.md#configuration) | 独立空白全局记录及记忆规则，保留真实纠错历史 | 模板 ★ | 模板 ★ |

### Workflow · 工作流

| 项目 | 来源 | 功能 | Claude | Codex |
| --- | --- | --- | --- | --- |
| **pstack** | [poteto（Lauren Tan）](https://github.com/cursor/plugins/tree/main/pstack) | 工程工作流包，作为主要开发流程使用，从 poteto-mode 开始；Claude 版 60 个 skill 中 59 个仅手动触发。Codex 使用非官方移植版 [open-pstack](https://github.com/ericlitman/open-pstack) | 原生插件 ★ | 非官方插件 ★ |
| **matt-core** | [Matt Pocock](https://github.com/mattpocock/skills) | 合集中推荐的 skill：grill-me（动手前追问方案）、grill-with-docs（追问方案并记录术语和决策）、handoff（把工作交接给新会话），附带它们依赖的 grilling 与 domain-modeling | 精选源码 ★ | 精选源码 ★ |
| **matt-workflow** | [Matt Pocock](https://github.com/mattpocock/skills) | 整套合集：27 个 skill，覆盖规划、规格、TDD、调试与审查，其中多数开发类 skill 在 pstack 中有对应功能。已包含 matt-core，两者选一个 | 原生插件 | 原生插件 |
| **neat-freak** | [khazix-skills](https://github.com/KKKKhazix/khazix-skills/tree/2b4a645cfdc894156ae347d897723562f719ce95/neat-freak) | 对齐项目文档、agent 规则、获准维护的记忆及工作区残留 | 上游安装 ★ | 上游安装 ★ |
| **edit-config** | [本仓库](skills/edit-config/SKILL.md) | 查询和管理 main 的配置，两端共用 | 内置 skill ★ | 内置 skill ★ |

### Design & Content · 设计与内容

| 项目 | 来源 | 功能 | Claude | Codex |
| --- | --- | --- | --- | --- |
| **frontend-design** | [Anthropic](https://github.com/anthropics/claude-plugins-official) | 前端视觉与界面设计 | 原生插件 | 插件 / 源码 |

### Slides · 演示文稿

| 项目 | 来源 | 功能 | Claude | Codex |
| --- | --- | --- | --- | --- |
| **frontend-slides** | [zarazhangrui](https://github.com/zarazhangrui/frontend-slides) | 零依赖 HTML 演示文稿，支持 PPT 转换与多种风格 | 原生插件 | 兼容插件 / 源码 |
| **ppt-master** | [hugohe3](https://github.com/hugohe3/ppt-master) | 从 PDF / DOCX / URL / Markdown 生成可编辑 PPTX、形状与动画；首次使用准备运行环境 | 原生插件 | 精选源码 |

### Storage · 存储分析

| 项目 | 来源 | 功能 | Claude | Codex |
| --- | --- | --- | --- | --- |
| **storage-analyzer** | [khazix-skills（定制）](https://github.com/KKKKhazix/khazix-skills/tree/fcba3adcf5def1ccd4bb688de93060227471b129/storage-analyzer) | 只读磁盘分析、交互 HTML 报告与受保护的清理入口；包含 Linux 支持和安全修复 | 内置 skill | 内置 skill |

### Academic Research · 学术研究

| 项目 | 来源 | 功能 | Claude | Codex |
| --- | --- | --- | --- | --- |
| **asd-ste100** | [danyuchn/asd-ste100-skill](https://github.com/danyuchn/asd-ste100-skill) | ASD-STE100 简化技术英语写作规则与 linter | 上游安装 ★ | 上游安装 ★ |
| **good-paper-taste** | [ShinyBoker/GoodPaperTaste](https://github.com/ShinyBoker/GoodPaperTaste) | 独立科研合作者：判断选题、精简方法、解读结果、提炼论文主线。上游 prompt 未声明许可证，本仓库只提供链接，不复制原文 | 上游安装 ★ | 上游安装 ★ |
| **ResearchStudio Idea** | [Microsoft](https://github.com/microsoft/ResearchStudio) | idea_spark、paper_search、scoop_check；完整源码，首次使用准备依赖 | 精选源码 | 精选源码 |
| **ResearchStudio Reel** | [Microsoft](https://github.com/microsoft/ResearchStudio) | paper2assets、paper2poster、paper2video、paper2blog、paper2reel，独立选择 | — | 精选源码 |

完整包成员见 [catalog.md](catalog.md#members)，源码 revision 与适配见 [sources.md](platforms/sources.md)。存储分析的定制记录在 [UPSTREAM.md](skills/storage-analyzer/UPSTREAM.md)，曾通过 [khazix-skills#50](https://github.com/KKKKhazix/khazix-skills/pull/50) 提交上游，该 PR 已关闭，未合并。代码审查使用各 agent 自带的审查功能，不提供安装项。

## 目录结构

```text
.
├── README.md / README.zh-CN.md   # 用户指南与分类表格
├── AGENTS.md / CLAUDE.md         # 本仓库的工作指令
├── INSTALL.md                   # Agent 引导的安装与更新
├── MAINTAIN.md                  # Agent 修改本仓库的流程
├── catalog.md                   # ID、支持范围、推荐与渠道
├── skills/                      # 自有及定制 skill 的完整源码
├── platforms/
│   ├── claude/                  # Claude 指令与 lessons
│   ├── codex/                   # Codex 指令、lessons 与插件说明
│   ├── writing-style.md         # 两端共用的写作规则
│   └── sources.md               # 外部 revision、成员与适配
├── scripts/                     # 受控文件操作与专用小工具
├── lessons.md                   # 本仓库的项目纠错历史
├── docs/                        # 方案与历史迁移记录
└── install.sh / install.ps1     # 指向 INSTALL.md 的兼容提示
```

## 关键机制

- **对话选型**：完整编号列表、用途解释与用户选择记录。插件使用目标 agent 的原生工具管理；自管文件通过受控复制和局部合并部署。
- **独立记忆**：Claude 使用自己的全局 `lessons.md` 与项目 `memory/MEMORY.md`；Codex 使用自己的全局 `lessons.md` 与项目根目录 `lessons.md`。模板和真实历史各自保留，仅在缺少全局记录时创建空白文件。
- **个人设置由用户决定**：模型、权限与状态栏设置不在本仓库的范围内，只有你提出要求时 agent 才会修改。Codex 使用原生子 agent 能力，不安装自定义角色预设。
- **配置管理**：edit-config 跟踪 main 并记录实际 revision；来源策略冲突时明确选择是否迁移，保留已有选择与定制。安装与维护不需要旧 Claude/Codex 分支。
- **限定修改范围**：保留用户定制、凭据、hooks 和记忆数据库，通过备份与文件归属支持更新和明确移除。ResearchStudio Idea/Reel、PPT Master 只准备完整源码，运行依赖留到首次使用。

## 自定义

你可以直接让 agent 维护仓库本身。它会遵循 [MAINTAIN.md](MAINTAIN.md)，修改完整内容和安装办法，并同步目录与两份 README。

| 请求示例 | Agent 负责修改的内容 |
| --- | --- |
| “加上这个 skill，说明什么时候用” | 自有 skill 保存源码，第三方原版记录上游安装配方，并维护平台支持、分类与用途 |
| “更新 ResearchStudio” | 记录的上游 revision、成员和必要适配，在隔离环境验证 |
| “修改这个 skill / 删除这个选项” | 当前源码与引用；删除记录说明旧 ID 的处理，不静默卸载用户副本 |
| “推荐这些 skills” | 两端共用的作者推荐标记 |
| “调整 Claude / Codex 指令或 lessons 策略” | 对应 agent 的模板与配套记忆规则 |

查询和修改已安装的配置时使用 [edit-config](skills/edit-config/SKILL.md)，修改操作遵循 [INSTALL.md](INSTALL.md)。根目录 AGENTS.md、CLAUDE.md、lessons.md 属于本仓库；待部署的全局文件在各平台的 templates 中。

## 致谢

- [poteto（Lauren Tan）的 X](https://x.com/poteto) — pstack 作者
- [Matt Pocock 的 YouTube 频道](https://www.youtube.com/@mattpocockuk) — grill-me、grill-with-docs、handoff 作者
- [Pocock's flow, Poteto's rules](https://nikolasbarwicki.substack.com/p/pococks-flow-potetos-rules) by Nikolas Barwicki — Matt 的流程决定工作顺序，pstack 的 skill 可以加入这套流程，下一步只由一套体系决定

## License

本仓库采用 MIT 许可，内置和获取的第三方组件保留各自许可。
