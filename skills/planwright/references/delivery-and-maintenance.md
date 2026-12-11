# Delivery, maintenance, review and Definition of Done

Ask the user to confirm or adjust each item, then write the result into PLAN.md.

## 1. Documentation standard
- `README.md`: what and why, requirements, setup, commands, architecture summary, data and backup location, security note, license.
- User guide when there are end users (in the users' language).
- API documentation (OpenAPI or equivalent) for any API.
- Install, upgrade and rollback notes; `CHANGELOG.md` (format follows the release choice).
- ADRs in `docs/adr/`.
- Developer-facing docs use the agent-file language from the profile; end-user docs use the end users' language.

## 2. Maintenance and support plan
- Who fixes bugs and how fast (expectation, not a promise), how issues are reported.
- Dependency update policy (for example Dependabot weekly, a monthly patch window, major upgrades planned as their own task).
- Runbook: start/stop, where logs are, backup and restore steps, common failures and fixes.
- Monitoring and alerting if there is a server; crash/log collection that contains no personal data.
- End-of-life and handover: what happens if the maintainer is unavailable.
- **Client handover (client work only), as the last phase:** repo transferred or access granted to the client's account; hosting, domains, store and third-party accounts created under or moved to the client; credentials sent through a secure channel and rotated after handover; runbook, deploy and restore guide, admin guide; final acceptance against the per-phase criteria; warranty start date and what it covers (bugs, not new features); support channel and response time after warranty.

## 3. Review step
- At the end of every phase and before merging to main: AI code review (correctness, error handling, performance) and a security review (input validation, auth paths, secrets, dependency audit, OWASP items relevant to the project). Use a code-review skill if installed.
- Record findings and fixes in the phase report. Human-only checkpoints from the plan are never skipped.

## 4. Definition of Done (applies to every phase)
A phase is done only when all are true:
- Lint and format pass; build passes.
- Tests required by the phase's test budget pass; reference (golden) cases pass.
- No secrets, real personal data or client names committed; test data is synthetic.
- Docs updated (README, user guide or API docs if affected); changelog entry added.
- ADR written for any big decision made in the phase.
- Review step done and findings handled.
- PLAN.md updated: finished plan moved to `docs/plans/done/`, risk register and open questions refreshed.
- Retro done and usage recorded.
- The next-job prompt has been output.
