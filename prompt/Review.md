Hi, thanks for the deck. It's a good start, and I like that every point is clearly marked as draft.

Since the data product team isn't involved for now, we go ahead with our own assumptions. Neha plays the BSA role for this. So to close ASKTD-70:

1. Go through the 12 points with Neha. For each point, write our assumption in the md file, mark it as "assumption", and add who agreed it and the date. Your deck works well for that walkthrough.

2. For every point we can't answer yet, write who owes the answer and by when.

3. Point 8: please add what we already know from ASKTD-95, where the Data Compass copy (snapshot of 27 Oct) sits in the data lake. Also add the Data Compass Excel export we use for the ASKTD-73 import. Right now the slide only points to the old Excel file from the old model.

4. Point 3: in the 23 Nov meeting we heard that Accounts to Transactions is many-to-many. On the dev copy the account key is unique in Accounts, but there is only one date there, so the data can't tell us. Please write our assumption and the reason, so we can check it on the DAC copy later.

5. Points 5 to 7: please add the values you actually see, with counts: the status codes, how many amounts are positive or negative, the currency values, and the columns that look like a balance. Our assumptions should start from what the data shows.

6. Point 10: first I see the demo inside the team, and after that my manager sees it. Mark the use-case part as open for now.

One thing I'm worried about: the three dev tables don't line up. Accounts is a temporary mapping with STA accounts only, all on 30 March. Fees are all on 12 March. Only 19 accounts match across the tables. So any question that joins the tables returns almost nothing on this copy. This also matters for our 10 questions: a reference query with a join can't be checked here. Please write this in the contract as a known limit. We'll need the DAC copy for join checks.

About Jira: the story asks for the md file in the repo, merged through a PR. Please put the PR link on the Jira story. The deck is fine for the walkthrough with Neha, but the answers should go into the md file.
