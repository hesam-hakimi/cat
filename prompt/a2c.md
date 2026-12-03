/story-test ASKTD-77

If the line above did not load the skill story-test, load it now and follow it.

Before anything else: say in one line which model this session runs on, as far as you can tell.

Notes from the lead for this run. Where a note differs from the skill, the note wins, and the log entry says so.

What to test: the difference from commit a67fdbc30eb35ed4127fcf0b7a524acceac5ee4d to HEAD in the folder of the decision records and in the work record. It is the correction after the failed review of 2 Dec 2026: the lead took four more decisions that day, numbered 11 to 14. No test or script is needed; the checks are readings. The statements are given: do not judge whether a decision is right.

Checks

a. The seven texts. Each stands word for word in the place named, and one entry of 2 Dec 2026 in decisions.md quotes the same words.
   1. Record 0016, a new decided statement after the others: "Decided by the lead: A Relationship record carries a state that says whether a person confirmed it: proposed or confirmed. It is confirmed when it names its evidence and who confirmed it; the sheet import takes both from the evidence and verifier columns, and the same rule holds through the API. The catalogue shows the state. The runtime uses a Relationship from the Registry for a join only when it is published and confirmed."
   2. Record 0016, a new item under What Is Not Decided: "Who may confirm a Relationship."
   3. Record 0015, the second sentence of the decided statement that begins "For now a plan-based Recipe carries": "For now a Metric is a description: nothing executes it, and a Recipe may name one."
   4. Record 0015, the item on the Metric under What Is Not Decided: "Whether a separate executable Metric is added. It is looked at again after the January demo, on the evidence of the measures that the demo Recipes of ASKTD-85 repeat."
   5. Records 0014, 0015 and 0016, once in the Context of each: "A maintainer is a member of the Registry group."
   6. Record 0015, the last sentence of the decided statement that begins "The Chat runs a plan-based Recipe only": "That step needs the same publication authority as a publication through the API."
   7. Record 0015, the item on the publish step under What Is Not Decided: "How the publish step of a Recipe that was loaded from a file passes the states of the workflow."

b. Nothing else in a decided statement. Apart from the sentences of texts 1, 3 and 6, every decided statement of the four records has the same words as at that commit, and no number of a statement changed. In decisions.md the difference only adds entries, and an entry of 2 Dec that replaces words of an earlier entry names that entry.

c. The other sections of records 0014 to 0016. No sentence disagrees with one of the seven texts, calls it a proposal, or leaves open what it decides, and no item of What Is Not Decided asks what a statement now decides. The pointer in brackets after text 5 in records 0015 and 0016 names the statement of record 0014 that sets up the Registry group.

d. The code. Every sentence about the code that the difference adds or changes holds at the commit that the Context names. Read that commit with git show and git grep, never the working copy, whose files are older.

e. Dates and numbers. Records 0015 and 0016 carry the date 2026-12-02, the sentence above their lists of statements names the days up to 2 Dec 2026, and their rows in the index match. Records 0014 and 0017 keep 2026-12-01. All four are accepted. Decided statements: 14, 10, 9 and 9, none proposed. Items under What Is Not Decided: 6, 8, 7 and 6. Entries in decisions.md: 28.

f. Nothing more. The difference touches records 0014, 0015 and 0016, the index, decisions.md, log.md and the file with the description of the pull request, where only the sentence on the days of the decisions changed. Record 0017, plan.md and review.md are unchanged.

Known, and not a defect for this stage: the status warns that the heading of the last implement entry has extra words.

Before the approval question, or when the stage ends BLOCKED, show me in at most 30 lines: the line on the model; each check with "holds" or "does not hold" and one line of evidence; and the output of the status command.
