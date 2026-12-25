<!-- Keep the user-facing tables aligned with catalog.md and README.zh-CN.md. -->

**English** | [中文](README.zh-CN.md) | [Changelog](CHANGELOG.md)

# Awesome Agent Config

One repository for [Claude Code](https://claude.com/claude-code) and [Codex](https://developers.openai.com/codex/): global instructions, a writing rule, plugins, shared skills and correction memory. Your existing agent detects the platform, explains the options and installs your choices. The same conversation works on macOS, Linux, Windows and WSL, with commands checked against the local client.

## Quick Start

The active release line is [Mizoreww/awesome-agent-config](https://github.com/Mizoreww/awesome-agent-config) on `main`. Upgrading from the previous repository name or development branch? Follow the [v4 migration notes](docs/migration.md#repository-identity).

Open this checkout in Claude or Codex, or share **the URL of the repository page you are reading** along with the request below. Keep its branch/ref when sharing a branch page.

> Read INSTALL.md from the checkout or repository page I shared, using the same branch/revision as its README. Configure the agent I am talking to. Detect my OS, client and existing configuration. Directly in this conversation, list every option supported by this agent by category with continuous numbers, a useful description, author recommendations and installed status. Prefer native multi-select questions when available; otherwise let me choose multiple numbers or names in chat. Keep the choices in the conversation; do not generate a separate Markdown document or report. Install and verify my choices, preserving my customizations.

The agent shows only your target agent's supported options directly in the conversation, with useful descriptions and recommendations. If the client offers a real multi-select question tool, choose options by category there; otherwise reply with multiple numbers, names or a description of what you want. The agent respects the tool's actual limits and reuses choices you already made. A plugin bundle gets one number and lists its members; capabilities included in that bundle are not installed twice. The catalogue has 16 IDs. The author recommends 9 of them, the same set for Claude and Codex, with the [recorded basis](catalog.md#recommendations). Recommendations do not select items for you.

For later changes, say “add asd-ste100”, “update my previous selections” or “remove storage-analyzer”. Existing choices are reused; omitting an installed item never uninstalls it. Both agents use `edit-config` for configuration queries, additions, edits, removals, repairs and updates. It tracks this repository’s `main` branch. Queries are read-only; if the skill is absent, the global instructions link to the same workflow.

Native plugin commands are preferred; the agent chooses source installation when the documented scope or client requires it. You do not need to choose between npx, plugins and skill copies yourself. Codex setup disables external-agent auto-import so installations follow your selections. Windows and WSL are detected and configured separately; App/CLI installations sharing a home are reused.

For Codex, the agent reuses existing equivalent capabilities, then checks upstream Codex packages and verified compatible plugins. The [plugin guide](platforms/codex/plugins.md) records exact routes and limitations.

[Installation workflow](INSTALL.md) · [Claude operations](platforms/claude/README.md) · [Codex operations](platforms/codex/README.md) · [Full catalogue and bundle members](catalog.md)

## Catalogue

The tables cover both Claude and Codex. Third-party originals are installed from their upstream sources; this repository stores author-owned and intentionally customized skills with attribution. Handoff comes only from Matt's upstream collection. `—` means this repository does not offer that item for the agent. The agent hides those entries when presenting your choices. **★** marks an author recommendation; both agents share one set. Exact routes, stable IDs and recommendation markers live in [catalog.md](catalog.md).

### Core

| Item | Source | What It Does | Claude | Codex |
| --- | --- | --- | --- | --- |
| **CLAUDE.md / AGENTS.md** | [Repository](platforms/claude/README.md#configuration) | Separate global instructions for each agent | Template ★ | Template ★ |
| **Writing style rule** | [Repository](platforms/claude/README.md#configuration) | Complete English writing requirements and examples | Rule ★ | AGENTS.md section ★ |
| **Lessons** | [Repository](platforms/codex/README.md#configuration) | Independent blank global logs and memory routing; preserve real corrections | Template ★ | Template ★ |

### Workflow

| Item | Source | What It Does | Claude | Codex |
| --- | --- | --- | --- | --- |
| **pstack** | [poteto (Lauren Tan)](https://github.com/cursor/plugins/tree/main/pstack) | Engineering workflow pack and the main development workflow; start with poteto-mode. 59 of its 60 Claude skills run only when you type them. Codex uses the unofficial [open-pstack](https://github.com/ericlitman/open-pstack) port | Native plugin ★ | Unofficial plugin ★ |
| **matt-core** | [Matt Pocock](https://github.com/mattpocock/skills) | The recommended skills of the collection: grill-me (question the plan before work starts), grill-with-docs (the same, and record a glossary and decisions) and handoff (pass the work to a new session). Includes their dependencies, grilling and domain-modeling | Selected source ★ | Selected source ★ |
| **matt-workflow** | [Matt Pocock](https://github.com/mattpocock/skills) | The whole collection: 27 skills for planning, specs, TDD, debugging and review. pstack covers most of the development skills. It already contains matt-core, so choose one of the two | Native plugin | Native plugin |
| **neat-freak** | [khazix-skills](https://github.com/KKKKhazix/khazix-skills/tree/2b4a645cfdc894156ae347d897723562f719ce95/neat-freak) | Reconcile project docs, agent rules, authorized memory and workspace residue | Upstream install ★ | Upstream install ★ |
| **edit-config** | [Repository](skills/edit-config/SKILL.md) | Inspect and manage configuration on main; shared by both agents | Bundled skill ★ | Bundled skill ★ |

### Design & Content

| Item | Source | What It Does | Claude | Codex |
| --- | --- | --- | --- | --- |
| **frontend-design** | [Anthropic](https://github.com/anthropics/claude-plugins-official) | Distinctive frontend interfaces | Native plugin | Plugin / source |

### Slides

| Item | Source | What It Does | Claude | Codex |
| --- | --- | --- | --- | --- |
| **frontend-slides** | [zarazhangrui](https://github.com/zarazhangrui/frontend-slides) | Zero-dependency HTML slide generation with PPT conversion and varied styles | Native plugin | Compatible plugin / source |
| **ppt-master** | [hugohe3](https://github.com/hugohe3/ppt-master) | Editable PPTX from PDF / DOCX / URL / Markdown, with shapes and animations; runtime setup on first use | Native plugin | Selected source |

### Storage

| Item | Source | What It Does | Claude | Codex |
| --- | --- | --- | --- | --- |
| **storage-analyzer** | [khazix-skills (modified)](https://github.com/KKKKhazix/khazix-skills/tree/fcba3adcf5def1ccd4bb688de93060227471b129/storage-analyzer) | Read-only disk analysis and an interactive HTML report with guarded cleanup; includes Linux support and security fixes | Bundled skill | Bundled skill |

### Academic Research

| Item | Source | What It Does | Claude | Codex |
| --- | --- | --- | --- | --- |
| **asd-ste100** | [danyuchn/asd-ste100-skill](https://github.com/danyuchn/asd-ste100-skill) | ASD-STE100 Simplified Technical English writing rules and linter | Upstream install ★ | Upstream install ★ |
| **good-paper-taste** | [ShinyBoker/GoodPaperTaste](https://github.com/ShinyBoker/GoodPaperTaste) | Independent research collaborator: judge ideas, simplify methods, read results and shape the paper's story. The upstream prompt has no license, so this repository links to it and does not copy it | Upstream install ★ | Upstream install ★ |
| **ResearchStudio Idea** | [Microsoft](https://github.com/microsoft/ResearchStudio) | idea_spark, paper_search and scoop_check; complete source, first-use dependencies | Selected source | Selected source |
| **ResearchStudio Reel** | [Microsoft](https://github.com/microsoft/ResearchStudio) | paper2assets, paper2poster, paper2video, paper2blog and paper2reel; independently selected | — | Selected source |

Complete bundle membership is listed in [catalog.md](catalog.md#members). Selected source revisions and adaptations are in [sources.md](platforms/sources.md). Storage analyzer modifications are documented in [UPSTREAM.md](skills/storage-analyzer/UPSTREAM.md) and were submitted as [khazix-skills#50](https://github.com/KKKKhazix/khazix-skills/pull/50), which was closed without merging. Code review uses each agent's built-in review; there is no review option to install.

## Directory Structure

```text
.
├── README.md / README.zh-CN.md   # User guide and category tables
├── AGENTS.md / CLAUDE.md         # Instructions for working in this repository
├── INSTALL.md                   # Agent-guided installation and updates
├── MAINTAIN.md                  # Agent workflow for changing this repository
├── catalog.md                   # IDs, support, recommendations and routes
├── skills/                      # Author-owned and customized skill sources
├── platforms/
│   ├── claude/                  # Claude instructions and lessons
│   ├── codex/                   # Codex instructions, lessons and plugin guide
│   ├── writing-style.md         # Writing rule shared by both agents
│   └── sources.md               # External revisions, members and adaptations
├── scripts/                     # Protected file operations and focused helpers
├── lessons.md                   # This repository's correction history
├── docs/                        # Spec and historical migration notes
└── install.sh / install.ps1     # Compatibility notices pointing to INSTALL.md
```

## Key Mechanisms

- **Agent-guided choices** — complete numbered lists, explanations and a record of the user's selections. Plugins are managed through the target agent's native tools; custom files use protected copies and partial merges.
- **Independent memory** — Claude uses its own global `lessons.md` plus project `memory/MEMORY.md`; Codex uses its own global `lessons.md` plus project-root `lessons.md`. Templates and real histories remain separate. Only missing global logs are seeded.
- **Personal settings stay personal** — model, permission and status line settings are not part of this repository. The agent changes them only when you ask. Codex uses its native subagent capabilities; no custom role presets are installed.
- **Configuration management** — edit-config follows main and records the actual revision. Conflicting source policies require an explicit migration choice; user selections and customizations are preserved. Installation and maintenance need no legacy Claude/Codex branches.
- **Scoped changes** — preserve user edits, credentials, hooks and memory databases. Backups and file ownership support safe updates and explicit removals. ResearchStudio Idea/Reel and PPT Master prepare complete source only; runtime dependencies are handled on first use.

## Customization

You can ask the agent to maintain the repository itself. It follows [MAINTAIN.md](MAINTAIN.md), updates the complete payload and installation route, and keeps the catalogue and both READMEs consistent.

| Request | What the agent changes |
| --- | --- |
| “Add this skill and explain when to use it” | Local source for author-owned skills; upstream installation recipe for third-party originals, with support, category and usage description |
| “Update ResearchStudio” | Recorded upstream revision, members and necessary adaptations, verified in isolation |
| “Edit this skill / remove this option” | Current payload and references; removal records explain old IDs without silently uninstalling user copies |
| “Recommend these skills” | The author recommendation markers shared by both agents |
| “Change Claude / Codex instructions or lessons policy” | That agent's templates and matching memory rules |

For installed configuration queries and changes, use [edit-config](skills/edit-config/SKILL.md), which follows [INSTALL.md](INSTALL.md) for modifications. The root AGENTS.md, CLAUDE.md and lessons.md belong to this repository; deployable global files live under each platform's templates.

## Acknowledgements

- [poteto (Lauren Tan) on X](https://x.com/poteto) — author of pstack
- [Matt Pocock on YouTube](https://www.youtube.com/@mattpocockuk) — author of grill-me, grill-with-docs and handoff
- [Pocock's flow, Poteto's rules](https://nikolasbarwicki.substack.com/p/pococks-flow-potetos-rules) by Nikolas Barwicki — Matt's flow sets the order of work, pstack skills can be added to it, and only one system decides the next step

## License

This repository is MIT. Bundled and fetched third-party components retain their own licenses.
