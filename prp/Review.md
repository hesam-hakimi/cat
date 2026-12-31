Not ready yet, but close. I checked 7ef6c3f, also in the development sandbox. The sheet works: our two joins, in four rows, are found unchanged, and with a confirmer both would be confirmed in one version. The six sentences of the records are right, the old checks are gone, the new migration does no harm to main or to pull requests 41 and 46, and the suite passes. Five small points are left. Each change of code needs a test that fails without it.

1. The repair command can take a relationship out of the newest version (publication_repair.py:63). After a failed sheet with two relationships, then a corrected sheet with only one of them, then a repair, the newest version held the one that was left out and no longer the corrected one.
- It must not publish a row that a sheet has saved, also not the last one of a run. It names the row and says that the sheet has to run again.
- Nothing that was published in between may get lost: it builds on the newest version, or it stops and says what to do, as record 0014 asks (line 108). The same holds for the second run of a sheet. Test both with another relationship published in between.

2. The sheet says unchanged and publishes nothing when a failed API change has saved the same content but never published it (sheet_import.py:564). Unchanged must mean equal to the published version; a saved change that is not published yet goes out with the sheet. Test our real case too: the sheet that confirms our two joins fails at the publication, and the same sheet runs again.

3. A row with a confirmer and no evidence is still taken, as proposed (binding_validation.py:111). Refuse it in the shared function, so for the API as well.

4. The tests on the real SQL Server. When the second pair of rows fails, the clean-up does not know the ids of the first pair, and its rows stay (test_real_sqlserver_relationship_authoring.py:118). Set all ids before the first write. For that reason I have not run the three tests this time.

5. Record 0016, two sentences that say more than the code does. Change them to:
- Line 60: "It is created only through the protected Relationship API, a reviewed relationship-sheet import or, for the two Deposits relationships, the migration command; hardcoded join guidance and search-index rows are not authoring paths."
- Line 71: "Accepted rows retain the run of the import, the person who applied it, and their evidence, without retaining customer data."

In the description, the migration of source_batch_id has its place between the migration of the confirmation fields and the schema script.

Pull request 41 will probably be on main before this one. When it is, merge main into the branch and run the whole suite again.

Tell me here when all five are pushed, with the commit.
