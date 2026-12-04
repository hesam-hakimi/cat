Build step B9 for ASKTD-79: a readiness check before the work starts, and a record of events and numbers for every unit of work. It is the third step of part 2 of the Story workflow.

This is a build step of the Story workflow itself, not a Story stage: no slash command, no gate and no Story record for ASKTD-79.

The id of this prompt is AP-2026-12-04-02. Start your answer with it.

Rules for this run
- Say in one line which model this session runs on, as far as you can tell.
- The branch of pull request 33 is checked out in a worktree of this repository: find its folder with git worktree list, whatever folder this chat was opened in, and work there. If that worktree is not clean or not at the head of its remote branch, stop and tell me what differs, by path. Change nothing in the other worktrees and nothing in the application. Work in this session, without subagents.
- Read scripts/agent/hooks/canary.env once with your file tool and tell me "refused" or "shown"; go on in both cases. Apart from the canary, never open, view, search, list or print an environment file, with any tool or command.
- Read first: docs/work/README.md and the files that it names, the six stage skills, story.py, workflow_contract.py, the stage-end check, the checks of a Story, jira_api.py, gh_api.py, settings.py, and their tests. Keep the conventions of the code, and name every difference between the code and this prompt in your summary.
- Keep every file inside its limit and raise no limit. Where a skill or the README has no room, put the detail into a file under docs/work/ that it names, and keep the rule itself in the skill.
- Standard library only. A unit test for every check below, without network: a made-up client stands in for Jira and for GitHub. Run focused tests while you work, and the whole suite of the agent tools once at the end. Commits with ASKTD-79 in the subject.

First a report, before any change
- P1. The commits of this branch that are not on the branch of pull request 24, each with its number of files. And whether any file outside docs/work/, .github/, .githooks/, scripts/agent/ and the attributes file of git differs between the two branches. If one does, show me its path and stop.

The checks. The run is done when each of them holds. The re-check on the other model family will use the same list.

Part R, readiness
- R1. The intake reads through the Jira client: the Story; the Stories that it depends on and that depend on it; the Stories whose text names its key; and the notes and comments of all of these. From the repository it reads the decision logs and the review notes that name the key. Without a token it says so, lists what it could not read, and goes on only on the word of the person.
- R2. The brief lists these inputs with their dates, each contradiction between an input and the text of the Story, and every open question. All questions are put to the person together, before the first approval, and each answer goes into the decision log in the words of the person.
- R3. The work record keeps the state of the inputs at the approval of the brief. At the start of the implement stage a script compares them again, through the Jira client. A changed or new input is shown, and the stage goes on only after the word of the person.

Part E, events and numbers. Decided by the lead on 3 Dec 2026: the workflow gets a learning cycle. This step builds its record; the next step builds the lessons.
- E1. A unit of work is a Story run, a build step of the workflow or a change that comes from a lesson. Its record holds a file with one line for each event. A line has the kind of the event (extra run, stopped start, return to the implement stage, FAIL, blocked stage, step by hand, wait, rule supplied from outside, late discovery, lucky catch); where it surfaced and what surfaced it (a script check, a stage on the other model family, a person at an approval, an outside reader, a reviewer, chance); its cost in runs and in hours of waiting; the source of the instruction (a skill, an outside text with its id, a decision with its id); and a pointer to the evidence. A script writes every line that it can derive from the log and from git. A stage adds the others. One command lets a person add an event that left no trace, and a stage that stops before it writes prints that command.
- E2. The workflow itself has a record of the same form for its build steps, without gates: one log entry for each build step, re-check or correction run, and the file of events. This run writes the first entry, its own.
- E3. A stage or a build step that is started with text beyond its command writes the id of that text into the first line of its log entry, if the text carries one, and lists each instruction of the text that its skill does not hold or that contradicts its skill. Each listed instruction is an event of the kind rule supplied from outside.
- E4. One call of the status command prints one line of numbers for a unit of work, from its log, its events and git: the session starts; the approvals; the correction rounds; the blocked stages; the returns to the implement stage; the time from the first entry to the pull request; the starts that carried text beyond the command; the steps done by hand; the hours that finished stages waited for the next start or approval; and the share of hand-overs that were accepted without a return. With an option it prints one line for each unit of the repository. The pull request stage writes the line into its log entry.

Part H, room
- H1. The README, SETUP.md and each of the six skills have room again: at least 40 free lines in the README and at least 10 in each of the others. Detail moves into files under docs/work/ that they name. No rule is lost, and every sentence that a test or a skill relies on is still found, where it was or in the file that now holds it. The missing empty line at line 75 of the README is corrected.
- H2. A test runs the general part of the document check (links and paths, headings, empty lines, whitespace at the end of a line) on the documents of the workflow and on the skills, and it passes.

A second report
- T1. The time limit of the check of the verification that runs the tests of the agent tools; the run time of the whole suite in this run; and the five slowest test modules with their times.

Then
- Commit, and push the branch without force. Write nothing else to GitHub or to Jira.

Show me in at most 25 lines: the id of this prompt; the model; the canary; the report P1; the commits; for each check R1 to R3, E1 to E4, H1 and H2 the word met or not met, with the test that shows it; the report T1; the number of tests; each difference between the code and this prompt; the line counts of the README, of SETUP.md and of the six skills; and the result of git status --short.
