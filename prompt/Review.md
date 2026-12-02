Pull request 28 (ASKTD-101, "Pin the backend dependency versions"): second review, after the author's fixes. Read-only.

Rules
- Do not change, commit or push anything in the application repository. Do not post to GitHub or Jira.
- Check out the new head in a new detached worktree outside the existing working copies. Do not switch the branch of an existing working copy. Remove the worktree when you finish.
- Do not open, print or search any environment file (.env or .env.*) in any folder. If a step needs a credential you do not have, skip it and say so.
- In everything you write, use roles (the author, the lead), not names. Write no host name, URL, e-mail address or token.

Before you start
Read the first review, asktd-reviews/pr28-review.md. It was made at head a754e8a. If the head of pull request 28 is still a754e8a, stop and tell me.

What the lead asked the author to fix
The lead moved the use of the locks in CI and deployment, and the record of the versions that CI resolves, to a separate Story (P-01 and P-03). This pull request only has to:
1. Fix the two static-serving tests on Windows: turn the backslash in the asset path into a forward slash before the assets/ checks in api.py, and add a test in which a path with a backslash gets the same result as the same path with a forward slash. (P-02)
2. Remove the claim in requirements-test.txt that CI compiles and uses the test lock. (P-01, the claim only)
3. Use a lock file in every install document; docs/developer/how_to_connect_open_ai.md, line 194, still installed requirements.txt. (P-04)
4. Remove the word "hashed" from requirements.txt, because the locks have no hashes. (P-05)

Check
1. Scope. The new head and the base. Was the branch rebased on main or merged with it since a754e8a? List the files changed since a754e8a and flag any change outside the four items, including any change to CI or deployment.
2. The four items. For each, say fixed, partly fixed or not fixed, with file and line. Search all tracked documents for an install command that still uses requirements.txt.
3. The path fix. Is the change limited to the asset path? Does it keep the protection against path traversal, for example a path with ..\ or with an encoded separator? Show the test or the code that proves it.
4. Tests. On this Windows machine, run test_frontend_dist_serves_assets_and_spa_index_for_client_routes, test_missing_hashed_js_asset_returns_reload_module and the new test at the base and at the new head. Run the backend suite as CI runs it (no real SQL Server, no model) at the base and at the new head. Report passed, failed and skipped for both, every new failure, and each expected value that a test changed, old and new. Do not retry the clean install from the locks; the package source refused it in the first review.
5. Other pull requests. List the files that this pull request shares with pull requests 23, 25, 27 and 29 and with the pull requests for ASKTD-20 (Connections), and whether they conflict.

Report
Add a section "Pass 2", with the date and the new head, at the end of asktd-reviews/pr28-review.md. Give the state of P-01 to P-05 (P-01 and P-03 are moved to a separate Story, apart from the claim of item 2), then the new findings, numbered from P-06, each with severity (Blocker, Major, Minor, Question), file and line, what you found, what is needed and done when. Mark each statement as verified (you ran or read it) or inferred.

Comment draft
Write asktd-reviews/pr28-comment-pass2.md in the lead's voice, first person, to the author, in simple and exact language. First line: the verdict (ready, or not ready yet). If anything remains: "Still needed", a numbered list, each item with a plain title without ids, what is wrong now, what to do and when it is done, and "Ref:" with the finding ids at its end. At most 30 lines. Do not ask the author to rebase; the lead decides the merge order.

On screen, at most 10 lines: the new head, the verdict, the state of items 1 to 4, the new findings by severity, whether the two static-serving tests now pass on Windows, and the test counts at the base and at the head.
