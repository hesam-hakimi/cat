Not ready yet, but close. Thank you: four of the five items are fixed, and the access check on the primary lane is correct and well tested.

1. Finish the checklist sentence. Add that the access script uses the same repository and audit trail as the Access Management screens. Done when the sentence says this, not only that a script was used.
Ref: P27-01, P27-14

2. Grant the four existing tables. Your fix means that 18 of the 49 built-in questions (for example Q03, Q05, Q06 and Q20) now need a grant on one of these tables: dbo.t_daily_deposit_transaction_flow, dbo.t_daily_deposit_balance_by_segment, dbo.t_daily_account_origination_and_attrition and dbo.v_dlv_dep_agmt_clr. Check the Access Management screens in the development sandbox. Where a grant is missing, create the entity and the grant the same way you did for the three Deposits tables, for the groups that use the Chat today, and add this step to the checklist. Done when all four tables are granted and Q03, Q05, Q06 and Q20 answer in the sandbox as before.
Ref: P27-11, P27-16

3. Rebase on main. PR 23 and PR 31 are merged. Your branch merges cleanly, but rebase it when you push the two fixes, so that CI runs on the current code. Then tell me, and I will merge it.
