---
name: morning-run
description: Scheduled daily (weekday) job for the HITL School content workflow. Takes today's slot from the Content Board Calendar, runs topic-brief → source-scout → post-drafter → post-verifier, and adds the three checked options to the Board for the manager to pick. Use when a scheduled run starts, or when the user says "run the morning run" / "draft today's post".
---

# morning-run

**Single job:** turn today's Calendar slot into a Board row with 3 checked options. Don't adapt platforms, make slides or learn feedback (that's evening-run).

Config: `config/board.md` (Sheet ID, columns). Budget: this runs on a Pro plan, so keep it lean.

## Steps
1. `git pull origin main`.
2. **Find today's slot.** Read `Calendar!A:G`. Find the row whose Date is today (Asia/Kolkata).
   - No row for today, or Status is Skipped → stop. Report "Nothing planned today".
   - Fewer than 5 Planned rows left in the future → run `content-planner` at the end of this run.
3. **Run the pipeline** in order, following each skill's SKILL.md, with the Calendar's pillar, format and topic idea as input:
   `topic-brief` → `source-scout` → `post-drafter` → `post-verifier`.
   **Lean mode:** open at most 6 pages in source-scout, trusted sites first (see `policy/source-policy.md`). Don't use subagents. Don't re-read files you already have in context.
4. **If a gate fails** (STATUS: STOP in 02-sources.md or 04-review-packet.md): add a Board row with Status `Stopped`, the reason in G ("Recommended (why)") and the suggested next step. Set the Calendar Status to `Stopped`.
5. **If it passes:** add one Board row at the bottom: A–L from the run (options in H/I/J by their letter, no source tags), F = `Pick one`, O = `LinkedIn, X, Instagram, Discord`, P = unticked (FALSE). L = `https://github.com/sidd51/hitl-content-engine/blob/main/runs/<run>/04-review-packet.md`. Set Calendar F = `Drafted`, G = run id.
6. **Save** following hitl-post step 8 (pull --rebase, add `runs/ feedback/`, commit, push).
7. **Report** in 3 lines: topic, status, recommended option. If it runs unattended, the report is the session's final message.

## Never
- Post anything. Touch the manager's columns (M, N, P, V, W).
- Draft a topic that isn't on the Calendar unless the user asks.
