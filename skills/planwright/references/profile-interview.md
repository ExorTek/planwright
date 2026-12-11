# Profile interview

Run once, on first use, when no `planwright.profile.md` exists. Keep it short: 8 to 10 questions in 2 or 3 rounds. The profile stores defaults only; every project decision is still confirmed in the project interview.

## Questions
Round 1
1. **Chat language:** the language you talk with the user in (ask first, free text allowed).
2. **Agent-file language:** language for PLAN.md, AGENTS.md, ADRs, notes, code comments and commit messages (default English).
3. **Stack families used most:** JS/TS (Node, Bun, Deno), Python, Go, Rust, .NET, Java/Kotlin, Swift, other.
4. **Agents used:** Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, other (multi-select).

Round 2
5. **Dependency policy:** latest with caret ranges / exact pins / ask each time.
6. **Quality tooling preferences:** formatter, linter, hooks, commit conventions (or "propose per stack").
7. **Test preferences:** levels you want by default, test runners you like, token-saving tactics to keep (see `testing-standard.md`).
8. **Workflow defaults:** branching (PR discipline or direct to main), CI provider, release approach (or "ask each time").

Round 3
9. **Design default:** ask each time / a design tool you use / none.
10. **Privacy defaults:** keep sensitive data local, telemetry off, names of clients or private projects kept out of docs (each yes/no/ask).
11. **Quick mode:** offer it when the project looks small / always ask / never offer.

## File: `planwright.profile.md`
Plain Markdown. No secrets, no client names, no personal data beyond preferences. Template: `templates/profile.template.md`.

## Where it lives
- Save in the repo or working folder, or in `~/.planwright/profile.md` for use across projects. Tell the user where.
- If files cannot be written, output the file and ask the user to keep it and provide it next time.

## Using it
- Read it at the start of every run. Show a one-line summary and ask only what changed.
- A profile value is a proposal, never a silent decision: show it in the project interview and let the user confirm.
- If the user corrects a default during a project, offer to update the profile.
