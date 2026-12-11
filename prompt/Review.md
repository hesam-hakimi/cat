Item 6: PCI DSS is done, but it is not the sixth column I meant.

I checked again from scratch at 1e82fde, with a probe and the tests. PCI DSS is stored on the first import and updated by a later one, and your test shows it.

My decision of 7 December names six classification columns: personal identifier type, personal identifier special category, security classification candidate, PII, PCI DSS, and de-identification data treatment. The sixth is the de-identification data treatment. My comment did not name it, and it should have.

The data treatment is still not stored, on the first import or a later one:
- excel_parser.py, parse_metadata_rows, line 301: it is taken out of the row before the record is built, so it only reaches the difference report.
- registry_contract.py, METADATA_IMPORT_FIELDS, lines 172-187: it is not in the list, so it is set to None before the save.
- test_registry_metadata_import_contracts.py, line 224: a test asserts that it is absent from the stored metadata.

The schema and the SQL insert and update already have a column for it, so no migration is needed.

What I need:
- store it and fill it from the export on every import, like the other five;
- keep it in the difference report too;
- turn the test at line 224 round;
- add it to your test in test_registry_metadata_import_api.py (around line 1251), so that the test shows it saved and then updated by a later import.

The other blocks of my last comment stand. I will check your four new commits in the next round.
