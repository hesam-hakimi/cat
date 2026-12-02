/story-test ASKTD-77

If the line above did not load the skill story-test, load it now and follow it.

Notes from the lead for this run. Where a note differs from the skill, the note wins, and the log entry says so.

1. This Story changes documents only: four decision records and the index of their folder. Write no test and no script. The stage checks by command and by reading.

2. It is a test after a correction. The test entries of 30 Nov 2026 in the log stand for what has not changed since. Test the difference of the folder of the records from the commit of the last test, a455efe28d3b64ac2c01521de3c56c3fdd11f68c, to HEAD.

3. Checks:
   a. The seven statements that began "Decided by the lead:" at that commit are unchanged word for word. Each statement that began "Proposed:" at that commit has the same words now, apart from its label, except statement 5 of record 0016 and statement 9 of record 0017.
   b. Each statement and each item of What Is Not Decided that the correction added or changed has the words of its entry in decisions.md.
   c. No statement begins "Proposed:". No sentence of the four records calls a decided statement a proposal or a draft, leaves open what a statement decides, or contradicts a decided statement.
   d. Where a sentence refers to a statement or to an item by its number, the number points to the one that it means.
   e. Every type, table, Story and commit that a sentence added by the correction names exists, and what such a sentence says about the code holds at the commit that it names. Use git show and git grep at that commit, without a checkout, and get-story --print. Check in particular the sentence in the Context of record 0014 on typed fields against the record type of a dataset in the code: say whether that type has a place for the grain.
   f. The status line of each record, the sentence above each list of statements and the index of the folder agree: accepted, with the dates of the lead's decisions.

Before the approval question, show me: what does not hold in a to f, each with its record and line, or "all hold"; the answer on the grain; the result of the verification; and the output of the status command.
