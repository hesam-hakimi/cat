Pull request for ASKTD-106 ("Registry pull request, second part: before the catalogue is switched on"): first review, with a trial merge into the current main. Read-only.

Rules
- Change nothing on the remote and nothing in the existing working copies. Do not approve, merge or post anything on GitHub or Jira.
- Work only in a new detached worktree outside the existing working copies. A local merge commit there is allowed; push nothing and create no branch. Remove the worktree when you finish.
- Do not open, print or search any environment file (.env or .env.*) in any folder, and do not list or print environment variables. If a step needs a credential you do not have, skip it and say so.
- Never run a .sql script. Never run the importer with --apply. Do not connect to a real SQL Server: read the integration tests instead of running them.
- In everything you write, use roles (the author, the lead), not names. Write no host name, URL, e-mail address or token.
- If a command is refused, try no other route: say in one line what was refused and which check it leaves open, and go on with the next check.

The test environment
The section "Pass 4" in asktd-reviews/pr27-review.md built a working environment on this machine with the 64-bit Python 3.12: a new virtual environment, then an install of requirements-test.txt with pip. Build the virtual environment the same way, outside the working copies, and remove it at the end. Do not install from the lock files. If a package refuses this Python, name it, install the rest without it, and say which tests cannot run because of it. For the frontend, try the install once in the worktree; earlier reviews failed there at the package registry. If it fails, say so, do not retry, and read the tests and the built files instead.

Find the pull request
Find the open pull request that implements ASKTD-106: its title, branch or description names ASKTD-106, or it is the follow-up of the Registry pull request (23) by the same author. If there is none, or more than one, stop and tell me. If you cannot read the pull request page without a credential, read the branch with git and say so.

Before you start
Read asktd-reviews/pr23-review.md, and the comment draft of pull request 23 in the same folder that has the section "Second pull request, before the catalogue is switched on": it writes out the six tasks of this pull request. Pull request 23 was merged on 2 December with every Registry flag off. Main has since received pull requests 31 (decision records 0014 to 0017), 28 (lock files and a path fix in api.py), 29 (SQLite removed everywhere, with the guard scripts/check_sqlserver_only.py), 25 (mock identity only in development, with a lifespan) and perhaps 27 (the access context on the primary lane of the Chat).

What the Story asks (ASKTD-106)
Deliver:
1. Access through one configured Registry group: only its members can open the Registry workspace and call its API, to view and to edit. Everyone else gets the same answer as for a switched-off route, and the Registry entry is not shown to them. The separate groups for authoring, approval and publication stay as they are.
2. The special handling that turns recipes defined in code into catalogue records is removed, with its two tests. ADR 0009 and ADR 0012 say that the catalogue shows only Recipes that are registered in the Registry.
3. field_catalog_state is derived from the loaded records, not from an environment flag.
4. CORS allows the PUT method and the Idempotency-Key header, with a preflight test for each write route.
5. The list of Builders comes from the server only: the backend validates a Builder key against the server manifests, and the frontend takes the list from the server.
6. The Registry screen: one message, "Unavailable or not permitted"; a reload state for stale data; the source and import details that the user may see; search, selection, page and tab kept in the browser history.
Done when:
- Each item has a test that fails without the change.
- With every Registry flag off, the comparison with the main branch shows no change.
- The frontend tests and the production build ran in the development sandbox at the final head, and the committed build and coverage file come from that run.
Not in scope: anything that the first part merged; the Stories ASKTD-98 to ASKTD-105.

Rules of the lead that apply
- Every Registry flag stays off by default.
- SQL Server only. The application and its tests create no table. A test on the real SQL Server runs inside a transaction that it rolls back, or deletes only the rows it created; it never drops a table and never touches a table outside the Registry.
- Mock identity only in development.

Check
1. Scope. The pull request number, its head and its base. List the changed files in groups: backend code, frontend source, built frontend files and the coverage file, tests, documents and decision records, configuration and scripts. Flag every change outside the six items, every new setting, route and package, and anything of the first part that changes again.
2. The six items. For each: done, partly done or not done, with file and line, the finding of asktd-reviews/pr23-review.md that it closes, and the test that covers it. In the worktree only, undo the change of each item, show that its test then fails, and put the change back. Where a test cannot run here, say so.
3. The Registry group. Is membership checked on the server for every Registry route, to view and to edit? Compare the whole answer for a signed-in user outside the group with the answer of a switched-off route: status, headers and body. What happens when a Registry flag is on and the group setting is empty or missing? Do the groups for authoring, approval and publication still decide as before?
4. Items 2 to 5.
   - Item 2: is any path left that turns a recipe defined in code into a catalogue record? Do ADR 0009 and ADR 0012 say what the Story asks, and do they agree with records 0014 to 0017?
   - Item 3: what is field_catalog_state derived from now, which environment flag did it use before, and does anything still read that flag?
   - Item 4: the allowed origins, methods and headers before and after. Is anything wider than the Story asks? Name each write route without a preflight test.
   - Item 5: does the backend refuse a Builder key that the server manifests do not hold? Is a Builder list left in the frontend source or in the built files?
5. The screen. For each of the four behaviours of item 6: where it is implemented and which frontend test covers it.
6. Frontend evidence. Do the committed build and the coverage file match the frontend source at the head? What shows that the tests and the production build ran in the development sandbox at this head: the pull request description, a commit message, a document? Say what you could not see.
7. Merge. Fetch. Say which of pull requests 31, 28, 29, 25 and 27 main holds. In the worktree, start from the current main and merge the head of this pull request. Name both commits. If there is a conflict, list the files, say for each how to resolve it, skip checks 8 to 10 and say so.
8. Every flag off. On the merged tree, with every Registry setting unset, repeat the comparison with every flag off of the review of pull request 23 (the method is in asktd-reviews/pr23-review.md) between the current main and the merged tree: the routes and what they return, start-up, and the offline Chat comparison. Report every difference. Count the datasets, fields and relationships in the seed files: the importer accepts exactly 4, 199 and 0.
9. The guard. Run scripts/check_sqlserver_only.py and its test on the merged tree. Does the pull request create or alter a table anywhere, in code, tests or scripts? Read the new tests on the real SQL Server against the rule above.
10. Tests. Run the backend suite as CI runs it (no real SQL Server, no model) on the merged tree. Report passed, failed and skipped. Rerun every failing test alone, and say for each whether it also fails at the current main. For comparison: main gave 1,494 passed, 0 failed, 12 skipped with pull request 25, and 1,506 passed with pull request 27 as well.

Report
Write asktd-reviews/asktd106-review.md: a findings table with id (P106-01 and on), severity (Blocker, Major, Minor, Question), file and line, what you found, why it matters, what is needed and done when; then the answers to checks 1 to 10, each statement marked verified or inferred.

Comment draft
Write asktd-reviews/asktd106-comment.md in the lead's voice, first person, to the author, in simple and exact language, at most 30 lines. First line: "Ready to merge", "Ready to merge after fixes" or "Not ready yet". Then "Before merge": a numbered list. The author cannot see the review file: each item says in full what is wrong, in which file, what to do and when it is done, and a finding id appears only after "Ref:" at the end of its item. Then "Can follow in another Story": a short list. If a rebase is needed, it is the last item of the first list, with the files in conflict and how to resolve each.

On screen, at most 14 lines: the pull request number, both commits, and whether the branch holds the current main; which of the five pull requests main holds; the size by group, and anything outside the six items; the six items in one line, each with done, partly or not done and whether its test fails without the change; the answer for a user outside the Registry group against a switched-off route; the frontend evidence, and what you could not see; conflicts or none; the differences with every flag off, or none; the guard; the test counts, and every failure with its rerun result; how the environment was built, or what failed; what was refused, or nothing; the number of findings by severity, with each Blocker and Major in a few words; and one verdict, "Safe to merge" or "Do not merge yet", with the reason.
