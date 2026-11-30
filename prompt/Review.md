Changes first, then go.

1. In docs/work/ASKTD-77/pr-description.md change these four places and nothing else:
   - "For the reviewers", the line on drafts: Statements beginning `Proposed:` are drafts: tell me where you disagree.
   - "Requirement or issue link": the Story key as plain text, with the path of story.md beside it and no link. A relative link does not work in the description of a pull request.
   - "Migration steps". The present text says the reverse of what holds. Write: None for the application. This pull request is based on the branch of the Story workflow and is not merged before the pull request of that branch. A conflict in the ADR index is resolved by keeping all rows.
   - "What was done instead": "The agent review" in place of "The independent review".
2. The review gate line of the log carries the year 2025. That is a typing error of mine: I gave the approval on 30 Nov 2026. Leave the line as it is. Record this in one sentence in the log entry of this stage, without quoting the line.
3. Commit the two files. Then go: push the branch, show me the four changed places and the result of the push, and stop. I open the draft pull request by hand.

When I answer "created":
4. pr-update with the description, then review-post, then the Jira transition and the comment.
5. Add the results to the log in at most 8 lines, with status-set named as the step that follows. Commit and push.
6. status-set comes last, so that the status sits on the last pushed commit. Its result goes into your summary, not into the log: no commit after it.
Then show me the summary of at most 8 lines that my first message asks for.
