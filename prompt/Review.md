AskTD retro — Sprint 2 items explained
Dec 9, 2026 · @hesam
How to read this sheet
Each Sprint 2 item below has three lines: what it is, why we need it, and what has to happen next.
The goal is a Deposits demo on SpruceX by the end of January 2027. AskTD answers the demo questions on the DAC copy of the real data, through a Recipe where one exists and the fallback lane otherwise. A scorecard shows each answer against a checked reference.
Work the demo depends on is due by 18 December, so January stays free for rehearsal and fixes. Status lines are as of this morning; correct them in the meeting.
The same sheet in Persian: فارسی
Sprint 1 in short
Sprint 1 closed eight items, mostly Registry and platform work. Five of its seven demo-path items carry over to Sprint 2.
Item
What it delivered
Pull request
ASKTD-27
Registry and Recipe workspace, first part
23
ASKTD-74
Deposits visible to the application
27
ASKTD-77
Four decision records, 0014 to 0017
31
ASKTD-95
Analysis of the Data Compass tables and export

ASKTD-99
Mock identity only in development
25
ASKTD-101
Backend dependency versions pinned
28
ASKTD-104
SQLite removed from the application
29
ASKTD-106
Registry, second part: one Registry group, CORS behind a flag, tests. The rest of the access-check tests follow in a small pull request before the catalogue is switched on.
34
Four open items are not in Sprint 2; confirm their status in the meeting:
• ASKTD-79, Story workflow for Copilot agents: on main since 8 December (pull request 33). The Story stays open until the second pilot.
• ASKTD-80, Q1 commitment and asks: ASKTD-90 builds on it.
• ASKTD-96, Data Compass queries: pull request 36 needs three small fixes, then it merges.
• ASKTD-97, dataset binding in the access check: a Must that waits for ASKTD-73.
Demo questions and proof
These four items decide what the demo shows and how we prove each answer is right.
ASKTD-71 · Demo scope and draft gold cases
• What: The demo questions as draft cases in benchmark/deposits/gold.yaml. Each has a reference SQL on the three Deposits tables and a link to an EARS use case.
• Why: Everything after it builds on these questions: the Recipes, the scorecard and the verification.
• To do: Load the team's ten questions as draft cases, and run each reference SQL once on the manual copy, aggregates only. Tie each question to one of the four EARS use cases, or mark it "not from EARS". Such questions join the demo only if senior management agrees. Add one ambiguous question and one the data cannot answer, and list the joins and codes used, for ASKTD-70.
ASKTD-70 · Confirm the Deposits data contract
• What: One page on Accounts, Accounts Fees and Transactions: what one row means, the key and the dates, how the tables join, and what coded values mean.
• Why: Data Compass gives names and descriptions, not joins or code meanings. Without the contract, Recipes and reference SQL rest on guesses.
• To do: Start with the joins and codes that the ten questions use. Back the two joins, Accounts–Transactions and Accounts–Accounts Fees, with counts. Take the open points to the data product team, each with an owner and a date. Point 8, where the Data Compass metadata sits, is answered on ASKTD-95; copy it here.
ASKTD-75 · Benchmark harness and baseline scorecard
• What: One command that runs every benchmark question through AskTD, compares each answer with its reference and writes a scorecard.
• Why: Progress becomes a number we track each sprint, and the scorecard is the evidence we show at the demo.
• To do: Finish the harness started on 27 November, on the demo data first. Then run it on the ten draft cases for a first baseline in the development sandbox. Report draft and verified cases apart, and write no result rows to disk.
ASKTD-89 · Verify the gold cases on the DAC copy
• What: For each demo question, a person outside the team confirms the reference on the real data in SpruceX.
• Why: We show only answers we can prove. The EARS material has no figures, so a person has to confirm each reference.
• To do: Name the verifier in the data product team now. Prepare one review sheet per case. Run the references on the DAC copy once ASKTD-72 has landed it.
Real data in SpruceX
The demo runs in SpruceX on a copy of the real data; these three items get the data and the application there.
ASKTD-72 · Bring the Deposits data product into SpruceX through DAC
• What: The three Deposits tables copied into SpruceX through a DAC request, with a short note on the copy.
• Why: The demo uses the real data product, and nothing from that copy leaves SpruceX.
• To do: Close the open DAC issue with the Data Compass team; it needs an owner and a date. Then query all three tables in SpruceX and write the note: where the copy lands, how a refresh works, which columns are masked or left out. Agree a refresh date before the demo.
ASKTD-81 · Run the application in SpruceX on the DAC copy
• What: The application runs in SpruceX and answers one Deposits question from the DAC copy. A user without access is refused, and the harness runs there too.
• Why: The demo should be a rehearsed run on real data, not a first attempt. It is the biggest unknown on the demo path.
• To do: Write the SpruceX record and its list of gaps now: model access, search service, application database, deployment and settings, such as the read from Synapse. Do the full run once ASKTD-72 has landed the copy. Every gap the team cannot close goes to the lead as an ask.
ASKTD-90 · Follow up the asks and record the decision on dedicated environments
• What: A weekly status of the asks to leadership, and the decision on dedicated dev and prod environments, written down.
• Why: The team needs to know before the break whether Q1 is a demo only or also onboards business users.
• To do: Confirm the status of ASKTD-80, the Q1 statement this builds on. Each week, one dated line per ask: answered, late or escalated. Record the decision with who made it and when.
Registry and metadata
The Registry is the catalogue AskTD trusts; these items fill it from Data Compass and the database, and add relationships.
ASKTD-73 · Metadata sync v1: Data Compass and the physical schema into the Registry
• What: One repeatable import that loads the Deposits tables and columns into the Registry, from the Data Compass Excel export and from the database. It has a preview and a difference report.
• Why: The Registry must match the real tables, and nobody types 150 columns by hand. ASKTD-82, ASKTD-97 and later work wait for it.
• To do: Pull request 35 has six open items after its second re-check on 8 December. Then a third re-check, and the merge.
    1.  A binding per table and environment: the schema where each table sits. A table without a binding stops the import.
    2.  Never replace a description a person wrote; add the dataset description and the business term.
    3.  Load the sixth classification column, Data Treatment for de-identification.
    4.  Record provenance without a person's name or e-mail address.
    5.  Stop a later import that would move an existing dataset to another source.
    6.  One run in the development sandbox, with the "Done when" points reported on the pull request.
ASKTD-82 · Create relationships as data
• What: A relationship between two datasets becomes a reviewed Registry record, made through the API or a reviewed sheet. A check counts keys on the data to test the declared cardinality.
• Why: A new join should not need a code change. The runtime joins only through relationships that are published and confirmed by a person.
• To do: Build the API, the sheet import and the validation now. Move the three existing relationships from code into data. Publish the two Deposits relationships once ASKTD-70 has confirmed the joins and ASKTD-73 has loaded the fields.
ASKTD-91 · Metadata sync v2: impact report and follow-up
• What: Each metadata change is classed as additive or breaking, with the Recipes, relationships and benchmark cases that a breaking change touches.
• Why: A new release of the data product must not break Recipes silently.
• To do: The plan puts this after the January demo, and the demo does not need it. Proposal: take it out of Sprint 2.
Recipes
A Recipe gives the same answer to the same question every time; these three items move Recipes from code into data and then build the demo Recipes.
ASKTD-83 · Let a Recipe carry its plan as data
• What: A Recipe stores its calculation as data: measures, dimensions, filters, time rule and allowed parameter values. It is saved through the Registry's one save path, or loaded from a YAML file.
• Why: A new Recipe becomes a data entry, not new code. It is the first link of the chain ASKTD-83, ASKTD-84, ASKTD-85.
• To do: Write a short plan first, based on decision records 0014 and 0015, which are newer than the Story text. A Recipe has a builder key or a plan, never both. The demo-backed Recipe source_balance_mom_change must still run. Backend and tests first, the Recipe screen last.
ASKTD-84 · Generic SQL builder for plan-based Recipes
• What: One builder that turns a Recipe plan into one read-only SELECT. It covers seven question shapes: total, breakdown, filtered total, top-N, share of total, latest versus previous snapshot, and trend.
• Why: No new function or Orchestrator branch per Recipe, and the same plan can later run on Databricks.
• To do: Start once ASKTD-83 has fixed the plan; the builder's input is decided in this Story's own plan. Known-answer test: the plan-based copy of source_balance_mom_change returns today's result. Every statement passes the SQL policy unchanged. By 18 December the lead records whether the builder carries the demo Recipes.
ASKTD-85 · Recipes for the demo use cases
• What: A Recipe for every demo question that the Deposits tables can answer, each checked against its benchmark case.
• Why: Demo answers must be the same every time and match the verified reference.
• To do: Decide the route by 18 December: plan-based if ASKTD-84 passes its known-answer test, otherwise one SQL function per Recipe. It waits for ASKTD-71 and ASKTD-89, and for ASKTD-81 for the run in SpruceX. A "candidate" Recipe is saved and verified, not yet published.
Fallback lane and documents
These two items help when no Recipe fits; the demo does not depend on them.
ASKTD-86 · Retrieval tools for the fallback lane
• What: Tools the agent picks from when no Recipe fits: a Registry lookup and verified question-and-SQL examples. A check rejects SQL that names a table or column missing from the Registry.
• Why: Less common questions should not be dead ends.
• To do: It waits for ASKTD-73, ASKTD-75 and verified cases from ASKTD-89. Proposal: take it out of Sprint 2 and decide after the baseline scorecard.
ASKTD-88 · GraphRAG trial on business documents
• What: A two-day trial that compares GraphRAG with plain vector search on our business documents.
• Why: To choose the technique for the documents tool on evidence.
• To do: Keep it only if the documents are in hand as files: the Confluence page, the STTM files and the documents on business terms. Otherwise take it out of Sprint 2.
Databricks and connections
Deposits data is moving from Synapse to Databricks; these items prove the application can read from it, and govern how it connects.
ASKTD-76 · Databricks connector spike
• What: A time-boxed test: can the application run one aggregate query on Databricks through its adapter and the SQL policy?
• Why: We learn the effort and the blockers early, while the data moves.
• To do: The network path from the development sandbox is open. The workspace has clusters only, with no SQL warehouse and no Unity Catalog, so the spike uses a cluster. Next: an identity the workspace accepts (ASKTD-110), then one query through the adapter.
ASKTD-110 · Databricks connection check reports "Denied"
• What: Find why the Databricks check says "Denied", and fix it or write down the fix.
• Why: The network is open, so the refusal most likely comes from the identity, not from the connection.
• To do: The managed identity of the sandbox machine is not registered in the workspace. The platform team has to add it and give it access to the cluster. Meanwhile a test with a user sign-in checks the rest of the path.
ASKTD-87 · Databricks read path for one Deposits question
• What: One Deposits Recipe answered from Databricks and compared with the SQL Server result.
• Why: AskTD has to keep working as the data leaves Synapse.
• To do: It waits for a working ASKTD-76 and for the builder of ASKTD-84. It is Stretch unless the DAC copy lands in Databricks. Proposal: take it out of Sprint 2.
ASKTD-20 · Connections
• What: Saved connection profiles for each source, with a check and a lifecycle, and no secret stored.
• Why: The application needs one governed place that says which server and identity each source uses.
• To do: Pull request 30 waits for its author: the nine review items of 2 December, then a rebase on main, rebuilt frontend files and new lock files. By the decision of 2 December it merges last. The dataset binding returns in a second pull request that reads schema and table from the Registry.
Earlier work to settle
One piece of work from before the delivery plan still needs a decision.
ASKTD-78 · Locate the Task 2 work and decide what happens to it
• What: Find the earlier Task 2 work, which may exist only on one machine, and decide: finish it, redo it or drop it.
• Why: So it is closed on purpose and not lost. Its scope stays separate and paused.
• To do: Find who did it, and push it to a branch if it is only local. Record the decision on the planning Story.
Points to decide in the meeting
Sprint 2 holds 20 items for about eight working days to 18 December, when the demo work is due; these points need a decision.
• Size: Proposal: take ASKTD-91, ASKTD-87 and ASKTD-86 out of Sprint 2, and keep ASKTD-88 only if the documents are in hand.
• Verifier: Name the person in the data product team who confirms the references for ASKTD-89.
• Outside asks: An owner and a date for each: the DAC issue, the environments decision, the verifier and the identity request to the platform team.
• Estimates and owners: Points for ASKTD-82 to ASKTD-91, and owners for ASKTD-85 to ASKTD-91.
• Sprint 3 dates: Jira shows 9 to 22 December; the plan assumes 4 to 15 January.
• Status: ASKTD-79, ASKTD-80, ASKTD-96 and ASKTD-97, which are outside the sprint.
