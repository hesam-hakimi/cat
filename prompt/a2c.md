Read-only: facts from the code about what the application needs from an environment, for the environment readiness list of ASKTD-80. This is a question about the code, not a stage of the Story workflow: no slash command, no gate, no log entry, no commit.

Limits
- Change nothing in the application repository: no file, no setting, no commit, no branch switch, no install. Do not run the application or its tests. Other chats work in other worktrees; leave them alone.
- The only network use is one git fetch of the default branch of origin. Read that commit with git show and git grep, so that the checked-out branch does not matter. Name the commit in your first line.
- Never open, view, search, list or print an environment file, with any tool or command. Do not read a deployed setting and do not connect to any service.
- Name settings, never their values. Write no host name, URL, e-mail address, token or name of a person.
- Answer from the code, with the file for each statement. Where the code does not show something, write "not in the code". Give no recommendation.
- Keep to the line limit of each part.

A. What runs (at most 9 lines)
1. Each process the application runs (API, UI, worker, scheduler, job): its entry point or start command, and how the UI reaches the browser (served by the backend, or on its own).
2. Where a chat request runs the LangGraph graph: inside the API process, or in another service. Any call from the backend to another service of this application.
3. Whether the graph is compiled with a checkpointer or another kind of persistence, and which.
4. What must exist before the application starts with the packaged settings: database, tables, settings without a default, environment label.

B. Build and deployment (at most 9 lines)
5. CI: each workflow or pipeline file, its trigger, and what it does (build, test, package, deploy), with the Python and Node versions.
6. Every file that describes hosting or deployment: container file, web server or App Service configuration, start-up script, infrastructure code. If there is none, say so.
7. The deployment artefact (wheel, container image or archive), and how it reaches the hosting as far as the repository shows.

C. Model access (at most 8 lines)
8. The client library that calls the model, the module that owns the calls, and the settings it reads.
9. How it authenticates today: key, Entra token or managed identity.
10. Whether it could call a gateway in place of an Azure OpenAI endpoint without a code change: is the base address a setting, can extra headers be sent, is the API version or the path fixed in code?
11. Embeddings: where they are created, and which setting names the deployment.

D. State of the application (at most 10 lines)
12. SQL Server: the driver, how the connection is built and authenticated, and the settings. Anything that would not work on Azure SQL Database: cross-database names, server-level features, a fixed schema.
13. Every other place that holds state: local files, blob or data lake storage, SQLite, memory that must survive a restart. One line each: what it is, the file, and whether two instances of the application could share it.
14. Every cache: what it holds and where it lives. Whether a Redis client or a PostgreSQL driver is a declared dependency.

E. Data sources and search (at most 10 lines)
15. Each route by which the Chat reads data today (SQL Server, Synapse, Databricks): the connector library, the settings, the authentication, and for Databricks whether the code needs a SQL warehouse or also accepts a cluster.
16. Search: the service and library, each index by purpose, who creates and fills it (code, script or by hand), the authentication, and where its embeddings come from.
17. Any code that crawls documents, reads SharePoint or builds a document index.

F. Sign-in (at most 7 lines)
18. The sign-in library and flow in the UI, and what the backend validates in a token.
19. Where group or role information comes from: token claims or a directory call.
20. The settings a new environment must set for sign-in, and what the code assumes about the address of the application.

G. Telemetry (at most 9 lines)
21. LangSmith: the settings that switch tracing on; whether traces go directly to the LangSmith API or through OpenTelemetry; the declared versions of the langsmith, langchain, langgraph and opentelemetry packages.
22. Where the content of a trace is built, and whether an allowlist or redaction runs before sending. What happens to the user's request when sending fails.
23. Any code or test that reads a trace back from LangSmith.
24. Other telemetry: log targets, metrics, any monitoring agent.

H. Settings (at most 8 lines)
25. How settings are loaded, and in which order. How many settings exist, and which of them hold a secret.
26. Any use of a key vault.
27. The settings whose value must differ between environments, and the environment labels the code accepts.

I. Outbound connections (at most 8 lines)
28. Every kind of outbound connection the running application makes, one line each: the kind of target, the port if the code fixes it, and the setting that names the target.

Output
Plain text lines on screen, numbered as the questions, no code block, no table. Save the same lines as asktd-reviews/environment-facts.md. Last line: the commit you read.
