Pull request 25 (ASKTD-99, "Allow mock identity only in development"): trial merge with the current main. Read-only.

Rules
- Change nothing on the remote and nothing in the existing working copies. Do not approve, merge or post anything on GitHub or Jira.
- Work only in a new detached worktree outside the existing working copies. A local merge commit there is allowed; push nothing and create no branch. Remove the worktree when you finish.
- Do not open, print or search any environment file (.env or .env.*) in any folder. If a step needs a credential you do not have, skip it and say so.
- In everything you write, use roles (the author, the lead), not names. Write no host name, URL, e-mail address or token.
- If a command is refused, try no other route: say in one line what was refused and which check it leaves open, and go on with the next check.

The test environment
On 4 December two reviews ran the whole backend suite on this machine: "Pass 4" and "Trial merge with main after pull request 28" in asktd-reviews/29/pr-review.md (1,480 passed on main with pull request 29 merged). The check of this pull request on 5 December could not install under the same Python. Build the virtual environment the way those two sections did, outside the working copies, and remove it at the end. Do not install from the lock files. If a package refuses this Python, name it, install the rest without it, and say which tests cannot run because of it. Give in one line the commands that built the environment.

Before you start
Read the section "Check after the rebase" in asktd-reviews/pr25-review.md. It was made at head 578243b: the branch holds pull requests 23 and 28 but not 29; it merges with the current main without conflict; one commit outside ASKTD-99 was added, with a hunk in test/test_registry_readiness.py; the guard, the start-up table and the suite did not run. The lead wants to know whether the pull request can merge as it is, without another rebase by the author. If the head of pull request 25 is no longer 578243b, say what changed since, and go on.

Check
1. Merge. Fetch. In the worktree, start from the current main and merge the head of pull request 25. Name both commits. If there is a conflict, list the files and stop.
2. The merged result. Compare the merged tree with the current main. Does the difference hold only what ASKTD-99 needs, plus the hunk of check 3? Is everything of pull requests 23, 28 and 29 still there?
3. The extra hunk. What does the added commit change in test/test_registry_readiness.py, and why? In the worktree only, take the hunk out, run that test file, and put the hunk back. Does the file fail without it? Say whether this pull request needs the hunk.
4. The guard. Run scripts/check_sqlserver_only.py and its test on the merged tree.
5. Start-up. On the merged tree, run the start-up table of Pass 2, do not infer it: every label it lists, mock identity on and off, and two Registry cases (every Registry flag off: it starts; history on with the catalogue off: it stops while the application is built). Say in one line what a deployed environment has to set so that it still starts when mock identity is on.
6. Tests. Run the backend suite as CI runs it (no real SQL Server, no model) on the merged tree. Report passed, failed and skipped. Rerun every failing test alone, and say for each whether it also fails at the current main. For comparison: the current main gave 1,480 passed, 0 failed, 12 skipped, and this pull request adds 14 tests.

Report
Add a section "Trial merge with the current main", with the date and both commits, at the end of asktd-reviews/pr25-review.md, and change nothing above it: the answers to checks 1 to 6, each statement marked verified or inferred, and any new finding, numbered after the last id in the report, with severity (Blocker, Major, Minor, Question), file and line, what is needed and done when.

Comment draft
Write asktd-reviews/pr25-comment-trialmerge.md in the lead's voice, first person, to the author, in simple and exact language, at most 15 lines. First line: "Ready to merge" or "Not ready yet". If something is still needed, a numbered list follows. The author cannot see the review file: each item says in full what is wrong, in which file, what to do and when it is done, and a finding id appears only after "Ref:" at the end of its item.

On screen, at most 10 lines: both commits; conflicts or none; anything lost or extra; the extra hunk, needed or not; the guard; the start-up table in one line, with what a deployed environment has to set; the test counts, and every failure with its rerun result; how the environment was built, or what failed; what was refused, or nothing; and one verdict, "Safe to merge" or "Do not merge yet", with the reason.
