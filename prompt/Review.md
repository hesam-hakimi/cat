Pull request 35 (ASKTD-73): item 6, the sixth classification column, checked from scratch, because the author says it is done and round 5 says it is not. One probe in a worktree, no commit. Read-only.

Rules
- Change nothing on the remote and nothing in the existing working copies. Approve, merge or post nothing on GitHub or Jira.
- Work only in one new detached worktree at the head of the pull request, outside the existing working copies. Make no commit there, never switch off or bypass a hook, push nothing and create no branch. When you finish, remove the worktree with its uncommitted changes, and check with git worktree list that it is gone.
- Do not open, print or search any environment file (a file whose name starts with .env) in any folder, and do not list or print environment variables. If a step needs a credential that you do not have, skip it and say so.
- Use the environment that round 5 used, unchanged, and install nothing. Never run a .sql script, never run the import, its command or the seed importer against a real database, and do not connect to a real SQL Server: use the fakes that the tests of the import already use.
- In everything you write, use roles (the author, the lead), not names. Write no host name, URL, e-mail address or token, no name of a Deposits schema, table or column, and no row of an export file. Use made-up names in the probe.
- If a command is refused, try no other route: say in one line what was refused and which check it leaves open, and go on.

The question
The author says that item 6 is done and that the review of round 5 is wrong. Round 5 found, at head 33073cf: the list of fields that the import fills lacks the data treatment; the parser sends the data treatment only to the evidence of the difference report; and a contract test asserts that it is absent from the stored metadata. Check from scratch. Take neither side, and do not rely on the conclusion of the review file.

The yardstick, from the lead's decision of 7 December and item 6 of the comments of rounds 4 and 5: every import, the first and a later one, stores the six classification columns and fills them from the export, the sixth like the other five; the data treatment also stays in the difference report; a test shows the sixth column saved.

Checks
1. Fetch. Name the head. If it moved since 33073cf, list the new commits with subject and files, and say which of them touch item 6.
2. The six columns: name them from the section "Comment draft finished" of asktd-reviews/asktd73-review.md, and say how the code names each. If the author could mean another column by the sixth, say so.
3. The path at the head, for each of the six, with file, function and line: read from the export; carried in the parsed record; handed to the save on the first import and on a later one; written by the SQL repository, in the insert and the update; the column for it in the schema script of the Registry. Say where the sixth differs from the other five, or that it does not.
4. The probe: a temporary test in the worktree that runs the import on a small made-up export in which all six columns have values: the preview, the commit, and a later import with one changed value, with the fakes of the import tests. Show the six values in what the import hands to the save, and in the statements that the SQL repository writes, after each step. Run it and show its output.
5. The committed tests: which test, if any, shows the sixth column saved. Quote the assertion of the contract test that round 5 cited, say what object it inspects, and whether it contradicts a stored sixth column. Run the tests of the metadata import and the contract tests, only those, and give passed, failed and skipped.
6. The difference report: does the data treatment still appear in it?

Report
Add a section "Item 6, checked from scratch", with the date and the head, at the end of asktd-reviews/asktd73-review.md, and change nothing above it: the answers to checks 1 to 6, each marked verified or inferred, and the code and output of the probe.

On screen, at most 12 lines, with no name of a Deposits schema, table or column: the head, and any new commit on item 6; the six columns and the code name of the sixth; where the sixth differs from the other five on the path, with file, function and line, or nowhere; the probe, with the sixth value after the preview, the commit and the later import; the committed test that shows the sixth saved, or none; the assertion of the contract test and what it inspects; the tests run, with their result; the difference report; what was refused, or nothing; and one verdict: "Item 6 done", "Item 6 not done" or "Item 6 done in part", with who is right (the author, the review of round 5, or each in part) and the one place in the code that settles it. If the head moved and a new commit did it, say that both were right at their time.
