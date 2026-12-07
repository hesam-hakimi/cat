Pull request for ASKTD-73 ("Metadata sync v1: Data Compass and the physical schema into the Registry"): first review, with a trial merge into the current main. Read-only.

Rules
- Change nothing on the remote and nothing in the existing working copies. Do not approve, merge or post anything on GitHub or Jira.
- Work only in a new detached worktree outside the existing working copies. A local merge commit there is allowed; push nothing and create no branch. Remove the worktree when you finish.
- Do not open, print or search any environment file (.env or .env.*) in any folder, and do not list or print environment variables. If a step needs a credential you do not have, skip it and say so.
- Never run a .sql script. Never run the import or the seed importer in a mode that writes. Do not connect to a real SQL Server: read the integration tests instead of running them.
- In everything you write, use roles (the author, the lead), not names. Write no host name, URL, e-mail address or token, and quote no row of an export file.
- If a command is refused, try no other route: say in one line what was refused and which check it leaves open, and go on with the next check.

The test environment
The section "First review, second run" in asktd-reviews/asktd106-review.md names an environment that was kept (64-bit Python 3.12, an install of requirements-test.txt with pip). If the requirements of the merged tree equal those it was built from, use it. If not, build a new one the same way beside it and keep it too; if the package source fails, install only the difference into the kept one and say so. Do not install from the lock files, and do not try the frontend install. Give in one line which environment you used.

Find the pull request
Find the open pull request that implements ASKTD-73: its title, branch or description names ASKTD-73, or it adds the import of the Data Compass export into the Registry. If there is none, or more than one, stop and tell me. If you cannot read the pull request page without a credential, read the branch with git and say so.

Before you start
Read decision record 0014 under docs/adr/ on main: what it decides on the one save path, on a stale save and on when an import publishes. Read findings P3-08 and P3-12 in asktd-reviews/pr23-review.md. Main holds pull requests 23, 31, 28, 29, 25 and 27. Pull request 34 (ASKTD-106, the Registry group) is open and in review.

What the Story asks (ASKTD-73)
Deliver:
1. An import with two inputs: the Excel export of Data Compass, read as Data Compass produces it, and the physical schema of the same tables in the environment where the import runs. Table name, column name and business description come from the export; data type and key come from the database. It writes the source, schema, product group, dataset and field records and records the provenance of the run: which file, which date, which environment. The reader of the export sits behind a small interface.
2. A binding for each environment names the schema under which each table sits there. The object identifier of a dataset comes from the schema and table of the binding, never from the dataset name. A table without a binding stops the import with a clear message.
3. The import adds to the current content of the Registry: every record that the file does not name is carried forward unchanged.
4. A dry-run mode shows the differences and writes nothing.
5. A difference report: columns found in only one input, type differences, fields without a business definition, columns with more than one definition, and the data treatment that the export names for each column. No definition is loaded for a column with more than one.
6. The business definitions go into a description on the dataset record and a description and a business term on the field record.
7. The import owns only the structural facts (names, type, key). It fills a business name or description only where there is none and never replaces one that a person wrote.
8. A guard on the existing seed import script: it stops with a message when the latest Registry version holds records that the seed files do not have.
9. A sync-metadata skill that runs the import in dry-run mode and summarises the differences.
10. The governed Registry settings switched on in the development sandbox, with a note on what changes in behaviour.
Done when:
- After one run in the development sandbox the Registry workspace lists the three Deposits datasets with all their columns beside the earlier datasets, and the provenance names the file, its date and the environment.
- The object identifier of each of the three datasets equals the schema and table of the binding.
- A second run with unchanged inputs publishes no new Registry version.
- A test shows that relationships, Metrics, Recipes and the datasets that the file does not name are identical before and after a run.
- The BSA has received the list of fields without a business definition and of columns with more than one.
- With the governed Registry settings on in the development sandbox, the existing demo questions still answer; a failure is recorded as a defect, not worked around.
Not in scope: relationships; any change to Metrics or Recipes; tables other than the three Deposits base tables; a scheduled run; a direct connection to Data Compass; storing the classification columns of the export; a run in the environment with production data.
Added by the lead's review note of 1 December: both import paths check the schema name with the rule of the setting REGISTRY_SQL_SCHEMA; this import checks no fixed number of records, and with item 8 the seed import script loses its fixed numbers too; a dataset or field that left the export is carried forward and listed in the difference report.

Rules of the lead that apply
- The real export is not committed: tests use a small synthetic file with the same columns. No customer-level row, server name or connection string is in the repository.
- The import writes through the repository layer of the Registry, never to its tables directly.
- SQL Server only. The application and its tests create or alter no table: a new table or column needs a script in the scripts folder that a person applies. A test on the real SQL Server runs inside a transaction that it rolls back, or deletes only the rows it created; it never drops a table and never touches a table outside the Registry.
- Every Registry flag stays off by default, and with every flag off nothing changes.

Check
1. Scope. The pull request number, its head and its base. List the changed files in groups: the import and its reader, Registry code, tests, scripts and SQL, configuration and dependencies, skills and documents, data files. Flag every change outside the ten items or inside "Not in scope", and every new setting, route, package, script, table and column. Is a workbook or another export in the pull request, and is it synthetic?
2. The ten items and the three points of the review note. For each: done, partly done or not done, with file and line and the test that covers it. For items 9 and 10 and for the sandbox evidence of "Done when", say what the repository shows and what you could not see.
3. Mutation. For each behaviour that has a test, in the worktree only: undo the behaviour, show that the test fails, and put it back. The behaviours: a dry run writes nothing; the records that the file does not name stay identical; an unchanged second run publishes no version; a table without a binding stops the import; the object identifier comes from the binding; a column with more than one definition loads none; a description that a person wrote is not replaced; a column that left the export is carried forward and listed; the guard of the seed import script; the check of the schema name. Name every behaviour without a test.
4. The save path. Does the import write only through the repository layer? Does it name the Registry version that it read, and what happens when the head has moved before the save: is that tested? When does it read the head, at the dry run or at the start of the applied run? Say where the pull request differs from decision record 0014.
5. Records and storage. What changes in the record types, in the stored form and in the SQL tables and scripts? Does a Registry that was written before this change still load? Does anything create or alter a table? What changes in the seed files and in their counts (4 datasets, 199 fields and 0 relationships today), in the catalogue answers and in the screen?
6. Inputs. How is the export read, and does the pull request add a package; if it does, are the requirements and both lock files regenerated together? Where is the binding kept, and what does it hold for the development sandbox? How is the physical schema read: over which connection, and only by reading? Are the classification columns left out of the Registry? Is the provenance free of a local path and of a name of a person?
7. Merge. Fetch. Say whether main holds pull request 34. In the worktree, start from the current main and merge the head of this pull request. Name both commits. If there is a conflict, list the files, say for each how to resolve it, skip checks 8 and 9 and say so. Name the files that this pull request shares with pull request 34, and say which of the two should merge first.
8. Every flag off. On the merged tree, with every Registry setting unset, repeat the comparison of the review of pull request 23 (the method is in asktd-reviews/pr23-review.md) between the current main and the merged tree: the routes and what they return, start-up, and the offline Chat comparison. Report every difference. Run scripts/check_sqlserver_only.py and its test.
9. Tests. Run the backend suite as CI runs it (no real SQL Server, no model) on the merged tree. Report passed, failed and skipped. Rerun every failing test alone, and say for each whether it also fails at the current main. For comparison: main with pull request 27 gave 1,506 passed, 0 failed, 12 skipped.

Report
Write asktd-reviews/asktd73-review.md: a findings table with id (P73-01 and on), severity (Blocker, Major, Minor, Question), file and line, what you found, why it matters, what is needed and done when; then the answers to checks 1 to 9, each statement marked verified or inferred. If the head moves while you work, say so.

Comment draft
Write asktd-reviews/asktd73-comment.md so that the lead can post it as it is. In his voice, first person, to the author, in simple and exact language: short sentences and plain words. No salutation. At most 40 lines. First line: "Ready to merge", "Ready to merge after fixes" or "Not ready yet". Then "Before merge", a numbered list. Each item starts with a title of a few plain words, then says what is wrong now and in which file, what to do, and when it is done; a finding id appears only after "Ref:" at the end of its item. The author cannot see the review file. An item that rests on decision record 0014 or on the review note, and not on the Story text, says so. Then "Can follow in another Story": a short list, only about the pull request and never about the review machine. If a merge of main is needed, it is the last item of the first list, with the files in conflict and how to resolve each.

On screen, at most 14 lines: the pull request number, both commits, and whether the branch holds the current main; whether main holds pull request 34, and the files shared with it; the size by group, and anything outside the ten items; the ten items in one line, each with done, partly or not done; the behaviours without a test, and those whose test passes without them; the save path against decision record 0014; tables, columns and packages added; conflicts or none; the differences with every flag off, or none; the guard; the test counts, and every failure with its rerun result; the environment used; what was refused, or nothing; the number of findings by severity, with each Blocker and Major in a few words; and one verdict, "Safe to merge" or "Do not merge yet", with the reason.
