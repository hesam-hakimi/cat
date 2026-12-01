Thanks, this is good work. The three decks cover what the Story asks: the current Collibra to Data Compass to DAC export process, the export steps, and how the nine tables relate. I especially like the split between confirmed, not documented and future work, the snapshot-aware joins, and the rule that a column is exported only when Data Treatment has a value.

To close this Story, please add three things:

1. Export-to-table mapping. For each column of the manual Data Compass (DAC) export, in the same order, write which table and column the value comes from, and the join path. ASKTD-96 needs this to rebuild the export from the tables.

2. Type names. Most export values (Business Description, Data Treatment, Security Classification) are in the Attribute table, and the Database > Schema > Table > Column path is in the Relation table. To read them, we need the type names: which attribute type and which relation type is which. Your analysis says these lookup tables are not available. Please find where the type names are (another table in the same copy, or the Data Compass API). If they are not available, write it here, because ASKTD-96 cannot rebuild the export without them.

3. Where the metadata sits. Write where the Data Compass copy is in ADLS and which snapshot date it has. This answers point 8 of ASKTD-70. If you cannot confirm it, mark it as open.

Please also post one finding on ASKTD-73: columns with a blank or "Not Populated" Data Treatment are not in the export. The import must report these columns, not drop them silently. If you can, list them for the three Deposits tables.

For ASKTD-96, the next step:
- Prove the mapping with one Deposits table, for example Accounts. On the same snapshot, the output must match the manual export row by row, or list each difference with its reason.
- Check the proposed links on the data (unique keys on the parent side, orphan rows). Today they come from the workbook, not from the data.
- The output file must have exactly the columns, names and order of the manual export, so ASKTD-73 can read it without any change.

The eight questions for the platform team are good. Please send them to the Data Compass team and copy me. They do not block us: for the January demo we import from the export file.

Thanks,
Hesam
