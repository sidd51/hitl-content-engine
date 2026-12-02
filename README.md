# HITL School content engine (v1)

## Quick guide: create and review a post
1. Open **Claude Desktop → Code** (or claude.ai/code).
2. Select the repo **sidd51/hitl-content-engine** (cloud environment).
3. Type: **Make a HITL School post about <your topic>**. No topic in mind? Type **Suggest topics**.
4. Wait a few minutes. Claude finds sources, writes 3 options and fact-checks them.
5. Read the **recommended post** and the **other options** in the chat. Every fact links to its source.
6. Choose in the pick-list: **Approve**, **Use option A/B/C**, or **Reject**. Or type your edits (e.g. "use B but make it shorter").
7. Copy the final post and post it yourself. Claude never posts.

Your edits and choices are saved automatically and used for the next post.
Full claim-by-claim check for any run: `runs/<date-topic>/04-review-packet.md`.

A workflow of Claude Skills that finds reliable sources on a topic, turns them into post options, fact-checks them, and hands one post to a human reviewer with every claim linked to its source. Reviewer edits are saved as rules that improve the next post.

## Daily automation (Pro-friendly)
- **Content Board** (Google Sheet, see `config/board.md`) is the manager's control panel: pick an option, add edits, tick platforms and slides, approve.
- **morning-run** (weekdays): drafts today's Calendar slot, adds 3 checked options to the Board.
- **evening-run** (daily): reads the Board and does what the manager chose: platform versions (`platform-adapter`), Google Slides (`slide-designer`), learning (`feedback-learner`).
- **content-planner**: keeps 2 weeks planned with a balanced pillar mix.
- Default model is Sonnet (`.claude/settings.json`) to fit the Pro plan. Posting stays manual for now.

## How it works

```
topic ─► ① topic-brief ─► ② source-scout ─► ③ post-drafter ─► ④ post-verifier ─► HUMAN REVIEW ─► ⑤ feedback-learner
            01-brief.md      02-sources.md      03-drafts.md       04-review-packet.md   05-final.md     rules.md, post-history.md
                               │ gate: enough evidence?               │ gate: all claims supported?            │
                               └─ widen → narrow → switch → STOP      └─ fix once → else disqualify            └─ feeds ①③④ next time
⑥ hitl-post runs ①→④ and stops at any failed gate.
```

| Skill | Responsible for | Not responsible for |
|---|---|---|
| ① topic-brief | Pillar, audience, angle, research questions, claims to prove; topic suggestions | Searching, writing |
| ② source-scout | Finding, reading and grading sources; verbatim evidence per claim; the evidence gate | Writing, opinions |
| ③ post-drafter | 3 different post options from the same evidence, each fact tagged [S#] | New facts, choosing the winner |
| ④ post-verifier | Claim-by-claim fact check, brand and rule checks, one fix round, scoring, choosing, the review packet | Adding facts |
| ⑤ feedback-learner | Turning reviewer edits into scoped rules; post history | Rewriting posts |
| ⑥ hitl-post | Running ①–④ in order and enforcing gates | The steps themselves |

## Shared files (one source of truth for every skill)
| File | Purpose | Edited by |
|---|---|---|
| `brand/voice.md` | Who we are, voice, hard rules, formats, CTAs | Humans |
| `brand/audience-and-pillars.md` | Audience segments, real audience phrases, 4 content pillars | Humans |
| `policy/source-policy.md` | Credibility tiers A–D, freshness, relevance, the evidence gate, what to do when evidence is thin | Humans |
| `feedback/rules.md` | Rules learned from reviewer edits (Candidate → Active) | feedback-learner |
| `feedback/post-history.md` | What we've posted (prevents repeats) | feedback-learner |
| `templates/review-packet.md` | The exact format the reviewer receives | Humans |

## Key design decisions
- **One job per skill.** Short, focused instructions are followed more reliably, each step can be tested on its own, and the verifier never checks its own writing.
- **Files as contracts.** Each step writes one file in a fixed format that the next step reads. Every post can be traced back to the exact quotes behind it.
- **Gates, not hope.** A run stops when evidence is weak. A missed post is better than a wrong one.
- **Variety by design.** The same evidence becomes 3 options with different angles (news hook / skill breakdown / audience voice). A weighted rubric with accuracy as a hard gate picks one.
- **Learning from edits.** Each edit becomes a checkable, scoped rule. A rule becomes Active after it's seen twice (or when the reviewer says "always").

## Run it
1. Open this folder in Claude Code.
2. "Make a HITL School post about <topic>". Or "suggest topics" to get 5 ideas.
3. Review `runs/<run>/04-review-packet.md`. Save your final version as `05-final.md`, with any notes under `## Reviewer notes`.
4. "Learn from the edits in <run>".

Cost: only the Claude plan. No other services. Nothing is published automatically.

## Roadmap (v2)
- Weekly scheduled run that suggests topics and drafts the top one
- Review packet delivered as a Google Doc; approval via a doc comment
- Publish approved posts via Buffer or the LinkedIn API
- Carousel image generation from the slide outline
- Measure engagement per post and feed it into the scoring weights
