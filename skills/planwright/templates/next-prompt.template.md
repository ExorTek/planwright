# Next-job prompt (output this at the end of every phase and when the plan is finished)

Read `AGENTS.md` and `PLAN.md`.
Phase <N> (<name>) is finished: <one-line outcome>.
Now plan Phase <N+1> (<name>): <goal>.
Open questions I must answer first: <list or "none">.
Start in plan mode: produce a short plan, wait for my approval, then implement, and stop at the end of the phase and report.

If the whole plan is finished:
Plan "<name>" is complete. Move it to `docs/plans/done/`, then propose what should come next based on the open items, and write the new `PLAN.md` once I approve.
