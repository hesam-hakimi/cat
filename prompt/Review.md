Write a small sample test for the Databricks connection with the managed identity of this machine, and run it once, for ASKTD-76. Read-only towards the repository and the workspace.

This is a question about the environment, not a stage of the Story workflow: no slash command, no gate, no log entry, no commit.

Why
We asked the team that owns the Databricks workspace of the sandbox to add the managed identity of this machine to the workspace. They may want to read the code behind our finding and run it themselves. The checks of 8 December used temporary scripts that were deleted. I need one small sample file, in the shape of the other samples in the documentation of the sandbox, that I can send to them as it is. Today it should show the refusal of the workspace; after the identity is added, the same file confirms that the connection works.

Limits
- Run every command in your own terminal, on the machine where this chat works. Use no subagent.
- Change nothing that git tracks in the application repository: no file, no setting, no commit, no branch switch. Read no source file of it. Do not run the application or its tests. Other chats work in other worktrees; leave them alone.
- Install nothing.
- You write two files and nothing else, both into the folder of review notes that exists: the folder named asktd-reviews that holds the file databricks-identity-check.md. Find it, whatever folder this chat was opened in; you may list folders for that. Create no such folder anywhere else. If you do not find it, stop and tell me.
- The only credential is a Microsoft Entra ID token that the managed identity of this machine gives for the Azure Databricks resource, inside the sample and in memory only. Never print, log or store it or any part of it, do not decode it, and never pass it on a command line, in an environment variable or to another program. Never call the token endpoint from the shell. Look for no other credential, run the sample with no other credential, use no saved profile and no Databricks command-line tool, and do not ask me for a secret.
- Never open, view, search, list or print an environment file, with any tool or command. Do not try to find out which model you run on, and do not list or print environment variables.
- The only network use is what the sample does: the instance metadata endpoint of Azure, and the one workspace host that I give you, on port 443.
- Change nothing in the workspace. Every call only reads, the only SQL statement is SELECT 1, no table is read, and no cluster is started, stopped or changed.
- If a command or a write is refused, try no other route: say in one line what was refused and what it leaves open.
- In the two files and in everything you write on screen: no host name, no address, no id of the workspace, of the cluster or of the identity, and no name of a group, a cluster, a machine, a sandbox or a person.

First step
Ask me for three values and wait: the server hostname of the workspace, the HTTP path of the cluster, and the client id of the managed identity of this machine. I paste them into the chat. Pass them to the sample as arguments, write them into no file, and do not repeat them.

What the sample has to be
- S1. One Python file that a reviewer reads in two minutes: at most 80 lines with its comments, no class, no second module, no option beyond the three inputs. It needs the standard library and the azure.identity library. It imports the Databricks SQL connector only inside the session block, so that the file also runs where the connector is missing.
- S2. Its three inputs are command-line arguments without a default: the server hostname, the HTTP path of the cluster and the client id of the managed identity. The file holds no real value and no name. The one id in it is the public resource id of Azure Databricks, 2ff814a6-3304-4ab8-85cb-cd0e6f879c1d, with a comment that says what it is.
- S3. It has the shape of the other samples in the documentation of the sandbox: one credential object named msi, a managed identity credential that is built with the client id on a machine, and with no client id when the variable WEBSITE_INSTANCE_ID is set, which means App Service; then one block that prints a header line for Databricks, its results and a done line.
- S4. Token. One token for the Azure Databricks resource from that credential. The sample prints that a token was received and the minutes until it expires, and never the token.
- S5. Workspace. One GET request with the token to the API call that returns the identity of the caller, the SCIM Me call. The sample prints the status code and one line on its meaning: with 200, that the workspace knows this identity, whether it is active and the number of its groups; with 403, that the workspace refuses this identity, most likely because it was not added to the workspace; with 401, that the token is not accepted; with anything else, the code alone. It prints no body and no name.
- S6. Session. Only after a 200. One session on the cluster with the Databricks SQL connector and the same token, the statement SELECT 1, its value printed, the session closed. If the connector is missing, the sample says so and ends normally.
- S7. Every network call has a timeout. The verification of certificates stays on. The calls to the workspace go directly, without the proxy of the process, and a comment says why: the workspace is reached on a private address.
- S8. A header comment of at most 8 lines: what the sample shows, that it only reads, the one line that runs it, with words in round brackets for the three inputs, and that it prints no token. The last line that the sample prints is PASS, when SELECT 1 came back, or FAIL with the block that stopped it.

The run
Run the sample once with the three values, with the system Python, which has the azure.identity library. Change the file after that only to correct an error that the run shows, and then run it again. The session block cannot run today if the workspace refuses the identity: say so, and do not test that block in any other way.

Output
On screen, in at most 16 lines, plain text, no table and no code block: the line "Databricks sample test" with the date and time of the run; the number of lines of the sample; each of S1 to S8 with met or not met, and the reason where it is not met; the lines that the sample printed in its last run; what was refused, or the word nothing. The sample is databricks-msi-sample.py. Save the lines of the output beside it as databricks-msi-sample-run.md.
