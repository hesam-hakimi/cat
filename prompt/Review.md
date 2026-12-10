Hi, thanks for the deck. It's a good start, and I like that every point is clearly marked as draft.

Before we can close ASKTD-70, a few things are still missing:

1. Nothing is confirmed yet. The story needs the data product team to confirm each point, with the name of the person and the date. Your deck works well as the agenda for that session. Can you set it up?

2. For every point that stays open, please add who owes the answer and by when.

3. Point 8: please add what we already know from ASKTD-95, where the Data Compass copy (snapshot of 27 Oct) sits in the data lake. Also add the Data Compass Excel export we use for the ASKTD-73 import. Right now the slide only points to the old Excel file from the old model.

4. Point 3: in the 23 Nov meeting we heard that Accounts to Transactions is many-to-many. Please get this confirmed or corrected. On the dev copy the account key is unique in Accounts, but there is only one date there, so the dev copy can't answer it.

5. Points 5 to 7: please add the values you actually see, with counts: the status codes, how many amounts are positive or negative, the currency values, and the columns that look like a balance. Then the data product team only has to confirm or correct, and the session goes much faster.

One thing I'm worried about: the three dev tables don't line up. Accounts is a temporary mapping with STA accounts only, all on 30 March. Fees are all on 12 March. Only 19 accounts match across the tables. So any question that joins the tables returns almost nothing on this copy. This also matters for our 10 questions: a reference query with a join can't be checked here. Please write this in the contract as a known limit. We'll need the DAC copy for join checks.

About Jira: the story asks for the md file in the repo, merged through a PR. Please put the PR link on the Jira story. The deck is fine as material for the meeting, but the answers should go into the md file.

Thanks!
