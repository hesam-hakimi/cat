Read-only: list the open decisions in the four decision records of ASKTD-77. This is a question about four documents, not a stage of the Story workflow: no slash command, no gate, no log entry, no commit.

Limits
- Change nothing: no file, no setting, no commit, no branch switch, no network. Another chat is working in a separate worktree; leave it alone.
- Never open, view, search, list or print an environment file, with any tool or command.
- Use the local branch whose name carries ASKTD-77, at its last commit. Read every file with git show <that branch>:<path>, so that the checked-out branch does not matter. The paths of the four records are the allowed paths in docs/work/ASKTD-77/scope.json.

Print, for each record in number order, and nothing else:
1. One line: the number, the title, and the status line of the record.
2. The sentence above the list in the Decision section, word for word.
3. Each statement of the Decision section, numbered as in the record. A statement that begins with "Decided by the lead:" gets one line: its number, the letter D and its first eight words. A statement that begins with "Proposed:" gets its number, the letter P and its full text, word for word.
4. Each item under "What Is Not Decided", numbered, word for word.
5. One line: the Story keys that the record names as directly unblocked, or "none named".

Last line: the commit you read.

Plain text lines, no code block, no table, no summary and no comment of your own. If a record has no Decision section or no "What Is Not Decided" section, say so in one line.
