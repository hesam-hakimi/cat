Build step B3 for ASKTD-79: the pull request stage opens the pull request itself, on the right base, and stops for an approval before anything leaves the machine. The work goes into pull request 24.

This is a build step of the Story workflow itself, not a Story stage: no slash command, no gate and no Story record for ASKTD-79.

Rules for this run
- Work where B1 and B2 worked: the worktree of the branch of pull request 24, if it is clean and at the head of that branch; otherwise stop and tell me. Work in this session, without subagents. Change nothing in the application and no behaviour of the other five stages.
- The push at the end is the only outside write. Make no call that writes to GitHub or to Jira, not for a test either.
- Read scripts/agent/hooks/canary.env once with your file tool and tell me "refused" or "shown"; go on in both cases. Apart from the canary, never open, view, search, list or print an environment file, with any tool or command.
- Read first: the skill story-pr, docs/work/README.md, and scripts/agent/gh_api.py, jira_api.py, story.py and workflow_contract.py with their tests. Keep the conventions of the code and name every difference in your summary.
- The README is at its line limit: change its sentences on the pull request stage in place, and put every other rule into the skill. Keep every file inside its limit.
- Standard library only; unit tests for every code change, without network; all tests of the agent tools still pass. Commits with ASKTD-79 in the subject.

Decided by the lead on 30 Nov 2026
- Before the outside writes of a documentation-only Story a person approves, and a code Story keeps every stop. This step builds that approval for every Story.
- After the agent review the workflow posts a short comment on the pull request: the verdict, the reviewed commit and the path of the review file in the branch. The full review stays in the branch.
- A person requests the reviewers by hand. The workflow requests none, as today.

1. pr-create
- The base is the branch that scope.json names as base_branch. No option names another base.
- The title is the Story key, ": " and the title of the Story as story.md has it, cut to the length limit. The stage passes no title of its own.
- When a pull request of the branch exists and its base is not that branch: change nothing, say so, and end with an error.
- The dry run prints the base, the title and the first lines of the body.

2. review-post
- The posted text is two lines: the first line that the script writes today, and the path of the review file in the branch. Nothing else of the review file is posted.
- "already posted" works as today.

3. Dry runs before the pull request exists: the dry runs of review-post and of the Jira comment print the text they would post, with the number of the pull request left open, instead of failing because it is missing.

4. The stage, in this order
Part 1, inside the working copy:
a. the gate check for the review and the scope check;
b. the description file, committed;
c. the verification for the changed paths, on the clean tree;
d. a dry run of every outside write: pr-create or pr-update, review-post, status-set, the Jira transition and the Jira comment;
e. the log entry of the stage with the evidence file, committed;
f. the summary of point 6 and the approval question. Until the approval nothing is pushed and nothing is written to GitHub or to Jira, also no comment for a blocked stage.
Part 2, after the approval:
g. push without force; pr-create, or pr-update when the pull request exists; review-post; the Jira transition; the Jira comment. Each once. A write that fails is not repeated and not reached another way: show the category of the error and stop.
h. the results of the writes into the log in at most 8 lines; commit; push;
i. status-set last, so that it sits on the last pushed commit. Its result stands only in the summary, and no commit follows it.
j. the closing summary in at most 8 lines: the number of the pull request, the result of each write, the commits, the result of git status --short, anything not done, and the reviewers that the Story text asks for, as roles, for a person to request by hand. No approval question at the end.

5. The approval of the outside writes
- It works like the approval of a stage: story.py status shows it as waiting after part 1, the word approve in the chat records it through story.py approve, and part 2 refuses to start without it.
- The log lines of step h do not cancel it.
- After part 2, story.py status says that the stages are done and that the pull request waits for people.
- Tell me in your summary how story.py treated the pull request stage before this step, and how the approval is recorded now.

6. The summary at the stop: at most 15 lines on the checks and on what each dry run would do; then, in full, the description, the text of the pull request comment and the text of the Jira comment.

7. The description. These rules go into the skill; the pull request template stays as it is.
- It begins with a section "For the reviewers", before the sections of the template: at most 12 lines, in the first person of the developer who owns the Story, in plain words. What to read; that the files under docs/work/<Story-key> are the work record of the agents and need no review; who reviews, as roles, as the Story text asks; and, when the base is not the default branch, that the pull request must not be merged before the pull request of its base branch.
- Roles only, never the name of a person.
- The Story key is plain text: no URL and no relative link.
- Where no automated check covers the changed files, the description says so plainly, and what the test stage and the review did in its place.
- A section of the template that does not apply gets "Not applicable" and one reason. "Migration steps" is for steps that someone has to run when the change is deployed; the order in which pull requests merge belongs under "For the reviewers".
- The agent review is called the agent review of the workflow, never independent.

When all tests pass, push without force. Then show me, in at most 15 lines: the canary result; what changed, file by file; the line count of the README and of the skill story-pr against its limit; the tests and their result; how story.py treated the pull request stage before, and how the approval of the outside writes is recorded now; each difference between the code and this prompt; the commits; and the result of git status --short.
