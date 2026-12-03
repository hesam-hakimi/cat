Hi Aryan,

Small change of plan: PR 25 goes first now, and PR 28 needs one more fix.

PR 25 (ASKTD-99): do this now.
1. Rebase on main. PR 23 and PR 31 are merged.
2. Resolve the conflicts in api.py, config.py and test_api_routes.py. Keep both sides: the Registry checks at the top of create_app() from PR 23, and your lifespan.
3. Run the full backend suite, post the result on the pull request, and tell me. I will merge it first.

PR 28 (ASKTD-101): one more fix.
The rebase is good: the six commits are unchanged and it merges cleanly. But the lock files do not install on Windows: requirements-test.lock pins uvloop, and uvloop does not install on Windows.
1. Fix the lock generator so that uvloop, and any other package that does not install on Windows, keeps its platform marker (for uvloop: not on Windows). Fix it in the generator, not by hand, so it stays fixed when the locks are regenerated.
2. Regenerate both lock files.
3. On a Windows machine, create a new virtual environment and install from requirements-test.lock. Then run the two static-serving tests, the backslash test and the full backend suite. Post the commands and the results on the pull request.
4. After I merge PR 25, rebase PR 28 on main once more, and tell me.

PR 29 (ASKTD-104): no change. Rebase, fix the items in my comment, and tell me.

Thank you.
