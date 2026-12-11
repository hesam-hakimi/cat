# Draft gold cases for the Deposits use cases (Story ASKTD-71).
# Owner: the BSA. The data engineer checks every reference SQL on the manual copy.
#
# Rules for every case
# - status is "draft". Nobody marks a case "verified" here; ASKTD-89 does that later.
# - No result values and no customer-level rows in this file.
# - reference_sql is one read-only SELECT in T-SQL. It returns totals only, never one
#   row per customer. No DECLARE, SET or THROW: write the dates into the query.
# - The dates must exist in the manual copy, and the query must run there.
# - A balance "at a date" uses one snapshot date for all accounts, unless the BSA and
#   the data engineer agree on another rule and write it into the data contract.
# - Every code or filter that a query uses is listed in to_confirm and in
#   docs/deposits/use-cases.md, under "Joins and codes the cases need".
# - If the benchmark harness of ASKTD-75 already reads other field names, keep its
#   names; the content stays the same.
#
# shape: total, breakdown, filtered total, top-N, share of total,
#        latest versus previous snapshot, or trend over a period
# expected_behaviour: answer, clarify (the question is unclear and the application
#        should ask back) or decline (the data cannot answer it)
#
# The three cases below are examples with made-up table, column and code names.
# Replace them with the real cases.

cases:
  - id: DEP-001
    use_case: UC-01
    source: EARS
    question: "What was the total deposit balance by branch at the end of last month?"
    paraphrase: "Show me last month-end deposits for each branch."
    shape: breakdown
    expected_behaviour: answer
    measure: "Sum of the current balance"
    grouping: "Branch"
    filters: "Retail accounts only, codes as agreed in the data contract"
    time_rule: "One snapshot date for all accounts: the latest on or before the last day of last month"
    tables_and_joins: "Accounts only, no join"
    reference_sql: |
      SELECT a.branch, SUM(a.balance) AS total_balance
      FROM accounts AS a
      WHERE a.snapshot_date = (
          SELECT MAX(s.snapshot_date) FROM accounts AS s
          WHERE s.snapshot_date <= '2026-03-31')
        AND a.product_code IN ('A1', 'A2')
      GROUP BY a.branch;
    to_confirm:
      - "Which product codes mark a retail account"
      - "Whether a closed account still appears in later snapshots"
    status: draft
    copy_date: ""      # filled in by ASKTD-89
    verified_how: ""   # filled in by ASKTD-89: a person of the data product team, or the EARS figure
    verified_by: ""    # filled in by ASKTD-89

  - id: DEP-002
    use_case: none
    source: EARS
    question: "How are deposits doing?"
    paraphrase: "Give me the deposits picture."
    shape: total
    expected_behaviour: clarify
    measure: ""
    grouping: ""
    filters: ""
    time_rule: ""
    tables_and_joins: ""
    reference_sql: ""
    to_confirm: []
    status: draft
    copy_date: ""
    verified_how: ""
    verified_by: ""

  - id: DEP-003
    use_case: UC-02
    source: EARS
    question: "How did our deposit growth compare with the market last quarter?"
    paraphrase: "Are we growing faster than the market?"
    shape: trend over a period
    expected_behaviour: decline
    measure: ""
    grouping: ""
    filters: ""
    time_rule: ""
    tables_and_joins: "Needs market totals, which are not in the Deposits tables"
    reference_sql: ""
    to_confirm: []
    status: draft
    copy_date: ""
    verified_how: ""
    verified_by: ""
