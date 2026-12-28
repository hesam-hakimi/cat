ASKTD-88, pull request 42: review the architecture that its prototype page proposes, by reading only. The first review compared the pull request with the Story; this one judges the design itself.

This is a step of my review, not a Story stage: no slash command, no gate and no entry in a record. Nothing of this design is approved, and nobody builds it before my decision.

Rules
- Change nothing on the remote and nothing in the existing working copies. Do not approve, merge or post anything on GitHub or Jira. Make no commit, push nothing, create no branch and no worktree, and check nothing out. The one thing that you write is the report file.
- Read with git commands, at the head of pull request 42 and at main; fetch only into references of your own for this review. Read nothing outside the repository except the folder asktd-reviews and the comments on the page of the pull request. Install nothing, run no code of the pull request, build no index and call no model from code.
- Do not open, print or search any environment file (a file whose name starts with .env) in any folder, and do not list or print environment variables.
- In everything you write: name a person by a role, never by a name. Write no host name, URL, e-mail address, user id, group name or token.
- Mark each statement verified (you read it; the report gives file and line) or inferred. Where the page does not say something, write "silent" and do not fill the gap yourself.
- If a command is refused, try no other route: say in one line what was refused and which check it leaves open, and go on with the next check.

What to read
- The whole prototype page, with the text that its scripts make, and any implementation plan in the pull request. Say when a commit last changed the page. On 16 December I discussed this design with the author, who agreed to change its last part, how the query is made: say whether the page is newer than that day.
- At main: the fallback lane as it is built, with its retrieval of metadata, the model gateway, the SQL policy and the trace; and the decision records 0014 to 0017.

Decisions that the design has to follow
1. A question goes to a Recipe first. The fallback lane runs only when no Recipe fits.
2. Tables, columns and relationships come only from the published Registry, and a relationship serves a join only when it is published and confirmed. Documents, and a graph made from them, explain: what a business term means and how a figure is calculated. They are no source of a table, a column or a join.
3. Record 0017: the fallback lane stays one LangGraph flow, and every model call goes through the model gateway. A retrieval tool supplies bounded evidence; it is no second orchestrator and no policy engine. The Registry tool and the verified-example tool come before a document tool, which stands behind a port of the application so that its technique can be replaced. Each tool is off by default during its trial. The trace holds no document text, no prompt and no SQL.
4. Generated SQL is checked against the published Registry, table by table and column by column, and then by the SQL policy: one read-only SELECT on tables that the user may read.
5. No SQLite in the application, and no new infrastructure is approved.
6. The stack that I named for this work on 15 December: Microsoft GraphRAG, its files on the storage account, and ChromaDB for retrieval. The environment with production data has no Azure AI Search; the development environment gets it later.
7. The user sees that an answer comes from the fallback lane and from which sources, and accepts it or not. An accepted answer is at most a candidate for a Recipe, which a person approves. Nothing publishes or activates itself.
8. No customer-level row in a document, an index, a log or a test.

Facts from the vendors, checked on 28 December; hold the claims of the page against them
- GraphRAG 3.3.0 has three built-in vector stores: LanceDB, Azure AI Search and Cosmos DB. ChromaDB needs an adapter that the team writes and keeps.
- It keeps its files on a disk, in blob storage or in Cosmos DB, and it reads PDF files through a converter.
- It has a query engine of its own: local search, which joins facts of the graph with passages of the text, global search, DRIFT search, and a basic vector search that is there for comparison.
- It needs Python 3.11 to 3.13, pandas 3 and numpy 2.4 or a later 2.x.
- A local persistent ChromaDB store writes an SQLite file.
- The vendor warns that building the index can be expensive.

Checks
1. The design in plain words, so that I can judge it without the page. a) Answering: the steps from the question to the answer, in order, each with its component, its technology and its model calls. b) Preparing: the steps from a document to the index, what starts them, and what is stored where and in which form. c) What the graph hands to the step that writes the SQL: exactly which kinds of facts.
2. Decisions 1 to 8. For each: follows, breaks or silent, with the reason.
3. Fit with the application. Which parts of the design exist at main already, which would it replace, and which are new? Does it add a second orchestrator, a second way to the model or to the database, a second source of metadata, or a framework that the application does not use? Do its packages fit the lock files of the application?
4. The choices. For each technology that the page names: what it is for, whether the page gives a reason, whether a simpler way does the same, and which claim is wrong against the facts above. Look at these three in particular, if the page has them: code of our own that walks the graph beside the query engine of GraphRAG; vectors in one store and graph files in another that have to stay in step; a local copy that is restored from the storage account when the application starts.
5. What can go wrong. Handled, and how, or silent: retrieval finds nothing; it finds an unrelated passage; a document contradicts the Registry or another document; a document is changed or deleted; the index is older than the Registry version; two instances of the application write or restore at the same time; the user may not see that document or that data product; a document holds text that gives orders to the model; a store or the model does not answer.
6. The numbers. Each number on cost, time or quality: measured, taken from a named source, or an example.
7. The trial. Which choices of the design depend on its result, which hold in any case, and which can it not answer? Name the smallest set-up that answers the first group, and say whether the basic vector search of GraphRAG is enough as the vector side of the comparison.
8. The comments on the page of the pull request. For each: the role of its writer, its date, its point in one line, and any question that is still open.

Report
Write asktd88-architecture-review.md into the folder asktd-reviews beside the main working copy of this clone, inside no working copy; if the file is there, add a new section at its end. In it: the date, the head and main; the answer to each check; the findings with ids from P88-11 on, each with Blocker, Major, Minor or Question, with file and line, and with one of two marks: "before the trial" or "before anyone builds the design". Then a section "For the lead": each point that the decisions above do not settle, with two or three options, the cost of each and your recommendation. Write no comment draft.

On screen, at most 44 lines, plain text, no table: the head, the date of the last change of the page, and whether it is newer than 16 December; check 1 in at most 14 lines; check 2, one line for each decision; checks 3 to 8, one or two lines each; each Blocker and Major in one line, with its mark; the points for the lead, in a few words; what was refused, or the word nothing; and one verdict, "Sound as drawn", "Sound after changes" or "Design it again", with the reason. Then stop.
