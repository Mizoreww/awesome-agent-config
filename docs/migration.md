# 历史合并与迁移说明

首次合并从 main `d65cbda0058be09e4771f4603ccf45b3a589583b`（3.2.0）建立开发分支，纳入 codex `fdd3e50aca09d1b80ac416f320f42bc0ecef5faa`（2.11.0）的能力。以下来源名称和 SHA 记录这次历史合并，不是安装依赖。

当前仓库是统一维护的依据。v4.0.0 将统一开发线提升到 main，旧 main 保存为 archive/legacy-claude，其他分支统一以 archive/legacy- 前缀暂存。实际源码、平台配方和 catalog 可按 [MAINTAIN.md](../MAINTAIN.md) 演进，无需再与历史分支同步。

<a id="repository-identity"></a>
## v4.0.0 仓库名称与主线迁移

正式来源为 `https://github.com/Mizoreww/awesome-agent-config.git` 的 `main`。旧名称 `Mizoreww/awesome-claude-code-config` 与新名称指向同一仓库；两者的 HTTPS、`git@github.com:` 和 `ssh://git@github.com/` URL（有无 `.git` 后缀）视为同一来源。只识别此明确的 owner/repository 改名，不把其他 fork 或重定向自动视为相同来源。

| 已有来源策略 | 处理方式 |
| --- | --- |
| 此仓库的 `branch: main` | 继续跟踪统一主线；先说明 v4 的安装流程与退役条目，沿用已选内容 |
| 此仓库的 `default-branch` | 查询远端默认分支，确认解析到 main 后继续，保留 default-branch 策略 |
| `branch: agent-config-for-agents`、`codex` 或其他分支 | 保留记录；用户明确要求迁移至 main 后才切换，开发分支不会自动跟随 main |
| 固定 tag / commit、本地目录、其他 fork | 保留原策略；使用既有明确迁移授权，否则先由用户选择 |
| 缺少来源字段 | 使用 edit-config 的明确来源补齐；不据此认领已有文件或扩大安装范围 |

查询始终只读。获授权的安装或更新完成后，记录规范 URL、实际 SHA 和已确定的更新策略，保留此前的 URL、revision、策略、选择、文件归属、hash 和备份。仓库改名本身不改变分支策略；新版来源不会自动卸载退役项或扩大整包成员。

从开发版迁移时可以直接对 agent 说：“将这个仓库管理的配置更新源迁移到 Mizoreww/awesome-agent-config 的 main，沿用我之前的选择与定制，再按当前 INSTALL.md 更新。”未安装新版 edit-config 时，从该 main 的 skills/edit-config/SKILL.md 读取同一流程，先说明变更范围再执行。旧版 `install.sh` / `install.ps1` 的菜单和参数已退役；v4 的兼容入口仅提示对话安装并以状态码 2 退出。

旧 main 的发布前 SHA 为 `d65cbda0058be09e4771f4603ccf45b3a589583b`。统一版本发布在 `main`，其他分支按以下名称保留提交历史；历史 tags/releases 保留，安装和维护不读取归档分支。

| 原分支 | 归档分支 |
| --- | --- |
| main（旧 Claude 版本） | archive/legacy-claude |
| codex | archive/legacy-codex |
| codex-dev | archive/legacy-codex-dev |
| dev | archive/legacy-dev |
| chore/yolo-trigger | archive/legacy-chore-yolo-trigger |
| fix/windows-statusline-emoji | archive/legacy-fix-windows-statusline-emoji |
| agent-config-for-agents（发布时的开发快照） | archive/legacy-agent-config-for-agents |

归档分支用于历史查阅，后续开发与发布使用 main。旧 branch 策略即使因平台重定向找到归档分支，也不据此改写用户记录或宣称已迁移至 main；按上表中的来源策略处理。

## 本地 skill 覆盖

首次合并时，main 的 7 个与 codex 的 8 个本地 skill 目录映射为 10 个目录；两端相同的五份共用副本。下表记录初始落点，之后的第三方源码调整与 handoff 合并见下方“当前源码归属”和“条目退役与改名”。

| 来源 | 初始位置 | 首次合并时的处理 |
| --- | --- | --- |
| 两端 humanizer、humanizer-zh、neat-freak、paper-reading、storage-analyzer | skills/同名目录 | 两端原始文件完全相同，保留共同副本 |
| main adversarial-review | platforms/claude/skills/adversarial-review | 保留 main 专属全文与 references |
| codex adversarial-review | platforms/codex/skills/adversarial-review | 保留历史全文与 references，不列为可安装项 |
| codex handoff | platforms/codex/skills/handoff | 首次保留定制版本；现按用户选择改为 Matt 上游成员 |
| main update-config | platforms/claude/skills/update-config | 保留调用名，入口改为对话维护 |
| codex update | platforms/codex/skills/update | 保留 update_config 调用名，入口改为对话维护 |

[source-provenance.json](source-provenance.json) 记录首次合并时 125 项原始文件映射及 Git blob ID，覆盖 skill、配置、规则、字体、hooks 和两端历史 changelog。当时未标 adaptation 的文件经过逐字节核对；记录中的路径与适配说明描述首次合并状态。它是历史快照，不要求后续版本仍与旧 blob 相等，也不参与安装校验。

root lessons.md 保留本仓库纠错历史，安装使用各自 platforms/claude/templates/lessons.md 和 platforms/codex/templates/lessons.md 的空白模板。历史映射中的 shared global-lessons 路径已由这两个模板替代；真实全局日志不会随模板变化被替换。

## 当前源码归属

| 内容 | 当前维护方式 |
| --- | --- |
| edit-config | 自有源码保存在本仓库，两端共用 |
| paper-reading | 2026-10-09 退役，源码、测试与示例文档移出仓库；见[退役说明](#paper-reading) |
| storage-analyzer | 保留定制源码及上游署名 |
| adversarial-review | 2026-12-24 退役，两端源码与示例文档移出仓库；见[目录精简](#catalogue-slimming) |
| neat-freak | 移除原样副本，稳定 ID 与能力保留；从 [第三方上游](../platforms/sources.md#writing) 安装 |
| humanizer、humanizer-zh | 原样副本先移出仓库，条目于 2026-12-24 退役 |
| handoff | 移除独立副本与选择，统一使用 Matt 上游版本 |

已有第三方本地副本不会因仓库移除 vendored 目录而自动卸载。按当前上游配方更新或切换原生插件前，核对原版本、归属和本地修改。原样保存 neat-freak 的快照测试随 vendored 目录退役，源码下载与完整资源验证在隔离目录进行。

## 外部获取的能力

本地目录不是安装能力的全集，[catalog.md](../catalog.md) 和 [sources.md](../platforms/sources.md) 记录从上游获取的条目。首次合并时覆盖两端历史菜单中的全部插件与源码入口，其中多数条目已于 2026-12-24 退役，见[目录精简](#catalogue-slimming)。

旧脚本的 `LEGACY_CLEANUP_SKILLS`、`MATTPOCOCK_LEGACY_SKILLS` 和已禁用/移除的插件名单属于历史清理规则，不是当时活跃安装项。它们不重新加入可选清单；迁移也不会自动删除用户仍保留的历史内容。

原生包内容会随上游演变。Agent 在展示整包和执行安装时核实 manifest，保留用户所选范围；新增成员需要明确说明。精选源码路径与固定 revision 是可检查的安装依据。

## 配置变化

根目录 AGENTS.md/CLAUDE.md 仅指导本仓库工作；原全局模板移入 platforms。记忆 hooks 单独合并，防止装一项时顺带启用其他能力；settings、权限与状态栏已于 2026-12-24 退役。Codex 自定义子 agent 预设现已退役，处理方式见下方。

Claude 全局模板按可用 Python 环境和已选审查工作流执行；原指令中的强制 Conda 和固定 review 依赖改为条件规则。Claude 写作规则仍可选择，路径支持实际配置目录。

Codex 关闭 `desktop.external-agent-import-sync-enabled`。旧 `model_instructions_file = "lessons.md"` 会替换模型内置指令，改为 AGENTS 显式读取 global/project lessons；部署新指令后才移除这个确切旧值。其他自定义 model_instructions_file 保留。

外部集成优先原生插件/MCP；旧 npx skill 拉取改为完整源码的明确路径。ResearchStudio/PPT Master 只准备源码和必要适配，业务依赖留到首次调用。

## 已有用户如何迁移

让当前 agent 读取 [INSTALL.md](../INSTALL.md)，核实原生安装状态与文件后展示完整目录。选择表示新增/更新，未提到的内容继续保留；新推荐不扩大已选范围。

现有同内容文件可以复用；不同内容的 AGENTS/CLAUDE、skills、hooks 或配置先备份并准备具体合并。旧版 marker、npx lock 和导入 cache 仅作为识别线索，不自动证明新工具拥有删除权。数据库和真实 lessons 不搬移、不清空。

旧 install.sh/install.ps1 现在只显示对话安装入口，返回退出码 2 表示需要迁移；原 `--all`、`--force` 等参数不会安装、覆盖或卸载。使用同一份当前仓库的 INSTALL.md 继续，无需安装一个安装 skill 或返回旧分支。

文件归属、hash 和备份由 `agent-config/files.json` 保存；agent 的选择/原生操作记录由 `agent-config/selection.json` 保存。失败或中断后先恢复/核实真实状态，避免把计划当成成功。卸载只处理明确选择且归属可靠的内容。

安装记录增加仓库 URL、revision 与更新策略，具体见 [INSTALL.md](../INSTALL.md#repository-source)。旧记录缺少来源时，从可靠的原记录或用户给出的仓库页面 / checkout 补齐。不会因为当前 agent 是 Claude 或 Codex 就选择同名分支；指定 ref 也不会被默认分支取代。

## 条目退役与改名

活动目录现为 16 个 ID。更新遇到目录中消失的已选 ID 时，保留其现状与记录并提示处理方式，用户明确要求后才迁移或卸载。以后每次改名、替换或退役在此追加映射。

<a id="catalogue-slimming"></a>
### 2026-12-24 目录精简

作者根据实际使用情况退役 26 个 ID。`替代方式`一列只说明现有能力，更新时不自动安装。

| 退役 ID | 替代方式 |
| --- | --- |
| claude-pr-review、matt-code-review、adversarial-review | agent 自带的审查功能；Claude 可手动运行 `/pstack:interrogate` |
| codex-in-claude | 直接使用 Codex |
| karpathy、superpowers、code-simplifier | pstack 与 matt-workflow |
| context7、openai-docs | agent 自带的网页检索与文档读取 |
| playwright | client 自带的浏览器工具；需要 Playwright MCP 时按其上游说明自行注册 |
| documents、examples | client 内置的文档能力；examples 无对应替代 |
| humanizer、humanizer-zh | rules-writing-style |
| lieflat-charts | Claude Code 内置的 dataviz |
| settings、permissions、statusline | 无；由用户在 client 中自行设置，Codex 使用原生状态栏 |
| rules-python、rules-typescript、rules-golang | 无；内容是模型已掌握的通用约定，项目约定写入该项目的 CLAUDE.md |
| claude-health、ai-research、deepxiv-cli、deepxiv-trending-digest、deepxiv-baseline-table | 无 |

同一次调整还包括：

- Matt 合集保留。新增 `matt-core`，包含推荐的 grill-me、grill-with-docs、handoff 及其依赖 grilling、domain-modeling；`matt-workflow` 仍为整套合集，取消推荐，Codex 渠道改为上游原生插件。已有的 `matt-workflow` 安装（包括 Codex 的 v1.1.0 二十项源码）保留原范围和版本，不自动改为 matt-core 或插件。从 v1.1.0 升级时注意：domain-modeling 与 grill-with-docs 的术语表文件名由 `CONTEXT.md` 改为 `GLOSSARY.md`，新版只读取后者，已有文件需要按项目改名。
- `frontend-design` 取消推荐，仍可选择。
- 新增 `pstack` 和 `good-paper-taste`。
- 已安装的模型、权限和状态栏设置保留原值，由用户自行管理。用户明确要求移除旧 Claude 状态栏时，删除 `settings.json` 中指向 `hooks/statusline.sh` 的 `statusLine` 键，再移除未修改的脚本；字体可能被其他程序使用，默认保留。
- 删除 `scripts/check_mcp.py`、`scripts/stage_lieflat.py` 与 `platforms/codex/templates/mcp/`。

已有选择标记为退役，保留实际安装状态、来源与文件记录，普通更新不重装或升级。用户明确要求卸载时，插件和 MCP 使用原生命令移除，自管 skill 核对归属与本地修改后移除；登录凭据、API key 与共享连接保留。全局指令中引用已卸载审查 skill 的段落需要同步修改，修改前取得用户同意。

<a id="paper-reading"></a>
### paper-reading 退役

2026-10-09 按作者要求从仓库移除 `paper-reading` 的源码、测试与示例文档（`docs/Attention_Is_All_You_Need*.md` 及其图片）。原有的论文讲解改用 `/asd-ste100` 结合 Claude Code 内置的 `/dataviz` 完成：agent 读论文全文，按 asd-ste100 的结构规则写讲解，按 dataviz 的流程绘制论文报告的数字。第三方的 `asd-ste100` 接替 paper-reading 在 Academic Research 中的位置与两端推荐，从[上游](../platforms/sources.md#asd-ste100)安装。Codex 没有 dataviz。

已有 `paper-reading` 选择标记为退役，保留实际安装状态、来源与文件记录。普通更新不重装或升级它，也不自动安装 asd-ste100。用户明确要求卸载时，核实归属与本地修改，用文件工具移除未修改的自管副本，其他副本保留并说明状态。

<a id="github-mcp"></a>
### GitHub MCP 退役

2026-09-17 按作者要求从 Claude / Codex 安装范围移除 GitHub MCP。退役稳定 ID `github`，清理剩余目录项、推荐和安装配方，同时移除该条目的 GitHub 插件替代渠道；新安装与普通更新均不再安装此项。

已有 `github` 选择保留实际状态、来源与归属记录，标记退役。仓库目录的移除不自动卸载用户机器上的服务、插件或共享连接。用户明确要求卸载已安装 MCP 时，核对目标 agent、scope、实际服务名、URL/启动命令与归属，使用该 agent 的原生 MCP 移除能力，仅处理所选注册；现有不同来源或经过修改的配置保留并说明处理状态。

若旧选择实际由插件或共享 connector 提供，先说明其来源，只有明确选择卸载该插件时才处理。保留 GitHub 凭据、PAT 环境变量、`gh` 登录状态和账号级共享连接；Git/gh 工作流、代码审查 skills 及 GitHub 上游源码地址继续使用。

<a id="codex-agent-presets"></a>
### Codex 自定义子 agent 预设退役

2026-09-17 按作者要求移除 `agent-explorer`、`agent-reviewer`、`agent-docs-researcher` 的安装项、推荐、三份角色模板及三份注册 patch。这些是本仓库维护的自定义预设。Codex 原生子 agent 能力继续可用；新安装不设置这些角色的固定模型，也不再通过它们写入 `agents.max_threads = 4` 或 `agents.max_depth = 1`。

已有选择标记为退役，保留实际安装状态、来源和文件记录；普通更新不重装或升级这些预设，也不自动安装替代 skill。历史 provenance 中的旧路径只描述首次合并。

用户明确要求卸载已安装预设时，先核实归属、本地修改和备份：从 config.toml 局部移除属于这些预设的 `agents.explorer`、`agents.reviewer`、`agents.docs_researcher` 注册，确认没有其他注册引用后，再受控移除未修改的自管 `agents/explorer.toml`、`agents/reviewer.toml`、`agents/docs-researcher.toml`。外部或已修改的对象保留并说明处理状态。共享的 `max_threads` / `max_depth` 仅在记录能证明由这些预设写入、当前值未修改且没有其他依赖时恢复原值；没有可核实原值则保留。不能删除整个 `[agents]`、整个 agents 目录或关闭原生多 agent 功能。

<a id="removed-integrations"></a>
### Lark、Claude-Mem 与 PUA 退役

2026-09-13 按作者要求移除 `lark`（Lark / Feishu MCP）、`claude-mem`、`pua`（pua / pua-en / pua-ja）的活动条目、安装配方及相关模板。新安装不再提供这些内容。旧记录中的 ID 标记为退役，查询仍可报告实际状态；普通更新不重新安装或升级这些项目。

仓库移除不自动卸载用户已有内容。用户明确要求卸载时，逐项核实来源、创建归属和本地修改，使用原生插件/MCP 卸载或受控文件移除；保留未授权删除的数据库、凭据、个人记忆和定制内容。

<a id="common-rules"></a>
### rules-common → rules-writing-style

原 Common rules 的 agents、coding-style、git-workflow、hooks、patterns、performance、security、testing 八个文件全部退役。新 `rules-writing-style` 在 Claude 只安装 `rules/writing-style.md`，在 Codex 合并为全局 AGENTS.md 的一节，包含完整英文写作要求及示例；Python / TypeScript / Go 规则已于 2026-12-24 退役，见[目录精简](#catalogue-slimming)。

旧 `rules-common` 选择不自动视作已安装新规则。用户选择替换后，先部署并验证新文件，再按明确移除请求处理上述旧文件。文件工具若记录的是整个 `rules/common` 目录，先检查所有权、hash 与实际成员；已有定制或额外文件时保留并准备逐文件处理，不能直接删除整个用户目录。不要从其他渠道重新安装旧 Common rules。

<a id="edit-config"></a>
### update-config / update_config → edit-config

旧 catalog ID `update-config`、Claude `skills/update-config` 与 Codex `skills/update`（调用名 update_config）统一为共享 `skills/edit-config` 和 catalog ID `edit-config`。两端的全局模板均把配置查询、增删改、修复与更新路由到它；查询只读。模板提供缺少 skill 时读取同一分支工作流的入口，不暗中补装。

新 skill 明确跟踪 `https://github.com/Mizoreww/awesome-agent-config.git` 的 `main` 分支。来源匹配、仓库改名与旧开发分支的处理遵循[主线迁移](#repository-identity)；缺失来源时使用此明确来源，但不认领既有安装。

用户请求迁移旧更新入口后，先验证共享 skill，保留原选择、来源历史、文件归属和定制，再更新选择 ID 及全局指令中的旧调用名。旧目录仅在归属明确、未修改且移除已获授权时清理；其他副本标记待处理，不作为新入口继续推荐。新的仓库来源不重置其他已安装项的版本或状态。

<a id="handoff"></a>
### handoff → matt-workflow 成员

handoff 已取消独立设置，两平台均由 matt-core（五个 skill）或 matt-workflow（整套合集）提供。旧选择的成员记录若尚无 handoff，先说明新增范围，再按用户选择更新。

检测到旧独立 handoff 时，说明迁移将改为 Matt 上游版本，并展示所选条目的成员；不能仅因旧 ID 存在就自动安装其他成员。用户选择迁移后，在隔离目录验证上游 handoff，核对旧 skills/handoff 的归属与修改；未修改的自管副本可受控替换并把归属改为所选条目，外部或已修改副本先保留并准备具体合并。Claude 插件渠道切换时也先验证新包，再按明确移除选择处理旧副本。

验证成功后，将旧 ID 标记已迁移并保留对应记录，活动选择指向所选条目。未选择迁移时记录“旧独立安装保留”，不报告更新成功。新入口为 matt-core 或 matt-workflow，不再提供独立 handoff 配方。

<a id="ai-research"></a>
### 六个 AI Research ID 与 ai-research

旧 `tokenization`、`fine-tuning`、`post-training`、`inference-serving`、`distributed-training`、`optimization` 曾合并为 `ai-research` 整包（31 项），整包于 2026-12-24 退役，处理方式见[目录精简](#catalogue-slimming)。旧的单组、24 项或 31 项安装均保留原范围与归属记录。明确请求卸载时逐组件检查创建归属，不因为合并过 ID 获得外部内容的删除权。

## 支持边界

macOS、Linux、Windows 与 WSL 共用相同的 agent 流程，分别检测本地 CLI、shell、配置目录和运行前提。Windows 与 WSL 不混用 home；Codex App、CLI、IDE 的内置能力也应分别核对。

2026-09-12 编写本节时的开发环境为 macOS。Windows/WSL 的实际原生命令与 hooks 执行仍需对应环境验收；凭据类 MCP 需要用户授权及原生初始化。纯源码安装成功不代表可选业务依赖已经就绪。相关既有 skill 测试保留；只服务已退役终端安装器的断言随旧代码移除，新的开发验收脚本留在仓库之外。
