Jira: one new delivery Story, F-14, and a dated review note on two existing Stories, ASKTD-84 and ASKTD-85, with the lead's decisions of 16, 26 and 30 December from the reviews of pull request 41. Nothing else.

Authorisation: as the lead, I authorise only these changes. First, creating F-14 with the same issue type as the delivery Stories, under the Epic of its Plan (P05, the Epic that holds ASKTD-84), with its marker, labels and priority, and no sprint, assignee or estimate. Second, one link of the type "Relates" between F-14 and ASKTD-84. Third, appending the review note below at the end of the description of ASKTD-84 and of ASKTD-85. Do not change the summary, status, sprint, story points, assignee, labels, priority, other links or existing description text of any issue. Record this in your ledger with the date. Use the importer and the existing Jira connection with all their safeguards; never display a token, the Jira address or a full URL. Do not open, print or search any environment file (a file whose name starts with .env) in any folder, and do not list or print environment variables.

Source: the part of this file between BEGIN SOURCE and END SOURCE. Save it in your folder as a source file and record its hash in the ledger. It is plain ASCII without marks of format. Render F-14 as F-13 was rendered: the title line as the summary; the marker as the first line; the list under the marker as a bulleted list; each section label at the start of a paragraph (Not now, User story, Use case, What to deliver, Done when, Not in scope, Depends on, Review findings, Copilot prompt, Terms) in bold; numbered lines as a numbered list and lines that begin with a hyphen as a bulleted list; the text after Copilot prompt in a preformatted block; Later = Low. Render each review note as those of 12, 14 and 16 Dec 2026: appended after the existing text, "Review note" in bold, and the label at the start of each bullet in bold.

Before any write
- This prompt belongs to the chat that created F-13 and appended the review notes of 12, 14 and 16 Dec 2026 with the importer. If this chat has no such importer and ledger, build nothing, write nothing and tell me.
- Search for the marker asktd-delivery:F-14 and for the title of F-14. If an issue has either of them, create nothing and tell me.
- Check that each of the two Stories still carries its marker (S2-03 on ASKTD-84, S2-04 on ASKTD-85) and has no review note of 30 Dec 2026 yet. If one has, write nothing to it and tell me.

Steps
1. Prepare everything and save a rendered preview of the three texts in your folder. On screen, in at most 12 lines: F-14 with title, Epic, priority, labels and link; for each review note its key, its first line and the number of its bullets. Write nothing to Jira before my "go".
2. After my "go": create F-14 first and read it back. Then write its Jira key in brackets after F-14 in the note on ASKTD-84. Check each issue again right before you write to it, append the two notes, and create the link last. Read every changed issue back, and confirm that the old description text is unchanged. If a step fails, search for the marker of F-14 before you create anything again.
3. Rerun the four saved planning filters and give their counts before and after.

Report in at most 8 lines: F-14 with its key, the link, the notes appended, the filter counts, and anything refused with its error category.

BEGIN SOURCE

F-14 - Average in the comparison of the latest snapshot with the previous one (after the January demo)

asktd-delivery:F-14

- Sprint candidate: after the January demo; Priority: Later; Track: Platform
- Owner: to be named by the lead
- Plan: P05 - Validated answers through both execution routes
- Related planning Stories: METHOD-01 (Qualify one additional analytical method when the pilot needs it)
- Labels: asktd-delivery, asktd-later-candidate
- Team rules: see S1-10 (ASKTD-79)

Not now. On 30 Dec 2026 the lead decided that sums are enough for the January demo in this comparison, and that the average comes in a Story of its own.

User story. As a Deposits business user, I want to compare an average of the latest snapshot with the average of the snapshot before it, so that I see whether, for example, the average balance of an account went up or down.

Use case. A user asks how the average balance of an account changed since the last snapshot. The method latest versus previous snapshot of S2-03 (ASKTD-84) takes sums only, and a plan with an average is refused on save. The answer cannot be read from the sums either, because the number of accounts differs between the two snapshots.

What to deliver.
1. The method latest versus previous snapshot takes the average beside the sum, in the same generic builder: no new method, no new function and no branch for one Recipe.
2. What the average means, written into record 0015. For each of the two snapshots on its own: the filters of the plan come first, then the rows are reduced to the grain of the plan as for a sum, then the average is taken over the rows that have a value. A row without a value is left out and does not count as zero. Each snapshot counts the accounts that it holds itself, also those that the other one does not hold.
3. For each average the same four results as for a sum: current, previous, change and percentage. An average over no value is NULL, never zero, and so are its change and percentage. For a previous average of zero the rule is that of the sum.
4. Sums and averages side by side in one plan.
5. The average of a whole-number field keeps its decimals.

Done when.
- A plan with one sum and one average is saved, and its statement passes the unchanged SQL policy through the guarded boundary and returns the four results of each.
- An opt-in test on the real SQL Server of the development sandbox runs that plan on the demo data, which it only reads, and compares the four results of the sum and of the average with a reference SQL that a person wrote by hand, with the precision of the pilot test of S2-03.
- Suite tests on the statement that the builder writes, as the suite runs no SQL, fail when the average is taken without the reduction to the grain, when a missing value is turned into zero, and when a whole-number field is averaged without a conversion to a decimal type.
- The pilot test of S2-03 still passes.
- A plan with an aggregation other than sum and average is still refused on save with a clear message.
- The lead has read the new text of record 0015.

Not in scope. A count, a distinct count, a minimum or a maximum in this comparison; an average over several past snapshots; a comparison for each value of a field, such as each channel; a change to the other six methods.

Depends on. The merge of pull request 41 of S2-03 (ASKTD-84).

Review findings. P84-20, the re-check of pull request 41 on 30 Dec 2026.

Copilot prompt. The method latest versus previous snapshot of the generic builder takes sums only and refuses another aggregation on save. Add the average. First read record 0015, the save check of a plan and the way the builder reduces rows to the grain for a sum, and show me the statement that you plan for one sum and one average. Wait for my approval before you edit. For each of the two snapshots on its own: apply the filters, reduce the rows to the grain as for a sum, then take the average over the rows that have a value; a row without a value is left out, an account that the other snapshot does not hold still counts, and a whole-number field keeps its decimals. Return current, previous, change and percentage for each average. An average over no value is NULL, never zero, and so are its change and percentage; for a previous average of zero use the rule of the sum. Add no new method and no branch for one Recipe, and do not change the SQL policy. Keep every other aggregation refused on save. Write tests on the statement, as the suite runs no SQL: they fail when the average is taken without the reduction to the grain, when a missing value is turned into zero, when a whole-number field is averaged without a conversion to a decimal type, and when a plan with another aggregation is saved. Add an opt-in test against the SQL Server of the development sandbox that only reads the demo data and compares the four results of one sum and one average with a reference SQL that I give you, with the precision of the existing pilot test; do not write that reference yourself. Write the meaning of the average into record 0015. Do not use SQLite.

Terms.
- Snapshot: the state of the accounts on one date.
- Grain: what one row stands for, here one account on one snapshot date.
- Plan-based Recipe: a Recipe whose calculation is stored as data and turned into SQL by one shared builder.
- Generic builder: the shared code that turns a plan-based Recipe into SQL.
- Guarded boundary: the one place that runs the statement of a plan, after the SQL policy and the access check.
- Pilot test: the test that compares a plan with the existing Recipe source_balance_mom_change.

REVIEW NOTE FOR ASKTD-84 (S2-03)

Review note (30 Dec 2026). From the reviews of pull request 41: the lead's decisions of 16, 26 and 30 December that define the plan of a Recipe or change the scope of this Story, and one point of the review of 30 December (Grouping), written here before the approval of that pull request. Where a line below differs from the text above, the line below counts.
- The shape. The method of a plan names the shape and accepts only the seven shapes of this Story. Another value is refused on save. Decision of 16 December.
- The filters. Each allowed filter of a plan names its field, its operator, the parameter that feeds it and whether it is required. All seven methods apply the filters of the plan before they calculate. The operators are equal, from and to. Decisions of 16 and 30 December.
- Latest versus previous snapshot. It returns current, previous, change and percentage for every measure of the plan. It takes sums only, and a plan with another aggregation is refused on save. The average comes with F-14, after the January demo. Decisions of 16 and 30 December.
- Grouping. Latest versus previous snapshot and the trend take no field to group by in this Story, and a plan that names one is refused on save. The period of the trend is not meant. From the review of pull request 41 on 30 December.
- Top-N. It returns every measure of the plan. The plan names the measure that ranks, the allowed values of N and the default; the code holds no default and no maximum. Decision of 16 December.
- A share whose total is zero. That row has no value (NULL), and the other rows keep theirs. Decision of 16 December.
- The known answer. The test against the pilot Recipe compares current, previous and change after rounding to four digits after the point, and the percentage exactly. The statement gets no rounding for this. Once the test is switched on, it fails and does not skip when something that it needs is missing. Decision of 26 December.
- The demo Recipes. The last Done when is answered for three demo questions only: this builder carries the three that the review note of 30 Dec 2026 on S2-04 (ASKTD-85) names, under the condition given there. The route of the others is still open. Decision of 26 December.
Ref: P84-10 to P84-14, P84-18 to P84-20, P84-24, P84-25.

REVIEW NOTE FOR ASKTD-85 (S2-04)

Review note (30 Dec 2026). The lead's decision of 26 December on the route of the demo Recipes. Where the line below differs from the text above, the line below counts.
- The route. Three questions on new accounts for each opening channel (the total opening deposit, the average opening deposit and the average balance) are written as plan-based Recipes on the generic builder of S2-03 (ASKTD-84), and the way by which the Chat runs a plan is built as well. If the Chat does not answer them by 15 January 2027, these three are written the existing way for the demo, one SQL function for each Recipe. For these three questions this takes the place of the rule and the date of 18 December in item 2 and under "If blocked". The route of the other use cases is still open. Decision of 26 December.

END SOURCE
