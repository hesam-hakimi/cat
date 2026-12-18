Not ready yet

This pull request goes the wrong way. It merges main into the Story branch, not the Story branch into main. The 7 commits and 12 files that it shows are workflow changes that main already has. Nothing of the Story is in it, and the Story branch has no commit of its own.

Before merge

1. Put the two files of the Story on the Story branch
- docs/deposits/use-cases.md: one row for each use case, with A, B or C and the reason. The two use cases that are not from EARS are marked "not from EARS".
- benchmark/deposits/gold.yaml: for each use case that the three Deposits tables can answer, one or two questions, a second way to ask each one, and the reference SQL from the query files that are attached to the Story in Jira. Plus one vague question and one question that the data cannot answer. Every case has the status "draft".
- The two templates attached to the Story show the format. Copilot can fill most of both files with the prompt that is in the Story. The BSA writes no SQL and checks the use cases, the questions and the classes.

2. Run each reference SQL on the development copy
Each one runs there without an error: totals only, no row per customer, and dates that exist in the copy. In the description of the new pull request, say for each case that it ran, with the date of the run and no values.

3. Open a new pull request from the Story branch into main
Close this one. Put the new link on the Story in Jira, and I will review it.

Ref: P71-01
