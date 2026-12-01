Question about the two attached workbooks. I need exact facts for planning: no summary, no advice, no report, no chart.

The two workbooks (tell them apart by their content)
- Workbook A describes use-case datasets. One sheet lists source tables. Each other sheet is a use-case sheet: each of its rows defines one column of a dataset, with its original data source (one or more tables) and its column name in the original data source (one or more source columns).
- Workbook B lists the tables and columns of one data product: one row for each column.

Rules
- Read both workbooks in full. Run code on the files, so that the counts are exact.
- Compare names without regard to case, and without a schema, database or alias prefix. A cell of workbook A can name several tables or several source columns: split them.
- Match by name only. Do not guess a match from a description.
- Workbook A has a few rows of connection details above the table of its source sheet. Never repeat them, and give no host name or URL.
- Where you cannot find something out, write "not found".

Answer in at most 40 plain text lines, without a table and without a code block.
First line: whether you ran code, whether you read every row of both workbooks, and which columns of workbook B you took as the table name and as the column name.
Then:
a. each table of workbook B: its name and its number of columns;
b. for each table of workbook B: whether workbook A names a table of the same name; then the source table of workbook A most of whose source columns it holds: the name of that table, and how many of its source columns it holds out of how many;
c. for each use-case sheet of workbook A except the one on market positioning: the number of dataset columns; how many of them have all their source columns in workbook B, how many have some, how many have none, and how many name no source column; then the names of the dataset columns that have none, on one line;
d. for each table of workbook B: how many of its columns no use-case sheet uses.
