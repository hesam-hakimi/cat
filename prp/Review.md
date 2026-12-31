Jira: one new delivery Story, F-15, for the joins that leave ASKTD-84, and a dated review note on ASKTD-84. This takes the place of the note of 31 December that you prepared before and that waits for my go. Nothing else.

Authorisation: as the lead, I authorise only these changes. First, creating F-15 with the same issue type as the delivery Stories, under the Epic of its Plan (P05, the Epic that holds ASKTD-84), with its marker, labels and priority, and no sprint, assignee or estimate. Second, two links of the type "Relates" from F-15, one to ASKTD-84 and one to ASKTD-82. Third, appending the review note below at the end of the description of ASKTD-84. Do not change the summary, status, sprint, story points, assignee, labels, priority, other links or existing description text of any issue; ASKTD-84 stays Done. Record this in your ledger with the date. Use the importer and the existing Jira connection with all their safeguards; never display a token, the Jira address or a full URL. Do not open, print or search any environment file (a file whose name starts with .env) in any folder, and do not list or print environment variables.

Source: the part of this file between BEGIN SOURCE and END SOURCE. Save it in your folder as a source file and record its hash in the ledger. It is plain ASCII without marks of format. Render F-15 as F-14 was rendered: the title line as the summary; the marker as the first line; the list under the marker as a bulleted list; each section label at the start of a paragraph (Where it comes from, User story, Use case, What to deliver, Done when, Not in scope, Depends on, Review findings, Copilot prompt, Terms) in bold; numbered lines as a numbered list and lines that begin with a hyphen as a bulleted list; the text after Copilot prompt in a preformatted block; Should = Medium. Render the review note as those of 30 Dec 2026.

Before any write
- This prompt belongs to the chat that created F-14 and holds the prepared note of 31 Dec 2026 for ASKTD-84. If this chat has no such importer and ledger, build nothing, write nothing and tell me.
- That prepared note is not written any more. Mark it in the ledger as replaced. My "go" below counts only for the texts of this file.
- Search for the marker asktd-delivery:F-15 and for the title of F-15. If an issue has either of them, write nothing and tell me.
- Check that ASKTD-84 still carries its marker (S2-03) and has no review note of 31 Dec 2026 yet, and that ASKTD-82 carries S2-01. If not, write nothing and tell me.

Steps
1. Prepare everything and save a rendered preview of both texts in your folder. On screen, in at most 10 lines: F-15 with title, Epic, priority, labels and links; for the review note its key, the status of the issue now, its first line and the number of its bullets; and what you changed in the importer, if anything. Write nothing to Jira before my "go".
2. After my "go": search for the marker of F-15 once more; if no issue has it, create F-15 first, one issue and no more, and read it back. Then write its Jira key in brackets after each F-15 in the note on ASKTD-84. Check ASKTD-84 again right before you write to it, append the note, and create the two links last. Read every changed issue back, and confirm that the old description text is unchanged. If the create fails or gives an unclear answer, do not repeat it and write nothing else: search for the marker of F-15 and tell me. If a later step fails, stop and tell me what is written and what is missing.
3. Rerun the four saved planning filters and give their counts before and after.

Report in at most 8 lines: F-15 with its key, the links, the note appended, the filter counts, and anything refused with its error category.

BEGIN SOURCE

F-15 - Joins in plan-based Recipes through the confirmed relationships of the Registry

asktd-delivery:F-15

- Sprint candidate: not placed, after S2-01 (ASKTD-82); Priority: Should; Track: Platform
- Owner: to be named by the lead
- Plan: P05 - Validated answers through both execution routes
- Related planning Stories: REL-01 (Qualify only the relationship needed by the selected analysis)
- Labels: asktd-delivery, asktd-unscheduled
- Team rules: see S1-10 (ASKTD-79)

Where it comes from. The joins were item 3 of S2-03 (ASKTD-84). On 16 Dec 2026 the lead moved them to a second pull request, after S2-01 (ASKTD-82). On 31 Dec 2026, with S2-03 done on one dataset, the lead gave them this Story. The three demo questions that the review note of 30 Dec 2026 on S2-04 (ASKTD-85) names need no join.

User story. As a Deposits business user, I want one Recipe to use two tables of the data product, so that I can see, for example, the transactions of the accounts by the channel that opened them.

Use case. A user asks for the total transaction amount for each opening channel. The amount is in the transactions, the channel is in the accounts. Today a plan that needs both is refused with a clear message, so no plan-based Recipe can answer it.

What to deliver.
1. The plan. A plan has one base dataset, and it names the relationship for each field that it takes from another dataset. The save check knows such fields. Today a stored plan can use the fields of its base dataset only.
2. The join. The builder writes it from the relationship as the published Registry holds it: every key pair and the join type. Both Deposits relationships join on the account key together with the snapshot date. Nothing of a join stands in the code or in the plan, except the id of the relationship.
3. The state. Each time the SQL is built, a relationship counts only if it is published, active and confirmed, and the rules of items 4 to 9 are checked again, because a relationship can change after the plan was saved. The adapter reads the state from the status that S2-01 stores; today it does not (plan_builder.py:135).
4. The direction. The cardinality and the join type are read from the side of the base dataset: one-to-many from accounts to transactions is many-to-one from transactions to accounts. With a left join every row of the base dataset stays, from whichever side the relationship is written, and a field without a match is empty (NULL). With an inner join a row of the base dataset without a match is left out. Another join type is refused.
5. Many-to-one from the base dataset: a direct join. The other dataset gives fields to group by and filters, but no measure, because the balance of an account would count once for each of its transactions. A plan with such a measure is refused on save. One-to-one: a direct join that gives fields, filters and measures.
6. One-to-many from the base dataset: the other dataset is first aggregated to the key pairs of the relationship and then joined, so that no row of the base dataset counts twice. Its filters work before this aggregation, so with a left join they limit its own measures and not the rows of the base dataset; a plan that takes only a filter from such a dataset is refused on save. Such a dataset gives measures and filters, but no field to group by. A count is the sum of the counts. An average is the sum divided by the number of values, with its decimals, and never an average of averages. An aggregation that cannot be put together from the aggregated rows, such as a distinct count, is refused on save.
7. Many-to-many: refused with a clear message, as today.
8. A plan may use more than one relationship, if each of them joins the base dataset itself to another dataset.
9. The rules of S2-03 for filters, grain, result names and the seven methods stay. A method that cannot take a join refuses it on save with a clear message; the lead agrees to this before it is built, and record 0015 names the method.
10. Two small points from the review of pull request 41. The test of the saved breakdown (test_plan_sql_builder.py:349) also checks the grouping by opening channel; today it still passes without it. Latest versus previous snapshot refuses only a name that really appears twice in the result; today it also counts the plain names of the measures, which are not columns of this result.

Done when.
- Suite tests on the statement that the builder writes, as the suite runs no SQL, fail when a key pair is left out of the join, when a left join drops rows of the base dataset, when the other dataset is not aggregated first in a one-to-many join, and when an average is built from averages. Other tests fail when a relationship that is not published, not active, not confirmed or many-to-many is accepted, when a measure is taken from the other dataset of a many-to-one join, and when only a filter is taken from the other dataset of a one-to-many join. Each refusal names the relationship and the reason.
- An opt-in test on the real SQL Server of the development sandbox runs one plan in each direction and compares its result with figures that a person worked out by hand. The plan from the accounts takes the sum of a balance and the average of the transaction amounts. In the sandbox no key of the two Deposits joins matches together with the snapshot date, so the test brings a few made-up rows of its own: two accounts with a different number of transactions, an account without any, and a transaction without an account. It leaves nothing behind. Until now such tests only read the demo data, so the author shows the lead where these rows stand and how they are removed before building the test.
- A user who may not read one of the datasets gets no result: the statement is stopped before it runs.
- A new plan with a join needs no new function and no new branch in the Orchestrator.
- Every statement passes the unchanged SQL policy, and the pilot test of S2-03 still passes.
- The lead has read the new text of record 0015; its decision 16 on joins names this Story and says what the code does.

Not in scope. A chain of joins, where a third dataset hangs on the second; a join across sources or providers; Databricks SQL; the joins of the Chat, which come with S2-05 (ASKTD-86); the way by which the Chat runs a plan; the three relationships of the old model; a change to the SQL policy or to an existing Recipe.

Depends on. The merge of pull request 40 of S2-01 (ASKTD-82). Before a plan can use the two Deposits relationships: the approval of pull request 48 of S1-01 (ASKTD-70), and then the run of the relationship sheet that stores both as confirmed in the Registry.

Review findings. P84-06, P84-26, P84-36, P84-37, P83-05.

Copilot prompt. Let a plan-based Recipe use fields of a second dataset through a relationship of the Registry. First read record 0015, record 0016, the save check of a plan, the adapter from the stored plan to the runtime plan, and the generic builder, and show me: how a plan names a relationship and a field of another dataset, which methods take no join and why, the statement for one plan in each direction, and how the test on the real SQL Server gets its rows and removes them. Wait for my approval before you edit. Take the key pairs, the join type, the cardinality and the state only from the published Registry. Accept a relationship only if it is published, active and confirmed, each time the SQL is built. Read the cardinality and the join type from the side of the base dataset: with a left join keep every row of the base dataset, from whichever side the relationship is written; with an inner join leave out its rows without a match; refuse another join type. Many-to-one: join directly; take fields to group by and filters from the other dataset, and refuse a measure, because it would count once for each row of the base dataset. One-to-one: join directly; fields, filters and measures are allowed. One-to-many: filter and aggregate the other dataset to the key pairs of the relationship first, then join; take only measures and filters from it, and refuse a plan that takes only a filter. Build a count as the sum of the counts and an average as the sum divided by the number of values, with its decimals, never as an average of averages; refuse an aggregation that cannot be put together from the aggregated rows, such as a distinct count. Many-to-many: refuse. Check these rules on save and again each time the SQL is built. Check the access of the user to every dataset of the plan before the statement runs. Allow more than one relationship only if each joins the base dataset itself to another dataset. Name the relationship and the reason in each refusal. Keep the rules for filters, grain and result names, add no function and no branch for one Recipe, and do not change the SQL policy or an existing Recipe. Write tests on the statement, as the suite runs no SQL, and one opt-in test on the SQL Server of the development sandbox with a few made-up rows, whose expected figures I give you; do not work them out yourself. Bring record 0015 in line. Do not use SQLite.

Terms.
- Base dataset: the dataset from which a plan starts; none of its rows counts more than once.
- Relationship: a record of the Registry that says how two datasets are joined: key pairs, join type, cardinality and state.
- Cardinality: how many rows of one dataset can match one row of the other.
- Confirmed: a person has checked the relationship, with the evidence and the name in the record.
- Plan-based Recipe: a Recipe whose calculation is stored as data and turned into SQL by one shared builder.
- Generic builder: the shared code that turns a plan-based Recipe into SQL.
- Adapter: the code that turns the stored plan into the input of the generic builder.

REVIEW NOTE FOR ASKTD-84 (S2-03)

Review note (31 Dec 2026). Pull request 41 was merged on 31 December, and with it this Story is done: the seven shapes on one dataset. The joins of item 3 leave this Story and come with F-15. This takes the place of the sentence of 16 December that this Story stays open. Where a line below differs from the text above, the line below counts.
- The joins. Item 3 and the check of the state at the join (review note of 12 December) come with F-15. Decision of 31 December. Until then a plan that needs a join is refused with a clear message, as decided on 16 December. The two small points that were left from pull request 41 move there too.
- The known answer. The opt-in test against the pilot Recipe passed on the SQL Server of the development sandbox on 31 December, at commit 71cbbc0, the last one of pull request 41, and left no row behind.
- Equal on a date with a time. On a field that holds a date and a time, equal takes the whole day, from its start to before the start of the next day, as from and to do together. Record 0015, decision 17. Decision of 30 December.
- A field without a data type. A filter on such a field is refused when the SQL is built, not on save. Decision of 30 December.
Ref: P84-06, P84-26, P84-29, P84-36, P84-37.

END SOURCE
