
Answer to the final re-check of pull request 24: go, in two steps. Work in the same worktree as before.

Your read-only rule ends for two things only: the untracked description file, and the description of pull request 24 on GitHub. Change no tracked file, commit nothing and push nothing. The rule on environment files of my first message stands.

Step 1, read-only. Your last finding names a note on Sonar in the instructions for the UI build. Say whether that change is part of the difference between the default branch and the head of this branch, or came into this branch with the merge of the default branch. If it is part of the difference to the default branch, show me its lines and stop here.

Step 2. In 04-pr-description.md, replace the statement that a final re-check follows before I mark the pull request ready with this one, word for word, in the form of the line that it replaces:
On 3 Dec 2026 a final re-check on the other model family found no open finding in the files that this pull request changes. It found an e-mail address and a host name in two existing skills that are already on the default branch; this pull request does not change them, and I correct them separately.
Change nothing else in the file.

Then update the description of pull request 24 from that file with the pr-update command of the agent tools: its dry run first, then the call, once. Only the description changes: not the title, not the draft state, no reviewer, no comment, no status and nothing in Jira. If the command does not serve this branch, or reports that something of its setup is missing, do not log in anywhere and take no other route: tell me in one line what is missing, and stop.

Show me in at most 8 lines: the answer of step 1; the new statement as it stands in the file, and the line count of the file; the result of the dry run and of the call; and the result of git status --short.
