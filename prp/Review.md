Facts E13 for ASKTD-102: before I approve anything, rehearse on scratch copies the way from the recorded plan to the implement stage, once as it stands and once with the correction of RR-5 already on the default branch.

The id of this prompt is AP-2026-12-25-03. Start your answer with it.

This is a facts run: no slash command and no gate. In the worktree of the Story you only read. If this chat does not hold the text AP-2026-12-25-02 and your answer to it, or if the head of that worktree does not begin cddc061 or its status is not empty, stop and tell me. There is no other reason to stop: a refusal in a copy is an answer; write down its message and go on with the next point.

Rules
- Do not try to find out which model you run on, and do not list or print environment variables. Never open, view, search, list or print an environment file, with any tool or command, and copy none.
- Change nothing in a worktree of this clone, in its settings or in its stash list. Fetch once; make no other call to the network, and none to GitHub or Jira.
- Every trial is in scratch copies in a new temporary folder, made by git from the local clone, each with settings of its own: one copy stands for the remote, with its default branch where the default branch of the real remote stands after the fetch, and the copies of the Story branch have it as their remote. Set up there the launcher and the hooks as the setup of the workflow does, with the interpreter that the local settings of the worktree of the Story name. Remove the folder at the end, by its name.
- In the copies alone you may run the approve command, with the word approve as a trial word. It is no approval of mine and holds for nothing.
- Work through to the end in one turn, without subagents and without an interim report. How the scripts are started and what an error of use is stand in AP-2026-12-25-01.

The two ways
- Way 1, as decided on 18 Dec 2026: the default branch as it is, and the proposal with the 22 files of the correction.
- Way 2: the stand-in for the remote gets a merge commit that brings 100015d into its default branch, as a merged pull request does. The proposal there is the one of plan.md without the 22 files, with the limits of 13 files and 750 lines. Take the default branch into the Story branch, with the command of the workflow for it, only if a check needs it, and say so.

For each way, in this order, the exact command and what it answered
- T1. The stage end of the plan stage.
- T2. The approval of the revised plan.
- T3. scope.json with the paths and the limits of the proposal, in one commit; whether the hooks take it.
- T4. The approval of the change of scope; then the check of the scope.
- T5. The status of the Story and the command that decides the next step, run with the family that the log of the Story names for its implement stage: which stage each of them names, before T2 and after T4.
- T6. One small change in an application file that the new scope allows, committed as the implement stage commits; then whether the stage end of the implement stage would read the three commits of the correction that carry ASKTD-79. Run it if that goes without the whole verification; if not, answer from its code.

By reading the code and the documents
- T7. Which commits the stage end reads for their subject, from which point on, for each stage from implement to the pull request; and every other check up to the pull request that reads the subjects of commits.
- T8. Why the status names the review as the next stage, though a person sent the Story back to the implement stage and the plan gate does not count; and whether the runner would start the review there.
- T9. RR-6 and RR-7 from the report review-AP-2026-12-18-01.md, where they stand in full: each in at most three lines, in its own words.
- T10. Whether the default branch of the real remote has moved since e631fad, and to what; and whether the remote branch of the correction holds 100015d.

Then conclude in at most four lines: which way reaches the implement stage without a refusal, what each way still needs, and what you could not try.

Show me in at most 40 lines: the id of this prompt; T1 to T6 for way 1 and for way 2, side by side where they are the same; T7 to T10; your conclusion; whether the temporary folder is removed; and the head and the count of entries of git status --short of the worktree of the Story, before and after.
