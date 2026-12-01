Read-only: facts from the code for four decisions on the decision records of ASKTD-77. This is a question about the code, not a stage of the Story workflow: no slash command, no gate, no log entry, no commit.

Limits
- Change nothing: no file, no setting, no commit, no branch switch. The only network use is one git fetch of the head of pull request 23. Other chats work in other worktrees; leave them alone.
- Never open, view, search, list or print an environment file, with any tool or command.
- Read the runtime code from the default branch of origin as last fetched, and the Registry code from the head of pull request 23. Use git show and git grep on those two commits, so that the checked-out branch does not matter. Name both commits in your first line.
- Answer from the code, with the file and line for each statement. Where the code does not show something, write "not in the code". Give no recommendation.
- Keep to the line limit of each part.

A. SemanticQueryPlan (at most 16 lines)
1. Where it is defined, and each of its fields with its type, one line each.
2. Who creates a value of it, and who reads it. Is the SQL of a plan generated from its fields, or written by one function for each plan?
3. The path of one question that source_balance_mom_change answers, from the question to the SQL, in at most 6 steps, with the class or function of each step.

B. The other shapes (at most 12 lines)
4. GovernedSemanticPlan, ApprovedRecipe and a Builder manifest: for each, where it is defined, what it is for in one line, and the fields it has that SemanticQueryPlan does not have.
5. The Recipe revision that pull request 23 stores: its fields, one line each. The Builders that exist there, and what each builds.

C. Fit (at most 20 lines)
6. For each of these parts of a stored Recipe plan, say whether SemanticQueryPlan has a field that can hold it: yes, partly or no, with the field. The parts: data product; base dataset; measures with their aggregation; allowed dimensions; allowed filters; time rule; method; parameters with allowed values.
7. For each of these seven shapes, say whether a value of SemanticQueryPlan can express it today, and name one existing plan as the example, or "none". The shapes: total; breakdown; filtered total; top-N; share of total; latest against previous snapshot; trend over snapshots.
8. If one generic function had to build the SQL for all seven shapes: what it would need as input that SemanticQueryPlan does not hold today, in at most 5 lines.

D. The Registry as pull request 23 builds it (at most 16 lines)
9. Its tables, one line each: the name, and what one row is. Say in which of them a dataset, a field, a relationship, a Metric revision and a Recipe revision is stored.
10. What one publication writes, and whether it covers the whole Registry or one record. What a canonical version is and what a capture is, one line each.
11. Whether a dataset record or a field record has a place for these three: what one row of the dataset means; the column that holds the snapshot date; the valid values of a coded column with their meaning. Where the application reads these facts today.
12. What a Metric revision holds, and whether any code executes a Metric.

E. A Recipe at run time (at most 10 lines)
13. The states of a Recipe revision in pull request 23, and the step that moves it into each.
14. What runtime activation is in the code: the function, endpoint or table that makes a published Recipe revision available to the Chat, or "not in the code".
15. Whether the Chat reads any Registry table today, and where it takes the Recipes that it runs from.

Last line: the two commits you read.

Plain text lines, no code block, no table.
