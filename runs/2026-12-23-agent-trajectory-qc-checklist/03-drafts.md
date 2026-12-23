# Drafts: Trajectory QC checklist
Rules applied: R1 (text options), R2, R3

## Option A: News hook (LinkedIn text post)
Alt hooks: 1) A right answer can hide wrong steps. 2) Do you check the steps or only the answer?

Checking only the final answer misses failures in AI agents. [S1] LangChain says this about agents that make "dozens of internal decisions." [S1]

Researchers say the same. A 2025 arXiv paper says evaluation "remains limited to answer matching." [S2] It argues trajectories should also be judged on efficiency, hallucination and adaptivity. [S2]

A matching answer can look perfect. The path to it can still be wrong.

For a reviewer, that means reading the steps, not only the result.

Start with three questions:
1. What was the goal?
2. Did each tool call fit the goal?
3. Did the agent say anything its tools did not return?

This is the core of trajectory review work.

Which of these questions do you already ask?

Follow HITL School for weekly breakdowns of AI data work.
CTA: Follow. Hashtags: #AIAgents #TrajectoryReview. Sources used: S1, S2

## Option B: Skill breakdown (carousel)
Slide 1: Right answer, wrong steps? A 5-check way to review an AI agent. | Visual: bold title, simple step path
Slide 2: LangChain says checking only final outputs misses failures in agents that make dozens of internal decisions. [S1] | Visual: answer box hiding a messy path
Slide 3: Check 1, Goal. Write the user's goal in one sentence. Judge every step against it. | Visual: target icon
Slide 4: Check 2, Plan. Does the agent's plan fit the goal? Do its actions follow the plan? | Visual: plan to action arrows
Slide 5: Check 3, Tools. Right tool? Right input? Did the agent read the tool's result correctly? | Visual: tool call row
Slide 6: Check 4, Efficiency. Look for repeated or needless steps. Researchers say trajectories should be judged on efficiency, hallucination and adaptivity. [S2] | Visual: loop arrow
Slide 7: Check 5, Honesty. Flag any claim the tools did not return. Then check the result against the goal. | Visual: red flag on a sentence
Slide 8: Practise trajectory review on timed tasks. Join the Early Birds list. Link in the first comment. [S5] | Visual: HITL School logo
Caption: A pass/fail score hides the path. One paper says most code-agent benchmarks reduce a run to "a single bit". [S4] Which check do you use most? Join the Early Birds list (link in the first comment).
Hashtags: #AIAgents #TrajectoryReview. Sources used: S1, S2, S4, S5

## Option C: Audience voice (LinkedIn text post)
Alt hooks: 1) Feedback that names the step. 2) "What was wrong?" needs a step number.

"No one told me specifically what was wrong with my performance."

Good review feedback points to a step. Not only "the agent failed."

Researchers are building ways to do this. One framework "localizes errors to enable targeted debugging (86% of human-annotated errors)." [S3] The authors say failures emerge "at the intersections of setting goals, devising plans, and executing actions." [S3]

When you review an agent, name the step:
- Goal: was it understood?
- Plan: did it make sense?
- Action: was the tool call right?

A note like "step 4 used the wrong input" is something a person can act on. Precise notes help the next reviewer and the next version of the agent.

How specific are the notes you write or receive?

Join the Early Birds list on HITL School. Link in the first comment.
CTA: Early Birds. Hashtags: #AIAgents #QualityControl. Sources used: S3
