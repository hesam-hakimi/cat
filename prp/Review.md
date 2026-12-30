Good progress. I ran the pilot test on 30 December at 494c35b, against the SQL Server of the development sandbox. It passed and left no row behind. Items 2, 4 and 8 of my last comment are done. The six points below are left. Each change of behaviour needs a test that fails without it.

1. Filters.
   - Each of the seven methods applies the filters of its plan to the rows first, before it calculates anything, and each has its own test for that. Today five of them ignore a saved filter and say nothing, so the number is wrong and nobody sees it (plan_sql_builder.py:530).
   - The operators are three: equal, from (on or after) and to (on or before, the whole last day included). Today only equal exists (recipe_contracts.py:57). From and to work together on one date field.
   - Add a test that saves this plan and finds every filter and every measure in its SQL: a breakdown with three measures, two of them averages, filtered by from and to on one date field and by equal on the snapshot date.
   - Add tests that fail when a filter is tied by its name, when the only parameter is used as a fallback, and when a filter with a blank parameter is saved.

2. Values in the SQL. This point is new. Today a filter value is written into the SQL text (plan_sql_builder.py:485). Bind it if the execution path takes parameters. If it does not, check the value against the type of the field that it filters, refuse one that does not fit, and let sqlglot write it as a literal. Tell me here which of the two you did. A test shows that a value with a quote in it stays a value.

3. Three kinds of plan are refused on save, with a clear message.
   - Latest versus previous snapshot with an aggregation other than sum. Today it is saved and fails when the SQL is built (plan_sql_builder.py:242).
   - Latest versus previous snapshot, or trend, with a field to group by. Today both drop that field and say nothing. The period of the trend is not meant.
   - Any method with two result columns of the same name. Today only top-N checks this (recipe_contracts.py:291).

4. The pilot test (test_real_sqlserver_asktd84_pilot_parity.py).
   - When the column of the stored plan is missing, it says so in clear words. Today it shows a bare driver error (line 157).
   - It fails when the pilot returns more than one row (line 224).
   - Your test that it fails and does not skip, once it is switched on, catches nothing yet: I put the skip back, and that test was skipped too. It has to fail then.

5. Top-N. Two tests are missing: a default outside the allowed values, and a blank ranking measure. Both are refused on save.

6. Record 0015.
   - Decision 17: name the three operators, and say that every method applies its filters first.
   - Decision 18: say that latest versus previous takes sums only and gives current, previous, change and percentage for each measure. Add the three refusals of point 3.
   - Label these additions "Decided by the lead: On 30 December 2026". The other decisions stay as they are. I read the final text before I approve.

Tell me here when all six are pushed, with the commit.
