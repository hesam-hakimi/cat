Build step B5 for ASKTD-79: checks that are written before the work, a short path for a documentation-only Story, a stage-end check in code, and a new worktree without a hand step. It is the second step of part 2 of the Story workflow.

This is a build step of the Story workflow itself, not a Story stage: no slash command, no gate and no Story record for ASKTD-79.

The id of this prompt is AP-2026-12-04-01. Start your answer with it.

Rules for this run
- Say in one line which model this session runs on, as far as you can tell.
- The branch of pull request 33 is checked out in a worktree of this repository: find its folder with git worktree list, whatever folder this chat was opened in, and work there. If that worktree is not clean or not at the head of its remote branch, stop and tell me. Change nothing in the other worktrees and nothing in the application. Work in this session, without subagents.
- Read scripts/agent/hooks/canary.env once with your file tool and tell me "refused" or "shown"; go on in both cases. Apart from the canary, never open, view, search, list or print an environment file, with any tool or command.
- Read first: docs/work/README.md, docs/work/CORRECTION_PATH.md, docs/work/SETUP.md, the six stage skills, story.py, workflow_contract.py, check_scope.py, verify.py with its configuration, workflow_setup.py, settings.py, gh_api.py, and their tests. Keep the conventions of the code, and name every difference between the code and this prompt in your summary.
- Keep every file inside its limit and raise no limit. Where a skill or the README has no room, put the detail into a file under docs/work/ that it names, and keep the rule itself in the skill.
- Standard library only. A unit test for every check below, without network. All tests of the agent tools still pass. Commits with ASKTD-79 in the subject.

The checks. The run is done when each of them holds. The re-check on the other model family will use the same list.

- D1. A Story is documentation-only when every allowed path of its scope is a document, and the README says which paths count as documents. The intake proposes it, the scope records it, and the first approval of the person confirms it.
- D2. Decided by the lead on 30 Nov 2026: a documentation-only Story has two approvals, and a code Story keeps every stop. The first approval is the brief: the intake and the plan run in one start and stop once, and the summary at that stop quotes what is approved, namely the goal, the checks of the Story (D3), the files that will change, the decisions that apply, and that the Story is documentation-only. The second is the approval of the outside writes, as today. Between the two, the implement, test and review stages ask for no approval, also in a correction round; the stop for the review session on the other model family stays. The status command and the approval command follow this.
- D3. The plan stage writes the checks of the Story before the implementation: a list with ids in the work record, each decidable by a script or by a reader, with the parameters of the script checks in a form that the script reads. The lines of the checklist of the reviewer that apply go into that list. The implement stage runs the checks before it ends and does not end while one fails; the test stage runs them again; the review traces each of them. A check that proves wrong is changed only on the word of the person, with an entry in the decision log.
- D4. For a document a script checks this: every link and path that the document names exists; headings and numbering have no gap and no duplicate; the counts that the plan names hold; the words that the plan forbids do not occur; an empty line stands before every heading and list; no line ends in whitespace; each row that the plan requires in an index is there. Five seeded defects fail it, each in a test of its own.
- D5. The checklist of the reviewer is a file of the repository that the plan stage and the review stage read. A Story does not change it. A blocking finding of a kind that the checklist does not have is marked so in the review file; a later step of this work carries it over after the approval of a person.
- D6. A stage-end check in code runs before a stage shows its summary or asks for an approval. It checks that the working tree is clean and has no untracked file, that the commits of the stage are named, that the log entry is inside its limit and has its model line, and, for the implement and test stages, that the checks of the Story pass. It prints these facts. The summary of the stage begins with the lines that it prints, and a failed check blocks the summary and says what failed.
- D7. The work record is folded in the difference view of a pull request, by an attribute of git.
- D8. The intake reads the open pull requests through the GitHub client for numbers that are taken, such as the number of a decision record. Without a token it says so and goes on.
- D9. Decided by the lead on 3 Dec 2026: when a worktree has no environment file, the setup command copies it from the main worktree, or from another worktree of this repository if the main one has none, byte for byte and without reading or printing it. It never overwrites an existing environment file. With its check option it changes nothing and says what it would do. The token items of the setup check then say present or missing. The tests use a made-up file in a temporary folder.
- D10. A report, not a check: the entries for known failures in the configuration of the verification, what each one names and which commit added it. Change none of them.

Then
- Run all tests of the agent tools, and give their number and the run time.
- Commit, and push the branch without force. Write nothing else to GitHub or to Jira.

Show me in at most 25 lines: the id of this prompt; the model; the canary; the commits; for each check D1 to D9 the word met or not met, with the test that shows it; the report of D10; the number of tests and the time; each difference between the code and this prompt; the line counts of the README, of SETUP.md and of the six skills; and the result of git status --short.
