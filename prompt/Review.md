Pull request 35 (ASKTD-73): round 3 of the re-check, after the author reported it ready for review, with a trial merge into the current main and no commit. Read-only.

Rules
- Change nothing on the remote and nothing in the existing working copies. Do not approve, merge or post anything on GitHub or Jira.
- Work only in new detached worktrees outside the existing working copies. Make no commit there: since 8 December the commit hooks of the workflow act in every worktree that holds main. Do the trial merge without a commit, and never switch off or bypass a hook. Push nothing and create no branch. When you finish, remove the worktrees with their uncommitted changes, and check with git worktree list that they are gone.
- Do not open, print or search any environment file (a file whose name starts with .env) in any folder, and do not list or print environment variables. If a step needs a credential that you do not have, skip it and say so.
- Never run a .sql script. Never run the import, its command or the seed importer in a mode that writes. Do not connect to a real SQL Server: read the integration tests instead of running them.
- In everything you write, use roles (the author, the lead), not names. Write no host name, URL, e-mail address or token, and quote no row of an export file.
- If a command is refused, try no other route: say in one line what was refused and which check it leaves open, and go on with the next check.

The review files
They are in the folder asktd-reviews of the working copy where the earlier rounds ran. If the folder where you start has no asktd-reviews/asktd73-review.md, find it among the working copies (git worktree list), use that folder, and say so in one line.

The test environment
Use the environment that the section "First review, second run" of asktd-reviews/asktd106-review.md names, if the requirements of the merged tree equal those it was built from. If not, build a new one the same way beside it and keep it too. Do not install from the lock files, and do not try the frontend install. Give in one line which environment you used.

The lead's decisions
- 7 December: three decisions, in the section "Comment draft finished" of asktd-reviews/asktd73-review.md.
- 8 December, on item 1: the full binding for each table, as the Story says. A binding for each environment names the schema under which each table sits in that environment. The object identifier of a dataset comes from the schema and table of the binding, never from the workbook and never from the name of the dataset. A table without a binding stops the import with a clear message. One schema for every table from a setting is not enough.
- 8 December, on item 14: the Source field stays, and a person gives the source at the import. A later import never moves an existing dataset to another source: it stops with a clear message that names the dataset and both sources. A test holds this, and the document of the import says it in one line.

Before you start
Read asktd-reviews/asktd73-review.md with all its sections, the first comment asktd-reviews/asktd73-comment.md, and asktd-reviews/asktd73-comment-recheck-2.md. Say whether the review file has a section "Comment for the open items, explained". The yardstick for an open item is its "Done when" in the newest comment that names it, together with the decisions above. Where a decision asks for more than that comment said, the decision counts, and you say that the comment did not carry it. Fetch. List the commits since the head of round 2, each with its subject, and the files that they change, in groups. If nothing was pushed since round 2, say so and stop.

Check
1. Scope. Does anything since round 2 go beyond the six open items? Was any test removed or weakened? Name every new setting, route, package, script, table and column.
2. The six open items. For each: done, partly done or not done, with file, line and test.
- 1, the binding. Where does the binding live, and how does a person give it for an environment? Does the object identifier take the schema and table of the binding when the workbook names another schema? Does a table without a binding stop the dry run and the applied run, with nothing written? Is there a fallback for such a table: the setting with one schema, the workbook or the name of the dataset? Does the read of the physical schema use the place that the binding names? What became of the setting with one schema for every table?
- 14, the Source field. Does a later import that gives another source for a dataset that exists stop in the dry run and in the applied run, with nothing written and a message that names the dataset and both sources? Is there a test, and the line in the document of the import?
- 3, descriptions and the business term. Does the import fill a business name or a description only where there is none, and never replace one that is there? Three cases: none there and the export has one; one there and the export has another; the export is blank. Does the dataset record get its description from the export, and the field record a business term?
- 6, the sixth classification column. Is it loaded, saved and set by every import like the other five, and is the test that held it out turned round?
- 7, the provenance. Does it hold the file, its date and the environment, and no name and no address of a person, for any caller?
- 13, the run in the development sandbox. The author answers it on the page of the pull request, which you cannot see: say only what the repository shows.
3. Mutation. For each test that holds a behaviour named under items 1, 14, 3, 6 and 7, in a worktree only: undo the behaviour, show that the test fails, and put it back. Name every behaviour named there that has no test.
4. The items that were done: 2, 4, 5, 8, 9, 10, 11, 12 and 15. Was any of their tests changed since round 2, and do they still pass?
5. Records and storage. What changed since round 2 in the record types, in the stored form and in the SQL scripts? Does a Registry that was written before this pull request still load? Does anything create or alter a table?
6. Merge. Round 2 saw main at a commit that begins 3926d5e, and main has moved since. Say where it stands and, in one line, what it took in. Start from the current main and merge the head of this pull request, without a commit. Name both commits. If there is a conflict, list the files, say for each how to resolve it, skip checks 7 and 8 and say so.
7. Every flag off. On the merged tree, with every Registry setting unset, repeat the comparison of the earlier rounds between the current main and the merged tree: the routes and what they return, start-up, the configuration and the offline Chat comparison. Report every difference. Run scripts/check_sqlserver_only.py and its test.
8. Tests. Run the backend suite as CI runs it (no real SQL Server, no model) on the merged tree. Report passed, failed and skipped. Round 2 had 1,707 passed, 0 failed and 13 skipped on the older main: if the numbers differ, say how many tests the current main collects alone, without running them. Two test files outside this pull request fail now and then under load: if one of them fails, run it alone once and say so.
9. The frontend, by reading. If the frontend source changed since round 2: do the committed build and the coverage file match it, and which commit changed them last?

Report
Add a section "Re-check after fixes, round 3", with the date and the head, at the end of asktd-reviews/asktd73-review.md, and change nothing above it: for each of the six items done, partly done or not done, with file, line and test, each statement marked verified or inferred; the answers to checks 1 and 3 to 9; and every new finding, with the next free id.

Comment draft
Write asktd-reviews/asktd73-comment-recheck-3.md so that the lead can post it as it is. In his voice, first person, to the author, in simple and exact language: short sentences and plain words, for a reader who was in none of the talks. No salutation. At most 60 lines, with an empty line before each heading and each list. First line: "Ready to merge", "Ready to merge after fixes" or "Not ready yet". Then one line that names the items that are done, by their numbers in the first comment. Then, only if something is open, "Before merge": one block for each open item, under its number and its title, with these parts, each a short line or a short list:
- Now: what the code does today, with the file and the function.
- Build: what has to hold when it is done, as plain behaviour, and what must not be done. Where the earlier comment did not carry a decision of the lead, say the decision in plain words and add one small example with made-up names, marked as an example.
- Done when: each test in one line, said as what it shows.
- Ref: the finding ids.
A new finding is a block in the same form. Item 13, if the repository does not show it, is the last block, in two lines. Where the Story and the decisions leave the how open, say only what has to hold. Use no real name of a schema, a table or a column of the Deposits tables. The author cannot see the review file. Nothing about the review machine.

On screen, at most 14 lines: whether the section "Comment for the open items, explained" exists; the head, and the number of commits since round 2; where main stands, and the result of the merge; each of the six items with done, partly done or not done; anything outside the six items, and any test removed or weakened; the mutations, and the behaviours without a test; the items that were done before; every flag off, and the guard; the suite; what was refused, or nothing; each new finding in a few words; and one verdict, "Safe to merge" or "Do not merge yet", with the reason. If item 13 is the only open item, say so in the verdict.
