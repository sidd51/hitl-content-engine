# Verification log: Preference ranking in 5 steps
Method: each quoted phrase compared with the quote in 02-sources.md (quotes came from pages opened this run via the fetch tool). No claim needed a fix.

## Option B (recommended): 8 claims, 8 supported, 0 unsupported
| Claim | Src | Verdict |
|---|---|---|
| Llama 2 annotators choose between two responses "based on provided criteria" | S2 | Supported |
| HelpSteer2-Preference guidelines: correct answers "should be rated higher than answers that are incorrect" | S1 | Supported |
| Same guidelines: unnecessary verbosity "should be penalized" | S1 | Supported |
| If all else tied, prefer the shorter answer | S1 | Supported |
| HelpSteer2-Preference forced a choice | S1 | Supported |
| "reduce sitting-on-the-fence behavior" | S1 | Supported |
| Annotators give a justification with each preference | S1 | Supported |
| Caption: guidelines say to search the internet when unsure | S1 | Supported |

## Option A: 7 claims supported. Option C: 7 claims supported (S4 attributed to Hugging Face, Tier C, explanation only).
Slide 1 of A reworded in the fix round: "Two well-known projects" → "Two research projects" (no source for "well-known").

## Brand checks (all options)
Hard rules 1-7 pass. Slides ≤ 25 words (script-checked). No hashtags, no emoji, one CTA. No banned phrases. R2 pass (no URLs in body). Repeat check: same task family as the 2026-12-08 run (24 days ago), different hook and quotes; the Llama 2 scale appears only in option A.

## Scores
| Option | Relevance | Hook | Voice | Novelty | Clarity | Weighted |
|---|---|---|---|---|---|---|
| A | 3.5 | 4.5 | 4 | 3.5 | 4 | 3.90 |
| B | 4.5 | 3.5 | 5 | 3.5 | 5 | 4.25 |
| C | 4 | 4.5 | 4 | 3.5 | 4 | 4.05 |

Caveat: S1 read only the first 100,000 of 121,170 characters; S2 only the first 100,000 of 306,886. Quotes were returned by the fetch tool, not copied by hand.
