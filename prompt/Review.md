/story-implement ASKTD-77

If the line above did not load the skill story-implement, load it now and follow it.

This run returns ASKTD-77 to the implement stage. On 1 Dec 2026 the lead decided every proposed statement of decision records 0014 to 0017, and this run brings the four records in line with his decisions. It is a correction, not a new implementation, and plan.md is not changed. Where a note below differs from the skill, the note wins, and the log entry says so.

Notes from the lead

1. The return to this stage. The status command prints NEXT: approve, for the pull request stage of 30 Nov 2026, and the skill stops when NEXT is not /story-implement. Do not stop there: the workflow has no path yet for a Story that returns to the implement stage, and by this note the stage runs. Do not run the approval command for the pull request stage.

2. Decisions. Each statement and each item that a note below gives word for word is a decision of the lead of 1 Dec 2026: it was put to him in writing, and he chose it. The words are final; do not ask me to confirm them. Append one entry for each to decisions.md, with that date, the words and the record, and one entry each for notes 3 and 8. The log entry names the decisions by their entries in decisions.md and does not quote them: this replaces the rule on quoting, because the entry has at most 30 lines.

3. Every proposed statement is accepted as written, except the two that notes 6 and 7 change. In all four records each statement that begins "Proposed:" now begins "Decided by the lead:". After this run no statement begins "Proposed:".

4. Record 0014. Add three statements, each word for word:
   a. Decided by the lead: An import publishes a new Registry version when a maintainer applies it, after reading the dry-run report or the preview. This holds for the metadata import of ASKTD-73 and for the relationship sheet import of ASKTD-82. A change through the API passes the review and publication steps of the authoring workflow.
   b. Decided by the lead: The physical layout of the Registry is the one that the Registry pull request builds: immutable captures of the whole snapshot, each with its canonical version, and for each dataset, field, relationship, Metric and Recipe a head row with immutable revision rows. A publication is recorded for one revision of a Metric or of a Recipe. ASKTD-83 stores the plan of a Recipe in its Recipe revision.
   c. Decided by the lead: For now, what one row of a table means, which column is its snapshot date and what each coded value means are written in the data contract of ASKTD-70, not in a typed field of the Registry.
   Under What Is Not Decided:
   - remove the item on whether an import passes the approval and publication steps: statement a decides it;
   - remove the item on the relationship review sheet: record 0016 decides it;
   - the item on the publication unit stays and gets these words: "For now the catalogue has one version for the whole Registry, as built. Whether each data product gets a version of its own is looked at again when a second data product comes in.";
   - add: "Who fills the grain of a dataset record; a typed time role for a field; a structured place for the valid values of a coded column."

5. Record 0015. Add three statements, each word for word:
   a. Decided by the lead: A Recipe depends on the datasets, fields and relationships that it names, not on the version of the Registry as a whole. An additive change, such as a new table or column, leaves every Recipe valid. Only a breaking change to a record that it names (removed, renamed or deactivated, or a changed type or key) sends that Recipe to review.
   b. Decided by the lead: For now a plan-based Recipe carries in its plan its time field, its measures with their aggregation and the allowed values of its parameters and filters. A Metric is a description: nothing executes it, and a Recipe may name one.
   c. Decided by the lead: The Chat runs a plan-based Recipe only as a published revision that is activated for the runtime. The benchmark harness may run a saved revision that is not published, for evaluation only. The status "candidate" of ASKTD-85 means saved and verified against the benchmark, and not yet published; it is not a state of the Registry workflow. After the benchmark result a maintainer publishes a Recipe that was loaded from a file, by a step that does not depend on the API.
   Under What Is Not Decided, add three items:
   - "An executable Metric."
   - "How a published Recipe revision is activated for the runtime, and how the Chat reads it from the Registry."
   - "How the publish step of a Recipe that was loaded from a file passes the states of the workflow, and who may take it."

6. Record 0016.
   a. The statement that begins "Accepted Relationships become immutable Registry revisions" keeps those words, as a sentence of their own, and its last sentence. In place of its words on the review and publication workflow it says: "A sheet import publishes them when a maintainer applies it, after reading the preview; a Relationship that is created or changed through the API passes the review and publication steps of the authoring workflow."
   b. Add, word for word: Decided by the lead: The relationship review sheet is a governed input of its own, not a projection of the Data Compass export. The import accepts it as an Excel file.
   Remove the item of What Is Not Decided on the same question.

7. Record 0017.
   a. In the statement that begins "GraphRAG, vector search", the words "until ASKTD-88 evidence" become "until the evidence of their own Story", and it gets this sentence at its end: "For the published-Registry tool and the verified-example tool, with their indexes, that evidence is the scorecard of ASKTD-86; for a document technique it is the result of ASKTD-88."
   b. Under What Is Not Decided, the item on the evidence threshold after ASKTD-88 gets a second sentence: "Likewise the result of the scorecard of ASKTD-86 that permits the published-Registry tool or the verified-example tool to move beyond trial."

8. Status. Each of the four records is accepted by the lead on 1 Dec 2026: set the status in the form that the accepted records of the folder use, and the same in the index. The sentence above each list of statements names the days of his decisions: 27 Nov to 1 Dec 2026 in records 0014 and 0015, and 1 Dec 2026 in records 0016 and 0017.

9. Bring the rest in line with the smallest change: a sentence of another section that calls a statement a proposal or a draft, or that leaves open what is now decided; and every reference to a statement by its number. Where a note says "the Registry pull request", use the name that the record already uses for it. Add no other content. Do not change the words of the seven statements that began "Decided by the lead:" before this run, or of a statement that note 3 only relabels.

10. Check, and change nothing because of what you find:
   - the statements of notes 4 and 5 against the code of the Registry pull request at its head, or on the default branch if that pull request is merged, and statement 4b also against its table script;
   - each statement that you added or changed against the text of every Story that it names (get-story --print);
   - all four records for a sentence that contradicts a decided statement after this run.
   Tell me what does not hold. Do not resolve a contradiction between two decided statements yourself.

11. Counts to expect after this run, for records 0014 to 0017: 14, 10, 8 and 9 statements, all decided; 6, 8, 6 and 6 items under What Is Not Decided. If your counts differ, tell me why.

12. Commit once for each record. If the verification fails only in tests of the agent tools, which this Story does not change, say so and stop.

At the stop
- Run the status command and show its output. If it does not show the approval of the implement stage as the one that waits, stop there: no approval question and no approval command.
- After the summary of the skill, show me in full: every statement that you added or whose words you changed; every item of What Is Not Decided that you added, changed or removed; the status line of each record; your counts for note 11; and what note 10 found. For the statements that only changed their label, give their number for each record.
