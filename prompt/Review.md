Hi Aryan,

PR 23 is merged into main, so you can rebase now.

PR 25 (ASKTD-99)
1. Rebase your branch on main.
2. Resolve the conflicts in api.py, config.py and test_api_routes.py. Keep the changes from both pull requests.
3. Check how PR 23 runs its Registry readiness check at start-up. FastAPI runs either a lifespan or startup events, never both. If PR 23 uses a startup event, move its check into your lifespan, next to your mock-identity check.
4. Add a test that shows both checks run at start-up.
5. Add three start-up tests: a production label stops start-up; an unknown label stops start-up; with mock identity off, the app starts without the real sign-in settings.
6. Run the full backend suite and post the result on the pull request.

PR 29 (ASKTD-104)
1. Make the five corrections from my comment. The Registry stores are now in main and use SQL Server only; say so in the inventory.
2. Rebase on main.
3. Do not start the moves and removals until PR 29 is merged.

PR 28 (ASKTD-101)
1. Rebase on main. PR 23 added no Python package, so you do not need to regenerate the lock files.

Tell me when each one is ready, and I will check it.
