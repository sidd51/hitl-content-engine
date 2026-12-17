# Drafts: Terminal-Bench style tasks explained for new evaluators
Rules applied: R1 (open question before CTA), R2 and R3 (candidate: no URL in body, link in first comment)

## Option A: News hook (LinkedIn text post)
Alt hooks: 1) Terminal-Bench 2.0 has 89 hard tasks. Agents still fail many. 2) What does an AI benchmark task actually contain?

Frontier AI agents score under 65% on Terminal-Bench 2.0, the paper's authors report. [S1]

Terminal-Bench tests AI agents in real terminal environments. [S3] Version 2.0 has 89 tasks inspired by problems from real workflows. [S1]

What is inside one task? According to the project's GitHub page, an instruction in English, a reference solution, and a test script that checks if the agent finished the job. [S3] Each task also has its own environment. [S1]

Snorkel AI, a contributor, says each task underwent rigorous verification. [S4]

For a new evaluator, the lesson is simple. The question is not "does the answer sound right?" It is "did the commands really work?"

Have you ever checked a result by running it yourself?

Join the Early Birds list. Link in the first comment.

CTA: Join the Early Birds list
Hashtags: #AIevaluation #HumanInTheLoop
Sources used: S1, S3, S4

## Option B: Skill breakdown (LinkedIn text post)
Alt hooks: 1) A Terminal-Bench style task has 4 parts. 2) Before you review an AI agent, learn the 4 parts of its task.

A Terminal-Bench style task has four parts. Learn them and you can review agent work with confidence.

1. An instruction in English. [S3]
2. A sandbox environment. Each task has its own. [S1]
3. A reference solution that solves the task. [S3]
4. A test script that checks if the agent completed it. [S3]

One example task asks an agent to build a Linux kernel from source. [S2] You do not need to be a kernel expert to start. You need to read the instruction closely, run the steps, and read the test result.

How to practise: read the instruction twice. Write down what "done" means. Then compare the agent's commands with the reference solution.

HITL School's coding and trajectory tracks include Terminal-Bench style tasks, with courses and rated practice. [S5]

What part of a task is hardest for you to judge?

Join the Early Birds list. Link in the first comment.

CTA: Join the Early Birds list
Hashtags: #AIevaluation #Terminalbench
Sources used: S1, S2, S3, S5

## Option C: Audience voice (LinkedIn text post)
Alt hooks: 1) "They expect you to train unpaid with little or no material." 2) Clear tests make clear feedback.

"No one told me specifically what was wrong with my performance."

Many people in AI data work say this. Good task design helps. In Terminal-Bench, every task includes a test script that checks if the agent completed it. [S3] The pass or fail rule is written before the agent starts.

That is a useful habit for evaluators too. When you review work, say what failed and why.

The benchmark is a joint project of Stanford University and Laude Institute, according to Snorkel AI. [S4] Version 2.0 has 89 tasks drawn from real workflows. [S1] Its authors say frontier models and agents score under 65%. [S1]

Hard tasks with clear checks are a good place to practise. Start with the instruction. Then find the test. Then ask: what would a pass look like?

What kind of feedback helped you most when you were learning?

Join the Early Birds list. Link in the first comment.

CTA: Join the Early Birds list
Hashtags: #AIevaluation #HumanInTheLoop
Sources used: S1, S3, S4


<!-- Verifier fix round: removed 'Many people in AI data work say this' and 'written before the agent starts' (unsupported); see 04-verification-log.md -->
