Pull request 34 (ASKTD-106): finish the comment draft after the lead's decision, and check the built frontend files by reading. Read-only.

Rules
- Change nothing on the remote and nothing in the existing working copies. Do not approve, merge or post anything on GitHub or Jira.
- Read the head of pull request 34 with git commands only (fetch, log, show, ls-tree, grep). Create no worktree, install nothing, and run no build and no test.
- Do not open, print or search any environment file (.env or .env.*) in any folder, and do not list or print environment variables.
- In everything you write, use roles (the author, the lead), not names. Write no host name, URL, e-mail address or token.
- If a command is refused, try no other route: say in one line what was refused and what it leaves open, and go on.

Before you start
Read the section "First review, second run" in asktd-reviews/asktd106-review.md and the comment draft asktd-reviews/asktd106-comment.md. They were made at head cb1a929, where the author had merged the current main into the branch. If the head has moved again, say what changed and go on.

The lead's decision on the CORS finding (P106-05), 7 December
CORS allows the PUT method and the Idempotency-Key header only when a Registry stage that writes is switched on. With every Registry flag off, every CORS answer equals that of main. He does not ask for a rule on single paths.

Check
1. The built frontend files, by reading. The application serves the committed build, and both pull request 29 and this pull request changed the frontend. At the head: do the committed build and the coverage file match the merged frontend source, with the changes of both sides in them? Does the built index name only files that exist? Which commit last changed the built files and the coverage file: the author's merge of main, or one before or after it? Say whether they were regenerated after the merge, taken from one side, or merged by hand, and how sure you are.

Report
Add a section "Comment draft finished", with the date and the head, at the end of asktd-reviews/asktd106-review.md, and change nothing above it: the answer to check 1, each statement marked verified or inferred, the lead's decision, and what changed in the comment draft.

Comment draft
Rewrite asktd-reviews/asktd106-comment.md so that the lead can post it as it is. In his voice, first person, to the author, in simple and exact language: short sentences and plain words. At most 40 lines. First line: "Not ready yet". Then "Before merge", a numbered list. Each item starts with a title of a few plain words, then says what is wrong now and in which file, what to do, and when it is done; a finding id appears only after "Ref:" at the end of its item. The author cannot see the review file. The items, in this order:
- The Registry group (P106-02). Name the two facts that the second run confirmed: a member of a second group in the list is let in, and a group whose name differs from the configured one only by dots is let in. One group only, matched exactly; a value that names more than one group is refused.
- The tests of the access checks (P106-03). Say that the behaviour is right and that the tests do not hold it.
- Back and Forward for the tab and the page (P106-04).
- CORS (P106-05), by the lead's decision above, in place of the rule on five paths. Done when two tests show it: with a Registry stage that writes switched on, the preflight for PUT with Idempotency-Key passes; with every Registry flag off, it answers as on main.
- The harness of the real SQL Server tests (P106-06).
- Last, the frontend files. After the last change the author runs the frontend tests with coverage and one production build in the development sandbox at the final head, commits the build and the coverage file from that run, and says so on the pull request. If check 1 found that the files at this head do not match the source, say that here in one sentence.
Leave out the item that only states that the head holds main. Say it in one closing line instead, with the test counts of the second run, and ask the author to tell the lead when the fixes are pushed.

On screen, at most 8 lines: the head; the answer to check 1 in two lines; the titles of the items of the new comment draft, in order; the number of lines of the draft; what was refused, or nothing; and one verdict on the draft: "Ready to post" or "Not complete", with the reason.
