Read-only check for ASKTD-79: whether the open pull requests of the Story workflow still merge cleanly with the current default branch.

This is a check, not a Story stage and not a build step: no slash command, no gate and no entry in a record.

The id of this prompt is AP-2026-12-04-04. Start your answer with it.

Rules for this run
- Change no file, no branch, no tag and no worktree, and write nothing to GitHub or to Jira. A fetch is allowed, and so are Git objects that no reference points to.
- Compute each merge without a checkout, with git merge-tree. Only if this Git cannot do that, use one temporary detached worktree and remove it before you answer.
- If a command is refused, try no other route: say in one line what was refused and which check it leaves open, and go on with the next check.
- Never open, view, search, list or print an environment file, with any tool or command. Work in this session, without subagents.

The checks
- G1. Fetch. Name the commit of the default branch of the remote, and say whether it holds pull request 28 and whether it holds pull request 29.
- G2. For each of the pull requests 24, 26 and 33, and for the branch that holds commit dd4b951 if the remote has one: its head commit; how many commits of the default branch it does not hold; and whether a merge of the default branch with it is clean, or else the files in conflict. The remote keeps the head of pull request N as refs/pull/N/head. Say also whether the head of pull request 33 holds the head of pull request 24.
- G3. If the default branch does not hold pull request 29: the merges of G2 once more for pull requests 24 and 33, on top of the merge of the default branch with the head of pull request 29.
- G4. Pull request 29 takes SQLite out of the application, and its guard script scans the tree. Name each file that pull request 24 or 33 adds or changes and that contains the word sqlite in any case, and say from the code of the guard whether the guard would flag it; or say none.

Show me in at most 16 lines: the id of this prompt; the answers to G1 to G4, with one line for each pull request; what was refused, or the word nothing; and for pull request 24 and for pull request 33 one verdict each: merges cleanly, or conflicts.
