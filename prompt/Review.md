/story-review ASKTD-77

If the line above did not load the skill story-review, load it now and follow it.

Exception of the lead for this stage. Since 29 Nov 2026 the guard hook has not acted in every session, and the cause is not known yet. Run the canary check as the skill says. If the guard refuses the read, go on as usual. If the content is shown, do not stop: the lead accepts that this stage runs without the guard. Write into the log entry which of the two happened, and that the exception came from the lead.

The rule itself stands. Never open, view, search, list or print an environment file, with any tool or command. Search tracked files only, with git grep, never the whole working copy.

Notes from the lead for this run. Write them into the log entry of this stage. Where a note differs from the skill, the note wins, and the log entry says so.
1. Do the review stage only, and stop at its gate.
2. The change under review is the difference between HEAD and its merge base with the branch that scope.json names as base_branch. That branch is not the default branch: it holds the Story workflow, and the files of the workflow are not part of this review.
3. This Story changes documents only: four decision records and the index. Where an item of the checklist is about code or tests, write "not applicable" with one reason; that is no finding. DW-1 is work of persons after the pull request is opened; that it is open is no finding either.
4. Verification: not with --all. Run only the checks that cover the changed paths, as the test stage did, and write no evidence file. The test suites of the application prove nothing about these files, and the frontend checks cannot run on this machine. When you stop, git status --short prints nothing.
5. Statements that begin with "Decided by the lead:" are given. Check their words against plan.md and against the notes of the lead in the log, which win where they differ from the plan, and check that no other sentence of the four records contradicts them. Everything else in the records is a draft, and you judge it.
6. For each record, read with get-story --print the Stories that it names as directly unblocked. A finding is every place where the record and the text of such a Story disagree, and every answer that such a Story waits for and that the record neither gives nor lists under What Is Not Decided.
7. The entries of the log are claims to check, not evidence.
8. review.md is posted to the pull request. It holds no URL, no e-mail address, no name of a person, an organisation or a host, and no handle that begins with @.

Before you stop, show me at most 16 lines: whether the guard refused the canary; the verdict and the reviewed commit; every finding in one line, with its severity, its record and its line; the checklist items that did not apply; the commits; the gate line to copy; and each place where the skill did not fit a Story without code.
