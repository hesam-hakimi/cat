/story-implement ASKTD-77

If the line above did not load the skill story-implement, load it now and follow it.

Before anything else: say in one line which model this session runs on, as far as you can tell. If it is not of the family that the Model lines of the implement entries of 1 Dec 2026 in the log name, stop there.

This run returns ASKTD-77 to the implement stage for two sentences. The test stage of 2 Dec 2026 ended BLOCKED: its log entry names two defects in the Context of decision record 0014. Where a note below differs from the skill, the note wins, and the log entry says so. plan.md is not changed.

Notes from the lead

1. The return to this stage. The status command prints NEXT: /story-test, and the skill stops when NEXT is not /story-implement. Do not stop there: by this note the stage runs.

2. First defect. The Context of record 0014 still speaks of "the proposed single save path". That path is decided now. Change these words so that the sentence names the single save path that this record decides, and leave the rest of the sentence as it is.

3. Second defect. The Context of record 0014 says that the tables of datasets and fields have no typed field for the grain of a dataset. At the commit that this Context names, the record type of a dataset has an optional text attribute for the grain. Read the record types of datasets and of fields at that commit with git show, not in the working copy, whose file is older. Then correct the sentence. It says what the dataset record has for the grain and whether anything in the code at that commit fills it, and that the field record has no attribute for a time role and no structured place for the valid values of a coded column.

4. Change nothing else: no statement, no item of What Is Not Decided, no other record. If statement 14 of record 0014 or the item on who fills the grain no longer fits the corrected sentence, tell me and do not change it.

At the stop
- Run the status command and show its output. If it does not show the approval of the implement stage as the one that waits, stop there: no approval question and no approval command.
- After the summary of the skill, show me both sentences in full, each as it was and as it is now, and what you read at that commit about the grain.
