Build step F1 for ASKTD-79: corrections after the re-check of build steps B1 to B4. The work goes into pull request 24.

This is a build step of the Story workflow itself, not a Story stage: no slash command, no gate and no Story record for ASKTD-79.

Rules for this run
- The branch of pull request 24 is checked out in a worktree of this repository: find its folder with git worktree list, whatever folder this chat was opened in, and work there. If that worktree is not clean or not at the head of the branch, stop and tell me. Work in this session, without subagents. Change nothing in the application.
- The push at the end is the only outside write.
- Read scripts/agent/hooks/canary.env once with your file tool and tell me "refused" or "shown"; go on in both cases. Apart from the canary, never open, view, search, list or print an environment file, with any tool or command.
- Keep the conventions of the code and name every difference in your summary.
- Standard library only; unit tests for every code change, without network. Run the tests in the worktree where you worked, and give their number. Commits with ASKTD-79 in the subject.

First answer three questions from the files. Put the answers into your summary.
a. Is each of these two sentences in .github/copilot-instructions.md, and on which line? First: an agent never writes or edits a gate line by hand, and runs the approval command only after the person's word approve in the same chat. Second: a request without a slash command is not a Story stage. The re-check found both in the README.
b. Before an outside write of the pull request stage, does a script refuse when the approval of the outside writes is missing, or does only the text of the skill say so? Name the function.
c. Run git status --short in every worktree that git worktree list names. Which changed or untracked files does each show? Delete nothing.

Then build these five corrections.

1. The shared instructions. Where a sentence of question a is missing in .github/copilot-instructions.md, add it there. That file is loaded in every chat; the README is read only by a stage.

2. The outside writes refuse without the approval. When the Story of the current branch has a work record, the commands that write to GitHub or to Jira (pr-create, pr-update, review-post, status-set, the Jira transition and the Jira comment) refuse, unless they are a dry run, as long as the approval of the outside writes is not recorded for that Story. The message says how the approval is given. On a branch without a work record they behave as today.

3. The review skill. Before the commit of review.md the stage checks the file with the validator that story.py approve uses. When the check fails, the stage corrects the file, or appends BLOCKED: and stops.

4. The time limit of the verification. The check that runs the tests of the agent tools gets the time limit of the backend check. In the re-check that test run took between 13 and 21 minutes on this machine, and its limit is 300 seconds. Tell me in one line what makes these tests slow.

5. Limits with a number. One test fails when docs/work/README.md has more than 350 lines, docs/work/SETUP.md more than 60, or one of the six stage skills more than 120. The README names the three limits in one sentence.

When all tests pass, push without force. Then show me, in at most 15 lines: the canary result; the answers to a, b and c; what changed, file by file; the tests and their result, with the folder in which they ran; each difference between the code and this prompt; the commits; and the result of git status --short.
