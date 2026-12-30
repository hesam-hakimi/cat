Thank you, this is close. I checked fc62750 on 30 December. The suite passes on a merge with main. The pilot test passed on the SQL Server of the development sandbox and left no row behind. Points 2, 4 and 5 of my last comment are done. Two points are left.

1. Equal on a field with a date and a time. This point is new.
   - Today equal finds only the rows of midnight (plan_sql_builder.py:505). A row with a later time on that day is left out, and nobody sees it. The opening date and the snapshot date are both datetime2 in the database.
   - Equal with a day takes the whole day: from its start to before the start of the next day, as from and to do together. On a field that holds only a date it stays as it is.
   - Test it with the plan of the demo, in the test of the saved breakdown (test_plan_sql_builder.py:349): the sum of the opening deposit, the average of the opening deposit and the average balance, for each opening channel, with from and to on the opening date and equal on the snapshot date. Both dates have the type datetime2 in this test, as in the database. I removed the support for that type (plan_sql_builder.py:39), and all 82 builder tests still passed. This test has to fail then, and also when equal finds only midnight.
   - Say in decision 17 of record 0015 that equal takes the whole day on such a field. The label of 30 December stays.

2. Two result columns of the same name. A trend is still saved when a measure has the name that the period column has in the result (recipe_contracts.py:250). Refuse it on save, with a test. The same holds for every other name that the builder adds to a result by itself, such as those of current, previous, change, percentage and share: where a plan with such a double name is still saved, refuse it too, with a test. Decision 18 already says this, so its text stays.

Your open point, a filter field without a data type: it is enough that it is refused when the SQL is built. In the Registry of the sandbox every field of the three Deposits datasets has a data type.

Tell me here when both are pushed, with the commit.
