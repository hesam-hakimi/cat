Build step B13 for ASKTD-79: the outside writes of the pull request stage, the status on the last commit, and a Jira comment at each important step. It is the third step of the build round after the second pilot.

This is a build step of the Story workflow itself, not a Story stage: no slash command and no gate. It writes its entry and its events into the record of the workflow, as B12 did.

The id of this prompt is AP-2026-12-11-02. Start your answer with it.

Rules for this run
- Work in the worktree of the round, found by its role with git worktree list, on the branch of ASKTD-79 of this round. After a fetch it has to be clean and at the head of its remote branch; if not, stop and say what differs. Change nothing in the other worktrees.
- Do not try to find out which model you run on, and do not list or print environment variables.
- Never open, view, search, list or print an environment file, with any tool or command.
- If a command is refused, try no other route: say in one line what was refused and what it leaves open.
- Make no call to the real GitHub or the real Jira, not even a read.
- Read first: docs/work/README.md and the files that it names, the runner and its skill, the skill of the pull request stage, gh_api.py and jira_api.py with their templates, the check of a description, the approve command, the events and the retro, and their tests. Keep the conventions of the code, and name every difference between the code and this prompt in your summary.
- Before the first commit, read what the pre-commit hook and the commit message hook do on this branch. If they would refuse a commit of this step, stop and tell me why. Never bypass a hook.
- Keep every file inside its limit and raise no limit. Where a skill or the README has no room, put the detail into a file under docs/work/ that it names, and keep the rule itself in the skill.
- Standard library only. A unit test for every check below, without network: made-up clients stand in for GitHub and Jira, and a made-up repository with a made-up remote stands in for git. Run focused tests while you work, and the whole suite of the agent tools once at the end, alone.
- Commits with ASKTD-79 in the subject and without a trailer. Rewrite no commit.
- Work in this session, without subagents.

The checks. The run is done when each of them holds. The re-check on the other model family will use the same list.
- U1. After the approval of the outside writes, the pull request stage writes the retro, and the retro and the record of the session of the runner are committed and pushed before the commit status is set. The status goes on the last pushed commit, and no commit of the workflow follows it. By decision 28 of the lead, of 10 Dec, the retro stays in this stage and a person merges. A test with made-up clients runs the stage to the end of the run and finds the status on the head of the remote branch. This answers finding 7.
- U2. A read-only command of the GitHub helper shows the statuses of a commit, by default the head of the pull request of a Story, and writes nothing. A test shows it on a made-up client.
- U3. The description of the pull request cites the verification of its own stage, the newest, run on a clean tree, and no older one. The check of a description refuses a description that cites an older verification or a run on a dirty tree; a test seeds the evidence line of the pilot. This answers finding 6.
- U4. The last message of the pull request stage tells the person to mark the draft ready for review and says that the host then requests the code owners; it asks for no request of reviewers by hand.
- U5. By decision 27 of the lead, of 10 Dec, the workflow comments in Jira at the end of each stage, at each approval, at each correction round and when the pull request is opened. Each comment comes from a fixed template without free text and names the stage and its place among the stages, such as stage 3 of 6. The writes of the intake to Jira stay. A comment that fails stops no stage: it becomes an event with its reason, and the next stop names it. A test with a made-up Jira client runs a Story with one correction round and finds each of these comments once, in order.
- U6. The README, the setup guide, the runner and its skill, and the skill of each stage say the same as U1 to U5. The general document check passes.

Then
- Write the entry of this build step and its events into the record of the workflow. Commit, and push the branch without force to its remote branch. Write nothing else to GitHub, and nothing to Jira. If the push is refused, say so in one line and stop.

Show me in at most 26 lines: the id of this prompt; the head of the branch before and after, by its first seven characters; the commits; for each check U1 to U6 the word met or not met, with the test or the observation that shows it; the number of tests and the run time of the suite; each difference between the code and this prompt; the line counts of the README, of the setup guide and of every skill that changed; whether the push went through; and the result of git status --short.
