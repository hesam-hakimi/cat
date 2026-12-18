ASKTD-70: finish the comment of the first review, in this same chat. Read-only and short.

Rules
- Edit only asktd-reviews/asktd70-comment.md and the end of asktd-reviews/asktd70-review.md. Change nothing in git, on the remote or in the existing working copies, and post, approve or merge nothing.
- Read main with git commands only (fetch, log, show, ls-tree, grep, diff, status). Create no worktree, install nothing, and run no build, test, script or query.
- Do not open, print or search any environment file (a file whose name starts with .env) in any folder, and do not list or print environment variables.
- In everything you write: roles (the author, the lead, the BSA, the data engineer), not names of persons. Name a table by its role and a column by what it holds. Write no real name of a schema, a table or a column, no value taken from the data, and no host name, storage address, URL, e-mail address or token.
- If a command is refused, try no other route: say in one line what was refused and what it leaves open, and go on.

Before you start
Fetch. If main has moved since your review, say in one line whether the contract changed, and go on.

What your review could not know
- The contract has no pull request. So the lead posts this comment on the Story, and the answer to it is a pull request of this Story.
- Pull request 27 belongs to ASKTD-74. It was reviewed in four passes and merged on the lead's decision, and he accepted its access script for the development sandbox on 1 December. Its code, tests, scripts and workbook are no matter of this review: a finding that rests only on them leaves the comment, and the review file marks it "of another Story".
- By the lead's word of 10 December the team writes its own assumptions. So points 1 to 7 do not wait for the data product team: the BSA and the data engineer agree them. What waits is the check on the DAC copy, and a point that the team cannot answer by itself.
- ASKTD-82 enters the two Deposits relationships as data from this contract: for each join its columns, its shape with the direction, and the rule on the snapshot date.

Rewrite asktd-reviews/asktd70-comment.md
Write it so that the lead can post it as it is. Keep its voice and its form: first person, short sentences, plain words, and each block with Now, Change, Done when and Ref.
1. First line: "Changes needed". Then one line: the draft claims no confirmation and holds no customer-level data, which is right; but none of the twelve points is agreed yet, with your numbers of the points that are a draft and that are open. Then one line: please bring the changes below in one pull request of this Story that changes only the contract, and put its link on the Story.
2. The heading "Before this Story can close", in place of "Before merge".
3. Block 1, "Mark each statement": as it is, but in the words of the Story: "who agreed it and the date" and "who owes the answer and a date", in place of the words on roles.
4. A new block 2, "Agree points 1 to 7 with the BSA". Now: what the file holds today for these seven points, in two or three lines with section and line: which are a draft, which are open, and whether the observed values of the coded columns stand there with their counts. Change: the BSA and the data engineer go through the seven points together and write the team's assumption for each, starting from what the data shows. For the status of an account, and for the status, the sign of the amount and the currency of a transaction: the observed values with their counts, totals only, and the meaning that the team assumes for each value. For the balance: the column, and the rule for a total across accounts on one date and across dates. Each assumption carries who agreed it and the date. A point that the team cannot assume stays open, with who owes the answer and a date. Nothing that only the team agreed is called confirmed. Done when: each of the seven points is an assumption with who agreed it and the date, or is open with its owner and a date; each observed value of a status column has a meaning or is marked open; the balance has its two rules.
5. Block 3, "State the two joins so that they can be entered as relationships": your block 2, changed. Now: as it is. Change: for each join, the join columns, and whether the snapshot date is one of them; whether the accounts table holds one row for each account and snapshot date; the shape of each join on one snapshot date, with its direction, as the team's assumption with who agreed it and the date, in place of the sentence that keeps the governed shape a draft; with it, why the wording of 23 November holds or does not hold; and that the development copies share few accounts and dates, so that the shape is checked again on the DAC copy. Your two sentences on what the counts of the file show stay, as what the manual copy shows, and so does your last sentence, on the evidence that the file must not claim. Done when: the file says what the manual copy shows and what the team assumes; a reader can enter each join as a relationship from the file alone, with its columns, its shape, its direction and the rule on the snapshot date; the wording of 23 November is corrected or confirmed, with the reason. Ref: as now, and ASKTD-82.
6. Blocks 4 and 5: your blocks 3 and 4, as they are.
7. Your block 5 leaves the comment.
8. "Can follow in another Story" stays as it is.
9. Close with one line: tell me on the Story when the pull request is up.
At most 75 lines, with an empty line before each heading and each list. Ids of Stories and of findings only in the Ref lines. The author cannot see the review file. Nothing about the review machine.

Report
Add a section "Comment finished", with the date, at the end of asktd-reviews/asktd70-review.md, and change nothing above it: for each finding where it went, and what changed in the draft.

On screen, at most 30 lines: one line for each finding, with its id, its severity, a title of a few words and where it went: the number of its block, "for the lead", "waits" or "of another Story"; in at most three lines, what the file holds today for points 5 to 7: observed values with counts or not, a meaning for any value or not, a rule for the balance or not; one line on whether the contract says that the development copies do not cover the same accounts and dates; one line on which of the names of an environment that you counted stand in the contract itself, by kind and number; the options of each point of your section "For the lead", one line each; one line on where your two review files are: inside a git working copy or not, and tracked, untracked or ignored there; the blocks of the draft by number and title, and its number of lines; what was refused, or nothing; and one verdict on the draft: "Ready to post" or "Not complete", with the reason.
