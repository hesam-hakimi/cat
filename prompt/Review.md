Pull request 29 (ASKTD-104, "Remove SQLite from the rest of the application"): trial merge with the current main. Read-only.

Rules
- Change nothing on the remote and nothing in the existing working copies. Do not approve, merge or post anything on GitHub or Jira.
- Work only in a new detached worktree outside the existing working copies. A local merge commit there is allowed; push nothing and create no branch. Remove the worktree when you finish.
- Do not open, print or search any environment file (.env or .env.*) in any folder. If a step needs a credential you do not have, skip it and say so.
- In everything you write, use roles (the author, the lead), not names. Write no host name, URL, e-mail address or token.
- For the tests, install the backend test requirements into a new virtual environment outside the working copies, as Pass 4 did, and remove it at the end. Do not install from the lock files: they need a newer Python than this machine has. If the install fails, say so and skip the test step.
- This is a short check. Do not repeat the other checks of Pass 4.

Before you start
Read "Pass 4" in asktd-reviews/29/pr-review.md. It was made at head 8e9aa9f, against main before pull request 28 was merged. Pull request 28 (ASKTD-101: two lock files, the lock generator, a script that restores the markers, their tests, and the path fix for asset paths) is in main now. The lead wants to know whether pull request 29 and the new main work together before he merges. If main does not contain pull request 28, stop and tell me. If the head of pull request 29 is no longer 8e9aa9f, say what changed since, and go on.

Check
1. Merge. Fetch. In the worktree, start from the current main and merge the head of pull request 29. Name both commits. If there is a conflict, list the files and stop.
2. Shared files. List the files that both pull requests changed. For each, are both changes in the merged result?
3. The guard. Run scripts/check_sqlserver_only.py and its test on the merged tree. Does anything that pull request 28 added make them fail?
4. The locks. Does pull request 29 remove or change a Python dependency that requirements.lock or requirements-test.lock pins? If so, name it.
5. Tests. Run the backend suite as CI runs it (no real SQL Server, no model) on the merged tree. Report passed, failed and skipped. Rerun every failing test alone, and say for each whether it also fails at the current main without the merge.

Report
Add a section "Trial merge with main after pull request 28", with the date and both commits, at the end of asktd-reviews/29/pr-review.md: the answers to checks 1 to 5, each statement marked verified or inferred, and any new finding, numbered after the last id in the report, with severity (Blocker, Major, Minor, Question), file and line, what is needed and done when.

On screen, at most 8 lines: both commits, conflicts or none, the shared files in one line, the guard result, the answer on the locks, the test counts, every failure with its rerun result, and one verdict, "Safe to merge" or "Do not merge yet", with the reason.
