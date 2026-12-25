# Codex 插件选择与安装

为所选条目确定渠道时读取本页。2026-09-12 依据 [OpenAI 插件说明](https://developers.openai.com/codex/plugins)、[官方更新记录](https://learn.chatgpt.com/docs/changelog)及 Codex CLI 0.153.4 核实；pstack 一节于 2026-12-24 依据 open-pstack 的上游说明整理。App / CLI 支持插件；IDE extension 当前不支持。

**上游 Codex 包**由原作者提供 Codex manifest；**兼容插件**由 Codex 读取上游 Claude 格式；**非官方移植**由原作者以外的维护者提供。原生命令安装成功不代表实际 skill、MCP 或 hooks 已加载。

## 1. 查询当前能力

```sh
codex plugin --help
codex plugin list --json
codex plugin list --available --json
codex plugin marketplace list --json
```

按实际目标 home 执行。先复用满足范围的已安装或内置能力；待授权与已可用分开记录。安装后从新会话的 skill 列表或工具状态验证实际加载、完整资源和调用名，不能仅检查 enabled。原生 skill 可能使用 `插件名:skill名`，记录实际名称。

## 2. 使用插件的条目

| Catalog ID | 原生 selector | Marketplace 来源 | 范围与验收 |
| --- | --- | --- | --- |
| pstack | pstack@open-pstack | ericlitman/open-pstack | 非官方移植；见[下方说明](#pstack) |
| matt-workflow | mattpocock-skills@mattpocock | mattpocock/skills | 上游兼容包，上游 README 提供 Codex 安装命令；整套合集 27 个 skill，按 [catalog](../../catalog.md#members) 核对成员；与 matt-core 只选一个 |
| frontend-slides | frontend-slides@frontend-slides | zarazhangrui/frontend-slides | 上游兼容包；实际加载一项，包含完整模板、脚本与引用 |
| frontend-design | frontend-design@claude-plugins-official | anthropics/claude-plugins-official | Anthropic 兼容包；实际加载 frontend-design，已有提供方则复用 |

只添加所选 marketplace。存在 [sources.md](../sources.md) 的 revision 约束时使用它；已存在的 marketplace 先核对来源、ref 与其他选择，不能为新条目悄悄改变既有版本策略。

```sh
codex plugin marketplace add <repository> --ref <recorded-revision> --json
codex plugin list --available --json
codex plugin add <exact-selector-from-the-list> --json
codex plugin list --json
```

没有固定 revision 的 marketplace 省略 `--ref`，安装前核对当前 manifest 并记录实际 revision。有固定约束时验证 marketplace 和最终插件源码都匹配；入口中的嵌套 Git 来源可能另取版本。

<a id="pstack"></a>
## 3. pstack（open-pstack）

poteto 的原版 pstack 不支持 Codex。[ericlitman/open-pstack](https://github.com/ericlitman/open-pstack)（MIT）是社区维护的非官方移植：

```sh
codex plugin marketplace add ericlitman/open-pstack --ref main
codex plugin add pstack@open-pstack
```

安装后开启新任务，让 Codex 执行 `pstack:setup-pstack` 选择模型，再用 `pstack:poteto-mode` 开始工作。上游要求在 `~/.codex/config.toml` 中启用原生子 agent，并用 Bun 运行调用其他模型的本地工具，具体前提以上游 README 为准。

选择前说明两点：66 个 skill 全部进入模型可见的列表，占用 skill 列表的字符预算；默认的多模型审查会通过 Claude Code、Antigravity 等 CLI 调用其他厂商的模型，需要对应登录状态。

## 4. 继续使用源码的条目

| 条目 | 当前原因与渠道 |
| --- | --- |
| PPT Master | 根目录 skill 入口被 CLI 0.153.4 忽略；marketplace 的嵌套 git-subdir 未固定 revision，实装资源与记录版本不同。保持[固定源码](../sources.md#slides)，业务依赖留到首次调用 |
| matt-core | 上游 Codex 插件会安装整套合集，本条目只包含五个；使用[精选源码](../sources.md#matt) |
| good-paper-taste | 上游只提供 prompt 文本，没有插件或 SKILL.md；使用[上游配方](../sources.md#good-paper-taste) |
| neat-freak / asd-ste100 / ResearchStudio | 使用[上游安装配方](../sources.md)；neat-freak 的上游插件包含七个 skill，超出所选范围；ResearchStudio 仅准备源码和适配 |

自有与定制 skills 继续由本仓库提供完整源码。上述结论是当前兼容性约束；维护者要求升级时重新核对对应上游。网络失败不静默切换渠道，不制造本仓库 wrapper 冒充上游插件。
