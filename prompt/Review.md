Pull request 25 (ASKTD-99, "Allow mock identity only in development"): third review, after the author's latest fixes. Read-only.

Rules
- Do not change, commit or push anything in the application repository. Do not approve, merge or post anything on GitHub or Jira.
- Check out the new head in a new detached worktree outside the existing working copies. Do not switch the branch of an existing working copy. Remove the worktree when you finish.
- Do not open, print or search any environment file (.env or .env.*) in any folder. If a step needs a credential you do not have, skip it and say so.
- In everything you write, use roles (the author, the lead), not names. Write no host name, URL, e-mail address or token.
- For tests, use a Python virtual environment in which the backend imports work; earlier passes ran the full suite on this machine. If you find none, install the backend test requirements once into a new virtual environment outside the working copies, and remove it at the end. If that fails, say so and skip the test steps.

Before you start
Read passes 1 and 2 in asktd-reviews/pr25-review.md. Pass 2 was made at head 0307092. If the head of pull request 25 is still 0307092, stop and tell me.

Still needed after pass 2
P-02, P-03 and P-04 were fixed. P-01 was partly fixed: the lifespan stops start-up as asked, but only the missing-label case has a start-up test. The lead asked for three more start-up tests:
1. Mock identity on with a production label: start-up stops.
2. Mock identity on with an unknown label: start-up stops.
3. Mock identity off and no setting of the real sign-in: the application starts.

What changed on main
Pull request 23 (the Registry) was merged into main on 2 December. It adds start-up checks of its own: the Registry flag chain and the readiness of the Registry tables. FastAPI runs either a lifespan or startup events, never both, so a startup event would be skipped without any error once this pull request adds its lifespan.

Check
1. Scope. The new head and its base. List the commits and files changed since 0307092 and flag any change outside ASKTD-99. Is the branch rebased on the current main, which now contains pull request 23?
2. The three tests. For each: present or not, with file and line. Does it start the application through its real start-up (the lifespan), not only the settings loader? In the disposable worktree only, break the behaviour that each test covers (for test 3, make start-up require a setting of the real sign-in), show that the test then fails, and discard that change.
3. Start-up after pull request 23. In the current main, where and how does pull request 23 run its start-up checks: while the application is built, in a startup event, or in a lifespan? Name the file and the function.
   - If the branch is not rebased: does the head merge into the current main without conflict? Use git merge-tree and create no merge commit. List the conflicting files. Then write the exact steps of the rebase, so that the checks of both pull requests run at start-up, and the test that shows it.
   - If the branch is rebased: show that both sets of checks run. Mock identity on with a production label stops start-up; an enabled Registry stage with a missing table stops start-up; every Registry flag off with a development label starts.
4. Tests. Run the backend suite as CI runs it (no real SQL Server, no model) at the base and at the new head. Report passed, failed and skipped for both, and every new failure. The two static-serving tests in test_api_routes.py fail on Windows for a known reason that pull request 28 fixes; do not count them as new.

Report
Add a section "Pass 3", with the date and the new head, at the end of asktd-reviews/pr25-review.md: the state of P-01, the answers to checks 1 to 4, and any new finding, numbered after the last id in the report, with severity (Blocker, Major, Minor, Question), file and line, what is needed and done when. Mark each statement as verified (you ran or read it) or inferred.

Comment draft
Write asktd-reviews/pr25-comment-pass3.md in the lead's voice, first person, to the author, in simple and exact language, at most 25 lines. First line: "Ready to merge", "Ready to merge after a rebase on main" or "Not ready yet". Then a numbered list of what is still needed, each item with a plain title, what to do and when it is done, and "Ref:" with the finding ids at its end. If a rebase is needed, make it the last item, with the exact steps of check 3.

On screen, at most 8 lines: the new head, whether it is rebased, the verdict, the three tests, where pull request 23 runs its start-up checks, the conflicts with main, and the test counts at the base and at the head.
