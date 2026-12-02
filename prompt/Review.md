**Verdict: not ready to merge yet.** Thanks, the base is solid: SQL Server tables with a revision history, no SQLite, no table created by the app, no secret fields, profiles saved disabled, enable only after a passing check, soft delete, and the Chat is unchanged. Below are my decisions and the changes I need.

**My decisions**
- The Registry is the only home of a Dataset's schema and table: ASKTD-73 writes them and ASKTD-97 reads them. So the binding part leaves this PR and comes back in a second PR after PR 23 merges.
- Keep all four providers; we read from Synapse in SpruceX. But no free-form fields.
- Merge order: PR 23 first, this PR last.

**Before merge**

1. **Move the binding part to a second PR**
   - Take out the `conn_dataset_bindings` table, `register_binding()`, `resolve_for_execution()`, `GET /api/registry/connection-options`, `GET /api/registry/connection-bindings`, and the `DatasetConnectionBindings` screen with its tests. Keep them on a branch.
   - Done when: this PR holds profiles, checks and lifecycle only, and stores no schema or table for a Dataset.
   - Ref: C-03, C-04, C-05

2. **No source check before saving**
   - Now: `POST /api/management/connections/test` contacts the source for an unsaved draft.
   - Do: remove this endpoint and its button. The flow is: save (the profile is saved disabled), then Check the saved revision.
   - Done when: nothing can contact a source before a revision is saved, and a test shows it.
   - Ref: C-01

3. **Only approved hosts, ports and identities**
   - Now: in local, development and test, empty allowlists accept any host, any SQL port from 1 to 65535 and any identity reference, so a check can probe any address from our server. Azure SQL and Synapse also accept free-form `additional_properties`.
   - Do: when the feature is on, refuse to start unless the host and identity allowlists are set; match host suffixes on a dot boundary; refuse IP addresses and local or link-local hosts; allow only port 1433 for the SQL providers and 443 for Databricks; remove `additional_properties`, so each provider has only its named fields.
   - Done when: tests refuse a look-alike host (`badexample.com` against `.example.com`), an IP address, another port, an unknown identity and an extra property.
   - Ref: C-02, C-13

4. **Clean every error message**
   - Now: connector messages, the resolved endpoint and raw provider text reach the screen, the stored check stages and the logs (`connections/diagnostics.py` 86-113 and 476, `tools/sqlserver_connection.py` 311-317). One test even requires raw provider text in the logs.
   - Do: one allowlist sanitizer for the screen, the stored checks, the audit and the logs. Keep only the stage, a safe status, a category and the support reference.
   - Done when: tests put a host name, a URL and a credential-like text into an error, and none of them appears in any response, stored row, audit row or log line.
   - Ref: C-06

5. **Correct, atomic writes**
   - Now: a check and its audit are written in two transactions (`connections/service.py` 886-899). `_execute_atomic()` (`connections/repository.py` 690-741) never checks how many rows the update changed, so a stale enable, disable or delete is reported and audited as a success.
   - Do: write the check and its audit in one transaction. Check the affected-row count and return 409 before writing the audit or the receipt.
   - Done when: a failure in the second statement rolls back both rows, and a zero-row update returns 409 and leaves profile, audit and receipt unchanged.
   - Ref: C-07, C-08

6. **SQL Server only**
   - Now: `CONNECTIONS_STORE=memory` can be chosen at run time, so all profiles can disappear on restart.
   - Do: remove this setting. Use the in-memory store only inside tests, through dependency injection.
   - Ref: C-09

7. **Off by default and hidden from ordinary users**
   - Now: the packaged development `config.yaml` (line 64) turns the feature on, while the guide says it ships off, and every signed-in user sees the workspace button.
   - Do: set the feature off in the packaged configuration, show the workspace only to users with the view permission, and correct the guide.
   - Done when: an ordinary user sees no Connections entry, and the configuration, API and UI tests agree.
   - Ref: C-10

8. **Tell unavailable from denied**
   - Now: a network failure shows as `failed` and a missing connector as `checker_unavailable`; there is no `unavailable` state. For ASKTD-110 we must tell "cannot reach Databricks" from "Databricks refused us".
   - Do: `unavailable` when the source cannot be reached or the checker cannot run; `denied` only when the source answers with an authorization refusal. Show both in plain words in the UI.
   - Done when: unit and route tests cover each state.
   - Ref: C-12

9. **Real SQL Server tests**
   - Now: no test runs on a real SQL Server, and some tests lock in the behaviour above (the draft probe, a custom port, raw log text, `failed` for a network error).
   - Do: change those tests to the new behaviour. Add real SQL Server tests in the development sandbox, on dbo, only on rows they create or inside a transaction they roll back, never dropping a table: a profile reads back unchanged after a restart, a stale update gets 409, and a check rolls back together with its audit.
   - Ref: C-11

**Merge order**
- PR 23 merges first. Then rebase this PR on main, resolve the conflicts (18 shared files, among them `config_loader.py`, `App.jsx`, `App.css`, `AppShell.jsx` and their tests) and rebuild the frontend assets. If PR 28 has merged by then, regenerate its lock files for the Databricks connector.

**After this PR: the second PR, after PR 23 merges**
- The binding comes back. It keeps only which profile a Dataset uses and the checked revision, reads schema and table from the Registry, accepts only a revision with a current passing check, respects Dataset visibility, and checks the use permission.

Please run the backend and frontend test suites before you tell me it is ready. Then I will review it again.
