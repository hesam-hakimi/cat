Pull request 41 (ASKTD-84), the same chat in the development sandbox: facts on the failed comparison of the last run. This run changes nothing and does not run the test again.

If my texts and your answers to them are not in this chat, stop and tell me in one line.

Rules
- Change nothing: no file, no branch, no commit, no fetch, nothing in the database, no second run of the test and no script of the repository.
- Do not open, print or search any environment file (a file whose name starts with .env) in any folder, and do not list or print environment variables. The code of the application loads such a file by itself; you do not.
- One read of the database is allowed, R4: the statement of the pilot and the statement that the plan builds, each once, on the demo data, by the code by which the test builds and runs them, from the same plan held in memory. Nothing is saved in the Registry for it. If the statement of the plan cannot be built without a save, leave R4 out and say so.
- Show no value of the data: no amount, no percentage, no number of accounts and no date. Compare the values inside your command and print only what fact 2 asks for.
- The other rules of my first text stand. A mistake in a command that you wrote yourself, before a statement is sent, is corrected and the command run again, at most three times.

Facts
1. The comparison. What the test compares for each of the four values (the objects, their text or a rounded form), and whether two equal numbers with a different number of digits after the point fail it.
2. R4. How many rows each statement returned. Then for each of current, previous, change and percentage, on the row that the test compares: for each statement the type in the program, and the precision and the scale that the driver reports for the column; whether the two are equal as numbers, yes or no; and if not, at which digit after the point they first differ, or that they differ before the point, and whether they are equal after rounding to two digits after the point.
3. The two statements. For each of the four values: the aggregate, each cast and each rounding in the statement of the pilot and in the statement of the plan. Say where the type of the result of the plan is decided: in the plan, in the generic shape, or by the source column alone.
4. The cause, in one or two lines, marked as verified or inferred.
5. Ways to close it, one line each, with what it changes and what it costs: in the plan of the pilot; in the generic shape; in the comparison of the test. For each, say whether the plan then returns what the pilot returns, in number and in type. Recommend nothing.
6. The cleanup. The Recipe rows of the last run were written and removed again, by the numbers of R1 and R2: confirm it from the code and the output.

Answer in at most 22 lines, plain text, no table and no code block, numbered as the facts. Then stop.
