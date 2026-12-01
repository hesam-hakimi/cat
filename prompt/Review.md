Jira: two new delivery Stories, F-11 and F-12, and a dated review note on five existing Stories: ASKTD-73, ASKTD-74, ASKTD-82, ASKTD-98 and ASKTD-103. All of it comes from pass 3 of the review of the Registry pull request. Nothing else.

Authorisation: as the lead, I authorise only these changes. First, creating F-11 and F-12 with the same issue type as the delivery Stories, under the Epic of their Plan (P04 is ASKTD-6), with marker, labels and priority, and no sprint, assignee or estimate. Second, appending the review note below at the end of the description of each of the five Stories. Third, the "Relates" links below. Do not change the summary, status, sprint, story points, assignee, labels, priority or existing description text of any issue. Record this in your ledger with the date. Use the importer and the existing Jira connection with all their safeguards; never display a token, the Jira address or a full URL.

Source: the part of this file between BEGIN SOURCE and END SOURCE. Save it in your folder as a source file and record its hash in the ledger. It is plain ASCII: where it has " - " after an id, or ";" in the first line of a Story's list, render and title the Story as F-01 to F-10 were rendered and titled.

Before any write
- Search for the markers asktd-delivery:F-11 and asktd-delivery:F-12 and for both titles. Where an issue exists already, create nothing for it and tell me.
- Check that each of the five Stories still carries its marker (S1-04, S1-05, S2-01, F-01, F-07) and has no review note of 1 Dec 2026 yet.

Rendering: F-11 and F-12 as F-01 to F-10, with the sections that each one has; Later = Low. A review note as the planning notes on ASKTD-95 and ASKTD-96: appended after the existing text, "Review note" in bold, and the label at the start of each bullet in bold.

Links, type "Relates". Skip a pair that is already linked in any way.
- F-11 with F-12
- F-11 with ASKTD-77
- F-12 with ASKTD-98
- ASKTD-103 with ASKTD-105

Steps
1. Prepare everything and save a rendered preview of the seven texts in your folder. On screen, in at most 12 lines: F-11 and F-12 with title, Epic, priority and labels; the first line of each review note; the links. Write nothing to Jira before my "go".
2. After my "go": create F-11 and F-12 first. Then, in every text of the source, write the Jira key in brackets after the first mention of F-11 and F-12, as the existing Stories carry keys. Append the five notes and create the links. Read every changed issue back and confirm that the old description text is unchanged.
3. Rerun the four saved planning filters; their counts must not change. If the script that drew asktd-deps/dependency-map.html is in that folder, run it again.

Report in at most 8 lines: F-11 and F-12 with their keys, the notes appended, the links created or skipped, the filter counts, and anything refused with its error category.

BEGIN SOURCE

## F-11 - Clear answer when two changes to one Registry record meet (after the January demo)

asktd-delivery:F-11

- Sprint candidate: after the January demo; Priority: Later; Track: Platform
- Owner: to be named by the lead
- Plan: P04 - Registry and approved relationships for both providers
- Related planning Stories: Task 1 (Registry and Recipe workspace - S1 to S5)
- Labels: asktd-delivery, asktd-later-candidate
- Team rules: see S1-10 (ASKTD-79)

**Not now.** On 1 Dec 2026 the lead placed this Story after the January demo: while one central team maintains the Registry, two changes to the same record at the same moment are rare.

**User story.** As a Registry maintainer, I want a clear answer when my change meets another change to the same record, so that I reload and try again instead of seeing a server error.

**Use case.** Two maintainers save the same Recipe draft within the same second, or an import is applied while a maintainer saves a change. SQL Server stops one of the two writes as a deadlock, or rejects it as a duplicate key. Today the application passes the driver error on, and the user gets a general server error (500) that says neither what happened nor what to do.

**What to deliver.**
1. In every SQL Server write path of the Registry (the history, Metric, Recipe and workflow stores and the Registry repository), a deadlock (SQL Server error 1205) and a duplicate key (errors 2601 and 2627) become the same conflict answer that a stale save gets, with a message to reload and try again. No driver text reaches the user.
2. The import scripts stop with the same clear message, not with a driver error.
3. The log names the SQL Server error number and the request, without SQL text or values.
4. Real SQL Server tests in which two writes to the same record run at the same moment, and tests that force a deadlock and a duplicate key.

**Done when.**
- Two saves of the same record at the same moment: one succeeds, the other gets the conflict answer and never a server error, and the stored record is the one that succeeded.
- A forced deadlock and a forced duplicate key each give the conflict answer, and the log shows the error number without SQL text or values.
- The real SQL Server tests ran in the development sandbox and left no rows behind.

**Not in scope.** The fixes to the Registry history (F-12).

**Depends on.** The merge of the first part of the Registry pull request (planning Story Task 1, ASKTD-27); the lead's decision of 1 Dec 2026 for decision record 1 of S1-08 (ASKTD-77): every change goes through one save path, and a stale save fails.

**Review findings.** P3-05, pass 3 of the review of the Registry pull request.

**Copilot prompt.**
```text
In the SQL Server write paths of the Registry, give one clear answer when two writes to the same record meet. First read how each store writes (history, Metric, Recipe, workflow and the Registry repository) and what the API returns for a stale save; if no write path detects a stale save, stop and tell me before changing anything. Turn SQL Server error 1205 (deadlock) and errors 2601 and 2627 (duplicate key) into that same conflict answer, with a message to reload and try again, and make the import scripts stop with the same message. Never pass driver text to the user. Log the error number and the request, without SQL text or values. Add real SQL Server tests in which two writes to the same record run at the same moment, and tests that force a deadlock and a duplicate key. Run them in the development sandbox on dbo, inside a transaction that they roll back or only on rows that they create; never drop a table. Do not use SQLite.
```

**Terms.**
- Deadlock: two transactions wait for each other; SQL Server stops one of them with error 1205.
- Duplicate key: a write that would create a second row with the same unique key; SQL Server rejects it with error 2601 or 2627.
- Stale save: a save based on a version that another change has already replaced.
- Conflict answer: the answer of the API that says the record changed in the meantime.

## F-12 - Registry history (S2): fixes before it is switched on (after the January demo)

asktd-delivery:F-12

- Sprint candidate: after the January demo; Priority: Later; Track: Platform
- Owner: to be named by the lead
- Plan: P04 - Registry and approved relationships for both providers
- Related planning Stories: Task 1 (Registry and Recipe workspace - S1 to S5)
- Labels: asktd-delivery, asktd-later-candidate
- Team rules: see S1-10 (ASKTD-79)

**Not now.** On 1 Dec 2026 the lead placed this Story after the January demo. The history stage (S2) stays off in every environment until this Story is done.

**User story.** As a Registry maintainer, I want the history of the Registry to record only real changes, with who made them and when, and never to change once written, so that I can trust it when I compare two versions.

**Use case.** A maintainer opens the history of a dataset to see what changed between last month's import and today's, and who applied each one. In the history stage as merged, reading the Registry can itself create a history entry, the list stops after 100 entries, and the application may change a stored version afterwards.

**What to deliver.**
1. Reading creates nothing: a GET request never creates a capture or a history entry. A capture is made only on an explicit, validated event, such as an applied import or a publication.
2. Who and when: each capture stores who, when, which event or import, and the source, and the history API returns them. A detail that was not recorded shows as "Not recorded".
3. History does not change: the application may add and read stored versions and captures, never update or delete them. The permissions script in the scripts folder says so.
4. Comparison of two versions: records are matched by stable ID, the current user's access applies to both sides, and a record hidden from the user is not shown as added or removed.
5. One transaction: a workflow event, such as a publication, commits together with its capture and its audit entry, and a retry of the same event gives one capture, not two.
6. The whole list: the history list pages with a cursor instead of stopping at 100 entries.

**Done when.**
- Each item has a test that fails without the change.
- The changed permissions are applied by hand in the development sandbox, and a real SQL Server test shows that the application cannot change or delete a stored version.
- With every Registry flag off, the review's comparison with the main branch shows no change.

**Not in scope.** The answer when two different writes meet (F-11); the Chat path without the user's access context, the second part of the same review finding, which S1-05 (ASKTD-74) checks; the stages S3 to S5, apart from item 5.

**Depends on.** The merge of the first part of the Registry pull request (planning Story Task 1, ASKTD-27).

**Review findings.** P3-01, P3-02, P3-03 (first part), P3-04, P3-07 and P3-11, pass 3 of the review of the Registry pull request.

**Copilot prompt.**
```text
Fix the history stage (S2) of the Registry before it is switched on. Read the history store, its API and the scripts folder first. Make six changes, one commit each, each with a test that fails without it:
1. A GET request never creates a capture or a history entry; a capture is made only on an explicit, validated event.
2. Each capture stores who, when, which event or import, and the source, and the history API returns them; a detail that was not recorded shows as Not recorded.
3. The application may add and read stored versions and captures, never update or delete them; change the permissions script to match.
4. The comparison of two versions matches records by stable ID, applies the current user's access to both sides, and does not show a hidden record as added or removed.
5. A workflow event, its capture and its audit entry commit in one transaction; a retry of the same event gives one capture.
6. The history list pages with a cursor instead of stopping at 100 entries.
Keep every Registry flag off by default and change nothing for the Chat. Real SQL Server tests run in the development sandbox on dbo; on the history tables they roll back their transaction instead of deleting rows, because the application may not delete there. Never drop a table. Do not use SQLite.
```

**Terms.**
- History stage (S2): the second stage of the Registry workspace: stored versions of the Registry, their history and the comparison of two versions.
- Capture: the stored record that a validated event produced a Registry version, with who, when and which event.
- Stable ID: the identifier of a record that stays the same when its content changes.
- Cursor: the value that comes with one page of a list and asks for the next page.

## Review note for ASKTD-73 (S1-04)

Review note (1 Dec 2026). From pass 3 of the review of the first part of the Registry pull request (planning Story Task 1, ASKTD-27). Three points for this import:
- Schema name. Both import paths, this import and the seed import script of that pull request, check the schema name that they receive with the same rule as the setting REGISTRY_SQL_SCHEMA, and stop with a clear message otherwise. Today the seed import script accepts any value.
- No fixed numbers. The seed import script accepts exactly 4 datasets, 199 fields and 0 relationships, so it fails as soon as its input changes. This import checks no fixed number and reports the numbers that it read and wrote; with item 8, the seed import script loses its fixed numbers too.
- Records that left the export. A dataset or field that an earlier import loaded and that is no longer in the export is not retired by the import: it is carried forward unchanged and listed in the difference report, and a person decides. A renamed column shows as one removed and one added.
Ref: P3-08, P3-12.

## Review note for ASKTD-74 (S1-05)

Review note (1 Dec 2026). From pass 3 of the review of the first part of the Registry pull request (planning Story Task 1, ASKTD-27). Two points:
- Where the Chat reads metadata. The Chat does not see metadata that exists only in the Registry tables on SQL Server. Load the Deposits metadata through the existing metadata path, as item 2 says. Which source the Chat reads at run time is for decision record 1 of S1-08 (ASKTD-77).
- The refusal test. The review reports a Chat path that builds its SQL store without the user's access context, so that the table allowlist is not applied there. The test with a user without access goes through that path as well. If the question is not refused there, record a defect with its steps; do not work around it.
Ref: P3-03, P3-10.

## Review note for ASKTD-82 (S2-01)

Review note (1 Dec 2026). From pass 3 of the review of the first part of the Registry pull request (planning Story Task 1, ASKTD-27). Two points:
- No fixed number. The seed import script of that pull request accepts exactly 0 relationships. Before item 5 publishes any, that check is removed, with the other fixed numbers (review note on S1-04 (ASKTD-73)).
- Confirmed or not. A relationship record has no state that says whether a person confirmed it. Add one, for example proposed or confirmed, filled from the evidence and verifier columns of the sheet, so that the catalogue shows which relationships are confirmed.
Ref: P3-09.

## Review note for ASKTD-98 (F-01)

Review note (1 Dec 2026). From pass 3 of the review of the first part of the Registry pull request (planning Story Task 1, ASKTD-27). Four points for the migrations that replace the scripts folder:
- Schema. The scripts name the dbo schema directly. The migrations take the schema from the setting REGISTRY_SQL_SCHEMA.
- A way back. The scripts have no step back. Each migration has a downgrade, tested on an empty database.
- One order. Foreign keys and permissions are separate scripts today. Each migration creates its tables with their foreign keys and permissions; on stored versions and captures the application may add and read, never update or delete, as F-12 sets out.
- Reset. The reset script checks that the tables are empty and drops them in a separate step, so a row written in between is lost. It does not become a migration; if a reset is still needed, its check and its drop run in one transaction that locks the tables.
Ref: P3-06.

## Review note for ASKTD-103 (F-07)

Review note (1 Dec 2026). From pass 3 of the review of the first part of the Registry pull request (planning Story Task 1, ASKTD-27). Two changes to the checklist:
- New line 8. The real SQL Server tests of the Registry passed in this environment, on dbo, and left no rows behind. Who: the author of the Registry pull request. How it is checked: the test output with its date, and the number of Registry rows before and after the run. From: the real SQL Server test files of the first part of the Registry pull request; F-09 (ASKTD-105) later gives them a schema of their own.
- Line 7 comes first. The metadata is imported and checked before the catalogue is switched on, because the start-up check of the Registry only checks that the tables exist, not that they hold data. How it is checked: the latest Registry version holds the datasets and fields of the import report.
Ref: pass 3, answers to checks 3d and 5.

END SOURCE
