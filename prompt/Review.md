Correction run F5B for ASKTD-79, started again: the four blocking findings of C7B, RF-1 to RF-4, in the worktree of the round, whose head begins 557d303.

This is a correction run of the Story workflow itself, not a Story stage: no slash command and no gate. It corrects what the report of C7B found, and writes its entry and its events into the record of the workflow. Its first start stopped in the main folder, which is not the worktree of the round, and changed nothing.

The id of this prompt is AP-2026-12-12-03. Start your answer with it.

Rules for this run
- The branch of ASKTD-79 of the build round is checked out in a linked worktree whose folder name ends in -round, and its head is the commit that begins 557d303, the commit of F5A. Find that worktree with git worktree list, whatever folder this chat was opened in, and work there. The main folder holds an older branch of ASKTD-79 and is not it. Fetch first. If the worktree of the round is not clean or not at the head of the remote branch of the same name, stop and tell me what differs, by path. Change nothing in the other worktrees and nothing in the application. Work in this session, without subagents.
- Do not try to find out which model you run on, and do not list or print environment variables.
- Never open, view, search, list or print an environment file, with any tool or command.
- If a command is refused, try no other route: say in one line what was refused and what it leaves open.
- Make no call to the real GitHub or the real Jira, not even a read. Run the commands of the workflow on no real branch and no real pull request.
- Read first: the report of C7B, review-AP-2026-12-11-05.md, and the entry of F5A, AP-2026-12-12-01, in the record of the workflow. Then docs/work/README.md and the files that it names, and the code and the tests that each finding names.
- Before the first commit, read what the pre-commit hook and the commit message hook do on this branch. If they would refuse a commit of this run, stop and tell me why. Never bypass a hook.
- Keep every file inside its limit and raise no limit. Where a skill or the README has no room, put the detail into a file under docs/work/ that it names, and keep the rule itself in the skill.
- Standard library only, and no network in a test: made-up clients stand in for GitHub and Jira, and a made-up repository with a made-up remote stands in for git. For each finding, show in a scratch copy outside the repository that its test now fails when the behaviour is removed; remove the scratch copies at the end. Run focused tests while you work, one test process at a time.
- The temporary space ran out once in F5A. Before the whole suite, give the free space of the drive of the temporary folder, and the number and size of the folders that the tests of the agent tools left in the temporary folder, found by the prefixes that their fixtures use. Remove those folders, and no other file. Then run the whole suite once, alone, and say whether it left any such folder.
- Commits with ASKTD-79 in the subject and without a trailer. Rewrite no commit.
- Work through to the end in one turn: give no interim report and do not wait for a word of mine.

The findings. Each is corrected when what follows holds.
- RF-1 to RF-4. Each holds what its entry in the report of C7B says is needed, and the check that it names, U1, U2, V4 or U5, is met as B13 and B14 gave it.
- Z1, from the report of C7B. If a rule of U1 to U5 still stands word for word in several skills after F5A, it stands once in the file of shared rules that F5A made, named by each of those skills and held by the test of RE-1.

Then
- Write your entry and your events into the record of the workflow, with the id of this prompt in the first line of the entry. The entry answers each finding by its id: corrected or not, the test that shows it, and how that test failed in the scratch copy without the correction. A finding that cannot be corrected without a decision of the person stays open, with its reason; correct the others.
- Commit, and push the branch without force to the remote branch of the same name. Write nothing to GitHub or to Jira beyond that push. If the push is refused, say so in one line and stop.

Show me in at most 24 lines: the id of this prompt; the commit that you started from and your commits; the free space, and the folders found and removed before the suite; one line for each of RF-1 to RF-4 and Z1, with what was wrong in a few words, corrected or not, its test, and how that test failed without the correction; the number of tests and the run time of the suite alone, and whether it left a folder; each difference between the code, the report and this prompt; the line counts of the README, of the setup guide and of every skill that changed; whether the push went through; and the result of git status --short.
