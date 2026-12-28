ASKTD-88 (GraphRAG trial on business documents): find the pull request of this Story and review it for the first time, by reading only.

This is a step of my review, not a Story stage: no slash command, no gate and no entry in a record.

Rules
- Change nothing on the remote and nothing in the existing working copies. Do not approve, merge or post anything on GitHub or Jira. Make no commit, push nothing, create no branch and no worktree, and check nothing out. The one thing that you write is the two files of the report.
- Fetch only into references of your own for this review, so that no remote branch of this clone moves. Then read the repository with git commands only. Read nothing outside the repository except the folder asktd-reviews.
- Install nothing. Run no code of the pull request, no build and no test, build no index and call no model. You may run a few lines of your own code that only read and parse a result file of the work.
- Do not open, print or search any environment file (a file whose name starts with .env) in any folder, and do not list or print environment variables. If the pull request itself adds such a file, report its path and do not open it.
- In everything you write: name a person by a role (the author, the reviewer, the BSA, the lead). Write no host name, URL, e-mail address, user id, group name or token. Quote no passage of a business document and no value of the data: give file, line and kind.
- If a command is refused, try no other route: say in one line what was refused and which check it leaves open, and go on with the next check.

Find the work
If I name a pull request by its number in this chat, take that one. Otherwise look for the Story key in the names of the remote branches, in the subjects of the commits and in the titles of the pull requests, if you can read them; then look for a pull request head or a branch that adds files on GraphRAG, vector search or document retrieval. Say in at most 4 lines: the pull request by its number, its state, its head, its merge base with main and the head of main. If two places hold different versions of the work, or if you find none, say what you found in at most 6 lines, write no file, and stop.
The work is what the head adds or changes against that merge base. If it is merged already, review the merged change and say so.

What the Story asks
- Purpose: GraphRAG measured against plain vector search on our own business documents, so that the technique behind a later documents tool is chosen with evidence.
- Deliver: 1) ten document questions written by the BSA, each with the passage that answers it; 2) two indexes over the same documents in the development sandbox, GraphRAG and plain vector search; 3) a one-page result: answer quality for each method, build time, number of model calls, the effort to refresh an index, and a recommendation with its limits; 4) an update to the decision record on retrieval, record 0017.
- For each method and question the trial records the answer, whether the supporting passage was found, and the number of model calls.
- Done when: a) both indexes were built from the same documents, in the development sandbox only; b) the one-page result is merged and the decision record is updated; c) nothing is wired into the application in this Story.
- Not in scope: the documents tool in the fallback lane, which is a later Story.

Decisions that hold
- Record 0017; read it at main, with its list of what is not decided. GraphRAG, vector search and document indexing stay trials until this Story gives evidence and until a separate architecture, security, data, cost and operational approval. The result of this Story recommends; it approves no technique and no infrastructure.
- The rules of the team: no customer-level row in a file, a log, an index or a test; no secret in the repository; every change of application code has tests.

Check, and mark each statement verified or inferred
1. The change. Its commits and its files, in groups. Is there a file outside the trial, its result and the decision record? Name each one that the application, its start-up, its configuration, its dependency files, its lock files or CI reads, and say what the change does there. Does any application code import the trial, or the trial change a default?
2. The inputs. How many documents and of which kinds; are they real business documents or made-up ones? How many questions; who wrote them, by role; does each have the passage that answers it, fixed before the runs?
3. A fair comparison. Do both methods use the same documents, the same questions and the same model for the answers? Name each difference in splitting, embedding, number of passages returned, prompt or settings that favours one side. Which GraphRAG search mode ran? Was a combination of both methods measured too?
4. The evidence. Are the raw results of each question and method in the work: answer, passage found or not, model calls? Count them again from those files and compare with every number of the result page. Who judged the answers, and how? Which number has no source? Do build time, model calls of the build and the effort of a refresh rest on a measurement or on an estimate?
5. The result page. Is it about one page, with all parts that the Story names? Does the recommendation follow from the numbers, and does it state its limits, such as the few questions and documents?
6. The decision record. What changes in record 0017? Does the text present a technique or an infrastructure as approved, or settle a point that the record lists as not decided?
7. Safety. A document, an index, a cache, a log or a database file in the commits, also in one that a later commit removes: its kind and size. A secret, a name of a person or of an environment, a customer-level value. Where the texts and the prompts go: the approved model access of the team or another service; a tool that sends usage data out by default.
8. The code. Can another person repeat the trial from its instructions, with pinned versions and in an environment apart from the application? What happens on a second run with the same files? Report only defects that change a result or can do harm, not style.
9. The merge. Is the head behind main, and by how many commits? Does it merge without a conflict, by a merge that touches no working copy? Which checks, reviews and open comments stand on the pull request, if you can read them?

Report
Write asktd88-review.md into the folder asktd-reviews beside the main working copy of this clone, inside no working copy; make the folder if it is missing, and if the file is there add a new section at its end. In it: the date, the head and main; the answer to each check; the three points of Done when as done, partly done or not done; findings with ids from P88-01, each with Blocker, Major, Minor or Question, file and line. Then a section "For the lead": each point that needs my decision and that the Story and the decisions above do not settle, with two or three options and the cost of each.
Write asktd88-comment.md beside it, as a draft that I can post on the pull request. First person, to the author, short sentences and plain words, no salutation, no finding id. First line: "Ready to merge", "Ready to merge after fixes" or "Not ready yet". Then one line on what is right. Then, only if something is open, a numbered list of what the author still has to do to close this Story, the most important first, each with the file and what to do, in one or two sentences. Ask for nothing beyond the Story and the decisions above. At most 20 lines.

On screen, at most 32 lines, plain text, no table: the operating system family of this machine; the pull request, its state, its head and the head of main; the files in groups, and those outside the trial; checks 2 to 9, one or two lines each; the three points of Done when; the findings by severity, with each Blocker and Major in one line; the points for the lead, in a few words; what was refused, or the word nothing; and one verdict, "Safe to merge" or "Do not merge yet", with the reason. Then stop.
