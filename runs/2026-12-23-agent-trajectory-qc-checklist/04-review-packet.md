# Review packet: How to review an AI agent's steps (trajectory QC checklist)

**Status:** READY FOR APPROVAL
**Run:** 2026-12-23-agent-trajectory-qc-checklist · **Pillar:** P2 · **Format:** Carousel (LinkedIn) · **Audience:** Specialists and career switchers
**Checked:** 8 claims (Option B incl. caption and CTA) · 8 supported · 0 unsupported · brand checks 7/7

---

## 1. Recommended post (ready to copy): Option B

Slide 1: Right answer, wrong steps? A 5-check way to review an AI agent.
Slide 2: LangChain says checking only final outputs misses failures in agents that make dozens of internal decisions.
Slide 3: Check 1, Goal. Write the user's goal in one sentence. Judge every step against it.
Slide 4: Check 2, Plan. Does the agent's plan fit the goal? Do its actions follow the plan?
Slide 5: Check 3, Tools. Right tool? Right input? Did the agent read the tool's result correctly?
Slide 6: Check 4, Efficiency. Look for repeated or needless steps. Researchers say trajectories should be judged on efficiency, hallucination and adaptivity.
Slide 7: Check 5, Honesty. Flag any claim the tools did not return. Then check the result against the goal.
Slide 8: Practise trajectory review on timed tasks. Join the Early Birds list. Link in the first comment.

Caption: A pass/fail score hides the path. One paper says most code-agent benchmarks reduce a run to "a single bit". Which check do you use most? Join the Early Birds list (link in the first comment).
Hashtags: #AIAgents #TrajectoryReview


**First comment (R3):**
Join the Early Birds list: https://hitlschool.ai
Sources:
- LangChain (8 Apr 2026) https://www.langchain.com/resources/llm-evaluation-framework
- arXiv 2510.02837, Beyond the Final Answer https://arxiv.org/abs/2510.02837
- arXiv 2607.06624, AgentLens (Jul 2026) https://arxiv.org/abs/2607.06624

---

## 2. Check the facts
| # | Claim | Source | Exact supporting text | Verdict |
|---|---|---|---|---|
| 1 | LangChain says final-output-only checks miss failures in agents with dozens of decisions | [LangChain, 8 Apr 2026](https://www.langchain.com/resources/llm-evaluation-framework) (Tier C, attributed) | "Evaluating only final outputs misses critical failures in AI agents that make dozens of internal decisions" | ✅ Supported |
| 2 | Trajectories should be judged on efficiency, hallucination, adaptivity | [arXiv 2510.02837](https://arxiv.org/abs/2510.02837) (Tier A) | "efficiency, hallucination, and adaptivity" (aspects trajectory evaluation should cover) | ✅ Supported |
| 3 | Most code-agent benchmarks reduce a run to "a single bit" | [arXiv 2607.06624, 7 Jul 2026](https://arxiv.org/abs/2607.06624) (Tier A) | "Most code-agent benchmarks reduce a run to a single bit -- did the task pass?" | ✅ Supported |
| 4 | Early Birds list is open; timed trajectory-review practice | HITL School brand/voice.md (internal) | "practice timed lab-style tasks (RLHF, SFT, QC, trajectory review)"; "Early Birds sign-up is open." | ✅ Supported |

Checks 1-5 on slides 3-7 are reviewer advice (opinion), not factual claims.

## 3. Brand and rule checks
| Check | Result |
|---|---|
| No job or income promises | ✅ |
| Company claims attributed | ✅ |
| Length within limits (8 slides, each ≤ 25 words) | ✅ |
| Hashtags ≤ 3, emoji ≤ 3, one CTA | ✅ |
| No banned phrases | ✅ |
| Active learned rules (R1 applies to text posts; R2/R3 followed) | ✅ |
| Not a repeat of the last 30 days | ✅ |

## 4. Why this option
B matches the calendar format (carousel) and gives a usable checklist. Option C has the strongest emotional hook; A is the weakest hook.

| Option | Relevance | Hook | Voice | Novelty | Clarity | Weighted | Accuracy gate |
|---|---|---|---|---|---|---|---|
| A News hook | 4 | 3 | 4 | 3 | 5 | 3.75 | pass |
| B Skill breakdown | 5 | 4 | 5 | 4 | 5 | 4.60 | pass |
| C Audience voice | 5 | 4 | 4 | 4 | 4 | 4.30 | pass |

## 5. Backup options
## Option A: News hook (LinkedIn text post)
Alt hooks: 1) A right answer can hide wrong steps. 2) Do you check the steps or only the answer?

Checking only the final answer misses failures in AI agents. LangChain says this about agents that make "dozens of internal decisions."

Researchers say the same. A 2025 arXiv paper says evaluation "remains limited to answer matching." It argues trajectories should also be judged on efficiency, hallucination and adaptivity.

A matching answer can look perfect. The path to it can still be wrong.

For a reviewer, that means reading the steps, not only the result.

Start with three questions:
1. What was the goal?
2. Did each tool call fit the goal?
3. Did the agent say anything its tools did not return?

This is the core of trajectory review work.

Which of these questions do you already ask?

Follow HITL School for weekly breakdowns of AI data work.
CTA: Follow. Hashtags: #AIAgents #TrajectoryReview. Sources used: S1, S2


## Option C: Audience voice (LinkedIn text post)
Alt hooks: 1) Feedback that names the step. 2) "What was wrong?" needs a step number.

"No one told me specifically what was wrong with my performance."

Good review feedback points to a step. Not only "the agent failed."

Researchers are building ways to do this. One framework "localizes errors to enable targeted debugging (86% of human-annotated errors)." The authors say failures emerge "at the intersections of setting goals, devising plans, and executing actions."

When you review an agent, name the step:
- Goal: was it understood?
- Plan: did it make sense?
- Action: was the tool call right?

A note like "step 4 used the wrong input" is something a person can act on. Precise notes help the next reviewer and the next version of the agent.

How specific are the notes you write or receive?

Join the Early Birds list on HITL School. Link in the first comment.
CTA: Early Birds. Hashtags: #AIAgents #QualityControl. Sources used: S3


## 6. Your decision
- [ ] Approve the recommended post as is
- [ ] Approve with my edits (edit section 1)
- [ ] Use a backup option instead: [ ] A [ ] B [ ] C
- [ ] Reject: reason:

Reviewer notes (become learned rules):
-
