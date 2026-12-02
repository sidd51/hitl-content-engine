---
name: content-planner
description: Plans the next two weeks of HITL School posts on the Content Board Calendar, balancing the four pillars and rotating formats so posts don't all look the same. Use weekly, when fewer than 5 planned slots remain, or when the user asks to plan the calendar.
---

# content-planner

**Single job:** fill Calendar slots. Don't research or draft.

## Inputs
`Calendar!A:G` and `Board!A:F` (config/board.md), `brand/audience-and-pillars.md`, `feedback/post-history.md`, `feedback/rules.md`.

## Mix (per 2 weeks = 10 weekday slots)
- P1 Industry news 3 · P2 Skill breakdown 3 · P3 Career 2–3 · P4 Community 1–2.
- Never the same pillar two days in a row. At most 3 carousels in 2 weeks (they cost more to make).
- Rotate angles: news hook · how-to · audience voice · myth vs fact · checklist.
- P1 slots get a broad topic ("this week in AI data work") so the news can be found on the day.

## Steps
1. Find the last planned date. Fill weekdays up to 2 weeks after today.
2. Check `post-history.md`: no topic repeated within 30 days.
3. Check the actual mix of the last 10 posted rows and correct for drift (e.g. three P1s last week → fewer this week).
4. Write new rows with Status `Planned`. Don't change existing rows.
5. Report the new slots in one short table.
