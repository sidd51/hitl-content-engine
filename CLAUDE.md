# HITL School content engine

This folder is a Claude Code workspace that turns a topic into a fact-checked social media post for HITL School, ready for human approval.

- Start a post: use the `hitl-post` skill ("make a HITL School post about …").
- After the reviewer edits or approves: use `feedback-learner`.
- Each skill does one job. Read its SKILL.md before acting, and don't do another skill's job.
- Shared rules live in `brand/`, `policy/` and `feedback/`. Skills read them; only feedback-learner writes to `feedback/`.
- All run output goes in `runs/<date>-<slug>/`. Never delete earlier runs.
- Never publish to social media. The workflow stops at the review packet.
- Never use a fact that isn't in the run's `02-sources.md`, and never cite a page you didn't open.
