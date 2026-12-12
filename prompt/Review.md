Re-check C8 for ASKTD-79: the short re-check of the two correction runs of the build round, F5A and F5B, with the general checks and the whole suite, on the other model family.

This is a re-check, not a Story stage and not a build step: no slash command and no gate. It corrects nothing. It writes one report, its entry and its events into the record of the workflow.

The id of this prompt is AP-2026-12-12-04. Start your answer with it.

Rules for this run
- Do not try to find out which model you run on, and do not list or print environment variables. For the model line of your own entry write the words not confirmed.
- The branch of ASKTD-79 of the build round is checked out in a linked worktree whose folder name ends in -round, and its head is the commit that begins 406e70e, the commit of F5B. Find that worktree with git worktree list, whatever folder this chat was opened in, and read there. The main folder holds an older branch of ASKTD-79 and is not it. Fetch first. If the worktree of the round is not clean or not at the head of the remote branch of the same name, stop and tell me what differs, by path. Change nothing in the other worktrees and nothing in the application. Work in this session, without subagents.
- Never open, view, search, list or print an environment file, with any tool or command.
- Change no file of the workflow and no test: a later run corrects what you find. The only files that you write are your report, your entry and your events. For a trial, use a scratch copy in a temporary folder outside the repository, and remove it at the end.
- Make no call to the real GitHub or the real Jira, not even a read. Use dry runs and made-up clients only, and run the commands of the workflow on no real branch and no real pull request.
- Run one test process at a time: start no test while another test run is active.
- If a command is refused, try no other route: say in one line what was refused and what it leaves open.
- Work through to the end in one turn: give no interim report and do not wait for a word of mine.

What this is
The build round after the second pilot was built in four steps, B11 to B14, and re-checked in two halves, whose reports hold fourteen blocking findings: RE-1 to RE-10 in review-AP-2026-12-11-04.md, and RF-1 to RF-4 in review-AP-2026-12-11-05.md. Two correction runs followed on the family of the build. F5A, AP-2026-12-12-01, corrected RE-1 to RE-10 and Z3 of the second report; F5B, AP-2026-12-12-02, corrected RF-1 to RF-4 and Z1. Each reports every finding as corrected, with a test that failed without its correction, and nobody has verified that. You are the independent reader of the corrections, meant for the other family. The first half of the re-check probably ran on the family of the build, so where a correction touches B11 or B12, read the check that it serves as well.

Read first
The two reports and the entries of F5A and F5B in the record of the workflow. Then docs/work/README.md and the files that it names, the file of shared rules of the stages among them.

How to check
For each finding: read what the report asked for, the answer of the correction run, the code and the skill text that should hold it, and the test that should show it, and run that test on its own. Then remove or break the behaviour in the scratch copy and run the test there: a test that still passes is a finding. Answer MET, PARTLY or NOT MET, with the file and the test as evidence. Where an answer says one thing and the code does another, say so. Two corrections change a check by the word of the planning session, and their words count: for RE-5, the start refuses before it makes anything when no interpreter is known, with the file to fix and the line to run again, and keeps the worktree after a missing token; for Z3, the folder of a Story worktree holds the key alone.

General checks
- G1. The whole suite of the agent tools, once and alone. Before it, the free space of the drive of the temporary folder; after it, whether it left folders of its fixtures there. Give the number of tests and the run time; all pass. The check of the verification that runs the whole suite has a time limit of 1800 seconds, and the suite alone has to stay under half of it: it took 771.1 seconds in C7B, 899.0 in F5A and 1232.9 in F5B. Name the ten slowest tests with their times, if the test runner of the interpreter can list them in the same run, and otherwise say so.
- G2. Since the commit that begins c41a95d no test of the agent tools was removed and no body of an existing test was weakened, apart from the tests that a finding asked to turn round. For each turned test, name the test that still shows the passing case of the old one.
- G3. The line limits hold: the README of the workflow 350 lines, SETUP.md 60, a skill 120; give the count of each. Each rule that stands in the file of shared rules of the stages is named by every skill that needs it, and a test fails when one of those skills stops naming it.
- G4. No token, host name, e-mail address or name of a person stands in a line that this branch adds against the commit of the default branch that begins 1e45d1c; say how you searched, and where you find such a value, name the file and the line and do not repeat the value. No code that this branch adds reads, prints, logs or copies a token or an environment file, apart from the settings code and the setup command. No skill and no script tells a session to find out its model.
- G5. Against the commit that begins 1e45d1c, this branch changes only paths under docs/work/, .github/, .githooks/ and scripts/agent/, and the attributes file of git; name every other path and every file that it removes. Then say whether the default branch of the remote has moved since that commit, and whether a merge of this branch with its head is clean: compute it with git merge-tree, without a checkout.

The list of F5A, each corrected when what follows holds
- RE-1. A rule that stands in several skills stands once, in a file under docs/work/ that each of those skills names, and a test fails when a skill no longer names it; where a skill keeps the words of a rule, a test asserts them in that skill.
- RE-2. The skill of the runner and the skill of the review hold the agreed words on the model family: the family is the one that the person gives, or the words not confirmed. A test asserts those words exactly.
- RE-3. Each test module of the agent tools runs alone by its qualified name from the root of the repository.
- RE-4. The test of S1 moves the default branch of the made-up remote after the tracking ref of its fixture is set, and asserts that the new Story branch starts at the newly fetched commit.
- RE-5. The start, as said above under How to check, with a test of each of the two cases; the setup guide says the same.
- RE-6. The test of the end in S5 moves the default branch of the made-up remote from a second clone before the end runs, and asserts that the end fetches and then removes the clean, merged worktree.
- RE-7. A test asserts the contract of the two stops, the brief and the outside writes, in the status, the runner and its skill, the skill of each stage, the README and the setup guide.
- RE-8. The test of T4 reads every agent file of the repository, whatever its name, and fails on one that offers the work of a Story stage.
- RE-9. The test of T6 seeds evidence and an event for each stage that it runs, and asserts that the one commit of the record of each stage holds every changed path of the record and leaves a clean tree.
- RE-10. A test asserts, for each stop that Y4 of the first report names, that the line that adds an event stands in the skill at that stop.
- Z3. The folder of a Story worktree holds the key alone, and a test shows the name.

The list of F5B, each corrected when what follows holds
- RF-1 to RF-4. Each holds what its entry in the second report says is needed, and the check that it names, U1, U2, V4 or U5, is met as B13 and B14 gave it. For RF-3 in particular: no answer that the comment round posts can carry a URL, a value shaped like a credential, or a configured token, and the configured tokens reach the step that prepares the round; a test seeds each case.
- Z1. No rule of U1 to U5 stands word for word in several skills; each stands once in the file of shared rules of the stages, named by the skills that need it.

Known. Do not report these again.
- The worktree of the round holds no tokens, and the interpreter of its local settings lives in another worktree; the check of the setup says so.
- The agent files of the Story workflow were removed on purpose.

The report
Write one new file in the record of the workflow, review-AP-2026-12-12-04.md, in the form of the two reports: for each check its answer and its evidence, and each finding with an id from RG-1 on, its kind, its file and line, what is wrong and what is needed. A finding is blocking when a check is PARTLY or NOT MET; when a test passes although the behaviour that it names is removed; when a test that you run fails; when a test was removed or weakened and no finding asked for it; or when a skill tells a session to do what the code refuses. Every other finding is a note. The verdict is FAIL if and only if a blocking finding is open. Then write your entry and your events into the record of the workflow, as its rule asks of a re-check, with the id of this prompt in the first line of the entry. No file that you write gains a token, a host name, an e-mail address or the name of a person. Before you commit, run the document check of the workflow on what you wrote and correct what it reports there. Commit these files with ASKTD-79 in the subject and without a trailer, and push the branch without force to the remote branch of the same name. Rewrite no commit. Write nothing else to GitHub or to Jira.

Show me in at most 30 lines: the id of this prompt; the commit that you checked; the answer to G1 in at most four lines; one line for each of the three groups of checks that names every check that is not MET, with its answer; each blocking finding in one line, with its id, its file and what is wrong in a few words; the number of notes; the verdict; the name of the report file and its commit; and the result of git status --short.
