Two writes to GitHub, made by you with the GitHub client of the agent tools. My message is the approval for both, and it replaces the part of my last message that said that I open the pull request in the browser. It is not a Story stage: no slash command, no gate and no Story record. Change no tracked file, commit nothing and push nothing. You never read, print or copy a token or an environment file: the settings code of the agent tools loads the token by itself.

How. The commands pr-create and pr-update take the head, the base and the title from the checked-out branch and its work record, so they cannot serve these two pull requests. Call the functions of the client that these commands use, with the values below, in a one-off Python call. Run it in the worktree in which the setup check ends READY, because the settings of the other worktrees hold no token; add no file there. If the client refuses or its settings are incomplete, take no other route: tell me in one line what refused, and stop.

Before each write, check the description file: an empty line stands before every heading, before every list and after the summary line of every collapsed block. Add a missing empty line, change nothing else, and tell me.

1. The small pull request. Create it as a draft: the head is the branch that you pushed in the last step, the base is the default branch, the title is the subject of its commit, and the body is the content of 05-skills-cleanup-description.md. Request no reviewer.

2. Pull request 24. Read its description from GitHub. If it already holds the statement on the final re-check of 3 Dec 2026, change nothing. If not, set it to the content of 04-pr-description.md. Only the description changes: not the title, not the draft state, no reviewer, no comment and no status.

Nothing is written to Jira.

Show me in at most 8 lines: the number of the new pull request and that it is a draft; what you did on pull request 24; each empty line that you added; and the result of git status --short in the worktrees that you used.
