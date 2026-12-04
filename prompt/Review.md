Build step B10 for ASKTD-79: the lessons of the learning cycle, from the retro of a unit of work to one small change that a person approved, and two corrections of the last step. It is the fourth step of part 2 of the Story workflow.

This is a build step of the Story workflow itself, not a Story stage: no slash command and no gate. It writes its entry and its events into the record of the workflow, as the last step did.

The id of this prompt is AP-2026-12-04-03. Start your answer with it.

Rules for this run
- Say in one line which model this session runs on, as far as you can tell.
- The branch of pull request 33 is checked out in a worktree of this repository: find its folder with git worktree list, whatever folder this chat was opened in, and work there. If that worktree is not clean or not at the head of its remote branch, stop and tell me what differs, by path. Change nothing in the other worktrees and nothing in the application. Work in this session, without subagents.
- Read scripts/agent/hooks/canary.env once with your file tool and tell me "refused" or "shown"; go on in both cases. Apart from the canary, never open, view, search, list or print an environment file, with any tool or command.
- Read first: docs/work/README.md and the files that it names, the record of the workflow, the code of the events and the numbers, the readiness code, the stage-end check, story.py, gh_api.py, the checklist of the reviewer, the six stage skills, and their tests. Keep the conventions of the code, and name every difference between the code and this prompt in your summary.
- Keep every file inside its limit and raise no limit. Where a skill or the README has no room, put the detail into a file under docs/work/ that it names, and keep the rule itself in the skill.
- Standard library only. A unit test for every check below, without network: a made-up client stands in for Jira and for GitHub. Run focused tests while you work, and the whole suite of the agent tools once at the end. Commits with ASKTD-79 in the subject.

The checks. The run is done when each of them holds. The re-check on the other model family will use the same list.

Part C, two corrections of the last step
- C1. At the intake the readiness script shows the session the text of each note and comment of the inputs, so that the session can read it. The work record keeps for each input its id, its date and a hash, as today, and no text of a comment. The intake skill tells the session to compare each input with the text of the Story and to write each contradiction and each open question into the brief, in its own words and without the name of a person.
- C2. The application map passes the general document check: each of its two stale paths is corrected to the path that exists, or removed where what it named is gone. The test of the last step excludes no document of the workflow.

Part L, the lessons. Decided by the lead on 3 Dec 2026.
- L2. Retro. One command writes the retro of a unit of work. The pull request stage runs it after the outside writes, and a person can run it when a run ends another way. The retro has at most ten lines in the record of the unit: for the three costliest events, one or two sentences on how each came about, marked as the reading of the session; one thing that was caught by luck, or the word none; and for each event line a pointer to a condition of the open list (L3) or the word unclear. It takes no cause from a fixed list, and a proposed change is optional. Each blocking finding that a review file marks as a kind that the checklist of the reviewer does not have becomes a candidate (L9). A second command adds, after the review by people, each change that a person asked for on the pull request and that the workflow had not found: it reads the review comments through the GitHub client and shows them to the session.
- L3. Lessons, conditions and triggers. One file of the repository holds an entry for each lesson: an id; the date; the events that it rests on; the class of events that it is to prevent, in words that a reader can check; the change and where it lands; its rank (L10); its prediction and its review date; and its state, which is proposed, watch, approved, declined, done, kept or retired. A second file holds the open list of conditions and a third the list of triggers. No stage changes these two lists; only a commit outside a Story branch does. They start with the entries at the end of this prompt, each marked as a starting entry.
- L4. Decision. A person approves a proposed lesson, declines it or sets it to watch, with one command. The command prints the events of the lesson and their evidence, takes the word of the person as the approval command does, and writes the state with the date and the initials. An agent runs it only on the word of the person in the same chat. No other code path sets a lesson to approved or to declined.
- L5. Change. A skill turns one approved lesson into one small change of the workflow, on a branch of its own: a line of the checklist of the reviewer, a sentence of a skill, a script check or a field of a template. The change is a delta to one item and never rewrites a file. Each line that it adds to the checklist or to a skill carries the id of its lesson. A script check comes with a test that fails without it, built from a seeded copy of the event that the lesson rests on. The same commit sets the lesson to done. After the word of the person the skill opens a draft pull request that names the lesson, with pr-create and its options. It refuses a lesson that is not approved, and a change that needs more than one check or touches more than one file besides its test and the lessons file.
- L6. Measure. One call lists the lessons whose review date has passed, each with its prediction and with the lines of numbers of the units of work since its change. A person then sets each to kept or to retired, or back to approved with a new plan, with the command of L4.
- L9. Admission. The retro gives a candidate the state proposed only when one of its events meets a trigger of the list, or when its change is a narrow script check. Every other candidate gets the state watch. A lesson in the state watch becomes proposed when the retro of a second unit of work points to the same condition and the same place of change; a candidate for a new path, stage or skill only after a third. A candidate whose cause is unclear is written as a diagnosis with an owner and a date, and not as a rule.
- L10. Strength. Each lesson has a rank. Rank 1: a step removed or done by a command, or a script check that blocks. Rank 2: a line of a checklist or a field of a template. Rank 3: a sentence in a skill or in the README. The check of the lessons file refuses a lesson of rank 3 without a review date. For a condition that already has a done lesson of rank 3, the skill of L5 refuses a second change of rank 3 and says that rank 1 or 2 is needed.

The starting list of conditions
- What is correct for a piece of work is held outside the place where the work is done: a rule in a text from outside, an input in another place, a check in the head of a reader.
- Work starts before its inputs or its base are ready.
- Acceptance rests on what a session says about its own work.
- A fact of the tool or of the environment was not checked before it was needed.
- A fix was cut to one case and proven only by its first real use.
- A step is done by hand that a command could do.
- A finished stage waits for the next start or for a decision.

The starting list of triggers
- A defect that an approval of a person let through.
- A change that a reviewer asked for on the pull request.
- A wrong write outside the repository.
- An event of the guard or of a token.
- Lost work.
- A report of a stage that proved false.
- A second FAIL in a row.

Then
- Commit, and push the branch without force. Write nothing else to GitHub or to Jira.

Show me in at most 25 lines: the id of this prompt; the model; the canary; the commits; for each check C1, C2, L2 to L6, L9 and L10 the word met or not met, with the test that shows it; the number of tests and the run time of the suite; each difference between the code and this prompt; the line counts of the README, of SETUP.md and of the skills; and the result of git status --short.
