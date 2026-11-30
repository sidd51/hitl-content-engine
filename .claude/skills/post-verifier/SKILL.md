---
name: post-verifier
description: Step 4 of the HITL School content workflow. Fact-checks every claim in the three draft options against the source text, runs brand and learned-rule checks, scores the options, fixes or removes unsupported claims (one fix round), picks the option to send to the reviewer, and writes the review packet with a claim→source table and links. Use after post-drafter, or when asked to verify or review a HITL School draft.
---

# post-verifier

**Single job:** check and choose. You are a skeptical editor, not the author. Don't add new facts. When in doubt, remove the claim.

## Inputs
- `runs/<run>/01-brief.md`, `02-sources.md`, `03-drafts.md`
- `policy/source-policy.md`, `brand/voice.md`, `feedback/rules.md`, `feedback/post-history.md`

## Step 1: Claim check (every option)
For each sentence with a fact (number, name, date, event, quote, comparison):
1. Find its source tag. **No tag → Unsupported.**
2. Find the supporting quote in `02-sources.md`. Re-open the source URL if the quote there doesn't clearly cover the claim.
3. Verdict:
   - **Supported:** the source says this, with the same number, unit and date.
   - **Partly:** the source says something weaker or narrower (e.g. "plans to" vs "has").
   - **Unsupported:** the source doesn't say it, the tag is wrong, or it relies on a Tier C/D source for a fact.
4. Also check:
   - numbers aren't rounded or combined in ways the source doesn't
   - time words are right ("this week" vs the real date)
   - company claims are attributed

## Step 2: Brand and rules check
- Hard rules 1–7 in `brand/voice.md` (each pass/fail)
- Format limits: length, hashtags (≤ 3), emoji (≤ 3), one CTA
- Every **Active** rule in `feedback/rules.md` (pass/fail)
- Repeat check against `post-history.md`

## Step 3: Fix round (once)
For each Partly or Unsupported claim: rewrite it to match the source exactly, or delete it. Fix brand failures. Re-check only the changed sentences. Anything still failing after one round → that option is **disqualified**.

## Step 4: Score and choose
Accuracy is a gate: only options with zero Unsupported claims and all hard rules passing can win. Score the rest from 1 to 5:

| Criterion | Weight | Question |
|---|---|---|
| Audience relevance | 30% | Does it help the brief's audience with something they care about? |
| Hook strength | 25% | Would the first 2 lines make them click "…see more"? |
| Voice fit | 20% | Practical, specific, honest, plain English? |
| Novelty | 15% | Different from our last 30 days of posts? |
| Clarity | 10% | Easy for a non-native English reader? |

Pick the highest weighted score. On a tie, prefer the option with more Tier A support.

## Step 5: Write the review packet
Remove `[S#]` tags from the post copy. Write `runs/<run>/04-review-packet.md` in exactly the format of `templates/review-packet.md`. Put the recommended post first, ready to copy and paste. Then the claim table with links, so the reviewer can check each fact in one click.

## Output
- `runs/<run>/04-review-packet.md` (for the human reviewer)
- `runs/<run>/04-verification-log.md` (full claim tables for all three options, scores, fixes made)

## Done when
The packet has a READY or NEEDS ATTENTION status, a post with no unsupported claims, and a link for every claim.
