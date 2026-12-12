Jira: story points and one label with the recommended sprint, on the open issues of the table below that have no story points. Nothing else.

Authorisation: as the lead, I authorise only these changes, and only on an issue of the table that is not done and has no story points today. First, setting its story points to the value in the table. Second, giving it the sprint label of the table in place of the sprint label that it has. The sprint labels are asktd-unscheduled, asktd-sprint1-candidate, asktd-sprint2-candidate, asktd-sprint3-candidate, asktd-sprint4-candidate and asktd-later-candidate; afterwards the issue carries exactly one of them. Do not change existing story points, the sprint, status, assignee, priority, summary, description, links or any other label of any issue, and do not move an issue between sprints. Record this in your ledger with the date. Use the importer and the existing Jira connection with all their safeguards; never display a token, the Jira address or a full URL. Do not open, print or search any environment file (a file whose name starts with .env) in any folder, and do not list or print environment variables.

Before any write, by reading only
- Every issue of the project that is not done and has no story points: key, marker if its description starts with one, issue type, summary, status, sprint and sprint label. Mark each as in the table or not. An issue labelled asktd-known-limitation gets nothing.
- The issues of the table that already have story points or are done. They are skipped.
- The sprints of the board, with their state and dates.
- The number of issues that carry each sprint label, and the counts of the four saved planning filters.

Steps
1. Save the full lists and a preview of every planned change in your folder. On screen, in at most 40 lines: the sprints with their dates; each issue that will change, with its points and its sprint label before and after; each issue without story points that is not in the table, with its key, type, status and summary; the issues skipped, with the reason. Write nothing to Jira before my "go".
2. After my "go": check each issue again right before you write to it, write its change, and read it back.
3. Rerun the four saved planning filters and count the sprint labels again; give both before and after.

Report in at most 8 lines: the issues changed, the issues skipped and why, the counts before and after, and anything refused with its error category.

The table: key, story points, sprint label. One point is about one focused day of one person.
ASKTD-83 5 asktd-sprint2-candidate
ASKTD-90 2 asktd-sprint2-candidate
ASKTD-82 8 asktd-sprint3-candidate
ASKTD-85 8 asktd-sprint3-candidate
ASKTD-89 5 asktd-sprint3-candidate
ASKTD-97 3 asktd-sprint3-candidate
ASKTD-113 2 asktd-sprint3-candidate
ASKTD-84 8 asktd-sprint4-candidate
ASKTD-86 5 asktd-sprint4-candidate
ASKTD-102 5 asktd-sprint4-candidate
ASKTD-103 2 asktd-sprint4-candidate
ASKTD-87 5 asktd-later-candidate
ASKTD-88 5 asktd-later-candidate
ASKTD-91 5 asktd-later-candidate
ASKTD-92 5 asktd-later-candidate
ASKTD-93 5 asktd-later-candidate
ASKTD-98 8 asktd-later-candidate
ASKTD-100 3 asktd-later-candidate
ASKTD-105 3 asktd-later-candidate
ASKTD-111 5 asktd-later-candidate
ASKTD-112 8 asktd-later-candidate
