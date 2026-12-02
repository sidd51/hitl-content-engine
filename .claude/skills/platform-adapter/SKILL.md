---
name: platform-adapter
description: Rewrites one approved HITL School post for other platforms (LinkedIn, X, Instagram, Discord) using only the same verified facts, then re-checks every claim. Use after the manager picks an option, or when asked for "versions for other platforms".
---

# platform-adapter

**Single job:** same message, each platform's shape. No new facts.

## Inputs
`runs/<run>/05-final.md` (the chosen post), `02-sources.md`, `brand/voice.md`, `feedback/rules.md` (apply rules scoped to that platform), the platform list.

## Platform rules
| Platform | Length | Shape | Links | Hashtags |
|---|---|---|---|---|
| LinkedIn | 120–220 words (carousel: caption ≤ 80 words) | Hook in the first 2 lines, short paragraphs, one CTA | Follow the active rules (e.g. link in first comment) | ≤ 3 |
| X | ≤ 280 characters, or a thread of ≤ 5 posts for carousels | One fact + why it matters | 1 link max, at the end | ≤ 2 |
| Instagram | Caption ≤ 150 words; first line works alone | Needs an image: say "Needs slides" if Make slides? is unticked | No clickable links: say "link in bio" | ≤ 5 |
| Discord | 60–120 words | Friendly, ends with a question for the community | Source links allowed | none |

## Steps
1. Write each version from the final post. Keep the numbers and attributions exactly as they are.
2. **Claim check:** every fact must still match its quote in `02-sources.md` (use post-verifier step 1). Shortening must not change meaning (e.g. don't drop "reported" or "in April").
3. Check brand hard rules and platform limits; count characters for X.
4. Write `runs/<run>/07-platform-versions.md`: one section per platform, plus a check line per version (`facts ok · length 241/280 · rules ok`).

## Done when
Every requested platform has a version that passes the checks.
