Ready to merge after these three points. The fix works. On Windows, where every round failed before, both files now pass: nine rounds under the same load, two rounds under three times that load, and one full run beside the load.

1. code_sandbox.py: a chart process that dies during its start, for example on a failed import, never sends the ready signal. The caller then waits the full 60 seconds; before this change it was 15. This comes from the limit that I asked for. Please wait in short steps: stop when the signal comes or when the process is dead, and then read the queue as today. A living process keeps its 60 seconds. Add a test for a process that dies before the signal; it must fail with the code of now. Your two new tests expect one single wait of 60 seconds. Change that part, but keep what they show.
2. The commits do not give the reason for the 60 and the 15 seconds. Write it in the message of the new commit: the start and the imports took longer than the old limit on a busy machine, and drawing a sound chart took more than 5 seconds. Do not rewrite the old commits.
3. The description of the pull request still tells the old state: the queue race as the cause, no code changed, one document added. Bring it up to date: the cause, the changed files, the new commit, and one full run of the backend suite at that commit.

Tell me here when it is pushed, with the commit.
