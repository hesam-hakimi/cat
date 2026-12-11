Pull request 35 (ASKTD-73): add one block to the finished comment of round 5, a guard on the merge of datasets, with the lead's second decision of 11 December. Read-only.

Rules
- Edit only asktd-reviews/asktd73-comment-recheck-5.md and the end of asktd-reviews/asktd73-review.md. Change nothing in git, on the remote or in the existing working copies, and post, approve or merge nothing.
- Read the head of pull request 35 with git commands only (fetch, log, show, grep, diff). Create no worktree, install nothing, and run no build and no test.
- Do not open, print or search any environment file (a file whose name starts with .env) in any folder, and do not list or print environment variables.
- In everything you write, use roles (the author, the lead), not names. Write no host name, URL, e-mail address or token, and no name of a Deposits schema, table or column.
- If a command is refused, try no other route: say in one line what was refused and what it leaves open, and go on.

Before you start
Use the folder of review files that round 5 used, and read the section "Comment of round 5 finished" of asktd-reviews/asktd73-review.md, with its fact 3. Fetch. If the head of the pull request has moved since round 5 (it begins 33073cf), say what changed and go on.

The lead's decision of 11 December, after fact 3
The merge of datasets that commit 33073cf added stays, with one guard: the merge never removes a dataset record that another record refers to, such as a relationship, a Metric, a Recipe or a grant. If it would, the preview and the commit both stop with a clear message that names the dataset and what refers to it, and write nothing. Metrics and Recipes are not changed to let the merge pass. A test holds it.

Changes to the draft
Change asktd-reviews/asktd73-comment-recheck-5.md, keeping its voice, its form and every other line:
1. At the end of the line in which I accept the change to item 14, add that the merge has the guard of item 24.
2. Add a block 24, the merge of datasets, after block 23 and before block 13: Now (the file and the function of the merge, and that a record which refers to the removed dataset is left pointing at nothing and drops out of view without an error), Build (the guard, as the decision says), Done when (a test in which a record refers to the dataset that the merge would remove shows that both runs stop with that message and write nothing; the merge tests of this round still pass) and Ref (the next free finding id after P73-28, and P73-27).
At most 60 lines, with an empty line before each heading and each list. Ids of findings and Stories only in the Ref lines. The author cannot see the review file. Nothing about the review machine.

Report
Add a section "Guard on the merge of datasets", with the date and the head, at the end of asktd-reviews/asktd73-review.md, and change nothing above it: the decision above, the new finding with its id, and the file and the function of the merge, marked verified or inferred.

On screen, at most 8 lines: the head, and whether it moved; block 24 as it reads; the number of lines; what was refused, or nothing; and one verdict on the draft: "Ready to post" or "Not complete", with the reason.
