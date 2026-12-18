Pull request 40 (ASKTD-82): facts for the lead after the first review, in this same chat. Read-only and short.

Rules
- Change nothing on the remote and nothing in the existing working copies. Do not approve, merge or post anything on GitHub or Jira. Make no commit, push nothing and create no branch.
- Create no worktree and run no test and no script: git show, git diff and git grep on the head and the main that your review named, and your own review files, are enough.
- Do not open, print or search any environment file (a file whose name starts with .env) in any folder, and do not list or print environment variables.
- In everything you write, use roles, not names. Write no group name and no real name of a schema, a table or a column of the Deposits tables.
- If a command is refused, try no other route: say what was refused and which fact it leaves open.

Facts, each marked verified or inferred, with file and line in the review file
1. The findings of your review: for each, its id, its severity and a title of a few words.
2. Publication through the API. What main offers today as the review and publication steps of the authoring workflow: for which kinds of record, with which steps, and which role takes each step. Can a relationship pass through those steps as they are? If not, what is missing, in a few words. In this pull request: who may call a route that writes, in which state a relationship is right after a create, and what each of the two new settings switches.
3. The two Deposits relationships. Does main, or a remote branch, hold the data contract of ASKTD-70? For these two joins: does it give a cardinality, and does it call it confirmed, an assumption of the team with who agreed it and the date, or a draft? Can the import or the API of this pull request store such a relationship as proposed, without evidence and verifier? Does a document or a test of the pull request say why the two are not published?
4. The readers. Each place of main that reads relationships at run time, by its role: what it reads today, and which setting, if any, changes its source. With the governed Registry settings of main on, do the readers of datasets and fields read the Registry, so that relationships could follow the same switch? If the three existing relationships were moved into data as they are, which state would each get, and what would a reader that gives only published and confirmed relationships return for them?
5. Retiring. What the new guard checks, and why nothing calls it. Where main retires a field or a metadata column and where it merges dataset records, and what each does today when a relationship names the record. When a later sheet or a later save no longer holds a relationship: is it retired, is it kept, or does the save stop? Is the fixed number of relationships still in the seed import script?
6. The state. What sets confirmed on each way in. Is the verifier a free text or the identity of the caller, and does any check tie the person who confirms to a role? Where does the catalogue show the state: in the answer of the API only, or on the page too, and did the frontend source and its committed build change?
7. The date rule: in which form it is stored, what validates it, and what reads it.
8. Validation. What is missing for item 3 of the Story, which you called partly done. Do the API and the import run the same validation code or two copies, and does any rule differ between them?
9. The import. For a sheet with one rejected row: what the preview shows, and what an apply writes. Can a person make the apply stop as a whole?
10. For each point of your section "For the lead": its options and the cost of each.
11. The comment draft: its lines from the heading "Can follow in another Story" to its end, as they are.

Add a short section "Facts for the lead after the first review" at the end of asktd-reviews/asktd82-review.md, and change nothing above it. Do not change the comment draft.

On screen, at most 44 lines: one line for each finding; publication in three lines; the two Deposits relationships in two; the readers in four; retiring in three; the state in two; the date rule, validation and the import in one line each; the options, one line for each point; the lines of the draft; what was refused, or nothing.
