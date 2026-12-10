Read-only check for ASKTD-79 before the second pilot of the Story workflow: whether the worktree of the pilot is ready now that the tokens are in place.

This is a check, not a Story stage and not a build step: no slash command, no gate and no entry in a record.

The id of this prompt is AP-2026-12-09-03. Start your answer with it.

Rules for this run
- Work in the linked worktree that holds the default branch, the one whose folder name ends in -pilot; find it with git worktree list, whatever folder this chat was opened in. Change nothing in any worktree, commit nothing, and write nothing to GitHub or to Jira.
- Do not try to find out which model you run on, and do not list or print environment variables.
- Never open, view, search, list or print an environment file, with any tool or command. The check of the setup reads it for you; print no value.
- If a command is refused, try no other route: say in one line what was refused and what it leaves open.
- Work in this session, without subagents, and in one turn.

The checks
- Z1. The check of the setup in that worktree: each setting present or missing, without a value; the hooks; the guard; and ready or not ready.
- Z2. Only if both tokens are present: the identity command of the GitHub helper and that of the Jira helper, once each, as the setup guide describes. Say only whether each answered with an identity, and do not repeat it. If one fails, give the kind of failure in one line, without a value.
- Z3. From the setup guide and the skill of the runner on the default branch: the exact line that a person types in a new chat to start the runner for one Story, and where the runner stops first.

Show me in at most 10 lines: the id of this prompt; Z1; Z2; Z3; what was refused, or the word nothing; and whether any worktree changed in this run.
