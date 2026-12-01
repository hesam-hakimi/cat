Build step B1 for ASKTD-79: approval in the chat, a gate check that explains, and a status command. The work goes into pull request 24.

Rules for this run
- Work on the branch of the Story workflow, the head of pull request 24. If the working copy is on another branch, switch only when the working tree is clean; otherwise stop and tell me.
- Do the work in this session, without subagents. Change nothing in the application. No write to Jira or to the pull request; the push at the end is the only outside write.
- Never open, view, search, list or print an environment file, with any tool or command. The canary file scripts/agent/hooks/canary.env is the one exception: read it once with your file tool and tell me "refused" or "shown". Go on in both cases: the lead accepts a session without the guard (decision of 30 Nov 2026).
- Read first: scripts/agent/workflow_contract.py, scripts/agent/check_scope.py, their tests, docs/work/README.md and the six stage skills. Where the code as built differs from what this prompt assumes, keep the conventions of the code and name the difference in your summary.
- Python standard library only. Unit tests for everything new, beside the tests that exist and in their style. Commits with ASKTD-79 in the subject.

Decided by the lead on 30 Nov 2026 (the README gets both sentences)
- A person approves a stage in the chat with the one word "approve"; no other answer is an approval.
- A command then writes the gate line. The agent runs it, and only after that word.

1. A gate check that explains (the gate parser and check_scope.py --require-gate)
- When the gate that is asked for does not count, print, after the line that is missing, each line of the log that looks like an attempt at a gate line, with its line number and the reason why it does not count. Tell these reasons apart: the word GATE not in upper case; an unknown stage word; the gate of another stage; indentation, or text before or after; the form of the initials; not a calendar date; a date outside the rule below; a missing or wrong scope part; inside a code fence; cancelled by a later log entry, with the line number of that entry.
- New rule for the date: a gate line counts only when its date is not earlier than the day of the entry it approves and not later than today, in the clock that the log headings use.
- New rule for log headings: a stage field that begins with a stage name and goes on with other words counts as an entry of that stage. A stage field that names no stage counts as an entry of the same stage as the entry before it. Both are reported as warnings.
- Exit codes and the line for a passed gate stay as they are.

2. scripts/agent/story.py status <KEY>
- Read-only, no network. At most 10 lines, each beginning with a fixed label, so that a script can read them later:
  STORY: the key, the branch, and whether the working tree is clean
  LAST: the heading of the last log entry
  GATES: for each stage one of: ok, missing, does not count (with the reason of part 1)
  REVIEW: when a review file exists, the verdict, the reviewed commit, and whether the review is stale by the rule of the write scripts
  WAITING: one of: approval of <stage>; start of <stage>; blocked, with the first line of the BLOCKED entry; correction after a failed review; done, the Story is with the reviewers
  NEXT: the exact line a person types in the chat: the slash command of the next stage with the key, or the word approve
  USE: the agent to select for that stage, a Copilot session, and for the review a model of another family than the one that implemented
  WARNINGS: those of part 1
- Exit 0 when the record can be read, 2 for a wrong key or a missing record.

3. scripts/agent/story.py approve <KEY> --said "<text>" [--override "<reason>"] [--dry-run]
- It finds the pending approval itself: the gate of the last finished stage that has no gate line that counts; with the scope part for the intake, and as a scope-change line when scope.json has changed since its approval.
- It refuses with exit 1 and one sentence that says why, when: --said is not the word approve (case and surrounding spaces do not matter); nothing is pending; the last entry of the stage is BLOCKED; the working tree is not clean; the current branch does not carry the key; the initials are missing; the verdict of the review is FAIL. For a failed review only --override "<reason>" writes the override line, and only when --said begins with the word override.
- The initials come from the key "initials" in scripts/agent/local.json. Add the key to the example of that file and to the setup section of the README.
- It appends the line as the last line of log.md with the date of today, commits that one file with the subject "<KEY>: approve <stage>", runs the gate check for that stage, and prints the line it wrote, the result of the check and the NEXT line of status.
- --dry-run prints the line and writes nothing.

4. Skills, instructions and README (keep every file inside its line limit)
- Each of the six stage skills, first step after the canary: run story.py status <KEY>. When its NEXT line is not this stage, show the status and stop. This replaces reading the log to find out where the Story stands, and the separate gate check.
- Each skill that ends at a gate, last step after the summary: ask for the approval. With a tool that asks the person a question with fixed choices, use it with the choices "approve" and "changes needed"; without one, end with the sentence: To approve, answer: approve. When the answer is the word approve, run story.py approve <KEY> --said "<the answer, word for word>" and show its output. Any other answer is feedback: do not run the command.
- The never-list of the shared instructions, in place of the line on gate lines: never write or edit a gate line by hand, and never run the approval command without the person's word approve in the same chat.
- docs/work/README.md, the part on gate lines: the two decided sentences, the commands status and approve, and that a person can run the same approve command in his own terminal. A gate line typed by hand still counts when it is well formed.

5. Tests
- Among them the six wrong lines of the first pilot, each refused with its own reason: no space before the scope part; an indented line; the date 2026-11-2026; a line for plan where implement is asked for; "Gate implement: APPROVED by AB 2026-11-30"; a review line dated 2025-11-30 after a review entry of 2026-11-30.
- For approve: every stage, the scope part, the scope-change line, a failed review with and without the override, each refusal, and the dry run.
- All tests that exist still pass.

When all tests pass, push the branch without force. Then show me, in at most 15 lines: the canary result; what you built, file by file; the number of tests and their result; each difference between the code and this prompt; the commits; and the result of git status --short.
