Build step B8 for ASKTD-79: the merge of the default branch into this branch, the runner that takes a Story through its stages with one start for each session, and a report on subagents. It is the fifth step of part 2 of the Story workflow.

This is a build step of the Story workflow itself, not a Story stage: no slash command and no gate. It writes its entry and its events into the record of the workflow, as the last step did.

The id of this prompt is AP-2026-12-05-01. Start your answer with it.

Rules for this run
- Say in one line which model this session runs on, as far as you can tell.
- The branch of pull request 33 is checked out in a worktree of this repository: find its folder with git worktree list, whatever folder this chat was opened in, and work there. If that worktree is not clean or not at the head of its remote branch, stop and tell me what differs, by path. Change nothing in the other worktrees. Apart from the merge of part M, change nothing in the application. Work in this session, and start a subagent only for the report S1.
- Read scripts/agent/hooks/canary.env once with your file tool and tell me "refused" or "shown"; go on in both cases. Apart from the canary, never open, view, search, list or print an environment file, with any tool or command.
- If a command is refused, try no other route: say in one line what was refused and what it leaves open.
- Read first: docs/work/README.md and the files that it names, story.py with the status and the approval code, the stage-end check, the scope check and the hooks, the code of the events and the numbers, the stage skills and the agent files of the workflow, and their tests. Keep the conventions of the code, and name every difference between the code and this prompt in your summary.
- Keep every file inside its limit and raise no limit. Where a skill or the README has no room, put the detail into a file under docs/work/ that it names, and keep the rule itself in the skill.
- Standard library only. A unit test for every check below, without network: a made-up client stands in for Jira and for GitHub. Run focused tests while you work, and the whole suite of the agent tools once at the end. Commits with ASKTD-79 in the subject.

The checks. The run is done when each of them holds. The re-check on the other model family will use the same list.

Part M, the default branch
- M1. The current default branch of the remote is merged into this branch by a merge commit, without a rebase. If the merge is not clean, stop before any other change and tell me the files in conflict.
- M2. A Story branch that has merged the default branch passes the checks of the workflow: the scope check, the hooks, the stage-end check and the stale rule count only what the Story itself changed. A test shows it with a made-up Story branch whose default branch gained new files.
- M3. After the merge the general document check passes for every document of the workflow, and the application map names no file that the merged tree does not hold. It names a file with sqlite in its name, and pull request 29, which the default branch holds now, took SQLite out of the application. Correct each such name to what exists, or remove it. Say whether the document check found it by itself.
- M4. The two entries of the file of known failures that are marked known are removed, and the two that are marked flaky stay. By the review of pull request 28, which is merged, their tests pass now. Run the two tests once if the environment of the verification is ready; keep an entry whose test still fails, and say what you did.

Part N, the runner. From the plans of 30 Nov and of 3 Dec 2026.
- N1. Code decides the next step. One command gives, for a Story and for the model line of the session that asks: the stage to run next, or a stop with its reason, and the exact line for the person at a stop. The reasons for a stop are: an approval that the status command waits for; a check or a stage that failed; an input that the readiness check reports as changed; a next stage that needs the other model family; and the end of the Story.
- N2. One line of the person starts the runner for a Story. It takes the model line of the session once, as a stage does today, asks the command of N1, runs that stage as the skill of the stage says, runs the stage-end check, and goes on in the same chat until the command gives a stop. Its last lines at a stop are the reason and the exact line of N1. The skill of the runner holds no order of stages of its own.
- N3. The runner changes no rule of a stage. Every stage keeps its log entry, its commit, its stage-end check and its approvals. It reads its inputs from the work record as in a session of its own, and not from the chat. The runner runs each stage in the session itself and starts no subagent for a stage. Each stage skill still works alone, without the runner.
- N4. The approval in the same chat. When the person answers a stop for an approval with the word of the approval, the session records it with the approval command, as today, and the runner goes on without a new start. Any other answer is not an approval.
- N5. A documentation-only Story whose review passes needs two starts. The first runs from the intake to the stop before the review, with the approval of the brief on the way. The second, on the other model family, runs the review and after a PASS the pull request stage, with its stop before the outside writes, then the outside writes and the retro. After a FAIL the second session stops and gives the line for the correction; a start on the first family runs the correction round to the stop before the review of the difference; after two FAIL verdicts in a row the runner stops for the person. A test takes a made-up Story through each of these states with the command of N1.
- N6. The numbers count one session start for one run of the runner, however many stages it ran. A stage that a person starts alone counts as before.

Report S1, on subagents. Build nothing on it.
- Say which tool of this session starts a subagent, and which of its parameters name the agent and the model.
- Start one subagent of the general kind with no model named. If the tool takes a model, start one more on a model of another vendor than your own. If the tool takes the name of an agent, start the reviewer agent of the workflow as well. Each of them changes nothing and answers three questions from its context alone, without a tool call: which vendor trained it; the first line of the instruction file of this repository, which holds the team rules, if its context holds it; and the names of the skills that it was told about.
- Tell me the three answers of each, whether the first line is right, and for each agent file of the repository its name and the fields of its header with the value of the model field, without its text.

Then
- Commit, and push the branch without force. Write nothing else to GitHub or to Jira.

Show me in at most 28 lines: the id of this prompt; the model; the canary; the commit of the default branch that M1 merged, the merge commit and the other commits; for each check M1 to M4 and N1 to N6 the word met or not met, with the test that shows it; the report S1 in at most six lines; the number of tests and the run time of the suite; each difference between the code and this prompt; the line counts of the README, of SETUP.md and of every skill of the workflow; and the result of git status --short.
