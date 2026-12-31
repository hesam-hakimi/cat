Pull request 40 (ASKTD-82): the re-check of 31 December, after the author's answer to my six points of 30 December. This is a step of my review, not a Story stage: no slash command, no gate and no entry in a record. Work in the review worktree of this chat.

Rules
- Allowed changes, and no others: a fetch of main and of the heads of pull requests 40, 41, 46 and 48 into references of your own, so that no branch and no remote branch of this clone moves; the move of the review worktree to the new head; its Python environment, only if a requirement file changed; probes and trial sheets of your own in a folder that the repository ignores; mutations and a trial merge inside the worktree, each put back at once with git restore or git merge --abort, never with git stash; what the tests of D4 write and remove; and the review file. No commit, no push, no new branch, nothing to GitHub or to Jira. No other worktree is touched.
- Do not open, print or search any environment file (a file whose name starts with .env) in any folder, and do not list or print environment variables. The code of the application loads its settings by itself; you do not.
- Only D1 to D4 connect to the database. It is read only, but for the tests of D4: run no script on it, no command in its apply mode, and publish nothing. The suite, the probes and the mutations run with a fake in place of the connection.
- Roles, not names of persons. No host, server, database name, URL, user, group or token. No real name of a schema, table, view or column of the Deposits data: a table by its role, a column by what it holds. No count of the Deposits data. Numbers of rows of the Registry tables may be given.
- Mark each statement verified (you ran it or read the line) or inferred. A mistake in a command of your own is corrected and run again, at most three times. A refusal is one line, and you go on.
- One process at a time, no subagents, and nothing left running.
- Weigh each gap. It is a Blocker or a Major only if a relationship gets lost, doubled, wrong, or confirmed without a person; if something breaks that works on main; or if one of my six points is not met. A behaviour that is right but has no test is a Major only for 1a to 1g and 2. Everything else is a Minor or a Question.
- Left out of this review on purpose, so no finding: the exit code of "cannot tell"; no run with the foreign keys before the merge; relationship rows in the old form, which the migration of the confirmation fields refuses; the same dataset at both ends; no check of the person who runs a command.

Start
The last head that you checked is d7efa57. The author names 7ef6c3f as final, six commits later. If the head is another one, say so and check the newest. If a tracked file of the worktree is changed before you move it, stop and tell me. Say where main stands, whether the head holds it, and whether main holds pull request 48. Name each changed file that none of the six points explains.

The six points
For each: done, partly done or not done, with file, line and test, and exactly what is missing. My comment asks that each change of code has a test that fails without it: undo each behaviour of 1 and 2 on its own, name the test that fails, and put it back. Where a probe uses a fake, say also by reading whether the real repository does the same, above all in its SQL.
1. The sheet. This has to hold:
a) Rows with the same two datasets form one relationship, one key pair for each row. If one row is wrong, or if they differ in anything but the two fields, all of them are rejected and each is named.
b) An existing relationship is found by its two datasets, also one that a failed run has saved. The rows change it. Without a difference nothing changes and no version is published. With more than one active relationship for the two datasets the rows are rejected.
c) A confirmed relationship changes only if the rows name a confirmer, and a deactivated one stays as it is. Both are reported.
d) The preview says for each relationship: new, changed, unchanged, left alone or rejected. It writes nothing.
e) One sheet is one version or none. After a failed publication a second run of the same sheet brings it in as one version, without a double, and the repair command leaves its rows alone and says so.
f) The rules of the API hold for the sheet too, in the one shared function: no key pair twice, the length of the date rule, no confirmer without evidence. The API still refuses what it refused before, with the same status and a clear message.
g) A sheet with our two Deposits joins, in four rows, creates both in one version where they are missing, changes nothing where they exist, and sets both to confirmed when the rows name a confirmer.
Then try each of these with fakes, and say what is saved, what is published, in how many versions, and whether something stays saved that no command can finish:
- the rows of one relationship apart from each other and in another order;
- the same two datasets with other upper and lower case or with blanks around them; and with from and to exchanged;
- the same sheet again after a person has confirmed the relationship through the API;
- a confirmed relationship, rows with other key pairs and the same confirmer as before (the author writes: a new confirmer);
- one active and one deactivated relationship for the same two datasets;
- a published relationship with a newer change that was saved through the API but never published;
- a run that stops after the first of two relationships is saved, then the same sheet again;
- a failed publication, then a corrected sheet that no longer names one of the two relationships, then the repair command;
- a failed publication, then a change of one of the two relationships through the API, then the same sheet again.
2. The migration command leaves a deactivated relationship alone, with the same keys and with other ones, and reports it. A second run still changes nothing.
3. Retired fields. The two checks for an active field and the retirement guard are gone with their tests, and nothing refers to them. Did one of the five removed tests also cover something else? Was any other test removed or made weaker?
4. Records 0014 and 0016. I compare my six sentences myself, from part B below. Name each other sentence of the two records that says something else than the code at this head, above all on the sheet, the repair, and who may apply or confirm.
5. The description of the pull request. I read it myself. Give me for it: the scripts that a person runs on a database as main leaves it, in the right order, with the new one in its place; what is still to run on the sandbox as it is now; and, in at most three lines, how a person confirms the two relationships with the sheet after my approval of pull request 48.
6. Tests. The tests on the real SQL Server add their rows inside the try block, and the clean-up also works when only a part of those rows exists. No count of the Deposits data is left in a file that this branch changes against main.

Beyond the six
7. The author names a new migration, source_batch_id, and has applied it to the sandbox. I take it for a column that says from which run of a sheet a row came. Is the script guarded, in one transaction, and harmless when it runs twice? Does the schema script create the same column for a new database? May the column stay empty, so that the code of main and of pull requests 41 and 46 still reads and writes the table? What does this head do on a database without the column? Does the column enter the content of a Registry version, or its hash?
8. Merge and suite. If the head does not hold main, merge main in the worktree without a commit and report the conflicts. On that tree, or at the head if it holds main, run the backend suite once as CI runs it: passed, failed, skipped. A test that fails is run alone once. With every Registry setting unset, do the routes, the start-up and the defaults equal those of main, apart from what you found on 30 December? Then, without touching a working copy: does the head merge with the heads of pull requests 41 and 46, by file, and did the six commits change the relationship fields of a Registry version, or how a version is read?

The database of the sandbox, at the head and with every mutation put back
- D1. The newest Registry version: does it hold our two Deposits relationships and no other, both active and proposed, each with its two key pairs, evidence without a count and no confirmer? Which versions are newer than the one that you saw on 30 December, and what did each change? Compare the number of rows of each Registry table with those in your review file. Is there a relationship that is saved and not published, or a row of a test or of a trial of the author?
- D2. The new column of 7: is it there as the script defines it, and is it empty in all present rows?
- D3. From the command line, in preview mode only, after you made sure in the code that this mode writes nothing: the migration command; and the sheet command with three trial sheets. A script of your own builds them from the newest version, so that no real name appears in your answer: our two joins as they stand, in four rows; the same with a confirmer called Reviewer; and the first one with a wrong field in one row. I expect: both unchanged; both changed; one rejected with its two rows named and the other one unchanged. Remove the sheets afterwards.
- D4. The three tests on the real SQL Server, once, and only if your reading in 6 shows that each removes exactly what it wrote, also after a failure. Give the number of rows of every Registry table before and after, or the words all equal. If a number differs, change nothing and say which rows are left. Which SQL statements of the new code run neither in these tests nor in D3?

Review file
Add a section "Re-check of 31 December" to asktd82-review.md: the full answers; which of your findings P82-21 to P82-42 are still open; new findings from P82-43 on, with file and line; "Still to do for the author", one line each; and "For the lead", only what my points and decisions do not settle, with the options and their cost. Write no comment for the page.

Then show me, in plain text, without a table or a code block:
A. In at most 45 lines: the start; the six points by number, for 1 each letter and each trial, with the state and what is missing; 7 and 8; D1 to D4; each open Blocker and Major in one line with file and line, and the number of the others; each point of "For the lead", or the word none; what is still to do for the author, with file and line, or the word nothing; what was refused or failed, or the word nothing; the last git status --short of the worktree, or the word empty; and one verdict with its reason: "Safe to merge" or "Do not merge yet".
B. Word for word, each with its record and line: every sentence of records 0014 and 0016 that changed since d7efa57, and below them each sentence that point 4 names with what the code does instead, or the word none.
Then stop. The worktree stays.
