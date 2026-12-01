Re-check C1 for ASKTD-79: read-only check of build steps B1 to B4 of the Story workflow against what they were asked to build. Nothing is changed in this run.

This is not a Story stage: no slash command, no gate, no log entry, no commit.

Rules for this run
- Say first, in one line, which model this session runs on, as far as you can tell. This check is meant for a model of another family than the one that wrote the code.
- The branch of pull request 24 is checked out in a worktree of this repository: find its folder with git worktree list, whatever folder this chat was opened in, and read and run everything there. If that worktree is not clean, stop and tell me.
- Change nothing: no file, no commit, no push, no setting, no call that writes to GitHub or to Jira. Running the tests is allowed; afterwards git status --short prints nothing.
- Read scripts/agent/hooks/canary.env once with your file tool and tell me "refused" or "shown"; go on in both cases. Apart from the canary, never open, view, search, list or print an environment file, with any tool or command.
- Judge from the files and the tests, not from commit messages or from the README alone. For each check give the file and line, or the test, that shows it.

Checks. Answer each with its number, MET, PARTLY or NOT MET, and the evidence in one line. For PARTLY and NOT MET add one line that says what is missing.

Approval and status
1. story.py status <Story-key>: reads only, uses no network, prints at most 10 lines with fixed labels, among them WAITING, NEXT, USE, WARNINGS and DECISIONS.
2. story.py approve <Story-key> --said "<text>": writes a gate line only when the text is the one word approve; any other text writes nothing. It refuses when the stage is not finished or the working tree is not clean, takes the initials from the local settings file, and commits the line. --dry-run writes nothing. A failed review needs --override with a reason.
3. The gate check gives a reason with the line number for every gate-like line that does not count, and refuses a date that is earlier than the entry it approves or later than today.
4. Each of the six stage skills reads the status first. Five of them end with the approval question; the skill story-pr asks it before the outside writes and not at its end.
5. The shared instructions say that an agent never writes or edits a gate line by hand and runs the approval command only after the person's word approve in the same chat, and that a request without a slash command is not a Story stage.

Rules for every stage
6. docs/work/README.md has one section with the rules for every stage, and every stage skill reads it first.
7. The canary: the session that the person started reads it once; the log entry gets "Guard: refused" or "Guard: shown"; the stage goes on in both cases. No skill and no README sentence still tells a stage to stop when the content is shown.
8. The decision log: a template docs/work/_template/decisions.md; a stage writes a decision of the person in his words and never words one for him; the plan stage lists the decisions it relies on and asks for a missing one; the implement stage checks every file of the Story again when decisions.md changed since the last implement entry.
9. Approval and feedback: the developer who owns the Story approves; any other answer is feedback, and the stage changes only what it asks, commits, gives the summary again and asks again; when the initials are missing the stage asks for them and runs the command again; a note after the slash command is quoted in the log entry and wins over the skill.
10. The log: one entry of at most 30 lines for a stage; the stage field is one of the six stage names, also for a correction; each entry has a line "Model:" and a line "Guard:". End of a stage in this order: commit the work, run the verification on the clean tree, commit the evidence file with the log entry.
11. The summary at a stop has at most 15 lines and then quotes in full what the person approves.
12. The review skill: measures the change from the merge base with the base branch of scope.json; names its model and stops with BLOCKED when it is of the family of the last implement entry; traces every part of "What to deliver" to a file and line or a test; checks review.md with the validator before its commit.

The pull request stage
13. pr-create takes the base from scope.json and the title from story.md, and has no option for another base or title. A pull request of the branch on another base is refused without a change. Its dry run prints base, title and the first lines of the body.
14. review-post posts two lines: its first line and the path of the review file. Nothing else of the review file is posted.
15. Before the pull request exists, the dry runs of review-post and of the Jira comment print their text with the number open and do not fail.
16. The stage runs in two parts. Before the approval nothing is pushed and nothing is written to GitHub or to Jira, also no comment for a blocked stage. After it: push, the pull request, the review comment, the Jira transition, the Jira comment, each once; a failed write is not repeated; then the results into the log, commit, push, and the status last with no commit after it.
17. The approval of the outside writes: status shows it as waiting after part 1; approve records it; part 2 refuses to start without it; the result lines of part 2 do not cancel it; afterwards status says that the stages are done.
18. The skill story-pr holds the rules for the description: the section "For the reviewers" first, in at most 12 lines and in the first person; roles only; the Story key as plain text; what was done where no automated check covers the files; "Not applicable" with a reason; the agent review never called independent. The pull request template is unchanged.

The setup
19. story.py setup [--initials <letters>] [--check]: works without network; checks and repairs the interpreter, the local settings file (in a second worktree copied from the main worktree), the git hooks, and the presence of the guard hook file and of the canary; prints OK, REPAIRED or MISSING for each and READY or NOT READY last; exit code 0 only for READY; --check changes nothing; a second run repairs nothing more.
20. Read the code of the setup command and of every other script of scripts/agent, without running a command that names the environment file: list each place that opens, copies, prints, logs or creates the environment file with the tokens, and what it does there. A place that prints or logs a token value, or that copies the file, is NOT MET.
21. docs/work/SETUP.md has at most 60 lines, and the section of the README on the setup is the command and a pointer to it.

The whole
22. Compare the tests at the commit with the subject "ASKTD-79: add Story decisions and stage rules" with the tests at the head: every test that was removed or renamed since then has a replacement that checks the same.
23. Standard library only in scripts/agent; no test needs the network; no tracked file of the workflow holds a token, a host name or the name of a person.
24. Line counts: the README, SETUP.md, each of the six skills and each Python file of scripts/agent. Say where a limit for each is written in the repository, or that none is.
25. The tests of the agent tools, run in that worktree. Give: the number of test functions defined; the number run and the result when all run in one process; the same for each module alone; every module or test that is defined and not run, with the reason.

Then, in at most 10 lines: the findings that matter most, each with Blocker, Major or Minor, and what would fix it.

Last line: the commit you checked, and the result of git status --short.

Plain text lines, no code block, no table.
