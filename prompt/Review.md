**Verdict: not ready to merge yet.** Five changes below, then I will approve.

Thanks for the careful work. The data contract and the checklist are clear, and the Chat answers the existing questions exactly as before.

**Before merge**

1. **Keep this PR to the fallback lane's metadata**
   - Now: besides the fallback-lane metadata, the PR adds 217 field rows, 3 table rows and 3 intents as draft Registry records in the seed files (`rrdw_meta_data.xlsx`, `field.json`, `table.json`, `intent_registry.json`). The seed becomes 7 datasets / 416 fields / 0 relationships. That breaks the Registry importer of PR 23, which accepts exactly 4 / 199 / 0, and these records carry the source schemas.
   - Needed: take the draft Registry records out, together with the intents that only register them and the test expectations that changed with them. Deposits enters the Registry later, through the metadata import of ASKTD-73. If the Chat needs one of the intents, keep it and say why in the checklist. Also say in the checklist that `data/metadata/json/` is the Registry seed, and that the fallback lane reads Deposits from `deposits_dev_meta_data.xlsx` through the search index.
   - Done when: the seed is back to main's 4 datasets / 199 fields / 0 relationships, and the Deposits question still answers on the fallback lane.
   - Ref: P27-10, P27-04, P27-05, P27-06

2. **Check access on the main Chat path too**
   - Now: the primary ("available-data") lane builds its SQL store with no user context (`orchestrator.py` 3176-3177, `main.py` 47), and the SQL policy reports no violation when there is no context, for any table. A plain question such as "How many deposit transactions are there?" is answered there from a pre-aggregated legacy dataset, without any access check. The refusal evidence used `confirm_search_elsewhere` to force the fallback lane, so it does not cover this path. This was already on main, but I want it fixed here.
   - Needed: pass the signed-in user's access context into this lane's SQL store, so that the same table check applies as on the fallback lane. Make sure the groups that use the demo questions have access to their datasets.
   - Done when: tests show that on this lane a user with access gets the answer and a user without access is refused, with the refusal in the Audit Log; the plain phrasing, without `confirm_search_elsewhere`, is refused for a user without access; the existing demo questions still answer for a user with access; any other caller that still passes no context is listed in the gap table.
   - Ref: P27-11, P3-03

3. **Correct the personal-data column list**
   - Now: in `docs/deposits/data-contract.md`, 9 of the 13 names listed as personal data for `dbo.deposit_account` are not columns of that table, and likely ones such as `customer_number` and `tax_country_code` are missing.
   - Needed: rebuild the list from the table's actual 151 columns. In the same file, add the `sql_store.py` fix (the renamed `self.schema`) to the gap table.
   - Done when: every listed name is a real column of the table, and the gap table lists the fix.
   - Ref: P27-08, P27-02

4. **Take the schema from the setting, not from a literal**
   - Now: `scripts/build_deposits_dev_metadata.py` writes the literal "dbo" as the schema, both in its column query and in the rows that the Chat reads. It is right in the sandbox only by chance.
   - Needed: read the schema from the same setting that `sql_store.py` reads (`AZURE_SQL_SCHEMA` / `SQL_SCHEMA`), never from the metadata.
   - Done when: the script uses the value of the setting, and the checklist says so.
   - Ref: P27-07

5. **Say plainly how access was set up in the sandbox**
   - I accept the script for the development sandbox: it uses the same repository and audit trail as the Access Management screens.
   - Needed: one sentence in the checklist: in the sandbox the access was created with `configure_deposits_dev_access.py` instead of the screens; in SpruceX it is done in the screens.
   - Ref: P27-01

**Accepted as is**
- The SQL audit sink and the Audit Log change stay in this PR, as recorded in the gap table. Ref: P27-03
- Columns marked as personal data are not masked yet. That is fine in the sandbox with test data; real data waits for the masking decision in ASKTD-72. Ref: P27-09

When these five are done, I will approve.
