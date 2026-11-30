---
name: feedback-learner
description: Step 5 of the HITL School content workflow, run after the reviewer edits or approves a post. Compares the drafted post with the approved version and the reviewer's notes, turns each edit into a general rule in feedback/rules.md (Candidate → Active), and logs the post in feedback/post-history.md. Use when the user shares an edited or approved post, reviewer comments, or says "learn from this edit".
---

# feedback-learner

**Single job:** turn one reviewer's edits into reusable rules. Don't rewrite the post.

## Inputs
- `runs/<run>/04-review-packet.md` (the post as we sent it)
- The approved or edited version, saved by the user as `runs/<run>/05-final.md`. If the user pastes it in chat, save it there first.
- Any reviewer notes (in `05-final.md` under `## Reviewer notes`, or in chat)
- `feedback/rules.md`, `feedback/post-history.md`

## Steps
1. **Diff** the sent post against the final one. List each change: removed, added, reworded, moved.
2. **Classify** each change: tone · hook · structure · length · claim/accuracy · CTA · hashtags/emoji · word choice · audience framing.
3. **Generalise.** For each meaningful change, write a rule that would have produced the reviewer's version. Make it:
   - **specific and checkable** ("Put the year next to every funding figure", not "be more precise")
   - **scoped**: `all`, `platform:<name>`, `format:<name>` or `pillar:<P#>`
   - **one idea per rule**

   Ignore one-off edits such as typos, or a fact that changed since drafting.
4. **Merge with existing rules:**
   - Same as an existing rule → increase "seen" and promote Candidate → Active at 2×.
   - Contradicts an existing rule → replace it, and note the change in the evidence.
   - New → add it as Candidate (or Active if the reviewer said "always" / "never").
5. **If the reviewer picked a backup option** instead of the recommended one, treat that as feedback on the choice, not only the text. Compare the chosen option with the recommended one, write down what the reviewer preferred (angle, format, hook style), and add a rule for post-verifier's scoring (e.g. "For P1 posts, prefer skill-breakdown carousels over news hooks"). Diff the edits against the option they chose, not the recommended one.
6. **Log the post** as a new row in `post-history.md`: date, run, pillar, format, topic, first line, key stats, status (Approved / Approved with edits / Rejected).
7. **Report** to the user in 5 lines or fewer: the rules added or promoted, and anything you weren't sure how to generalise.

## Output
- Updated `feedback/rules.md` and `feedback/post-history.md`
- `runs/<run>/06-feedback.md`: the diff, the classification and the rule changes

## Done when
Every meaningful edit maps to a new or updated rule (or is marked one-off), and the post is in the history.
