Network check from the development sandbox to the Databricks workspace, without any credential, for ASKTD-76. Read-only.

This is a question about the environment, not a stage of the Story workflow: no slash command, no gate, no log entry, no commit.

Why
The Databricks connector spike (ASKTD-76) needs a Databricks compute that this machine can reach. Before anyone signs in, I want to know whether the network path from this machine to the workspace is open and, if it is not, at which step it stops. Earlier the connection check of the application reported Denied (ASKTD-110); this run should also show whether a refusal comes from Databricks itself or from something on the way.

Limits
- Run every command in your own terminal, on the machine where this chat works.
- Change nothing in the application repository: no file, no setting, no commit, no branch switch. Read no file of the repository for this task. Do not run the application or its tests. Other chats work in other worktrees; leave them alone.
- Install nothing. Use only what the machine already has, for example the standard library of Python or the shell.
- Send no credential of any kind: no token, no password, no cookie, no sign-in, no browser. Do not look for a credential and do not ask me for one. Do not use a Databricks command-line tool, a Databricks library or a saved profile.
- Never open, view, search, list or print an environment file, with any tool or command. Do not try to find out which model you run on, and do not list or print environment variables.
- The only network use is what the checks below name: the name lookup, the TCP connection, the TLS handshake and the request. All of it goes to the one host that I give you, on port 443 only, directly or through the proxy that the machine already uses. No other target, no other port, no scan. At most three attempts for a check, each with a timeout of 10 seconds.
- You write two files and nothing else: a small script in the temporary folder of the system, which you delete at the end, and the report. If a command or a write is refused, try no other route: say in one line what was refused and which check it leaves open, and go on with the next check.
- In everything you write, on screen and in the report: no host name, no address, no URL, no id of the workspace, and no name of a proxy, a certificate, a machine or a person. Give categories and counts only. The script prints only these categories, so that no name appears in the terminal output either.

First step
Ask me for the server hostname of the Databricks workspace. I paste it into the chat. Pass it to the script as an argument, write it into no file, and do not repeat it.

Checks
- N1, name lookup. Does the host name resolve on this machine? Answer: yes or no, the number of addresses, and whether they are private or public addresses.
- N2, TCP. Does a TCP connection to port 443 open? Answer: open, refused or timed out, and the time it took.
- N3, TLS. Does the TLS handshake complete, with the certificate checked against the trust store of the machine? Answer: yes or no. If no, the kind of failure: issuer not trusted, name does not match, connection reset or timed out. If yes, whether the certificate comes from a public certificate authority or from an inspecting proxy of the organisation, as a category.
- N4, one request without credentials. Send one GET request without any credential to an API path of the workspace that only reads, for example the list of clusters. Answer: the status code; who answered, Databricks itself or something on the way such as a proxy or a firewall, with the kind of evidence, for example a response header that only Databricks sends; and the reason that the answer gives, as one of these: no credentials, source address or network not allowed, public access disabled, page of a proxy or firewall, other.
- N5, proxy. Is an HTTP proxy in effect for outbound HTTPS on this machine? Answer: yes or no, never its address. Find it out in code and print no setting. If yes, say whether N2 to N4 went through the proxy, and repeat them once directly.
- A check that cannot run because an earlier one failed is reported as not run.

Verdict, one of these
- Path open: Databricks itself answers N4 and asks for credentials. What is left is the identity and its permissions.
- Path stops at a step: N1, N2 or N3 fails, or something on the way answers N4. Name the step.
- Refused by the workspace for this network: Databricks answers N4 with source address or network not allowed, or with public access disabled.
- Unclear, with the reason.

Output
On screen, in at most 14 lines, plain text, no table and no code block: the line "Databricks network check" with the date and time of the run; one line on the machine, with its operating system and whether it is a server or a personal computer, without its name; one line for each check with its answer; the verdict. Save the same lines as asktd-reviews/databricks-network-check.md.
