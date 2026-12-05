Pull request 27 (ASKTD-74, "Make Deposits visible to the application"): check of the last fixes, with a trial merge into the current main. Read-only.

Rules
- Change nothing on the remote and nothing in the existing working copies. Do not approve, merge or post anything on GitHub or Jira.
- Work only in a new detached worktree outside the existing working copies. A local merge commit there is allowed; push nothing and create no branch. Remove the worktree when you finish.
- Do not open, print or search any environment file (.env or .env.*) in any folder. If a step needs a credential you do not have, skip it and say so.
- In everything you write, use roles (the author, the lead), not names. Write no host name, URL, e-mail address or token.
- If a command is refused, try no other route: say in one line what was refused and which check it leaves open, and go on with the next check.

The test environment
On 5 December the section "Trial merge with the current main" in asktd-reviews/pr25-review.md built a working environment on this machine and ran the whole backend suite. It used the 64-bit Python 3.12 of this machine: a new virtual environment, then an install of requirements-test.txt with pip. Build the virtual environment the same way, outside the working copies, and remove it at the end. Do not install from the lock files. If a package refuses this Python, name it, install the rest without it, and say which tests cannot run because of it. Give in one line the commands that built the environment.

Before you start
Read the sections "Pass 2" and "Pass 3" in asktd-reviews/pr27-review.md. They were made at head c985f23, which was not rebased. Two things were open, and on 3 December the lead asked the author for them and then for a rebase on main:
- The checklist sentence. It has to say that in the development sandbox access was set up by a script that uses the same repository and audit trail as the Access Management screens, and that the environment with production data will use the screens.
- The grants. Since the primary lane of the Chat checks access, 18 of the 49 built-in questions (for example Q03, Q05, Q06 and Q20) need a grant on one of four existing demo tables in dbo, which Pass 2 names. The author was to check the Access Management screens, create the missing entities and grants as for the three Deposits tables, for the groups that use the Chat today, and add that step to the checklist.
The author now reports the pull request ready. If the head is still c985f23, say so and go on.

What changed on main
Main now holds pull request 28 (the lock files and the path fix for asset paths) and pull request 29 (SQLite removed everywhere, the settings DB_BACKEND and SQLITE_PATH removed, the guard scripts/check_sqlserver_only.py added). It may also hold pull request 25 (mock identity only in development, with a lifespan that can stop start-up). The last review of pull request 29 counted four files that it shares with this pull request.

Check
1. What changed. The new head and its base. List the commits and files changed since c985f23, and flag every change outside the two open items. Is the branch rebased, and does it hold the current main? If it was rebased, compare the old and the new commits with git range-diff and say what differs beyond rebase context. Does main hold pull request 25?
2. The checklist sentence. Does it now say both things? Give the file and line.
3. The grants. How were the entities and grants for the four tables made: in the Access Management screens, or by the script? If the script changed: what it writes, for which groups, and whether it creates or alters a table. Does the checklist name the step, so that it can be repeated in the environment with production data? What shows that the four example questions answered: the checklist, a document, a commit message? Say what you could not see, for example the live Access Management data or the pull request page.
4. Merge. Fetch. In the worktree, start from the current main and merge the head of pull request 27. Name both commits. If there is a conflict, list the files, say for each how to resolve it, skip checks 5 to 8 and say so.
5. The merged result. Compare the merged tree with the current main. Does the difference hold only what ASKTD-74 needs? Is everything of pull requests 23, 28 and 29 still there, and of 25 if main holds it? For each file that this pull request shares with them, say whether both changes are in the result. Count the datasets, fields and relationships in the seed files: the importer of pull request 23 accepts exactly 4, 199 and 0.
6. The access check. On the merged tree, is the access context still on the primary lane? In the worktree only, remove it, show that the refusal test then fails, and put it back. Then, with the access that the script and the checklist now give, list each of the 49 built-in questions that the SQL policy still refuses, with the table it needs; if the repository does not show that access, say so. Say in one line what has to exist in a deployed environment before this pull request is deployed, so that the existing questions still answer.
7. The guard. Run scripts/check_sqlserver_only.py and its test on the merged tree. Does anything of this pull request still use SQLite, the removed settings or the removed sql_sqlite field?
8. Tests. Run the backend suite as CI runs it (no real SQL Server, no model) on the merged tree. Report passed, failed and skipped. Rerun every failing test alone, and say for each whether it also fails at the current main. For comparison: the current main gave 1,480 passed, 0 failed, 12 skipped without pull request 25, and 1,494 passed with it; at Pass 2 the head of this pull request had 12 tests more than its base.

Report
Add a section "Pass 4", with the date and both commits, at the end of asktd-reviews/pr27-review.md, and change nothing above it: the answers to checks 1 to 8, each statement marked verified or inferred, and any new finding, numbered after the last id in the report, with severity (Blocker, Major, Minor, Question), file and line, what is needed and done when.

Comment draft
Write asktd-reviews/pr27-comment-pass4.md in the lead's voice, first person, to the author, in simple and exact language, at most 15 lines. First line: "Ready to merge" or "Not ready yet". If something is still needed, a numbered list follows. The author cannot see the review file: each item says in full what is wrong, in which file, what to do and when it is done, and a finding id appears only after "Ref:" at the end of its item. If a rebase is needed, it is the last item, with the files in conflict and how to resolve each.

On screen, at most 12 lines: both commits, and whether the branch is rebased; whether main holds pull request 25; what changed since c985f23, and anything outside the two items; the checklist sentence; the grants: how they were made, what shows it, and what you could not see; conflicts or none; anything lost or extra, and the seed counts; the access check under the mutation, the built-in questions still refused, and what a deployed environment needs first; the guard; the test counts, and every failure with its rerun result; how the environment was built, or what failed; what was refused, or nothing; and one verdict, "Safe to merge" or "Do not merge yet", with the reason.
