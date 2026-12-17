One more question for when you are back, on the data side:

Our backend needs to query Azure Databricks. We are deciding whether it should connect as the signed-in user, so that Unity Catalog applies the user's own permissions, or as the application. Given that Entra API permissions are not supported today, which of these is supported?

a) A service identity for the app (managed identity), with user access enforced in the application.
b) A delegated permission to Azure Databricks (user_impersonation), reviewed like the delegated SharePoint access you mentioned.
c) A PingFed token for the user that Databricks accepts through OAuth token federation.
