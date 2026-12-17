Preparation P4C for the correction round of ASKTD-102 in the development sandbox: in the worktree that an earlier run made for the branch of its pull request, the default branch is taken in and committed, and the branch is checked and pushed, so that the round can start.

This is a preparation step, not a Story stage and not a build step: no slash command, no gate and no entry in a record.

The id of this prompt is AP-2026-12-17-05. Start your answer with it.

Rules for this run
- First find the family of the operating system and run git worktree list. If the family is Windows, or a worktree has a folder name that ends in -round, this is my own machine and not the development sandbox: stop, run nothing more and tell me.
- The place of the work is the linked worktree whose folder name ends in -ASKTD-102. Find it with git worktree list, whatever folder this chat was opened in, and start every command inside it.
- The folder of this chat holds work of its own. Change nothing in it and nothing in another worktree: no file, no branch, no stash, no restore and no clean.
- The only changes allowed: one fetch; inside that worktree, the merge of S2 with its commit of S3, and what a check or a test of the workflow writes into a folder that the repository ignores; and the push of S7. Make no call to the real GitHub or the real Jira beyond the fetch, that push and the reads of S8. Remove no worktree and prune none.
- Do not try to find out which model you run on, and do not list or print environment variables.
- Never open, view, search, list or print an environment file or a settings file of a package manager, with any tool or command, and do not print the settings of the package manager. Print no value of a setting.
- Name no host, no server, no URL, no user and no folder outside the repository in your answer; give the kind of an error in your own words.
- The stop is for a command that cannot do its work: a merge that is not clean, a hook that refuses a commit. Then try no other route: say in one line what happened and what it leaves open, show me what is done so far, and stop. A search that finds nothing, a check that reports something as missing or not ready, and tests that fail are answers: report them and go on.
- Never bypass a hook. Rewrite no commit.
- Run one process at a time, and start nothing that keeps running. Work in this session, without subagents, and through to the end in one turn.

What is known
An earlier run (AP-2026-12-16-06) made this worktree for the branch of the open pull request of ASKTD-102, with a virtual environment and the setup of the Story workflow, and stopped before the commit of the merge of the default branch: the pre-commit hook refused that merge then. Two corrections of the hooks are merged into the default branch since. Trials of them staged this same merge here and ran both hooks on it, which passed; each trial was aborted and left the worktree as it was.

What has to hold at the end, in this order
- S1, the place, after the fetch. That worktree is on the local branch of the Story, whose name holds the key ASKTD-102; its head is the commit that begins d5bd7de; git status --short is empty there, and no merge is in progress. The remote branch of the same name has that same head. The default branch of the remote holds the commit that added the report review-AP-2026-12-17-04.md to the record of the workflow, which shows that the pull request of the two corrections is merged. If one of these is not so, stop and tell me which, with the first seven characters of each head.
- S2. The default branch of the remote is taken into that branch by a merge commit: never a rebase and never a squash. First the trial with git merge-tree, which changes nothing: if it shows a conflict, stop and name each file in conflict. If it is clean, make the merge without its commit yet.
- S3. The commit of the merge. Read first, in the merged tree, how the command of the workflow for the default branch makes its merge commit and how the hooks let it pass. Then make the commit itself, with the subject that the command would give it and with the hooks in force; do not put a check of your own in its place. If a hook refuses it, run git merge --abort, tell me the hook and its message in at most three lines, and stop. Give the merge commit with its two parents; git status --short is then empty.
- S4. The check of the setup, started inside that worktree: each item present or missing, without a value; ready or not ready; and for each missing item the role of the file that a person has to fix, its name, and whether it lies in the root of that worktree.
- S5. With the environment that the worktree holds: let the test runner collect the tests of the backend without running one (the count, or the kind of the error); then run the command of the entry agent-tool-tests of the verification configuration (passed, failed and skipped, the time, and the kinds of the failures in at most three lines).
- S6. Read-only, with the commands of the workflow started inside that worktree: what the status of ASKTD-102 says, and what the command that gives the next step names as next, with its exact line. And from the documents of the workflow in the merged tree: the exact line that a person types to start the round on the comments of people on the pull request of a Story, and the model family that it asks for. Run no stage and no command that writes into the record.
- S7. Only if S3 made the merge commit and every test of the agent tools in S5 passed: push the branch without force to the remote branch of the same name, the branch of the open pull request of the Story. If the push is refused, say so in one line and go on. If the condition does not hold, do not push, and say why.
- S8. Only if S4 says ready: the identity command of each of the two helpers of the workflow, the one for GitHub and the one for Jira, as the documents of the workflow describe it. For each: a yes or a no, and for a no the kind of the error in your own words. Print no name, no address and no value that they return. If S4 says not ready, leave S8 out and say so.
- S9. Last: open that worktree in a new window of the editor through the command line of the editor, as the start command of the workflow does; if that is not possible here, say so.

Show me in at most 24 lines: the id of this prompt; S1 to S9, each with its facts; what was refused or failed, or the word nothing; and the count of entries of git status --short in the folder of this chat, before and after.
