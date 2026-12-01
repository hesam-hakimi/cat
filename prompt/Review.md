Splitting is easier than it looks, because the three stories change different files. Please split it now; it should take about 15 minutes. (Paths are inside our component folder.)

ASKTD-99 (stays in feature/AskTD-99):
- src/backend/app/config.py
- test/test_config_and_env.py
- docs/developer/runtime_configuration.md

ASKTD-101 (new branch from main):
- requirements.lock and requirements-test.lock (new files)
- requirements-test.txt, scripts/compile_requirements.sh, MANIFEST.in, README.md, docs/plan.md

ASKTD-104 (new branch from main):
- docs/work/sqlite-inventory.md (new file)

How:
1. git fetch origin
2. For ASKTD-101 and ASKTD-104: create a branch from origin/main, run "git checkout origin/feature/AskTD-99 -- <its files>", commit and push.
3. On feature/AskTD-99: remove the other two stories' changes. Use "git rm" for the new files, and "git checkout origin/main -- <file>" for the changed files. Commit and push.
4. Open one PR per story, and add each PR link to its Jira story.

While you split, please also fix these:

ASKTD-99:
- Remove "test" and "testing" from the allowed environments, unless CI needs them. Our rule is development only, and a hosted environment could be labelled "test".
- In the SpruceX test, use a neutral mock user, for example test.user@example.com, not a real person's name.

ASKTD-101:
- Do not keep the internal package index address or --trusted-host in the lock files. Compile with --no-emit-index-url and --no-emit-trusted-host, and keep the index in your pip config.
- In the PR description, name the package and version that fixed the two static-serving tests.
- The script says to install with --require-hashes, but the locks have no hashes yet. Either add the hashes, or change the instruction until we can.
- Paste the real test run output from a clean install in the sandbox. Today the PR says "No commands were run".
- After Santosh's PR is merged, regenerate both locks, because his PR adds a package.

ASKTD-104:
- The decision is made: SQLite will be removed completely, and everything moves to SQL Server on dbo. Please change the lines that say "decide whether to remove SQLite" or "if compatibility is retained".
