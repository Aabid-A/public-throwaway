You are continuing work another agent started on this repo, the code factory.
Read, in order: AGENTS.md, docs/briefs/fable-handover.md (your brief), docs/briefs/fable-plan.md
(the plan, one section per workstream).

Where the brief says T212aabidanas/code-factory, read Aabid-A/code-factory, this repo.
Step 0 and the plan are done. Work from branch factory-next.

State: W1 (#3 in the plan) is the open PR into factory-next; its scripts/check.sh passes.
Run review-loop on it, fix what it finds, and squash-merge it into factory-next once
check.sh is green. Then do W4, W2, W3, W5, W6, W7, W8 in the plan's order: one branch and
one PR into factory-next each, merged by you when check.sh is green and review-loop has no
open bug. Never merge into main. Commit and push after each finished piece.

Stop at the brief's finish line and write the final report it asks for.