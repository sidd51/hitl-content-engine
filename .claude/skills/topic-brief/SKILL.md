---
name: topic-brief
description: Step 1 of the HITL School content workflow. Turns a rough topic idea into a research brief (pillar, audience, angle, research questions, key claims to prove) and creates the run folder. Can also suggest topics when none is given. Use when starting a new HITL School post, or when asked to "brief", "plan" or "suggest topics" for a post.
---

# topic-brief

**Single job:** decide *what* the post is about and *what it must prove*. No searching for sources, no writing post copy.

## Inputs
- A topic idea from the user (can be rough, e.g. "robot data jobs"). If none is given, go to "Suggesting topics" below.
- `brand/audience-and-pillars.md`: segments, pillars, language bank
- `feedback/post-history.md`: what we posted recently
- `feedback/rules.md`: Active rules with scope `pillar:` or `all`

## Steps
1. **Create the run folder:** `runs/<YYYY-MM-DD>-<short-slug>/` (today's date, 3–5 word slug). Every later step writes into this folder.
2. **Check for repeats:** if `post-history.md` has the same topic, hook or key statistic in the last 30 days, propose a different angle and say why.
3. **Pick one pillar** (P1–P4) and **one primary audience segment**. Explain in one line why.
4. **Write the angle:** one sentence the post will argue or explain. It must be useful to the audience, not just interesting.
5. **Write 3–5 research questions** the post must answer. Make them answerable with sources (e.g. "Which companies are paying for human robot-data work in 2026, and how much have they raised?").
6. **List the key claims the post will probably need,** marked `must-prove` (the post fails without it) or `nice-to-have`.
7. **Set the freshness window** from `policy/source-policy.md` (60 days for P1 news, otherwise none).
8. **Choose the target format:** default is a LinkedIn text post; carousel for step-by-step skill content.

## Output: `runs/<run>/01-brief.md`
```markdown
# Brief: <title>
- Run: <run-id>
- Pillar: P<n> <name>. Why: <one line>
- Audience: <segment>. Why: <one line>
- Angle: <one sentence>
- Target format: <format>
- Freshness window: <e.g. events since YYYY-MM-DD>
- Repeat check: <clear | changed angle because …>

## Research questions
1. …

## Claims to prove
| # | Claim | Priority |
|---|---|---|
| C1 | … | must-prove |

## Audience language to consider
- "<phrase from the language bank>"

## Out of scope
- <what this post will not cover>
```

## Suggesting topics (when no topic is given)
Suggest 5 topics as a table: topic | pillar | audience | why now | likely sources. Balance the pillar mix in `audience-and-pillars.md` against `post-history.md`. Prefer topics tied to a phrase from the language bank (a real worry). Stop and let the user pick.

## Done when
`01-brief.md` exists, has at least one `must-prove` claim, and every research question can be answered by a source.
