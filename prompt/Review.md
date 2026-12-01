Question about the attached workbook. I need exact facts for planning: no summary, no advice, no report, no chart.

How the workbook is built
- One sheet lists source tables: the source sheet.
- Each other sheet describes the dataset of one use case: a use-case sheet. Each of its rows defines one column of that dataset: name, data type, description, intermediate table, original data source, source column, raw or derived, derived logic.

Rules
- Read every sheet in full, hidden sheets and hidden or filtered rows included. Run code on the file if you can, so that the counts are exact.
- The source sheet has a few rows of connection details above its table (a zone, a URL, a server, a database). Never repeat them. Give the text of a cell only, never the target of a link, and no host name or URL.
- Do not guess. Where you cannot find something out, write "not found".

Answer in at most 40 plain text lines, without a table and without a code block.
First line: whether you ran code on the file, and whether you read every row of every sheet; if not, which part you read.
Then:
a. each sheet: its name, the number of data rows, and how many of them were hidden;
b. each use-case sheet: its grain, if the sheet states it; the number of raw and of derived dataset columns; the names of all dataset columns on one line, in sheet order (for a use-case sheet whose dataset columns all come from one outside source: only their number and the name of that source); the source and intermediate tables it names, each with the number of dataset columns that come from it;
c. the tables of the source sheet that no use-case sheet names, and the tables that a use-case sheet names but the source sheet does not list;
d. any business question, target value or result figure that the workbook states, word for word, or "none". A threshold inside derived logic does not count.
