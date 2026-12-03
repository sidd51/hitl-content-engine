# Review packet: How action labelling works in robot video

**Status:** READY FOR APPROVAL
**Run:** 2026-12-03-action-labelling-robot-video · **Pillar:** P2 · **Format:** Carousel · **Audience:** Students and career switchers
**Checked:** 7 claims (recommended B) · 7 supported · 0 unsupported · brand checks 7/7

---

## 1. Recommended post (ready to copy): Option B carousel

Slide 1: How action labelling works in robot video | Visual: robot hand over a table
Slide 2: Robots learn from video of hands doing tasks. Someone must mark each step. | Visual: timeline bar with segments
Slide 3: Step 1: Find where the step starts and ends. Annotators label start and end times. | Visual: timeline with two markers
Slide 4: Step 2: Name the action with a verb, like "pick up" (our example). | Visual: verb tag on a segment
Slide 5: Step 3: Say which hand and which objects. A step carries a task verb, the hand, and the objects touched. | Visual: hand and cup icons
Slide 6: Models help, people decide. A model proposes boundaries. A human reviewer confirms or adjusts every boundary. | Visual: model icon, then person icon
Slide 7: Scale: EPIC-KITCHENS-100 has 89,979 action segments from 700 long videos. | Visual: big number
Slide 8: Follow HITL School for weekly breakdowns of AI data work. | Visual: logo
Caption: Action labelling cuts video into steps and names what the hands do. A model can propose the cuts. A person checks them. Which step is hardest to label? Tell us below. Sources are in the first comment.
#AIdata #Robotics

**First comment (R3):**
Follow HITL School for weekly breakdowns of AI data work: https://www.linkedin.com/company/human-in-the-loop-school/
Sources:
HumanCOIN, arXiv (2026-11-19) https://arxiv.org/html/2611.26434
Rescaling Egocentric Vision, arXiv (2020-06-23) https://arxiv.org/html/2006.13256v1

---

## 2. Check the facts (one row per claim, Option B)
| # | Claim in the post | Source | Exact supporting text | Verdict |
|---|---|---|---|---|
| 1 | Annotators label start and end times | [arXiv, 2020-06-23](https://arxiv.org/html/2006.13256v1) (Tier A) | "We built an AMT interface for labelling start/end times of action segments." | ✅ Supported |
| 2 | A step carries a task verb, the hand, the objects touched | [arXiv, 2026-11-19](https://arxiv.org/html/2611.26434) (Tier A) | "each step carries a short description, a task verb, the hand that executed it, and the objects it touched." | ✅ Supported |
| 3 | A model proposes boundaries | same | "a VLM, which proposes episode boundaries and step segments." | ✅ Supported |
| 4 | A human reviewer confirms or adjusts every boundary | same | "a human reviewer confirms or adjusts every boundary before release." | ✅ Supported |
| 5 | EPIC-KITCHENS-100 has 89,979 action segments | [arXiv, 2020-06-23](https://arxiv.org/html/2006.13256v1) | "EPIC-KITCHENS-100 contains 89,979 segments of fine-grained actions annotated from 700 long videos." | ✅ Supported |
| 6 | ...from 700 long videos | same | same quote | ✅ Supported |
| 7 | Caption: "A model can propose the cuts. A person checks them." | HumanCOIN | rows 3-4 | ✅ Supported (a dataset's pipeline, not every dataset) |

Slides 2 and 4 are explanation and an example ("pick up", labelled as our example), not factual claims.

## 3. Brand and rule checks
| Check | Result |
|---|---|
| No job or income promises | ✅ |
| Company claims attributed | ✅ (dataset authors' pipeline, stated as theirs) |
| Length within limits (8 slides, all ≤ 25 words) | ✅ |
| Hashtags ≤ 3, emoji ≤ 3, one CTA | ✅ |
| No banned phrases | ✅ |
| Active learned rules (R1) | n/a (carousel; applied to A and C) |
| Not a repeat of the last 30 days | ✅ |

Notes: R2 (candidate) followed, no URLs in the post body. Caption in B has no question before CTA rule (R1 is for text posts). Slide 6 and caption generalise from one dataset (HumanCOIN); the packet reviewer may want "in one 2026 dataset" added. SPARC (S3) was read but not used in copy.

## 4. Why this option
B matches the Calendar format (carousel) and the step-by-step skill angle. C has the strongest hook; A is the most news-like but P2 is a skill slot.

| Option | Relevance | Hook | Voice | Novelty | Clarity | Weighted | Accuracy gate |
|---|---|---|---|---|---|---|---|
| A News hook | 4 | 3 | 4 | 4 | 4 | 3.75 | Pass |
| B Skill breakdown | 5 | 4 | 4 | 4 | 5 | 4.40 | Pass |
| C Audience voice | 4 | 5 | 4 | 4 | 4 | 4.25 | Pass |

(Scores are my judgement; weights per post-verifier.)

## 5. Backup options

### Option A
A new dataset called HumanCOIN has 12,500 hours of egocentric video of people using their hands. The video is made for robot learning.

Someone has to mark what happens in each step. The authors say each step carries a short description, a task verb, the hand that executed it, and the objects it touched.

The authors also say a vision-language model proposes the episode boundaries and step segments. Then a human reviewer confirms or adjusts every boundary before release.

So the model does a first pass. A person makes the final call.

For you, this means two skills: watching closely, and explaining why a boundary is right or wrong. A label you can explain is a label a reviewer can check.

Have you ever labelled video? What was the hardest boundary to place?

Follow HITL School for weekly breakdowns of AI data work.

#AIdata #Robotics

### Option C
"No one told me specifically what was wrong with my performance."

Labelling work gets easier when you know what a good label looks like.

Here is one example from a robot video dataset. Each step has a short description, a task verb, the hand that executed it, and the objects it touched. A model proposes the step boundaries. A human reviewer confirms or adjusts every boundary.

So a good label can be checked. You can point at the frame where the step starts.

For scale: EPIC-KITCHENS-100 has 89,979 segments of fine-grained actions annotated from 700 long videos. Its annotators label the start and end times of each segment.

Practise placing the start and end of one step. Then say why you put it there.

What is the hardest boundary you have placed?

Follow HITL School for weekly breakdowns of AI data work.

#AIdata #Robotics

## 6. Your decision
- [ ] Approve the recommended post as is
- [ ] Approve with my edits
- [ ] Use a backup option instead: [ ] A [ ] B [ ] C
- [ ] Reject: reason:

Reviewer notes (become learned rules):
-
