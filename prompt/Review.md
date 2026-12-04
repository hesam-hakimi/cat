PLANNING RECORD of the planning session - not a prompt for an agent.

# AskTD - Story workflow (ASKTD-79): build log, part 3 - the build of part 2

Started on 4 December 2026. It continues ASKTD_WORKFLOW_BUILD_LOG_PART2_2026-12-03.md in this folder, which is not changed any more. The plan is ASKTD_WORKFLOW_COMPLETION_PLAN_2026-12-03.md. Everything about the application repository is relayed by photo. Planning repository: branch HEAD 01d840012a00e581d8e68b34d7bc03817baf9a73; nothing was committed.

## Summary

- Step 1 of part 2 (B6) is built: the session reports all 14 checks as met, 269 tests passing, six commits, and draft pull request 33, which it opened itself on the base of the branch of pull request 24.
- Step 2 (B5, id AP-2026-12-04-01) is built: the session reports D1 to D9 as met and 336 tests passing in about 35 minutes. It stopped once at its start and went on after a word of the lead; why is not known yet.
- Step 3 is split in two. Step 3a (B9, id AP-2026-12-04-02) is built: readiness, the record of events and numbers, and room in the README and the skills; 395 tests passing in about 14 minutes. Two of its differences are corrected in the next step.
- The prompt of step 3b (B10) is with the lead since 4 Dec, with the id AP-2026-12-04-03: the lessons, and the two corrections.
- Pull request 28 was merged on 4 Dec. Pull request 24 is still open while the default branch moves; pull request 33 is stacked on it.
- From this prompt on, check L8 of the plan is in use: an id, one numbered list of rules (ASKTD_PLANNING_PROMPT_RULES_2026-12-04.md) and a script (tools/check_prompt.py).
- From the transfer note of the other thread, read on 4 Dec: pull request 31 with the four records of ASKTD-77 was merged on 3 Dec; and a note of the review of pull request 28 asks that two known-failure entries on the workflow branch are removed after that pull request is merged.
- Not known: the result of S2; whether pull request 24 is marked ready; by which of the two ways pull request 33 was opened.

## B6 - the result

Relayed on 4 Dec at 06:09 by one photo of the summary; the run time is not in the photo.

- The model: the session says that it cannot confirm its model family from inside. The picker in the photo shows the same model as the photos of C3, of the go step and of S1.
- Canary shown.
- The new branch was made from the head of the branch of pull request 24, in a worktree of its own.
- Six commits, as read from the photo: ac98f2f (findings, the stale rule by scope, the empty line), 91f84c5 (status, coverage of a correction, the return to the implement stage), 5c0b219 (the options of pr-create and pr-update, the dry run without a token), 8a99cdf (the token items of the setup check), deee56a (what changed since the last verification), 8c72f08 (documents).
- A1 to A8 and B1 to B6: each reported as met, each with a named test. The tests, by file: test_review_file.py for A1 and A7; test_story.py for A2, A3, A5, A6 and A8; test_verify.py for A4; test_gh_api.py for B1 to B4, with test_jira_api.py for B4; test_workflow_setup.py for B5; test_api_fixes.py for B6.
- Two notes of the session on its own result. A3: the limit of a correction to the files that the findings name is guidance of the skill and is not enforced by code; the code warns when the entry of a correction does not answer a blocking finding. B6: the check of the empty line applies to description files and not to the review file.
- Tests: 269 of the agent tools, all passing, in about 713 seconds.
- Differences that it reports: no new form of heading for a correction, because the plain form sufficed; the kinds blocking and note replace the old rule on Blocker, Major and Minor; the counting for A5 and A6 uses the structure of the log as it is; a new file docs/work/CORRECTION_PATH.md holds the detail that the skills point to; the command for A8 is named send-back and takes the words of the person, "send back".
- Line counts: README 344 of 350; the skills, of 120 each: intake 98, plan 72, implement 68, test 63, review 112, pull request 120.
- Pull request 33: a draft, its head the new branch, its base the branch of pull request 24, which is still open.
- git status --short is empty in the new worktree. The editor shows "3 files changed" with the buttons to keep or to undo.

How the planning session reads it:

- By section 3 of the plan the step is taken as built, and the re-check of step 5 uses the same list of checks. Nothing in the photo contradicts the report; nothing in it was verified either.
- The model. The planning session had asked for the model family that built part 1, in the chat and not in the prompt, which names no model. The picker shows the model of the final re-check. No harm follows if the rest is consistent: the remaining build steps of part 2 run on the model of B6, and the re-check of step 5 runs on the other family. Told to the lead.
- The buttons to keep or to undo: the work is committed and pushed, and undo would take it out of the working tree (the note of B4 in SETUP.md). Told to the lead: keep.
- Watch, with no change now: the limit of A3 is a sentence in a skill, rank 3 in the words of check L10.
- Room: the pull request skill is at 120 of 120 lines, the review skill at 112, the README at 344; SETUP.md was at 60 of 60 before this step. The prompt of step 2 therefore sends detail into files under docs/work/.
- The number 33 suggests that a pull request 32 exists. It may be the small pull request for the two skills, opened by S2; not confirmed.

## Events of the planning session since 3 Dec, 17:14 (check L8)

Each line: when; kind; what surfaced it; cost; source of the instruction; note.

- 3 Dec, 14:06 to 4 Dec, 06:09; a result that was not relayed; the planning session, when the next photo came; cost not known; prompt AGENTIC_S2_PULL_REQUESTS_BY_AGENT.txt; asked for three times, no answer yet.
- 3 Dec, 23:53; a decision read from one word; the planning session; no cost so far; decision 18; the lead wrote "OK" and it was recorded as 18a with the request to correct it. No correction came by 4 Dec, 06:09.
- 3 Dec, 23:55; an error in its own record; the planning session, on reading its upload; no cost; the completion plan; in step 3 a paragraph stands directly under a list item, and the plan still says that pull request 31 waits. Both are corrected at its next update.
- 4 Dec, 06:09; a pick by hand that differs from what was asked; the planning session, from the picker in the photo; no cost if the re-check runs on the other family; an instruction in the chat and not in a prompt; see above.
- 4 Dec, 06:10; an input in another conversation, read late; rule 16 of the list, before the prompt of step 2; no cost; the transfer note of the other thread of 3 Dec, 17:30, updated on 4 Dec at 06:10; pull request 31 merged on 3 Dec, and the note on the two known-failure entries.

## Step 2 - the prompt (B5)

Prompt: prompts/agentic/AGENTIC_B5_CHECKS_FIRST_DOCUMENTATION_PATH.txt, id AP-2026-12-04-01, given to the lead on 4 Dec after 06:09. The script found no problem. It holds checks D1 to D9 and one report, D10. Against the draft list in section 4 of the plan it differs in these points:

- D5. A Story does not change the checklist of the reviewer. A blocking finding of a kind that the checklist does not have is marked in the review file, and a later step carries it over after the approval of a person. This is one of the two ways that the research report of 3 Dec leaves open. It needs no exception in the scope check, two Stories cannot collide on the same file, and it keeps the rule that a person admits a lesson (L4 and L9). The short way of the first draft, a line added in the correction round, is dropped.
- D2 now holds the old D9: no approval between implement, test and review, also in a correction round.
- D9 is the old D10, the copy of the environment file by decision 17a: only when the worktree has none, never over an existing file, nothing changed with the check option.
- D10 is new and is a report: the known-failure entries in the configuration of the verification, for the note of the other thread.
- D3: a check that proves wrong is changed only on the word of the person, with an entry in the decision log (finding P2-5).
- D6: the summary of a stage begins with the lines that the stage-end check prints, so that acceptance does not rest on the words of the session alone (condition 3 of the research report).
- The prompt asks the session to start its answer with the id.

## B5 - the result

Relayed on 4 Dec at 11:04 by one photo: 401 steps in 106 min 20 s; the editor shows +723 -92. The title of the chat and the first line of the answer carry the id AP-2026-12-04-01.

- Two messages of the lead stand in the chat before the summary. The first begins "in the same branch in the github copilot, it changed these" and is cut off in the photo; the second is "ok, then continue". So the session stopped at least once and went on after his word. What it had found, and what it did with it, is not in the photo. Asked of the lead on 4 Dec; report P1 of the next prompt checks the branch for files outside the folders of the workflow.
- The model: the session names its family and says that it cannot see the exact version. The picker shows the model of B6. Canary shown.
- Three commits on top of the last commit of B6, pushed: 714351e (the document check, the checks of a Story, the stage-end check, the report on known failures, documents), 335e5eb (the modules for D1, D2, D5, D8 and D9, and a correction of the empty-line check), ca8ac65 (skills and documents).
- D1 to D9: each reported as met, each with a named test. By file: test_check_scope.py for D1 and D5; test_story.py for D2; test_story_checks.py for D3; test_doc_check.py with nine seeded defects for D4; test_git_hooks.py for D5; test_stage_end.py for D6; test_workflow_documents.py for D7; test_gh_api.py for D8; test_workflow_setup.py for D9.
- D10, the report: four entries in the file of known failures, all added by commit 4c97e8b64281fbf6b4dcf62a1fbcc75e557e9426 and dated 26 Nov; two are marked known and two flaky.
- Tests: 336 run, all passing, in 2124.15 s, about 35 minutes. After B6 the 269 tests had taken about 12 minutes.
- Differences that it reports. First: D2, D8 and D9 build on what B6 gave. Second: the reuse for D4 showed that the empty-line check of B6 flagged a continuation line by mistake, and it corrected that. Third: a flat ban on changes to the checklist would have blocked this build step itself, so the ban holds inside the scope of a Story, and a commit outside a Story branch may change the checklist. Fourth: a document is a path that ends in .md, and the numbers that are taken are found by a pattern that the caller gives. Fifth: one missing empty line at line 75 of the README was left, because the README is at its limit.
- Line counts: README 350 of 350, SETUP.md 60 of 60; the skills, of 120 each: intake 114, plan 85, implement 76, test 72, review 102, pull request 120.
- git status --short is empty.

How the planning session reads it:

- By section 3 of the plan the step is taken as built; nothing in it was verified.
- The suite now takes about 35 minutes. Whether the check of the verification that runs it still fits its time limit is not known; the Major finding of the first re-check was of this kind. Report T1 of the next prompt asks.
- The README, SETUP.md and the pull request skill are at their limits, and the README fails the new document check in one place: two rules of the workflow collide. Checks H1 and H2 of the next prompt.
- "A document ends in .md": a documentation-only Story that touches a text file of another kind takes the full path of a code Story. Accepted for now.
- The stop and the two messages typed by hand are events (below).

Events of the planning session, added on 4 Dec (check L8):

- 4 Dec, between about 09:15 and 11:03; a stopped start and two steps by hand; the planning session, from the photo; cost not known; prompt AP-2026-12-04-01, most likely its rule to stop when the worktree is not clean or not at the head of its remote branch; what the session found is not known.
- 4 Dec, 11:04; a result that was not relayed, still open; S2; not asked again in the message of 11:10, so that the question is not repeated a fourth time. It comes up again when pull request 24 has to be merged, because pull request 33 is stacked on it.

## Step 3 is split in two

- Step 3a, B9: readiness (R1 to R3); events and numbers (checks L7, L8 and L1 of the plan, as E1 to E4); room in the README, SETUP.md and the skills (H1, H2); two reports, P1 on the commits and files of the branch and T1 on the time of the tests. Prompt: prompts/agentic/AGENTIC_B9_READINESS_AND_EVENTS.txt, id AP-2026-12-04-02, given to the lead on 4 Dec after 11:04. The script found no problem.
- Step 3b, B10: the lessons (L2 to L6, L9 and L10 of the plan).
- The reason: the list of step 3 holds 14 checks with new files, new commands and a new skill, and B5 with nine checks took 106 minutes. The plan allows a fifth build run for this (section 5).
- In E1 the surface "the planning session" of the research report is written as "an outside reader", so that the repository names nothing outside it.
- The open list of conditions and the list of triggers come with step 3b. They start with a neutral list, worded for the repository; the lead confirms or changes it at the first review (L13). The eight conditions of the research report stay in the planning files until he has read them.

## B9 - the result

Relayed on 4 Dec at 15:21 by two photos: 531 steps in 120 min 14 s; the editor shows +2357 -257. The title of the chat and the first line of the answer carry the id AP-2026-12-04-02.

- The model: not determinable from inside the session. The picker shows the model of B6 and B5. Canary shown. The worktree was clean and at the head of its remote branch before any change.
- P1: nine commits ahead of the branch of pull request 24, the six of B6 and the three of B5, with 5, 2, 5, 4, 2, 7, 13, 15 and 11 files. Every changed path lies under docs/work/, .github/ or scripts/agent/, or is the attributes file of git. The session says that it ran this report after it had started to edit and before it had committed anything, and not first as the prompt asked.
- Five commits, pushed without force: 837423d (a time stamp for entries), 3afe27a (events and numbers), 15f6ffd (readiness), bee9d6d (the skills, and the room of H1 and H2), 14fff18 (the first record of the workflow itself).
- R1 to R3: reported as met, tests in test_readiness.py. E1 to E4: reported as met, tests in test_workflow_events.py and test_stage_end.py. The record of the workflow is docs/work/_workflow/ with log.md and events.md, and this run wrote its own entry. E3 is done by the session in words and by no script: it listed five instructions of the prompt as events of the kind rule supplied from outside. H1 and H2: reported as met, tests in test_workflow_documents.py.
- T1: the time limit of the check is 1800 seconds. The suite took 850.5 seconds in this run. The slowest modules: test_story.py 271.8 s, test_check_scope.py 203.0 s, test_git_hooks.py 96.0 s, test_stage_end.py 63.2 s, test_verify.py 62.0 s.
- Tests: 395 passed, none failed.
- Differences that it reports: the Stories that depend on the Story and those whose text names its key are found by one search; the script knows one contradiction, a dependency that is not done, and leaves the rest to the reader; comments are read as id, date and hash only, never their text or their author; the unit of the hours and the formula for the share of hand-overs are its own definitions; for E3 it extended the rule of the README on a note after the command; the application map fails the general document check on two stale paths and was excluded from the test of H2; it did not read every named test file line by line; test_check_scope.py failed twice under concurrent load and passed twice alone.
- Line counts: README 310 of 350, SETUP.md 50 of 60; the skills, of 120 each: intake 110, plan 87, implement 80, test 72, review 102, pull request 110.
- git status --short is empty.

How the planning session reads it:

- Built, by its own report. Two of the differences defeat the purpose of a check, and the next prompt corrects them. First: comments are read without their text, so the brief cannot show what a note on a related Story says, and such a note was behind the failed review of 2 Dec (correction C1). This is also an error of the prompt: R1 said "reads the notes and comments" and did not say that their text has to reach the session. Second: the application map was excluded from the document check where it should have been corrected (correction C2).
- P1 found nothing outside the folders of the workflow. The question why the session of B5 had stopped was not answered; it is closed with this.
- The tests: the limit is 30 minutes; the suite took about 14 minutes in this run and about 35 in the run of B5, and one module failed twice under concurrent load. Under load the check can fail on time or on a flaky test. A point for step 5.
- The session did what E3 asks without a script. Whether a stage does it as reliably is a point for the re-check.

Inputs from the other thread, read on 4 Dec before the prompt of B10 (rule 16): its transfer note of 4 Dec, 11:10, updated at 12:45.

- Pull request 28 was merged on 4 Dec at about 11:20, and that note says that the two known-failure entries on the workflow branch can go. The branch of part 2 does not hold that merge yet, so the entries are removed in step 5, after the default branch is merged into it.
- The default branch moves: it holds pull requests 23, 28 and 31, and 29 and 25 are next. Pull request 24 is still open, and pull request 33 is stacked on it. Told to the lead on 4 Dec: pull request 24 should be marked ready and merged soon.

Events, added on 4 Dec after the result of B9 (check L8):

- 4 Dec, 13:20 to 15:21; a check reported as met whose difference defeats its purpose (R1, comments without their text); the planning session, from the differences in the photo; one check in the next run; prompt AP-2026-12-04-02, check R1, whose words were unclear.
- The same run; a document excluded from a check where it should have been corrected (H2); the planning session, from the differences; one check in the next run; a choice of the session.
- The same run; an instruction done out of its order (P1 not first); the session itself; no cost.
- 4 Dec, 11:10 to 15:21; a question to the lead that got no answer (why the session of B5 stopped); closed by the report P1.

## Step 3b - the prompt (B10)

Prompt: prompts/agentic/AGENTIC_B10_LESSONS.txt, id AP-2026-12-04-03, given to the lead on 4 Dec after 15:21. The script found no problem.

- Checks: C1 and C2, the two corrections; then L2, L3, L4, L5, L6, L9 and L10 in the numbering of the plan. L1, L7 and L8 of the plan were built in B9 under the names E4, E1 and E3. L11 of the plan, the seeded test, is part of L5. L12 and L13 follow after the second pilot, and L14 needs no build.
- L2 also takes over what D5 left: a blocking finding that the review file marks as a kind that the checklist does not have becomes a candidate.
- The two starting lists stand at the end of the prompt: seven conditions, worded for the repository, and the seven triggers of the research report. Each entry is marked as a starting entry; the lead confirms or changes the lists at the first review.

## Next

1. The lead runs B10 in a new chat on the model of the earlier build steps and sends a photo.
2. Then the prompt of step 4, the runner (B8).
3. Step 5: first the default branch is merged into the branch of part 2, the two known-failure entries are removed, and the tests are looked at under load; then the re-check on the other model family with the lists of B6, B5, B9, B10 and B8; one correction run; the description of pull request 33.
4. Pull request 24: marked ready and merged soon, by the lead and one approving review. After that pull requests 33 and 26 get the default branch as their base.
5. At the next update of the completion plan: the empty line in step 3, the state of pull requests 31 and 28, the final list of step 2, and the split of step 3.
