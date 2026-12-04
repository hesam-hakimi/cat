Pull request 28 (ASKTD-101, "Pin the backend dependency versions"): short check after the lock fix. Read-only.

Rules
- Do not change, commit or push anything in the application repository. Do not approve, merge or post anything on GitHub or Jira.
- Check out the new head in a new detached worktree outside the existing working copies. Do not switch the branch of an existing working copy. Remove the worktree when you finish.
- Do not open, print or search any environment file (.env or .env.*) in any folder. If a step needs a credential you do not have, skip it and say so.
- In everything you write, use roles (the author, the lead), not names. Write no host name, URL, e-mail address or token.
- Create the virtual environment of check 4 outside the working copies and remove it at the end. Install nothing anywhere else.

Before you start
Read asktd-reviews/pr28-review.md. Its last section, "Check after the rebase", was made at head 39e98fe and found one open item, P-08: requirements-test.lock pinned uvloop without the marker that excludes Windows, so the install from the test lock failed on Windows and no test ran. The lead asked the author to make the lock generator keep the platform markers and to regenerate both locks. If the head of pull request 28 is still 39e98fe, stop and tell me.

Check
1. Changes. The new head and its base. List the commits and the files changed since 39e98fe; if the branch was rebased, compare the old and the new commits with git range-diff. Flag every change outside the generator and the two locks.
2. The generator. How does it keep the platform markers now: for every package that needs one, or only for uvloop by name? Do the committed locks match what it would write, or were they edited by hand?
3. The locks. Compare both locks at 39e98fe and at the new head: every pin whose version changed, every package added or removed, and every line that now has a marker. Is uvloop still pinned, with a marker that excludes Windows and keeps it on Linux, where CI and deployment run? For every pinned package that the packages requiring it need only on some platforms, does its line carry that marker? Do the two locks agree on every package they share? Do they still pin every direct dependency that the current main declares?
4. Install on Windows. In a new virtual environment, install from requirements-test.lock of the new head with the documented command, once, and then run pip check. Say which Python version you used and which one the locks were generated with. If the install fails, name the package and the error; then install from requirements-test.txt instead, so that the tests can still run, and say that you did. If the package source cannot be reached, say so and run check 5 in an existing environment in which the backend imports work.
5. Tests, in that environment. At the new head, run test_frontend_dist_serves_assets_and_spa_index_for_client_routes, test_missing_hashed_js_asset_returns_reload_module and the backslash test that this pull request adds. Then run the backend suite as CI runs it (no real SQL Server, no model) at the current main and at the new head. Report passed, failed and skipped for both, and every new failure.
6. Earlier items. Are the four items of Pass 2 still fixed: the path fix with its test, no claim that CI uses the test lock, a lock file in every install document, and no word "hashed" in requirements.txt?
7. Merge. Does the branch contain the current main? Is pull request 25 already in main? Does the head merge into the current main without conflict? Use git merge-tree and create no merge commit.

Report
Add a section "Check after the lock fix", with the date and the new head, at the end of asktd-reviews/pr28-review.md: the answers to checks 1 to 7, each statement marked verified or inferred, and any new finding, numbered after the last id in the report, with severity (Blocker, Major, Minor, Question), file and line, what is needed and done when.

Comment draft
Write asktd-reviews/pr28-comment-lockfix.md in the lead's voice, first person, to the author, in simple and exact language, at most 15 lines. First line: "Ready to merge", "Ready to merge after a rebase on main" or "Not ready yet". If something is still needed, a numbered list follows. The author cannot see the review file: each item says in full what is wrong, in which file, what to do and when it is done, and a finding id appears only after "Ref:" at the end of its item.

On screen, at most 9 lines: the new head, whether it contains the current main and whether pull request 25 is in main, the verdict, how the generator keeps the markers, the changed pins in one line, the result of the install on Windows, the three tests, the test counts at main and at the head, and any new finding in one line.
