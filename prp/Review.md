Agreed. Some facts from the approved design, to help scope this:

What AskTD is
- A custom-built web app for employees. It is not built on M365 Copilot or the M365 Agent SDK.
- Frontend: the React UI in the browser.
- Backend: a Python (FastAPI) service on Azure App Service. It runs the LangGraph orchestration, calls the model through the enterprise LLM gateway and queries the data platform.
- "Agent" for us means that orchestration inside the backend. It answers analytics questions with read-only queries and changes nothing in other systems.

Auth
- Employees sign in with Entra ID and the backend validates the user's token.
- Only our own UI calls the backend API. A direct service API for other applications is a placeholder in the design, with nothing built yet.

Two questions
1. Does the PingFed requirement also apply to a backend API that only its own UI calls with the signed-in user's token, or only to APIs exposed to other applications?
2. Who from Agent Governance should join, so we can agree whether this pattern is in their scope?

The current DEV design assumes Entra ID only, so I would like to settle this before the build starts in early January. I will bring our solution architect. Are you free tomorrow or early next week?
