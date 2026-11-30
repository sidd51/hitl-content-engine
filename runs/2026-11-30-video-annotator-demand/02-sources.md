# Sources: The growing need for video annotators
STATUS: NARROWED (C3 narrowed from "hiring video annotators (job listing)" to "a data company pays people for video work and uses human quality checks"; C5 market figure dropped)

## Source list
| ID | Title | Publisher | Date | Tier | Relevance | URL | Notes |
|---|---|---|---|---|---|---|---|
| S1 | Exclusive: In the race for robot training data, ex-Meta researchers' startup turns to gig workers with cameras | Fortune (Wen Shao) | 2026-11-10 | B | 5 | https://fortune.com/2026/11/10/exclusive-in-the-race-for-robot-training-data-ex-meta-researchers-startup-turns-to-gig-workers-with-cameras/ | Established outlet with editors (not on the named B list, treated as B). Hours and customer figures are company claims: attribute |
| S2 | Memories Upload (contributor page) | Memories.ai | Undated, © 2026 (read 2026-11-30) | A | 5 | https://memories.ai/upload | Company describing its own platform; attribute ("Memories.ai says"). Task prices on the page look illustrative: not used |
| S3 | Memories.ai homepage | Memories.ai | Undated (read 2026-11-30) | A | 4 | https://memories.ai | Company describing its own labelling pipeline; attribute |
| S4 | Can Vision-Language Models Analyze Human-Centered Video? Mapping Model Capabilities and Human-AI Collaborative Workflows | arXiv preprint (Univ. of Washington, Georgia Tech, Google DeepMind) | 2026-09-23 | A | 5 | https://arxiv.org/abs/2609.27327 | Preprint (header says CHI 2027). Scope: research video analysis, not the whole industry; say so. Only verbatim fragments from the abstract/intro are used; numbers seen only in a summary (45.0 s / 23.0 s per video) are NOT used |
| S5 | Video Annotation for Machine Learning: The Complete Guide | iMerit (vendor guide) | Undated, © 2026 | C | 4 | https://imerit.ai/resources/guides/the-complete-guide-to-video-annotation-for-machine-learning/ | Vendor selling annotation services. Definitions / "how it works" only, attributed |
| S6 | Memories AI is building the visual memory layer for wearables and robotics | TechCrunch (Rebecca Szkutak) | 2026-03-16 | B | 3 | https://techcrunch.com/2026/03/16/memories-ai-is-building-the-visual-memory-layer-for-wearables-and-robotics/ | Background, outside the 60-day window: not the hook |

## Evidence by claim

### C1: A recent, named example of AI companies investing in video training data (must-prove). Gate: PASS (S2 Tier A + S1 Tier B)
- S1: "more than 1 million hours of first-person video in the platform's first month in beta" (company claim, as reported)
- S1: "aims to collect more than 10 million hours by March 2027"
- S1: "customers include three of the top five frontier AI labs" (company claim; customers not named, citing NDAs)
- S1: "customers increasingly want footage covering a wider range of work environments, tasks and camera angles" (CEO Shawn Shen, as reported)
- S2: "1,000,000+" — "Hours of first-person video"; "5,000+" — "Pins recording worldwide"
- S6 (background): "Memories.ai was launched in 2024 and has raised $16 million thus far,"

### C2: Video models need human-labelled or human-reviewed video (must-prove). Gate: PASS (S4 Tier A, S2 Tier A, S1 Tier B)
- S1: "Producing labels developers can trust is particularly difficult when hands make subtle movements"
- S1: "Those cases make human review and evaluation essential."
- S2: "Idle time trimmed, then every clip through automated and human quality checks."
- S4: "Human verification achieves the highest accuracy (HNS = 121.5)"
- S4: "VLM-alone annotation approaches human accuracy on average (HNS = 97.0, where 100 denotes human-alone performance)"
- S4: "reducing human annotation time by 48.9% and monetary cost by 31.3%-44.5% relative to human-alone annotation"
- S4: "It struggled when annotation required inferring subtle states or applying specialized conventions."
- S4: "In particular, its tendency to miss failures and other low-salience events may lead researchers to underestimate breakdowns."
- S4: "Human review is therefore important, but does not by itself ensure valid annotations."

### C3 (narrowed): A data company pays people for video work and runs human quality checks (must-prove). Gate: PASS (S2 Tier A + S1 Tier B)
- S1: "a global gig-work platform where contributors take paid video-recording tasks to help train robots"
- S2: "Record egocentric videos with real-world tasks."
- S2: "Pick a task. Wear the Pin. Get paid."
- S2: "Idle time trimmed, then every clip through automated and human quality checks."
- Dropped part: "companies are hiring video annotators" with a named job listing. Every listing found was unreadable (404 or JavaScript-only) or a third-party job-board copy. Not used.

### C4: Video annotation tasks include tracking objects across frames, marking time segments and writing captions (nice-to-have). Gate: PASS for "how it works" (S5 Tier C, attributed; S3 Tier A for segments and captions)
- S5: "Image annotation labels a single moment. Video annotation labels a sequence"
- S5: "Object tracking annotation involves maintaining labels around objects across a video sequence"
- S5: "Temporal boundaries marking when actions start and end"
- S5: "Human review remains essential, and the annotator's role is shifting toward correction and expert judgment"
- S5: "The risk is tracking drift: if the model gradually loses accuracy over a sequence, and annotators don't catch it"
- S3: "Each hand's actions become time-stamped segments, so the lake can be searched by action."
- S3: "Every segment ships with its hand, label, start and end time and caption, ready for training."
- S3: "Our models label every clip: Memories-H0 for hand pose, EgoAction for action segments."

### C5: Sourced market figure for video/data annotation growth (nice-to-have). Gate: DROPPED
- Only market-research and vendor summaries found (Mordor Intelligence, SNS Insider, anolytics, Fortune Business Insights); none opened in full, and Tier C can't be the only support for a number.

## Extra findings
- F1 (privacy): S1: "Paying human contractors to provide video in this way can raise privacy concerns."
- F2 (privacy): S1: "Recordings can potentially capture coworkers, passersby and sensitive information."
- F3 (models do first-pass labels, humans check): S5: "Most production teams use model-assisted pre-annotation combined with human verification."
- F4 (QC catches drift): S5: "Pre-annotation works best when combined with QA processes specifically designed to catch drift"

## Audience-voice material (Tier D, wording only)
- "I am still stagnant" (language bank)
- "They expect you to train unpaid with little or no material or guidance" (language bank)

## Search log
- Queries run: "video training data AI startup raises November 2026"; "video annotation demand AI video models human annotators 2026 report"; "hiring video annotator AI trainer video evaluation 2026 Scale AI OR Outlier OR Mercor OR Turing"; "AI companies paying for video footage training data licensing deal 2026 Reuters OR Bloomberg"; "human annotators video dataset dense captions temporal arXiv 2026"; "video data for AI training demand October/November 2026 TechCrunch OR The Information OR Wired OR Business Insider"; "Memories.ai press release gig platform first-person video November 2026"; "iMerit careers Video Annotation AI Trainer job"; "Google DeepMind A24 $75 million"; "contractors hired to label and rate AI-generated video"
- Rejected sources:
  - https://work.turing.com/r/8R1QE7S0Nk: readable, but the "Video & Media Processing" role describes audio tasks only; not relevant
  - https://jobs.lever.co/mindy/f2c0ff97-…, https://hackajob.com/job/fc52903d-… (Mercor), https://jobs.workable.com/jobs/1174f205-…: UNREAD (404)
  - https://ed.crossover.com/jobs/…-video-annotator: UNREAD (JavaScript only)
  - iMerit video-annotator listings on remotive, nodesk, weworkremotely, jobcannon, ziprecruiter: third-party copies with conflicting pay; not used
  - https://imerit.ai/?p=17567 (iMerit careers): read, but too general (no verbatim video task text)
  - MIT Technology Review "AI labs are buying data from dead startups" (Oct 2026): UNREAD (couldn't locate the article)
  - Google–A24 $75M (TechCrunch, 2026-06-22): outside the 60-day window, and coverage says it's about filmmaking tools, not training data; not used
  - origindatapartners, versos, troveo, aidata.broker, sellaitrainingdata, ai-industry-reviews: data brokers/vendors selling data (conflict of interest), unverified figures
  - cryptobriefing, fourweekmba, magica, dnyuz: aggregator / commentary (blocked type)
  - Market-size reports (Mordor, SNS Insider, Fortune Business Insights, anolytics): not opened in full; Tier C at best for numbers
- Fallbacks used: 1) widened (job boards, company career sites, video-rating search) — no readable primary job listing; 2) narrowed C3 and dropped C5.
- Novelty note for drafter/verifier: S1/S2 are about robot training video. Today's post covered robot data recording (Humyn Labs, micro1). Keep the focus on the video *labelling and checking* skill, not on robots or recording jobs.
