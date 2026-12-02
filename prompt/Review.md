Pull request for ASKTD-101 ("Pin the backend dependency versions"): first review. Read-only.

Rules
- Do not change, commit or push anything in the application repository. Do not post to GitHub or Jira.
- Check out the head of the pull request in a new detached worktree outside the existing working copies. Do not switch the branch of an existing working copy. Remove the worktree and any environment you create when you finish.
- Do not open, print or search any environment file (.env or .env.*) in any folder. If a step needs a credential you do not have, skip it and say so.
- In everything you write, use roles (the author, the lead), not names. Write no host name, URL, e-mail address or token.
- Write the report to asktd-reviews/pr<N>-review.md and the comment draft to asktd-reviews/pr<N>-comment.md, where <N> is the number of the pull request.

Find the pull request
Find the open pull request that implements ASKTD-101: its title, branch or description names ASKTD-101, or it adds a lock or constraints file for the backend. If there is none, stop and tell me. It was split off from pull request 25 (ASKTD-99). If it still holds changes for other Stories, review only the ASKTD-101 part and list the rest under check 1.

What the Story asks (ASKTD-101)
Deliver:
1. The versions that CI really uses, found and written down.
2. A lock or constraints file in the repository, and the documented install uses it.
3. The package that breaks the two static-serving tests named. The tests are fixed, or the pin is justified in one sentence.
4. The two entries removed from the known-failures list of the Story workflow.
Done when:
- A clean install in the development sandbox runs the backend suite without these two failures.
- CI still passes.
Not in scope: upgrading packages beyond what the two tests need; the frontend packages.
The two tests are test_frontend_dist_serves_assets_and_spa_index_for_client_routes and test_missing_hashed_js_asset_returns_reload_module in test_api_routes.py. The reviews of pull requests 25 and 27 (asktd-reviews/pr25-review.md and pr27-review.md) saw both fail in a backend-only checkout and put it down to a missing frontend build, not to a package version. Read those passages first.

Check
1. Scope. The pull request number, head and base. List the changed files in groups: documentation, tests, application code, dependency files, CI and deployment. For each change: what changed and whether the Story needed it. Flag any change that belongs to another Story or to no Story.
2. Cause. Why do the two tests fail on the base after a clean install: a package version, a missing frontend build, or both? Show the evidence. How does CI make them pass: does it build the frontend before the backend tests, or does it resolve other versions?
3. Pins. Which file pins the versions and how was it produced? Does it match what CI resolves? Are the direct dependencies pinned, and the transitive ones pinned or constrained? Does it add or upgrade any package beyond what the Story needs?
4. Install and CI. Do the documented install, CI and the deployment build use the file? List any change that makes CI or the deployment install other versions than before.
5. Tests. Create a clean environment with the install that the pull request documents, and run the backend suite as CI runs it (no real SQL Server, no model) at the base and at the head. Report passed, failed and skipped for both, whether the two tests pass at the head, every new failure, and each expected value that a test changed, old and new.
6. Known-failures list. Were the two entries removed from the list of the Story workflow, and is that right after check 5?
7. Other pull requests. List the files that this pull request shares with pull requests 23, 25 and 27, whether they conflict, and which should merge first. Pull request 23 adds no Python package.
8. Checks. Name the checks of the pull request with their result at the head. If you cannot read them without a credential, say so.

Report (asktd-reviews/pr<N>-review.md)
A findings table: id (P<N>-01 and on), severity (Blocker, Major, Minor, Question), file and line, what you found, why it matters, what is needed, done when. Then the answers to checks 1 to 8. Mark each statement as verified (you ran or read it) or inferred.

Comment draft (asktd-reviews/pr<N>-comment.md)
In the lead's voice, first person, to the author, in simple and exact language: for each item, what to change, which test shows it and when it is done. First line: the verdict. Then "Before merge": a numbered list, each item with a plain title without ids and "Ref:" with the finding ids at its end. Then "Can follow in another Story": a short list. At most 40 lines.

On screen, at most 10 lines: the pull request number, the verdict (ready, ready after fixes, or not ready), the number of findings by severity, the most important findings, the test counts at the base and at the head, and the answers to checks 2 and 7.
