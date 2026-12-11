Build step B14 for ASKTD-79: a command that takes the default branch into a Story branch, and the correction path for code Stories. It is the fourth step of the build round after the second pilot.

This is a build step of the Story workflow itself, not a Story stage: no slash command and no gate. It writes its entry and its events into the record of the workflow, as B13 did.

The id of this prompt is AP-2026-12-11-03. Start your answer with it.

Rules for this run
- Work in the worktree of the round, found by its role with git worktree list, on the branch of ASKTD-79 of this round. After a fetch it has to be clean and at the head of its remote branch; if not, stop and say what differs. Change nothing in the other worktrees.
- Do not try to find out which model you run on, and do not list or print environment variables.
- Never open, view, search, list or print an environment file, with any tool or command.
- If a command is refused, try no other route: say in one line what was refused and what it leaves open.
- Make no call to the real GitHub or the real Jira, not even a read. Run the new commands on no real branch and no real pull request in this run.
- Read first: docs/work/README.md and the files that it names, the runner and its skill, the skill of each stage, story.py with the status and the approve command, the correction path of a documentation-only Story, the stage-end check, the hooks, gh_api.py and jira_api.py, the retro with its command for the comments of a pull request, and their tests. Keep the conventions of the code, and name every difference between the code and this prompt in your summary.
- Before the first commit, read what the pre-commit hook and the commit message hook do on this branch. If they would refuse a commit of this step, stop and tell me why. Never bypass a hook.
- Keep every file inside its limit and raise no limit. Where a skill or the README has no room, put the detail into a file under docs/work/ that it names, and keep the rule itself in the skill.
- Standard library only. A unit test for every check below, without network: made-up clients stand in for GitHub and Jira, and a made-up repository with a made-up remote stands in for git. Run focused tests while you work, and the whole suite of the agent tools once at the end, alone.
- Commits with ASKTD-79 in the subject and without a trailer. Rewrite no commit.
- Work in this session, without subagents.

The checks. The run is done when each of them holds. The re-check on the other model family will use the same list.
- V1. By decision 32a of the lead, of 11 Dec, one command of the workflow takes the default branch into a Story branch. After a fetch it computes a trial merge with git merge-tree, which changes no worktree, index or ref. A clean trial becomes a merge commit in the clean worktree of the Story, with the key in its subject; the pre-commit hook lets that merge pass and checks only the paths in which the merged tree differs from the default branch, with its checks of scope, forbidden paths and secrets. Then the checks of the Story run on the merged tree, and the branch is pushed without force. A trial with a conflict stops for a person, names each file in conflict, and changes nothing. The command serves the branch of ASKTD-79 too, whose record is the record of the workflow. A test with a made-up repository shows a clean merge, a conflict, and a merge whose own change falls outside the scope.
- V2. The pull request stage runs the trial of V1 before its verification and, when the default branch has moved, takes it in first. When the merge changes a file that the Story changed, the review is stale as rule A7 says, and the status names the review as the next stage. A test shows both cases.
- V3. After a review with a blocking finding, a code Story takes the correction path of a documentation-only Story: a round changes only what the blocking findings name, the test stage runs again, and a review of the difference follows on the other model family; after two FAIL verdicts in a row a person decides. A test runs a code Story through one failed review and one correction round to a PASS.
- V4. One command reads the comments of people on the pull request of a Story and stops for the person with a proposal for each: a correction inside the scope, an answer without a change, or a new Story for a request outside the scope. After the approval, a correction round makes only the approved changes, runs the test stage and a review of the difference, and stops before the outside writes, where each answer to a comment is shown word for word, in the first person, in plain words and without a name of a person. After that approval it pushes, sets the status on the new head, answers each comment with the commit that settles it, and comments in Jira. A comment that names something the workflow missed becomes a candidate lesson. The record keeps no name or user id of a person. A test with made-up clients runs this round.
- V5. The README, the setup guide, the runner and its skill, and the skill of each stage say the same as V1 to V4, and give the command of V1 as the way to take in the default branch. The general document check passes.

Then
- Write the entry of this build step and its events into the record of the workflow. Commit, and push the branch without force to its remote branch. Write nothing else to GitHub, and nothing to Jira. If the push is refused, say so in one line and stop.

Show me in at most 26 lines: the id of this prompt; the head of the branch before and after, by its first seven characters; the commits; for each check V1 to V5 the word met or not met, with the test or the observation that shows it; the number of tests and the run time of the suite; each difference between the code and this prompt; the line counts of the README, of the setup guide and of every skill that changed; whether the push went through; and the result of git status --short.
