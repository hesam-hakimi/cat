Pull request 35 (ASKTD-73): finish the comment of round 3 with the lead's three decisions of 9 December on the new findings. Read-only.

Rules
- Change nothing on the remote and nothing in the existing working copies. Do not approve, merge or post anything on GitHub or Jira.
- Read the head of pull request 35 and main with git commands only (fetch, log, show, ls-tree, grep, diff). Create no worktree, install nothing, and run no build and no test.
- Do not open, print or search any environment file (a file whose name starts with .env) in any folder, and do not list or print environment variables.
- In everything you write, use roles (the author, the lead), not names. Write no host name, URL, e-mail address or token.
- If a command is refused, try no other route: say in one line what was refused and what it leaves open, and go on.

Before you start
Use the folder of review files that round 3 used. Read the section "Re-check after fixes, round 3" of asktd-reviews/asktd73-review.md and the draft asktd-reviews/asktd73-comment-recheck-3.md. If the head has moved since round 3, say what changed and go on.

The lead's decisions of 9 December
- P73-21, the new local setting that grants every dataset: it leaves this pull request, with its code, its tests and its lines in the documents. Local work uses mock identity with the groups that it needs, as decided on 7 December for the local access path. One access rule stays.
- P73-20, the Recipe builders: the change leaves this pull request. The roster of builders, and the choice of a builder for a new Recipe, are again as on main. The Story says that any change to Metrics or Recipes is not in its scope; which builders a new Recipe may use is the work of ASKTD-83 and ASKTD-84.
- P73-22, retiring records on save: the rule stays only for the fields and the metadata columns of a dataset, with a test. For datasets and relationships it leaves this pull request: a save retires and reactivates neither of them, and behaves for them as on main. The test whose strict guard was loosened gets its guard back. The Story asks only for a test of a removed column, and it says that the import never creates, edits or drops a relationship; to deactivate a relationship is the work of ASKTD-82.

Changes to the draft
Rewrite asktd-reviews/asktd73-comment-recheck-3.md so that the lead can post it as it is. Keep its voice and its form, and keep the blocks of items 1, 3, 6, 7, 14 and 13 as they are, with these changes only:
1. The line under "Not ready yet". Name items 2, 4, 5, 8, 9, 10, 11, 12 and 15 as done. Then say that the items below are open, that the three new commits do not touch them, and that this comment lists everything that is open, so that the author needs no earlier list. Ask him to take the items in the order below, with item 13 last.
2. Item 1. Build: the stop holds in the dry run and in the applied run, and the setting with one schema for every table does not stand in for a missing binding. Done when, one more line: a test shows that the check of the physical table reads the schema that the binding names.
3. Item 3. If the description of a dataset or the business term of a field changes the stored form, say that the change comes as a script that a person applies, and that the code creates and alters no table.
4. The three new findings become items 16, 17 and 18, after item 14 and before item 13, each with a plain title and the parts Now, Build, Done when and Ref. A finding id stands only after "Ref:". Each block gives the decision as an instruction, not as a question, with its reason in one line:
- 16, the Recipe builders (P73-20). Build: take the change out. Done when: the roster of builders and the tests of the Recipes are as on main.
- 17, the local setting that grants every dataset (P73-21). Build: take it out, and use mock identity for local work. Done when: no setting gives a caller a dataset outside the caller's groups, and the tests that came with the setting are gone.
- 18, retiring records on save (P73-22). Build: keep the rule for fields and metadata columns only; for datasets and relationships the save behaves as on main; put the strict guard back. Done when: a test shows that the field of a removed column is retired and that a later import with the column brings it back; a test shows that a save retires no dataset and no relationship; the loosened test has its strict guard again.
5. Close with one line that asks the author to write on the pull request when all of it is pushed.
At most 70 lines, with an empty line before each heading and each list. Use no real name of a schema, a table or a column of the Deposits tables. The author cannot see the review file. Nothing about the review machine.

Report
Add a section "Comment of round 3 finished", with the date and the head, at the end of asktd-reviews/asktd73-review.md, and change nothing above it: the three decisions of 9 December, and for items 16, 17 and 18 the files and functions that the author has to change, each marked verified or inferred.

On screen, at most 12 lines: the head, and whether it moved; for item 17, whether mock identity can give a local developer the groups that the datasets need; for item 18 three facts, one line each: what main does today with a record that a new save no longer holds, which callers of the save the new rule reaches, and whether the code can keep the rule for fields and metadata columns alone without a larger change; the items of the draft by number; the number of lines; what was refused, or nothing; and one verdict on the draft: "Ready to post" or "Not complete", with the reason.
