
Thank you for the fixes. Here is the plan for your three pull requests, in this order.

1. PR 28 (ASKTD-101): ready.
- Rebase it on main. PR 23 is merged and also changed api.py.
- Push and tell me. When CI is green, I will merge it.

2. PR 25 (ASKTD-99): ready after a rebase.
- Wait until I merge PR 28.
- Then rebase on main and resolve the conflicts in api.py, config.py and test_api_routes.py. Keep everything: the Registry checks at the top of create_app() from PR 23, the path fix from PR 28, and your lifespan.
- Run the full backend suite, post the result on the pull request, and tell me. Then I will merge it.

3. PR 29 (ASKTD-104): not ready yet. The five corrections are good. Now the inventory must match main after PR 23.
- Rebase on main first.
- Then fix the items in my comment on PR 29. The main ones: the two build bundle names you cite no longer exist on main; the four new .gitignore entries for Registry .db files are missing; three PR 23 planning documents that describe an old SQLite-based Registry are missing; and the Registry line should say that the Registry uses SQL Server only.
- Do not start the moves and removals until PR 29 is merged.

Tell me when each one is ready.
