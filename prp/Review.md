Pull request 41 (ASKTD-84), the same chat in the development sandbox: finish what part 1 left open, check that the test can remove what it writes, and then run it once.

If my text of part 1 and your answer to it are not in this chat, stop and tell me in one line.

The rules of my text above stand, with these changes.
- A mistake in a command that you wrote yourself, such as a syntax error, is no stop: correct it and run it again, at most three times for one command. This does not hold for the test: it runs once.
- Do not open, print or search any environment file (a file whose name starts with .env) in any folder, and do not list or print environment variables. The code of the application loads such a file by itself; you do not.
- Two reads of the database are allowed beside the test, R1 and R2 below. They connect by the code by which the test connects, read permissions and numbers of rows only, show no row of a table, and print no setting and no token. Nothing else connects to the database, and nothing but the test writes to it.

Steps, in this order
1. What part 1 left open: git status --short of the worktree of the review, and the count of entries of git status --short in the folder of this chat.
2. Let the test runner collect that one test file without running a test: the count, or the kind of the error.
3. From the code and the scripts of the repository, without a run: each kind of row that the test writes, and for each whether the cleanup deletes it; whether the cleanup also runs after a failed comparison; what stays in the database if the process ends between the write and the cleanup; and whether a script puts a trigger on a table that the test writes, or takes the right to delete its rows away from the application.
4. R1, before the run. Connect the way the test does. If the connection cannot be built or fails, name the setting that is missing or give the kind of the error, say from the code where a run takes that setting from, and stop. Then, for each table that the test writes: whether the connected identity may insert into it and delete from it, and its number of rows.
5. The run. If step 2 collected the test, step 3 found a delete for every kind of row and no such trigger, and R1 found insert and delete allowed on every such table, then this text is my word for part 2: run the test as part 2 of my text says, with the command that you gave. If one of them does not hold, do not run: say which, and stop.
6. R2, after the run, whatever its result: the number of rows of each of those tables again. If a number differs from R1, change nothing in the database: say which kind of row is left.

Then show me, in at most 24 lines, plain text, no table and no code block: steps 1 to 4, each with its facts, the tables named by what they hold and not by their names; the lines that part 2 asks for; the numbers of R1 and of R2 side by side on one line; and what was refused or failed, or the word nothing. The worktree and its environment stay.
