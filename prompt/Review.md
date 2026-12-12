Correction run F5A for ASKTD-79: the ten blocking findings of C7A, RE-1 to RE-10, on the branch of the build round.

This is a correction run of the Story workflow itself, not a Story stage: no slash command and no gate. It corrects what the report of C7A found, and writes its entry and its events into the record of the workflow.

The id of this prompt is AP-2026-12-12-01. Start your answer with it.

Rules for this run
- The branch of ASKTD-79 of the build round is checked out in the worktree of the round: find it with git worktree list, whatever folder this chat was opened in, and work there. Fetch first. If that worktree is not clean or not at the head of the remote branch of the same name, stop and tell me what differs, by path. Change nothing in the other worktrees and nothing in the application. Work in this session, without subagents.
- Do not try to find out which model you run on, and do not list or print environment variables.
- Never open, view, search, list or print an environment file, with any tool or command.
- If a command is refused, try no other route: say in one line what was refused and what it leaves open.
- Make no call to the real GitHub or the real Jira, not even a read. Run the commands of the workflow on no real branch and no real pull request.
- Read first: the report of C7A, review-AP-2026-12-11-04.md, and the report of C7B, review-AP-2026-12-11-05.md, in the record of the workflow; a later run corrects the findings of C7B. Then docs/work/README.md and the files that it names, and the code and the tests that each finding names.
- Before the first commit, read what the pre-commit hook and the commit message hook do on this branch. If they would refuse a commit of this run, stop and tell me why. Never bypass a hook.
- Keep every file inside its limit and raise no limit. Where a skill or the README has no room, put the detail into a file under docs/work/ that it names, and keep the rule itself in the skill.
- Standard library only, and no network in a test: made-up clients stand in for GitHub and Jira, and a made-up repository with a made-up remote stands in for git. For each finding, show in a scratch copy outside the repository that its test now fails when the behaviour is removed, as the report showed that it did not; remove the scratch copies at the end. Run focused tests while you work, one test process at a time, and the whole suite of the agent tools once at the end, alone.
- Commits with ASKTD-79 in the subject and without a trailer. Rewrite no commit.
- Work through to the end in one turn: give no interim report and do not wait for a word of mine.

The findings. Each is corrected when what follows holds.
- RE-1. A rule that stands in several skills stands once, in a file under docs/work/ that each of those skills names, and a test fails when a skill no longer names it. Where a skill has to keep the words of a rule, a test asserts them in that skill. Prefer the first form: it also gives room under the line limits.
- RE-2. The skill of the runner and the skill of the review hold the agreed words on the model family: the family is the one that the person gives, or the words not confirmed. A test asserts those words exactly, so that a skill that tells a session to look for its model in any way fails it.
- RE-3. Each test module of the agent tools runs alone by its qualified name from the root of the repository, the settings tests that the report names included; a test or the documented test command shows it.
- RE-4. The test of S1 moves the default branch of the made-up remote after the tracking ref of its fixture is set, and asserts that the new Story branch starts at the newly fetched commit.
- RE-5. A correction of check S2 by the planning session, told to the lead on 11 Dec: when no interpreter is known before the worktree is made, the start refuses before it makes anything, and its message names the file to fix and the line to run again. A missing token, which only the new worktree can show, keeps the worktree, as S2 says. A test shows each of the two cases, and the setup guide says the same.
- RE-6. The test of the end in S5 moves the default branch of the made-up remote from a second clone before the end runs, and asserts that the end fetches and then removes the clean, merged worktree.
- RE-7. A test asserts the contract of the two stops, the brief and the outside writes, in the status, the runner and its skill, the skill of each stage, the README and the setup guide; a stage skill that asks for another approval fails it.
- RE-8. The test of T4 reads every agent file of the repository, whatever its name, and fails on one that offers the work of a Story stage; a seeded agent file under another name shows it.
- RE-9. The test of T6 seeds evidence and an event for each stage that it runs, and asserts that the one commit of the record of each stage holds every changed path of the record and leaves a clean tree.
- RE-10. A test asserts, for each stop that Y4 of the report names, that the line that adds an event stands in the skill at that stop. The test of the command itself stays.
- Z3, from the report of C7B. If the folder of a Story worktree carries the word round, which belongs to the worktree of this build round only, the start names the folder by the key alone, and a test shows the name.

Then
- Write your entry and your events into the record of the workflow, with the id of this prompt in the first line of the entry. The entry answers each finding by its id: corrected or not, the test that shows it, and how that test failed in the scratch copy without the correction. A finding that cannot be corrected without a decision of the person stays open, with its reason; correct the others.
- Commit, and push the branch without force to the remote branch of the same name. Write nothing to GitHub or to Jira beyond that push. If the push is refused, say so in one line and stop.

Show me in at most 26 lines: the id of this prompt; the commit that you started from and your commits; one line for each of RE-1 to RE-10 and Z3, with corrected or not, its test, and how that test failed without the correction; the number of tests and the run time of the suite alone; each difference between the code, the reports and this prompt; the line counts of the README, of the setup guide and of every skill that changed; whether the push went through; and the result of git status --short.
