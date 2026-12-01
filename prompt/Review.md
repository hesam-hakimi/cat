# AskTD - ASKTD-77: the lead's decisions on the four decision records (log)

Started on 1 December 2026 by the planning session; last entry at 13:02 Toronto time. One entry for each decision of the lead on decision records 0014 to 0017, written on the day he takes it. The list of the statements, the options and the recommendations are in ASKTD_77_RECORDS_DECISION_SHEET_2026-12-01.md in this folder, and the item numbers are those of that sheet. Where the sheet still says "open" for an entry below, this log counts. The records themselves change only in the correction run that follows the decisions.

In the chat with the lead the decisions carry the numbers 1, 2 and 3 for R1, R2 and R3, and 4 for R7. Since 12:54 he is asked to answer with the number and the letter, for example "4a", because two short answers of 12:48 and 12:49 could not be told apart.

## Decisions taken

| # | When | Decision | His words | What follows |
|---|---|---|---|---|
| R1 | 1 Dec 2026, 11:35 | Statements 7, 8, 10, 11; 20, 21, 22, 24, 25; 31, 32, 33, 34, 36, 37; 45 to 52 are accepted as written (23 statements) | "option a", in Persian | each becomes a decided statement with this date |
| R9 | 1 Dec 2026, 12:12 | Record 0015 gets a new statement: a Recipe depends on the records that it names, not on the version of the whole Registry; only a breaking change to those records sends it to review | "i agree", to the proposal put to him in Persian at 12:11 | the English wording below, put to him at 12:15; not corrected by him |
| R2 | 1 Dec 2026, 12:48 | Statement 9 of record 0014 is accepted as written: every change to the Registry goes through one save path, and a stale save fails, for an import as for a change through the API | "a"; confirmed at 12:54 with "yes , both" | it becomes a decided statement with this date; one line for ASKTD-73 (below) |
| R3 | 1 Dec 2026, 12:54 | An import publishes when a maintainer applies it, after the dry-run report or the preview; a change through the API keeps the review and publication steps | "i'm ok with a" at 12:49; asked which decision he meant, he answered at 12:54 "yes , both" | statement 35 of record 0016 changes in one sentence, and item 18 of record 0014 closes; the English wording below, put to him at 12:57 |
| R7 | 1 Dec 2026, 12:59 | The relationship review sheet is a governed input of its own, not a projection of the Data Compass export; the import from Excel files is supported as well | "4A - we need to support to import from excel files  as well" | items 17 and 39 close; the English wording below, put to him at 13:02 |

Still proposed after these five: statements 23 and 53.

## R9: wording and background

Wording for record 0015, as put to the lead on 1 Dec at 12:15:

"A Recipe depends on the datasets, fields and relationships that it names, not on the version of the Registry as a whole. An additive change, such as a new table or column, leaves every Recipe valid. Only a breaking change to a record that it names (removed, renamed or deactivated, or a changed type or key) sends that Recipe to review."

- How it came up. At 12:08 the lead said that the data may change a lot, because there may be several data products, and at 12:11 he asked whether adding one column to a data product would make all Recipes invalid.
- Source of the answer: S2-06 (ASKTD-91) of the delivery Stories file. It classifies a change as additive (new table or column) or breaking (removed or renamed column, changed type, changed key), lists for each breaking change the relationships, Recipes and benchmark cases that use the affected field as "needs review", and says that the sync edits or deletes no relationship, Metric, Recipe or benchmark case.
- Why a statement is needed: no statement and no open item in the list of D1 says what a new Registry version does to a Recipe. The candidate layout of the Stories file keeps "the Registry version the Recipe was checked against" with each Recipe version; read strictly, every new version would make every Recipe invalid.
- Not decided by this: how a Recipe is marked for review before ASKTD-91 exists. ASKTD-91 is placed after the January demo; until then the validation on save of ASKTD-83 is the only check.

## R2: background

- Asked at 11:45. At 12:08 the lead asked which option works better when the data changes a lot. The planning session answered a: without the rule the second of two overlapping writes silently replaces the first, and that becomes more likely with more data products.
- The cost that was named to him: the version is one for the whole Registry, so an import for one data product can fail because another data product changed; the import is then run again.

## R3: wording and background

Wording, as put to the lead on 1 Dec at 12:57:

"An import publishes a new Registry version when a maintainer applies it, after reading the dry-run report or the preview. This holds for the metadata import of ASKTD-73 and for the relationship sheet import of ASKTD-82. A change through the API passes the review and publication steps of the authoring workflow."

- Where it goes: record 0014 as a decided statement, which closes its item 18; statement 35 of record 0016 is brought in line and keeps its other sentences (accepted Relationships become immutable Registry revisions; the runtime reads only the published authorized projection for one Registry capture or version).
- What was put to him as the reasons for a: the text of ASKTD-73 says that an applied run publishes one new Registry version, and only the central team runs an import; his statement of 30 Nov that the import from a file does not depend on an API; with several data products there are many imports, and two more steps for each slow the work.
- The cost that was named to him: one person alone publishes an import; the second control is the review of the sheet before the import.
- Not part of this decision: the load of a Recipe from a file (ASKTD-83).
- Not known: whether the review and publication steps can be reached without the API at the read commit of the Registry pull request.

## R7: wording and background

Wording for record 0016, as put to the lead on 1 Dec at 13:02:

"The relationship review sheet is a governed input of its own, not a projection of the Data Compass export. The import accepts it as an Excel file."

- Source put to him: assumption 4 in section 3 of the delivery Stories file, stated in the meeting of 23 Nov: Data Compass holds the business definitions of tables and columns and does not hold how the tables join. In S2-01 (ASKTD-82) the BSA fills the sheet from the joins confirmed in ASKTD-70.
- His addition on Excel is read by the planning session as: the relationship sheet can be an Excel file, as the metadata import reads the Excel export of Data Compass. This reading was put to him at 13:02 for correction. It is not read as a rule for the load of a Recipe from a file, which ASKTD-83 describes as YAML.
- Where it goes: record 0016 as a decided statement, which closes its item 39; item 17 of record 0014 closes with a pointer to it.

## Inputs for Revision 9 of the delivery Stories

Nothing here is started; Revision 9 waits for the lead's go-ahead.

- From R2, for ASKTD-73: the import names the Registry version that it read and fails when the head has moved.
- Proposed by the planning session with R2 and not decided by the lead, for ASKTD-73: the applied run reads the head itself when it starts, not at the time of the dry run, so that the window for a stale save is seconds.
- From R9, for ASKTD-83: the validation of a Recipe names records, and a new Registry version alone does not make a Recipe invalid.
- From R3, for ASKTD-82: item 1 says that every change publishes a new Registry version; for the route through the API that holds after the review and publication steps, and the sheet import publishes when it is applied.
- From R7, for ASKTD-82: item 2 names "a reviewed sheet"; the import accepts it as an Excel file.

## Open

- R4 (statement 23), R5 (statement 53), R6 (the gap check): after the result of D2, which has not come.
- R8 (the status of the records): last.
- For R6: the publication unit (item 12) is the question behind the lead's remark on several data products: one version for the whole Registry, or one for each data product.
