Jira: a dated review note on two existing Stories, ASKTD-82 and ASKTD-86, with the lead's decisions of 28 and 29 December from the review of pull request 40. Nothing else.

Authorisation: as the lead, I authorise only this change: appending the review note below at the end of the description of each of the two Stories. Do not change the summary, status, sprint, story points, assignee, labels, priority, links or existing description text of any issue, and create no issue. Record this in your ledger with the date. Use the importer and the existing Jira connection with all their safeguards; never display a token, the Jira address or a full URL. Do not open, print or search any environment file (a file whose name starts with .env) in any folder, and do not list or print environment variables.

Source: the part of this file between BEGIN SOURCE and END SOURCE. Save it in your folder as a source file and record its hash in the ledger. It is plain ASCII without marks of format. Render each note as the review notes of 12, 14 and 16 Dec 2026: appended after the existing text, "Review note" in bold, each line that begins with a hyphen as a bulleted list, and the label at the start of each bullet in bold.

Before any write
- This prompt belongs to the chat that appended the review notes of 12, 14 and 16 Dec 2026 with the importer. If this chat has no such importer and ledger, build nothing, write nothing and tell me.
- Check that each Story still carries its marker (S2-01 on ASKTD-82, S2-05 on ASKTD-86) and has no review note of 29 Dec 2026 yet. If one has, write nothing to it and tell me.

Steps
1. Prepare everything and save a rendered preview of the two notes in your folder. On screen, in at most 8 lines: for each Story its key, the first line of its note, the number of bullets, and which review notes its description holds now. Write nothing to Jira before my "go".
2. After my "go": check each issue again right before you write to it, append the two notes, read both issues back, and confirm that the old description text is unchanged.
3. Rerun the four saved planning filters and give their counts before and after.

Report in at most 8 lines: the notes appended, the filter counts, and anything refused with its error category.

BEGIN SOURCE

REVIEW NOTE FOR ASKTD-82 (S2-01)

Review note (29 Dec 2026). From the lead's review of pull request 40: the decisions that change the scope of this Story, written here before the approval of that pull request. Where a line below differs from the text above, the line below counts.
- A change through the API. It publishes a new Registry version at once, without the review and publication steps of the authoring workflow. The right of the relationship author covers the write, the publication and the confirmation. Pull request 40 brings records 0014 and 0016 in line, and this closes the open point on who may confirm. Decision of 28 December.
- The three existing relationships. They do not go into the Registry. They belong to the old model and not to the three tables of the Deposits data product, and they stay in the old code until the old Recipes are retired. This takes the place of the second half of item 5 and of the fourth Done when. Decision of 29 December.
- The two Deposits relationships. Both join on the account key together with the snapshot date, as the data contract of S1-01 (ASKTD-70) says. They are proposed until the lead approves pull request 48; that approval confirms both. Decisions of 18 and 23 December.
- The data check. In the development sandbox no key of the two joins matches together with the snapshot date, so the check answers "cannot tell" there. For the third Done when, that answer is enough in pull request 40. The check on the DAC copy stays an open point of the data contract (S1-01, ASKTD-70). Decision of 28 December.
- The readers. No old reader of relationships changes here. The Chat takes its joins from the Registry with S2-05 (ASKTD-86). Decision of 28 December.
- A relationship that is missing from a later sheet or save. It stays in the Registry until somebody deactivates it. This settles the point on retiring of the review note of 12 Dec 2026. Decision of 28 December.
Ref: P82-21, P82-22, P82-24, P82-27, P82-32.

REVIEW NOTE FOR ASKTD-86 (S2-05)

Review note (29 Dec 2026). From the lead's review of pull request 40 (S2-01, ASKTD-82). One addition to this Story:
- The join guidance of the Chat. Today the Chat takes its joins from three static sources, also when the Registry settings are on: the search index that is built from an Excel sheet, the metadata document with its short summary, and the text of the prompts. With this Story it takes them from the published Registry, and only from a relationship that is published and confirmed (record 0016). The three relationships of the old model are not in the Registry, so after the switch the Chat no longer uses them. The fixed SQL of the old Recipes is not part of this. Decisions of 28 and 29 December.
Ref: P82-24.

END SOURCE
