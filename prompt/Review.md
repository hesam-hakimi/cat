Pull request 38 (ASKTD-102, a read-only view of the effective Registry flags): first review, with trial merges and no commit. Read-only.

Rules
- Change nothing on the remote and nothing in the existing working copies, the worktree of the pilot included. Do not approve, merge, mark ready or post anything on GitHub or Jira, and set no commit status.
- Work only in new detached worktrees outside the existing working copies. Make no commit there: the commit hooks of the workflow act in every worktree that holds main. Do every trial merge without a commit, and never switch off or bypass a hook. Push nothing and create no branch. When you finish, remove the worktrees with their uncommitted changes, and check with git worktree list that they are gone.
- Do not open, print or search any environment file (a file whose name starts with .env) in any folder, and do not list or print environment variables. If a step needs a credential that you do not have, skip it and say so.
- Do not connect to a real SQL Server and run no .sql script.
- In everything you write, use roles (the lead, the workflow), not names. Write no host name, URL, e-mail address, user id, group name or token.
- If a command is refused, try no other route: say in one line what was refused and which check it leaves open, and go on with the next check.

The review files and the test environment
Write the review into the folder asktd-reviews that holds asktd73-review.md, and say in one line which folder you used. Use the environment that the section "First review, second run" of asktd-reviews/asktd106-review.md names, if the requirements of the merged tree equal those it was built from. If not, build a new one the same way beside it and keep it too. Do not install from the lock files, and do not try the frontend install.

What the Story asks
- Deliver: a read-only part of the settings page, for the Registry group only, that lists the Registry stage flags and the governed Registry settings with their effective values (the values the running application uses, whatever a file says); the list of settings that may be shown is fixed in code, in one constant, and a secret, a connection setting or a server name never appears; a test that the answer equals the effective configuration, and a test that a setting outside the list is not shown.
- Done when: both tests pass; in the development sandbox the page shows the flags with which the application was started.
- Not in scope: switching a flag from the page.

The lead's decisions
- 9 December: this Story is built first as the endpoint and its two tests; the part of the settings page follows later, in the development sandbox.
- The four decisions in the work record of the Story, recorded at its intake, count as the lead's; read them there.
- 10 December: the Story stays open after this merge, and a second run on the same Story key builds the settings page and the second Done when.
- Record 0014: only the Registry group opens the Registry. Pull request 34 (ASKTD-106): with every Registry flag off the application answers as main, and a caller outside the Registry group gets the same answer as on a switched-off route.

Claims of the description, relayed by the lead
- 31 commits and 20 files: 17 files of the work record of the Story, and three files of code, the routes of the Registry catalogue, the API models and the API test file of the catalogue, 169 changed lines.
- A GET endpoint behind the existing check of the Registry group, no stage flag of its own, Cache-Control no-store, settings read in memory only, no SQL, no dataset, no migration.
- A fixed list of the 5 stage flags and 9 governed settings; the secret of the page token can never be returned. The test client takes the settings as a new optional argument and keeps its old default.
- Full run 1,545 passed and 12 skipped, coverage 90.81 per cent, with one known flaky chart test. Note R1 of the agent review: the runtime configuration document does not name the new endpoint.

Before you start
Fetch. Read the head of pull request 38 and the current main. List the commits in groups, and the files that they change, in groups.

Check
1. Scope. Does any file change outside the three files of code and the work record of the Story? Is any existing route, test or behaviour changed? Was any test removed or weakened? Name every new route, setting and package.
2. The fixed list. Is it one constant, and is the answer built from it alone? For each of the 14 entries say whether it is a secret, a connection setting or a server name; for the SQL schema of the Registry, say whether the application uses it to connect or only to name objects. Can any other setting reach the answer, for instance through a response model that takes any name with the prefix of the Registry?
3. Effective values. Does the endpoint read the settings object that the running application uses, or a file or a fresh load? Does a test set a value that differs from the default and see it in the answer?
4. Access. Only the Registry group gets an answer. Is the answer for a caller outside the group byte for byte the same as on a switched-off route, and the same with sign-in off and with mock identity? Does the endpoint answer the group when every Registry flag is off, and is that the only difference from main?
5. The first Done when: the two tests, each with file, line and what it asserts. The second Done when: does anything in the pull request claim it?
6. Mutation, in a worktree only: take one entry out of the fixed list; add the secret of the page token to it; skip the check of the group; drop no-store; make the endpoint read a default instead of the effective value. Show that a test fails for each, and put it back. Name each behaviour without a test.
7. The work record. Do its 17 files hold a local path, a user id, a host name, an e-mail address, a token or a secret? Give only file and line, never the value.
8. Merge. Say where main stands. Merge the head into the current main without a commit, and name both commits. Then list the files that the heads of pull requests 35 and 37 change too, and merge this head, without a commit, into main merged with the head of pull request 35, and into main merged with the head of pull request 37. Report the conflicts by file.
9. Every flag off. On the merged tree with every Registry setting unset, compare with the current main: the routes and what they return, start-up, the configuration and the offline Chat comparison. Run scripts/check_sqlserver_only.py and its test.
10. Tests. Run the backend suite as CI runs it (no real SQL Server, no model) on the merged tree. Report passed, failed and skipped, and how many tests the current main collects alone. If a test file outside this pull request fails, run it alone once and say so. Does note R1 still hold?

Report
Write asktd-reviews/asktd102-review.md: the date, the head and main; the answer to each check, each statement marked verified or inferred; findings with ids P102-01 and up, each with Blocker, Major, Minor or Question, file and line. The workflow built this pull request in the lead's name, so write no comment to an author. Instead, a section "Before merge": for each change that the Story and the decisions above settle, a block with Now (what the code does, with file and function), Build (what has to hold) and Done when (each test in one line). Then a section "For the lead": each point that needs his decision, among them the order of this merge beside pull requests 35 and 37 if a conflict shows, with two or three options and the cost of each.

On screen, at most 14 lines: the head and main; scope; the fixed list and the schema setting; effective values; access and every flag off; the two Done when; the mutations and the behaviours without a test; the work record; the merges with main, 35 and 37; the suite against main; the findings by severity; the points for the lead, in a few words; what was refused, or nothing; and one verdict, "Safe to merge" or "Do not merge yet", with the reason.
