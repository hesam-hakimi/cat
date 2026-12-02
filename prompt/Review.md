Pull request for ASKTD-99 ("Allow mock identity only in development"): first review. Read-only.

Rules
- Do not change, commit or push anything in the application repository. Do not post to GitHub or Jira.
- Check out the head of the pull request in a new detached worktree outside the existing working copies. Do not switch the branch of an existing working copy. Remove the worktree when you finish.
- Do not open, print or search any environment file (.env or .env.*) in any folder. If a step needs a credential you do not have, skip it and say so.
- In everything you write, use roles (the author, the lead), not names. Write no host name, URL, e-mail address or token.
- Write the report to asktd-reviews/pr<N>-review.md and the comment draft to asktd-reviews/pr<N>-comment.md, where <N> is the number of the pull request.

Find the pull request
Find the open pull request that implements ASKTD-99: its title, branch or description names ASKTD-99, or it changes how mock identity is allowed. If there is none, stop and tell me. The author first put three Stories (ASKTD-99, ASKTD-101 and ASKTD-104) into one pull request and was asked to split it. If the pull request still holds changes for other Stories, review only the ASKTD-99 part and list the rest under check 1.

What the Story asks (ASKTD-99)
Deliver:
1. Mock identity is accepted only when the environment is development. Every other environment refuses it at start-up with a clear message, and so does a process whose environment label is missing or unknown.
2. A test for each refusal, and a test that access-level testing in development still works.
3. A short note in the runtime guide: what mock identity is for and where it works.
Done when:
- A start with mock identity outside development, or without an environment label, fails with a clear message.
- In development the team can still test access levels with mock identity.
Not in scope: the real sign-in; the access rules themselves.
Decision of the lead, 1 Dec 2026: SpruceX counts as development. It is a sandbox that is not publicly available, so mock identity may work there. Where the Story names SpruceX as an environment other than development, it is out of date; do not report that as a finding.
The Story comes from finding P1-07 of the review of pull request 23 (asktd-reviews/pr23-review.md); read that finding first.

Check
1. Scope. The pull request number, head and base. List the changed files in three groups: documentation, tests, application code. For each application code change: what changed and whether the Story needed it. Flag any change that belongs to another Story or to no Story.
2. The rule. Where is mock identity decided (file and line)? Which setting turns it on, which environment labels allow it, where the label comes from, and what happens when it is missing? For each case, what happens at start-up: development with mock identity on; another label with it on; a missing or unknown label with it on; mock identity off. Is the refusal made at start-up, before any request is served? Can a request header turn mock identity on when the setting is off?
3. Real sign-in. Is the path for a signed token unchanged? Show any change to authentication code outside the mock decision.
4. Labels. Which environment labels exist in the code and in the packaged configuration? Does every label other than development, and a missing or unknown label, refuse mock identity? Which label does SpruceX get? If the repository has no configuration for SpruceX, say so. Report only.
5. Tests. Does each refusal have a test, and is there a test that mock identity works in development? Run the new tests against the base code: do they fail there? Run the backend test suite as CI runs it (no real SQL Server, no model) on the base and on the head. Report passed, failed and skipped for both, every new failure, and each expected value that a test changed, old and new.
6. Runtime guide. Is there a short note on what mock identity is for and where it works, and does it match the code?
7. Other pull requests. List the files that this pull request and pull requests 23 and 27 both change, whether they conflict, and which should merge first.
8. Checks. Name the checks of the pull request with their result at the head. If you cannot read them without a credential, say so.

Report (asktd-reviews/pr<N>-review.md)
A findings table: id (P<N>-01 and on), severity (Blocker, Major, Minor, Question), file and line, what you found, why it matters, what is needed, done when. Then the answers to checks 1 to 8. Mark each statement as verified (you ran or read it) or inferred.

Comment draft (asktd-reviews/pr<N>-comment.md)
In the lead's voice, first person, to the author. First line: the verdict. Then "Before merge": a numbered list of what the author must do, each with a plain title without ids, what is wrong now, what is needed and done when, and at the end "Ref:" with the finding ids. Then "Can follow in another Story": a short list. At most 40 lines.

On screen, at most 10 lines: the pull request number, the verdict (ready, ready after fixes, or not ready), the number of findings by severity, the most important findings, the test counts at the base and at the head, and the answers to checks 4 and 7.
