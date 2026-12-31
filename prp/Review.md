ASKTD-113, re-check of pull request 50 on my own Windows machine, after the author's fix: show under the same load as in step 2 that the two test files no longer fail, and answer one question on the new start limit of the chart process.

This is a step of my review, not a Story stage: no slash command, no gate and no entry in a record.

Before anything else
Find the family of the operating system of the machine where your terminal runs. If it is not Windows, stop, run nothing more and tell me in one line.

Rules
- Every folder and worktree that exists now holds work of its own. Change nothing in them, and remove or prune no worktree. The one exception is the worktree of step 2, whose folder name ends in -asktd113-cause.
- The only changes allowed: the fetch; in that worktree the move to the new head, your own script and probe in an ignored folder, and the trial of check 3, put back at once; and the two files of the report. No commit, no push, no new branch, and nothing to GitHub or Jira.
- Nothing connects to a database or calls a model, and you do not start the application yourself; what the tests start on their own is fine.
- Do not open, print or search any environment file (a file whose name starts with .env) in any folder, and do not list or print environment variables. The same holds for a settings file of a package manager.
- In everything you write: roles, not names of persons. No host, server, URL, e-mail address, user id, token or folder outside the repository, also not inside an error text that you quote.
- Never bypass a hook. If a command or a hook refuses, try no other route: say in one line what was refused and what it leaves open, and go on. A mistake in a command of your own is no refusal: correct it, at most three times.
- One test run at a time; only your busy processes run beside it, and each of them also ends by itself after a fixed time. End only processes that you started, each with its whole process tree, as the python of a virtual environment is only a launcher here. Leave none running, and use no subagents.
- Count failed tests, not exit codes: a note of the coverage plugin about its threshold is no failure.
- After 90 minutes in all, end the checks and write the report with what you have.

What is known
- Step 2, at the head that begins b6fff7c, with four busy processes on four processors: each of three rounds had failures. The report is asktd113-cause.md in the folder asktd-reviews.
- I have read the change on the page. The three 20-second limits of test_app_service_entrypoints.py are one constant of 120 seconds. In code_sandbox.py the wait for the ready signal is 60 seconds; it was the code limit plus 10. Two chart tests give the code 15 seconds, the slow-code test keeps 1 second, and two new tests use stand-ins for the process and the queue. The document names the right cause. A version line in a deployment file also changed; it may stay.

Work
Fetch the head of pull request 50 and main into references of your own, with an empty --refmap, so that no remote branch of this clone moves. The head should begin 02e3c1f; if it does not, say in one line what changed since. If the worktree of step 2 has a changed tracked file, stop and tell me; else move it to the head. Use the environment of step 2, if the requirement files did not change. The application has to be imported from the files of this worktree.

Check, and mark each statement verified or inferred
1. The change. Does it hold anything that my list above does not name? Does the message of a commit give the reason for each raised limit? Does main merge without a conflict, by a merge that touches no working copy?
2. A chart process that dies during its start. Read the code: is the ready signal also sent when an import fails, or when the process ends before it is ready? Then a probe: let the process end at once without the signal, call run_viz_code with a code limit of 5 seconds, and measure how long the caller waits and what it gets, once with the old code_sandbox.py and once with the new one. Then read the callers in the application: how often can one question of a user call run_viz_code, and does a shorter limit stand above it?
3. The new tests. With code_sandbox.py as it is at main, do both new tests fail? Put the file back at once.
4. The same load as in step 2: the script of step 2, or the same again if it is gone. It binds itself and all that it starts to four processors, lets a child process confirm that, and starts four busy processes there. It runs the two files, each round in a new process, until at least three complete rounds and 15 minutes are reached. Then two rounds with twelve busy processes. A round of more than 8 minutes hangs: end it and count it as failed.
5. The full suite once beside four busy processes, without a retry. Run each failed test once more alone and say so; that does not turn the run into a passed one.
Keep of each failure in the two files the test, the error text and the time against the limit.

Report
Add a section "Re-check" at the end of asktd113-cause.md: the date, the heads, the answer to each check and the error texts.
Write asktd113-comment-recheck.md beside it, a draft that I can post on pull request 50. First person, to the author, short sentences and plain words, no salutation, nothing about the review beyond the runs on Windows and their load. First line: "Ready to merge" or "Ready to merge after these points". Then one line on what is right. Then, only for what is open, a numbered list:
- Always: the description of the pull request still tells the old state (the queue race as the cause, no code changed, one document added). It has to name the cause, the changed files, the tested commit and the three runs of now.
- If check 2 shows that a dead process makes the caller wait the full 60 seconds: the wait ends as soon as the process is dead, a living process keeps its 60 seconds, and a test without a busy machine shows it.
- A failure of the two files in the rounds with four busy processes or in the full suite, with its cause.
A failure only with twelve busy processes is a question for me and not for the author. At most 14 lines.

On screen, at most 22 lines, plain text, no table: the head and main; check 1; check 2 in three lines (the signal, the waits old and new, the callers); check 3; check 4, one line for each round; check 5, with each failure; the points of the comment, one line each; git status --short of the worktree; what was refused, or the word nothing; and one verdict, "Safe to merge", "Safe to merge after the points" or "Do not merge yet", with the reason. Then stop. The worktree stays.
