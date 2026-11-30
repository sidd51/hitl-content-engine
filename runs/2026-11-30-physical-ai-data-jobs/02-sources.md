# Sources: Physical AI is creating new human data work
STATUS: PASS (all 3 must-prove claims and both nice-to-have claims passed the gate)

## Source list
| ID | Title | Publisher | Date | Tier | Relevance | URL | Notes |
|---|---|---|---|---|---|---|---|
| S1 | India's Humyn Labs raises $47M to feed US robotics companies the data they need | TechCrunch (Jagmeet Singh) | 2026-11-18 | B | 5 | https://techcrunch.com/2026/11/18/accel-backs-indias-humyn-labs-to-supply-training-data-needed-by-u-s-robotics-ai-developers/ | Revenue figures are company-stated |
| S2 | Humyn Labs raises $47M to collect real-world data for robotics | The Robot Report (Brianna Wessling) | 2026-11-18 | B | 4 | https://www.therobotreport.com/humyn-labs-raises-47m-to-collect-real-world-data-for-robotics/ | Gives a different revenue metric than S1 ("$50M annualized"); not used |
| S3 | GenRobot AI raises $100 million to expand robot training data infrastructure | Robotics & Automation News (Sam Francis) | 2026-11-10 | B (trade press) | 4 | https://roboticsandautomationnews.com/2026/11/10/genrobot-ai-raises-100-million-to-expand-robot-training-data-infrastructure/106905/ | Trade outlet, not on the named B list; cites TechNode. Use with attribution only |
| S4 | Genesis AI raises $500 million to deploy electric glove-wearing robots | TechCrunch (Tim Fernholz) | 2026-11-17 | B | 4 | https://techcrunch.com/2026/11/17/genesis-ai-raises-500-million-to-deploy-electric-glove-wearing-robots/ | |
| S5 | The gig workers who are training humanoid robots at home | MIT Technology Review (Michelle Kim) | 2026-04-01 | B | 5 | https://www.technologyreview.com/2026/04/01/1134863/humanoid-data-training-gig-economy-2026-breakthrough-technology/ | Outside the 60-day news window: background only, not the hook. Partly paywalled; only quotes from the readable part are used |
| S6 | Structured real-world data built to improve physical policy models | micro1 (company page) | Undated (read 2026-11-30) | A | 4 | https://www.micro1.ai/data-engine/robotics | Company describing its own service; attribute ("micro1 says") |
| S7 | Expanding Our Data Engine for Physical AI | Scale AI blog (Ben Levin) | 2025-09-24 | A | 3 | https://scale.com/blog/physical-ai | 14 months old; within the 18-month stat window. Company claim; attribute |

## Evidence by claim

### C1: Robot/physical AI companies are raising large sums for real-world training data (must-prove). Gate: PASS (S1 + S2, two independent Tier B; S4, S3 additional)
- S1: "has raised $47 million in Series A financing to help U.S. AI and robotics companies"
- S1: "The funding comprises $26 million in equity led by Accel"
- S2: "Humyn Labs, a physical AI research and deployment company, today announced it raised $47 million in Series A funding."
- S4: "a $500 million Series A round led by Khosla Ventures, Premji Invest, and Eclipse."
- S3: "Chinese robotics technology company GenRobot AI has raised $100 million in a Series A+ funding round"
- S5 (background): "Investors are pouring money feverishly into solving this challenge, spending over $6 billion on humanoid robots in 2025."

### C2: Physical AI models need human-made data such as recordings of people doing real tasks (must-prove). Gate: PASS (S1, S4, S5 Tier B; S7 Tier A)
- S1: "Humyn Labs has developed its own two-camera hardware to record people performing everyday tasks."
- S1: "The startup collects data across over 20 countries in Latin America and Asia"
- S4: "The gloves, and accompanying headset cameras, are worn by more than 100 real workers around the world"
- S5: "They're mounting iPhones on their heads and recording themselves folding laundry, washing dishes, and cooking."
- S5: "Robotics requires far more complex data about the physical world, though, and that is much harder to find."
- S7: "for robotics, there is no preexisting repository of physical interactions to reference."

### C3: Data companies are hiring people for robotics data work (must-prove). Gate: PASS (S5 Tier B; S6 Tier A for the service)
- S5: "Micro1 has hired thousands of contract workers in more than 50 countries, including India, Nigeria, and Argentina,"
- S5: "Data companies like Scale AI and Encord are recruiting their own armies of data recorders"
- S6: "Structured POV and third-person capture of domain experts performing real-world tasks across specialized environments and hardware modalities."

### C4: Human tasks include labelling and quality-checking robot video (nice-to-have). Gate: PASS (S6 Tier A, S1 Tier B)
- S6: "Generate dense action-level annotations for robotics video data, including temporal segmentation"
- S6 (service list): labeling, tracking, 2D/3D annotation, QC, and evaluation ("Dataset Structuring & Enrichment")
- S1: "It then uses its software to process and label the footage"
- S3: "The company also develops a software platform called Matrix, which synchronizes, cleans and labels the recorded information."

### C5: Workers find some of this work repetitive or raise privacy concerns (nice-to-have). Gate: PASS (S5 Tier B, S1 Tier B)
- S5: Dattu "records himself folding the same set of clothes over and over again."
- S5: "it raises thorny questions around privacy and informed consent."
- S1: "the practice has also raised questions about privacy and consent, particularly when people are recorded inside their homes."

## Extra findings
- F1 (quality matters, not just volume): S1, Agarwal: "Scale, diversity, and quality are important aspects, and they need to work in tandem,"
- F2 (supervision/QC of collectors): S1, Agarwal: "The worker is a worker who is incentivized, but he needs to be monitored and supervised for the right input,"
- F3 (raw data isn't usable as-is): S3: "These processes are important because raw demonstrations are not automatically suitable for robot training."
- F4 (Scale's scale): S7: "With more than 100,000 production hours completed at our prototyping laboratory in San Francisco and with the help of contributors globally"

## Audience-voice material (Tier D, wording only)
- "sometimes there is nothing to work on for weeks" (Trustpilot review, via Audience problems research)
- "I am still stagnant" (Tech Policy Press interview, via Audience problems research)

## Search log
- Queries run: "humanoid robot training data funding November 2026"; "Humyn Labs raises $47 million physical AI data"; "Genrobot.AI raises $100 million egocentric data"; "MIT Technology Review humanoid data training gig economy 2026"; "micro1 robotics data annotation teleoperation job"
- Rejected sources:
  - https://jobs.micro1.ai/post/6553d544-98f6-4db5-b0a8-07916feb9ac6: UNREAD (page renders only with JavaScript); its pay and role details can't be verified
  - emergent.sh, letsdatascience.com, cryptobriefing.com, completeaitraining.com, magica.com, af.net: aggregator or AI-generated summaries (blocked type)
  - Job-board copies of micro1 listings (aitrainer.work, alignlist.com, remotive.com): third-party copies with conflicting pay and location details
  - S2 revenue claim ("$50 million in annualized revenue"): conflicts with S1's "$10 million in revenue between April and October"; neither is needed, so neither is used
- Fallbacks used: none
