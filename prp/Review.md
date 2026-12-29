Not ready to merge yet. Thanks for the page. The direction is right: Recipe first, a person approves, no customer rows. But please do not build any of the eight work packages. First run the trial of this Story. Its result decides if we build the graph.

### Now: the trial, two working days

1. Download the Confluence page "Deposits Domain US Consumer Data Products (Accounts & Transactions)" (main page), its child page "Deposit Data Products Data Flow" (data flow page), and their attached or linked files, such as the data mapping document. Leave out source code, the list of entities and columns (that goes to the Registry), and any file with customer rows. If you cannot open one, tell me the same day.
2. Convert all of it to text once, for both indexes. Pictures are not read, so type the two tables of account status codes on the data flow page as text. Do not put the questions below in the input folder, or both searches will find the answers in them.
3. Build two indexes in the development sandbox only, with the same chunks and the models of the sandbox: GraphRAG and plain vector search. GraphRAG has both searches built in (local and basic), so you need no ChromaDB, DuckDB or NetworkX code.
   - Settings: chunks of 300 tokens with an overlap of 50, max_context_tokens 3000 for both searches, and k 8 for basic search. With the defaults each search can read both pages completely, so you would see no difference.
   - Run prompt-tune before the build, because by default GraphRAG looks only for organizations, persons, places and events. Give it the same chunk size and overlap on the command line; it does not take them from the settings file.
4. Use a separate folder with its own Python environment and pinned versions. Do not change the application or its dependency files. Do not commit documents, indexes or keys.
5. Ask both searches the ten questions below. Record for each: the answer (right, partly right or wrong), whether the right passage was found, whether unrelated text came with it, and the number of model calls. The query command prints only the answer. Call run_local_search and run_basic_search (graphrag.cli.query) from Python; they also return the text that was found, as "sources".
6. Build each index in its own run. Record the build time, the model calls, and what a refresh needs when one document changes. Test it with a changed file that keeps its name: the update command of GraphRAG 3.3.0 does not notice it.
7. Add a one-page result to this pull request, with the settings, a recommendation and its limits, and update decision record 0017.
8. Say in the banner of your page that nothing in it is approved yet.

### After the trial: write the design again from its result, with these rules

9. No agent writes Builder code or a new Metric. The agent fills a plan for our one generic builder (ASKTD-84). A question that does not fit it stays on the fallback SQL, as today.
10. Tables, columns and joins come only from the Registry, and a join only from a confirmed relationship (record 0016). The graph only explains terms and how a figure is calculated.
11. The user sees that an answer comes from the fallback and says if it is OK. Only then save the Recipe as submitted. A person approves it.
12. Use our LangGraph fallback flow and model gateway (record 0017), and the query engine of GraphRAG instead of our own code.

### The ten questions

They replace the BSA questions of the Story, because this is only a trial. On the data flow page, the first status table is for checking and the second for savings. If another file differs from an answer here, write it in the result.

| # | Question | Right answer | Passage |
|---|---|---|---|
| 1 | What does account status 02 mean for a savings account? | Dormant. "No Checking Activity" is wrong; that is the checking code. | Data flow page, second status table; main page, Data Sources, for which system is savings |
| 2 | Which account status codes mean Frozen, for checking and for savings? | 01 for checking; 07 and 08 for savings. | Data flow page, both status tables |
| 3 | What happens when a transaction comes in on a dormant checking account? | It is posted, and the status goes back to 00, Normal. | Data flow page, first status table, code 06 |
| 4 | What does account status 09 mean for a savings account? | There is no such code; the savings codes end at 08. "Credits only" is wrong; that is the checking code. | Data flow page, both status tables |
| 5 | Can a transaction amount be zero or negative? | No. The quality rule asks for an amount above 0. | Main page, Data Quality & Validation, "Range/Domain" |
| 6 | It is Tuesday, 5:00 AM EST. Should today's accounts and transactions be loaded already? | Accounts yes, by 4:00 AM. Transactions not yet, by 6:30 AM. | Main page, "Orchestration and ETC details" |
| 7 | Can I compare this year's transactions with those of 2019? | No. The data starts in May 2020. The 7 years on the page are a requirement. | Main page, Data Sources, "Historical Requirements" and "Data Availability" |
| 8 | Which roles have access to the data, and on which platforms? | Data analysts, data scientists, the compliance team and application services. On Databricks with Unity Catalog, and on Synapse. | Main page, Access & Permissions; data flow page, "Addressable, natively accessible, and secure" |
| 9 | What does the fraud team use this data for? | Check fraud scoring, scoring alerts, fraud business reporting and data modeling. | Main page, "Primary users and how they use it", four rows in two places |
| 10 | Why were these data products built? | Each business line prepared the deposit data by its own rules. This caused duplicate data and extra cost. The products give one trusted source. | Main page, "Why was it built?" and "Business problems it solves" |
