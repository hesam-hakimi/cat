Pull request 27 (ASKTD-74, "Make Deposits visible to the application"): second review, after the author's fixes. Read-only.

Rules
- Do not change, commit or push anything in the application repository. Do not approve, merge or post anything on GitHub or Jira.
- Check out the new head in a new detached worktree outside the existing working copies. Do not switch the branch of an existing working copy. Inside that worktree you may try a rebase on a temporary branch. Remove the worktree and the temporary branch when you finish.
- Do not open, print or search any environment file (.env or .env.*) in any folder. If a step needs a credential you do not have, skip it and say so.
- In everything you write, use roles (the author, the lead), not names. Write no host name, URL, e-mail address or token.
- For tests, use a Python virtual environment in which the backend imports work; earlier reviews ran the full suite on this machine. If you find none, install the backend test requirements once into a new virtual environment outside the working copies, and remove it at the end. If that fails, say so and skip the test steps.

Before you start
Read the first review, asktd-reviews/pr27-review.md. It was made at head 78bd5da, with findings P27-01 to P27-13. If the head of pull request 27 is still 78bd5da, stop and tell me.

What the lead decided on 1 December
Before merge, the author must:
1. Take the governed draft Registry records out of the seed files. Deposits enters the Registry later, through the import of ASKTD-73. (P27-10)
2. Give the primary lane of the Chat the user's access context, so that the SQL access policy applies there too, and prove a refusal through the normal Chat path, without forcing the fallback lane. (P27-11)
3. Correct the PII column list of the account table in the data contract, so that every listed column exists in the table, and fix the gap-table row. (P27-08, P27-02)
4. In the build script, take the schema of the fallback lane from the setting, not from a literal "dbo". (P27-07)
5. Add one sentence to the checklist: in the development sandbox, access was set up by a script that uses the repository and audit trail of the Access Management screens; the environment with production data will use the screens. (P27-01)
Accepted as they are: the optional SQL sink for authorization decisions, as a recorded gap (P27-03), and no PII masking in the sandbox (P27-09).

What changed on main
Pull request 23 (the Registry) was merged into main on 2 December. Its importer accepts a seed snapshot of exactly 4 datasets, 199 fields and 0 relationships. Pull request 23 and this pull request both change api.py.

Check
1. Scope. The new head and its base. List the commits and files changed since 78bd5da and flag any change outside the five items. Is the branch rebased on the current main?
2. The five items. For each: fixed, partly fixed or not fixed, with file and line.
   - Item 1: count the datasets, fields and relationships in the seed files at the new head. Say what this pull request still adds to the seed files and to the intent registry (for example the 3 intents), and whether the Deposits questions need it.
   - Item 2: show the refusal test and the path it takes. In the disposable worktree only, remove the access context from the primary lane, show that the test then fails, and discard that change.
3. Existing Chat behaviour. The primary lane now checks access. Repeat the offline Chat comparison of the first review (22 fixtures; payload, plan and SQL per fixture) between the base and the new head. List each existing question that is now refused or answers differently, and the grant it needs. Do users in the development sandbox need new grants before this pull request is deployed?
4. The accepted gap. Is the SQL sink off by default, and does the checklist record it as a gap? Can any test write to a real SQL table?
5. Tests. Run the backend suite as CI runs it (no real SQL Server, no model) at the base and at the new head. Report passed, failed and skipped for both, and every new failure. The two static-serving tests in test_api_routes.py fail on Windows for a known reason that pull request 28 fixes; do not count them as new. Is the flake of P27-12 still there?
6. Main after pull request 23. Does the head merge into the current main without conflict? Use git merge-tree and list the conflicting files. If there are conflicts, try the rebase on the temporary branch and say how to resolve each one.

Report
Add a section "Pass 2", with the date and the new head, at the end of asktd-reviews/pr27-review.md: the state of the five items, the answers to checks 1 to 6, and any new finding, numbered from P27-14, with severity (Blocker, Major, Minor, Question), file and line, what is needed and done when. Mark each statement as verified (you ran or read it) or inferred.

Comment draft
Write asktd-reviews/pr27-comment-pass2.md in the lead's voice, first person, to the author, in simple and exact language, at most 25 lines. First line: "Ready to merge", "Ready to merge after a rebase on main" or "Not ready yet". Then a numbered list of what is still needed, each item with a plain title, what to do and when it is done, and "Ref:" with the finding ids at its end. If a rebase is needed, make it the last item, with the steps of check 6.

On screen, at most 8 lines: the new head, whether it is rebased, the verdict, the state of the five items, the seed counts, the existing questions now refused, the conflicts with main, and the test counts at the base and at the head.
