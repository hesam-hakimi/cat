A small pull request for ASKTD-77: the four decision records and their rows in the index, to the default branch. This is not a Story stage: no slash command, no gate, no log entry, and nothing in the work record changes.

Why: on 30 Nov 2026 the lead decided that the four records go to the default branch in a small pull request of their own, before Sprint 2 planning. The pull request of the Story branch stays as it is, for the work record.

Rules
- Find the worktrees with git worktree list. Touch no worktree that holds the work of other people, and change nothing on the Story branch or on the workflow branch.
- Never open an environment file, and never print a token.
- Part 1 writes nothing outside this machine. Stop after it and wait for my word "go".

Part 1 - prepare
1. Fetch. Name the default branch of the remote and its head commit.
2. On the Story branch, check that the folder of the decision records at HEAD is the same as at commit f7af4b30a8cceef814411ad9c65e65ec42a94082, which the review passed. If it differs, stop and tell me.
3. Check that the numbers 0014 to 0017 are free in that folder on the default branch. If one is taken there, stop and tell me. If one is taken on another remote branch, apart from the Story branch, name that branch and go on.
4. Create a new branch from the head of the default branch, in a worktree of its own. Its name is the name of the Story branch with "-records" at the end.
5. Bring the four records over from the Story branch, byte for byte. Do not copy the index: take the index as it stands on the default branch and add the four rows of the Story branch to it, in the order of the numbers.
6. Check on the new branch: every link in the four records and in the four new rows leads to a file that exists on this branch; git diff --check passes; the difference to the default branch is exactly five files. Where a link leads nowhere, do not edit the record: list the link and stop.
7. Commit once, with the message "ASKTD-77: four decision records (0014 to 0017)".
8. Write the description below to a file outside the repository. Fill only the parts in angle brackets, from the files, and change no other word.
9. Show the dry run of a draft pull request from the new branch to the default branch, with the title and the description below. Use the GitHub script of the agent tools from the worktree of the Story branch. If its command cannot take this head and base, do not change the script: say what it needs, and show the one call that you would make instead.

Then stop. Show me in at most 20 lines: the default branch and its head; the results of steps 2, 3 and 6; the five files with their line counts; the commit; and the dry run.

Part 2 - after my "go"
10. Push the new branch without force.
11. Create the draft pull request, once. If a write fails, stop and tell me; do not try another way.
12. Show the number of the pull request and its state. Request no reviewer: the lead asks them himself.

Title: ASKTD-77: four decision records (0014 to 0017)

Description:

For the reviewers

This pull request holds four decision records and their rows in the index, and nothing else. I want them on the default branch before Sprint 2 planning, because the Stories of Sprint 2 build on them.

What I ask of you
- Read the four records.
- Every statement that begins "Decided by the lead:" is a decision that I took between 27 Nov and 2 Dec 2026. If you think that one is wrong, say so in a comment and give your reason. A decision that changes gets a dated amendment in its record.
- "What Is Not Decided" lists what stays open. Each item is decided in the Story that needs it.

What is in it
- <number and title of the first record>: <count> decided statements
- <number and title of the second record>: <count> decided statements
- <number and title of the third record>: <count> decided statements
- <number and title of the fourth record>: <count> decided statements
- Four rows in the index of the folder.

What is not in it
- No code. Each record says in its Context where the code differs today from what it decides.
- The work record of the Story: the plan, my decisions word for word, the tests and the reviews. It stays in the pull request of the Story branch.

How it was checked
- A test stage compared every decided statement with my recorded words.
- An agent review on another model family than the one that wrote the records failed on 2 Dec with four findings, one of them Major. I decided each of them, the records were corrected, and the second review passed.
- Where a decision differs from the text of a Story, the decision wins. Those Story texts are updated in the next revision of the Stories.

Ref: ASKTD-77; pull request 26; reviewed commit f7af4b30a8cceef814411ad9c65e65ec42a94082.
