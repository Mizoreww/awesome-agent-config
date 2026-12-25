# Codex 操作说明

先完成 [INSTALL.md](../../INSTALL.md) 的目录展示和选择。目标使用已核实的 Codex home，默认 `~/.codex`；App/CLI 共用 home 时只安装一次。所有自管 skills 以这个目录为权威副本。

使用本仓库管理 Codex 的前提是关闭外部 agent 自动导入，以免绕过用户的选择。在选型时说明这一点；开始安装所选内容前，局部合并 templates/import-sync.toml 并显式 `--replace /desktop/external-agent-import-sync-enabled`，验证值为 false。无论选择哪些条目都执行这个前提操作；它不删除已导入内容，也不改变其他设置。

<a id="configuration"></a>
## 配置

使用 [受控文件工具](../../scripts/README.md)，只处理对应所选 patch：

| Catalog ID | 来源 → 目标 / 操作 |
| --- | --- |
| instructions | templates/AGENTS.md → AGENTS.md；已有不同内容先具体合并。已有 `## Writing Style` 一节时必须保留，做法见下一行 |
| rules-writing-style | ../writing-style.md → 合并为全局 AGENTS.md 末尾的 `## Writing Style` 一节，保留完整八条规则与示例，原有标题降一级；已有写作要求时先具体合并。Codex 没有单独的规则目录。合并后用 `wc -c` 核对：指令文件合计默认上限为 32 KiB（`project_doc_max_bytes`），本节约 6 KB。同时选择 instructions 与本项时，先在临时目录把模板和本节拼成一个文件再部署；以后更新任意一项都重新拼成完整文件，单独重装 templates/AGENTS.md 会删除本节。files.json 只保留最后一次的 `--item`，两个 ID 都写入 selection.json |
| lessons | seed-lessons --agent codex 从 templates/lessons.md 创建空白记录；将 templates/AGENTS.md 的 Memory System 段合并到全局 AGENTS（若未随 instructions 部署），显式读取 global/project lessons，保留其余用户指令 |

本仓库使用 Codex 的原生子 agent 能力，按任务和已选 skills 分工；不再部署固定模型的角色预设或设置它们的并发/嵌套限制。旧预设的处理见[迁移说明](../../docs/migration.md#codex-agent-presets)。已有 AGENTS.md 引用的工作流应与用户所选内容对齐，缺少前提时解释，不暗中补装。

Codex 的跨项目纠错写入本 home 的 lessons.md，项目纠错写入项目根目录 lessons.md。模板和真实记录均与 Claude 独立；已有 lessons 不替换为新的空白模板。

旧模板把 `model_instructions_file = "lessons.md"` 用作记忆入口。这会替换内置指令。先部署显式读取 lessons 的 AGENTS，再仅对这个确切旧值执行文件工具的 `--remove model_instructions_file`；其他自定义路径保持不变。

<a id="plugins"></a>
## 原生插件优先

为所选条目确定渠道时读取[插件选择与安装](plugins.md)：它集中维护上游 Codex 包及兼容插件的来源、selector、验证办法和源码后备原因。先查询当前 client / 账号实际可见的目录，复用已有能力；App / CLI 与 IDE 的插件支持分别核实。

更新只升级相关 marketplace，再用原生 add/update 能力更新所选包，最后查询实际版本；不无参数升级所有 marketplace。卸载使用 `codex plugin remove <selector>`，先核实创建归属和依赖关系。原生插件 cache 与内部数据库不由文件工具修改。

<a id="local-skills"></a>
## Skills

共享 ../../skills 下的 edit-config 是自有 skill，storage-analyzer 是保留上游署名的本仓库定制版，完整部署到 skills 同名目录。edit-config 处理配置查询与增删改，跟踪本仓库 main 分支；具体来源冲突与更新流程由该 skill 定义。安装全局指令不会暗中补装它；模板也提供同一工作流的读取入口。旧更新 skill 见[迁移说明](../../docs/migration.md#edit-config)。第三方 skill 从上游获取：[matt-core](../sources.md#matt)（grill-me、grill-with-docs、handoff 及其依赖）、[neat-freak](../sources.md#writing)、[asd-ste100](../sources.md#asd-ste100)、[good-paper-taste](../sources.md#good-paper-taste)、[ResearchStudio](../sources.md#researchstudio)。Matt 的整套合集 matt-workflow 使用[原生插件](plugins.md)，与 matt-core 只选一个。Codex 没有 Claude Code 内置的 dataviz。paper-reading 已退役，见[迁移说明](../../docs/migration.md#paper-reading)。

代码审查使用 Codex 自带的审查功能（CLI 为 `/review` 或 `codex review`），不需要安装审查 skill。

所有固定来源、成员与必要适配见 [sources.md](../sources.md)。

<a id="mcp"></a>
## MCP

当前目录不提供 MCP 安装项。用户自行添加的 MCP 使用 `codex mcp list / add / remove` 管理。旧 context7、playwright、openai-docs 选择按[目录精简说明](../../docs/migration.md#catalogue-slimming)处理，旧 GitHub MCP 或对应插件选择按[退役说明](../../docs/migration.md#github-mcp)处理。
