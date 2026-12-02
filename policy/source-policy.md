# Source policy

Read by: source-scout (to find and grade), post-verifier (to check). This is the single definition of "credible". Change it here, not inside a skill.

## Credibility tiers
| Tier | What counts | Can support |
|---|---|---|
| **A: Primary** | The organisation's own announcement, blog, docs, filing or job listing; peer-reviewed papers and arXiv preprints from known labs; government or standards-body statistics; official funding announcements (press release or the company's own post) | Any claim, alone |
| **B: Reputable reporting** | Established outlets with editors and corrections: Reuters, Bloomberg, Financial Times, The Verge, TechCrunch, MIT Technology Review, Wired, Business Insider, Rest of World, The Information, IEEE Spectrum | Any claim, alone. For numbers, prefer an A source if one exists |
| **C: Industry / vendor content** | Company marketing blogs about their own category, analyst summaries, newsletters, Medium/Substack by practitioners | Definitions and "how it works" explanations only. Any fact must be attributed ("Encord says…"). Never the only support for a number |
| **D: Community / social** | Reddit, Trustpilot, Discord, X, LinkedIn posts, forums | Audience sentiment and wording only. Never support for a fact |

Hard blocks: content farms, AI-generated listicles with no author, sites that copy press releases without attribution, anything paywalled that you couldn't read (you can't verify what you didn't read).

## Freshness
- News hook (P1): the key event must be ≤ 60 days old.
- Statistics and market numbers: ≤ 18 months old, and give the year in the post.
- Explainers (P2) and career posts (P3): any age, if the content is still accurate.

## Relevance score (1–5)
5 = directly answers one of the brief's research questions; 3 = useful background; 1 = same keywords, different subject. Only sources scoring ≥ 3 go to the drafter.

## Minimum evidence before drafting (the "evidence gate")
- Every **key claim** the post needs must have at least one Tier A source, or two independent Tier B sources.
- A P1 post needs at least 3 usable sources (relevance ≥ 3), including at least 1 Tier A.
- A P2 or P3 post needs at least 2 usable sources.

## When there isn't enough reliable information
Do these in order. Stop at the first that works and record which one you used in `sources.md`:
1. **Widen the search**: more query variants, official sites directly (`site:` searches), arXiv, and the last 90 days instead of 60.
2. **Narrow the claim**: drop the claim that lacks support and keep the angle that is supported.
3. **Change the pillar**: switch the post to an evergreen explainer (P2) that needs no new facts.
4. **Stop**: write `STATUS: INSUFFICIENT EVIDENCE` with what's missing and suggested next steps. Do not draft. A missed post is better than a wrong one.

## Never
- Cite a source you didn't open and read.
- Cite a search-result snippet as if it were the page.
- Round, convert or combine numbers in a way the source doesn't.

## Trusted sites (search these first; saves usage)
- Tier A: company blogs and press pages (Scale AI, micro1, Encord, Labelbox, Appen, Surge AI), arXiv, government statistics.
- Tier B: TechCrunch, MIT Technology Review, Reuters, The Verge, The Robot Report, Rest of World, IEEE Spectrum.
Add a site here when it has been reliable in 3 runs; remove one that gave a wrong or changed number.
