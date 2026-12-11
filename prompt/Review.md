# Deposits use cases

Story: ASKTD-71. Status: draft. Owner: the BSA, with the data engineer.

This file lists every Deposits use case we received, says whether the three Deposits tables (Accounts, Accounts Fees, Transactions) can answer it, and points to its draft gold cases in benchmark/deposits/gold.yaml. Write in plain business words. No result values and no customer-level rows.

## How to classify a use case

- A - Deposits alone: the three Deposits tables can answer it.
- B - Needs another data product: name the missing data, for example a list of programme members, store targets or market totals.
- C - Needs a meaning we do not have yet: name the code or the join that is not confirmed. It moves to A when the data contract (ASKTD-70) settles it.

## Use cases

One row for each use case. A query pack that holds several questions can give several use cases. The rows below are examples; replace them.

| ID | Use case | Source | Class | Reason | Gold cases |
| --- | --- | --- | --- | --- | --- |
| UC-01 | Example: deposit balance by branch at a month end | EARS, pack: example pack | A | The accounts table holds the balance, the branch and the snapshot date | DEP-001 |
| UC-02 | Example: our deposit growth against the market | EARS, pack: example pack | B | Needs market totals, which are not in the Deposits tables | DEP-003 (decline) |
| UC-03 | Example: retail deposits by product | EARS, pack: example pack | C | The codes that mark a retail product are not confirmed yet | none yet |
| UC-04 | Example: a use case from outside EARS | not from EARS | A | ... | none yet |

A use case that is not from EARS is marked "not from EARS". It is demo scope only if senior management decides so.

## Joins and codes the cases need

These go into the data contract (ASKTD-70). One line each: what is needed, which cases use it, and the assumption we use until it is confirmed, with who agreed it and the date.

- Example: retail account. Used by DEP-001. Assumption: the product codes listed here. Agreed by the BSA and the data engineer on (date).
- Example: balance at a date. Used by DEP-001. Assumption: one snapshot date for all accounts, the latest one on or before the date asked. Agreed on (date).

## How the cases fit the question shapes

One paragraph: which of the seven question shapes the cases cover (total, breakdown, filtered total, top-N, share of total, latest versus previous snapshot, trend over a period), and which shapes have no case yet. The planning target is 10 to 15 question patterns (planning Story R1-A).

## Demo scope

Filled in later by ASKTD-89: only the use cases that have a verified gold case.
