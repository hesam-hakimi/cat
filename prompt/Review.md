Verdict: ready to merge with every Registry flag off, after one small text fix.

Santosh, thanks, this is good progress. SQLite is gone from the Registry stores, the settings and scripts are in place, and with every Registry flag off the app does no SQL work at start-up and the Chat behaves exactly as on main. I accept your frontend and real SQL Server test runs; no need to post the output.

Before merge: make the PR description and the runtime guide match the code
- Now: the guide still says only one comparison manifest is supported (lines 161-162), but the code has three Builders. The description says the Registry reads only the JSON seeds; in fact the workspace reads the latest SQL snapshot, and only the importer reads the seeds. It does not mention the three Builders, and it lists the start-up check of the flag chain and the deployment settings as not done, although both are done. The documented importer dry-run command also fails when governed fields are off.
- Needed: correct these points. Keep only CORS and the Builder list in the list for the second PR, and document a dry-run command that works.
- Done when: the guide and the description say what the code does.
- Ref: P1-06

When this is done, I will approve, and we merge with every Registry flag off.

After the merge
- The second pull request (ASKTD-106), as agreed: the Registry group; removal of the source-Recipe projection with ADR 0009 and 0012; field_catalog_state from the loaded records; PUT and Idempotency-Key in CORS; the Builder list from the server only; the four screen behaviours.
- I will put the other review findings into Stories, for example conflict handling on SQL Server and the history fixes. None of them blocks this merge.
