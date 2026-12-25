Pull request G8 for ASKTD-79: prepare the draft pull request of the correction of RR-5, show me its whole text and the dry run, and create it only after my word.

The id of this prompt is AP-2026-12-25-04. Start your answer with it.

By my decision of 25 Dec 2026 the correction goes to the default branch in a pull request of its own, before ASKTD-102 goes on; your answer to AP-2026-12-25-03 is the reason. This is no stage of ASKTD-102: no slash command and no gate, and nothing is written into its record now. Change no tracked file, make no commit and push nothing.

Rules
- Do not try to find out which model you run on, and do not list or print environment variables. Never open, view, search, list or print an environment file, with any tool or command. The GitHub client of the workflow loads the token by itself: never read, print or copy it.
- How the scripts are started and what an error of use is stand in AP-2026-12-25-01. Read the usage of the command pr-create in its script and its tests.
- Stop early only if the remote branch of the correction, whose name ends in -rr5, does not end at 100015d, if its merge into the default branch is not clean, if a pull request of that branch exists already, or if the client refuses. Then say so in one line, and take no other route.

First, without a write to GitHub
- Fetch. The head of the default branch; the commits, the files and the changed lines of the branch of the correction beyond it; whether the merge is clean, by git merge-tree; whether a pull request of that branch exists.
- The file description-AP-2026-12-18-01.md in the record of the workflow, as 100015d holds it: show it whole, word for word and not in a code block, so that I can read it. It goes out under my name.
- Compare each of its statements with git and with the report review-AP-2026-12-18-01.md: name each one that they do not bear out, or write the word none. Correct nothing.
- The dry run of pr-create: the head is the branch of the correction, the base is the default branch, the title is the first line of that file, and the body is the rest of it. If the client takes a body only from a file, make a copy without the first line in a folder that the client accepts; do not commit it, and remove it by its name when the pull request exists or when you stop early.

Then show me, in at most 110 lines: the id of this prompt; the facts of git in at most five lines; the whole text; what is not borne out; the dry run in at most five lines, without a name of a person, a host or an organisation; and the count of entries of git status --short. Then stop and wait for my word.

Only when I answer with the words create the draft: create it once with exactly these values, as a draft, without a reviewer and without a comment. Do not mark it ready, approve it or merge it. Then show me in at most eight lines: its number; that it is a draft; its base; its commits and files; the state of its checks; whether the copy is removed; and the count of entries of git status --short.
