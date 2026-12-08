Re-check C6 for ASKTD-79: a second reader for the last correction run of part 2 of the Story workflow, and then the description of pull request 33, written into a file and posted on my word.

This is a re-check with one outside write after it, not a Story stage and not a build step: no slash command and no gate. The re-check corrects nothing. It writes one short report, its entry and its events into the record of the workflow.

The id of this prompt is AP-2026-12-08-03. Start your answer with it.

Rules for this run
- This prompt is meant for a session that made neither the run AP-2026-12-08-01 nor the run AP-2026-12-08-02. If this chat holds one of those two runs, write one line that says so, and stop at once: I paste the prompt into another chat.
- Do not try to find out which model you run on, and do not list or print environment variables. For the model line of your own entry write the words not confirmed.
- The branch of pull request 33 is checked out in a worktree of this repository: find its folder with git worktree list, whatever folder this chat was opened in, and work there. Fetch first. If that worktree is not clean or not at the head of the remote branch of the same name, stop and tell me what differs, by path. Change nothing in the other worktrees and nothing in the application. Work in this session, without subagents.
- Read scripts/agent/hooks/canary.env once with your file tool and tell me "refused" or "shown"; go on in both cases. Apart from the canary, never open, view, search, list or print an environment file, with any tool or command.
- Change no file of the workflow and no test. The only files that you write are your report, your entry and your events, and in part B one file that git does not track. For a trial, use a scratch copy in a temporary folder outside the repository and remove it at the end.
- The only write to GitHub is the post of part B, and only on my word. For every other command that writes to GitHub or to Jira, use dry runs only. Do not use the command-line client of GitHub.
- Run one test process at a time: start no test while another test run is active.
- If a command is refused, try no other route: say in one line what was refused and what it leaves open.
- Work through in one turn up to the question of part B: give no interim report.
- If a commit that this prompt names does not exist, say so and take the one that the record of the workflow names.

What this is
The short re-check AP-2026-12-08-01 left two blocking findings, RC-1 and RC-2. The run AP-2026-12-08-02 answered both in one commit, the one that begins df6dcae, and it was made by the session that had written the report. So that commit needs a reader of its own: part A. If part A ends without an open blocking finding, part B writes the description of pull request 33, which is now the one pull request of ASKTD-79.

Part A, the reading
Read first: the report review-AP-2026-12-08-01.md and the answers file correction-AP-2026-12-08-02.md in the record of the workflow. For each check below answer MET, PARTLY or NOT MET, with the file and the test as evidence.
- V1. The commits of the branch since the one that begins 50ce023 are two and no more: the report of the short re-check, which begins 6f5a3e7, and the commit of the last correction run, which begins df6dcae. The head of the remote branch is that second commit.
- V2. RC-2. The command that writes the retro refuses a retro whose part on the costliest events does not cover each of the three costliest event lines of the unit, and where the unit has fewer than three, each of them. The place that describes the retro says how the events are ordered by cost and how a tie is settled, and the code orders them in that way. Run the three tests of the answer on their own, and show in the scratch copy that the two tests of a refusal fail without the correction.
- V3. The commit of the last correction run touches only the retro, its tests, the place that describes it, and the record of the workflow. Name every other path. It removed no test and weakened no body of an existing test.
- V4. RC-1. Against the commit of the default branch that begins 5fc8a72, each of the four paths of finding RC-1 differs by added lines only, and what the answers file says of each is true: three names of settings with empty values in the tracked example of the environment file in the root; three ignore rules; and one paragraph that points to docs/work/README.md in each of the two README files. The tracked example is a template and no environment file in the sense of the rule above; still print none of its lines, and say only whether every line of it that names a setting has an empty value.
- V5. The whole suite of the agent tools once, alone: give the number of tests and the run time; all pass. The last correction run reported 550 tests in 633 seconds.
- V6. The record of the workflow holds an entry and event lines for the run AP-2026-12-08-01 and for the run AP-2026-12-08-02, and the general document check passes for every document of the workflow.

The report of part A
Write one new file in the record of the workflow, review-AP-2026-12-08-03.md, in the form of the reports before it: for each check its answer and its evidence; for RC-1 and for RC-2 the word answered or not answered; and each finding with an id from RD-1 on, its kind, its file and line, what is wrong and what is needed. A finding is blocking when a check is PARTLY or NOT MET, when a test passes although the behaviour that it names is removed, or when a test fails in the run of V5. Every other finding is a note. The verdict is FAIL if and only if a blocking finding is open. Then write your entry and your events into the record of the workflow, with the id of this prompt in the first line of the entry. No file that you write gains a token, a host name, an e-mail address or the name of a person. Before you commit, run the document check of the workflow on what you wrote and correct what it reports there. Commit these files with ASKTD-79 in the subject and without a trailer, and push the branch without force to the remote branch of the same name. Rewrite no commit.

If the verdict is FAIL, show me the summary and stop: part B does not run.

Part B, the description of pull request 33
- B1. The token. Run the setup command of the workflow in this worktree, so that it copies the environment file from the main worktree where this worktree has none; it overwrites nothing. Then let the setup check say whether the GitHub token is present or missing, without a value. If it is missing, write the file of B2 all the same, leave out the dry run and the post, and say so: I paste the text myself.
- B2. The file. Write the description into one file that git does not track: in the folder that this worktree ignores for such texts, or else in a temporary folder outside the repository. Say where it is. The check of a description of the workflow passes on it.
- B3. The dry run of the update of pull request 33 with that file works and shows what would be sent.
- B4. The post, on my word. After the summary, ask me in one line for the word post, and wait. On that word: post the description with pr-update for pull request 33, and tell me in two lines what you did. Nothing else of the pull request changes: not its base, its draft state or its reviewers. If pr-update can set a title, set it in the same write to: ASKTD-79: Story workflow for Copilot agents. If it cannot, say so and change no code for it.

The description, in my voice
I am the lead of the team, and the text goes out under my name: first person, plain words, short sentences. Roles and no name of a person. No URL, no host name, no e-mail address, no token, and no name of a model or of a vendor: say a second model family. An id of a finding stands only after the word Ref: at the end of its item. An empty line before every heading and every list. At most 120 lines. Every statement rests on a file of this branch or on a report in the record of the workflow; where you are not sure of a statement, leave it out.

Take as its base the description of the first part: a file that git does not track, in the worktree of the branch of pull request 24, with the words pr-description in its name. Read it there, and change nothing in that worktree. Keep what still holds, in the order of the sections of the pull request template. If you do not find the file, write from the template.

What the description has to say:
- This one pull request holds the whole Story workflow of ASKTD-79: what was pull request 24, the small pull request 32 for two existing skills, and the second part with its corrections. I close those two after the merge. It changes no code of the application.
- What it adds, by group and with the folder of each: the stages and the runner, the scripts, the documents, the git hooks, and the record of the workflow.
- Every file that existed before and that this branch changes against the default branch, each with what changes: the files under .github/ that the first part edited; the tracked example of the environment file, the ignore file and the two README files, with three added lines each; and the two existing skills.
- A section for the author of the two existing skills: what was replaced and by what, without repeating a value, and the request to check that each skill still works.
- How to try it, in three steps.
- How it was checked: the suite of the agent tools, with its number of tests, alone and beside a second test process; the re-checks by a second model family, with the names of their report files; the 22 blocking findings of the first three reports, each corrected or answered; the result of part A of this run; and the notes that stay open, one line each.
- What it does not enforce, and its known limits, as far as the code and the documents say so today. Among them: the hook that should keep a chat from reading the environment file does not act in every chat, and the model family of a stage is what the person says.

Show me in at most 24 lines: the id of this prompt; the canary; the commits since the one that begins 50ce023; for each of V1 to V6 its answer, with the reason where it is not MET; for RC-1 and for RC-2 answered or not answered; each blocking finding in one line; the number of notes; the verdict; the name of the report file and its commit; for part B whether the token is present or missing, where the description file is and how many lines it has, the result of the check of a description, and the headings of the description in one line; what was refused, or nothing; and the result of git status --short. Then put the question of B4.
