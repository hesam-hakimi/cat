**Verdict: not ready to merge yet.** Four changes below, then I will approve. Thanks for splitting the work into separate PRs; this one was easy to review.

**Before merge**

1. **Stop at start-up, before any request**
   - Now: with mock identity on, the app starts under any label (production, missing, unknown) and `/health` returns 200. The refusal only happens later, when `SecuritySettings.load()` runs.
   - Do: load and validate the security settings once inside `create_app()` (or the start-up step), before the app can serve `/health`.
   - Test: start the app with mock identity on and (a) a non-development label, (b) no label, (c) an unknown label. Each must fail at start-up with the clear message. Development, and mock identity off, must still start.
   - Ref: P-01

2. **No label means no mock identity**
   - Now: when the process sets no environment label, the config loader picks the packaged `dev` configuration, which sets `AUTH_ENV=dev`, so mock identity is accepted.
   - Do: before the packaged configuration is loaded, remember whether the process itself set a label. If it did not, refuse mock identity, even when the packaged configuration says `dev`.
   - Also: make sure our development sandbox sets its label explicitly (in its settings or deployment file), so mock identity keeps working there.
   - Test: with mock identity on, no process label and the packaged `dev` configuration present, start-up must fail. With the label set to development, it must start.
   - Ref: P-02

3. **Allow SpruceX**
   - Now: the code, a test and the runtime guide refuse SpruceX. That followed my earlier note, but I changed my decision today: SpruceX is a development sandbox and not public, so mock identity may work there.
   - Do: add `sprucex` to the allowed labels, change the SpruceX test to expect success, and update the guide.
   - Ref: P-03

4. **Test real access levels**
   - Now: the access-level test only checks settings.
   - Do: add a test that sends requests with two different mock groups under a development label and checks that each group gets its own, different access.
   - Done when: the test fails if the mock headers stop reaching the access check, or if both groups get the same access.
   - Ref: P-04

At the end, make the runtime guide match: the refusal happens at start-up, a missing label is refused, and SpruceX is allowed.

**Merge order**
- PR 23 changes the same lines in `config.py` (the list of allowed labels). I will tell you the merge order after the other reviews, so do not rebase yet.

When these four are done, I will approve.
