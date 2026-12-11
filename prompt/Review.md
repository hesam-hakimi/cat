Build step B12 for ASKTD-79: the stages and their record, with the two stops of decision 31a for a code Story. It is the second step of the build round after the second pilot.

This is a build step of the Story workflow itself, not a Story stage: no slash command and no gate. It writes its entry and its events into the record of the workflow, as B11 did.

The id of this prompt is AP-2026-12-11-01. Start your answer with it.

Rules for this run
- Work in the worktree of the round that B11 made, found by its role with git worktree list, on the branch of ASKTD-79 that B11 pushed. After a fetch it has to be clean and at the head of its remote branch; if not, stop and say what differs. Change nothing in the other worktrees.
- Do not try to find out which model you run on, and do not list or print environment variables.
- Never open, view, search, list or print an environment file, with any tool or command.
- If a command is refused, try no other route: say in one line what was refused and what it leaves open.
- Before the first change, compare the two commits of B11, which begin d3a811c and 41b71a5, with their base. Name each file in which nearly every line changed, and why. Where line endings are the only cause, give that file back the line endings that it had before B11, in a commit of its own that changes nothing else.
- Read first: docs/work/README.md and the files that it names, the runner and its skill, the skill of each stage, story.py with the status and the approve command, the stage-end check, the hooks, the scripts of the events and of the retro, and their tests. Keep the conventions of the code, and name every difference between the code and this prompt in your summary.
- Before the first commit, read what the pre-commit hook and the commit message hook do on this branch. If they would refuse a commit of this step, stop and tell me why. Never bypass a hook.
- Keep every file inside its limit and raise no limit. Where a skill or the README has no room, put the detail into a file under docs/work/ that it names, and keep the rule itself in the skill.
- Standard library only. A unit test for every check below, without network: made-up clients stand in for GitHub and Jira, and a made-up repository with a made-up remote stands in for git. Run focused tests while you work, and the whole suite of the agent tools once at the end, alone.
- Commits with ASKTD-79 in the subject and without a trailer. Rewrite no commit.
- Work in this session, without subagents.

The checks. The run is done when each of them holds. The re-check on the other model family will use the same list.
- T1. By decision 31a of the lead, of 11 Dec, a code Story stops for the approval of a person at two places, as a documentation-only Story does: the brief, which gives the scope and the plan together with the decisions and the open questions, and the approval of the outside writes. The implement, test and review stages ask for no approval. A stop still comes, with its reason and the line for the person, for an open question, a request to change the scope, a review with a blocking finding, a failing test that is not in the file of known failures, or a stage-end check that the stage cannot make pass. The review still starts in a new chat on the other model family. A test runs a code Story from a key without a work record to the stop before the outside writes, and finds three stops in this order, the brief, the change of family and the outside writes, and no other.
- T2. The status, the runner and its skill, the skill of each stage, the README and the setup guide give the brief as the first stop of every Story, and the stops of T1 as the only ones. The general document check passes.
- T3. A gate line in the log of a Story that the approve command did not write is refused by the stage-end check and by the pre-commit hook, which name the line. A test seeds a gate line written into the log by hand, as the review stage did in the pilot. This answers finding 5.
- T4. No stage runs in a subagent. The runner and the skill of each stage say so, and no agent file of the repository offers itself for the work of a stage. The log entry of each stage records whether it ran in the main session, and a stage handed to a subagent is an event. This answers finding 2.
- T5. Each stage commits its code and tests first, if it has any, then derives its events and commits its record, and only then runs its stage-end check, which writes no file. A test of the implement stage passes the check at its first run. This answers finding 4.
- T6. By decision 29, all that a stage writes under the work record of its Story, with its evidence, its log entry and its events, goes into one commit, beside the commits of code and tests. A test runs a Story and counts one such commit for each stage.
- T7. The intake reads the line on the team rules that every Story carries as a reference and not as a dependency: it looks for no dependency in Jira for it and writes nothing about it to Jira. A test starts from the text of a Story with that line. This answers finding 3.
- T8. Events carry their cause. From the log, the script derives a failed check with the name of the check and its reason, and a correction asked at an approval. Each stage writes the events that a script cannot see, such as a refused start, a stage handed to a subagent, a gate line removed, a check run on another interpreter, or an outside write before the last push. At each stop the person is shown the one line that adds an event. A test seeds each kind.
- T9. Each reading in the retro cites the line of the log or of the events behind it. The retro command refuses a reading without one, and a test seeds such a reading.

Then
- Write the entry of this build step and its events into the record of the workflow. Commit, and push the branch without force to its remote branch. Write nothing else to GitHub, and nothing to Jira. If the push is refused, say so in one line and stop.

Show me in at most 28 lines: the id of this prompt; the head of the branch before and after, by its first seven characters; each file of B11 that changed in nearly every line, with the cause and what you did; the commits; for each check T1 to T9 the word met or not met, with the test or the observation that shows it; the number of tests and the run time of the suite; each difference between the code and this prompt; the line counts of the README, of the setup guide and of every skill that changed; whether the push went through; and the result of git status --short.
