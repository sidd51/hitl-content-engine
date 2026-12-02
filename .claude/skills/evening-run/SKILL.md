---
name: evening-run
description: Scheduled daily job for the HITL School content workflow. Reads the Content Board and does whatever each row's status and the manager's choices ask for - platform versions, slides, learning from edits, and marking approvals. Use when a scheduled evening run starts, or when the user says "process the board now".
---

# evening-run

**Single job:** move each Board row one step forward based on what the manager chose. Config: `config/board.md`.

## Steps
1. `git pull origin main`. Read `Board!A:W`. Skip the header and rows whose Status is Posted, Rejected or Stopped.
2. For each remaining row, do the **first** matching action:

| Row state | Action | New Status |
|---|---|---|
| Status `Pick one`, M empty | Nothing (still waiting) | — |
| Status `Pick one`, M = Reject | Save the reason (N) in `runs/<run>/05-final.md` with `Status: Rejected`, run `feedback-learner` | Rejected |
| Status `Pick one`, M = Recommended / A / B / C | Write `05-final.md` from the chosen option (Recommended = the letter in G) with the edits from N applied. Run `platform-adapter` for the platforms in O. If P is ticked, run `slide-designer`. Write the versions to Q–T and the slides link to U. Run `feedback-learner`. | Ready for final approval |
| Status `Ready for final approval`, V = Changes needed | Apply N's new notes to Q–T (and the slides if asked), re-check facts with post-verifier's claim check, run `feedback-learner` on the edits | Ready for final approval (clear V) |
| Status `Ready for final approval`, V = Approve to post | Compare Q–T with what Claude wrote (the manager may have edited the cells directly) and run `feedback-learner` on any differences. Posting is manual for now | Approved |
| Status `Ready for final approval`, V = Don't post | Run `feedback-learner` with the note | Rejected |
| Status `Approved`, W has a date | Update `feedback/post-history.md` status to Posted | Posted |

3. Process at most **3 rows** per run (Pro budget). Oldest first.
4. **Save** following hitl-post step 8.
5. **Report** in up to 4 lines: rows changed and their new status.

## Never
- Post anything. Overwrite the manager's columns. Add facts that aren't in the run's `02-sources.md`.
