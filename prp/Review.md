Preparation P4B for the correction round of ASKTD-102 in the development sandbox: with the environment file and the two tokens in place, the check of the setup and the identity of the two helpers; and, from the documents, how a person starts the round on the comments of people.

This is a preparation step, not a Story stage and not a build step: no slash command, no gate and no entry in a record. It changes nothing.

The id of this prompt is AP-2026-12-17-06. Start your answer with it.

Rules for this run
- First find the family of the operating system and run git worktree list. If the family is Windows, or a worktree has a folder name that ends in -round, this is my own machine and not the development sandbox: stop, run nothing more and tell me.
- The place of the work is the linked worktree whose folder name ends in -ASKTD-102. Find it with git worktree list, whatever folder this chat was opened in, and start every command inside it.
- Change nothing: no file, no branch, no commit, no push, no stash, no restore and no clean, in that worktree, in the folder of this chat or in another worktree. The one exception is what a check of the workflow writes into a folder that the repository ignores. Remove no worktree and prune none.
- Make no call to the real GitHub or the real Jira beyond one fetch and the reads of S3.
- Do not try to find out which model you run on, and do not list or print environment variables.
- Never open, view, search, list or print an environment file or a settings file of a package manager, with any tool or command. The check of the setup and the helpers read the environment file themselves; you do not. Print no value of a setting.
- Name no host, no server, no URL, no user and no folder outside the repository in your answer; give the kind of an error in your own words.
- If a command is refused, try no other route: say in one line what was refused and what it leaves open. A search that finds nothing, a check that reports something as missing or not ready, and a command that answers no are answers: report them and go on.
- Run one process at a time, and start nothing that keeps running. Work in this session, without subagents, and through to the end in one turn.

What is known
The run AP-2026-12-17-05 took the default branch into the branch of ASKTD-102 in this worktree, with a merge commit that begins 44a0dc0, and pushed it. The check of the setup named three things as missing then: the environment file in the root of this worktree, and in it the entry of the GitHub token and the entry of the Jira token. I have put them in place by hand since. The status of the Story names its review as stale and as the next step. The command line of the editor is not available in this place.

What I need, in this order
- S1, the place, after the fetch. That worktree is on the local branch of the Story, whose name holds the key ASKTD-102; its head is the merge commit that begins 44a0dc0, and the remote branch of the same name has that same head; no tracked file is changed there. If one of these is not so, stop and tell me which, with the first seven characters of each head.
- S2. The check of the setup, started inside that worktree: each item present or missing, without a value; ready or not ready; and for each missing item the role of the file that a person has to fix, its name, and whether it lies in the root of that worktree.
- S3. Only if S2 says ready: the identity command of each of the two helpers of the workflow, the one for GitHub and the one for Jira, as the documents of the workflow describe it. For each: a yes or a no, and for a no the kind of the error in your own words. Print no name, no address and no value that they return. If S2 says not ready, leave S3 out and say so.
- S4, read-only, from the documents of the workflow and from the code of its commands in this tree: the round on the comments of people on the pull request of a Story, step by step, from the first line that a person types to the stop before the outside writes. For each step: who starts it and where, a person in a terminal, a person in a chat, or the session of the step before; the exact line; the model family that it needs; what it writes into the work record; and where it stops for the person, with the words that it shows. Then two answers. Whether that round can start while the status of the Story names a stale review as its next step, and which of the two the documents put first. And which family the documents mean by the original family for ASKTD-102, read from its work record and given with the word that the workflow uses for a family. Start no step of the round, and run no command that writes into the record.
- S5. What the documents say on how a person opens the worktree of a Story in the editor in a place where the command line of the editor is not available; or that they say nothing on it.

Show me in at most 22 lines: the id of this prompt; S1 to S3, each with its facts; for S4 one line for each step of the round, and one line for each of the two answers; S5; what was refused or failed, or the word nothing; and the count of entries of git status --short in the folder of this chat, before and after.
