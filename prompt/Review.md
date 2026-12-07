Pull request 34 (ASKTD-106): the checks of the first review that could not run, at the same head. Read-only.

Rules
- Change nothing on the remote and nothing in the existing working copies. Do not approve, merge or post anything on GitHub or Jira.
- Work only in a new detached worktree at the head of pull request 34, outside the existing working copies. Push nothing and create no branch. Remove the worktree when you finish.
- Do not open, print or search any environment file (.env or .env.*) in any folder, and do not list or print environment variables. If a step needs a credential you do not have, skip it and say so.
- Never run a .sql script. Never run the importer with --apply. Do not connect to a real SQL Server: read the integration tests instead of running them.
- In everything you write, use roles (the author, the lead), not names. Write no host name, URL, e-mail address or token.
- If a command is refused, try no other route: say in one line what was refused and which check it leaves open, and go on with the next check.

Before you start
Read asktd-reviews/asktd106-review.md and asktd-reviews/asktd106-comment.md. That review was made today at head 780c3c9. It read the code, but nothing ran: the backend install failed at the package source, the frontend install failed on corrupted packages, and the merge with main has conflicts. So its mutation checks, its test run and its comparison with every flag off are missing, and its findings P106-02 to P106-04 rest on reading alone. This run does those checks at the head, without a merge. If the head is no longer 780c3c9, say what changed and go on.

Step 1. The comment draft
In asktd-reviews/asktd106-comment.md make two small changes now, and nothing else yet:
- Remove the section "Can follow in another Story": it is about the review machine, not about the pull request.
- In the rebase item, replace the words on rerunning the merged-tree checks by what the author runs after the rebase: the backend suite and scripts/check_sqlserver_only.py.

Step 2. The test environment
Build it as the first review tried: a new virtual environment with the 64-bit Python 3.12 of this machine, outside the working copies, then an install of the requirements-test.txt of the head with pip. Do not install from the lock files. If the package source fails, wait five minutes and try once more. If it fails again, stop here: give the package and the message of the failure, and do nothing more. Do not try the frontend install. At the end keep this environment and say where it is, so that the next review can use it.

Check
1. Tests. Run the backend suite at the head as CI runs it (no real SQL Server, no model). Report passed, failed and skipped. Rerun every failing test alone, and say for each whether it also fails at the merge base of the branch. For comparison: the main of 3 December gave 1,470 passed, 3 failed and 12 skipped on this machine; two of the failures were the static-serving tests that fail on Windows without the path fix of pull request 28, which this branch does not hold.
2. Mutation. For each of the first five items of the Story (the Registry group; no catalogue records from recipes defined in code; field_catalog_state from the loaded records; CORS for PUT and Idempotency-Key; the Builder key validated on the server), in the worktree only: undo the change, show that its test then fails, and put the change back. Name every item whose tests still pass without the change.
3. The Registry group, by a run. Confirm or correct the two findings of the first review. With a list of two groups in the setting, is a member of the second group let in? Is a group that only nearly matches the setting refused? For a signed-in user outside the group, compare the whole answer of every Registry route with the answer of that route when it is switched off: status, headers and body, and nothing written. What does a member of the Registry group who is not in the author group get on the Metric and Recipe write routes? You may add a temporary test file in the worktree for this.
4. Every flag off. With every Registry setting unset, repeat the comparison of the review of pull request 23 (the method is in asktd-reviews/pr23-review.md) between the merge base and the head: the routes and what they return, start-up, and the offline Chat comparison. Report every difference. Say what a CORS preflight for PUT with the Idempotency-Key header returns on a route outside the Registry, before and after, and whether that is a change with every flag off.
5. SQLite and tables. This branch predates the guard of pull request 29. Does the difference between the merge base and the head add any use of SQLite, or create or alter a table, in code, tests or scripts? Read its tests on the real SQL Server against the rule of the lead: such a test runs inside a transaction that it rolls back, or deletes only the rows it created; it never drops a table and never touches a table outside the Registry.

Report
Add a section "First review, second run", with the date and the head, at the end of asktd-reviews/asktd106-review.md, and change nothing above it: the answers to checks 1 to 5, each statement marked verified or inferred; for P106-02, P106-03 and P106-04 the word confirmed, corrected or not run; and any new finding, numbered after the last id, with severity (Blocker, Major, Minor, Question), file and line, what is needed and done when.

Comment draft
Then finish asktd-reviews/asktd106-comment.md so that the lead posts one comment: keep its items, correct an item that this run corrected, and add each new finding that has to be fixed before the merge, in the same form. The rebase item stays last. At most 30 lines; a finding id only after "Ref:" at the end of its item.

On screen, at most 12 lines: the head; how the environment was built and where it is kept, or what failed; the test counts, and every failure with its rerun result; the items whose tests pass without the change; the Registry group answers of check 3; the differences with every flag off, with the CORS answer; SQLite and tables; P106-02 to P106-04, each confirmed, corrected or not run; the new findings by severity; what was refused, or nothing; and one verdict on the comment draft: "Ready to post" or "Not complete", with the reason.
