# Drafts: What a good preference rating looks like in RLHF tasks
Rules applied: R1 (Active), R2, R3 (Candidate). Format: LinkedIn text posts (brief's target), angles kept as A/B/C.

## Option A: News hook (LinkedIn text post)
Alt hooks: 1) Rating AI answers is not about picking your favourite. 2) "Negligibly better" is a valid rating. Here is why.

The Llama 2 paper describes a simple task. Annotators write a prompt. Then they "choose between two sampled model responses, based on provided criteria." [S3]

That last part matters. You judge by the criteria you were given. Not by your own taste.

There is a second step. The annotator also says how strong the preference is: "significantly better, better, slightly better, or negligibly better/ unsure." [S3]

The same paper collected helpfulness and safety separately. It says this "allows us to apply specific guidelines to each." [S3]

So a good rating has three parts:
1. Pick a winner.
2. Say how big the gap is.
3. Use the guidelines for that criterion.

"Negligibly better/ unsure" is an honest answer when two responses are close.

When did you last have to choose between two answers that were almost the same?

Join the Early Birds list on hitlschool.ai (link in the first comment).

Hashtags: #RLHF #AIDataWork
Sources used: S3

## Option B: Skill breakdown (LinkedIn text post)
Alt hooks: 1) A good preference rating is a score, a choice and a reason. 2) Three things a strong RLHF rater always does.

A good preference rating has three parts: scores, a choice and a reason.

A 2024 paper called HelpSteer2-Preference shows the task in detail.

First, annotators rate each response on a five-point scale. The dimensions are "helpfulness, correctness and coherence, complexity and verbosity." [S4]

Then they choose between 7 preference options. Each option has a preference score. [S4]

They also write a justification for their preference. [S4]

The paper says the data vendor was asked to give each task to 3-5 annotators. [S4] So your rating is one of several. Clear reasons make it easier to compare yours with the others.

How to practise:
- Rate each answer alone first. Then compare them.
- Write your reason in one sentence. If you cannot, look again.
- Check correctness, not only style. Longer is not always better.

Do you write a reason when you rate, or only a score?

Join the Early Birds list on hitlschool.ai (link in the first comment).

Hashtags: #RLHF #AIDataWork
Sources used: S4

## Option C: Audience voice (LinkedIn text post)
Alt hooks: 1) Why do ratings feel so unclear? 2) Scores are noisy. That is why labs ask you to compare.

"No one told me specifically what was wrong with my performance."

If you rate AI answers, you may know this feeling.

One reason ratings are hard: people score things differently. Hugging Face says human scores can be "uncalibrated and noisy." [S2] It also says annotators "can often disagree." [S2]

So labs often ask for comparisons. Hugging Face says rankings are used "to compare the outputs of multiple models and create a much better regularized dataset." [S2]

The Llama 2 paper describes the task this way: annotators "choose between two sampled model responses, based on provided criteria." [S3]

What this means for you:
- Learn the criteria before you rate.
- Choose a winner, then say how big the gap is.
- Write a short reason you could defend.

Good ratings are consistent, not clever.

What feedback would help you rate better?

Join our Discord: https://discord.gg/mFTUPVVsbe (link in the first comment).

Hashtags: #RLHF #AIDataWork
Sources used: S2, S3
