/story-review ASKTD-77

If the line above did not load the skill story-review, load it now and follow it.

Before anything else: say in one line which model this session runs on, as far as you can tell.

Notes from the lead for this run. Where a note differs from the skill, the note wins, and the log entry says so.

1. A new review of the whole Story. The review of 30 Nov 2026 in review.md is out of date: on 1 Dec 2026 the lead decided every proposed statement (decisions.md), the four decision records were corrected on 1 and 2 Dec, and their status is accepted. Replace review.md with a review of the Story as it stands now, complete in itself.

2. What is given. Every statement of the four records begins "Decided by the lead:". Do not judge whether a decision is right. Check its words: against its entry in decisions.md where the correction added or changed it, and otherwise against the same statement at commit a455efe28d3b64ac2c01521de3c56c3fdd11f68c, apart from the label.

3. What you judge, and what a finding is:
   a. The Story: the trace table of the skill. A finding is a part of an item of "What to deliver" that no sentence answers and that What Is Not Decided does not list.
   b. Each record in itself. A finding is a sentence of another section that disagrees with a decided statement, calls it a proposal, or leaves open what it decides; and an item of What Is Not Decided that a statement decides.
   c. The four records together, with the earlier decision records that they cite. A finding is two decided statements that contradict each other. Report it; do not say which one should win.
   d. The code. A finding is a sentence about the code that does not hold at the commit that the record names. Read that commit with git show and git grep, never the working copy, whose files are older.
   e. The Stories that a record names or lists as directly unblocked (get-story --print). A finding is an answer that such a Story waits for and that no statement gives and What Is Not Decided does not list.

4. Where a decided statement differs from the text of a Story, the decision wins, and the Story text is changed later. List each such place in review.md under a heading "Story texts to update", with the Story, its sentence and the statement. It is not a finding.

5. The lines of "Done when" on the review by persons and on the merge are work after the pull request; that they are open is no finding. The line on the lead's confirmation is met by decisions.md and by the status of the records.

6. For each finding say what would fix it. The entries of the log are claims to check, not evidence.

Before the approval question, show me in at most 30 lines: the line on the model; the verdict and the reviewed commit; every finding in one line with its severity, its record and its line; the places under "Story texts to update", one line each; and the output of the status command.
