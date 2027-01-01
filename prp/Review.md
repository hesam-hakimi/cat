Put the code of CURRENT into NEW as one commit, without the history of CURRENT, on a branch of its own. Two steps: step 1 stays on this machine and ends with a preview; step 2 pushes, only after I write go.

Same chat, same rules as my first prompt on names, secrets and environment files: never open, print or search an environment file, do not list or print environment variables, and write no name or id of a host, resource, person, organisation or repository. Two things are new: in your clone of NEW you may now write, and in step 2 you may push one branch. CURRENT and GUIDE stay read only. This is not a Story stage: no slash command, no gate, no log entry. If a hook or a server refuses something, do not work around it: give me one line and stop. The hook refuses a command that contains the name of an environment file, so never write that name or a pattern for it in a command.

Why in this form
- The history of CURRENT holds an old environment file, so no commit of CURRENT may become a parent of the branch or reach the remote of NEW.
- The pipeline of CURRENT would publish from NEW under the same name and version and deploy to the same sandbox. So NEW gets only the check of a pull request now. Publishing comes later, as a step of its own.

Step 1, on this machine
1. Fetch the head of the default branch of CURRENT again, as in my second prompt; its history has to contain 1a0a1da. This is the source commit. Fetch NEW too, and start the branch feature/ASKTD-81-code-import in your clone from the head of its default branch. If that head holds more than the four starter files that you named, or if this branch is already there on the remote, stop and tell me.
2. Put the whole tree of the source commit into the branch: tracked files only, each with the same content and mode. Build it in the index and not through a folder: in your clone of NEW fetch this one commit from the local folder of CURRENT, by its id, with depth 1, without tags and without adding a remote; then load its tree with git read-tree. Use no git archive, no folder copy, and no git add of a folder or of everything: on Windows they change line endings and modes and lose files.
3. Then these differences, in the index, file by file, and no other:
   a. CODEOWNERS and the caller of the update workflow stay as they are in NEW, at the path that they have there. If CURRENT holds its own at another path, it does not come along.
   b. Of the other workflow files of CURRENT only the caller for an open pull request comes along. Leave out snapshot, snapshot-cd, release-artifact, release, aacdf and ct-selection.
   c. The root configuration file of the pipeline is the one of NEW. Only its block deploymentOrder, whether missing or empty there, becomes the one of CURRENT, with active set to false for every entry. If an entry has no key active, stop and tell me.
   d. The note for the first setup is removed.
4. Commit once, with the message: ASKTD-81 Import the application code without history. Name the source commit in the body, by its id alone. If git has no name and address for the commit, stop and tell me; invent none.
5. Prove it. If a proof fails, build the same single commit again; add no second one.
   - the branch is exactly one commit ahead of the default branch of NEW, and that commit has one parent, the head of NEW;
   - path, mode and blob id of every file are the same as in the source commit, except for the files of 3; list these exceptions;
   - the root configuration file differs from the one of NEW in deploymentOrder alone; give each entry with its value of active, and X for a part that names a resource;
   - no environment file is in the tree, example files apart: print the plain list of the files whose name starts with a dot, and pick from it by reading;
   - every workflow file in the tree with its triggers, and any other file that starts work by itself. None may start at a push, at a closed pull request or on a schedule; if one does, name it as a stop. Say whether the update caller could bring the callers of 3b back.

Then look, without a change, at what still points to CURRENT
6. The configuration of the code scan: does its project key or name belong to CURRENT, so that the check in NEW would write into the scan project of CURRENT? Give the key of the setting, not its value. If it does, write HOLD in the first line of the preview.
7. The caller for an open pull request: its event, its types, the branches that it listens to and whether the default branch of NEW is among them, a condition on a draft, the inputs, secrets and variables that it passes on by name, and whether it names CURRENT. Whether NEW has the branch that development.branch names.
8. Scripts, settings, skills and hooks that would push, open a pull request or change something in CURRENT by its fixed name when somebody works in NEW: one count for each group and at most eight file names. Change none of them.

Preview
Show me at most 32 lines of at most 140 characters, plain text, by number, no table and no code block: the source commit, the head of NEW, the count of files, the proofs of 5 one by one, 6 to 8, and the title and the description that you would give the pull request, the description in at most five lines. If it does not fit, shorten 8 first, then 7, and never 5 or 6. Close with the count of entries of git status --short in the folder of this chat, before and after. Then stop and wait. My go counts only for the last preview that you showed. If I ask for a change, amend the one commit, prove it again and show the preview again.

Step 2, only after I write go
9. Push this one branch to NEW by its name, without force and without tags. If a secret scan of the server refuses the push, give me the file and the kind, and stop.
10. If 6 ended with HOLD, open no pull request: a draft starts the check too. Otherwise open one from the branch to the default branch of NEW, as a draft, with the title and the description of the preview. Use only a tool that is already signed in for this: ask me for no token, and take none from the stored sign-in of git or from a file. If there is no such tool, say so and leave out 11: I open it in the browser.
11. Merge nothing, close nothing, start no workflow by hand. Look once, after about ten minutes, at the checks of the pull request, if you can read them.
Show me at most 8 lines: the id of the commit on the remote, whether you opened a pull request and if not why, and if you did, its number, the checks with their state, and the first error of a red one in your own words, without names. Then stop.
