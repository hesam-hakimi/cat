Not ready to merge yet. Thanks for the investigation. You weakened no test, and that is right. But the pull request has no fix yet. I ran both files on Windows, where they fail, and the cause is now clear: the time limits also count the start and the imports of a new process. On a busy machine the start alone can use up the limit. The queue race is not the cause: a blocking read of the queue changed nothing, because the runs failed before the queue was read.

Please add the fix to this pull request:

1. test_app_service_entrypoints.py: replace the three 20-second limits (lines 23, 65 and 103) with one constant of 120 seconds. Without any load the slowest step already took 19.8 seconds. Under load a good run took up to 57 seconds, and a limit of 60 still failed. Write this reason in the commit.
2. code_sandbox.py (near line 45): give the start of the chart process its own limit of 60 seconds. The process reports when its imports are done, and only then the limit for the generated code starts. Do not raise the limit for the generated code in the application. If the start takes too long, return an error that says so, not the timeout of the code.
3. test_viz_code_sandbox.py: keep the strict 1-second test for slow code. With item 2 it measures only the code. A test that checks a chart and not the time may give the code 15 seconds, with the reason in the commit.
4. Add two tests that need no busy machine: a process that starts slowly still returns its chart, and slow code after a slow start still ends with the timeout of the code. Both must fail without item 2.
5. Correct the document: the cause above in place of the queue race, with these numbers. The known-failures list needs no change, because its two entries name another test file.
6. Then run the whole backend suite three times in a row and write here the commit, the machine and the three results. A failed test that passes in a second try counts as failed.
