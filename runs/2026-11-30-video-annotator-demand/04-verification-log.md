# Verification log: The growing need for video annotators
Run: 2026-11-30-video-annotator-demand · Sources STATUS: NARROWED · Verifier: post-verifier (one fix round)

## Step 1: Claim check

### Option A (news hook)
| # | Claim | Tag | Verdict | Note / fix |
|---|---|---|---|---|
| A1 | "1 million hours of video in one month" (hook) | S1 | Partly → fixed | Source says "more than 1 million hours". Fixed to "More than 1 million hours of video in one month." |
| A2 | Memories.ai says contributors recorded it in first month of beta; Fortune, 10 Nov | S1, S2 | Supported | Company claim, attributed |
| A3 | Aims for more than 10 million hours by March 2027 | S1 | Supported | |
| A4 | Customers include three of the top five frontier AI labs | S1 | Supported | Company claim, attributed; customers unnamed |
| A5 | Every clip goes "through automated and human quality checks" | S2 | Supported | Verbatim |
| A6 | Each action becomes a time-stamped segment with a label and caption | S3 | Supported | Note: S3 says models make these labels; post does not claim humans do |
| A7 | Sept 2026 study (UW, Georgia Tech, Google DeepMind): AI labels close to human accuracy on average | S4 | Supported | "approaches human accuracy on average"; preprint |
| A8 | Best accuracy when humans checked the AI's work | S4 | Supported | "Human verification achieves the highest accuracy" |
| A9 | Model struggled with subtle states, missed "failures and other low-salience events" | S4 | Supported | Verbatim fragments |
Result: 9 claims, 9 supported after 1 fix.

### Option B (carousel)
| # | Claim | Tag | Verdict | Note / fix |
|---|---|---|---|---|
| B1 | Image = one moment, video = sequence | S5 | Supported (Tier C, how-it-works) | Attributed to iMerit in caption |
| B2 | Object tracking keeps the same label on a moving object | S5 | Supported (how-it-works) | |
| B3 | Time segments mark start and end of an action | S5, S3 | Supported | |
| B4 | Captions per segment, against the client's labels | S3 | Supported | "written against your taxonomy" |
| B5 | "Models now draft many labels" (slide 6) | S5 | Partly → fixed | Tier C fact stated as general fact. Rewritten as how-it-works: "When a model drafts the labels, your job is to catch drift and missed events." |
| B6 | 2026 study: AI labels plus human checking gave best accuracy | S4 | Supported | Visual note: if bars are shown, use the paper's scores exactly (AI alone 97.0, human alone 100, human check 121.5) |
| B7 | Video and multimodal tracks "coming" to HITL School | brand/voice.md | Supported | Planned, worded as "coming" |
Result: 7 claims, 7 supported after 1 fix.

### Option C (audience voice)
| # | Claim | Tag | Verdict | Note / fix |
|---|---|---|---|---|
| C1 | "I am still stagnant." | language bank | OK as wording | Unattributed, not a fact |
| C2 | Memories.ai: more than 1 million hours of first-person video in first beta month; Fortune, 10 Nov | S1, S2 | Supported | Attributed |
| C3 | Every clip goes through "automated and human quality checks" | S2 | Supported | Verbatim |
| C4 | iMerit quote: image = moment, video = sequence | S5 | Supported | Verbatim, attributed |
| C5 | Tracking objects across frames; start/end of actions; tracking drift | S5 | Supported (how-it-works, attributed via iMerit line) | |
| C6 | "AI now does more first-pass labelling" | S3, S5 | Supported | S3 (Tier A): "Our models label every clip"; S5: model-assisted pre-annotation |
| C7 | Sept 2026 study: AI labels checked by humans gave the best accuracy | S4 | Supported | Added "research" to signal scope (research video analysis) |
| C8 | AI tended to miss "failures and other low-salience events" | S4 | Supported → clarity fix | "low-salience" is jargon for our readers. Reworded without the quote: "failures and other small events that are easy to miss" |
Result: 8 claims, 8 supported after 2 clarity/scope edits.

## Step 2: Brand and rules
| Check | A | B | C |
|---|---|---|---|
| 1 No job/income promises | ✅ | ✅ | ✅ (Memories.ai pay not mentioned) |
| 2 Every fact sourced | ✅ | ✅ | ✅ |
| 3 Company claims attributed | ✅ | ✅ | ✅ |
| 4 No naming/shaming workers | ✅ | ✅ | ✅ |
| 5 ≤3 hashtags, ≤3 emoji | ✅ 3/0 | ✅ 3/0 | ✅ 3/0 |
| 6 No invented HITL School features | ✅ | ✅ ("coming") | ✅ |
| 7 No banned phrases | ✅ | ✅ | ✅ |
| Length | ✅ ~195 words | ✅ 8 slides, ≤20 words each | ✅ ~175 words |
| One CTA | ✅ | ✅ | ✅ |
| R1 (Active) question before CTA | ✅ | n/a (carousel; question in caption) | ✅ |
| R2 (Candidate) no URLs in body | ✅ | ✅ | ✅ |
| R3 (Candidate) first comment | ✅ in packet | ✅ | ✅ |
| Repeat check (30 days) | ⚠ same company type as today's robot-data post (robot training video) | ✅ new task family | ⚠ opens with a language-bank quote, as today's post did |

## Step 4: Scores
| Option | Relevance (30%) | Hook (25%) | Voice (20%) | Novelty (15%) | Clarity (10%) | Weighted | Accuracy gate |
|---|---|---|---|---|---|---|---|
| A News hook | 4 | 4 | 4 | 3 | 4 | 3.85 | Pass after 1 fix |
| B Skill breakdown | 4 | 4 | 5 | 5 | 5 | 4.45 | Pass after 1 fix |
| **C Audience voice** | 5 | 4 | 5 | 4 | 5 | **4.60** | Pass after 2 edits |

Decision: C. It shows the demand signal (S1/S2) and the skill shift (S4/S5) in one text post, matching the brief's target format. B is the strongest pure skill piece but says little about the "growing need" and needs slides designed. A leans on robot-video numbers, which overlaps today's post.
