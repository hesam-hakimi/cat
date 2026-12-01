Pull request 23 (ASKTD-27, the Registry): check the author's changes, then review the storage layer. Read-only.

Rules
- Do not change, commit or push anything in the application repository. Do not post to GitHub or Jira.
- Check out the head of pull request 23 in a new detached worktree outside the existing working copies. Do not switch the branch of an existing working copy. Remove the worktree when you finish.
- Do not open, print or search any environment file (.env or .env.*) in any folder. If a step needs a credential you do not have, skip it and say so.
- Never run a .sql script. Never run the importer with --apply. Do not connect to a real SQL Server: read the integration tests instead of running them.
- In everything you write, use roles (the author, the lead), not names. Write no host name, URL, e-mail address or token.
- Read asktd-reviews/pr23-review.md first, in full. Add this pass to it, and write the comment draft to asktd-reviews/pr23-comment-pass3.md.

What the lead asked before the merge (comment at 3724a87)
1. Remove SQLite from the four Registry stores (history, Metric, Recipe, workflow). The SQLite code of main outside the Registry stays; its removal belongs to ASKTD-104.
2. Map the Registry settings in the configuration. Keep the SQL scripts in one folder, for the development sandbox only. Document where the page-token signing secret comes from and what changing it does. At start-up, when an enabled stage misses its tables, stop with a clear message. Never create a table.
3. Correct the runtime guide and the pull request description: three Builder methods; Registry persistence on SQL Server only.
4. Evidence from the development sandbox, after a clean install: frontend tests, coverage and production build; the fake-SQL tests; the real SQL Server tests on dbo. A real SQL Server test runs inside a transaction that it rolls back, or deletes only the rows it created. It never drops a table and never touches a table outside the Registry.
Left for the second pull request (ASKTD-106), not for this merge: the Registry group; removal of the source-Recipe projection with ADR 0009 and 0012; field_catalog_state from the loaded records; CORS for PUT and Idempotency-Key; the Builder list from the server only; four screen behaviours. Accepted limitations: ASKTD-107, 108 and 109.

What the author says was done (pull request description, edited today)
The metadata-source swap was removed, and the Registry reads only the JSON seeds (4 datasets, 199 fields, 0 relationships). Disabled routes are inert. The ADLS store and its blob-storage dependency were removed. One auth commit was reverted here and moved to a separate pull request. Registry storage is SQL Server only. Start-up readiness checks fail fast when SQL Server is not reachable. Five integration test files run against a real SQL Server. P1-03, P1-04, P1-05 and P1-08 are left for flag enablement.

Check
1. Head. Record the head and list the commits after 3724a87 with their files, in a few lines.
2. Task 1. Search the diff from the merge base to the head for sqlite3, aiosqlite, sqlite://, .db and .sqlite in Registry code. Can any Registry store still use SQLite? Did this pull request remove or change any SQLite code of main outside the Registry? Give file and line for anything found.
3. Task 2.
   a. Which Registry settings exist, and where is each one mapped?
   b. Which SQL scripts exist now, in which folder? Does any of them drop or truncate a table?
   c. Is the signing secret documented as asked?
   d. The start-up readiness check: when does it run? With every Registry flag off, does start-up still need SQL Server or the Registry tables? That would change the behaviour of main. With a stage on and its tables missing, does it stop with a clear message?
   e. Search all application code for CREATE, ALTER, DROP and TRUNCATE statements and for any call that runs a script. Only the scripts folder may hold them.
4. Task 3. Do the runtime guide and the pull request description now match the code: the three Builder methods, SQL Server only, the flag list and the settings?
5. Task 4. Is the evidence posted, in the description or in a comment? For each of the five integration test files: what it tests, how it is enabled or skipped, how it cleans up, and whether it follows the rule in item 4 above. Flag any DROP, TRUNCATE, schema creation, or write to a table outside the Registry.
6. Tests here. Run the backend test suite as CI runs it (no real SQL Server, no model) on the merge base and on the head. Report passed, failed and skipped for both, and every new failure.
7. Flags off. Repeat the offline Chat comparison of the report (22 fixtures; payload, plan and SQL per fixture) between the merge base and the head: once with default settings, once with both governed metadata settings on. Report every difference. Confirm that every switched-off Registry route still gives the same 404 without file or connection activity.
8. Storage layer. For the SQL Server stores: parameterized SQL only; every object qualified with the schema from the configuration; a transaction around each multi-row write; compare-and-swap or locking for concurrent edits; what happens when the connection is lost. For the importer: what it reads and writes, which counts it expects and why, and whether it can run twice.
9. Open findings. Give every finding of the report (P1-01 to P1-09, P1-Q1, P1-Q2, P2-01 to P2-10, P2-Q1, R-01, R-02) one state: fixed and verified at this head; accepted limitation (ASKTD-107, 108, 109); second pull request (ASKTD-106); or still a merge blocker. Check the author's four flag-enablement items against the second-pull-request list. The re-check at 3724a87 found P1-03 fixed.
10. Order and approvals. Is the reverted auth commit fully gone from this branch? Must the separate auth pull request merge before this one, or after? Does this pull request still add any Python package? List the files that both this pull request and pull request 27 change. Which reviews and approvals does the pull request have now, and which code owners must still approve?

Report (add pass 3 to asktd-reviews/pr23-review.md)
A findings table for new findings: id (P3-01 and on), severity (Blocker, Major, Minor, Question), file and line, what you found, why it matters, what is needed, done when. The state table of check 9. The answers to checks 1 to 10. Mark each statement as verified (you ran or read it) or inferred.

Comment draft (asktd-reviews/pr23-comment-pass3.md)
In the lead's voice, first person, to the author. First line: the verdict. Then "Before merge": a numbered list of what the author must still do, each with a plain title without ids, what is wrong now, what is needed and done when, and "Ref:" with the finding ids at the end. Then "After the merge, in the second pull request (ASKTD-106)": a short list. Put long details in <details> blocks. At most 60 lines.

On screen, at most 15 lines: the head; the verdict (ready to merge with every Registry flag off, ready after fixes, or not ready); tasks 1 to 4, each as done, partly done or not done; the number of findings by severity, and each Blocker in one sentence; the test counts at the base and at the head; the result of the Chat comparison; the answer to check 3d; and the answer to check 10.
