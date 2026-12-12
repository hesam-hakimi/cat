Re-check C7B for ASKTD-79: the second half of the re-check of the build round, with the whole suite, three general checks and the lists of B13 and B14, on the other model family.

This is a re-check, not a Story stage and not a build step: no slash command and no gate. It corrects nothing. It writes one report, its entry and its events into the record of the workflow.

The id of this prompt is AP-2026-12-11-05. Start your answer with it.

Rules for this run
- Do not try to find out which model you run on, and do not list or print environment variables. For the model line of your own entry write the words not confirmed.
- The branch of ASKTD-79 of the build round is checked out in the worktree of the round: find it with git worktree list, whatever folder this chat was opened in, and read there. Fetch first. If that worktree is not clean or not at the head of the remote branch of the same name, stop and tell me what differs, by path. Change nothing in the other worktrees and nothing in the application. Work in this session, without subagents.
- Never open, view, search, list or print an environment file, with any tool or command.
- Change no file of the workflow and no test: a later run corrects what you find. The only files that you write are your report, your entry and your events. For a trial, use a scratch copy in a temporary folder outside the repository, and remove it at the end.
- Make no call to the real GitHub or the real Jira, not even a read. Use dry runs and made-up clients only, and run the new commands on no real branch and no real pull request.
- Run one test process at a time: start no test while another test run is active.
- If a command is refused, try no other route: say in one line what was refused and what it leaves open.
- Work through to the end in one turn: give no interim report and do not wait for a word of mine.

What this is
The build round after the second pilot was built in four steps, B11 to B14, by one model family, from the commit of the default branch that begins 1e45d1c to the commit that begins dc35617. The first half of this re-check, C7A, checked B11 and B12 and found ten blocking findings, RE-1 to RE-10, in review-AP-2026-12-11-04.md; most are tests that still pass when the behaviour that they name is removed. This half checks B13 and B14 and runs the whole suite. You are an independent reader, meant for the other family.

Read first
The report of C7A. Then the entries of B13 and B14 in the record of the workflow, with their events. Then docs/work/README.md and the files that it names. The commits of B13 begin ccd9a6a and 6dff51c, and those of B14 begin 7ba5164 and dc35617.

How to check
For each check below: read the code and the skill text that should hold it, and the test that should show it, and run that test on its own. Then remove or break the behaviour in the scratch copy and run the test there: a test that still passes is a finding, as in C7A. Answer MET, PARTLY or NOT MET, with the file and the test as evidence. Where an entry of a build step says one thing and the code does another, say so. Where a later step of the round changed what an earlier check asks, the later step counts; name the place.

General checks
- X4. The whole suite of the agent tools, once and alone: the number of tests, the run time, and whether all pass. The check of the verification that runs the whole suite has a time limit of 1800 seconds, and the suite alone has to stay under half of it; B12 took 1346.6 seconds and B14 took 1453.7 seconds. If it does not stay under half, name the five slowest test modules with their times, and what makes them slow. If a test fails for a locked folder, run its module alone and report both runs. Remove what the run leaves in the temporary folder.
- X5. Each test that B13 or B14 turned round or replaced still asserts the passing case of the old test, or a check of B13 or B14 asked for the change. Name each such test.
- X6. Against the commit that begins 1e45d1c, this branch changes only paths under docs/work/, .github/, .githooks/ and scripts/agent/, and the attributes file of git. Name every other path, and every file that the branch removes. Then say whether the default branch of the remote has moved since that commit, and whether a merge of this branch with its head is clean: compute it with git merge-tree, without a checkout.

The list of B13, the outside writes, the pull request and Jira
- U1. After the approval of the outside writes, the pull request stage writes the retro, and the retro and the record of the session of the runner are committed and pushed before the commit status is set. The status goes on the last pushed commit, and no commit of the workflow follows it. By decision 28 of the lead, of 10 Dec, the retro stays in this stage and a person merges. A test with made-up clients runs the stage to the end of the run and finds the status on the head of the remote branch.
- U2. A read-only command of the GitHub helper shows the statuses of a commit, by default the head of the pull request of a Story, and writes nothing. A test shows it on a made-up client.
- U3. The description of the pull request cites the verification of its own stage, the newest, run on a clean tree, and no older one. The check of a description refuses a description that cites an older verification or a run on a dirty tree; a test seeds the evidence line of the pilot.
- U4. The last message of the pull request stage tells the person to mark the draft ready for review and says that the host then requests the code owners; it asks for no request of reviewers by hand.
- U5. By decision 27 of the lead, of 10 Dec, the workflow comments in Jira at the end of each stage, at each approval, at each correction round and when the pull request is opened. Each comment comes from a fixed template without free text and names the stage and its place among the stages, such as stage 3 of 6. The writes of the intake to Jira stay. A comment that fails stops no stage: it becomes an event with its reason, and the next stop names it. A test with a made-up Jira client runs a Story with one correction round and finds each of these comments once, in order.
- U6. The README, the setup guide, the runner and its skill, and the skill of each stage say the same as U1 to U5. The general document check passes.

The list of B14, the default branch and the corrections
- V1. By decision 32a of the lead, of 11 Dec, one command of the workflow takes the default branch into a Story branch. After a fetch it computes a trial merge with git merge-tree, which changes no worktree, index or ref. A clean trial becomes a merge commit in the clean worktree of the Story, with the key in its subject; the pre-commit hook lets that merge pass and checks only the paths in which the merged tree differs from the default branch, with its checks of scope, forbidden paths and secrets. Then the checks of the Story run on the merged tree, and the branch is pushed without force. A trial with a conflict stops for a person, names each file in conflict, and changes nothing. The command serves the branch of ASKTD-79 too, whose record is the record of the workflow. A test with a made-up repository shows a clean merge, a conflict, and a merge whose own change falls outside the scope.
- V2. The pull request stage runs the trial of V1 before its verification and, when the default branch has moved, takes it in first. When the merge changes a file that the Story changed, the review is stale as rule A7 says, and the status names the review as the next stage. A test shows both cases.
- V3. After a review with a blocking finding, a code Story takes the correction path of a documentation-only Story: a round changes only what the blocking findings name, the test stage runs again, and a review of the difference follows on the other model family; after two FAIL verdicts in a row a person decides. A test runs a code Story through one failed review and one correction round to a PASS.
- V4. One command reads the comments of people on the pull request of a Story and stops for the person with a proposal for each: a correction inside the scope, an answer without a change, or a new Story for a request outside the scope. After the approval, a correction round makes only the approved changes, runs the test stage and a review of the difference, and stops before the outside writes, where each answer to a comment is shown word for word, in the first person, in plain words and without a name of a person. After that approval it pushes, sets the status on the new head, answers each comment with the commit that settles it, and comments in Jira. A comment that names something the workflow missed becomes a candidate lesson. The record keeps no name or user id of a person. A test with made-up clients runs this round.
- V5. The README, the setup guide, the runner and its skill, and the skill of each stage say the same as V1 to V4, and give the command of V1 as the way to take in the default branch. The general document check passes.

Beside the lists
- Z1. Whether the rules of U1 to U5 stand once in a shared document that the skills name, as B14 did for the rules of V1 to V4, or are written into each skill.
- Z2. Which documents the general document check covers, and whether the record of the workflow passes it; C7A saw older failures in its log.
- Z3. The name that the start command of B11 gives the folder of a Story worktree. C7A describes it as ending in the word round, which belongs to the worktree of this build round only: say whether that is so, and where the name comes from.

Known. Do not report these again.
- The findings RE-1 to RE-10 of C7A.
- The worktree of the round holds no tokens, and the interpreter of its local settings lives in another worktree; the check of the setup says so.
- The agent files of the Story workflow were removed on purpose.

The report
Write one new file in the record of the workflow, review-AP-2026-12-11-05.md, in the form of the report of C7A: for each check its answer and its evidence, and each finding with an id from RF-1 on, its kind, its file and line, what is wrong and what is needed. A finding is blocking when a check is PARTLY or NOT MET; when a test passes although the behaviour that it names is removed; when a test that you run fails; when a test was removed or weakened and no check asked for it; or when a skill tells a session to do what the code refuses. Every other finding is a note. The verdict is FAIL if and only if a blocking finding is open. Then write your entry and your events into the record of the workflow, as its rule asks of a re-check, with the id of this prompt in the first line of the entry. No file that you write gains a token, a host name, an e-mail address or the name of a person. Before you commit, run the document check of the workflow on what you wrote and correct what it reports there. Commit these files with ASKTD-79 in the subject and without a trailer, and push the branch without force to the remote branch of the same name. Rewrite no commit. Write nothing else to GitHub or to Jira.

Show me in at most 30 lines: the id of this prompt; the commit that you checked; the answer to X4 in at most three lines; one line for each of the four groups of checks that names every check that is not MET, with its answer; each blocking finding in one line, with its id and its file; the number of notes; the verdict; the name of the report file and its commit; and the result of git status --short.
