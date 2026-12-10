Pull request 37 (ASKTD-83, a Recipe that carries its plan as data): first review, with a trial merge into the current main and no commit. Read-only.

Rules
- Change nothing on the remote and nothing in the existing working copies. Do not approve, merge or post anything on GitHub or Jira.
- Work only in new detached worktrees outside the existing working copies. Make no commit there: the commit hooks of the workflow act in every worktree that holds main. Do every trial merge without a commit, and never switch off or bypass a hook. Push nothing and create no branch. When you finish, remove the worktrees with their uncommitted changes, and check with git worktree list that they are gone.
- Do not open, print or search any environment file (a file whose name starts with .env) in any folder, and do not list or print environment variables. If a step needs a credential that you do not have, skip it and say so.
- Never run a .sql script, the loader of a Recipe plan from a file, or anything that writes to a real database. Do not connect to a real SQL Server: read the integration tests instead of running them.
- In everything you write, use roles (the author, the lead), not names. Write no host name, URL, e-mail address or token.
- If a command is refused, try no other route: say in one line what was refused and which check it leaves open, and go on with the next check.

The review files
Write them into the folder asktd-reviews that holds asktd73-review.md, the folder of the earlier reviews. If the folder where you start has none, find it as round 3 of pull request 35 did, and say in one line which folder you used.

The test environment
Use the environment that the section "First review, second run" of asktd-reviews/asktd106-review.md names, if the requirements of the merged tree equal those it was built from. If not, build a new one the same way beside it and keep it too. Do not install from the lock files, and do not try the frontend install. Give in one line which environment you used.

What the Story asks
- Deliver: the plan fields on the Recipe record (data product, base dataset, measures with their aggregation, allowed dimensions, allowed filters, time rule, method, parameters with allowed values, qualified providers, the benchmark cases that prove the Recipe); either a builder key or a plan, never both; on save, every dataset, field and relationship named in the plan is active in the published Registry; loading a Recipe from a YAML file through the same save path; a read-only view of the plan in the Recipe screen; the plan stored in the Recipe revision.
- Done when: a plan-based Recipe can be saved through the API and from a YAML file, and is stored as a versioned record; saving fails with a clear message when the plan names something that is not active in the published Registry; the pilot Recipe still loads and runs unchanged; the Recipe screen shows the plan.
- Not in scope: an editing form for the plan; any change to the 27 existing recipes.

The lead's decisions
- Records 0014 and 0015, decided on 1 and 2 December; read them at main. Among them: the plan keeps a schema of its own, and what the generic builder takes is decided in the plan of ASKTD-84; a Metric is a description that nothing executes; the Chat runs a plan-based Recipe only as a published revision that is activated for the runtime; a maintainer publishes a Recipe that was loaded from a file by a step that does not depend on the API, with the same publication authority as through the API; a maintainer is a member of the Registry group; every change goes through one save path, a save names the base that it read, and a stale save fails.
- Record 0016, 2 December: a relationship carries a state, proposed or confirmed, and the runtime joins through it only when it is published and confirmed.
- 27 November: no SQLite; the application creates and alters no table; such statements are scripts that a person applies.
- 9 December: the roster of builders stays as on main; which builders a new Recipe may use belongs to ASKTD-83 and ASKTD-84.

Claims of the description, relayed by the lead
- 12 commits, 22 files; backend 1,599 passed and 12 skipped (the opt-in tests on a real SQL Server); frontend 464 passed.
- Fully additive: builder-based Recipes, their requests and their responses are unchanged.
- The save checks that the author may see each named record before it checks that the record exists; an unknown and a restricted reference get the same generic answer.
- The loader from a file skips the authorization check of the author, as no request of a person is there.
- Not checked: the data product of the plan; the method is free text; trailing days have no upper bound; the plan path has no flag of its own.
- A plan names one base dataset; plans with fields of a second dataset are left to What Is Not Decided of record 0015.
- Record 0015 and the index of the records changed: the status and an amendment. An existing database needs a migration by a database administrator before the changed script applies.

Before you start
Fetch. Read the head of pull request 37 and the current main. List the commits, each with its subject, and the files that they change, in groups.

Check
1. Scope. Does anything go beyond the Story? Name every new route, setting, package, script, table and column. Is any builder-based Recipe, the roster of builders or one of the 27 recipes changed? Was any test removed or weakened?
2. The four Done when, each done, partly done or not done, with file, line and test. Also:
- Versioned record: a save names its base and a stale save fails, from the API and from the file. Which tests reach the insert and the read of a plan in the SQL Server repository, and do they run or are they skipped? By reading, count the columns, the placeholders and the values of the insert of a revision, and check that every select that builds a revision reads the new column.
- Clear message: against which Registry state does a save check, the latest published version or the capture that the request or the file names? If an older capture can be named, show in a worktree whether a plan that names a field that is no longer active in the latest version is saved. What message does a maintainer get for an unknown reference and for an inactive one? Is the data product checked, and must the base dataset belong to it?
- Pilot Recipe: does the test only load it, or run it and compare the result?
- Recipe screen: by reading the frontend tests, what shows for a plan, and for a revision or a list entry without a builder.
3. The decisions, each held or not, with file and line:
- What a plan-based revision stores, against the statement of record 0015 that lists what it stores, among them a builder identity that the server controls.
- Nothing lets the Chat or the runtime run a plan-based revision, and nothing publishes or activates one.
- The loader from a file: where it takes the person who runs it (from the file?), whether anything checks that person against the Registry group or the Recipe author groups, and whether it can publish. Does its text call it the publish step? Report the facts; do not judge.
- A named relationship: does the relationship record at main carry the state proposed or confirmed, and what does the save of a plan ask of it?
- Fields of a second dataset: does record 0015 leave this open, word for word?
4. Records. What changed in record 0015 and in the index? Did any decided statement change?
5. Storage. The changes to the SQL script. Is there a script that a person applies to bring the existing sandbox database to the new form (the new column, columns that may be empty, the wider check on the dependency type)? Does the guard also catch a table that has the new column but the old columns or the old check? Does anything create or alter a table at run time? Does a Recipe written before this pull request still load?
6. Mutation, in a worktree only. For each Done when, and for: exactly one of builder key or plan; the stop on an unknown and on an inactive reference, from the API and from the file; the check that the author may see a record before the check of its existence; the same validation for the file as for the API; the stale save. Undo the behaviour, show that a test fails, and put it back. Name each behaviour without a test.
7. Merge. Say where main stands. Merge the head into the current main, without a commit, and name both commits. Then list the files that pull request 35 changes too, and merge this head into main merged with the current head of pull request 35, without a commit. Report the conflicts by file, and any THROW number or constraint name that is used twice.
8. Every flag off. On the merged tree with every Registry setting unset, repeat the comparison of the earlier reviews with the current main: the routes and what they return, start-up, the configuration and the offline Chat comparison. With Recipe authoring on: a builder-based request without a builder key, and a valid one, give the same status and body as on main? Run scripts/check_sqlserver_only.py and its test.
9. Tests. Run the backend suite as CI runs it (no real SQL Server, no model) on the merged tree. Report passed, failed and skipped, and how many tests the current main collects alone. Two test files outside this pull request fail now and then under load: if one fails, run it alone once and say so. Is the YAML library a declared dependency of the backend, or only present in the test environment?
10. The frontend, by reading. Does the repository keep a committed build of the frontend and a coverage file? Does this pull request update them? If not, does the Recipe screen in the sandbox show the plan?

Report
Write asktd-reviews/asktd83-review.md: the date, the head and main; the answer to each check, each statement marked verified or inferred; findings with ids P83-01 and up, each with Blocker, Major, Minor or Question, file and line. Then a section "For the lead": each point that needs his decision and that the Story and the decisions above do not settle, with two or three options and the cost of each.

Comment draft
Write asktd-reviews/asktd83-comment.md so that the lead can post it as it is. In his voice, first person, to the author, in simple and exact language: short sentences and plain words. No salutation. At most 70 lines, with an empty line before each heading and each list. First line: "Ready to merge", "Ready to merge after fixes" or "Not ready yet". Then, only if something is open, "Before merge": one block for each item, under a number and a plain title, with Now (what the code does, with file and function), Build (what has to hold, and what must not be done), Done when (each test in one line) and Ref (the finding ids). Then "Can follow in another Story", one line each. Write only what the Story and the decisions above settle: a point for the lead stays out of the comment. Use no real name of a schema, a table or a column of the Deposits tables. The author cannot see the review file. Nothing about the review machine.

On screen, at most 14 lines: the head and main; the merge into main, and the merge with pull request 35; the four Done when; the decisions; storage and the migration; the records; the mutations and the behaviours without a test; every flag off and the guard; the suite against main; the frontend build; the findings by severity; the points for the lead, in a few words; what was refused, or nothing; and one verdict, "Safe to merge" or "Do not merge yet", with the reason.
