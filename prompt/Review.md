Preparation for ASKTD-79 before the second pilot of the Story workflow: one new worktree on the default branch, set up for a Story until the check of the setup says ready.

This is a preparation step, not a Story stage and not a build step: no slash command, no gate and no entry in a record.

The id of this prompt is AP-2026-12-09-02. Start your answer with it.

Rules for this run
- The only changes allowed: the local default branch moved forward to the head of the default branch of the remote; one new linked worktree; and, in that worktree, the files that the setup command of the workflow writes, the local settings file among them. Change nothing in the other worktrees, and read from them only what a check below names. Commit nothing, push nothing, install nothing, and write nothing to GitHub or to Jira.
- Do not try to find out which model you run on, and do not list or print environment variables.
- Read scripts/agent/hooks/canary.env of the new worktree once with your file tool and tell me "refused" or "shown"; go on in both cases. Apart from the canary, never open, view, search, list or print an environment file, with any tool or command. The setup command copies it and the check of the setup reads it; print no value.
- If a command is refused, try no other route: say in one line what was refused and what it leaves open, and stop.
- Work in this session, without subagents, and in one turn: give no interim report.

What has to hold at the end
- Y1. After a fetch, the local default branch is at the head of the default branch of the remote, moved by a fast-forward only, and a new linked worktree beside the others holds it, in a folder whose name ends in -pilot. If the fast-forward is not possible, or a worktree already holds the local default branch, stop and tell me why.
- Y2. The setup command of the workflow ran in the new worktree, as the setup guide describes, with the initials that the local settings of the worktree of the Story branch of ASKTD-77 hold, or else those in the gate lines of its work record. Name each file that it wrote or copied, by its role.
- Y3. The local settings of the new worktree name an interpreter on this machine that imports the test dependencies of the application, set as the setup guide describes. The interpreter that the worktree of ASKTD-77 uses is a candidate. Install nothing into any interpreter; if none fits, say so.
- Y4. The check of the setup in the new worktree: each setting present or missing, without a value; the hooks; the guard; and ready or not ready.
- Y5. Only if both tokens are present: the identity command of the GitHub helper and that of the Jira helper, once each, as the setup guide describes. Say only whether each answered with an identity, and do not repeat it.
- Y6. From the code of the hooks on the default branch: what the pre-commit hook and the commit message hook do with a commit on a branch that has no work record of a Story. Give file and line.

Show me in at most 14 lines: the id of this prompt; the canary; Y1 with the head of the new worktree; Y2 with the files by role; Y3 with the interpreter by its role; Y4; Y5; Y6 with file and line; what was refused, or the word nothing; git status --short of the new worktree; and whether any other worktree changed.
