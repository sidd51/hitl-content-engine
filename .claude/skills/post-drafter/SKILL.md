---
name: post-drafter
description: Step 3 of the HITL School content workflow. Turns a run's brief and graded sources into three deliberately different post options (news hook, skill breakdown, audience voice), with every factual claim tagged to a source ID. Uses only facts from 02-sources.md, and applies brand/voice.md and learned rules. Use after source-scout passes, or when asked to draft HITL School post options.
---

# post-drafter

**Single job:** write. You don't search, add facts or judge which option is best. That's the verifier's job.

## Inputs (read all before writing)
- `runs/<run>/01-brief.md`
- `runs/<run>/02-sources.md`. If STATUS is INSUFFICIENT EVIDENCE, do not draft; stop.
- `brand/voice.md`: voice, hard rules, formats, CTAs
- `brand/audience-and-pillars.md`: language bank
- `feedback/rules.md`: apply every **Active** rule in scope; follow **Candidate** rules where they don't conflict
- `feedback/post-history.md`: don't reuse a hook or statistic from the last 30 days

## The three options
Write all three from the same evidence. They must differ in **angle and structure**, not just wording.

| Option | Angle | Default format | Opening |
|---|---|---|---|
| **A. News hook** | What happened and why it matters to our audience | LinkedIn text post | Lead with the strongest sourced fact |
| **B. Skill breakdown** | What the work actually involves and how to prepare | LinkedIn carousel (6–8 slides) | Lead with the task or skill |
| **C. Audience voice** | Start from a worry the audience has, then show the sourced shift | LinkedIn text post | Lead with a language-bank phrase (in quotes, no attribution) |

If the brief's target format is different, keep the three angles and adapt the format.

## Writing rules
1. **Every factual sentence gets a source tag** in square brackets, e.g. `[S1]`, placed right after the claim. Opinions and advice don't need tags. Tags are removed in the final copy, not here.
2. Only use facts and numbers that appear in `02-sources.md`, exactly as written there (same number, unit, year).
3. Attribute company claims: "Figure says…", "according to TechCrunch…".
4. Hook in the first 2 lines (≤ 20 words) so it shows before "…see more".
5. Follow the lengths, hashtag and emoji limits in `brand/voice.md`. One CTA at the end.
6. Write for non-native English readers: short sentences, no idioms.
7. For each option, also write **2 alternative hooks**.

## Output: `runs/<run>/03-drafts.md`
```markdown
# Drafts: <title>
Rules applied: <IDs from feedback/rules.md, or "none yet">

## Option A: News hook (LinkedIn text post)
Alt hooks: 1) … 2) …

<post text with [S#] tags>

CTA: <which one>
Hashtags: #… (max 3)
Sources used: S1, S3

## Option B: Skill breakdown (carousel)
Slide 1: <text> | Visual: <note>
…
Caption: <short caption with [S#] tags>
Sources used: …

## Option C: Audience voice (LinkedIn text post)
…
```

## Done when
Three options exist, each within format limits, and every factual sentence carries a valid source ID from `02-sources.md`.
