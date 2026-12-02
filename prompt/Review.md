**Verdict: not ready to merge yet.** Thanks for the locks; they are a good start. The review found the real cause of the two failing tests, and it is not the package versions. Four small changes, then I will approve.

**Before merge**

1. **Fix the two static-serving tests on Windows**
   - Cause: on Windows, Starlette 1.10.0 gives the route the path `assets\app.js`. Our code in `api.py` (around lines 175-202) only accepts paths that start with `assets/`, so the cache header is missing and the missing-asset case returns 404. CI runs on Linux, where the path has `/`, so CI passes.
   - Do: replace `\` with `/` in the path before the `assets/` checks in `api.py`.
   - Test: add a small test that runs the same check with `assets\app.js` and expects the same result as with `assets/app.js`.
   - Done when: `test_frontend_dist_serves_assets_and_spa_index_for_client_routes` and `test_missing_hashed_js_asset_returns_reload_module` pass on Windows and in CI, with no new failure.
   - Ref: P-02

2. **Correct the comments about CI**
   - Now: `requirements-test.txt` says that CI compiles and uses the test lock. It does not: CI still installs through Pipenv.
   - Do: remove that claim. Making CI and deployment use the locks will be a separate Story.
   - Ref: P-01

3. **Use the lock in every install document**
   - Now: `docs/developer/how_to_connect_open_ai.md` (line 194) still installs `requirements.txt`.
   - Do: use `requirements.lock` or `requirements-test.lock` there, and check the other documents for the same command.
   - Ref: P-04

4. **Remove the word "hashed"**
   - Now: `requirements.txt` calls the lock "hashed", but the locks have no hashes.
   - Do: remove the word. Hashes can come later.
   - Ref: P-05

**After the merge**
- The two tests will be removed from the known-failures list of the Story workflow.
- A separate Story will make CI and deployment install from the locks and record the versions that CI uses. Ref: P-01, P-03

When these four are done, I will approve.
