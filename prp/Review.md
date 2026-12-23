Pull request 48 (ASKTD-70): check the nine tasks of the author on the data contract, with the two joins taken as right, and write the comment anew. Read-only and short.

Rules
- Edit only asktd-reviews/asktd70-comment-2.md and the end of asktd-reviews/asktd70-review.md. If the review file is not in this folder, say so in one line and leave the record out. Change nothing in git, on the remote or in the existing working copies, and post, approve or merge nothing.
- Read main and the head of pull request 48 with git commands only (fetch, ls-remote, log, show, ls-tree, grep, diff, merge-base). Create no worktree, install nothing, and run no build, test, script or query.
- Do not open, print or search any environment file (a file whose name starts with .env) in any folder, and do not list or print environment variables.
- In everything you write: roles, not names of persons. Name a table by its role and a column by what it holds. Write no real name of a schema, a table or a column, no value taken from the data, and no host name, storage address, URL, e-mail address or token.
- If a command is refused, try no other route: say in one line what was refused and what it leaves open, and go on.

Before you start
Fetch main and the head of pull request 48. The contract is docs/deposits/data-contract.md. Say in one line each:
- the head of pull request 48 now, and what each commit after the one that begins 89c8777, its head on 18 December, changed in the contract;
- whether main, which began e631fad on 18 December, already holds the contract exactly as that head has it.
Read the whole contract at that head.

What the lead decided
- 18 December: for now no status is asked for a statement, and no line on who agreed it and when; an open point needs no owner and no date. His approval of the pull request counts as the confirmation of what the contract says. Points 9 to 12 are not asked of the author now.
- 23 December: he takes the two joins as right, as the contract states them. Do not weigh their counts or their evidence, and write nothing on it.
So a finding of the review of 18 December on a missing status, on a missing agreement, on points 9 to 12 or on the evidence of the joins falls.

The nine tasks that the lead gave the author on the Story
They are all that the author has to do so that the Story can close:
  1. The answers moved into the contract file, in one pull request of this Story that changes only that file, with its link on the Story.
  2. Point 1, written plainly or corrected: the tables keep history by the as-of date; the key of each table is its id together with the as-of date; the latest state is the rows of the latest as-of date.
  3. Point 2: the date columns with the meaning of each, how much history is kept, and which copy the numbers come from.
  4. Point 3: whether the as-of date is part of each join; the shape of accounts to account fees; the counts behind both joins; and whether the statement of the meeting of 23 November, that accounts to transactions is many-to-many, is right or wrong, and why.
  5. Point 4: the column of the accounts table that tells the two source systems apart, or that the table holds accounts of one system only.
  6. Point 5: the count of each status value; which values mean active, closed and charged-off; and what a normal open account holds in that column.
  7. Point 6: the status values with their counts, and which ones count; whether an amount can be negative; the currency column and its values.
  8. Point 7: the rule for the balance: summed across accounts on one as-of date, not across dates.
  9. Point 8: where the three sources are (the Data Compass export, the Confluence page, the STTM files), and which one wins when they differ.

Facts, by reading the head, each with the section and the line
1. Each of the nine tasks: done, partly done or not done, and in a few words what is missing. For task 4 say only whether each of its four parts is stated. The link on the Story is outside what you can see.
2. The two joins as the contract states them, one line each: the columns by what they hold, the shape with its direction, and whether the as-of date is part of the join.
3. Each place where the contract contradicts itself: a point that one part answers and another part still lists as open or as not known.

The comment
Write asktd-reviews/asktd70-comment-2.md anew, so that the lead can post it on the pull request as it is. In his voice, first person, short sentences and plain words, to the point: only what the author still has to do.
- If nothing is left, the whole comment is one line: "All nine tasks are done."
- Else the first line is "Still to do for ASKTD-70:", then a list numbered 1, 2, 3 and on, with an empty line between the items: one item for each task that is not done or partly done, in the order of the tasks, saying in one or two sentences what to add and in which section of the contract. If fact 3 found something, one more item: take out of the open questions what the contract now answers.
- No Now, Change, Done when or Ref, no id of a finding, no number of a task, nothing on a status or an agreement, on points 9 to 12, on the evidence of the joins or for another Story. At most 20 lines.

The record
Add a section "Nine tasks, 23 December", with the head, at the end of asktd-reviews/asktd70-review.md, and change nothing above it: facts 1 to 3, and one line that the findings named above fell by the lead's decisions. At most 25 lines.

On screen, at most 20 lines: the two lines of the start; the nine tasks, one line each; the two joins, one line each; fact 3, in at most two lines; the number of items of the comment; what was refused, or nothing; and one verdict: "All nine tasks are done" or the number of tasks that are left.
