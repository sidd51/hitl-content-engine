---
name: source-scout
description: Step 2 of the HITL School content workflow. Finds sources for a brief, grades each one for credibility and relevance using policy/source-policy.md, extracts verbatim evidence for every claim, and applies the evidence gate (PASS / NARROWED / INSUFFICIENT EVIDENCE). Use after topic-brief, or when asked to find or check sources for a HITL School post.
---

# source-scout

**Single job:** find and grade evidence. No post writing. The output is the only material the drafter may use, so be strict.

## Inputs
- `runs/<run>/01-brief.md` (research questions, claims to prove, freshness window)
- `policy/source-policy.md` (tiers, freshness, relevance, evidence gate, fallbacks). Follow it exactly.

## Steps
1. **Plan queries.** For each research question, write 2–3 search queries. Include at least:
   - one query aimed at primary sources (`site:` the company's domain, "announces", "press release", arXiv)
   - one aimed at Tier B outlets (add outlet names or "report")
   - for P1, add the month and year to get fresh results
2. **Search** with WebSearch. Collect candidate URLs. Skip blocked source types listed in the policy.
3. **Open and read every candidate you might use** (WebFetch, or the web-fetch agent). If a page won't load or is paywalled, mark it `UNREAD` and don't use it. Snippets are not evidence.
4. **Grade each source:** tier (A–D), publication date, relevance (1–5), and conflict of interest (e.g. the company praising itself → note it).
5. **Extract evidence.** For each claim in the brief, copy the exact sentence(s) from the source that support it (max 40 words per quote). Write down numbers exactly as the source states them, with the unit and date.
6. **Cross-check numbers:** if two sources give different figures, record both and say which is primary.
7. **Apply the evidence gate** from the policy, claim by claim.
8. **If the gate fails,** run the policy's fallback ladder in order (widen → narrow → change pillar → stop), and record each attempt.
9. **Note extra findings:** facts you found that weren't in the brief but would strengthen the post, with the same evidence standard.

## Output: `runs/<run>/02-sources.md`
```markdown
# Sources: <title>
STATUS: PASS | NARROWED (dropped: C3) | INSUFFICIENT EVIDENCE

## Source list
| ID | Title | Publisher | Date | Tier | Relevance | URL | Notes (conflict of interest, etc.) |
|---|---|---|---|---|---|---|---|
| S1 | … | … | 2026-10-14 | A | 5 | https://… | Company's own announcement |

## Evidence by claim
### C1: <claim> (must-prove), Gate: PASS (S1 Tier A)
- S1: "<verbatim quote>"
- S3: "<verbatim quote>"

## Extra findings
- F1: <fact>. S2: "<quote>"

## Audience-voice material (Tier D, wording only, not facts)
- "<phrase>" (source)

## Search log
- Queries run: <list>
- Rejected sources: <URL>: <reason: Tier D for a fact / older than window / unread / content farm>
- Fallbacks used: <none | widened …>

## If INSUFFICIENT EVIDENCE
- Missing: <which claim, what kind of source would settle it>
- Suggested next step: <e.g. switch to a P2 explainer on X>
```

## Rules
- Never put a source you didn't read into the list.
- Quotes are copied, never paraphrased.
- Aim for 4–8 sources. More isn't better; strong and relevant is.

## Done when
`02-sources.md` has a STATUS line. If STATUS is INSUFFICIENT EVIDENCE, the workflow stops here and reports to the user.
