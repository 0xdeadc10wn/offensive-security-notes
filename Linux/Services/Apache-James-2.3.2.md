# Apache James Mail Server 2.3.2

## Objective

Recognise Apache James services, enumerate its RemoteManager and mail accounts, inspect mailboxes, and understand the legacy 2.3.2 path-traversal-to-file-write chain encountered in the HTB SolidState lab.

This is a **version- and configuration-specific lab technique**. Do not assume that every James installation exposes the RemoteManager, uses default credentials or is vulnerable to the same path.

## Ports to recognise

| Port | Service | What to investigate |
|---:|---|---|
| 25/TCP | SMTP | Message delivery, recipient handling and SMTP commands |
| 110/TCP | POP3 | Mailbox authentication and message retrieval |
| 4555/TCP | James RemoteManager | Administrative command interface; verify the product before assuming it is James |

## 1. Identify the service

```bash
# Identify SMTP, POP3 and the James RemoteManager port.
nmap -Pn -sV -sC -p25,110,4555 __TARGET_IP__

# Grab the SMTP banner.
nc -nv __TARGET_IP__ 25

# Grab the RemoteManager greeting.
nc -nv __TARGET_IP__ 4555
```

A service on 4555 is not automatically Apache James. Confirm the greeting and product information.

## 2. Enumerate the RemoteManager

If the interface is reachable, connect:

```bash
# Connect to the James RemoteManager port.
nc -nv __TARGET_IP__ 4555
```

After the server greeting, authenticate only with credentials discovered or explicitly provided for the lab. Some old lab builds are known to ship with `root:root`; treat this as a testable default, not a universal fact.

Useful RemoteManager commands after authentication:

```text
HELP
listusers
countusers
verify __MAILBOX_USER__
showalias __MAILBOX_USER__
showforwarding __MAILBOX_USER__
QUIT
```

**Administrative commands to recognise**

| Command | Purpose |
|---|---|
| `listusers` | Displays existing mail accounts. |
| `countusers` | Displays the number of mail accounts. |
| `verify <user>` | Checks whether a mail account exists. |
| `adduser <user> <password>` | Creates a James mail account. |
| `setpassword <user> <password>` | Changes a James mail account password. |
| `deluser <user>` | Deletes a James mail account. |
| `setalias` / `showalias` | Configures or displays an alias. |
| `setforwarding` / `showforwarding` | Configures or displays forwarding. |
| `HELP` | Lists supported commands. |
| `QUIT` | Closes the session. |

**Critical identity distinction:** James mail accounts are shared across its mail services, so a James mailbox account can be used with POP3 and authenticated SMTP. It is not automatically a Linux system account and its password is not automatically the Linux SSH password.

Changing a mailbox password can affect the lab's mail account. Do not do this on systems outside an authorised exercise.

## 3. Inspect mailboxes over POP3

Once you have valid mailbox credentials, connect to POP3:

```bash
# Open a POP3 session.
nc -nv __TARGET_IP__ 110
```

**Commands inside the POP3 session**

```text
USER __MAILBOX_USER__
PASS __MAILBOX_PASSWORD__
STAT
LIST
RETR 1
QUIT
```

A mailbox may contain no messages, one message or many. Use `LIST` to discover message numbers, then retrieve the relevant message with `RETR`. Open a new POP3 connection for each different mailbox user.

Look for internal hostnames, password reuse clues, service credentials, reset notifications and operational emails. A message stored for a mailbox is not necessarily the message that triggered a separate SMTP file-write issue.

## 4. Understand the SolidState-style 2.3.2 file-write chain

The SolidState lab demonstrates a legacy James 2.3.2 issue involving the relationship between:
1. The RemoteManager's `adduser` command.
2. A crafted path-like mail username.
3. SMTP recipient handling and local message delivery.
4. A message body written to an unintended filesystem location.
5. A later process or shell startup path that reads the planted file.

The lab proof uses a traversal-style mail account name pointing toward a Bash completion directory. A specially addressed SMTP message then places its body at that location. On a system that sources the affected completion scripts during an interactive Bash startup, the planted content can execute when a valid Linux user starts that shell.

**Conceptual lab sequence**

```text
RemoteManager (4555)
    |
    | adduser <crafted-path-like-mail-name> <mail-password>
    v
James mail account repository
    |
    | SMTP message sent to crafted recipient
    v
Unexpected filesystem write
    |
    | planted content is loaded by an affected Bash startup path
    v
Code execution in the context of the user starting that shell
```

The exploit does **not** create a Linux user. The path-like name is a James mail account. The later SSH login uses a real Linux account whose credentials must be discovered separately.

### Evidence and verification

- Confirm the RemoteManager accepted the account-creation command.
- Confirm the SMTP transaction completed successfully; do not trust a script's generic `Done!` print statement.
- Inspect the resulting mail's `Delivered-To` and other headers when available.
- Confirm whether the target system actually sources Bash completion scripts for the triggering shell.
- Keep a listener ready only when the lab payload requires a callback, and use the correct VPN-reachable local address.
- Verify the resulting identity with `id`; a shell prompt alone does not prove root.

### Important caveats

- A valid interactive SSH login is a **trigger mechanism** in this lab chain, not the vulnerable operation itself.
- The SSH account must be a real Linux account with valid credentials.
- A mailbox password reset affects the James mail account; it does not change the Linux account password.
- Bash completion may not be installed or sourced in every shell/profile. The trigger depends on the target's actual startup configuration.
- A script can print success even if the SMTP server rejected a command or did not complete delivery. Read the server responses and verify effects independently.

## 5. Troubleshooting

| Symptom | What to check |
|---|---|
| Port 4555 is closed | Confirm the scan, target IP and whether RemoteManager is enabled. |
| Login rejected | Re-check credentials; do not assume default credentials. |
| `listusers` works but POP3 login fails | Confirm username format, password change result and POP3 reachability. |
| `STAT` reports one message | That mailbox has one message; it says nothing about other mailboxes. |
| `RETR 2` says message does not exist | Use `LIST` and retrieve only message numbers that exist. |
| SMTP script prints Done but no callback arrives | Inspect SMTP responses, message delivery, target file path, shell startup conditions, callback IP/port and listener. |
| SSH password is rejected | Do not use the James mailbox password unless evidence shows credential reuse. Find a valid Linux account credential. |
| Callback arrives but shell is limited | A basic reverse shell may lack a TTY; verify privileges with `id` and stabilise only if required by the lab. |

## OSCP notes

This is a useful example of a multi-service chain: administration interface → mail account handling → SMTP delivery → mailbox/file behaviour → Linux shell startup. The important exam skill is connecting services and validating each transition, not memorising a single hard-coded exploit script.

## References

- [Apache James 2.3 - Adding Users](https://james.apache.org/server/2/adding_users.html)
- [Apache James 2.3.2 RemoteManager commands](https://james.apache.org/server/2.3.2/xref/org/apache/james/remotemanager/RemoteManagerHandler.html)
- [Apache James 2.3.2 API](https://james.apache.org/server/2.3.2/apidocs/)
- [Nmap NSE scripts](https://nmap.org/nsedoc/scripts/)
