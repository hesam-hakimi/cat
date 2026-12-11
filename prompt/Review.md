Pull request 35 (ASKTD-73): finish the comment of round 5 with the lead's decision of 11 December on P73-27, after four facts read from git. Read-only.

Rules
- Change nothing on the remote and nothing in the existing working copies. Do not approve, merge or post anything on GitHub or Jira.
- Read the head of pull request 35 and main with git commands only (fetch, log, show, ls-tree, grep, diff). Create no worktree, install nothing, and run no build and no test.
- Do not open, print or search any environment file (a file whose name starts with .env) in any folder, and do not list or print environment variables.
- In everything you write, use roles (the author, the lead), not names. Write no host name, URL, e-mail address or token, and no name of a Deposits schema, table or column.
- If a command is refused, try no other route: say in one line what was refused and what it leaves open, and go on.

Before you start
Use the folder of review files that round 5 used. Read the section "Re-check after fixes, round 5" of asktd-reviews/asktd73-review.md, the draft asktd-reviews/asktd73-comment-recheck-5.md and the finished comment of round 4, asktd-reviews/asktd73-comment-recheck-4.md. Fetch. If the head of the pull request or main has moved since round 5, say what changed, in one line each, and go on.

The lead's decisions
- 11 December: P73-27 is accepted. Item 14 stays as commit 33073cf made it: a later import that names another Source for an existing dataset does not stop, the dataset keeps its first Source, and datasets that imports made for one physical table are merged into one record. The tests of that commit hold it. This replaces his decision of 8 December on item 14, which asked for a stop with a clear message.
- 10 December, item 22, unchanged: the catalogue shows a caller the Roles as on main.

Facts, by reading main and the head, each with file and line, marked verified or inferred
1. Item 22 in the comment of round 4: does its text give, as the rule of main, the condition that 33073cf added (every Role visible when the whole snapshot has no intents and no questions)?
2. On main, in the function of P73-28 and in what it calls: does any line make every Role visible to a caller when the whole snapshot has no intents and no questions? So, does the condition that 33073cf added change what any caller sees, compared with main?
3. The merge of datasets in 33073cf: what becomes of a relationship, a Metric, a Recipe or a grant that refers to a dataset record that the merge removes?
4. The document of the import: does a line still say that a later import with another Source stops with a conflict?

Changes to the draft
Rewrite asktd-reviews/asktd73-comment-recheck-5.md so that the lead can post it as it is. Keep its voice and its form, and keep the block of item 6 as it is, with these changes only:
1. After the line of the items that are done, one line: I accept the change of this round to item 14, said in one plain sentence, and it replaces my decision of 8 December.
2. Item 22, without "That is not what I asked for". If fact 1 is yes, Now says plainly that my comment of round 4 gave that condition as the rule of main, that this was wrong, and that the code of main is the yardstick. Now also says what the added condition does, by fact 2. Build: the line exactly as on main, and nothing else in the function changes. Done when: the function shows no difference from main, and the test that came with 0d5bd3e stays gone.
3. If fact 4 finds such a line: a block 23, the document of the import, with Now (file and line), Build (the rule of item 14 as it now is, in one line) and Done when; Ref P73-27.
4. Item 13: add one line: if a demo question fails in the run, record it as a defect with its steps, as the Story says, and do not work around it in this pull request.
5. The order: 6, 22, 23 if it is there, and 13 last.
Fact 3 changes nothing in the comment. At most 60 lines, with an empty line before each heading and each list. Ids of findings and Stories only in the Ref lines. The author cannot see the review file. Nothing about the review machine.

Report
Add a section "Comment of round 5 finished", with the date and the head, at the end of asktd-reviews/asktd73-review.md, and change nothing above it: the decisions above; facts 1 to 4, with file and line, and the words of item 22 in the comment of round 4; and that the point on item 20 in the part "For the lead" of round 5 is answered by the line added to item 13.

On screen, at most 10 lines: the head and main, and whether they moved; facts 1 to 4, one line each; the items of the draft by number, in order; the number of lines; what was refused, or nothing; and one verdict on the draft: "Ready to post" or "Not complete", with the reason.
