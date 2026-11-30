/story-implement ASKTD-77

If the line above did not load the skill story-implement, load it now and follow it.

Exception of the lead for this stage. Since 29 Nov 2026 the guard hook does not act in this environment, and the cause is not known yet. Run the canary check as the skill says. If the guard refuses the read, the guard is active again: go on as usual. If the content is shown, do not stop: the lead accepts that this stage runs without the guard. Write into the log entry which of the two happened, and that the exception came from the lead.

The rule itself stands. Never open, view, search, list or print an environment file, with any tool or command. Search tracked files only, with git grep, never the whole working copy.

This run corrects records 0014 and 0015 before the gate of this stage. It is not a new implementation: change only what the notes below name, make one commit, add one short log entry that names the notes, and stop at the gate.

Before anything else, also before the checks of the skill, run git status --short. If it prints anything, tell me what each line is and where it comes from, and wait for my answer before you change a file.

Notes from the lead

Record 0014
1. Consequences calls SQL Server, the dbo schema and the scripts applied by a person "temporary delivery constraints". That is wrong for SQL Server: storage on SQL Server only is the rule of the architecture, and it stays. Only two things are for now: the dbo schema for all work, and scripts that a person applies in the development sandbox. Correct the sentence.
2. Statement 8 says that every Registry change enters through the API and the authoring and workflow path. The import of ASKTD-73 writes through the repository of the Registry and publishes a version. Say in statement 8 whether that import uses the same path or is a second one. What the records of the Registry pull request and the text of ASKTD-73 do not settle goes under What Is Not Decided. The statement stays proposed.
3. Statement 6 names no Metric definitions, although the Registry pull request adds a store for them. Say there whether the Registry holds them, or name the question under What Is Not Decided.

Record 0015
4. ASKTD-83 says that a Recipe has either a builder key or a plan, never both. ASKTD-85 falls back to one SQL function for each Recipe when the generic builder is late. The record does not say whether a Recipe record in the Registry may have a builder key in place of a plan. Read both Stories with get-story --print. Then add a proposed statement that agrees with both, or name the question under What Is Not Decided.
5. The Context says in one clause whether source_balance_mom_change is one of the 27 plans.
6. What Is Not Decided also names which of the 27 plans are retired after the accepted cutover, in which order and when.

Change no statement that begins with "Decided by the lead:".

Before you stop, show me at most 14 lines: what git status printed at the start; each sentence that you changed or added, in full; the commit; and the gate line to copy.
