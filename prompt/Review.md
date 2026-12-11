Build step B11 for ASKTD-79: the start of a Story, with one command that makes and opens a worktree for each Story, and one interpreter for every check. It is the first step of the build round after the second pilot.

This is a build step of the Story workflow itself, not a Story stage: no slash command and no gate. It writes its entry and its events into the record of the workflow, as the build steps of part 2 did.

The id of this prompt is AP-2026-12-10-02. Start your answer with it.

Rules for this run
- After a fetch, make a new branch for ASKTD-79 from the head of the default branch of the remote, named by the convention of the repository, in a new linked worktree beside the others whose folder name ends in -round. Run the setup command of the workflow there, with the initials and the interpreter that the local settings of the worktree of the pilot hold. Work only in the new worktree and change nothing in the others; the worktree of the pilot keeps the Story branch of ASKTD-102 as it is.
- Do not try to find out which model you run on, and do not list or print environment variables.
- Never open, view, search, list or print an environment file, with any tool or command. The setup command copies it and the check of the setup reads it; print no value.
- If a command is refused, try no other route: say in one line what was refused and what it leaves open.
- Read first: docs/work/README.md and the files that it names, the setup guide, the setup command and its check, story.py with the status, the runner and its skill, the intake skill, the hooks, and their tests. Keep the conventions of the code, and name every difference between the code and this prompt in your summary.
- Before the first commit, read what the pre-commit hook and the commit message hook do on the new branch. If they would refuse a commit of this step, stop and tell me why. Never bypass a hook.
- Keep every file inside its limit and raise no limit. Where a skill or the README has no room, put the detail into a file under docs/work/ that it names, and keep the rule itself in the skill.
- Standard library only. A unit test for every check below, without network: made-up clients stand in for GitHub and Jira, and a made-up repository with a made-up remote stands in for git. Run focused tests while you work, and the whole suite of the agent tools once at the end, alone.
- Commits with ASKTD-79 in the subject and without a trailer. Rewrite no commit.
- Work in this session, without subagents.

The checks. The run is done when each of them holds. The re-check on the other model family will use the same list.
- S1. One command of the workflow takes a Story key, fetches, and makes a new linked worktree beside the main folder, in a folder whose name holds the key, with the Story branch made from the head of the default branch of the remote by the convention of the repository. A key whose branch or worktree exists already is refused, with the existing one named by its role. It writes nothing to GitHub or to Jira.
- S2. In the new worktree it runs the setup command, which copies the environment file by decision 17a without reading it, and writes the local settings with the initials and the interpreter of the worktree where it runs, or from its options when that worktree has none. Then it runs the check of the setup. A missing token or interpreter stops it with the name of the file to fix and without reading that file; the new worktree stays, and the message gives the line to run after the fix.
- S3. It opens the new folder in a new window of the editor through the command line of the editor where that exists, and otherwise prints the folder. In both cases it prints the one line that the person types in a new chat of that window to start the runner, with the Story key, and the family of the model as a part to fill.
- S4. For a Story without a work record, the status and the command that gives the next step name the intake as the next stage, with its line, and end in no configuration error. A test starts from a key that has no record. This answers finding 1 of the pilot.
- S5. The same command, with an option for the end of a Story, removes its worktree when the default branch of the remote holds the head of its branch and the working tree is clean. It refuses a worktree with uncommitted or unpushed work and names what is there. It never deletes a branch on the remote.
- S6. Every script of the workflow and every skill that runs Python or the tests uses the interpreter named in the local settings, never one found on the path. The check of the setup names that interpreter by its role and warns when it lives inside another worktree. This answers finding 8 of the pilot, where a first check ran on the system interpreter.
- S7. The setup guide says, where a person keeps the edits of a stage in the editor, to keep them and never to undo them, because the stage has committed them. If the editor has a setting that keeps the edits of an agent without asking, the guide names it as an option.
- S8. The README, the setup guide and the skill of the runner give the command of S1 as the way to start a Story, and the line of S4 for a Story without a record. The general document check passes.

Then
- Write the entry of this build step and its events into the record of the workflow. Commit, and push the new branch without force to the remote branch of the same name. Write nothing else to GitHub, and nothing to Jira. If the push is refused, say so in one line and stop.

Show me in at most 26 lines: the id of this prompt; the new branch with its base commit, by its first seven characters, and the new worktree by its role; what the two hooks do on the new branch; the commits; for each check S1 to S8 the word met or not met, with the test or the observation that shows it; the number of tests and the run time of the suite; each difference between the code and this prompt; the line counts of the README, of the setup guide and of every skill that changed; whether the push went through; and the result of git status --short.
