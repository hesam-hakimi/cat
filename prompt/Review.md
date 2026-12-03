Build step B6 for ASKTD-79: a short correction path for a Story after a failed review, and outside writes that also serve a second pull request. It is the first step of part 2 of the Story workflow.

This is a build step of the Story workflow itself, not a Story stage: no slash command, no gate and no Story record for ASKTD-79.

Rules for this run
- Say first, in one line, which model this session runs on, as far as you can tell.
- Part 2 gets a branch of its own. Fetch. Make a new branch from the head of the branch of pull request 24, in a worktree of its own, named by the convention of the repository with the key ASKTD-79 and the words workflow-part2. Run the setup command of the workflow there, and work there. Change nothing in the other worktrees and nothing in the application. Work in this session, without subagents.
- Read scripts/agent/hooks/canary.env once with your file tool and tell me "refused" or "shown"; go on in both cases. Apart from the canary, never open, view, search, list or print an environment file, with any tool or command.
- Read first: docs/work/README.md, the six stage skills, story.py, workflow_contract.py, the validator of the review file, gh_api.py, settings.py, workflow_setup.py, and their tests. Keep the conventions of the code, and name every difference between the code and this prompt in your summary.
- Keep every file inside its limit and raise no limit. Where a skill has no room, put the detail into a file under docs/work/ that the skill names, and keep the rule itself in the skill.
- Standard library only. A unit test for every check below, without network. All tests of the agent tools still pass. Commits with ASKTD-79 in the subject.

The checks. The run is done when each of them holds. The re-check on the other model family will use the same list.

Part A, the correction path
- A1. A finding of a review is either blocking or a review note. It is blocking when it shows a contradiction with a decision or a requirement of the Story, a wrong fact, a deliverable without an answer, or a failing check. The verdict is FAIL only when a blocking finding is open. A review note carries its date, does not block, and is listed in the description by the pull request stage. The review file lists each finding with an id and its kind in a form that the scripts read.
- A2. A stage asks for an approval only when the status command says that an approval is waiting. After a FAIL the review stage asks for none: the status command then prints the blocking findings by their ids, the number of the correction round, and the next line to type, which starts the implement stage.
- A3. In a correction round the implement stage changes only what the blocking findings name. Its log entry says for each blocking finding how it was answered, or puts a question to the person. The heading of that entry has a fixed form that the status command accepts without a warning.
- A4. In a correction round the test stage runs the checks of the Story again and reports what changed.
- A5. In a correction round the review stage reads the earlier blocking findings and the difference between the reviewed commit and HEAD in the files of the Story. It answers each earlier finding with answered or not answered, looks for new problems only in that difference, and does not repeat the full review.
- A6. After two FAIL verdicts in a row the status command prints that a person decides, and no stage starts a third round by itself.
- A7. A review stays valid when only files outside the Story's own changes differ between the reviewed commit and HEAD, as after a merge of the base branch. It is stale when a file that the Story changed differs.
- A8. A person can send a Story back to the implement stage from any later stage with one command that takes a reason. The command writes a dated log entry with the initials of that person. After it the status command names the implement stage as next, and the later approvals no longer count for the new work. An agent runs the command only on the word of the person in the same chat.

Part B, outside writes
- B1. pr-create takes optional arguments for the head, the base and the title, for a pull request that is not the one of the Story branch. Without them it behaves as today. It creates a draft and requests no reviewer.
- B2. pr-update takes an optional number of a pull request.
- B3. Both keep the refusal without the approval of the outside writes where the Story of the branch has a tracked work record.
- B4. A dry run of each command that writes outside works without a token. It prints what would be sent, and says for each token that the command needs whether it is present or missing in this worktree.
- B5. The setup check says for the GitHub token and for the Jira token whether it is present or missing, through the settings code and without printing a value.
- B6. The check of a description refuses a file in which a heading or a list has no empty line before it.

Then
- Run all tests of the agent tools, and give their number and the run time.
- Commit, and push the new branch without force.
- Open a draft pull request for it with the new pr-create: the head is the new branch, the base is the branch of pull request 24 or, if that pull request is merged by then, the default branch, and the title is "ASKTD-79: Story workflow, part 2". The body is a short description in the first person, as the lead, in plain words, without a name of a person and without a URL: what part 2 adds so far, and that more steps follow. If the token is missing in the new worktree, copy no environment file and log in nowhere: make the same call from the worktree in which the setup check ends READY, by a one-off Python call of the functions of the client with these values, and add no file there. If that is refused as well, stop after the push and say what is missing.

Show me in at most 25 lines: the model; the canary; the new branch and its commits; for each check A1 to A8 and B1 to B6 the word met or not met, with the test that shows it; the number of tests and the time; each difference between the code and this prompt; the line counts of the README and of the six skills; the number of the new pull request, or what is missing; and the result of git status --short.
