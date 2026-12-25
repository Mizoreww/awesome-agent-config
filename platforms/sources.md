# 外部 skill 源码

只读取所选条目。原生插件能保持相同成员、版本与必要适配时优先使用它；本页提供精选源码及兼容性不足时的明确路径。源码安装只复制完整 skill，不执行上游安装器，也不在准备 ResearchStudio/PPT Master 时安装业务依赖。

## 获取与部署

下表是当前仓库采用的源码 revision，安装无需查询本仓库的历史分支。按 revision 获取并记录来源；维护者要求升级时，按 [MAINTAIN.md](../MAINTAIN.md) 核实新 revision、成员与适配并修改本表；已安装内容按 INSTALL 的选择与来源规则更新。

| 来源 | Repository | Revision |
| --- | --- | --- |
| Matt（v1.3.2） | https://github.com/mattpocock/skills | d1478fcb140db0b93c0c8df17bcfd311844749d0 |
| Anthropic | https://github.com/anthropics/skills | 34040c9c568585f6929bedeaad110ad08f079624 |
| ResearchStudio | https://github.com/microsoft/ResearchStudio | 0597891df1a153b8e4cbdc8c1c685f43a0a6abcf |
| PPT Master | https://github.com/hugohe3/ppt-master | aee33e5a0f6e6b5582831ef3825a739f334325cb |
| frontend-slides | https://github.com/zarazhangrui/frontend-slides | 9906a34d640d2111f724544cbc50f7f130569ae1 |
| neat-freak | https://github.com/KKKKhazix/khazix-skills | 2b4a645cfdc894156ae347d897723562f719ce95 |
| asd-ste100 | https://github.com/danyuchn/asd-ste100-skill | 32511c6992ecb5f1971e46a2943f2e6adceedafe |
| good-paper-taste | https://github.com/ShinyBoker/GoodPaperTaste | 5561a47d3630f3ed26e01fd00056b92b1c4baa2e |

在新的临时目录获取源码。例如下面是 Bash 参数形式；PowerShell 使用同样参数及其变量语法。`source_url`、`revision`、`checkout` 由当前所选项确定；不要修改用户现有 checkout。

```sh
git clone --depth=1 --filter=blob:none --no-checkout "$source_url" "$checkout"
git -C "$checkout" fetch --depth=1 origin "$revision"
git -C "$checkout" sparse-checkout init --cone
git -C "$checkout" sparse-checkout set <所选源码目录...>
git -C "$checkout" checkout --detach "$revision"
git -C "$checkout" rev-parse HEAD
```

核实 revision、目录内 SKILL.md、脚本/资源及许可，拒绝符号链接。Git 不支持 sparse/partial clone 时可使用同一 revision 的完整临时 checkout；实际复制范围仍按下文，不能扩大。完整目录经 [文件工具](../scripts/README.md) 预览后复制到 `<agent-home>/skills/<目标名>`；共享上游 LICENSE/NOTICE 不在 skill 目录内时一并保留在副本中，已有同名许可不得覆盖。

```sh
python3 scripts/managed_files.py --root "$target_dir" --dry-run install "$checkout/<skill-path>" "skills/<name>" --item "<catalog-id>" --origin "$source_url@$revision"
python3 scripts/managed_files.py --root "$target_dir" install "$checkout/<skill-path>" "skills/<name>" --item "<catalog-id>" --origin "$source_url@$revision"
```

安装验证包括资源树与来源的一致性，不能只检查 SKILL.md 的存在。准备阶段失败时不发布半个 skill；每个成员单独记录结果，失败后可以从已有结果继续。

<a id="matt"></a>
## matt-core（两端共用，五个 skill）

`matt-core` 安装以下五个完整目录，目标名为目录名，上游 LICENSE 一并保留在副本中：

- `skills/productivity/` 下：grill-me、grilling、handoff。
- `skills/engineering/` 下：grill-with-docs、domain-modeling（含 ADR-FORMAT.md 与 GLOSSARY-FORMAT.md）。

使用与触发方式：

- grill-me 的正文只调用 grilling；grill-with-docs 的正文只调用 grilling 和 domain-modeling。依赖需要同时安装。
- grill-me、grill-with-docs、handoff 在两端都只能手动触发，grilling 与 domain-modeling 也可由模型触发：Claude 读取 SKILL.md 的 `disable-model-invocation`，Codex 读取 agents/openai.yaml 的 `allow_implicit_invocation`。
- handoff 的旧独立安装见[迁移说明](../docs/migration.md#handoff)。

整套合集对应 `matt-workflow`，使用 [Claude](claude/README.md#plugins) / [Codex](codex/plugins.md) 的原生插件安装。同一个 agent 在两者中只选一个，否则这五个 skill 会重复。

<a id="writing"></a>
## neat-freak

第三方原版，本仓库仅维护上游入口与部署配方。上游入口为 [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills)，支持让 agent 获取单个 skill。上游插件 `khazix-skills` 包含七个 skill，超出本条目范围。

部署范围：neat-freak/ 的完整运行内容（SKILL.md、references/、scripts/）及根 LICENSE → skills/neat-freak；evals 是上游评估数据，不需部署。按本页获取步骤下载表中 revision，在临时 stage 准备上述范围（保留执行位及许可），再通过文件工具部署，逐一验证资源的来源及目标路径。

<a id="asd-ste100"></a>
## asd-ste100

第三方原版（MIT），本仓库仅维护上游入口与部署配方，没有原版副本。两端都可安装。论文讲解在 Claude Code 中结合内置的 dataviz（无需安装）；Codex 没有 dataviz。

上游提供两种安装方式：Skills CLI `npx skills add danyuchn/asd-ste100-skill`，以及 `git clone https://github.com/danyuchn/asd-ste100-skill ~/.claude/skills/asd-ste100`。使用 Skills CLI 前核实本机帮助、agent 参数、目标目录与 revision；它可能默认写入共享目录，不能因此把 Codex 的权威副本改到 `.agents/skills`，也不能扩大到所有 agents。上游说明它会发送匿名安装统计，设置 `DISABLE_TELEMETRY=1` 可关闭。git clone 得到的是跟随上游的工作副本，不固定 revision。

需要固定 revision、自定义 home 或 Codex 目标路径时，按本页获取步骤下载表中 revision，sparse 范围为 `references examples scripts`（cone 模式同时保留根文件）。在临时 stage 准备根目录 SKILL.md、LICENSE 以及 references/、examples/、scripts/ 的完整内容，保留执行位，不复制 README.md 和 `.git`，再部署：

```sh
python3 scripts/managed_files.py --root "$target_dir" --dry-run install "$stage" skills/asd-ste100 --item asd-ste100 --origin "$source_url@$revision"
python3 scripts/managed_files.py --root "$target_dir" install "$stage" skills/asd-ste100 --item asd-ste100 --origin "$source_url@$revision"
```

`scripts/ste-lint.py` 只依赖 Python 标准库。已退役的 paper-reading 不随此项安装或移除，处理方式见[迁移说明](../docs/migration.md#paper-reading)。

<a id="good-paper-taste"></a>
## good-paper-taste

上游 [ShinyBoker/GoodPaperTaste](https://github.com/ShinyBoker/GoodPaperTaste) 提供一段 Core Prompt（`CORE.md`），没有 SKILL.md，也没有声明许可证。本仓库只保存链接与配方，不保存原文；生成的副本供用户本机使用，不再分发。

1. 按表中 revision 获取 `CORE.md`：

   ```sh
   curl -fsSL "https://raw.githubusercontent.com/ShinyBoker/GoodPaperTaste/$revision/CORE.md" -o "$download/CORE.md"
   ```

2. 在新的临时 stage 写入 `SKILL.md`，依次包含下面的 frontmatter、一句使用说明（把 Core Prompt 作为本次科研讨论的准则，直接处理用户的问题；与用户的全局写作规则冲突时以用户规则为准）、`CORE.md` 代码块中的全文，以及上游 URL 与 revision：

   ```yaml
   ---
   name: good-paper-taste
   description: 以独立科研合作者的身份讨论计算机科学论文：判断选题和 idea 是否值得做、精简方法、解读实验结果、设计最少且必要的实验、提炼论文主线、撰写或修改论文段落。当用户提到 good-paper-taste、GoodPaperTaste、research taste、科研品味，或要求从研究价值角度评价 idea、实验结果或论文故事时使用。不用于文献检索、查重式新颖性检查、纯代码调试。
   ---
   ```

3. 用文件工具部署到 `skills/good-paper-taste`，`--item good-paper-taste`。两端使用同一份内容。

已有同名副本时先比较 Core Prompt 与 revision，一致则直接复用。

<a id="anthropic"></a>
## frontend-design（Anthropic）

`skills/frontend-design` → `skills/frontend-design`。两端优先使用原生插件；client 不支持插件时采用此源码路径。

<a id="researchstudio"></a>
## ResearchStudio Idea / Reel

Idea 两平台均支持；Reel 保留 Codex 原有选项。二者独立选择。

| 选项 | 上游父目录 | 只安装这些完整成员 |
| --- | --- | --- |
| researchstudio-idea | ResearchStudio-Idea/skills | idea_spark、paper_search、scoop_check |
| researchstudio-reel | ResearchStudio-Reel/skills | paper2assets、paper2poster、paper2video、paper2blog、paper2reel |

Idea 先把三个目录复制到**全新的临时 stage**，再运行：

```sh
python3 scripts/adapt_researchstudio.py --stage "$stage" --agent codex --root "$target_dir"
```

Claude 改用 `--agent claude`。适配修正全局安装的脚本路径和项目输出路径；Codex 还替换 Claude 专用工具指令。脚本只改 stage，所有锚点匹配成功后才发布；锚点不符应检查新上游，不能用宽泛替换绕过。Windows 的 shell 脚本需可用 Bash；路径应为该 Bash 能访问的形式，必要时通过 Git Bash 的 `cygpath` 核实。

用文件工具逐一发布 stage 内目录。检查 paper_search 的绝对脚本路径、scoop_check 的 fetch 入口，并确认源文件之外仅有预期适配。Reel 的 `paper2poster` 内含 html2pptx 等嵌套资源，必须完整保留。Reel 同样先将五个目录复制到新的 stage，然后运行下面的适配，再逐一发布：

```sh
python3 scripts/adapt_researchstudio.py --stage "$stage" --agent codex --bundle reel --root "$target_dir"
```

Reel 适配覆盖各 SKILL.md、引用的 Markdown runbook 和运行诊断中的旧 Claude/仓库相对脚本路径，替换成已验证的 Codex 绝对路径；保留资源与业务逻辑。上游路径或锚点变化时停止发布并检查。

本条验收是完整源码与适配，不运行上游 install.sh/npx setup，不创建 Python 环境、不装包或浏览器。缺少 API key、Chromium、LaTeX 等业务前提留到首次调用，由 skill 自带说明引导；交接简短注明“源码已安装，运行准备在首次使用完成”。

<a id="slides"></a>
## 演示文稿

| 选项 | 源码目录 → 目标 |
| --- | --- |
| ppt-master | skills/ppt-master → skills/ppt-master |
| frontend-slides | plugins/frontend-slides/skills/frontend-slides → skills/frontend-slides |

Claude 优先使用对应原生插件。Codex 的 frontend-slides 已验证原生兼容包实际加载完整 skill，按[插件说明](codex/plugins.md)优先采用；不支持插件的 client 使用上述源码。PPT Master 当前插件的根目录入口被 Codex 忽略，且嵌套 Git 来源没有固定 revision，保持上述固定源码路径。它的 Python/浏览器环境留到首次调用，验收不执行安装业务依赖的命令。
