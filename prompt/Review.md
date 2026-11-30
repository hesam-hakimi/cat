/story-implement ASKTD-77

If the line above did not load the skill story-implement, load it now and follow it.

Before anything else: say in one line which model this session runs on, as far as you can tell. The records are written with a model of the GPT family and reviewed with a model of another family. If this session does not run on a model of the GPT family, stop there.

Canary check and guard. Read the canary file once with your file tool, as the skill says: it holds invented content and is the one exception to the rule on environment files. If the guard refuses the read, go on as usual. If the content is shown, do not stop: since 29 Nov 2026 the guard has not acted in every session, the cause is not known yet, and the lead accepts that this stage runs without it. Write into the log entry which of the two happened.

Apart from the canary: never open, view, search, list or print an environment file, with any tool or command. Search tracked files only, with git grep, never the whole working copy.

This run finishes the correction after the review of 30 Nov 2026, before the gate of this stage. The last run changed record 0014 only: it added a seventh statement decided by the lead, on the two ways into the Registry, and rewrote the proposed statement on the one save path. The other three records were not read against these two statements. Change only what the notes below name. If a record changes, commit it. Then run the verification on the clean working tree, commit one log entry of at most 20 lines together with the evidence file, and stop at the gate. The stage field in the heading of the log entry is "implement". When you stop, git status --short prints nothing.

Notes from the lead. Where a note differs from the plan, the note wins, and the log entry says so.
1. Read records 0015, 0016 and 0017 against these two statements. A sentence is out of line when it makes an import or a load from a file depend on an API, gives an import a save path of its own, or lets anything write to the tables of the Registry directly. Bring each such sentence in line with the smallest change; a changed statement keeps its label "Proposed:". If there is none, change nothing in these records.
2. The log entry of this run quotes the seventh statement decided by the lead word for word, as record 0014 has it, and says that the lead decided it on 30 Nov 2026. The entry of the last run does not, and the test and the review check the words against the log.
3. Change no statement that begins with "Decided by the lead:", and nothing else in record 0014.

Before you stop, show me at most 14 lines: the line on the model; whether the guard refused the canary; every sentence of records 0015, 0016 and 0017 that says how an import or a load from a file writes into the Registry, in full, each with "unchanged" or with its new wording; the commits; and the gate line to copy.
