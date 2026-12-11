Re-check C7A for ASKTD-79: the first half of the re-check of the build round, with three general checks and the lists of B11 and B12, on the other model family.

This is a re-check, not a Story stage and not a build step: no slash command and no gate. It corrects nothing. It writes one report, its entry and its events into the record of the workflow.

The id of this prompt is AP-2026-12-11-04. Start your answer with it.

Rules for this run
- Do not try to find out which model you run on, and do not list or print environment variables. For the model line of your own entry write the words not confirmed.
- The branch of ASKTD-79 of the build round is checked out in the worktree of the round: find it with git worktree list, whatever folder this chat was opened in, and read there. Fetch first. If that worktree is not clean or not at the head of the remote branch of the same name, stop and tell me what differs, by path. Change nothing in the other worktrees and nothing in the application. Work in this session, without subagents.
- Never open, view, search, list or print an environment file, with any tool or command.
- Change no file of the workflow and no test: a later run corrects what you find. The only files that you write are your report, your entry and your events. For a trial, use a scratch copy in a temporary folder outside the repository, and remove it at the end.
- Make no call to the real GitHub or the real Jira, not even a read. Use dry runs and made-up clients only.
- Run one test process at a time, and not the whole suite of the agent tools: the second half of this re-check runs it.
- If a command is refused, try no other route: say in one line what was refused and what it leaves open.
- Work through to the end in one turn: give no interim report and do not wait for a word of mine.

What this is
The build round after the second pilot was built in four steps, B11 to B14, by one model family, on one branch: from the commit of the default branch that begins 1e45d1c to the commit that begins dc35617. Each step reported every check as met, and nobody has verified that. You are the first independent reader, meant for the other family. This half checks the lists of B11 and B12; the second half checks B13 and B14 and runs the whole suite.

Read first
The entries of B11 to B14 in the record of the workflow, with their events. Then docs/work/README.md and the files that it names. The commits of B11 begin d3a811c and 41b71a5, and those of B12 begin 2d32961 and dbabc82.

How to check
For each check below: read the code and the skill text that should hold it, and the test that should show it. Run that test on its own. Judge whether the test would fail if the behaviour were removed, and repeat the proof in the scratch copy where you doubt it. Answer MET, PARTLY or NOT MET, with the file and the test as evidence. Where an entry of a build step says one thing and the code does another, say so. Where a later step of the round changed what an earlier check asks, the later step counts; name the place. So V3 of B14 replaced the stop after a review with a blocking finding by a correction round, with a stop for the person after two FAIL verdicts in a row.

General checks
- X1. The line limits hold: the README of the workflow 350 lines, SETUP.md 60, a skill 120. Give the count of each. Each rule that B12 to B14 moved out of the README, SETUP.md or a skill stands in the file that now holds it, and the document that it came from names that file. Name each rule that stands word for word in several skills, and the test that holds it.
- X2. No token, host name, e-mail address or name of a person stands in a line that this branch adds against the commit that begins 1e45d1c. A host name that a test builds from parts is no finding, and initials in an entry of a decision are none. Where you find such a value, name the file and the line and do not repeat the value. Say how you searched.
- X3. No code that this branch adds reads, prints, logs or copies a token or an environment file, with two exceptions: the settings code, which stays the only reader of the token file, and the setup command. No skill and no script tells a session to find out its model.

The list of B11, the start of a Story
- S1. One command of the workflow takes a Story key, fetches, and makes a new linked worktree beside the main folder, in a folder whose name holds the key, with the Story branch made from the head of the default branch of the remote by the convention of the repository. A key whose branch or worktree exists already is refused, with the existing one named by its role. It writes nothing to GitHub or to Jira.
- S2. In the new worktree it runs the setup command, which copies the environment file by decision 17a without reading it, and writes the local settings with the initials and the interpreter of the worktree where it runs, or from its options when that worktree has none. Then it runs the check of the setup. A missing token or interpreter stops it with the name of the file to fix and without reading that file; the new worktree stays, and the message gives the line to run after the fix.
- S3. It opens the new folder in a new window of the editor through the command line of the editor where that exists, and otherwise prints the folder. In both cases it prints the one line that the person types in a new chat of that window to start the runner, with the Story key, and the family of the model as a part to fill.
- S4. For a Story without a work record, the status and the command that gives the next step name the intake as the next stage, with its line, and end in no configuration error. A test starts from a key that has no record.
- S5. The same command, with an option for the end of a Story, removes its worktree when the default branch of the remote holds the head of its branch and the working tree is clean. It refuses a worktree with uncommitted or unpushed work and names what is there. It never deletes a branch on the remote.
- S6. Every script of the workflow and every skill that runs Python or the tests uses the interpreter named in the local settings, never one found on the path. The check of the setup names that interpreter by its role and warns when it lives inside another worktree.
- S7. The setup guide says, where a person keeps the edits of a stage in the editor, to keep them and never to undo them, because the stage has committed them. If the editor has a setting that keeps the edits of an agent without asking, the guide names it as an option.
- S8. The README, the setup guide and the skill of the runner give the command of S1 as the way to start a Story, and the line of S4 for a Story without a record. The general document check passes.

The list of B12, the stages and their record
- T1. By decision 31a of the lead, of 11 Dec, a code Story stops for the approval of a person at two places, as a documentation-only Story does: the brief, which gives the scope and the plan together with the decisions and the open questions, and the approval of the outside writes. The implement, test and review stages ask for no approval. A stop still comes, with its reason and the line for the person, for an open question, a request to change the scope, a failing test that is not in the file of known failures, or a stage-end check that the stage cannot make pass. The review still starts in a new chat on the other model family. A test runs a code Story from a key without a work record to the stop before the outside writes, and finds three stops in this order, the brief, the change of family and the outside writes, and no other.
- T2. The status, the runner and its skill, the skill of each stage, the README and the setup guide give the brief as the first stop of every Story, and the stops of T1 as the only ones. The general document check passes.
- T3. A gate line in the log of a Story that the approve command did not write is refused by the stage-end check and by the pre-commit hook, which name the line. A test seeds a gate line written into the log by hand, as the review stage did in the pilot.
- T4. No stage runs in a subagent. The runner and the skill of each stage say so, and no agent file of the repository offers itself for the work of a stage. The log entry of each stage records whether it ran in the main session, and a stage handed to a subagent is an event.
- T5. Each stage commits its code and tests first, if it has any, then derives its events and commits its record, and only then runs its stage-end check, which writes no file. A test of the implement stage passes the check at its first run.
- T6. By decision 29, all that a stage writes under the work record of its Story, with its evidence, its log entry and its events, goes into one commit, beside the commits of code and tests. A test runs a Story and counts one such commit for each stage.
- T7. The intake reads the line on the team rules that every Story carries as a reference and not as a dependency: it looks for no dependency in Jira for it and writes nothing about it to Jira. A test starts from the text of a Story with that line.
- T8. Events carry their cause. From the log, the script derives a failed check with the name of the check and its reason, and a correction asked at an approval. Each stage writes the events that a script cannot see, such as a refused start, a stage handed to a subagent, a gate line removed, a check run on another interpreter, or an outside write before the last push. At each stop the person is shown the one line that adds an event. A test seeds each kind.
- T9. Each reading in the retro cites the line of the log or of the events behind it. The retro command refuses a reading without one, and a test seeds such a reading.

Beside the lists
- Y1. Whether the command line of the editor is found on this machine, without opening a window.
- Y2. What a commit gets from the hooks in a scratch clone of this branch where the setup has not run.
- Y3. Nothing in the tree still names the agent files that B12 removed.
- Y4. Where the line that adds an event is shown at each stop, and which test shows it.

Known. Do not report these again.
- The worktree of the round holds no tokens, and the interpreter of its local settings lives in another worktree; the check of the setup says so, as S2 and S6 ask.
- The agent files of the Story workflow were removed on purpose, as the strongest form of T4.

The report
Write one new file in the record of the workflow, review-AP-2026-12-11-04.md, in the form of the earlier reports there: for each check its answer and its evidence, and each finding with an id from RE-1 on, its kind, its file and line, what is wrong and what is needed. A finding is blocking when a check is PARTLY or NOT MET; when a test passes although the behaviour that it names is removed; when a test that you run fails; when a test was removed or weakened and no check asked for it; or when a skill tells a session to do what the code refuses. Every other finding is a note. The verdict is FAIL if and only if a blocking finding is open. Then write your entry and your events into the record of the workflow, as its rule asks of a re-check, with the id of this prompt in the first line of the entry. No file that you write gains a token, a host name, an e-mail address or the name of a person. Before you commit, run the document check of the workflow on what you wrote and correct what it reports there. Commit these files with ASKTD-79 in the subject and without a trailer, and push the branch without force to the remote branch of the same name. Rewrite no commit. Write nothing else to GitHub or to Jira.

Show me in at most 30 lines: the id of this prompt; the commit that you checked; one line for each of the four groups of checks that names every check that is not MET, with its answer; each blocking finding in one line, with its id and its file; the number of notes; the verdict; the name of the report file and its commit; and the result of git status --short.
