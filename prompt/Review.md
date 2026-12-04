Pull request 29 (ASKTD-104, "Remove SQLite from the rest of the application"): code review after the author's fixes. Read-only.

Rules
- Do not change, commit or push anything in the application repository. Do not approve, merge or post anything on GitHub or Jira.
- Check out the new head in a new detached worktree outside the existing working copies. Do not switch the branch of an existing working copy. Remove the worktree when you finish.
- Do not open, print or search any environment file (.env or .env.*) in any folder. If a step needs a credential you do not have, skip it and say so.
- In everything you write, use roles (the author, the lead), not names. Write no host name, URL, e-mail address or token.
- Tests need the declared stack. Install the backend test requirements into a new virtual environment outside the working copies, and remove it at the end. If the install fails, say so and skip the test steps.

Before you start
Read passes 1 to 3 in asktd-reviews/29/pr-review.md. Pass 3 was made at head 17b1835. The pull request now holds the whole SQLite removal, about 78 files. On 3 December the lead accepted this scope in one pull request, on condition that it is reviewed as a code change and that the code only tests call (the three agent wrappers, and the fast path default_registry() and best_match()) is not deleted; retiring it is his decision. His comment asked the author to fix the inventory so that it no longer contradicts itself and to drop its old section with the plan of small pull requests (P-13, P-14), to keep the code that only tests call and move it to SQL Server if it used SQLite, and to say how the claim of live confirmation was confirmed or to mark it unconfirmed (P-16). He told the author to skip P-17, P-18 and P-19 for now. If the head is still 17b1835, stop and tell me.

Check
1. Scope. The new head and its base. What changed since 17b1835? List the changed files of the pull request in groups: runtime configuration, contracts, graph and agents, frontend source, built frontend files, scripts, the guard, tests, documents. Flag any change that ASKTD-104 does not need. Are the three agent wrappers and the fast path still there? If they used SQLite, do they use SQL Server now, and do their tests pass?
2. The removal. Search the head for every remaining use of SQLite: code, tests, fixtures, scripts, configuration, built files, dependencies. Does scripts/check_sqlserver_only.py fail when SQLite comes back? In the disposable worktree only, add one SQLite import, show that the guard fails, and discard that change. Does CI or a test run the guard?
3. The backend setting. Before this pull request a process setting could select sqlite. Name that setting. What happens now at start-up, and on the first Chat request, if a deployed environment still sets it to sqlite?
4. Chat behaviour. Repeat the offline Chat comparison of the review of pull request 23 (22 fixtures; payload, plan and SQL per fixture; the method is in asktd-reviews/pr23-review.md) between the current main and the new head. Report every difference.
5. Frontend. Do the committed built files match the changed frontend source? Try the frontend install, tests and build once; if the install fails as it did before on this machine, say so and report the results the author posted, if any.
6. Tests. Run the backend suite as CI runs it (no real SQL Server, no model) at the current main and at the new head. Report passed, failed and skipped for both, every new failure, and every test that was deleted or whose expected value changed. The two static-serving tests in test_api_routes.py fail on Windows until pull request 28 merges; do not count them as new.
7. The inventory. The state of P-13 to P-16. For P-17, P-18 and P-19, say only whether each still matters at the new head.
8. Merge. Does the head merge into the current main without conflict? Use git merge-tree and create no merge commit. List the files it shares with the open pull requests 25, 27, 28 and 30.

Report
Add a section "Pass 4", with the date and the new head, at the end of asktd-reviews/29/pr-review.md: the answers to checks 1 to 8, and any new finding, numbered after the last id in the report, with severity (Blocker, Major, Minor, Question), file and line, what is needed and done when. Mark each statement as verified (you ran or read it) or inferred.

Comment draft
Write asktd-reviews/29/pr29-comment-pass4.md in the lead's voice, first person, to the author, in simple and exact language, at most 25 lines. First line: "Ready to merge", "Ready to merge after a rebase on main" or "Not ready yet". Then a numbered list of what is still needed. The author cannot see the review file: each item says in full what is wrong, in which file, what to do and when it is done, and a finding id appears only after "Ref:" at the end of its item. Do not ask for P-17, P-18 or P-19.

On screen, at most 10 lines: the new head, the verdict, whether the wrappers and the fast path are still there, any SQLite left, the guard result, the answer of check 3, the Chat comparison, the test counts at main and at the head, and the files shared with open pull requests.
