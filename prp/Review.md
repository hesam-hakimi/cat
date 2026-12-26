Pull request 41 (ASKTD-84), the same chat in the development sandbox: facts on why the run failed and on what the database of this place still lacks. This run changes nothing.

If my two texts and your answers to them are not in this chat, stop and tell me in one line.

Rules
- Change nothing: no file, no branch, no commit, no fetch, and nothing in the database. Do not run the test again, and run no script of the repository.
- Do not open, print or search any environment file (a file whose name starts with .env) in any folder, and do not list or print environment variables. The code of the application loads such a file by itself; you do not.
- One read of the database is allowed, R3: by the code by which the test connects, of the catalogue only (tables, columns, check constraints and the rights of the connected identity), with no row of a table, no setting and no token shown.
- The other rules of my first text stand. A mistake in a command that you wrote yourself is no stop: correct it and run it again, at most three times for one command.

Facts
1. The failure. Which statement of the test failed, and at which step: was the capture written and removed again, as the numbers of R1 and R2 suggest? What the check of readiness of the test looks at, and why it did not report this database as incomplete.
2. The scripts, by git reads at the head of pull request 41 and at the default branch of the remote as this clone holds it. Each migration script that a person applies to an existing database: its file; in one line what it changes; whether a second run changes nothing; and which guard of the main table script names it. Say which scripts both commits hold and which only the default branch holds.
3. R3. For each change of each migration script of fact 2: present or missing in the database of this place. Then every table, column or check constraint that the main table script at the head of pull request 41 defines and this database lacks. Name tables and columns by what they hold.
4. What a plan-based Recipe needs. Which of the missing changes stop the save of a plan-based Recipe, and whether anything else would stop the test once they are applied, as far as the code and R3 show.
5. Who can apply them. Whether the connected identity may alter those tables, yes or no. What the documents of the repository say on who applies a migration script in the development sandbox and how, in at most two lines.
6. The order. The scripts that this database still needs, in the order in which a person applies them, each with its file.

Answer in at most 22 lines, plain text, no table and no code block, numbered as the facts. Then stop.
