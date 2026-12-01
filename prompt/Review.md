# AskTD - Story workflow (ASKTD-79): review of the pilot research, gaps and execution plan, 30 November 2026

Written on 30 November 2026 by the planning session that ran the pilot on ASKTD-77, after the lead judged the workflow "not automated". Basis: the research report of the same day (research/ASKTD_WORKFLOW_AUTOMATION_RESEARCH_2026-11-30.md), the notes behind it, the inventory of the workflow as specified (research/ASKTD_WORKFLOW_INVENTORY_2026-11-30.md) and the state document of the pilot (ASKTD_PILOT_77_STATE_2026-11-30.md in this folder). Where this plan and the report differ, the plan counts.

Everything about the application repository is relayed by photo. Names of editor settings come from web pages that were read through a summarising tool and are unverified. Nothing proposed here is built. Planning repository: branch HEAD 01d840012a00e581d8e68b34d7bc03817baf9a73; nothing was committed.

Status on 30 Nov, 22:45: decisions 1, 2, 3, 4 and 6 are taken (section 7). Open: decisions 5 and 7, which wait for E1, and decision 8, which comes after M1. The check E1 is with the lead and has not run; it is the next step.

## 1. The answer

- The report is complete, and its diagnosis holds: the workflow automates the inside of a stage and nothing between stages. The lead and an outside planning session were the driver.
- For five files: 24 prompts written outside, about 23 pastes into 17 or more chats, 105 or more photos, 7 approvals typed by hand with 6 wrong lines, 1 pull request opened by hand.
- The fix needs no new infrastructure: scripts, skill texts and templates on the workflow branch.
- The plan of the report changes in six places (section 2).
- Execution: one read-only check, then four milestones in about 20 to 25 agent runs. The four records of ASKTD-77 go to the default branch in a small pull request of their own and do not wait for the workflow (decision 3).
- Next: the lead asks the reviewers on pull request 26, runs the check E1 and takes the open decisions of section 7, one at a time. The status line above says where this stands.

## 2. Review of the report

What holds, checked against the notes and the record:
- The numbers of the pilot: 74.7 hours on the calendar, about 3.5 hours of agent time, about 20 agent starts of which 4 changed a deliverable, 19 rework events.
- The four groups of causes: the design of the workflow (the largest), limits of the tools, decisions that were missing or changed, and errors of the planning session (3 of the 19 rework events, the costliest among them).
- What worked and stays: the review on another model family with a trace of every deliverable, the lead's read of the content before a gate, dry runs and a stop before the first outside write, scope control, limits with a number.
- The direction: order and state go into code and the model works inside a step; repository files first.

What this review corrects or adds:
1. Plan corrections: two runs, not three; the second had three versions of its prompt. Corrected in the report and in the state document.
2. The baseline. 74.7 hours is calendar time. For about 55 of them the Story waited while the lead took decisions on other work. The attended time was about 13 hours (estimate from message times: about 3 on 27 Nov, 1.5 on 29 Nov, 8.5 on 30 Nov). The next pilot is compared with that.
3. The guard. Two leads rank first, and the ready diagnosis G1 asks for neither.
   - The session type. The note of 26 Nov says that the hook acts only in sessions of the Copilot harness and that new chats opened on the Local harness by default. G1 takes it as given that the three silent runs were sessions of the Copilot harness; the record does not show that this was checked.
   - The editor build. A bug report of the editor, closed on 21 Nov, describes repository hooks that never ran in trusted folders on Windows on one build ([VS Code issue 345931](https://github.com/microsoft/vscode/issues/345931)). The editor showed a waiting update on the morning of 30 Nov, and the guard acted in every start after that; whether the update was installed is not known.
   - G1 would stop at its first step today, because the guard refuses again. The check E1 replaces it.
4. The driver. The report keeps a person as the driver until its last step: 4 to 6 session starts for each Story. Here a runner comes earlier and in two parts (package B8).
5. Where the good rules live. The trace in the review, the stop before the outside writes, the summaries that quote what is to be approved, the rules for a documentation-only Story and the section for the reviewers in the lead's voice all came from the 24 prompts. None of them is in the repository. Moving them into the skills is a package of its own (B2).
6. Missing in the report: how the changes are built and re-checked, rules for the planning session itself, and the correction run that the records of ASKTD-77 will need after the review by the team.

## 3. Gaps

| # | Gap | In the pilot | Closed by |
|---|---|---|---|
| 1 | Nothing in the repository says or starts the next step | 24 outside prompts; about 23 pastes; 17+ chats | B1, B8 |
| 2 | An approval is text typed by hand, and the check does not explain | 6 wrong lines at 5 of 7 gates; the year 2025 accepted; 2 stopped starts | B1 |
| 3 | The lead's decisions are not where agents read them | 2 plan corrections; the failed review, about 2 h 20 min | B2 |
| 4 | The rules that worked live in outside prompts | every kickoff carried notes in the lead's name | B2, B3, B5 |
| 5 | Model and session type are picked by hand and recorded nowhere | 1 review on the author's family; 1 stop on a misread rule | B2, E1 |
| 6 | The guard is one hook whose state nobody sees | silent in 3 runs; an exception in every kickoff since 29 Nov | E1, B4 |
| 7 | One path, sized for code | verification ran nothing; 4 runs for a few sentences; 38 commits; a log of 1,077 lines | B5, B6, B7 |
| 8 | Outside writes cover the default case and appear under the lead's name | pull request by hand; 280 lines posted; no reviewer asked | B3; asking the reviewers stays with the lead (decision 6) |
| 9 | Results leave as photos to an outside checker | 105+ photos in 27+ messages | kept by decision 4; made smaller by B2 |
| 10 | Tried once: documents only, one person | no code Story; no second user | M4 |
| 11 | Facts of the environment are unknown | the built files were never read; session type, policies | E1 |
| 12 | The planning session erred too | 3 rework events | section 8 |

## 4. Target

| For one Story | Pilot | After M1 | After M2, documentation | After M3 |
|---|---|---|---|---|
| Session starts | 17+ chats, about 23 pastes | 6, each a printed line | 4 | 2, or 1 (notes on B8) |
| Approvals | 7 typed lines and "go" | 5 by one word in the chat, and "go" | 2 by one word in the chat | 2 by one word in the chat |
| Outside prompts | 24 | none for a stage start | none for a stage start | none for a stage start |
| Photos | 105+ | one round at each stop | 2 rounds | 2 rounds |
| Pull request | by hand | by the stage | by the stage | by the stage |

- The counts for M2 and M3 are those of a documentation-only Story under decision 1, as the lead took it on 30 Nov. A code Story keeps all five approvals in its first pilot, each by one word in the chat (decision 2).
- By decision 4 the outside planning session keeps checking the result from photos at each stop: the brief (scope, plan, decided statements quoted in full), the review verdict, the description. Then, as today: the review by people, the lead's decisions, the merge.

## 5. Execution plan

How the work is done:
- All changes belong to ASKTD-79 and its branch. The planning session writes one build prompt for each package. The lead runs it in a new chat. The agent builds with unit tests in the same run and answers in at most 15 lines, so that one photo is enough.
- After each milestone, one re-check on the other model family, as in November.
- One package at a time, in the order below.
- The changes are built with build prompts, as the workflow was. Running them through the workflow itself would need Stories of their own and is an option for the second pilot (decision 8).
- Size, corrected on 30 Nov: about 20 to 25 agent runs for the whole plan, of which 10 to 14 for M0 and M1. The first count of about 12 took one run for each package; in November nearly every build step needed one correction run, and the review on the other model family brought two rounds of corrections. A run takes about one hour on the clock. A large build step cost 250 to 520 credits in November.
- Time, as estimated for the lead on 30 Nov: M1 takes 2 to 3 full working days of his attention, or 4 to 6 working days at 2 to 3 hours a day. The review of pull request 24 by the team is assumed at 1 to 3 working days. So pull request 24 is merged on 4 Dec at the earliest and more likely in the week of 7 Dec. The whole plan to the end of the second pilot: 2 to 3 weeks on the calendar.

| Step | Package | What it does | Needs | Done when |
|---|---|---|---|---|
| M0 | E1 | Read-only facts: session type, editor build, the guard on three routes, a named agent as a subagent, the workflow as built | - | its answers are recorded in this document |
| M1 | B1 | Approval in the chat: the person who approves answers with one fixed word, and the agent then runs the approval command, which checks the state of the Story, writes the line with the date and the initials of that person and commits it. Any other answer is feedback and writes nothing. The check names a near-miss line and its fault. One status command prints where the Story stands, the exact next line to type, and the agent and session type it needs | E1 | the six wrong lines of the pilot are refused with a reason; a Story passes with no hand edit of the log; an answer other than the approval word writes no line |
| M1 | B2 | A decision log in the work record. The rules of the 24 prompts move into the skills: the order of commit, verification and evidence; line limits; the canary in plain words; the trace in the review; the model named and checked; summaries at a stop that quote what is to be approved and carry it in as few photos as possible | - | a stage starts from "command and key" alone |
| M1 | B3 | Pull request stage: base from the scope, title from the Story, dry runs and a stop by rule, status last, a short comment in place of the full review file. It requests no reviewer, and its summary names the roles the lead has to ask (decision 6) | - | the next pull request is opened by the stage |
| M1 | B4 | The guard fixed or bounded as E1 shows; one setup command; the open items of pull request 24 (note to the author of the older agents and skills, setup note, brief copy, final description) | decision 5 | an AI engineer gets from a fresh clone to a passing status with one command |
| M2 | B5 | A check for documents and a documentation path in the test and review stages. The scope proposes that path when every allowed path is a document, and the lead confirms it with the brief. The intake reads open pull requests for numbers that are taken | - | five seeded defects fail it |
| M2 | B6 | Correction path: a correction limited to the named findings, then a review of the difference since the last reviewed commit; two rounds, then a person. The stale rule looks only at the Story's own files. For documentation-only Stories now; for code Stories after their first pilot | - | a seeded Major finding goes from FAIL to PASS in 2 runs |
| M2 | B7 | A stage-end check in code; the work record folded in the difference view | B1 | a seeded untracked file blocks the summary |
| M3 | B8 | Runner: one start for each session. It asks the status command what is next, runs that stage, checks its end and goes on until an approval, a failed check or a change of model stops it | E1 | a documentation Story runs from the approved brief to the dry-run stop without a new chat |
| M4 | - | Second pilot: one documentation Story on the short path and one code Story on the full path, run by an AI engineer | decision 8 | the scorecard of section 9 |

Notes on B8:
- First part: the stages of one model family run in one session. The review needs the other family, so the runner stops and names the second session: 2 starts for each Story.
- Second part, only if E1 shows that a subagent on a named agent takes the model of that agent and sees the team rules: the review runs as a subagent, 1 start for each Story.
- With decision 2 the approval word is given in the same chat, and the runner goes on from there.
- Nothing builds on handoffs or prompt files: the editor retires the harness that runs them in February 2027.

Pull request 24 is marked ready after M1, with a final agent review on the other model family. M2 and M3 follow as small pull requests, or inside it if decision 7 says so.

## 6. The four records of ASKTD-77

- Now: the lead asks both AI engineers and the data engineer to review draft pull request 26.
- The review will change the records: proposals become decisions or change. By the workflow that is a return to the implement stage. It is the first use of whatever of B1, B2 and B6 is merged into the Story branch by then. That merge makes the old agent review stale, which does not matter, because a new review follows.
- Fallback when the review by the team ends earlier: the loop of 30 Nov (4 runs) with prompts from the planning session.
- The records do not wait for pull request 24 (decision 3, taken on 30 Nov): when the review by the team is done, a small pull request of their own brings the four records and the index to the default branch. Pull request 26 stays for the work record. Sprint 2 starts on 7 Dec, and the records are due before its planning.
- A formal stack of the two pull requests was looked at and does not help with the date: a pull request higher in a stack cannot land before the one below it.

## 7. Decisions for the lead, one at a time

1. Stops. a) every stage, one command each; b) two approvals for a documentation-only Story (the brief; the result before the outside writes), and all stops for a code Story in its first pilot; c) two approvals for every Story now. Recommended: b. In the pilot the reads that found defects sat before implementation, on the content, and before the first outside write; no correction is on record at either test gate. Decided by the lead on 30 Nov 2026, 22:09: b, in the words put to him: two approvals for a documentation-only Story, one for scope and plan and one before the outside writes; a code Story keeps every stop in its first pilot. For documentation-only Stories this replaces the rule of 25 Nov that the agent stops for approval at every stage. What a code Story keeps after its first pilot is decided after that pilot.
2. Who writes the approval line. a) the lead types it; b) a command the lead runs in his own terminal; c) an answer in the chat, written by the agent's side. Recommended: b. Decided by the lead on 30 Nov 2026, 22:14: c. What follows for B1 is proposed by the planning session and not decided by him. The approval word is "approve", and nothing else counts. Where the session has a tool that asks the person a question with fixed choices, the approval is asked through it. The command works out from the state of the Story which approval is pending, refuses when the stage is not finished or the working tree is not clean, takes the initials from the local settings of the developer, and prints what it approved. The rule of the never-list changes from "agents never write a gate line" to "an agent runs the approval command only after the approval word of the person in the same chat, and never writes or edits a gate line by hand". B1 tests whether a hook on the submitted prompt can record the person's own words, so that the command can check them; where that proof is missing, the person runs the same command in his own terminal.
3. Route of the four records. a) wait for pull request 24; b) a small pull request of their own. Recommended: b. Decided by the lead on 30 Nov 2026, 22:26: b, in the words put to him: after the review by the team, a small pull request of its own with only the four records and the index goes to the default branch, and pull request 26 stays for the work record. Before he decided he asked whether the pull requests can be stacked and how long M1 takes; the answers are in sections 5 and 6.
4. Who checks a stage result. a) the outside session from photos, as today; b) the lead reads the summary in the editor, the review on the other family cross-checks, and the outside session is called for a blocked stage or a second failed review; c) no outside session. Recommended: b. Decided by the lead on 30 Nov 2026, 22:29: a. As the planning session reads it, and as put to him for correction: the outside check happens at the stops of the workflow, which are every approval, a blocked stage and a failed review, and not after a stage that goes on by itself under decision 1. He did not object to this reading when he answered the next decision at 22:35. The decision log of the Story stays in B2 as a proposal of the planning session: a decision of the lead is written there, dated, on the day it is taken.
5. The guard before pull request 24 is marked ready. After E1.
6. What is posted under the lead's name, and who asks the reviewers.
   - First part, what the workflow posts on the pull request after the agent review: a) the full review file, 280 lines in the pilot; b) a short comment with the verdict, the reviewed commit and the path of the review file in the branch; c) no comment, the status only. Recommended: b. Decided by the lead on 30 Nov 2026, 22:35: b. The full review stays in the branch.
   - Second part, who asks the reviewers: a) the lead by hand; b) the stage requests the reviewers named for the Story when the lead approves the outside writes; c) the code-owners file, which does not act on a draft and has to be on the base branch. Recommended: b. Decided by the lead on 30 Nov 2026, 22:37: a. The rule that the workflow never requests reviewers stays. Proposed by the planning session for B3 and not decided by him: the summary of the pull request stage names the roles to ask, as the Story gives them, so that the step is not forgotten. Marking the pull request ready and the merge stay with a person.
7. What pull request 24 holds before it is marked ready. After E1 shows its size.
8. The second pilot: which Stories and who runs them.

Not reopened now: the three limits of 25 Nov (only Copilot Chat in the editor, no CI/CD, MCP off). E1 shows what policy allows. They come back if session starts are still the main hand step after M3.

## 8. Rules for the planning session

- No statement in the lead's name without a dated decision in writing. Where one is missing, ask.
- A rule that a stage needs goes into the skill by a build prompt, not into a kickoff.
- A changed decided statement is checked against every file of the Story.
- By decision 4 the planning session keeps checking results from photos, at every stop of the workflow. It writes no prompt for the start of a stage; it writes one for a correction, a blocked stage or a failed review.
- A correction it asks for names its source: the Story text, a dated decision of the lead, or the code. Where it has none, it is a question to the lead and not an instruction to the agent.
- This document carries the status of every package and is updated after each result.

## 9. Scorecard

Baseline: the pilot. Targets: proposals.

| Measure | This pilot | Next pilot, documentation-only |
|---|---|---|
| Attended time, first start to pull request | about 13 h (estimate) | half a working day |
| Agent starts | about 20; 4 stopped with nothing | 4, plus 2 for each correction round |
| Outside prompts and photos | 24; 105+ | no outside prompt for a stage start; one round of photos at each stop |
| Approvals | 7 typed, 6 wrong lines | 2 by one word in the chat, none wrong |
| Loop after a failed review | 4 runs, 69 min of agent time, 2 h 20 min | 2 runs for each round, 2 rounds at most |
| Work record | log of 1,077 lines; 38 commits; 15 of 20 files | every entry inside its limit; one commit for each stage; folded on the page |
| Model and guard | model recorded by no stage; canary shown in 3 runs | model recorded by every stage; canary refused in every run |
| Quality | first counted review: FAIL with 1 Major | findings of the reviewers that the workflow missed |

Speed is read beside quality. The review of pull request 26 by three people is the first data on what the workflow missed.

## 10. Not known

- The built text of the skills, agents, scripts, hook file and README.
- The session type and the editor build of each pilot run; why the guard was silent in 3 runs.
- Whether the editor honours a model named in an agent file, also for a subagent, and whether a subagent sees the team rules.
- What made the second review find the gap: the other family, the higher effort or the trace.
- The code path: tests that must fail without the change, known failures, frontend checks that cannot run on that machine.
- The lead's hands-on time; the credits of about 12 starts.

## 11. Next actions

| # | Action | Who |
|---|---|---|
| 1 | Ask the three reviewers on pull request 26; correct its title; look at "Migration steps" on the page | the lead |
| 2 | Run E1 in a new chat and send the photos. One look at the list of chats: which session type the three chats of 29 and 30 Nov had in which the guard was silent | the lead, the agent |
| 3 | Decisions 5 and 7 after E1; decision 8 after M1 | the lead |
| 4 | Build prompt B1, after E1 | the planning session |
| 5 | List of the rules in the 24 prompts, each with the skill it goes into, for B2 | the planning session |
| 6 | B2, B3, B4; re-check; final agent review of pull request 24; marked ready | the lead, the agents, the planning session |
| 7 | Correction of the records after the review by the team; then the small pull request of decision 3 | the lead, the agents |
| 8 | B5 to B8; second pilot | the lead, the agents, an AI engineer |

Waiting for the lead's word and not part of this plan: the correction of two sentences in the delivery record of 29 Nov in the planning repository; the four open questions of the note of 29 Nov; the inputs for Revision 9 of the delivery Stories.
