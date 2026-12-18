Thanks for the answers. To close this Story, please do the following:

1. Move the answers into the contract file, docs/deposits/data-contract.md, in one pull request of this Story that changes only that file. Put the link here.
2. Point 1: write this plainly, or correct it: the tables keep history by the as-of date; the key of each table is its id together with the as-of date; the latest state is the rows of the latest as-of date.
3. Point 2: list the date columns with the meaning of each, and say how much history is kept. Say which copy the numbers come from: points 1 and 2 name two different ones.
4. Point 3: say whether the as-of date is part of each join. Give the shape of accounts to account fees. Give the counts behind both joins. Say whether the statement of the 23 November meeting, that accounts to transactions is many-to-many, is right or wrong, and why.
5. Point 4: name the column of the accounts table that tells the two source systems apart, or say that the table holds accounts of one system only.
6. Point 5: add the count for each status value, and say which values mean active, closed and charged-off. Say what a normal open account holds in that column.
7. Point 6: list the status values with their counts and say which ones count. Say whether an amount can be negative. Name the currency column and its values.
8. Point 7: add the rule for the balance: it can be summed across accounts on one as-of date, not across dates.
9. Point 8: the link is the address of an "access denied" page. Write where the three sources are, and which one wins when they differ.
