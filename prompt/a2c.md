A small pull request of its own: take an e-mail address and a host name out of two existing skills. It is not a Story stage: no slash command, no gate and no Story record.

The places are the ones of your finding on check 7 of the final re-check. Never repeat either value or a part of one: not in an answer, a file, a commit message or a branch name. The rule on environment files of my first message stands.

1. Fetch. Make a new branch from the head of the default branch, in a worktree of its own, named by the convention of the repository with the key ASKTD-79 and the words skills-cleanup. Change nothing in the other worktrees.

2. Read both skills in full, so that you know what each line with one of the values is for. Replace every occurrence in the two files so that the skill still tells a developer what to do:
- the e-mail address: where the line needs the developer's own account, the setting or variable that the tracked files already name for it, or, if there is none, a placeholder in capital letters with one sentence on what to put there; where the line names an author or a contact, the role in place of the address;
- the host name: the name of the setting or variable from which the tracked code or documentation reads that server, or, if there is none, a placeholder in capital letters with one sentence on where a developer gets the value.
Change nothing else. If a skill needs a value as it stands, so that a placeholder would break it, leave that file unchanged, tell me in one line what the line is for, and go on with the other file.

3. Check in the new worktree: neither value stands in a tracked file under .github/; the difference to the default branch is the two files only; git diff --check is clean. Then a report only: with git grep, so that only tracked files are read, the number of other tracked files in which each value stands, and their top folders.

4. One commit with the subject "ASKTD-79: take an e-mail address and a host name out of two skills". If a hook refuses the commit, do not bypass it: tell me its message and stop. Push the new branch without force. Open no pull request and write nothing else to GitHub or to Jira: I open the pull request in the browser.

5. Write the description of that pull request as an untracked file in the ignored folder where 04-pr-description.md lies, named 05-skills-cleanup-description.md, with the text below, word for word. Fill the three parts in round brackets and remove the brackets. The text must hold: where your result differs from one of its sentences, correct that sentence and tell me.

## For the reviewers

This small pull request takes two values out of two existing skills: an e-mail address and the host name of a server. The final re-check of the Story workflow found them. Nothing else in the two skills changes.

I ask the author of each skill to check one thing: that the skill still works for a developer with the new line.

## What changed

- (the first skill, by its folder name): (what the line holds now, in one sentence)
- (the second skill, by its folder name): (what the line holds now, in one sentence)

## How it was checked

Neither value stands any more in the skills, agents and instructions of the repository, and the difference is these two files only. No skill was run.

## What is not in it

(One sentence on the other tracked files that hold the same values, from step 3, or: No other tracked file holds these values.)

Ref: ASKTD-79

Show me in at most 10 lines: the new branch and its commit; for each of the two files the new line; the results of step 3; the result of the push; the line count of the description file; and the result of git status --short in the new worktree.
