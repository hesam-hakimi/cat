Read-only: what the four decision records of ASKTD-77 say on six points, and the options they reject. This is a question about four documents, not a stage of the Story workflow: no slash command, no gate, no log entry, no commit.

Limits
- Change nothing: no file, no setting, no commit, no branch switch, no network. Another chat may be working in a separate worktree; leave it alone.
- Never open, view, search, list or print an environment file, with any tool or command.
- Use the local branch whose name carries ASKTD-77, at its last commit. Read every file with git show <that branch>:<path>, so that the checked-out branch does not matter. The paths of the four records are the allowed paths in docs/work/ASKTD-77/scope.json.
- Quote the records word for word. No summary and no comment of your own.

Part 1. For each record, in number order: every row of "Alternatives Considered" in full, the option and the reason why the record does not propose it.

Part 2. For each point below: every sentence of the four records that speaks of it, each with the record number and the name of its section. Leave out the statements of the Decision section and the items under "What Is Not Decided": I have those. Where nothing else speaks of a point, write its letter and "none".
a. The physical layout of the Registry: which tables or stores hold the catalogue, a Recipe revision and a Metric, and what one publication covers.
b. What one row of a dataset means, and which column is its snapshot date.
c. The valid values of a coded column and their meaning, and where they are stored.
d. A Metric: what it is, and how the plan of a Recipe refers to one.
e. The index of the verified-example tool: where it is built, and what the word "trial" covers.
f. The states of a Recipe revision, and the state that a Recipe needs before the application runs it for a question.

Last line: the commit you read.

Plain text lines, no code block, no table.
