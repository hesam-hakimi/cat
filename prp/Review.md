Not ready yet. I checked d7efa57, also in the development sandbox. Both relationships are right, main is merged, all tests pass, and the three tests on the real SQL Server leave no row behind. The six items below are left; the first one is the main work. Each change of code needs a test that fails without it.

1. The sheet (new in this round). It cannot hold our joins: a row is one key pair (sheet_import.py:143), and two rows for the same two datasets become two relationships (sheet_import.py:173). It also does not know a relationship that exists, so the same sheet twice creates everything twice (repository.py:98). It has to work like this:
- Rows with the same two datasets form one relationship, one key pair for each row. If one is wrong, or if they differ in anything but the two fields, reject them all and name the rows.
- A relationship that exists is found by its two datasets, as in the migration command, also one that a failed run has saved. The rows change it; without a difference nothing changes and no version is published. If more than one active relationship fits, reject the rows.
- A confirmed relationship changes only if the rows name a confirmer, and a deactivated one stays as it is. Report both.
- The preview says for each relationship: new, changed, unchanged, left alone or rejected.
- After a failed publication, the sheet still comes in as one version, never one by one (publication_repair.py:31). A second run of the same sheet may do that; the repair command then leaves its rows alone and says so.
- The rules of the API hold here too, in the one shared function: no key pair twice, the length of the date rule, no confirmer without evidence.
- The command asks for a name and checks no right, as today. A maintainer runs it on the server.
Done when a sheet with our two joins, in four rows, creates both in one version where they are missing, changes nothing where they exist, and sets both to confirmed when the rows name a confirmer.

2. The migration command makes a deactivated relationship active again if its keys differ (deposits_migration.py:360). It should leave that relationship alone and report it.

3. Retired fields. The metadata import never retires a field, so both parts go, with their tests: the two checks for an active field (registry_contract.py:687) and the retirement guard that nothing calls (registry_contract.py:792). Main has neither. In the description, take the guard out of the summary and correct the answer to item 7.

4. The records. Decisions 10 and 11 are right, but older sentences still say the opposite. Change them to:
- Record 0016, line 75, last part: "a Relationship that is created, changed or deactivated through the API is published by the same request, without a separate review step."
- Record 0016, line 81: "The right of the relationship author and the current endpoint visibility are enforced separately."
- Record 0016, line 107: take out "or a later reviewed sheet row that names it". A sheet row cannot deactivate.
- Record 0016, line 139: "The API requires an authenticated, entitled actor. A maintainer runs the import on the server and gives their name."
- Record 0014, line 71: "The separate groups for authoring, approval and publication stay as they are; a Relationship has one right instead (record 0016, decision 10)."
- Record 0014, line 120: "A change through the API passes the review and publication steps of the authoring workflow, except a change of a Relationship (record 0016, decision 10)."

5. The description.
- Take the reset script out of the list. It is no safe no-op: it drops the Registry tables when they are empty.
- The order for a database as main leaves it: the migration of the confirmation fields, the schema script, the foreign keys, the grants. Only an older database first runs the other four migrations, in the order of your list.
- Take out "Needs a lead decision" and the line on the old readers under "Blocked tasks". Both are decided: the Chat takes its joins from the Registry with ASKTD-86, and the three old relationships stay out of it.
- The two relationships wait for my approval of pull request 48 and for no other verifier. After it, the sheet sets them to confirmed; the migration command cannot, as it skips a record that fits (deposits_migration.py:326).
- The tests have not run with the foreign keys in place. Say so; that run comes after the merge.
- Add how the sheet works now.

6. Two tests.
- The tests on the real SQL Server add their rows before the try block (test_real_sqlserver_relationship_authoring.py:126), so a failure there leaves rows behind. Move that inside.
- One test holds a real count of the Deposits data (test_deposits_relationship_migration.py:152). Use a made-up number.

Tell me here when all six are pushed, with the commit.
