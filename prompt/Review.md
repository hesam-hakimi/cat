Build step B4 for ASKTD-79: one setup command and one setup note, so that a developer gets from a fresh clone, or from a second worktree, to a working Story workflow without help. The work goes into pull request 24.

This is a build step of the Story workflow itself, not a Story stage: no slash command, no gate and no Story record for ASKTD-79.

Rules for this run
- The branch of pull request 24 is checked out in a worktree of this repository: find its folder with git worktree list, whatever folder this chat was opened in, and work there. If that worktree is not clean or not at the head of the branch, stop and tell me. Work in this session, without subagents. Change nothing in the application and no behaviour of the six stages.
- The push at the end is the only outside write.
- Read scripts/agent/hooks/canary.env once with your file tool and tell me "refused" or "shown"; go on in both cases. Apart from the canary, never open, view, search, list or print an environment file, with any tool or command.
- Read first: the section of docs/work/README.md on the setup for each developer, scripts/agent/settings.py, install_hooks.py, story.py, the part of verify.py that chooses the interpreter, the example of the local settings file, and the tests. Keep the conventions of the code and name every difference in your summary.
- Keep every file inside its limit, and raise no limit.
- Standard library only; unit tests for every code change, without network; all tests of the agent tools still pass. Commits with ASKTD-79 in the subject.

Two questions on step B3. Answer them in your summary.
a. Step B2 reported 201 passing tests of the agent tools, and step B3 reports 186. Which tests are gone or no longer found, and why? Where a test of an earlier step was removed and nothing replaces it, restore it and say so.
b. Step B2 gave the skill story-pr a limit of 100 lines, and step B3 gives it 200. Where is the limit of each skill set, and which commit changed it? Change nothing for this question.

1. The setup command: python -B scripts/agent/story.py setup [--initials <letters>] [--check]
- It works on the working copy or worktree in which it is started, without network.
- It checks these items and repairs what it can:
  - an interpreter that meets the requirement of the project and has its test dependencies, found without installing anything, and named in the local settings file;
  - the local settings file: created from its example when it is missing; in a second worktree copied from the main worktree when that has one; the initials set from --initials, or kept;
  - the git hooks, installed as install_hooks.py installs them;
  - the file of the guard hook and the canary file, present.
- The environment file with the tokens: the command says whether a file of that name exists in this working copy, and nothing more. It never opens, copies, prints or creates that file.
- It prints one line for each item: OK, REPAIRED, or MISSING with what a person has to do. The last line is READY, or NOT READY with the number of open items. The exit code is 0 only for READY.
- With --check it changes nothing.
- A second run repairs nothing more and prints OK where the first one printed REPAIRED.

2. The setup note: docs/work/SETUP.md, at most 60 lines, for a developer who has never used the workflow.
- The command, and what each line of its output means.
- What only a person does: the tokens in the environment file, from its example; no agent opens that file. Then the two commands that check the tokens, as the README names them today.
- A second worktree: the setup command runs there too; the outside writes of a stage need the environment file there, and a person copies it.
- The editor: how to open a chat in which the guard hook acts, and how a developer sees that it acts; where the model and the effort are chosen; which model family each stage needs, in the words of the skills. Where you cannot confirm a statement about the editor on this machine, write "not confirmed".
- After a stage has committed, the editor still offers to keep or to undo its edits: keep them. Undo takes committed work out of the working tree.
- Untracked files of your own go into the local exclude file of git, because the intake needs a clean working tree.

3. The README: its section on the setup becomes the command and a pointer to SETUP.md. Add nothing else to the README in this step.

When all tests pass, push without force. Then show me, in at most 15 lines: the canary result, and whether this chat was opened in the main working copy or in a worktree; the answers to a and b; what changed, file by file; the output of the setup command with --check in the worktree where you worked; the line counts of the README and of SETUP.md; the tests and their result; each difference between the code and this prompt; the commits; and the result of git status --short.
