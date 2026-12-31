Jira: a dated review note on one existing Story, ASKTD-84, after the merge of pull request 41: two rules of 30 December and what is left for its second pull request. Nothing else.

Authorisation: as the lead, I authorise only this change: appending the review note below at the end of the description of ASKTD-84. Do not change the summary, status, sprint, story points, assignee, labels, priority, links or existing description text of any issue, and create no issue. Record this in your ledger with the date. Use the importer and the existing Jira connection with all their safeguards; never display a token, the Jira address or a full URL. Do not open, print or search any environment file (a file whose name starts with .env) in any folder, and do not list or print environment variables.

Source: the part of this file between BEGIN SOURCE and END SOURCE. Save it in your folder as a source file and record its hash in the ledger. It is plain ASCII without marks of format. Render the note as the review notes of 30 Dec 2026: appended after the existing text, "Review note" in bold, each line that begins with a hyphen as a bulleted list, and the label at the start of each bullet in bold.

Before any write
- This prompt belongs to the chat that appended the review notes of 30 Dec 2026 with the importer. If this chat has no such importer and ledger, build nothing, write nothing and tell me.
- Check that ASKTD-84 still carries its marker (S2-03) and has no review note of 31 Dec 2026 yet. If it has one, write nothing and tell me.

Steps
1. Prepare everything and save a rendered preview of the note in your folder. On screen, in at most 6 lines: the key and its status now, the first line of the note, the number of bullets, and which review notes the description holds now. Write nothing to Jira before my "go".
2. After my "go": check the issue again right before you write to it, append the note, read the issue back, and confirm that the old description text is unchanged.
3. Rerun the four saved planning filters and give their counts before and after.

Report in at most 8 lines: the note appended, the filter counts, and anything refused with its error category.

BEGIN SOURCE

REVIEW NOTE FOR ASKTD-84 (S2-03)

Review note (31 Dec 2026). Pull request 41 was merged on 31 December: the seven shapes on one dataset. This Story stays open for its second pull request, the joins, after S2-01 (ASKTD-82). Where a line below differs from the text above, the line below counts.
- The known answer. The opt-in test against the pilot Recipe passed on the SQL Server of the development sandbox on 31 December, at commit 71cbbc0, the last one of pull request 41, and left no row behind.
- Equal on a date with a time. On a field that holds a date and a time, equal takes the whole day, from its start to before the start of the next day, as from and to do together. Record 0015, decision 17. Decision of 30 December.
- A field without a data type. A filter on such a field is refused when the SQL is built, not on save. Decision of 30 December.
- For the second pull request, the confirmation of a relationship. The adapter reads whether a relationship is confirmed from the status that S2-01 (ASKTD-82) stores with it. Today it does not use that status (plan_builder.py:135).
- For the second pull request, the demo plan. The test of the saved breakdown (test_plan_sql_builder.py:349) also checks the grouping by opening channel. Today it still passes when the grouping is taken out.
- For the second pull request, the result names. Latest versus previous snapshot refuses some plans whose result names are all different, because the check also counts the plain names of the measures, and those are not columns of this result. It refuses only a name that really appears twice in the result.
Ref: P84-26, P84-29, P84-36, P84-37.

END SOURCE
