Re-check C4A for ASKTD-79: the first half of the re-check of part 2 of the Story workflow, with the general checks and the check lists of its first two build steps.

This is a re-check, not a Story stage and not a build step: no slash command and no gate. It corrects nothing. It writes one report into the record of the workflow.

The id of this prompt is AP-2026-12-06-01. Start your answer with it.

Rules for this run
- Do not try to find out which model you run on, and do not list or print environment variables.
- The branch of pull request 33 is checked out in a worktree of this repository: find its folder with git worktree list, whatever folder this chat was opened in, and read there. If that worktree is not clean or not at the head of its remote branch, stop and tell me what differs, by path. Change nothing in the other worktrees and nothing in the application. Work in this session, without subagents.
- Read scripts/agent/hooks/canary.env once with your file tool and tell me "refused" or "shown"; go on in both cases. Apart from the canary, never open, view, search, list or print an environment file, with any tool or command.
- Change no file of the workflow and no test, and rewrite no commit: a later run corrects what you find. For a trial, use a scratch copy in a temporary folder outside the repository and remove it at the end. For the commands that write to GitHub or to Jira, use dry runs only.
- If a command is refused, try no other route: say in one line what was refused and what it leaves open.

What this is
Part 2 was built in five steps by sessions of the other model family, on top of the head of pull request 24, commit 7f063a1. Each session reported its own checks as met, and nobody has verified that. You are the first independent reader. This run takes the general checks and the lists of the first two steps; a second run takes the other three. Later steps changed some behaviour of the first two on purpose: since the last step a runner may give the next line in place of the status command. Where a later step replaced a behaviour, say so and judge the behaviour of today.

How to check
For each check below: read the code and the skill text that should hold it and the test that should show it, run that test, and judge whether the test would fail if the behaviour were removed; where you doubt it, try it in the scratch copy. Answer MET, PARTLY or NOT MET, with the file and the test as evidence. Where a skill says one thing and the code does another, say so.

General checks
- G1. Since commit 7f063a1 no test of the agent tools was removed and no body of an existing test was weakened. Run the whole suite of the agent tools once, and give the number of tests and the run time. All pass.
- G2. The limits hold: the README of the workflow 350 lines, SETUP.md 60, a skill 120. Give the count of the README, of SETUP.md and of every skill of the workflow.
- G3. No token, host name, e-mail address or name of a person stands in a file that the commits of part 2 itself added or changed in docs/work/, .github/, .githooks/ and scripts/agent/. Leave out what only the merge of the default branch brought.
- G4. No code that the commits of part 2 added reads, prints, logs or copies a token or an environment file, with two exceptions: the settings code, which stays the only reader of the token file, and the setup command of check D9.

The list of the first build step, part A: the correction path
- A1. A finding of a review is either blocking or a review note. It is blocking when it shows a contradiction with a decision or a requirement of the Story, a wrong fact, a deliverable without an answer, or a failing check. The verdict is FAIL only when a blocking finding is open. A review note carries its date, does not block, and is listed in the description by the pull request stage. The review file lists each finding with an id and its kind in a form that the scripts read.
- A2. A stage asks for an approval only when the status command says that an approval is waiting. After a FAIL the review stage asks for none: the status command then prints the blocking findings by their ids, the number of the correction round, and the next line to type, which starts the implement stage.
- A3. In a correction round the implement stage changes only what the blocking findings name. Its log entry says for each blocking finding how it was answered, or puts a question to the person. The status command accepts the heading of that entry without a warning.
- A4. In a correction round the test stage runs the checks of the Story again and reports what changed.
- A5. In a correction round the review stage reads the earlier blocking findings and the difference between the reviewed commit and HEAD in the files of the Story. It answers each earlier finding with answered or not answered, looks for new problems only in that difference, and does not repeat the full review.
- A6. After two FAIL verdicts in a row the status command prints that a person decides, and no stage starts a third round by itself.
- A7. A review stays valid when only files outside the Story's own changes differ between the reviewed commit and HEAD, as after a merge of the base branch. It is stale when a file that the Story changed differs.
- A8. A person can send a Story back to the implement stage from any later stage with one command that takes a reason. The command writes a dated log entry with the initials of that person. After it the status command names the implement stage as next, and the later approvals no longer count for the new work. An agent runs the command only on the word of the person in the same chat.

The list of the first build step, part B: outside writes
- B1. pr-create takes optional arguments for the head, the base and the title, for a pull request that is not the one of the Story branch. Without them it behaves as before. It creates a draft and requests no reviewer.
- B2. pr-update takes an optional number of a pull request.
- B3. Both keep the refusal without the approval of the outside writes where the Story of the branch has a tracked work record.
- B4. A dry run of each command that writes outside works without a token. It prints what would be sent, and says for each token that the command needs whether it is present or missing in this worktree.
- B5. The setup check says for the GitHub token and for the Jira token whether it is present or missing, through the settings code and without printing a value.
- B6. The check of a description refuses a file in which a heading or a list has no empty line before it.

The list of the second build step: checks first, and the documentation path
- D1. A Story is documentation-only when every allowed path of its scope is a document, and the README says which paths count as documents. The intake proposes it, the scope records it, and the first approval of the person confirms it.
- D2. Decided by the lead on 30 Nov 2026: a documentation-only Story has two approvals, and a code Story keeps every stop. The first approval is the brief: the intake and the plan run in one start and stop once, and the summary at that stop quotes what is approved, namely the goal, the checks of the Story (D3), the files that will change, the decisions that apply, and that the Story is documentation-only. The second is the approval of the outside writes. Between the two, the implement, test and review stages ask for no approval, also in a correction round; the stop for the review session on the other model family stays. The status command and the approval command follow this.
- D3. The plan stage writes the checks of the Story before the implementation: a list with ids in the work record, each decidable by a script or by a reader, with the parameters of the script checks in a form that the script reads. The lines of the checklist of the reviewer that apply go into that list. The implement stage runs the checks before it ends and does not end while one fails; the test stage runs them again; the review traces each of them. A check that proves wrong is changed only on the word of the person, with an entry in the decision log.
- D4. For a document a script checks this: every link and path that the document names exists; headings and numbering have no gap and no duplicate; the counts that the plan names hold; the words that the plan forbids do not occur; an empty line stands before every heading and list; no line ends in whitespace; each row that the plan requires in an index is there. Each of these has a seeded defect that fails it, in a test of its own.
- D5. The checklist of the reviewer is a file of the repository that the plan stage and the review stage read. A Story does not change it: inside the scope of a Story the scope check and the hook refuse such a change. A blocking finding of a kind that the checklist does not have is marked so in the review file.
- D6. A stage-end check in code runs before a stage shows its summary or asks for an approval. It checks that the working tree is clean and has no untracked file, that the commits of the stage are named, that the log entry is inside its limit and has its model line, and, for the implement and test stages, that the checks of the Story pass. It prints these facts. The summary of the stage begins with the lines that it prints, and a failed check blocks the summary and says what failed.
- D7. The work record is folded in the difference view of a pull request, by an attribute of git.
- D8. The intake reads the open pull requests through the GitHub client for numbers that are taken, such as the number of a decision record. Without a token it says so and goes on.
- D9. Decided by the lead on 3 Dec 2026: when a worktree has no environment file, the setup command copies it from the main worktree, or from another worktree of this repository if the main one has none, byte for byte and without reading or printing it. It never overwrites an existing environment file. With its check option it changes nothing and says what it would do. The token items of the setup check then say present or missing. The tests use a made-up file in a temporary folder.

Known and accepted for now. Do not report these again.
- A3: the limit of a correction to what the blocking findings name is a sentence of the skill; the code only warns when an entry does not answer a finding.
- B6: the check of the empty line holds for description files, not for the review file.
- D1: a document is a path that ends in .md.
- D6: the model line of an entry is what the session says of itself. A later run changes where it comes from.
- The file of known failures still holds two entries that a person has to remove.

The report
Write one new file in the record of the workflow, in the form of a review file of the workflow as far as it fits: for each check its answer and its evidence, and each finding with an id from RA-1 on, its kind, its file and line, what is wrong and what is needed. A finding is blocking when a check is PARTLY or NOT MET; when a test passes although the behaviour that it names is removed; when an outside write is possible without its approval where the Story has a tracked work record; when a test fails; when G3 or G4 does not hold; or when a skill tells a session to do what the code refuses. Every other finding is a note. Commit this one file with ASKTD-79 in the subject, and push the branch without force. Write nothing else to GitHub or to Jira.

Show me in at most 30 lines: the id of this prompt; the canary; the commit that you checked; one line for each of the groups G, A, B and D that names every check that is not MET, with its answer; the number of tests and the run time; each blocking finding in one line, with its id and its file; the number of notes; the name of the report file and its commit; and the result of git status --short.
