# Sources: Terminal-Bench style tasks explained for new evaluators
STATUS: PASS

## Source list
| ID | Title | Publisher | Date | Tier | Relevance | URL | Notes |
|---|---|---|---|---|---|---|---|
| S1 | Terminal-Bench: Benchmarking Agents on Hard, Realistic Tasks in Command Line Interfaces (arXiv 2601.11868) | arXiv (Merrill et al., 85 authors) | 2026-01-17 | A | 5 | https://arxiv.org/abs/2601.11868 | Abstract read in full |
| S2 | Terminal-Bench announcement | tbench.ai | 2025-05-19 | A | 5 | https://www.tbench.ai/news/announcement | Describes the original 2025 release; examples used Terminus agent with GPT 4.1 |
| S3 | terminal-bench-1 repository | GitHub (harbor-framework) | undated (2026 footer) | A | 5 | https://github.com/harbor-framework/terminal-bench-1 | Project's own page; read via fetch tool, quotes as returned |
| S4 | Terminal-Bench 2.0: Raising the bar for AI agent evaluation | Snorkel AI blog | 2025-11-07 | C | 4 | https://snorkel.ai/blog/terminal-bench-2-0-raising-the-bar-for-ai-agent-evaluation/ | Contributor's own blog: attribute ("Snorkel AI says") |
| S5 | HITL School brand file (internal) | HITL School, brand/voice.md | 2026-12 | A (own org) | 3 | n/a (internal) | Only for what HITL School offers |

## Evidence by claim
### C1 (must-prove), Gate: PASS (S2, S3 Tier A)
- S3: "Terminal-Bench is the benchmark for testing AI agents in real terminal environments."
- S2: "Terminal-Bench provides agent developers with tools and data to evaluate their agent's ability to use the terminal."
### C2 (must-prove), Gate: PASS (S3, S2 Tier A)
- S3: "an instruction in English," / "a reference ("oracle") solution that solves the task."
- S3: "a test script to verify if the language model / agent completed the task successfully,"
- S2: "Each task comes with a dedicated Docker environment, human-verified solution, and set of test cases"
- S1: "Each task features a unique environment, human-written solution, and comprehensive tests for verification."
### C3 (must-prove), Gate: PASS (S1 Tier A)
- S1: "a carefully curated hard benchmark composed of 89 tasks in computer terminal environments inspired by problems from real workflows."
- S1: "We show that frontier models and agents score less than 65\% on the benchmark" (posted 17 Jan 2026)
### C4 (nice-to-have), Gate: PASS (S2)
- S2: "Build Linux Kernel with QEMU: Here, Terminus (with GPT 4.1) is asked to build a linux kernel from source." (original 2025 release)
### C5 (nice-to-have), Gate: PASS (S4 Tier C, attributed only)
- S4: "Each task underwent rigorous verification"
- S4: "a joint project between Stanford University and Laude Institute"
### C6 (nice-to-have), internal
- S5: "coding and trajectory tracks first (SWE-Bench Pro, DeepSWE, Terminal-Bench style tasks), with courses and rated practice."

## Extra findings
- F1: S3 invites outside contributions: "Any contributions are welcome, especially new and challenging tasks!"

## Audience-voice material (Tier D, wording only)
- "No one told me specifically what was wrong with my performance" (brand language bank)

## Search log
- Queries run: "Terminal-Bench benchmark AI agents terminal tasks tbench.ai"; "Terminal-Bench arXiv paper ... command line interfaces"
- Opened: S1 (fetch + direct abstract fetch), S2, S3, S4
- Rejected sources: alphaxiv/openreview/researchgate mirrors (duplicates of S1); artificialanalysis.ai Terminal-Bench 2.1/4.0 (not opened); other arXiv follow-ups (not opened, out of scope)
- Fallbacks used: none
