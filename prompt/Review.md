Pull request 37 (ASKTD-83): finish the comment of the first review with the lead's three decisions of 10 December. Read-only.

Rules
- Change nothing on the remote and nothing in the existing working copies. Do not approve, merge or post anything on GitHub or Jira.
- Read the heads of pull requests 37 and 35 and main with git commands only (fetch, log, show, ls-tree, grep, diff). Create no worktree, install nothing, and run no build and no test.
- Do not open, print or search any environment file (a file whose name starts with .env) in any folder, and do not list or print environment variables.
- In everything you write, use roles (the author, the lead), not names. Write no host name, URL, e-mail address or token.
- If a command is refused, try no other route: say in one line what was refused and what it leaves open, and go on.

Before you start
Use the folder of review files that the first review used. Read asktd-reviews/asktd83-review.md and the draft asktd-reviews/asktd83-comment.md. If the head of pull request 37 or of pull request 35 has moved since the review, say what changed and go on.

The lead's decisions of 10 December
- P83-01, the frontend build: this pull request regenerates the committed build of the frontend and its coverage file before merge, as the build instructions of the repository ask.
- P83-02, the order: pull request 35 merges first. After that, this pull request takes in main, keeps both guards in the SQL script and gives its own guard a number that main does not use, regenerates the build and the coverage file on top of main, and runs the backend suite and the frontend tests again. So the build is made once, after main holds pull request 35.
- P83-03, the migration: this pull request adds a migration script that a person applies to the existing database of the development sandbox: the new plan column, the builder columns that may now be empty, the new check of builder or plan, and the wider check on the dependency type, in the form of the migration scripts of pull request 35. The guard in the main script names it. The application still creates and alters no table.

From earlier decisions of the lead, with no new decision
- Record 0015: its status line goes back to "Accepted", as the lead set it on 1 December. The amendment line may stay as a dated note of what ASKTD-83 built. The row of the index matches.
- P83-04: the developer guide must not say that record 0015 leaves plans with fields of a second dataset open. It says that they are not modelled yet, and that what the generic builder takes as input is decided in the plan of ASKTD-84 (decision of 1 December).
- P83-05: no change in this pull request, and nothing about it in the comment.

Changes to the draft
Rewrite asktd-reviews/asktd83-comment.md so that the lead can post it as it is. Keep its voice and its form, and keep items 1 and 2 (P83-06 and P83-07) as they are. Then:
1. First line: "Ready to merge after fixes". Next line: items 1 to 5 can be done now; item 6 waits until pull request 35 is merged, so that the build is made once.
2. Item 3, the migration script (P83-03), with Now, Build, Done when and Ref. Build names the four changes and the form of the existing migration scripts. Done when: the script holds the four changes with the same names and types as the main script, and the message of the guard names the script.
3. Item 4, the status of record 0015, and item 5, the line of the developer guide (P83-04), each in two or three lines.
4. Item 6, after pull request 35 is merged (P83-02 and P83-01): take main into the branch; keep both guards and give yours a number that main does not use; regenerate the build and the coverage file on top of main, with the command that the build instructions of the repository name; run the backend suite and the frontend tests, and post the counts on the pull request. Done when: no conflict is left; the two guards have different numbers; the compiled files hold the plan screen.
5. Remove "Can follow in another Story": items 3 and 6 now cover it.
6. Close with one line: tell me on the pull request when all six items are pushed.
At most 70 lines, with an empty line before each heading and each list. Use no real name of a schema, a table or a column of the Deposits tables. The author cannot see the review file. Nothing about the review machine.

Report
Add a section "Comment finished", with the date and the heads of pull requests 37 and 35, at the end of asktd-reviews/asktd83-review.md, and change nothing above it: the three decisions of 10 December, and for items 3 and 6 the files that the author changes, each marked verified or inferred.

On screen, at most 10 lines: the heads, and whether they moved; the command for the build and the coverage file that the build instructions name, or that they name none; the folder and the names of the migration scripts of pull request 35; the items of the draft by number; the number of lines; what was refused, or nothing; and one verdict on the draft: "Ready to post" or "Not complete", with the reason.
