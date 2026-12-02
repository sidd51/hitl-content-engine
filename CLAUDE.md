# HITL School content engine

This folder is a Claude Code workspace that turns a topic into a fact-checked social media post for HITL School, ready for human approval.

- Start a post: use the `hitl-post` skill ("make a HITL School post about …"). Scheduled runs use `morning-run` and `evening-run`; the Content Board is described in `config/board.md`.
- After the reviewer edits or approves: use `feedback-learner`.
- Each skill does one job. Read its SKILL.md before acting, and don't do another skill's job.
- Shared rules live in `brand/`, `policy/` and `feedback/`. Skills read them; only feedback-learner writes to `feedback/`.
- All run output goes in `runs/<date>-<slug>/`. Never delete earlier runs.
- At the start of a session, run `git pull origin main` so you have the latest learned rules. At the end of a run, hitl-post saves `runs/` and `feedback/` back to GitHub (see its step 8).
- Never publish to social media. The workflow stops at the review packet.
- Never use a fact that isn't in the run's `02-sources.md`, and never cite a page you didn't open.
