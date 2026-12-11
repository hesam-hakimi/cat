Hi ,

Thanks again for the EARS use cases. To make the next step easier, I've attached two templates, one for each file that ASKTD-71 needs:

1. use-cases-template.md becomes docs/deposits/use-cases.md: one row per use case, saying whether our three Deposits tables can answer it (A), it needs other data (B), or it needs a meaning we don't have yet (C), and why.
2. gold-template.yaml becomes benchmark/deposits/gold.yaml: for each use case we can answer, one or two questions written the way a business user would ask them, a second way to ask the same thing, and the reference SQL. Plus one vague question (the app should ask back) and one question our data can't answer.

Both templates have examples you can follow. You don't need to write any SQL yourself.

Please go through it with :
- You: the use cases, the questions in business words, and whether each one is A, B or C.
- Sarath: the SQL. He checks that each query runs on our manual copy, uses dates that exist there, takes balances from one snapshot date, and returns totals only, never one row per customer.
- Together: every code or filter a query uses (for example what counts as a "retail" account). Write it down as an assumption with the date you agreed it, and Sarath adds it to the data contract.

Copilot can fill most of both files from your query packs with the prompt in the Story, so Sarath can run it with you to start. When the two files are ready, Sarath can put them in the repo through a pull request, and I'll review it.

One question: which of the five files is the AI2 use case? It goes in as "not from EARS".

Thanks!
