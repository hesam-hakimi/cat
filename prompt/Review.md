# AskTD - questions for the architecture review of the DEV environment

Prepared for the lead, 3 December 2026.

Basis: the DEV page of the infrastructure diagram (draft 0.2), the logical architecture picture on the project wiki, and the application as it is planned and built today.

Each question is followed by the reason we ask it. If time is short, take questions 1, 2, 3, 5, 6 and 13 first.

## A. Needed before we can build or move

**1. The three web apps.** The diagram has three Python web apps on one App Service plan. What is each one meant to host?

*Why we ask:* as far as our records show, our application is one deployable today: one FastAPI service that also serves the UI and runs the LangGraph graph in the same process. The logical picture separates a UI portal, an orchestration service and a direct service API marked TBD. If a split is expected, that is new design and build work that is not in our plan. If it is not, two of the three web apps have no use yet.

**2. Model access.** Do we reach the model only through the LLM gateway in AI shared services? Which API does the gateway expose, how does a web app sign in to it, which chat and embedding deployments does DEV get, and who onboards the application?

*Why we ask:* our code calls the Azure OpenAI SDK directly today. If the gateway has its own API or its own sign-in, we change code, not only settings. We also need an embedding deployment for search.

**3. The data route.** Is Databricks with Unity Catalog the only data route in DEV? Which compute should the application query (the multi-node cluster on the page, or a SQL warehouse), with which identity and grants, and in which catalog and schema are the Deposits tables?

*Why we ask:* the page shows a Databricks workspace and a connector to the enterprise data lake, and no SQL source. Today the application reads SQL sources, and in the sandbox with production data it reads from Synapse. Our Databricks route is not proven yet: the connection check in the development sandbox still answers "Denied". The compute also decides how long a user waits for an answer and which connector settings we need.

**4. The interim layer for the January demo.** The Deposits data products are producer-aligned. Where may we build an interim aggregated layer (views on the data products, with local storage or a cache), who approves it, and which of Databricks, data lake storage and Redis on the page is meant for it?

*Why we ask:* this was proposed in the team call, so that we do not wait for the enterprise semantic layer. Plain views do not make a question faster, and nobody has the consumers' query patterns yet. A local copy also needs a decision on cost, freshness and governance, so we want it agreed before we build it.

**5. Telemetry and LangSmith.** The picture sends traces through an OpenTelemetry collector to LangSmith on the enterprise AI platform. What are the collector's address and sign-in? Which LangSmith workspace and project receive our traces? Which payload is permitted, what is redacted, and how long is it kept? Does the team get a role in that workspace, and an API key for tests? Should a request continue when the collector is unavailable?

*Why we ask:* LangSmith is mandatory in our plan, and it counts as accepted only when we read a real trace back and check its steps, attempts and payload. With a collector the application holds no LangSmith key, so sending can work while nobody on the team can find the trace.

**6. PostgreSQL and Redis.** What are they on the page for?

*Why we ask:* our application keeps its state in SQL Server only and does not need Redis today. But the selected workflow must survive a restart and resume safely. The LangGraph integrations list has checkpoint stores for PostgreSQL and Redis, and none for SQL Server or Azure SQL. If PostgreSQL is meant for that, it is a decision we take on purpose. If it is not, we should know before we design a store of our own.

**7. Secrets.** Azure Key Vault is in the logical picture and not on the DEV page. Where do settings and secrets live in DEV?

*Why we ask:* a managed identity covers Azure SQL, storage and search, but not everything. A gateway key, a telemetry key or a signing secret needs an approved store, and the web app needs a way to read it.

**8. Identity.** How do users sign in to DEV: who creates the Entra application registration, and which address do users see behind the Application Gateway? What part does the on-premises federated identity service play for this application? Which managed identity does each component use, and who grants it access to Azure SQL, storage, search and Databricks? Which Entra groups carry our access roles?

*Why we ask:* the backend validates Entra tokens, enforces access by group inside the application, and reaches SQL with the managed identity of the web app. All of this must exist before the first deployment. The page shows Entra ID without a connector, and a federated identity service whose part we do not know.

**9. Connectivity.** The page Network Integration Flow is empty. Which firewall rules and name resolution does each connector need (AI shared services behind the firewall appliance, AI observability, the enterprise data lake, search in the second region), and who requests them?

*Why we ask:* we were asked to check connectivity, and the page that should show the flows has nothing yet. Such requests often take the longest, and without them a deployed application cannot reach the model or send telemetry.

## B. Scope and timing

**10. Document ingestion.** Are the ETL machines and the SharePoint route needed now? What is the document-detection API of the commercial bank for?

*Why we ask:* crawling documents is not in our scope for this quarter; documents are collected as files. The document-detection API has no counterpart in the logical picture or in our plan. The box in the Internet lane seems to carry the code of SharePoint Online with the text of another application. Both look carried over from another diagram.

**11. Search.** Why is Azure AI Search in a second region, and what size is intended? The page shows 0 units.

*Why we ask:* we use search for metadata grounding, so the region affects latency and where the data sits. We also need to know who creates and fills the indexes.

**12. Purpose, data and dates.** Which data may DEV hold? The page says data classification "Not Assessed", while most components carry a PCI mark. What are the dates for DEV, PAT and PROD? Is the January demo still expected from the sandbox with production data?

*Why we ask:* our plan keeps the January demo on that sandbox unless the dedicated environments are confirmed with dates, and it proposes 11 December for that decision. A draft diagram is not yet a confirmed environment. The DEV page also shows technical users only.

**13. Deployment.** How does a build reach web apps that sit behind private endpoints: which pipeline, which runners? Who provisions the resources, who applies the database scripts, and who operates the environment? Who is our contact for the Azure build process?

*Why we ask:* the team has no access to CI/CD today, and the table scripts are applied by hand. Without an agreed path the environment can exist and we still cannot deploy to it. Every environment also needs its own settings, for example its environment label.

## C. Corrections to pass on to the author of the diagram

Low weight for the application.

- The PostgreSQL private endpoint is labelled TCP 443; PostgreSQL listens on 5432.
- AI Search shows 0 units. The data lake capacity has no unit. Several fields of PostgreSQL and SQL are empty.
- The box in the Internet lane: its code and its text disagree.
- Subnets are all drawn as /28. The vendor recommends /24 for Application Gateway v2. Azure Databricks needs two subnets and recommends /26 or larger, and the ranges cannot be changed after deployment; the page shows one.

## D. What we want to leave the meeting with

- For each of questions 1 to 9: an answer, or a named owner and a date.
- Agreement on which points go to the review with the author of the diagram.
- A yes or no on the interim layer of question 4, and who builds it.
- The contact and the first step for deployment.

Related Stories: ASKTD-76, ASKTD-80, ASKTD-87, ASKTD-90, ASKTD-110. Background and sources: ASKTD_PID_REVIEW_INPUT_2026-12-02.md.
