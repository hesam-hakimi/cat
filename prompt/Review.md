Pull request 25 (ASKTD-99, "Allow mock identity only in development"): second review, after the author's fixes. Read-only.

Rules
- Do not change, commit or push anything in the application repository. Do not post to GitHub or Jira.
- Check out the new head in a new detached worktree outside the existing working copies. Do not switch the branch of an existing working copy. Remove the worktree when you finish.
- Do not open, print or search any environment file (.env or .env.*) in any folder. If a step needs a credential you do not have, skip it and say so.
- In everything you write, use roles (the author, the lead), not names. Write no host name, URL, e-mail address or token.

Before you start
Read the first review, asktd-reviews/pr25-review.md. It was made at head db9d422. If the head of pull request 25 is still db9d422, stop and tell me.

What the lead asked the author to fix
1. Stop at start-up: with mock identity on, a non-development label, a missing label or an unknown label stops the application at start-up with a clear message, before /health can answer. Development, and mock identity off, still start. (P-01)
2. No label means no mock identity: when the process sets no environment label, mock identity is refused, even when the packaged dev configuration is present. (P-02)
3. SpruceX is allowed: on 1 Dec 2026 the lead decided that SpruceX counts as development, so the sprucex label accepts mock identity; a test and the runtime guide say so. (P-03)
4. A real access-level test: requests with two different mock groups under a development label get different access, through the real mock request context and the access check. (P-04)
The runtime guide must match the code on all three points: refusal at start-up, a missing label refused, SpruceX allowed.

Check
1. Scope. The new head and the base. Was the branch rebased on main or merged with it since db9d422? List the files changed since db9d422 and flag any change outside ASKTD-99.
2. The four items and the guide. For each item, say fixed, partly fixed or not fixed, with file and line. Repeat the start-up table of the first review at the new head: development, another label, a missing label, an unknown label and sprucex, each with mock identity on, and then mock identity off. For each case: does start-up stop, with which message, and does /health answer?
3. The sandbox label. After the fix of item 2, where does the development sandbox get an explicit label, so that mock identity still works there? If the label must come from a deployment setting outside the repository, say so and name the setting and the value it needs. Answer the same for SpruceX.
4. The access-level test. Does it go through the real mock request context and the access check? In the disposable worktree only, make the mock groups stop reaching the access check, show that the test then fails, and discard that change.
5. No regressions. Is the path for a signed token still unchanged? Can a request header still not turn mock identity on? With mock identity off, does start-up now refuse anything that a deployed application with today's settings would meet, for example a missing setting of the real sign-in? List everything that start-up now checks.
6. Tests. Run the new and changed tests against the base code: do they fail there? Run the backend suite as CI runs it (no real SQL Server, no model) at the base and at the new head. Report passed, failed and skipped for both, every new failure, and each expected value that a test changed, old and new. The two static-serving tests in test_api_routes.py fail on Windows for a known reason, the Windows path separator, which pull request 28 handles; do not count them as new.
7. Other pull requests. List the files that this pull request shares with pull requests 23, 27, 28 and 29, and whether they conflict.

Report
Add a section "Pass 2", with the date and the new head, at the end of asktd-reviews/pr25-review.md. Give the state of P-01 to P-04, then the new findings, numbered from P-05, each with severity (Blocker, Major, Minor, Question), file and line, what you found, what is needed and done when. Mark each statement as verified (you ran or read it) or inferred.

Comment draft
Write asktd-reviews/pr25-comment-pass2.md in the lead's voice, first person, to the author, in simple and exact language. First line: the verdict (ready, or not ready yet). If anything remains: "Still needed", a numbered list, each item with a plain title without ids, what is wrong now, what to do and when it is done, and "Ref:" with the finding ids at its end. At most 30 lines. Do not ask the author to rebase; the lead decides the merge order.

On screen, at most 10 lines: the new head, the verdict, P-01 to P-04 each fixed, partly fixed or not fixed, the new findings by severity, the test counts at the base and at the head, and the answer to check 3.
