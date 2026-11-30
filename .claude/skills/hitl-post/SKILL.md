---
name: hitl-post
description: Orchestrator for the HITL School social media workflow. Runs topic-brief → source-scout → post-drafter → post-verifier for one topic, stops at any failed quality gate, and hands back a review packet ready for human approval. Use when asked to "make a post", "run the content workflow" or "create a HITL School post about X". After approval, run feedback-learner.
---

# hitl-post (orchestrator)

**Single job:** run the steps in order and enforce the gates. Each step's real work is defined in its own skill. Follow that skill's SKILL.md exactly; don't re-specify it here.

## Pipeline
| # | Skill | Writes | Gate to continue |
|---|---|---|---|
| 1 | `topic-brief` | `01-brief.md` | Has ≥ 1 must-prove claim; not a repeat |
| 2 | `source-scout` | `02-sources.md` | STATUS is PASS or NARROWED |
| 3 | `post-drafter` | `03-drafts.md` | 3 options, all facts tagged |
| 4 | `post-verifier` | `04-review-packet.md`, `04-verification-log.md` | Status READY, or NEEDS ATTENTION with reasons |
| — | **Human review** | `05-final.md` | Reviewer approves or edits |
| 5 | `feedback-learner` | `06-feedback.md`, rule updates | — |

## How to run
1. Run steps 1–4 in order. Read each skill's SKILL.md (`.claude/skills/<name>/SKILL.md`) and do what it says.
2. After each step, check the gate. **If a gate fails, stop.** Tell the user which gate failed, why, and the suggested next step (from the step's output). Don't skip ahead.
3. When step 4 finishes, **show the reviewer the options in the chat.** Don't just point to a file:
   - One status line: run folder, status, claims checked/supported, any warnings.
   - **Recommended:** the full post text (no source tags), its score and the one-line reason it won.
   - **Option A / B / C:** the other two options in full, each with its score.
   - **Sources:** a short list of the sources used (publisher, date, link), and the path to `04-review-packet.md` for the full claim-by-claim table.
4. **Ask the reviewer to choose,** using the AskUserQuestion tool (a pick-list) when available, otherwise a numbered question:
   - "Approve recommended" · "Use option A" · "Use option B" · "Use option C" (list only the options that exist) · "Reject"
   - Remind them they can also type edits or notes (e.g. "use B but shorten slide 3", "never open with a question").
5. **Apply the choice:**
   - Approve / Use option X: write `05-final.md` with the chosen text, plus any edits the reviewer typed. Put their notes under `## Reviewer notes`. If they asked for edits, show the edited version once and confirm before saving.
   - Reject: save their reason in `05-final.md` with `Status: Rejected`.
   - Then run `feedback-learner` automatically and show its short report.
6. Tell the reviewer the post is ready to copy and paste (and give the first comment if a rule asks for one). Never post it yourself.
7. Optional, if the user asks: copy the review packet into a Google Doc for a reviewer who isn't in Claude Code.

## Never
- Post anything to social media. v1 ends at "ready for approval".
- Let the drafter add facts that aren't in `02-sources.md`.
- Hide a failed gate. A stopped run is a valid result.
