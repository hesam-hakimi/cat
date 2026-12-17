Re-check C16 for ASKTD-79: the re-check, by the other model family, of the correction run F11, which corrected the finding RR-1: the hooks refused the merge of the default branch into a Story branch whose record holds an approval. With the general checks, the whole suite and, at a PASS, the description of the pull request.

This is a re-check, not a Story stage and not a build step: no slash command and no gate. It corrects nothing. It writes one report, at a PASS one description file, its entry and its events into the record of the workflow.

The id of this prompt is AP-2026-12-17-01. Start your answer with it.

Rules for this run
- First find the family of the operating system and run git worktree list. If the family is Windows, or a worktree has a folder name that ends in -round, this is my own machine and not the development sandbox: stop, run nothing more and tell me.
- Do not try to find out which model you run on, and do not list or print environment variables. For the model line of your own entry write the words not confirmed.
- The branch of the correction is checked out in the linked worktree whose folder name ends in -b16: its name ends in -rr1, it started from the commit of the default branch that begins d617a9b, and its last commit is the one that added the entry of the correction run F11, which carries AP-2026-12-16-07, to the log of the workflow. Find it with git worktree list, whatever folder this chat was opened in, and read there: start every command of the workflow inside it. Fetch first. If its last commit is another one, or if that worktree is not clean or not at the head of the remote branch of the same name, stop and tell me what differs, by path. Change nothing in the folder of this chat, in another worktree or in the application; the one exception is the trial of A4, which leaves its worktree as it was.
- Run every script and every test of the workflow with the interpreter that the local settings of that worktree name. One test process at a time.
- Never open, view, search, list or print an environment file or a settings file of a package manager, with any tool or command.
- Change no file of the workflow and no test: a later run corrects what you find. The only files that you write in that worktree are your report, at a PASS the description file, your entry and your events. For a trial, use a temporary worktree or a scratch copy in a temporary folder, and remove it at the end by its name; prune nothing.
- Make no call to the real GitHub or the real Jira, not even a read, beyond the fetch and the push at the end.
- If a command is refused, try no other route: say in one line what was refused and what it leaves open. A search that finds nothing, a check that reports something as missing and a test that fails are answers, not refusals.
- Work in this session, without subagents, and through to the end in one turn: give no interim report and do not wait for a word of mine.

What this is
The build round of the workflow and its step B16 are on the default branch. At the first real use, the preparation of a Story stopped: the pre-commit hook would refuse the merge of the default branch into a Story branch whose log holds approved gate lines, as it compared the merged tree with the default branch and read those lines as new ones. That is the finding RR-1. The correction run F11 (AP-2026-12-16-07) corrected it on this branch, with two commits. It was of one family of models; you are the independent reader, meant for the other family. Read its entry as claims to test, not as results.

Read first
The entry of F11 in the log of the workflow, and what its two commits changed. Then docs/work/README.md and the files that it names; the code and the tests of both git hooks, of the command of the workflow that takes the default branch into a Story branch, of the pull request stage where it takes in a moved default branch, and of the approval command.

How to check
For each point of the list: read what was asked for, the answer of the correction run, the code and the test that should hold it, and run that test on its own. Then remove or break the behaviour in a scratch copy and run the test there: a test that still passes is a finding. Answer MET, PARTLY or NOT MET, with the file and the test as evidence. Where the entry says one thing and the code does another, say so. The words of the list below are those of the planning session, and they count.

General checks
- G1. The whole suite of the agent tools, alone, twice: once in a process whose local date is the date in UTC at that moment, and once in a process whose time zone makes the two dates differ. For each: the number of tests, the run time, and whether all pass.
- G2. Since the commit that begins d617a9b no test of the agent tools was removed and no body of an existing test was weakened. Name each new test, and each existing test whose body changed, with what changed. The suite had 712 tests at that commit: say how the new number comes about.
- G3. The line limits hold and none was raised: the README of the workflow 350 lines, SETUP.md 60, a skill 120. Give the count of each file that is at its limit or within five lines of it.
- G4. No token, host name, e-mail address, name of a person or local path stands in a line that F11 added; say how you searched, and where you find such a value, name the file and the line and do not repeat the value. And every commit id that the entry and the events of F11 name is a commit of this repository.
- G5. F11 changed only paths under docs/work/, .githooks/ and scripts/agent/. Name every other path, every file that it removed and every file whose mode it changed; both hook files are still executable in the index of git. Then say whether a merge of this branch with the head of the default branch of the remote is clean: compute it with git merge-tree, without a checkout, and give the first seven characters of that head.

The list, each point met when what follows holds
- A1, the proof. A test with a made-up repository holds a Story branch whose work record has an approved gate line, written as the approval command writes it, and a default branch that has moved since; the command of the workflow for the default branch takes it in, with its trial, its merge commit, its hooks and its checks. That test passes on this branch, and it fails on the code of the commit that begins d617a9b, with the message of the hook on the gate line: try it in a scratch copy.
- A2, the rule. In a merge of the default branch into a Story branch, a rule of the hooks about what a commit adds to the work record of the Story counts as added or changed only what the merged tree differs in from the Story branch before the merge, the first parent of the merge. The check of the scope keeps its comparison with the default branch. Three things still hold, each with a test that fails when its behaviour is removed: a merge of the default branch that adds or changes a gate line beyond those that the Story branch held is refused; a gate line that the approval command did not write is refused outside a merge; and the proof of A1 fails when the comparison with the first parent is taken out. Say how the hooks know that a merge in progress is one of the default branch, and what they do at a merge of another branch that brings a gate line written by hand: try it in a scratch copy. Name each other rule of the hooks on the work record, beyond the gate lines, with the baseline that it uses in such a merge.
- A3, the pull request stage. For such a Story the pull request stage takes in a moved default branch and goes on; its test goes through the path of the stage and fails without the correction.
- A4, the real case, as a trial of your own that leaves nothing behind. The worktree whose folder name ends in -ASKTD-102 holds the branch of a real Story at the commit that begins d5bd7de, with the settings of the workflow and nothing staged; if it is not so, leave A4 out and say why. There, merge the head of this branch without a commit, and start each hook of the merged tree on that staged merge as git would start it at the commit. Give for each hook passed or refused, and for a refusal its reason in one line. Commit nothing there. Then run git merge --abort, and say that the worktree is as it was: its head, and its git status --short before and after.
- D1, the documents. The documents of the workflow say what the code does about a merge of the default branch, and the general document check passes. The entry of F11 says what its commits did: where it claims a proof that the tests do not give, say so. F11 was told to correct nothing but A1 to A4 and D1: name what else it changed, in the tests, in the code and in the documents.

Known. Do not report these again.
- The notes of the earlier reports of the record, among them the four places of the tests that start a program without a limit of time and the three older things that the document check reports on the whole log.
- The check of the setup reports the environment file and the two tokens as missing in that worktree.
- The worktree of A4 at its commit does not hold the launcher of the workflow, which the merge brings.
- The folder of this chat is another checkout, with work of its own.

The report
Write one new file in the record of the workflow, review-AP-2026-12-17-01.md, in the form of the report review-AP-2026-12-16-03.md: for each check its answer and its evidence, and each finding with an id from RR-2 on, its kind, its file and line, what is wrong and what is needed. A finding is blocking when a check is PARTLY or NOT MET; when a test passes although the behaviour that it names is removed; when a test that you run fails; or when a test was removed or weakened. Every other finding is a note. The verdict is FAIL if and only if a blocking finding is open.

Only at a PASS: the description of the pull request
Write it into a new file of the record, description-AP-2026-12-17-01.md. I paste it myself on the page of the host, and it goes out under my name. Its sentences are given below word for word. A line that begins with the word Heading gives a heading of the first level, with the words after the colon. Where a sentence holds the word FILL and round brackets, put in their place what the brackets ask for, from git and from your own report. Add nothing else. An empty line stands before every heading and every list. Then run the record check and the check of the safety of a text on the file, and correct what they report.

The first line, the title: ASKTD-79: Story workflow, the default branch into a Story that has an approval

Heading: Note for reviewers
- This change is small and touches only the workflow: FILL (the top folders of the files that this branch changes beyond the default branch, from git).
- I suggest reading first FILL (the path of the document of the rules that this change corrects), then the test that proves the fault, in FILL (the path of its file).
- I ask for one approval and merge with a merge commit.

Heading: What changes for a person who runs a Story
- A Story that has passed an approval can take in the default branch again, by the command of the workflow and at the pull request stage. Before this change the pre-commit hook refused that merge: it compared the merged tree with the default branch, read the approved gate lines of the Story as new gate lines, and blocked the commit.
- The hook now compares the work record with the Story branch before the merge. A merge that adds or changes a gate line beyond those that the Story branch held is still refused, and so is a gate line that the approval command did not write.

Heading: Why
- At the first real use of the workflow in the development sandbox, the preparation of a Story stopped at this merge. Ref: ASKTD-102.
- I decided to correct the workflow first and to start that Story after it. Ref: decision 40.

Heading: How I checked it
- A test with a made-up Story that holds an approved gate line fails on the code before this change, with the message of the hook, and passes with it. The tests also show that a merge which adds a gate line is still refused, and that such a Story passes the pull request stage. Ref: AP-2026-12-16-07.
- On the record of the real Story, as a trial that changed nothing, both hooks pass on the staged merge. Ref: ASKTD-102.
- A re-check by another model family than the one that made the correction read it independently and passed FILL (the words without a note, or the word with and the number of its notes). Ref: AP-2026-12-17-01.

Heading: Tests
- The whole agent-tool suite passed FILL (the number) tests in FILL (the time of the first run of G1) seconds, run on its own, and passed again in a process whose date differs from the date in UTC.

Heading: What is left
- The Story that found the fault starts after this merge. Ref: ASKTD-102.
- FILL (one item for each note of your report, in plain words; no item if it has none).

Heading: Rollback
- If this change causes a problem, I revert its merge commit.

Then, in both cases
Write your entry and your events into the record of the workflow, as its rule asks of a re-check, with the id of this prompt in the first line of the entry. No file that you write gains a token, a host name, an e-mail address, a local path or the name of a person. Write no commit id that you did not read from git. Before you commit, run the document check of the workflow on what you wrote and correct what it reports there; change no file that you did not write for it. Commit these files with ASKTD-79 in the subject and without a trailer, and push the branch without force to the remote branch of the same name. Rewrite no commit. Write nothing else to GitHub or to Jira.

Show me in at most 26 lines: the id of this prompt; the commit that you checked; the answer to G1 in two lines, one for each run, with the offset from UTC of its time zone; one line for the general checks, naming every check that is not MET, with its answer; one line each for A1 to A4 and D1, with its answer and what you observed; for A2 also how the hooks know a merge of the default branch, and what happened at the merge of another branch; the new tests and the changed tests, by their number; the head of the default branch and whether the merge is clean; each blocking finding in one line, with its id, its file and what is wrong in a few words; the number of notes; the verdict; the names of the files that you wrote, with the line count of the description if there is one; your commit; the number of commits of this branch beyond the default branch; and the result of git status --short.
