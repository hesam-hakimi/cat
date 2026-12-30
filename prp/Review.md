Not ready yet. I reviewed 8fa6b0a. The catalogue compares full table names, your three tests are there, and no test fails on a merge with main. Still to do are the six items below. Each change of code needs a test that fails without it.

1. The Chat. A grant on a table in one schema also opens a table with the same name in another schema or another database, because SqlPolicy compares only the end of the name. Main does this too, but the Story says that no access is granted because two names look alike. Compare database, schema and table there. Both lanes of the Chat and the Recipes go through SqlPolicy. In my trial this changed one file, and no built-in question with fixed SQL and no Recipe changed its result. The rules:
   - No database in a grant or in the SQL means the database of the connection that runs the SQL. Take it from the configuration of that connection. If none is set, names without a database match each other, and a name with a database is refused.
   - A table in the SQL without a schema is refused, and the message says that the schema is missing. The login decides which schema the server takes, so dbo would be a guess. Only the name of a CTE that is in scope at that place needs no schema.
   - A grant without a schema opens nothing. A name with a server in front is refused.
   - The built-in questions list their tables in the code without a schema. That list is no grant and no SQL. Where the check reads it, take each name as dbo, so that these questions keep answering.
   - The metadata filter for the model gives no access and can stay as it is.
   - In my trial one test failed, because it expects the old behaviour. Change it. Tests with SQL that has no schema may fail too; add the schema there.

2. The 18 built-in questions without fixed SQL. The model writes their SQL. Run them once in the development sandbox with item 1 in place and all Registry settings off, as a user who has the grants on their tables. Post how many are refused because the schema is missing. They have to keep answering: if one is refused for that, make the prompt to the model clearer and run them again. Do not loosen the check.

3. Stored grants that stop with item 1: without a schema, with a server in front, or with another database. Count them in the development sandbox, read only, and post the numbers here, also if they are zero, without names. Do not change them yourself. If there are any, they have to be corrected before the merge, and I decide how.

4. One bad dataset must not close the catalogue. On your branch one dataset without a binding, or two with the same table, gives 503 for the whole catalogue, and history, Metric, Recipe and workflow can end in an error 500. Refuse only the datasets concerned; for a shared table that is both. Do it where the application decides what a caller may see, not in the validation of a stored version, so that the version stays readable. The caller gets the same answer as for a dataset that does not exist, as on main. The clear message goes into the log, with the record and the reason. Change your tests that expect the 503.

5. The dataset name. The legacy adapter in registry_contract.py still makes the object identifier from the dataset name. Take that out. An identifier without a schema counts as a missing binding, as in item 4. This refuses the four older datasets in data/intent_registry.json in the catalogue, and that is fine: a user with the full grant does not see them there today either. With all Registry settings off, the Chat must still find them as today; show that with a test.

6. The check in the development sandbox: a user with the grant sees the three Deposits datasets, a user without it does not.
   - First look, read only, for a group that has all three grants; it may have more. Your counts of 5, 2, 1, 1 and 0 do not show one. If there is none, tell me here and do not write a grant yourself.
   - Let your real test look for these three datasets instead of counting to three: the user with the grant sees all of them, the user without it none of them.
   - Your branch alone refuses a Registry version in the form that pull request 40 writes, and the sandbox holds one. So pull request 40 is merged first. After that, merge main into your branch, run the test, open the catalogue as each of the two users, and post the results with the commit. Then this pull request can be merged.

Write into the description that I made the SQL check of the Chat part of this Story on 29 December 2026, and that it also holds with all Registry settings off. The version change in the deployment file may stay.

Start with items 1 to 5 now; they do not wait for pull request 40. The first two points of item 6 can also be done now. Tell me here when they are done, with the commit and the results.
