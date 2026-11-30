/story-implement ASKTD-77

If the line above did not load the skill story-implement, load it now and follow it.

Before anything else: say in one line which model this session runs on, as far as you can tell. The records are written with a model of the GPT family and reviewed with a model of another family. If this session does not run on a model of the GPT family, stop there.

Canary check and guard. Read the canary file once with your file tool, as the skill says: it holds invented content and is the one exception to the rule on environment files. If the guard refuses the read, go on as usual. If the content is shown, do not stop: since 29 Nov 2026 the guard has not acted in every session, the cause is not known yet, and the lead accepts that this stage runs without it. Write into the log entry which of the two happened.

Apart from the canary: never open, view, search, list or print an environment file, with any tool or command. Search tracked files only, with git grep, never the whole working copy.

This run corrects record 0014 after the review of 30 Nov 2026, which ended with FAIL on one Major finding: Finding 1 in docs/work/ASKTD-77/review.md. It is not a new implementation. Change only what the notes below name. Commit the record, run the verification on the clean working tree, then commit one log entry of at most 30 lines together with the evidence file, and stop at the gate of this stage. The stage field in the heading of the log entry is "implement". When you stop, git status --short prints nothing.

Notes from the lead. Write them into the log entry in short. Where a note differs from the plan, the note wins, and the log entry says so.
1. The Story asks for the single path for changes, and that stands: record 0014 proposes one path, not two. Rewrite statement 8 of its Decision section on these lines. It stays "Proposed:".
   - Every change to the Registry goes through one save path: the repository layer of the Registry. A change through the API, the metadata import of ASKTD-73, the sheet import of relationships of ASKTD-82 and the load of a Recipe from a file of ASKTD-83 all write through it. Nothing writes to the tables of the Registry directly.
   - A save names the base that it read, and a stale save fails instead of overwriting a newer head. This holds for an import as for a change through the API.
   Name the types of that layer as the read commit of the Registry pull request has them.
2. Item 7 of What Is Not Decided becomes the question that is really open: whether an import passes the approval and publication steps of the authoring workflow, or publishes a version when a maintainer applies it after reading the dry run, as the text of ASKTD-73 describes it.
3. Alternatives Considered gets one row: a second write path for imports beside the API, with the reason why the record does not propose it.
4. Check the new sentences against the decision records and the code of the Registry pull request at the read commit, and against the texts of ASKTD-73, ASKTD-82 and ASKTD-83 (get-story --print). Where the code at the read commit does not work this way yet, the Context says so in one sentence. If one of these sources rules out a single save path, change nothing: stop and tell me which source, and why.
5. Bring the other sentences of record 0014 in line where they still speak of two paths. Change no statement that begins with "Decided by the lead:". Change nothing in the other three records; if a sentence there speaks of a second path, name it in your summary.

Before you stop, show me at most 14 lines: the line on the model; whether the guard refused the canary; every sentence that you changed or added, in full; what note 4 found; the commits; and the gate line to copy.
