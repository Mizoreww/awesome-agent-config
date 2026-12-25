---
name: edit-config
description: Inspect, add, change, remove, repair, or update Claude and Codex configuration from Mizoreww/awesome-agent-config on main. Use for configuration queries and edits, installed skills/plugins/rules/MCP, and changes to this repository's configuration templates or catalogue.
---

# Edit agent configuration

Source: `https://github.com/Mizoreww/awesome-agent-config.git`, branch `main`.

## Inspect

Target the current agent unless the user names another. Read its actual home (`CLAUDE_CONFIG_DIR` / `CODEX_HOME`), `agent-config/selection.json`, `agent-config/files.json`, and the native plugin and MCP lists. Answer in the conversation and redact credentials. A query writes nothing.

## Change

1. Fetch the branch into a new temporary checkout and resolve its commit SHA. Use that one SHA for the whole operation. If the branch is missing or the layout does not match, report it and stop.
2. Choose the route:
   - Installed configuration: follow `INSTALL.md`, `catalog.md` and the platform README. Reuse the recorded selections.
   - This repository: follow `MAINTAIN.md` in the user's checkout, and keep their uncommitted work. Repository edits do not change an agent home.
3. If the recorded source is another fork, branch, pinned commit or local path, keep it until the user chooses to migrate. `docs/migration.md` defines equivalent URLs, the `default-branch` policy, and retired or renamed IDs, including `update-config` and `update_config`.
4. Keep local edits, credentials, hooks, memory databases, real lessons and items the user did not mention. Remove an item only when the user asks for it and its ownership is clear. An author recommendation does not authorize installation.
5. Verify the actual files and native state. For installed changes, record the repository URL, SHA, update policy and per-item result in `selection.json`, and keep the earlier source history. Report what changed, what failed and what is pending.
