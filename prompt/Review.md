Pull request 27 (ASKTD-74, "Make Deposits visible to the application"): first review. Read-only.

Rules
- Do not change, commit or push anything in the application repository. Do not post to GitHub or Jira.
- Check out the head of pull request 27 in a new detached worktree outside the existing working copies. Do not switch the branch of an existing working copy.
- Do not open, print or search any environment file (.env or .env.*) in any folder. If a step needs a credential you do not have, skip it and say so.
- In everything you write, use roles (the author, the lead), not names. Write no host name, URL, e-mail address or token.
- Write the report to asktd-reviews/pr27-review.md and the comment draft to asktd-reviews/pr27-comment.md, in the same folder as the review of pull request 23.

What the Story asks (ASKTD-74)
Deliver:
1. A product group for Deposits, one entity for each of the three tables, and access for one test group, all created in the Access Management screens.
2. The Deposits tables and columns in the metadata retrieval that the fallback lane uses today, loaded through the existing metadata path, with the business definitions, joins and code meanings of ASKTD-70 as they are confirmed. It does not wait for the import of ASKTD-73.
3. docs/onboarding/data-product-checklist.md: every step taken, and every step that needed a code change (a gap), so that the steps can be repeated in SpruceX.
Done when:
- An authorised test user asks one Deposits question in Chat and gets an answer computed from the manual copy. The trace shows that metadata retrieval returned Deposits tables and that the SQL policy allowed the statement.
- The same question from a user without access is refused by the SQL policy, and the Audit Log shows the event.
- The checklist is merged and can be followed for the next data product.
The Story also says: no code change where possible; changes in the configuration of the development sandbox only; anything that needed a code change is recorded as a gap; leave METADATA_REGISTRY_STRICT_ENABLED and GOVERNED_FIELD_RECORDS_ENABLED as they are and note in the checklist what they would change.

Rules of the lead that apply
- SQL Server only: no SQLite added anywhere.
- The application and its tests create no table. A test on the real SQL Server uses dbo, runs inside a transaction that it rolls back or deletes only the rows it created, and never drops a table.
- Mock identity only in development.
- The schema used when SQL runs comes from the environment (the manual copy is in dbo in the development sandbox), never from the source schema recorded in the metadata.

Check
1. Scope. List the 19 changed files in three groups: generated or data files, documentation and tests, application code. Give the size without the generated files. For each application code change: what changed, why this Story needed it, and whether the checklist records it as a gap. Flag any change this Story did not need (for example new audit or authorization-log filters) and say where it belongs.
2. Access. Were the product group, the entities and the test-group access created in the Access Management screens, as the checklist says, or by a script that writes rows directly? If by a script: what it writes, whether it creates a table, and whether the checklist can be followed in SpruceX without it.
3. Metadata. Which files feed metadata retrieval, and what this pull request adds to each. Is the large metadata file reproducible from the committed spreadsheet with the committed build script? Run it in the review worktree, compare, then discard the result. What changed in every changed spreadsheet and in the intent registry, and why? What does "draft Registry records" mean here: which file holds them, and what reads them with the two governed settings off and on? Confirm that the defaults and packaged values of those two settings are unchanged.
4. Data types and keys. List the DATA_TYPE values of the new fields with counts. Flag columns whose name or description says date, amount, rate or count but whose type is text, and say how the SQL generator uses DATA_TYPE. List the columns marked as keys and where each key assumption is recorded.
5. Schema. How is the table name qualified when a Deposits query runs in the development sandbox? Show the qualified name the code would produce for one Deposits question, and the setting or field it comes from.
6. Sensitive columns. How does the fallback lane treat columns marked PII: can they be selected and shown, are they masked, or only aggregated? Report only.
7. Existing Chat behaviour. Repeat the offline Chat comparison of the pull request 23 review (22 fixtures; payload, plan and SQL per fixture; the method is in asktd-reviews/pr23-review.md) between the merge base and the head, with default settings. Report every difference.
8. Tests. Run the backend test suite as CI runs it (no real SQL Server, no model) on the merge base and on the head. Report passed, failed and skipped for both, and every new failure. List each expected value that a test changed, old and new.
9. Pull request 23. Its importer accepts exactly 4 datasets, 199 fields and 0 relationships. Does pull request 27 change what that importer reads? What breaks if 27 merges first, and what if 23 merges first? List the files that both pull requests change.
10. Evidence. Is the evidence for the Done-when items in the pull request description or its comments: the trace for an authorised user, the refusal for a user without access and its Audit Log event? Say where, or list it as missing.
11. Refusal path. Finding P3-03 of pass 3 in asktd-reviews/pr23-review.md reports a Chat path that builds its SQL store without the user's access context, so that the table allowlist is not applied there. Find that path at the head of 27. Can a Deposits question reach it? Is the user without access refused there too, and does a test or the evidence of check 10 show it?
12. Checks. Name the 6 checks of the pull request with their result at the head. If you cannot read them without a credential, say so.

Report (asktd-reviews/pr27-review.md)
A findings table: id (P27-01 and on), severity (Blocker, Major, Minor, Question), file and line, what you found, why it matters, what is needed, done when. Then the answers to checks 1 to 12. Mark each statement as verified (you ran or read it) or inferred.

Comment draft (asktd-reviews/pr27-comment.md)
In the lead's voice, first person, to the author. First line: the verdict. Then "Before merge": a numbered list of what the author must do, each with a plain title without ids, what is wrong now, what is needed and done when, and at the end "Ref:" with the finding ids. Then "Can follow in another Story": a short list. Put long details in <details> blocks. At most 60 lines.

On screen, at most 12 lines: the verdict (ready, ready after fixes, or not ready), the number of findings by severity, the three most important findings, the test counts at the base and at the head, the result of the Chat comparison, and the answers to checks 9 and 11.
