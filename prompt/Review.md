Pull request 35 (ASKTD-73): finish the comment of round 4 with the lead's decision of 10 December on P73-25. Read-only.

Rules
- Change nothing on the remote and nothing in the existing working copies. Do not approve, merge or post anything on GitHub or Jira.
- Read the head of pull request 35 and main with git commands only (fetch, log, show, ls-tree, grep, diff). Create no worktree, install nothing, and run no build and no test.
- Do not open, print or search any environment file (a file whose name starts with .env) in any folder, and do not list or print environment variables.
- In everything you write, use roles (the author, the lead), not names. Write no host name, URL, e-mail address or token, and no name of a Deposits schema, table or column.
- If a command is refused, try no other route: say in one line what was refused and what it leaves open, and go on.

Before you start
Use the folder of review files that round 4 used. Read the section "Re-check after fixes, round 4" of asktd-reviews/asktd73-review.md and the draft asktd-reviews/asktd73-comment-recheck-4.md. If the head has moved since round 4, say what changed and go on.

The lead's decision of 10 December
- P73-25, the change to which Roles a caller sees in the catalogue: it leaves this pull request, and the catalogue shows a caller the Roles as on main. If a caller with visible data but no visible questions needs Roles, that comes later in a change of its own, with its own review. Reason: the Story does not ask for it, and a caller must not learn of what the caller cannot see.

From earlier decisions of the lead, with no new decision
- Item 6 rests on the lead's decision of 7 December: every import stores the six classification columns and fills them from the export, in place of the line of the Story that left them out. The data treatment also stays in the difference report.

Changes to the draft
Rewrite asktd-reviews/asktd73-comment-recheck-4.md so that the lead can post it as it is. Keep its voice and its form, and keep the blocks as they are, with these changes only:
1. Number the new items after the old ones: 23 becomes 19, 24 becomes 20, 26 becomes 21, and the new block for P73-25 is 22. Item 13 stays last.
2. The line under "Not ready yet": all items of the earlier comments are done except 6 and 13; item 16 is done, but its commit also changed the Recipe options route, see item 20; items 19 to 22 are new in this round.
3. Item 6, in Build: add that the item is the lead's decision of 7 December, which replaces the line of the Story that left the classification columns out, and that the data treatment also stays in the difference report. Add one line: if the author sees a reason to keep this column out of the stored record, he says so on the pull request before he builds.
4. Item 22, the Roles a caller sees, with Now, Build, Done when and Ref, as the decision above says. Now names the commit, the file and the function. Done when: the projection and its tests are as on main, and the test that came with the change is gone.
At most 60 lines, with an empty line before each heading and each list. Ids of findings and Stories only in the Ref lines. The author cannot see the review file. Nothing about the review machine.

Report
Add a section "Comment of round 4 finished", with the date and the head, at the end of asktd-reviews/asktd73-review.md, and change nothing above it: the decision of 10 December, and for item 22 the files and functions that the author changes, each marked verified or inferred.

On screen, at most 8 lines: the head, and whether it moved; the items of the draft by number, in order; the number of lines; what was refused, or nothing; and one verdict on the draft: "Ready to post" or "Not complete", with the reason.
