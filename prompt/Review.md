Build step F2, revision 3, for ASKTD-79: the branch is updated with the default branch, four small corrections are made, and the final description of pull request 24 is written as a file. Nothing is posted in this run. It replaces revision 2 of this prompt.

This is a build step of the Story workflow itself, not a Story stage: no slash command, no gate and no Story record for ASKTD-79.

Rules for this run
- The branch of pull request 24 is checked out in a worktree of this repository: find its folder with git worktree list, whatever folder this chat was opened in, and work there. If that worktree is not clean or not at the head of the branch, stop and tell me. Work in this session, without subagents. Change nothing in the application.
- The pushes of parts 0 and 1 are the only outside writes, both without force. Post nothing to GitHub or to Jira.
- Read scripts/agent/hooks/canary.env once with your file tool and tell me "refused" or "shown"; go on in both cases. Apart from the canary, never open, view, search, list or print an environment file, with any tool or command.
- Standard library only; unit tests for every correction of part 1, without network. Run the tests in the worktree where you worked, and give their number. Commits with ASKTD-79 in the subject.
- If an earlier run already made a change that this prompt asks for, say so, check it against this text, and go on.

Part 0. Update the branch. The Registry pull request was merged into the default branch after this branch was last updated. Fetch, and merge the head of the default branch into this branch: a merge commit, no rebase. If the merge has a conflict, resolve nothing: stop and show me the files in conflict. After a clean merge run the tests of the agent tools. If a test fails that passed before the merge, stop and tell me. Otherwise push.

Part 1. Corrections. A re-check found that the refusal of an outside write can be passed.
1. The six commands that write to GitHub or to Jira decide from git, not from the working copy, whether the Story of the branch has a work record. When HEAD tracks that work record, the approval of the outside writes is required, also when the folder or a file of the record is missing, renamed or unreadable in the working copy: the command then refuses. On a detached HEAD all six refuse. The Jira transition finds the branch in the same way as the other five. A dry run needs no approval, and a branch whose Story has no tracked work record behaves as today. Tests: a removed record folder, a renamed one and a detached HEAD, for one GitHub command and for the Jira transition; and the unchanged behaviour of a branch without a record.
2. The message of a refusal holds no path. Where it appends the text of an error of the work record today, it names a fixed category instead. Test: a missing log file.
3. The test that the review validation uses the validator of the approval fails when that call is removed. Today it proves only that a malformed review file is refused.
4. The check that runs the tests of the agent tools also runs when a document of the workflow changes: docs/work/README.md, docs/work/SETUP.md, the files under docs/work/_template/, the six stage skills, the four story agents and .github/copilot-instructions.md. Today a change to one of these alone does not run the test of the line limits. Test: this selection.
Commit, and push without force.

Part 2. Write the final description of pull request 24 as a file. Put it where the earlier description of this pull request is kept; if that file is not tracked, leave it untracked. It will be posted from my account: write it in the first person, as the lead, in plain words, with roles and never the name of a person, without a URL, and with ids only after "Ref:". At most 80 lines; put long lists into collapsed blocks, made with the details element of HTML. Read the files before you write. Apart from the facts that sections 5 and 6 give you, state nothing that the files do not show.

Its sections, in this order; after them the sections of the pull request template that are still empty.
1. For the reviewers, at most 12 lines: what I ask the team to do with this pull request (read docs/work/SETUP.md and run the setup command; whether the team uses the workflow on its Stories is decided after a second pilot); what needs no review; that the pull request with the work record of ASKTD-77 is based on this branch and merges after it, while the four decision records of that Story are reviewed in a pull request of their own. Ask for no approval of a code owner.
2. What this adds, at most 10 lines: the six stages and what a person approves in each; the approval by the one word approve and the command that records it; the status command; the decision log of a Story; the pull request stage, which stops for an approval before it writes to GitHub or to Jira; the setup command.
3. Changes to files that existed before this pull request: each change quoted in full inside a collapsed block, so that the author of those files sees them at a glance.
4. For the author of the existing agents and skills: the existing agents, skills and instruction lines that name an environment file in a command, as a list of paths, with one line each on what would have to change. In a session in which the guard hook acts, such a command is refused. This pull request changes none of them. Take the list from the guard proposals of the earlier steps of this work, if that file is still there, and check it against the files of today by reading them.
5. What it does not enforce or does not do yet, said plainly:
- the guard hook did not act in every session, so the rule that no agent opens an environment file must hold without it;
- the git hooks are installed only by the setup command, and a person can bypass them;
- an approval is a line that a command writes after the person's word; a person can still edit a file by hand, so only the review by a person is binding;
- a Story returns to the implement stage by itself only after a failed review; after a blocked test, or after its later stages have passed, the stage runs only on a note of the person in the kickoff;
- a failed review sends the Story through the implement, test and review stages again in full; a short correction path is not built;
- the test stage has no checks of its own for documents; for a documentation Story the person names the checks in the kickoff;
- the pull request command opens only the pull request of the Story branch, on the base of its scope; a second pull request for a part of a Story is opened by hand;
- a log heading with extra words gets a warning and is not refused.
6. How it was checked: the unit tests of the agent tools, with their number and their run time, and these facts, which the files do not show:
- the workflow of November was piloted on ASKTD-77;
- on 1 Dec 2026 an agent on another model family compared the built files with the build prompts, and its findings were corrected;
- two more re-checks of those corrections followed, and the second found the gap that part 1 closes;
- on 1 and 2 Dec 2026 the workflow as built here had its first use, a correction of four documents of ASKTD-77: it took three implement runs, three test runs and two reviews, and the last five points of section 5 come from it;
- a final re-check on the other model family follows before I mark the pull request ready.
Call these the agent review of the workflow, never independent.
7. Not in this pull request: what the README or the code names as later work.

Then show me, in at most 14 lines: the canary result; the result of part 0, with the merge commit or the files in conflict, and the number of tests after it; what each correction of part 1 changed, and the tests with their number; the commits; the path of the description file and its line count; and the result of git status --short. Then stop: I answer after the final re-check.
