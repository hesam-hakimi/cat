Pull request 28 (ASKTD-101, "Pin the backend dependency versions"): re-check after the author's latest fixes. Read-only.

Rules
- Do not change, commit or push anything in the application repository. Do not approve, merge or post anything on GitHub or Jira.
- Check out the new head in a new detached worktree outside the existing working copies. Do not switch the branch of an existing working copy. Remove the worktree when you finish.
- Do not open, print or search any environment file (.env or .env.*) in any folder. If a step needs a credential you do not have, skip it and say so.
- In everything you write, use roles (the author, the lead), not names. Write no host name, URL, e-mail address or token.
- For tests, use a Python virtual environment in which the backend imports work; earlier passes ran the full suite on this machine. If you find none, say so and skip the test steps. Do not try a clean install; the package source refused it in the first review.

Before you start
Read asktd-reviews/pr28-review.md. The first review was made at head a754e8a. If the report already has a section "Pass 2", this re-check is Pass 3; otherwise it is Pass 2. If the head of pull request 28 is the same as the head of the last pass in the report, stop and tell me.

What the lead asked
The use of the locks in CI and deployment, and a record of the versions that CI resolves, moved to a separate Story (P-01 and P-03). This pull request only has to:
1. Fix the two static-serving tests on Windows: turn the backslash in the asset path into a forward slash before the assets/ checks in api.py, and add a test in which a path with a backslash gets the same result as the same path with a forward slash. (P-02)
2. Remove the claim in requirements-test.txt that CI compiles and uses the test lock. (P-01, the claim only)
3. Use a lock file in every install document; docs/developer/how_to_connect_open_ai.md, line 194, still installed requirements.txt. (P-04)
4. Remove the word "hashed" from requirements.txt, because the locks have no hashes. (P-05)
If the report has a Pass 2, also check every item that its comment draft asked for.

What changed on main
Pull request 23 (the Registry) was merged into main on 2 December. It changed api.py, where the path fix lives, and added no Python package.

Check
1. Scope. The new head and its base. List the commits and files changed since the last pass and flag any change outside the items above, including any change to CI or deployment. Is the branch rebased on the current main?
2. The items. For each: fixed, partly fixed or not fixed, with file and line. Search all tracked documents for an install command that still uses requirements.txt.
3. The path fix. Is the change limited to the asset path? Does it keep the protection against path traversal, for example a path with ..\ or with an encoded separator? Show the test or the code that proves it.
4. Tests. On this Windows machine, run test_frontend_dist_serves_assets_and_spa_index_for_client_routes, test_missing_hashed_js_asset_returns_reload_module and the new test at the base and at the new head. Run the backend suite as CI runs it (no real SQL Server, no model) at the base and at the new head. Report passed, failed and skipped for both, and every new failure.
5. Main after pull request 23. Does the head merge into the current main without conflict? Use git merge-tree and create no merge commit. If api.py conflicts, show the conflicting part and say what the rebase must keep from each side. Do the locks still pin every direct dependency that the current main declares?
6. Other pull requests. List the files that this pull request shares with pull requests 25, 27, 29 and 30, and whether they conflict.

Report
Add the section, Pass 2 or Pass 3 as above, with the date and the new head, at the end of asktd-reviews/pr28-review.md: the state of each item, the answers to checks 1 to 6, and any new finding, numbered after the last id in the report, with severity (Blocker, Major, Minor, Question), file and line, what is needed and done when. Mark each statement as verified (you ran or read it) or inferred.

Comment draft
Write asktd-reviews/pr28-comment-pass2.md, or pr28-comment-pass3.md for Pass 3, in the lead's voice, first person, to the author, in simple and exact language, at most 25 lines. First line: "Ready to merge", "Ready to merge after a rebase on main" or "Not ready yet". Then a numbered list of what is still needed, each item with a plain title, what to do and when it is done, and "Ref:" with the finding ids at its end. If a rebase is needed, make it the last item, with the steps of check 5.

On screen, at most 8 lines: the new head, the pass number, whether it is rebased, the verdict, the state of the items, whether the two static-serving tests now pass on Windows, the conflicts with main, and the test counts at the base and at the head.
