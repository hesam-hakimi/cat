**Verdict: not ready to merge yet.** Thanks for keeping this PR to the inventory only; that is exactly what we agreed. The review found some gaps. Five changes, all in `docs/work/sqlite-inventory.md`, then I will approve.

**Before merge**

1. **Do not call the live setting confirmed**
   - Now: lines 53-64 use the component manifest as proof that the deployed app uses SQL Server. The manifest does not set application settings. The code default is SQL Server, but a process setting can still select `sqlite` (`config.py` line 320), and the packaged `config.yaml` (line 50) still has a SQLite path.
   - Do: write three separate facts: (a) the code default is SQL Server; (b) the deployed app can still reach the SQLite tool if the process setting is `sqlite` and the fallback runs; (c) the live setting of the deployed app: not confirmed. We will confirm it before the first removal PR.
   - Ref: P-01

2. **Add the 13 missing files**
   - Frontend source (the `sql_sqlite` field, the SQLite debug panel, SQLite SQL in downloads): `App.jsx`, `ChatMessage.jsx`, `DebugPanels.jsx`, `DownloadButtons.jsx`, `utils/reportContent.js`.
   - Frontend tests and fixtures: `App.test.jsx`, `ChatMessage.test.jsx`, `DebugPanels.test.jsx`, `test/messageFixtures.js`.
   - The two built bundles in `src/frontend/build/assets/`. They are deployed: `MANIFEST.in` packages them and FastAPI serves them.
   - The fallback callers `graph/primary.py` and `orchestrator_fallback.py`.
   - Also write the full call chain: `/api/chat` → `handle_chat()` → `build_orchestrator()` → primary graph → fallback graph → `db_executor` → database tool. `build_orchestrator()` runs for each request, not once at start-up, and builds the SQLite tool only when the setting is `sqlite`.
   - Ref: P-02

3. **Mark the code that only tests call**
   - `SQLGeneratorAgent`, `ResultInterpreterAgent` and `ErrorTriageAgent` are called only by `test_agent_and_tool_wrappers.py`. The fast path's `default_registry()` and `best_match()` are called only by `test_fastpath.py`; their imports in `orchestrator_fallback.py` are unused.
   - Do: put them in their own rows as "test-only, no application caller", not as live code. `AzureOpenAITool.interpret_result()` stays live: the graph calls it.
   - Ref: P-03

4. **Say that the Registry stores are out of scope**
   - Do: add one row: the Registry stores are handled by PR 23 and are not part of ASKTD-104.
   - Ref: P-04

5. **Give every use one final action**
   - Do: for each row, write one action: convert to SQL Server, test with a fake connection, test on the real SQL Server in the sandbox, or delete. For the test-only code of item 3, write "to be decided by the lead".
   - The two scripts `migrate_sqlite_to_sqlserver.py` and `compare_sqlite_sqlserver_counts.py` build their own connection string, so do not run them against SQL Server as they are. The review found no SQLite database to move, so plan to delete them with their SQLite tests. If you know of a SQLite database that still holds data we need, tell me first.
   - Ref: P-05

**After PR 23 merges: small PRs, in this order**
1. Remove the SQLite setting, the adapter and the branch in `main.py`.
2. Make the fallback contract T-SQL only (models, prompts, safety, retries, execution, serialization), in one PR.
3. Frontend: remove the SQLite fields, panel and downloads, update the tests and rebuild the bundles.
4. Delete the two scripts and their SQLite tests.
5. Update fixtures and docs, and add a check that fails when SQLite comes back in code, configuration or dependencies.

The test-only code of item 3 waits for my decision.

When the five items are done, I will approve.
