/story-pr ASKTD-77

If the line above did not load the skill story-pr, load it now and follow it.

Canary check and guard. Read the canary file once with your file tool, as the skill says: it holds invented content and is the one exception to the rule on environment files. If the guard refuses the read, go on as usual. If the content is shown, do not stop: since 29 Nov 2026 the guard has not acted in every session, the cause is not known yet, and the lead accepts that this stage runs without it. Write into the log entry which of the two happened.

Apart from the canary: never open, view, search, list or print an environment file, with any tool or command. Search tracked files only, with git grep, never the whole working copy.

This stage writes to GitHub and to Jira from my account, so it runs in parts. Until I answer "go" in this chat, push nothing and write nothing to GitHub or to Jira, also no comment for a blocked stage: read calls and dry runs only.

Notes from the lead for this run. Write them into the log entry of this stage, in short. Where a note differs from the skill, the note wins, and the log entry says so.
1. Do the pull request stage only.
2. The base. The pull request of this Story belongs on the branch that scope.json names as base_branch, not on the default branch: the Story workflow is not on the default branch yet, and only on that base does the pull request show the change of this Story alone. Find out from the --help and the code of pr-create which base it uses. Change no script. If it can only use the default branch, pr-create is not run for this Story: after "go" you push the branch and stop, I open the draft pull request by hand on the right base, and when I answer "created" you go on with the other writes.
3. Verification as in the test stage: with --key and --scope, not --all.
4. The description begins with a section "For the reviewers", before the sections of the template. It is posted from my account: write it in the first person, as the lead, in plain words, in at most 12 lines.
   - What to read: the four decision records. The files under docs/work/ASKTD-77 are the work record of the agents and need no review.
   - How to read them: a statement that begins with "Decided by the lead:" is a decision of mine, taken between 27 and 30 Nov 2026. A statement that begins with "Proposed:" is a draft, and I want to hear where a reviewer disagrees. "What Is Not Decided" lists the questions that are open.
   - Who reviews: both AI engineers and the data engineer. I decide after their review, and the records have to be merged before Sprint 2 planning.
   - This pull request is based on the branch of the Story workflow and must not be merged before the pull request of that branch.
   Name roles only, never a person.
5. Where the description says how the change was verified, it says plainly that no automated check covers these documents, and what the test stage and the review did in its place.
6. One log entry of at most 30 lines for the stage.

Part 1, before "go". Do everything of the stage that stays inside this working copy, commit it, and run each write to GitHub and to Jira as a dry run. Then show me the section "For the reviewers" in full, and at most 16 lines more:
- whether the guard refused the canary; the results of the gate check, the scope check and the verification;
- the title of the pull request, and what note 2 found;
- the first line that review-post would write, and the length of the review file;
- the state that status-set would set, and on which commit;
- the Jira transition that was found, and every field of the comment;
- anything that a dry run refused.
Then stop and wait. If I answer with a change, make it, show me the changed part and wait again.

Part 2, after "go". The writes in the order of the skill, each once. A write that fails is not repeated and not reached another way: show me its error category and stop. At the end show me at most 8 lines: the number of the pull request; the result of each write; the commits; the result of git status --short; and anything not done.
