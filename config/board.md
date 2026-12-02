# Content Board (Google Sheet)

Spreadsheet ID: `1WP9tzYK41A6EzIgSWzyvzKYOkYAGyw1THKcv-kNZ3Zg`
Link: https://docs.google.com/spreadsheets/d/1WP9tzYK41A6EzIgSWzyvzKYOkYAGyw1THKcv-kNZ3Zg/edit
Time zone: Asia/Kolkata. Use the Google Sheets connector tools. Read with `get_values`, write with `update_values` / `update_formulas`. Prefix IDs and dates with `'` so they stay text.

## Board tab (one row per post). Claude writes the white columns; the manager writes the yellow ones.
| Col | Header | Written by | Values |
|---|---|---|---|
| A | Post ID | Claude | run id, e.g. `2026-12-03-robot-action-labels` |
| B | Date | Claude | `'YYYY-MM-DD` |
| C | Pillar | Claude | P1 Industry news · P2 Skill breakdown · P3 Career · P4 Community |
| D | Format | Claude | Text post · Carousel · Short post |
| E | Topic | Claude | |
| F | Status | Claude | Pick one · Making versions · Ready for final approval · Approved · Posted · Rejected · Stopped |
| G | Recommended (why) | Claude | `C (4.80/5): reason. B 4.75, A 4.15.` |
| H, I, J | Option A, B, C | Claude | full text, no [S#] tags |
| K | Sources | Claude | one line each: `Publisher, date: URL` |
| L | Full fact check | Claude | GitHub link to `04-review-packet.md` |
| M | Your choice | **Manager** | Recommended · A · B · C · Reject |
| N | Your edits or notes | **Manager** | free text |
| O | Platforms | **Manager** (Claude pre-fills) | default `LinkedIn, X, Instagram, Discord` |
| P | Make slides? | **Manager** | checkbox |
| Q, R, S, T | LinkedIn / X / Instagram / Discord version | Claude (manager may edit) | |
| U | Slides link | Claude | Google Slides URL |
| V | Final approval | **Manager** | Approve to post · Changes needed · Don't post |
| W | Posted on | **Manager** | date |

## Calendar tab
A Date · B Day · C Pillar · D Format · E Topic idea · F Status (Planned · Drafted · Skipped · Stopped) · G Post ID

## Usage log tab
A Date · B Run · C Weekly usage before (%) · D after (%) · E Notes

## Rules
- Never overwrite a yellow (manager) column, except pre-filling O on a new row.
- Never delete rows. Add new posts as a new row at the bottom.
- If the Sheets tools aren't available in this session, write what you would have written to `runs/<run>/board-update.md`, say so in the final report, and continue.
