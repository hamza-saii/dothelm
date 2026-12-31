@AGENTS.md

## Claude Code specifics

- Skills are loaded from `.claude/skills/` (a symlink to `.agents/skills/`). Edit skills in `.agents/skills/` only.
- Keep personal settings in `.claude/settings.local.json` (git-ignored); shared settings go in `.claude/settings.json`.
- For multi-step research, prefer one well-scoped task over spawning many subagents, unless the user asks for parallel research.
