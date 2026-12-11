# Existing project modes

Use these instead of the new-project flow when the repo already exists.

## A. Audit and plan (repo has code, no plan or an outdated one)
1. Read before asking: README, package manifests and lockfile, workspace layout, scripts, CI files, existing AGENTS.md / CLAUDE.md / PLAN.md, `docs/`, test setup, git log (recent commits, default branch, branching style).
2. Summarize to the user in the chat language, short: what the project is, stack and versions, what works, what is missing, risks (outdated or deprecated packages, missing tests, secrets in repo, no CI).
3. Ask only what the repo cannot answer: goal of the next stretch, what is in and out, decisions to keep or change. Never re-ask what the code already shows.
4. Walk the architecture checklist only for items that are missing or risky; mark the rest "present" with a pointer to where.
5. Outdated packages: list them with current versions (verified), breaking-change notes, and propose upgrade steps as their own phase. Do not upgrade silently.
6. Write or update `PLAN.md`, `AGENTS.md`, `CLAUDE.md`. Existing instruction files are merged, not overwritten: keep rules that still hold, ask about conflicting ones.

## B. Update a running plan (mid-project re-plan)
1. Read `PLAN.md`, `docs/plans/done/`, the last retro and recent commits.
2. Report in the chat language: phases done, current phase state, drift from the plan.
3. Ask what changed (scope, deadline, priorities, new risks).
4. Update `PLAN.md`: move finished work to `docs/plans/done/`, re-estimate remaining phases, record changed decisions in the decisions table (and an ADR if big).
5. Add retro rules to the "Rules learned" section of `AGENTS.md`.
6. Output the next-job prompt.

## Rules
- Do not refactor or reformat code during planning.
- Same language, Git identity and delivery rules as new projects; existing commit conventions in the repo win over profile defaults.
