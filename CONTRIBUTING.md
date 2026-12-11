# Contributing

Thanks for helping. planwright is a prompt-and-reference skill, so most contributions are Markdown.

## Principles
- The skill asks; it does not assume. New defaults must be proposals the user confirms.
- Stay stack- and agent-neutral. Stack-specific content goes in `presets/` or `references/stacks.md`.
- No personal data, client names, secrets or real project details in any file.
- Commands and versions in presets are starting points. Say "verify at plan time" instead of hardcoding versions.
- Keep `SKILL.md` under 500 lines; put detail in `references/` (one level deep).

## Workflow
1. Fork, branch, change.
2. Run `node scripts/validate.mjs` (Node 20 or newer, no dependencies).
3. Update `CHANGELOG.md`.
4. Open a pull request using the template.

## Adding a preset
Create `skills/planwright/presets/<type>.md` with the headings `## Questions`, `## Suggested decisions`, `## Scaffold` and `## Example plan excerpt`, then mention it in `SKILL.md`.

## Maintainers
Pin GitHub Actions in `.github/workflows` to commit SHAs before the first release (Dependabot keeps them updated).
