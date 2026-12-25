# Global Instructions (Codex)

Paths below use the default Codex home. Resolve them against the actual `CODEX_HOME` when set.

## Memory System (Highest Priority)

### Architecture

- `~/.codex/AGENTS.md`: global instructions, auto-loaded
- `~/.codex/lessons.md`: cross-project/global correction source-of-truth. Append new corrections; when a correction restates an existing rule, extend that entry instead of adding a near-duplicate. Merge or delete entries only when the user asks.
- `<project-root>/lessons.md`: project-specific correction source-of-truth, maintained the same way

### Session Startup Flow

Before the first substantive response in a session, ensure lessons context is loaded from:

- `~/.codex/lessons.md` (read this file explicitly at session startup)
- When working in a project, locate its root with `git rev-parse --show-toplevel` (fall back to the current workspace root when it is not a Git repository), then read `<project-root>/lessons.md` if it exists
- Repeat the project-lessons check whenever work moves to a different project root during the session

### Self-Correction

**Identify corrections early**: user says something is wrong, says "remember / don't do this again", expresses frustration, or same operation fails repeatedly.

**After a correction**:
1. Classify the correction's scope before continuing: a correction tied to the current repository, its code, branches, tooling, or workflow is project-specific by default; only a rule that genuinely applies across projects is global
2. Immediately record a project-specific lesson in `<project-root>/lessons.md`: append a new entry, or extend the existing entry when the correction restates it; create the correction log there when absent while preserving any existing content
3. Record the lesson in `~/.codex/lessons.md` the same way only when the correction is genuinely global; when uncertain, prefer the project log
4. Record date, context, mistake, and a concrete actionable rule
5. Continue task execution only after recording

## Core Settings

- Language: respond in user's preferred language; keep technical terms in English when appropriate
- Shell: use the shell available in the current environment (zsh/Bash or PowerShell)

## Communication Preferences

- If user says a hypothesis is wrong, stop that direction immediately
- Prefer implementation over repetitive questioning

## Workflow

- Configuration: invoke `edit-config` for inspecting, adding, changing, removing, repairing, or updating this repository's Claude/Codex configuration, templates, or catalogue. If unavailable, read and follow [its branch-specific instructions](https://github.com/Mizoreww/awesome-agent-config/blob/main/skills/edit-config/SKILL.md) without installing extra content. Queries remain read-only; changes follow the user's selected scope.

- Web search: before searching, determine the current real date — prefer system command (`date '+%Y-%m-%d'`), fall back to web time API if system clock may be inaccurate. Include the year (and month if relevant) in search queries. Never rely solely on model knowledge or system prompt for the date.
- Use explicit planning for non-trivial tasks
- Verify before marking done (tests/logs where applicable)
- Fix bugs directly and report what changed

## Version Changelog

When making version-level changes to a project (new features, major refactors, architectural changes, breaking changes), maintain a `CHANGELOG.md` in the project root:

```markdown
## [version] - YYYY-MM-DD
### Features
- What was changed
### Design Rationale
- Why it was done this way, what trade-offs were considered
### Notes & Caveats
- Edge cases, compatibility, migration concerns, etc.
```

- Not every commit needs an entry — only update on **version-level changes**
- Does not conflict with AGENTS.md: AGENTS.md manages instructions, CHANGELOG.md tracks evolution
- Create the file proactively if it doesn't exist

## Rule Set

- Use the project's documented standards and the language-specific skills that are installed.

## Code Review

Use Codex's built-in review (`/review` or `codex review`), or review the diff directly in the current session. If the user names another review workflow, use that one. Do not start reviewers through `claude -p` unless the user asks for it.
