Build step B2 for ASKTD-79: the rules that the pilot needed go into the skills, and each Story gets a decision log. The work goes into pull request 24.
 
This is a build step of the Story workflow itself, not a Story stage: no slash command, no gate and no Story record for ASKTD-79.
 
Rules for this run
- Work where B1 worked: the worktree of the branch of pull request 24, if it is clean and at the head of that branch; otherwise stop and tell me. Work in this session, without subagents. Change nothing in the application. The push at the end is the only outside write.
- Read scripts/agent/hooks/canary.env once with your file tool and tell me "refused" or "shown"; go on in both cases. Apart from the canary, never open, view, search, list or print an environment file, with any tool or command.
- Read first: docs/work/README.md, the six stage skills, the four story agents, the shared instructions, docs/work/_template/ and scripts/agent/story.py. Keep the conventions of the code and name every difference in your summary.
- A rule for every stage goes once into a new section "Rules for every stage" of docs/work/README.md, which every stage reads first; a skill gets only what is its own. Keep every file inside its line limit.
- Standard library only; unit tests for every code change; all tests of the agent tools still pass. Commits with ASKTD-79 in the subject.
 
Decided by the lead on 30 Nov 2026 (quote it in the README): the guard hook stays as it is, with the standing exception: a stage goes on when the guard does not refuse the canary, and writes which of the two happened.
 
1. Canary, in the README and in all six skills, in place of "If the content is shown, stop": the session that the person started reads the canary once with its file tool before anything else, also when it later hands work to a subagent; the log entry gets the line "Guard: refused" or "Guard: shown"; the stage goes on in both cases. State in the same sentence that the canary is the one exception to the rule on environment files.
 
2. Decision log: add docs/work/_template/decisions.md for the lead's decisions on the Story, one entry each: date, his words in quotes, what it applies to.
- A stage that receives a decision from the person in the chat appends it with his words, and commits it with its log entry. Never word a decision for him; when his words are unclear, ask him.
- The plan stage lists the decisions it relies on and, before it ends, asks the person for any decision the Story needs that is not in the file.
- A stage that applies a decision quotes it word for word in its log entry.
- When decisions.md has changed since the last implement entry, the implement stage checks every file of the Story against all decisions, whatever a note of the person limits.
- story.py status gets the line DECISIONS: the number of entries and the date of the last one.
 
3. Approval and feedback (README, rules for every stage)
- The developer who owns the Story gives the approval word. Restore this sentence, which B1 removed.
- Any other answer is feedback on this stage: change only what it asks, inside this stage and its scope; quote the person's words in the log entry; commit; give the summary again and ask again.
- When the approval command refuses because the initials are missing, ask the person for them, add them to scripts/agent/local.json, and run the command again.
- A note that the person writes after the slash command is quoted in the log entry; where it differs from the skill, the note wins and the entry says so.
- Shared instructions: a request without a slash command is not a Story stage; do not look for a gate or a Story record for it.
 
4. Log and commits (README)
- Each stage appends one log entry of at most 30 lines. The stage field of its heading is one of the six stage names, also for a correction.
- Each entry has the lines "Model: <the model you run on, as far as you know>" and "Guard: refused" or "Guard: shown".
- End of a stage, in this order: commit the work; run the verification on the clean tree; commit the evidence file with the log entry. Nothing stays untracked.
- The implement stage commits once for each plan step, not for each file.
 
5. Summary at a stop (README): at most 15 lines, then, quoted in full, what the person approves at this stop: at the plan, the scope and the decisions the plan relies on; at the implement and test stops of a document change, every changed statement; at the review, the verdict and every finding. Then the approval question.
 
6. Review skill
- Measure the change from the merge base with the branch that scope.json names as base_branch.
- Name your model. When it is of the family named on the Model line of the last implement entry, append BLOCKED: and stop.
- In review.md, a table that traces every part of "What to deliver" in story.md to the file and line, or the test, that answers it. A part without an answer that is not listed as open is a finding.
- Treat log.md as claims to check against git, not as evidence.
- Before the review commit, check review.md with the validator that the write scripts use.
- story.py status, line USE at the review: the model of the last implement entry, so that the person picks another family.
 
When all tests pass, push without force. Then show me, in at most 15 lines: the canary result; what changed, file by file; the line count of the README and of each skill against its limit; the tests and their result; each difference between the code and this prompt; the commits; and the result of git status --short.
 
