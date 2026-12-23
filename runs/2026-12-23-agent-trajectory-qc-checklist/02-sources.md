# Sources: How to review an AI agent's steps: a trajectory QC checklist
STATUS: PASS

## Source list
| ID | Title | Publisher | Date | Tier | Relevance | URL | Notes |
|---|---|---|---|---|---|---|---|
| S1 | LLM Evaluation Framework: Trajectories vs. Outputs | LangChain | 2026-04-08 | C | 5 | https://www.langchain.com/resources/llm-evaluation-framework | Vendor blog: attribute ("LangChain says"). Definitions only |
| S2 | Beyond the Final Answer: Evaluating the Reasoning Trajectories of Tool-Augmented Agents (arXiv 2510.02837) | arXiv (Kim et al.) | 2025-10-03 (v3 2026-05-25) | A | 5 | https://arxiv.org/abs/2510.02837 | Abstract read |
| S3 | What Is Your Agent's GPA? (arXiv 2510.08847) | arXiv (Jia et al.) | 2025-10-09 (v2 2026-03-27) | A | 4 | https://arxiv.org/abs/2510.08847 | Abstract read |
| S4 | AgentLens: Production-Assessed Trajectory Reviews for Coding Agent Evaluation (arXiv 2607.06624) | arXiv (Podivilov et al.) | 2026-07-07 | A | 4 | https://arxiv.org/abs/2607.06624 | Abstract read |
| S5 | HITL School brand file (internal) | HITL School, brand/voice.md | 2026-12 | A (own org) | 3 | n/a | What HITL School offers |

## Evidence by claim
### C1 (must-prove), Gate: PASS (S2 Tier A; S1 Tier C attributed)
- S2: "evaluation remains limited to answer matching, neglecting critical trajectory aspects."
- S1: "Evaluating only final outputs misses critical failures in AI agents that make dozens of internal decisions"
- S1: "The final 'refund processed' output looks the same whether or not the identity step happened"
### C2 (must-prove), Gate: PASS (S2 Tier A)
- S2: trajectory evaluation should cover aspects such as "efficiency, hallucination, and adaptivity." (S2 introduces TRACE, a reference-free framework)
### C3 (nice-to-have), Gate: PASS (S3 Tier A)
- S3: "critical agent failures emerge at the intersections of setting goals, devising plans, and executing actions."
- S3: framework "localizes errors to enable targeted debugging (86% of human-annotated errors)."
### C4 (nice-to-have), Gate: PASS (S4 Tier A)
- S4: "Most code-agent benchmarks reduce a run to a single bit -- did the task pass?"
### C5 internal
- S5: "practice timed lab-style tasks (RLHF, SFT, QC, trajectory review), get rated"; "Early Birds sign-up is open."

## Extra findings
- none

## Audience-voice material (Tier D, wording only)
- "No one told me specifically what was wrong with my performance" (brand language bank)

## Search log
- Queries run: "agent trajectory evaluation step-level review process errors tool calls arXiv"; "evaluating AI agent trajectories: checking each step, tool use, final outcome vs process"
- Opened (fetched): S1, S2, S3, S4. Search-result-only, not used: AgentProcessBench, DataCamp, 2605.14865, 2607.12747 (not opened)
- Rejected: pitfall categories attributed to AgentLens in search snippet (abstract does not say it); GPA metric names Plan Quality/Plan Adherence (abstract doesn't define them)
- Fallbacks used: none
