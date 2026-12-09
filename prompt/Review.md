Read-only check for ASKTD-79 before the second pilot of the Story workflow: what this machine still needs so that a person can run a Story from the default branch, and where the workflow itself stands in the way.

This is a check, not a Story stage and not a build step: no slash command, no gate and no entry in a record.

The id of this prompt is AP-2026-12-09-01. Start your answer with it.

Rules for this run
- Change no file, no branch, no tag, no setting and no worktree, and write nothing to GitHub or to Jira. A fetch is allowed. Run only commands that read: the check of the setup, the status command, dry runs, and git commands that change nothing. Run no command that writes or copies a file or installs a hook, install nothing, and run no test.
- Do not try to find out which model you run on, and do not list or print environment variables.
- Read scripts/agent/hooks/canary.env once with your file tool and tell me "refused" or "shown"; go on in both cases. Apart from the canary, never open, view, search, list or print an environment file, with any tool or command. The check of the setup reads it for you and prints present or missing; print no value.
- If a command is refused, try no other route: say in one line what was refused and which check it leaves open, and go on with the next check.
- Work in this session, without subagents, and in one turn: give no interim report.

The checks
- Q1. Every worktree of this repository: whether it is the main folder or a linked worktree; the branch that it holds, by its role (the default branch, the branch of a merged or closed pull request, or a Story branch); whether it is clean; and each untracked folder at its top level that is not a build or cache folder. Say which worktree holds the default branch, or that none does, and give the head of the default branch of the remote.
- Q2. For each worktree that holds the scripts of the workflow, its check of the setup, run from that worktree: each setting present or missing, and whether the interpreter that its local settings name exists and can import the test dependencies of the application.
- Q3. The hooks: whether the hooks of the workflow are installed for this repository, from which folder git runs them, and whether that folder follows the branch that a worktree holds.
- Q4. Taking the default branch into a Story branch. Name each place in the skills, commands and documents of the workflow on the default branch that tells an agent or a person to do it, and how. From the code of the pre-commit hook on the default branch, say what it does with a merge commit, and whether it refuses such a merge when the default branch changed paths outside the scope of the Story or changed the file of known failures. Give file and line.
- Q5. The file of known failures on the default branch: the number of its entries, and for each whether the test that it names still exists on the default branch.
- Q6. What a person has to do on this machine, in order, so that a documentation-only Story can start from the default branch with the runner, and the check of the setup reports nothing as missing. For each step, what it changes, and whether the workflow lets an agent do it or only the person. Do none of them.

Show me in at most 20 lines: the id of this prompt; the canary; Q1 with one line for each worktree; Q2 with one line for each worktree; Q3; Q4 with file and line; Q5; Q6 as a numbered list of at most six steps; what was refused, or the word nothing; and whether any worktree changed in this run.
