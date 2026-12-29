Pull request 40 (ASKTD-82): can the separate foreign key script of the Registry run on the database of the sandbox? Read only. This is a step of my review, not a Story stage. Work in the review worktree of this chat, at the head that you reviewed.

Why: your section "Facts on the existing three" says that the database has no foreign key of the Registry at all, and that the present rows pass the eight relationship foreign keys. It did not test the other ones, and the real tests of this pull request ran without any foreign key. I want both answered before a person runs the script.

Rules
- Read only. Do not run the script or any part of it, also not in a transaction that you roll back. Change no code, no test, no table and no row. No commit, no push, nothing to GitHub or to Jira. The only file that you write is the review file.
- Do not open, print or search any environment file (a file whose name starts with .env) in any folder, and do not list or print environment variables. The code of the application loads its settings by itself; you do not.
- From the database read the catalogue and the Registry tables only. Show no row and no value: only the words all, some or none.
- Mark each statement verified or inferred. A mistake in a command of your own is corrected and run again, at most three times. A refusal is one line, and you go on.

Questions
1. The list. How many foreign keys does the script define at this head, how many of them are in main's version of the script, and which tables do they cover?
2. Can each one be created? For each: both tables and all columns are there, the types and lengths agree, the columns that it points to have a primary key or a unique constraint, and no present row breaks it. Name each one that fails, and the one at which the script would stop.
3. The writes. With all foreign keys in place, does every write still work? Read the order of the statements, at this head and on main, in each path that inserts, changes or deletes rows of these tables: the metadata import, the publication, the relationship API and sheet, the repair of an unpublished revision, the migration command, the writes of Recipes, the clean-up of the opt-in tests, and the reset script. Name each place that would fail, with file and line.
4. Running it. Which schema does the script use, which right does it need that the application does not have, what does it change besides the foreign keys, and what does a second run do? Which statements would take it back?
5. When. Can a person run this version now, while main does not hold this pull request, or only after the merge? One line with the reason.

Add a section "The foreign key script" to the review file. Then show me at most 20 lines, plain text, no table: the answers 1 to 5; one line with your verdict, "can run now", "can run after the merge" or "would fail", with the reason; what is new for the author of this pull request, with file and line, or the word nothing; what was refused or failed, or the word nothing. Then stop.
