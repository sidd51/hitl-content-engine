# Review packet: What a good preference rating looks like in RLHF tasks

**Status:** READY FOR APPROVAL
**Run:** 2026-12-08-rlhf-preference-rating · **Pillar:** P2 · **Format:** LinkedIn text post · **Audience:** Students and career switchers
**Checked:** all claims in 3 options · all supported after fixes · 0 unsupported · brand checks 7/7 (recommended option B)

---

## 1. Recommended post (Option B, ready to copy)

A good preference rating has three parts: scores, a choice and a reason.

A 2024 paper called HelpSteer2-Preference shows the task in detail.

First, annotators rate each response on a five-point scale. The dimensions are "helpfulness, correctness and coherence, complexity and verbosity."

Then they choose between 7 preference options. Each option has a preference score.

They also write a justification for their preference.

The paper says the data vendor was asked to give each task to 3-5 annotators. So your rating is one of several. Clear reasons make it easier to compare yours with the others.

How to practise:
- Rate each answer alone first. Then compare them.
- Write your reason in one sentence. If you cannot, look again.
- Check correctness, not only style. Longer is not always better.

Do you write a reason when you rate, or only a score?

Join the Early Birds list on hitlschool.ai (link in the first comment).

#RLHF #AIDataWork

**First comment (R3):**
Join the Early Birds list: https://hitlschool.ai
Sources:
- arXiv, HelpSteer2-Preference (Oct 2024) https://arxiv.org/abs/2410.01257

---

## 2. Check the facts (Option B)
| # | Claim in the post | Source | Exact supporting text | Verdict |
|---|---|---|---|---|
| 1 | A 2024 paper called HelpSteer2-Preference | [arXiv, 2 Oct 2024](https://arxiv.org/html/2410.01257v1) (Tier A) | Title "HelpSteer2-Preference: Complementing Ratings with Preferences"; page lists arXiv:2410.01257v1, 02 Oct 2024 | ✅ Supported |
| 2 | Annotators rate each response on a five-point scale | same | "annotate each response on a Likert-5 scale along several dimensions" | ✅ Supported |
| 3 | Dimensions: helpfulness, correctness and coherence, complexity and verbosity | same | "(helpfulness, correctness and coherence, complexity and verbosity)" | ✅ Supported |
| 4 | Then choose between 7 preference options, each with a preference score | same | "they choose between 7 preference options, each associated with a preference score" | ✅ Supported |
| 5 | They also write a justification | same | "as well as a justification for their preference" | ✅ Supported |
| 6 | Data vendor was asked to give each task to 3-5 annotators | same | "was asked to distribute each task to 3-5 annotators" | ✅ Supported (the "vendor" wording comes from the surrounding text; the reviewer should confirm in Section 2 of the paper) |

## 3. Brand and rule checks
| Check | Result |
|---|---|
| No job or income promises | ✅ |
| Company claims attributed | ✅ |
| Length within limits (155 words) | ✅ |
| Hashtags ≤ 3, emoji ≤ 3, one CTA | ✅ |
| No banned phrases | ✅ |
| Active learned rules (R1 question before CTA) | ✅ |
| Candidate rules R2 (no URL in body), R3 (first comment) | ✅ |
| Not a repeat of the last 30 days | ✅ |

## 4. Why this option
B and C tie at 4.40. B wins the tie because all its facts rest on one Tier A source; C leans on a Tier C blog (Hugging Face) for its key claim. A scores 4.15.

| Option | Relevance | Hook | Voice | Novelty | Clarity | Weighted | Accuracy gate |
|---|---|---|---|---|---|---|---|
| A News hook | 4 | 4 | 4 | 5 | 4 | 4.15 | Pass (after 1 fix) |
| B Skill breakdown | 5 | 3 | 5 | 5 | 4 | 4.40 | Pass |
| C Audience voice | 4 | 5 | 4 | 5 | 4 | 4.40 | Pass (after 1 fix) |

## 5. Backup options
### Option A
The Llama 2 paper describes a simple rating task. Annotators "choose between two sampled model responses, based on provided criteria."

That last part matters. You judge by the criteria you were given. Not by your own taste.

There is a second step. The annotator also says how strong the preference is: "significantly better, better, slightly better, or negligibly better/ unsure."

The same paper collected helpfulness and safety separately. It says this "allows us to apply specific guidelines to each."

So a good rating has three parts:
1. Pick a winner.
2. Say how big the gap is.
3. Use the guidelines for that criterion.

"Negligibly better/ unsure" is an honest answer when two responses are close.

When did you last have to choose between two answers that were almost the same?

Join the Early Birds list on hitlschool.ai (link in the first comment).

#RLHF #AIDataWork

Sources: Llama 2 paper https://arxiv.org/abs/2307.09288 (Tier A; Section 3.2 read via https://ar5iv.labs.arxiv.org/html/2307.09288)

### Option C
"No one told me specifically what was wrong with my performance."

If you rate AI answers, you may know this feeling.

One reason ratings are hard: people score things differently. Hugging Face says human scores can be "uncalibrated and noisy." It also says annotators "can often disagree."

So labs often ask for comparisons. Hugging Face says rankings are used "to compare the outputs of multiple models and create a much better regularized dataset."

The Llama 2 paper describes the task this way: annotators "choose between two sampled model responses, based on provided criteria."

What this means for you:
- Learn the criteria before you rate.
- Choose a winner, then say how big the gap is.
- Write a short reason you could defend.

Good ratings are consistent, not clever.

What feedback would help you rate better?

Join our Discord (link in the first comment).

#RLHF #AIDataWork

Sources: Hugging Face blog, 9 Dec 2022 https://huggingface.co/blog/rlhf (Tier C, attributed in text); Llama 2 paper https://arxiv.org/abs/2307.09288

## 6. Your decision
- [ ] Approve the recommended post as is
- [ ] Approve with my edits (edit section 1)
- [ ] Use a backup option instead: [ ] A [ ] B [ ] C (edit it if you like)
- [ ] Reject: reason:

Reviewer notes (become learned rules):
-
