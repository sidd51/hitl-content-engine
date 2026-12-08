# Sources: What a good preference rating looks like in RLHF tasks
STATUS: PASS
Gate (P2: ≥2 usable sources; each key claim Tier A or attributed): C1 Tier A (S1, S3); C2 Tier C only, so must be attributed to Hugging Face; C3, C4 Tier A (S3, S4).

## Source list
| ID | Title | Publisher | Date | Tier | Relevance | URL | Notes |
|---|---|---|---|---|---|---|---|
| S1 | Training language models to follow instructions with human feedback | arXiv (Ouyang et al.) | 2022-03-04 | A | 3 | https://arxiv.org/abs/2203.02155 | Abstract read. Background only; not used in posts |
| S2 | Illustrating Reinforcement Learning from Human Feedback (RLHF) | Hugging Face blog | 2022-12-09 | C | 4 | https://huggingface.co/blog/rlhf | Company blog; explanation only, attribute |
| S3 | Llama 2: Open Foundation and Fine-Tuned Chat Models | arXiv | 2023 (arXiv ID 2307.09288; exact date not read) | A | 5 | https://arxiv.org/abs/2307.09288 | Section 3.2 read via ar5iv mirror https://ar5iv.labs.arxiv.org/html/2307.09288 |
| S4 | HelpSteer2-Preference: Complementing Ratings with Preferences | arXiv (Wang et al.) | 2024-10-02 (version v1) | A | 5 | https://arxiv.org/abs/2410.01257 | Section 2 read at https://arxiv.org/html/2410.01257v1. Remaining 21k characters unread |

## Evidence by claim
### C1: Raters compare model outputs; data trains models (must-prove). Gate: PASS (S3 Tier A)
- S3: "then choose between two sampled model responses, based on provided criteria."
- S1: "We then collect a dataset of rankings of model outputs."
- S2: "Human annotators are used to rank the generated text outputs from the LM."
### C2: Comparisons used because scores are noisy (must-prove). Gate: PASS only as attributed to S2 (Tier C)
- S2: "The differing values of humans cause these scores to be uncalibrated and noisy."
- S2: "Instead, rankings are used to compare the outputs of multiple models and create a much better regularized dataset."
- S2: "human annotators can often disagree, adding a substantial potential variance to the training data without ground truth."
### C3: Strength and justification. Gate: PASS (S3, S4 Tier A)
- S3: "either their choice is significantly better, better, slightly better, or negligibly better/ unsure."
- S4: "they choose between 7 preference options, each associated with a preference score"
- S4: "as well as a justification for their preference"
- S4: "annotate each response on a Likert-5 scale along several dimensions (helpfulness, correctness and coherence, complexity and verbosity)"
- S4: "was asked to distribute each task to 3-5 annotators" (the data vendor was asked)
### C4: Separate dimensions. Gate: PASS (S3)
- S3: "For our collection of preference annotations, we focus on helpfulness and safety."
- S3: "Separating the two allows us to apply specific guidelines to each"
- S3: "We chose a binary comparison protocol over other schemes, mainly because it enables us to maximize the diversity of collected prompts."

## Extra findings
- None used.

## Audience-voice material (Tier D, wording only)
- "No one told me specifically what was wrong with my performance" (language bank)

## Search log
- Queries: RLHF preference ranking annotation guidelines; InstructGPT labeler ranking; Hugging Face RLHF ranking blog
- Opened: S1, S2, S3 (ar5iv; direct PDF exceeded size limit), S4. Search snippets not used as evidence.
- Rejected: other search hits not opened (not used)
- Fallbacks used: none. Freshness: P2 explainer, no limit. Posts avoid statistics except the S4 process number, with year given.
