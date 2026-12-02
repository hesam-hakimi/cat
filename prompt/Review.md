/story-implement ASKTD-77

If the line above did not load the skill story-implement, load it now and follow it.

Before anything else: say in one line which model this session runs on, as far as you can tell. If its family is not the one in the Model lines of the implement entries of log.md, stop and tell me.

This run is the correction after the failed review of 2 Dec 2026 (review.md). On 2 Dec 2026 the lead took four more decisions, numbered 11 to 14, and this run brings decision records 0014, 0015 and 0016 in line with them. plan.md and review.md are not changed. Where a note below differs from the skill, the note wins, and the log entry says so.

Notes from the lead

1. Decisions. Each text that notes 2 to 4 give in quotation marks is a decision of the lead of 2 Dec 2026: it was put to him in writing, and he chose it. The words are final; do not ask me to confirm them. Append one entry for each of the seven texts to decisions.md, with that date, the words, the record and the number of the decision. Where a text replaces words of an earlier entry, the new entry names that entry; earlier entries are not edited. The log entry names the decisions by their entries and does not quote them.

2. Decision 11, record 0016, for the Major finding.
   a. Add one decided statement after the last one, word for word:
      "Decided by the lead: A Relationship record carries a state that says whether a person confirmed it: proposed or confirmed. It is confirmed when it names its evidence and who confirmed it; the sheet import takes both from the evidence and verifier columns, and the same rule holds through the API. The catalogue shows the state. The runtime uses a Relationship from the Registry for a join only when it is published and confirmed."
   b. Add one item under What Is Not Decided: "Who may confirm a Relationship."
   c. Context: one sentence on what the code does not do yet for this statement. Read the code at the commit that the Context names, with git show and git grep, never in the working copy, whose files are older. As far as the lead knows, a Relationship record has no such state there, and nothing limits a join to confirmed Relationships. Write what the code shows, and tell me where it differs from this.
   d. Consequences: one sentence on the cost. The three existing relationships need their evidence and a person who confirmed them before a join uses them from the Registry.

3. Decisions 12 and 14, record 0015, for the first Minor finding.
   a. In the decided statement that begins "For now a plan-based Recipe carries", the second sentence becomes: "For now a Metric is a description: nothing executes it, and a Recipe may name one."
   b. Under What Is Not Decided, the item "An executable Metric." becomes: "Whether a separate executable Metric is added. It is looked at again after the January demo, on the evidence of the measures that the demo Recipes of ASKTD-85 repeat."

4. Decision 13, for the second Minor finding.
   a. The Context of records 0014, 0015 and 0016 each says once: "A maintainer is a member of the Registry group." In records 0015 and 0016 add after it, in brackets, a pointer to the statement of record 0014 that sets up that group.
   b. Record 0015: in the decided statement that begins "The Chat runs a plan-based Recipe only", add after its last sentence: "That step needs the same publication authority as a publication through the API."
   c. Record 0015, under What Is Not Decided: the item on the publish step of a Recipe that was loaded from a file becomes: "How the publish step of a Recipe that was loaded from a file passes the states of the workflow."
   d. Read at the same commit how a publication through the API is authorised. If the code has no separate authority for it, say so in one sentence of the Context of record 0015, and tell me.

5. The Low finding (the line of ASKTD-83 on the Recipe screen) gets no change: a decision record does not decide a screen. The places under "Story texts to update" are not for this run. The log entry says both.

6. Dates. In records 0015 and 0016 the date of the record becomes 2026-12-02, and the sentence above the list of statements names the days up to 2 Dec 2026. Their rows in the index match. Records 0014 and 0017 keep their date.

7. Nothing else in a decided statement changes, and the numbers of the statements stay. In records 0015 and 0016, read the other sections against the new and changed statements: change a sentence that disagrees with one of them or leaves open what it decides, and list each such change. If a decided statement of any of the four records contradicts the new statement of record 0016, do not change it; report it.

8. Expected after this run: 14, 10, 9 and 9 decided statements in records 0014 to 0017, none proposed; 6, 8, 7 and 6 items under What Is Not Decided; 28 entries in decisions.md. If a number differs, say why.

Before the approval question, show me in at most 40 lines: the line on the model; each of the seven texts as it now stands, with its record; every other sentence that you added or changed, in full, with its record and section; what notes 2c, 4d and 7 found; the numbers of note 8; the results of the scope check, the verification and git diff --check; and the output of the status command.
