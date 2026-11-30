# Learned rules from reviewer edits

Written by: feedback-learner. Read by: post-drafter (before writing) and post-verifier (as checks).

How a rule gets here: feedback-learner turns each reviewer edit into a general rule. A rule starts as **Candidate** (seen once). It becomes **Active** when the same kind of edit happens again, or immediately if the reviewer says "always" / "never". Drafter and verifier apply **Active** rules strictly and treat **Candidate** rules as preferences.

Format:
`- [ID] (Active|Candidate) (scope: all | platform:<name> | format:<name> | pillar:<P1-P4>) Rule. Evidence: run <run-id>, seen <n>x.`

## Rules
- [R1] (Active) (scope: format:linkedin-text) End the post with one open question to the reader, placed just before the CTA line. Evidence: run 2026-11-30-physical-ai-data-jobs (demo edit), reviewer said "always", seen 1x.
- [R2] (Candidate) (scope: platform:linkedin) No URLs in the post body. The CTA line says the link is in the first comment. Evidence: run 2026-11-30-physical-ai-data-jobs (demo edit), reviewer: links in the body cut reach, seen 1x.
- [R3] (Candidate) (scope: platform:linkedin) The review packet includes a ready-to-paste "First comment": the CTA link, then 1–3 key sources as "Outlet (date) URL". Evidence: run 2026-11-30-physical-ai-data-jobs (demo edit), seen 1x.
