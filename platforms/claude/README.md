# Claude 操作说明

先完成 [INSTALL.md](../../INSTALL.md) 的目录展示与用户选择。目标默认是已核实的 Claude config directory；全局默认 `~/.claude`，支持用户指定的 `CLAUDE_CONFIG_DIR`。命令先以本机 `claude ... --help` 核实。

<a id="configuration"></a>
## 配置与规则

使用 [managed_files.py](../../scripts/README.md) 的预览、受控复制与局部合并；模板在本目录的 templates 下。

| Catalog ID | 来源 → 目标 / 操作 |
| --- | --- |
| instructions | templates/CLAUDE.md → CLAUDE.md，包含 edit-config 调用入口；现有不同文件需要具体合并，不直接覆盖 |
| lessons | seed-lessons --agent claude 从 templates/lessons.md 创建空白记录；将 templates/CLAUDE.md 的 Memory System 段合并到全局 CLAUDE（若未随 instructions 部署），再合并 templates/lessons-hooks.json。保留用户指令与 hooks；Windows 先核实这些 command hooks 使用的 Bash 可用 |
| rules-writing-style | ../writing-style.md → rules/writing-style.md；完整八条写作规则与英文示例 |

写作规则按单文件部署。旧 Common rules 与语言规则的处理见[迁移说明](../../docs/migration.md#common-rules)。lessons hooks 默认通过 CLAUDE_CONFIG_DIR 定位；若安装到未设置该环境变量的自定义目录，先在临时 patch 中生成正确引用并验证，再合并。

全局模板中提到的工作流必须与所选能力一致：解释依赖、让用户选择对应工作流，或对拟部署模板做明确适配；不能暗中安装未选插件。

Claude 的跨项目纠错写入本 home 的 lessons.md，项目纠错写入当前 Claude 项目的 memory/MEMORY.md。模板和真实记录均与 Codex 独立；已有 lessons 不替换为新的空白模板。

Claude Code 对自动注入的内容有两项长度上限（已在 Claude Code 2.1.220 与 2.1.280 上核实）：SessionStart hook 的单次输出超过 10,000 字符时，模型只收到前 2,000 字符的预览和保存全文的文件路径；skill 列表超过 `skillListingBudgetFraction` 对应的字符预算（默认 0.01；1M 上下文窗口的模型，如 Fable 5.1、Opus 5.5，约为 30,000 字符）时，使用记录较少的 skill 只列名称、不列 description。模板 `lessons-hooks.json` 的两条命令在 lessons.md 小于 9,000 字节时输出全文，否则只输出文件路径、字节数和用 Read 工具读取的要求；9,000 字节低于 10,000 字符上限，修改阈值时两条命令一并更新。部署或更新 lessons、skills 与插件后，用 `wc -c` 核对 lessons.md 的字节数，并在新会话中检查 skill 列表是否出现只有名称的条目；超过上限时，向用户说明受影响的内容和可选处理方式（压缩 lessons、`skillOverrides`、`skillListingBudgetFraction` 或停用插件）。

<a id="plugins"></a>
## 原生插件

先查询 `claude plugin list --json` 与 marketplace 状态。仅为用户所选插件添加必要 marketplace：

```sh
claude plugin marketplace add <repository-or-url> --scope user
claude plugin install <plugin@marketplace> --scope user
claude plugin list --json
```

下面是本仓库支持的插件 selector。只执行所选行，不遍历全表安装。

| Catalog ID | 原生 selector | Marketplace 来源 |
| --- | --- | --- |
| pstack | pstack@cursor-plugins | cursor/plugins |
| matt-workflow | mattpocock-skills@mattpocock | mattpocock/skills |
| frontend-design | frontend-design@claude-plugins-official | anthropics/claude-plugins-official |
| frontend-slides | frontend-slides@frontend-slides | zarazhangrui/frontend-slides |
| ppt-master | ppt-master@ppt-master | hugohe3/ppt-master |

读取所用 manifest 核实完整成员和插件要求。

更新用本机帮助核实 `claude plugin update <selector>`，显式卸载用 `claude plugin uninstall <selector> --scope user`；只操作用户选择且归属明确的项。原来由用户安装的插件复用时不接管所有权。

<a id="pstack"></a>
## pstack

```sh
claude plugin marketplace add cursor/plugins --scope user
claude plugin install pstack@cursor-plugins --scope user
```

安装后在新会话中运行 `/pstack:setup-pstack`，选择各角色使用的模型；它把选择写入 `~/.claude/rules/pstack-models.md`。日常入口是 `/pstack:poteto-mode`。60 个 skill 中只有 setup-pstack 可由模型触发，其余需要手动输入。重要改动可以手动运行 `/pstack:interrogate` 做多角度审查。

第三方 marketplace 默认不自动更新，手动更新使用 `claude plugin update pstack@cursor-plugins`。[open-pstack](../codex/plugins.md#pstack) 也支持 Claude Code，两者共用 `pstack:` 前缀，只安装其中一个。

<a id="local-skills"></a>
## 本地 skills

共享目录 ../../skills 下有两个 skill，完整复制到目标 skills 同名目录：

- edit-config：处理配置查询与增删改，跟踪本仓库 main 分支；具体来源冲突与更新流程由该 skill 定义。安装全局指令不会自动安装它，模板提供同一工作流的读取入口。旧更新 skill 见[迁移说明](../../docs/migration.md#edit-config)。
- storage-analyzer：保留上游署名的本仓库定制版。

第三方 skill 从上游获取，配方见[共享源码说明](../sources.md)：[matt-core](../sources.md#matt)、[neat-freak](../sources.md#writing)、[asd-ste100](../sources.md#asd-ste100)、[good-paper-taste](../sources.md#good-paper-taste)、[ResearchStudio Idea](../sources.md#researchstudio)。asd-ste100 与 Claude Code 内置的 dataviz 结合可完成原 paper-reading 的论文讲解。

matt-core 与 matt-workflow 只选一个。matt-core 从源码安装五个 skill，matt-workflow 使用上表的原生插件安装整套合集；两者之间切换时，先安装并验证新选择，再移除旧的，避免同名 skill 重复。

<a id="mcp"></a>
## MCP

当前目录不提供 MCP 安装项。旧 context7、playwright 选择按[目录精简说明](../../docs/migration.md#catalogue-slimming)处理，旧 GitHub MCP 记录按[退役说明](../../docs/migration.md#github-mcp)处理。
