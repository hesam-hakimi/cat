Jira: one new delivery Story, F-13, and a dated review note on six existing Stories: ASKTD-73, ASKTD-82, ASKTD-83, ASKTD-84, ASKTD-93 and ASKTD-103. All of it comes from the reviews of pull requests 34 to 37. Nothing else.

Authorisation: as the lead, I authorise only these changes. First, creating F-13 with the same issue type as the delivery Stories, placed as F-05 (ASKTD-101) was placed because it has no Plan, with its marker, labels and priority, and no sprint, assignee, estimate or link. Second, appending the review note below at the end of the description of each of the six Stories. Do not change the summary, status, sprint, story points, assignee, labels, priority, links or existing description text of any issue. Record this in your ledger with the date. Use the importer and the existing Jira connection with all their safeguards; never display a token, the Jira address or a full URL. Do not open, print or search any environment file (a file whose name starts with .env) in any folder, and do not list or print environment variables.

Source: the part of this file between BEGIN SOURCE and END SOURCE. Save it in your folder as a source file, after the one replacement below, and record its hash in the ledger. It is plain ASCII without marks of format. Render F-13 as F-01 to F-12 were rendered: the title line as the summary; the marker as the first line; the list under the marker as a bulleted list; each section label at the start of a paragraph (User story, Use case, What to deliver, Done when, Not in scope, Depends on, Review findings, Copilot prompt, Terms) in bold; numbered lines as a numbered list and lines that begin with a hyphen as a bulleted list; the text after Copilot prompt in a preformatted block; Should = Medium. Render each review note as those of 1 Dec 2026: appended after the existing text, "Review note" in bold, and the label at the start of each bullet in bold.

The replacement: in F-13, SECOND_TEST_FILE stands for the second test file, the one with a test whose time limit depends on the load of the machine, which failed in the first run of the re-check of pull request 35 on 8 December. Find its name in asktd-reviews/asktd73-review.md and put it in place of SECOND_TEST_FILE. If you cannot find it, put "a second test file with a time limit" and tell me.

Before any write
- Search for the marker asktd-delivery:F-13 and for the title of F-13. Where an issue exists already, create nothing and tell me.
- Check that each of the six Stories still carries its marker (S1-04, S2-01, S2-02, S2-03, S2-10, F-07) and has no review note of 12 Dec 2026 yet.

Steps
1. Prepare everything and save a rendered preview of the seven texts in your folder. On screen, in at most 12 lines: F-13 with title, placement, priority and labels; the file name that replaced SECOND_TEST_FILE; the first line of each review note. Write nothing to Jira before my "go".
2. After my "go": check each issue again right before you write to it. Create F-13, then append the six notes. Read every changed issue back and confirm that the old description text is unchanged.
3. Rerun the four saved planning filters and give their counts before and after.

Report in at most 8 lines: F-13 with its key, the notes appended, the filter counts, and anything refused with its error category.

BEGIN SOURCE

F-13 - Two tests that fail now and then under load

asktd-delivery:F-13

- Sprint candidate: not placed; Priority: Should; Track: Platform
- Owner: to be named by the lead
- Plan: none (team enabler)
- Related planning Stories: none
- Labels: asktd-delivery, asktd-unscheduled
- Team rules: see S1-10 (ASKTD-79)

User story. As a reviewer, or an agent that runs the backend suite, I want the suite to pass or fail for a real reason, so that nobody runs it again by hand and a real failure is not taken for noise.

Use case. In the reviews of pull requests 34 (F-10, ASKTD-106) and 35 (S1-04, ASKTD-73), and in the pilot of the Story workflow on F-06 (ASKTD-102), a full run of the backend suite failed now and then in two test files that none of that work changed, and the same tests passed when run alone: test_viz_code_sandbox.py, and SECOND_TEST_FILE, which has a test with a time limit. Each time the run was repeated.

What to deliver.
1. The cause of each failure, found and written down in the pull request.
2. Each test passes in a full run under the usual load. No test is skipped, marked as expected to fail or loosened to get there; a time limit is raised only with a reason in the commit.
3. If the known-failures list of the Story workflow names these tests, those entries removed.

Done when.
- Three full runs of the backend suite on main in a row pass both files.
- No test was skipped or loosened.

Not in scope. Other slow tests; the frontend tests.

Depends on. Nothing.

Review findings. P106-07, the re-check of pull request 34 on 8 Dec 2026; the re-check of pull request 35 on 8 Dec 2026.

Copilot prompt. Two backend test files fail now and then in a full run under load and pass when run alone: test_viz_code_sandbox.py and SECOND_TEST_FILE. Run the full suite several times and each file alone, find the cause of each failure, and write it down. Propose a fix to the test or to the code and wait for approval before editing. Do not skip a test, mark it as expected to fail or loosen what it checks; raise a time limit only with a reason. Then show three full runs in a row that pass both files, and remove their entries from the known-failures list of the Story workflow if it names them.

Terms.
- Under load: while the whole suite runs, so that the machine is busy.
- Known-failures list: the list of tests that the Story workflow expects to fail (S1-10, ASKTD-79).

REVIEW NOTE FOR ASKTD-73 (S1-04)

Review note (12 Dec 2026). From round 4 of the review of pull request 35. Left out of this Story by the lead's decision of 10 December:
- Roles of a caller who sees data but no question. The catalogue shows a caller the Roles as on main: a Role shows only when something that the caller can see refers to it. A change that showed every Role to such a caller left the pull request, because this Story does not ask for it and a caller must not learn of what the caller cannot see. If such a caller needs Roles, it comes later as a change of its own, with its own review.
Ref: P73-25.

REVIEW NOTE FOR ASKTD-82 (S2-01)

Review note (12 Dec 2026). From the reviews of pull requests 35 (S1-04, ASKTD-73) and 37 (S2-02, ASKTD-83). Three points for this Story:
- Retiring a relationship. When a later save of the Registry no longer holds a relationship, whether it is retired is settled in this Story. On 9 December the lead took the retiring of datasets and relationships out of S1-04: its save retires only fields and metadata columns.
- The state that the runtime reads. By record 0016 the runtime joins through a relationship only when it is published and confirmed, and the review note of 1 Dec 2026 asks for a state of confirmation. No such state exists yet, so the plan check of S2-02 reads only whether a relationship is active. This Story adds the state; S2-03 (ASKTD-84) checks it where the join is made.
- Merged datasets. By the lead's decision of 11 December on S1-04, its import merges the dataset records that imports made for one physical table, and never removes one that another record refers to: it stops with a clear message instead. A relationship of this Story is such a record, so an import can stop on it.
Ref: P73-22, P83-05, P73-27, P73-29.

REVIEW NOTE FOR ASKTD-83 (S2-02)

Review note (12 Dec 2026). From the reviews of pull requests 35 (S1-04, ASKTD-73) and 37. Two points for this Story:
- Which builders a new Recipe may use. S1-04 had changed the roster of Recipe builders and the choice for a new Recipe. On 9 December the lead took that out, because S1-04 changes no Metric or Recipe. Which builders are active, and which one a new Recipe may choose, is settled in this Story or in S2-03 (ASKTD-84).
- The plan check reads only whether a relationship is active. That stays so until S2-01 (ASKTD-82) gives a relationship its state of confirmation and S2-03 checks it at the join.
Ref: P73-20, P83-05.

REVIEW NOTE FOR ASKTD-84 (S2-03)

Review note (12 Dec 2026). From the reviews of pull requests 35 (S1-04, ASKTD-73) and 37 (S2-02, ASKTD-83). Two points for this Story:
- The state at the join. By record 0016 the runtime joins through a relationship only when it is published and confirmed. This Story makes the join, so it checks that state there; the state itself comes with S2-01 (ASKTD-82).
- Which builders a new Recipe may use. Settled here or in S2-02, as the review note of 12 Dec 2026 on S2-02 says.
Ref: P83-05, P73-20.

REVIEW NOTE FOR ASKTD-93 (S2-10)

Review note (12 Dec 2026). From the review of the Data Compass queries of ASKTD-96 (pull request 36). Five points left for this Story:
- The count check as a step. A step in the folder of the queries that anyone can repeat, which compares the row counts of the query output with those of the manual export, for each of the three tables.
- More than one value. Each classification value is picked with MAX, so where one column has two values, one of them is lost without a sign. Report it, or stop.
- Lines commented out. Remove them, or say in one line why each stays.
- The table filter. The filter on table names has underscores, which LIKE reads as any one character. Match the names exactly, or escape the underscores.
- Constant columns. Three output columns hold a constant. Take each from the data, or say why it is constant.
Ref: P96-02, P96-06, P96-09, P96-13.

REVIEW NOTE FOR ASKTD-103 (F-07)

Review note (12 Dec 2026). From the re-check of pull request 34 (F-10, ASKTD-106). One change to the checklist:
- The line on the Registry group, how it is checked. A user outside the group gets the whole switched-off answer, and the repository does no work for the request. Today a test shows this for the catalogue list and for the creation of a Metric and of a Recipe; for the History and Workflow routes and the other Metric and Recipe routes, the tests check only the status code. Before a stage is switched on, each of its routes gets the full test, and the line of that stage names it.
Ref: P106-03.

END SOURCE
