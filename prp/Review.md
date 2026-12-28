Pull request 40 (ASKTD-82): facts on the three existing relationships and on the missing foreign keys, read only. This is a step of my review, not a Story stage. Work in the review worktree of this chat, at the head that you reviewed.

My decision: the three existing relationships become governed data in this pull request. Before I ask the author for it, I need the facts below.

Rules
- Read only. Change no code, no test, no table and no row. Run the migration command in no mode but its preview. No commit, no push, nothing to GitHub or to Jira. The only file that you write is the review file.
- Do not open, print or search any environment file (a file whose name starts with .env) in any folder, and do not list or print environment variables. The code of the application loads its settings by itself; you do not.
- From the database read the catalogue, the Registry tables, and aggregates of the tables at the ends of the three relationships. Show no row, no value and no count of business data: only the words all, most, some, few or none.
- Mark each statement verified or inferred. A mistake in a command of your own is corrected and run again, at most three times. A refusal is one line, and you go on.

Questions
1. The ends. For each of the three relationships in the hardcoded list: the two tables that it names, and the table in the database that you take for each. Is it the same object under another schema? Compare the columns that the code and the Recipes use, their types and the key. Answer same, not the same or cannot tell, with the reason.
2. The Registry. For each of those tables: is there a dataset record, with which schema and table, and are the fields of the join keys there? Name exactly which dataset, field or binding is missing for each relationship to resolve.
3. The way in. How can the missing records be added by what main or this branch already has (the metadata import, the API or a seed)? What input does it need, and does the team have it? Is any new code needed, or only data and a corrected mapping of the schema?
4. The joins. For each relationship: its keys and cardinality in the hardcoded list. Do aggregates on the database agree with the cardinality, and what share of the keys on one side has a row on the other? If a table cannot be read, say so.
5. The readers. List every place that reads relationships from a static source when the governed Registry settings are on. For each: what it is used for, whether it can read the published Registry instead, and the size of the change (small, medium or large).
6. The foreign keys. Part 2 found all 8 expected foreign keys of the relationship tables missing in the sandbox. Which script defines them, does the migration script for an existing database add them, and why are they missing? Would any row that is there now break one of them?

Add a section "Facts on the existing three" to the review file. Then show me at most 30 lines, plain text, no table: the answers 1 to 6; for each of the three relationships one line, "can be published now", "after data is added" or "needs new code", with what is missing; what is a decision for me; what was refused or failed, or the word nothing. Then stop.
