Pull request for ASKTD-104 ("Remove SQLite from the rest of the application"): first review. Read-only.

Rules
- Do not change, commit or push anything in the application repository. Do not post to GitHub or Jira.
- Check out the head of the pull request in a new detached worktree outside the existing working copies. Do not switch the branch of an existing working copy. Remove the worktree when you finish.
- Do not open, print or search any environment file (.env or .env.*) in any folder. If a step needs a credential you do not have, skip it and say so.
- In everything you write, use roles (the author, the lead), not names. Write no host name, URL, e-mail address or token.
- Write the report to asktd-reviews/pr<N>-review.md and the comment draft to asktd-reviews/pr<N>-comment.md, where <N> is the number of the pull request.

Find the pull request
Find the open pull request that implements ASKTD-104: its title, branch or description names ASKTD-104, or it adds an inventory of the uses of SQLite. If there is none, stop and tell me. It was split off from pull request 25 (ASKTD-99). If it still holds changes for other Stories, review only the ASKTD-104 part and list the rest under check 1.

What the Story asks (ASKTD-104)
Deliver:
1. An inventory of every use of SQLite in the main branch: what it does, which code calls it, and whether a deployed application can reach it. What the fallback tool of the Chat does is not confirmed yet.
2. Every use moved to SQL Server, on the dbo schema for now.
3. All SQLite code, files and the SQLite dependency removed, in small pull requests. A test that needed SQLite runs against SQL Server in the development sandbox, under the rule for real tests on dbo, or with a fake connection.
4. A check in the repository that fails when SQLite comes back, in the code or in the dependencies.
Not in scope: the Registry stores, from which pull request 23 removes SQLite; a separate test database (ASKTD-105).
Phase agreed with the author: until pull request 23 merges, only deliverable 1, as a file under docs/work/, with no other change. Deliverables 2 to 4 come after that merge.

Check
1. Scope. The pull request number, head and base. List the changed files. Is it only the inventory file under docs/work/? Flag any code, test, script, configuration or dependency change, and say whether it belongs to a later phase or to another Story.
2. Completeness. Search the base yourself for every use of SQLite: imports and connection strings in the code, tests, scripts, configuration, golden fixtures, database files in the repository, and the dependency files. List every use the inventory misses, and every entry that does not exist.
3. Accuracy. For each entry, check what it does, which code calls it, and whether a deployed application can reach it. Give the most attention to the fallback tool of the Chat: what it does, when it runs, and whether the deployed Chat can reach it.
4. Plan. For each entry, is the move to SQL Server on dbo that the inventory proposes right? Which uses need a real SQL Server test, which a fake connection, and which can simply be deleted? Does the inventory mark the Registry stores as covered by pull request 23? Propose groups of small pull requests for deliverables 2 and 3. Report only.
5. Tests. If the pull request changes only documentation, skip the test run and say so. Otherwise run the backend suite as CI runs it (no real SQL Server, no model) on the base and on the head, and report passed, failed and skipped for both and every new failure.
6. Other pull requests. List the files that this pull request shares with pull requests 23, 25 and 27 and the pull request of ASKTD-101, and whether they conflict.
7. Checks. Name the checks of the pull request with their result at the head. If you cannot read them without a credential, say so.

Report (asktd-reviews/pr<N>-review.md)
A findings table: id (P<N>-01 and on), severity (Blocker, Major, Minor, Question), file and line, what you found, why it matters, what is needed, done when. Then the answers to checks 1 to 7, with the full list of check 2 as a table. Mark each statement as verified (you ran or read it) or inferred.

Comment draft (asktd-reviews/pr<N>-comment.md)
In the lead's voice, first person, to the author, in simple and exact language: for each item, what to change and when it is done. First line: the verdict. Then "Before merge": a numbered list, each item with a plain title without ids and "Ref:" with the finding ids at its end. Then "After pull request 23 merges": the next steps, as the proposed groups of check 4. At most 40 lines.

On screen, at most 10 lines: the pull request number, the verdict (ready, ready after fixes, or not ready), the number of findings by severity, the most important findings, how many uses the inventory misses, and the answer on the fallback tool of the Chat.
