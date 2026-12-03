# Sources: How action labelling works in robot video
STATUS: PASS

Note: pages were opened with WebFetch; quotes below are the text returned for each page (the fetch tool extracts passages). Pages were read in part (first ~100k characters).

## Source list
| ID | Title | Publisher | Date | Tier | Relevance | URL | Notes |
|---|---|---|---|---|---|---|---|
| S1 | HumanCOIN: A 12,500-Hour Dataset for Human Intent in Egocentric Manipulation | arXiv 2611.26434 | 2026-11-19 | A | 5 | https://arxiv.org/html/2611.26434 | Preprint by dataset authors describing their own pipeline |
| S2 | Rescaling Egocentric Vision (EPIC-KITCHENS-100) | arXiv 2006.13256 | 2020-06-23 | A | 4 | https://arxiv.org/html/2006.13256v1 | Dataset authors; 2020, explainer so freshness not required |
| S3 | SPARC: Reliable Spatial Annotations from Robot Demonstrations at Scale | arXiv 2606.13497 | 2026-10-14 (v2) | A | 3 | https://arxiv.org/html/2606.13497 | Automated pipeline (no human labelling); robot demos |

## Evidence by claim
### C1: step label carries description, verb, hand, objects (must-prove), Gate: PASS (S1 Tier A)
- S1: "each step carries a short description, a task verb, the hand that executed it, and the objects it touched."

### C2: model proposes, human confirms (must-prove), Gate: PASS (S1 Tier A)
- S1: "frames and the available annotation are passed to a VLM, which proposes episode boundaries and step segments."
- S1: "a human reviewer confirms or adjusts every boundary before release."

### C3: start/end times (nice-to-have), Gate: PASS (S2 Tier A)
- S2: "We built an AMT interface for labelling start/end times of action segments."
- S2: "EPIC-KITCHENS-100 contains 89,979 segments of fine-grained actions annotated from 700 long videos."
- S2: "Annotators start from this rough-time stamp and annotate the start/end time."

### C4: gripper phases (nice-to-have), Gate: PASS (S3 Tier A)
- S3: "SPARC decomposes τ into short object-centric segments."
- S3: "we extract maximal closed-gripper intervals"
- S3 says the pipeline runs without human review (per page summary; not quoted verbatim, so NOT used as a claim).

## Extra findings
- S1: "The corpus comprises 12,500 hours across 38 scene classes, collected at 6 sites."

## Audience-voice material (Tier D)
- Language bank only (brand/audience-and-pillars.md)

## Search log
- Queries run: action segmentation egocentric annotation; Ego4D/EPIC narration segments; robot demonstration subtask segmentation
- Rejected sources: GazeVLA (arxiv 2604.22615): PDF text unreadable, UNREAD; Hugging Face egocentric-10k-actions: not opened; Ego4D paper: not found
- Fallbacks used: none
