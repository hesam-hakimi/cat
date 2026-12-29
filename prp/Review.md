Not ready yet. I ran my own review at cb22f08, also in the development sandbox. Done: the failed publication with its repair, the state in the catalogue, and all tests, your three on the real SQL Server among them. Still to do are the ten items below; they replace what is open from the last review. Each change of code needs a test that fails without it.

1. The two Deposits relationships. Both join on two key pairs, the account key and the snapshot date, as the data contract in pull request 48 says; today they have the account key alone. Their evidence names the contract, without its counts. My approval of pull request 48 confirms both; until then they stay proposed.

2. The data check. It says "agrees" when the keys are unique on each side, even if the two tables share no key. Let it say "cannot tell" when no key matches, and show each answer in a test with made-up rows. In the sandbox few account keys match, and none together with the snapshot date. So "cannot tell" is the right answer there, and it is enough for this pull request. The contract is not out of date; take that sentence out of the description.

3. The three existing relationships stay out of the Registry. They belong to the old model and not to the three Deposits tables. Take them out of the migration command, with their tests; done when its preview resolves the two Deposits relationships and names nothing else. The old list and the old readers stay as they are until the old Recipes go.

4. The migration command. A second run changes nothing, also after a relationship has been confirmed; today it ends in a conflict. It runs from the command line with the settings of the application; in the sandbox it stopped before it connected.

5. The sheet. One applied sheet publishes one new Registry version, with all its accepted rows or none. Today each row publishes its own version, and a failure in the middle leaves the earlier rows published.

6. One validation for the API and the sheet, as record 0016 says. Today each has its own copy of the rules.

7. Retired fields. The check for an active field can never fail, because a real field has no such state, and nothing calls the retirement guard. If the metadata import can retire a field, make both work, with a test on real records. If it cannot, take both out.

8. Records 0014 and 0016 ask for review and publication steps for a change through the API. Add my decisions of 28 December 2026, with the label of the others: for a relationship, the right of the relationship author covers the write, the publication and the confirmation; and a relationship that is missing from a later sheet stays until somebody deactivates it. I read the final text before I approve.

9. Merge main into the branch. In the description, list in order the scripts that a person runs on an existing database, with the separate one for the foreign keys.

10. Your tests on the real SQL Server. Two of the three save a relationship between datasets and fields that have no row in the Registry tables. They pass today because the sandbox has no foreign keys; with them they would fail. Let each of the two add its own dataset and field rows first, and at the end delete the relationship, then those rows, by their exact ids. Do not run the foreign key script for this; it runs after the merge.

Your other open points: the data contract needs no new profile for this pull request. The Chat takes its joins from the Registry later, with ASKTD-86.

Tell me here when all ten are pushed, with the commit.
