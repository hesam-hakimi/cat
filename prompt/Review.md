Pull request 25 (ASKTD-99, "Allow mock identity only in development"): check after the rebase. Read-only.

Rules
- Change nothing on the remote and nothing in the existing working copies. Do not approve, merge or post anything on GitHub or Jira.
- Work only in a new detached worktree outside the existing working copies, and remove it when you finish.
- Do not open, print or search any environment file (.env or .env.*) in any folder. If a step needs a credential you do not have, skip it and say so.
- In everything you write, use roles (the author, the lead), not names. Write no host name, URL, e-mail address or token.
- For the tests, install the backend test requirements into a new virtual environment outside the working copies, and remove it at the end. Do not install from the lock files: they need a newer Python than this machine has. If the install fails, say so and skip the test steps.
- If a command is refused, try no other route: say in one line what was refused and which check it leaves open, and go on with the next check.

Before you start
Read "Pass 2" and "Pass 3" in asktd-reviews/pr25-review.md. Pass 3 was made at head 4f38bfe and found the pull request ready to merge after a rebase on main. Since then main has taken pull request 23 (the Registry; its checks run at the top of create_app() in api.py), pull request 28 (the lock files, and the path fix for asset paths with its test) and pull request 29 (SQLite removed everywhere, with the guard scripts/check_sqlserver_only.py). The lead asked the author to rebase once and to keep all of that. If the head of pull request 25 is still 4f38bfe, stop and tell me.

Check
1. Rebase. Fetch. The new head and its base. Which of the pull requests 23, 28 and 29 does the current main contain, and does the branch contain the current main? Compare the old and the new commits with git range-diff, and list every change that is not the rebase itself.
2. Nothing lost, nothing extra. List the files in the difference between the current main and the new head. Does it hold only what ASKTD-99 needs? Flag every hunk that removes or changes something that pull requests 23, 28 or 29 brought (the Registry checks at the top of create_app(), the path fix and its test, the SQL Server only code), and every hunk that Pass 3 did not have. Are the lifespan of this pull request and its three start-up tests still there?
3. The guard. Run scripts/check_sqlserver_only.py and its test at the new head.
4. Start-up. Repeat the start-up table of Pass 2 at the new head, with every label it lists, mock identity on and off. Add two Registry cases: with every Registry flag off the application starts; with history on and the catalogue off it stops while the application is built. Say in one line what a deployed environment has to set so that it still starts when mock identity is on.
5. Tests. Run the backend suite as CI runs it (no real SQL Server, no model) at the new head. Report passed, failed and skipped, and how many tests this pull request adds. Rerun every failing test alone, and say for each whether it also fails at the current main. For comparison: on 4 December the tree of main with pull requests 28 and 29 gave 1,480 passed, 0 failed, 12 skipped.
6. Merge. Does the head merge into the current main without conflict? Use git merge-tree and create no merge commit.

Report
Add a section "Check after the rebase", with the date and the new head, at the end of asktd-reviews/pr25-review.md, and change nothing above it: the answers to checks 1 to 6, each statement marked verified or inferred, and any new finding, numbered after the last id in the report, with severity (Blocker, Major, Minor, Question), file and line, what is needed and done when.

Comment draft
Write asktd-reviews/pr25-comment-final.md in the lead's voice, first person, to the author, in simple and exact language, at most 15 lines. First line: "Ready to merge", "Ready to merge after a rebase on main" or "Not ready yet". If something is still needed, a numbered list follows. The author cannot see the review file: each item says in full what is wrong, in which file, what to do and when it is done, and a finding id appears only after "Ref:" at the end of its item.

On screen, at most 9 lines: the new head; which of 23, 28 and 29 main contains, and whether the branch contains main; the range-diff result; anything lost or extra; the guard; the start-up table in one line, with what a deployed environment has to set; the test counts, and every failure with its rerun result; what was refused, or nothing; and the verdict.
