Hi team, a question on Databricks in the sandbox.

Our application runs on our sandbox VM and should connect to our Databricks cluster with the VM's managed identity, so that we store no secret or token. The identity gets a Microsoft Entra ID token for Azure Databricks, but the workspace answers 403. Our users get in through our AD group.

What is the supported way to give the VM's managed identity access to the workspace, with Can Attach To on our cluster? Can it be added to our cluster's AD group, like the VM identities in the OpenAI groups (sp_mi), or does it need a change on your side?

I can share our small read-only test script and its output.
