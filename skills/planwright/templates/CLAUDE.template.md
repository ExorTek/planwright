@AGENTS.md

# Claude Code notes

Everything shared lives in `AGENTS.md` (imported above). Keep this file short; add only what is specific to Claude Code.

- Start each phase in plan mode; clear context between phases; compact when a long phase gets heavy.
- Skills available in this project: <list or none>.
- Permissions and hooks live in `.claude/settings.json` (shared) and local settings (personal, uncommitted).
- If attribution is off (AGENTS.md Git section): set `"attribution": { "commit": "", "pr": "" }` in settings (the older `includeCoAuthoredBy` key is deprecated) and add a `commit-msg` hook that strips `Co-Authored-By` lines as a safety net.
