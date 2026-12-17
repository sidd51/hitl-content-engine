# Review packet: Terminal-Bench style tasks explained for new evaluators

**Status:** READY FOR APPROVAL
**Run:** 2026-12-17-terminal-bench-tasks-explained · **Pillar:** P2 · **Format:** LinkedIn text post · **Audience:** Students and career switchers
**Checked:** 14 claims across 3 options · 14 supported · 0 unsupported (2 sentences fixed in fix round) · brand checks 7/7 for each option

---

## 1. Recommended post (ready to copy) - Option C

"No one told me specifically what was wrong with my performance."

That is a hard place to be. Clear checks help.

In Terminal-Bench, every task includes a test script that checks if the agent completed it. The pass or fail check is part of the task itself.

That is a good habit for evaluators too. When you review work, say what failed and why.

The benchmark is a joint project of Stanford University and Laude Institute, according to Snorkel AI. Version 2.0 has 89 tasks drawn from real workflows. Its authors say frontier models and agents score under 65%.

Hard tasks with clear checks are a good place to practise. Start with the instruction. Then find the test. Then ask: what would a pass look like?

What kind of feedback helped you most when you were learning?

Join the Early Birds list. Link in the first comment.

#AIevaluation #HumanInTheLoop

**First comment (R3):**
Join the Early Birds list: https://hitlschool.ai
Sources: Terminal-Bench paper, arXiv (17 Jan 2026) https://arxiv.org/abs/2601.11868 · Terminal-Bench on GitHub https://github.com/harbor-framework/terminal-bench-1

---

## 2. Check the facts (recommended post, one row per claim)
| # | Claim in the post | Source | Exact supporting text | Verdict |
|---|---|---|---|---|
| 1 | Terminal-Bench tests AI agents in real terminal environments | [GitHub, terminal-bench-1](https://github.com/harbor-framework/terminal-bench-1) (Tier A) | "Terminal-Bench is the benchmark for testing AI agents in real terminal environments." | ✅ Supported |
| 2 | Version 2.0 has 89 tasks drawn from real workflows | [arXiv 2601.11868, 17 Jan 2026](https://arxiv.org/abs/2601.11868) (Tier A) | "composed of 89 tasks in computer terminal environments inspired by problems from real workflows" | ✅ Supported |
| 3 | Its authors say frontier models and agents score under 65% | [arXiv 2601.11868](https://arxiv.org/abs/2601.11868) (Tier A) | "We show that frontier models and agents score less than 65% on the benchmark" | ✅ Supported (attributed, 2026 paper) |
| 4 | Every task includes a test script that checks if the agent completed it | [GitHub, terminal-bench-1](https://github.com/harbor-framework/terminal-bench-1) (Tier A) | "a test script to verify if the language model / agent completed the task successfully," | ✅ Supported |
| 5 | Joint project of Stanford University and Laude Institute, according to Snorkel AI | [Snorkel AI, 7 Nov 2025](https://snorkel.ai/blog/terminal-bench-2-0-raising-the-bar-for-ai-agent-evaluation/) (Tier C, attributed) | "a joint project between Stanford University and Laude Institute" | ✅ Supported (attributed) |

## 3. Brand and rule checks
| Check | Result |
|---|---|
| No job or income promises | ✅ |
| Company claims attributed | ✅ |
| Length within limits (149 words) | ✅ |
| Hashtags ≤ 3, emoji ≤ 3, one CTA | ✅ (2 hashtags, 0 emoji) |
| No banned phrases | ✅ |
| Active learned rules (R1; R2/R3 candidates followed) | ✅ |
| Not a repeat of the last 30 days | ✅ |

## 4. Why this option
C wins on hook (opens with a language-bank phrase) and novelty; B is very close and the most practical; A is the plainest. Note: S3 (GitHub) is the project's own page; the 65% figure is from the January 2026 paper and is attributed.

| Option | Relevance | Hook | Voice | Novelty | Clarity | Weighted | Accuracy gate |
|---|---|---|---|---|---|---|---|
| A News hook | 4 | 4 | 4 | 3 | 4 | 3.85 | Pass |
| B Skill breakdown | 5 | 3 | 5 | 4 | 5 | 4.35 | Pass |
| C Audience voice | 4 | 5 | 4 | 5 | 4 | 4.40 | Pass |

## 5. Backup options

### Option A
Frontier AI agents score under 65% on Terminal-Bench 2.0, the paper's authors report.

Terminal-Bench tests AI agents in real terminal environments. Version 2.0 has 89 tasks inspired by problems from real workflows.

What is inside one task? According to the project's GitHub page: an instruction in English, a reference solution, and a test script that checks if the agent finished the job. Each task also has its own environment.

Snorkel AI, a contributor, says each task underwent rigorous verification.

For a new evaluator, the lesson is simple. The question is not "does the answer sound right?" It is "did the commands really work?"

Have you ever checked a result by running it yourself?

Join the Early Birds list. Link in the first comment.

#AIevaluation #HumanInTheLoop

### Option B
A Terminal-Bench style task has four parts. Learn them and you can review agent work with confidence.

1. An instruction in English.
2. A sandbox environment. Each task has its own.
3. A reference solution that solves the task.
4. A test script that checks if the agent completed it.

One example task asks an agent to build a Linux kernel from source. You do not need to be a kernel expert to start. You need to read the instruction closely, run the steps, and read the test result.

How to practise: read the instruction twice. Write down what "done" means. Then compare the agent's commands with the reference solution.

HITL School's coding and trajectory tracks include Terminal-Bench style tasks, with courses and rated practice.

What part of a task is hardest for you to judge?

Join the Early Birds list. Link in the first comment.

#AIevaluation #HumanInTheLoop

## 6. Your decision
- [ ] Approve the recommended post as is
- [ ] Approve with my edits (edit section 1)
- [ ] Use a backup option instead: [ ] A [ ] B [ ] C (edit it if you like)
- [ ] Reject: reason:

Reviewer notes (become learned rules):
-
