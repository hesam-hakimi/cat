I approve this pull request at 71cbbc0.

Checked on 31 December in the development sandbox:
- The pilot test (test_real_sqlserver_asktd84_pilot_parity.py) passed on the SQL Server at this commit: the four values of the new builder match those of the existing pilot. It left no row behind. This is the run that the other review asks for.
- The suite passes on a merge with main: 1,981 passed, 14 skipped.
- The two points of my last comment are done, up to one check in a test, named below.
- I have read decisions 11 to 20 of record 0015 and agree with the text.

Before the merge, on this page only:
1. Bring the description up to date; it still stands at 06ca43d. Take out the pre-merge status and the seven points that ask for a confirmation: they are decided in record 0015 or done. In what stays, correct three places: the record now has decisions 11 to 20, the branch does not hold the latest main, and the suite result is the one above. Add the final commit and the pilot run. Keep as limits: no joins yet, SQL Server only, and the Chat does not call the builder yet.
2. Mark the pull request as ready for review. Push nothing more to this branch, also no merge of main: I checked this commit, and it merges with main without conflicts. If the page asks for a push all the same, tell me first.
3. Ask the other reviewer to look again, with the pilot run above. That review still asks for changes. After that it can be merged.

For the second pull request of this Story, together with the joins, not now:
- Let the test of the saved breakdown (test_plan_sql_builder.py:349) also check the grouping by opening channel. When I took the grouping out, it still passed.
- Latest versus previous snapshot refuses some plans whose result names are all different, because the check also counts the plain names of the measures, and those are not columns of this result. Refuse only a name that really appears twice in the result.
