Final re-check of pull request 24 (ASKTD-79), before the lead marks it ready. Read-only: change no file, commit nothing, push nothing, and post nothing to GitHub or to Jira.

This is not a Story stage: no slash command, no gate and no Story record. Find the worktree of the branch of pull request 24 with git worktree list and read there. It must be clean and at the head of its remote branch; if it is not, stop and tell me. If you need a scratch copy for a trial, make it in a temporary folder outside the repository and remove it at the end.

Before anything else: say in one line which model this session runs on, as far as you can tell. Then read scripts/agent/hooks/canary.env once with your file tool and tell me "refused" or "shown"; go on in both cases. Apart from the canary, never open, view, search, list or print an environment file.

What to check: the changes of the workflow from commit 13d681c88f824ba4a70fa4e1e58388fb17d786ce, which the first re-check read, to HEAD, in docs/work/, .github/, .githooks/ and scripts/agent/. The branch was also updated with the default branch by a merge; of that merge check only that it left no conflict marker in these folders. The application code is not part of this re-check.

Checks. Answer each with MET, PARTLY or NOT MET and one line of evidence.
1. The refusal of an outside write. The six commands that write to GitHub or to Jira decide from git whether the Story of the branch has a work record, and refuse without the approval of the outside writes. Try to pass it, with the unit tests or in a scratch copy, and with dry runs only: a branch that the tool does not recognise; a work record folder that is removed, renamed or unreadable in the working copy while HEAD tracks it; a detached HEAD, also for the Jira transition. A dry run needs no approval, and a branch whose Story has no tracked work record behaves as before.
2. The message of a refusal holds no path and no text of an error of the work record.
3. The test on the review validation fails when the call of the validator of the approval is removed. Say how you know: by reading the test, or by a trial in the scratch copy.
4. The tests of the agent tools are selected when one of these alone changes: docs/work/README.md, docs/work/SETUP.md, a file under docs/work/_template/, a stage skill, a story agent, .github/copilot-instructions.md.
5. No test was removed, and no body of an existing test was weakened, since that commit. Give the number of tests defined and run, and the run time. All pass in the worktree.
6. The limits hold: the README of the workflow 350 lines, SETUP.md 60, a stage skill 120. Give the counts of today.
7. No token, host name, e-mail address or name of a person in the tracked files of these folders.
8. The description file that the last build step wrote for this pull request: 04-pr-description.md, untracked, 76 lines, in the folder where the earlier descriptions of this pull request are kept. Check it against the files:
   a. every sentence that the files can show holds: the stages, the commands, and the numbers of tests, of files and of lines;
   b. the three changes to files that existed before are quoted in full and exactly, compared with the difference to the default branch;
   c. each path in the list for the authors of the existing agents and skills exists, and that file names an environment file in a command;
   d. form: first person, roles and no name of a person, no URL, ids only after "Ref:", at most 80 lines.
   The points on what the workflow does not enforce and on how it was checked that the files cannot show were given by the lead. Do not judge them; say only whether a file contradicts one.
9. A report, not a check: run python -B scripts/agent/story.py setup --check in this worktree and in the worktree of the Story branch of ASKTD-77, and give for each the lines that it prints and its exit code.

Findings. Major: a way to make an outside write without the approval where the Story has a tracked work record; a test that still passes when the behaviour that it names is removed; a sentence of the description that a file contradicts; a failing test; a token or a name of a person in a tracked file. Everything else is Minor. The pull request can be marked ready when no Major finding is open.

Show me in at most 25 lines: the line on the model; the canary; the commit checked; the nine answers; every finding with its severity and its file; and one last line "Ready: yes" or "Ready: no".
