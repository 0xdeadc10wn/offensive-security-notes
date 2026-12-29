# SMTP, POP3 and IMAP Enumeration

## Objective

Enumerate mail servers for supported commands, user-validation behaviour, mailboxes, messages, server configuration clues and authentication opportunities. Mail protocols can expose useful information even when no web application is present.

## Ports and protocols

| Port | Service | Notes |
|---:|---|---|
| 25/TCP | SMTP | Server-to-server mail transfer; may also accept client submission in labs |
| 465/TCP | SMTPS | SMTP over implicit TLS |
| 587/TCP | SMTP submission | Commonly supports STARTTLS and authentication |
| 110/TCP | POP3 | Retrieve messages from a mailbox |
| 995/TCP | POP3S | POP3 over implicit TLS |
| 143/TCP | IMAP | Access folders and messages |
| 993/TCP | IMAPS | IMAP over implicit TLS |

## 1. Service detection and banner grabbing

**Kali / Linux**

```bash
# Identify exposed mail ports and service versions.
nmap -Pn -sV -sC -p 25,110,143,465,587,993,995 __TARGET_IP__

# Read an SMTP banner manually.
nc -nv __TARGET_IP__ 25

# Read a POP3 banner manually.
nc -nv __TARGET_IP__ 110

# Read an IMAP banner manually.
nc -nv __TARGET_IP__ 143
```

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `nmap -sV` | Flag | Attempts to identify the service/version. |
| `-sC` | Flag | Runs the default Nmap scripts. |
| `-p` | Flag | Restricts the scan to the listed TCP ports. |
| `nc -nv` | Command + flags | Connects without DNS resolution and prints numeric connection details. |
| `__TARGET_IP__` | Placeholder | Replace with the lab target address. |

A banner identifies the responding service but does not prove a specific vulnerability. Record product/version strings and compare them with later behaviour.

## 2. SMTP command and user enumeration

SMTP is a line-oriented protocol. Once connected, test which commands the server supports.

**Manual SMTP session**

```text
EHLO test.local
HELP
VRFY root
VRFY postmaster
EXPN postmaster
QUIT
```

Some servers disable or deliberately obscure `VRFY` and `EXPN`. A failed response does not prove that the account does not exist.

**Nmap alternatives**

```bash
# Enumerate supported SMTP commands.
nmap -Pn -p25 --script smtp-commands __TARGET_IP__

# Test the server's VRFY, EXPN and RCPT user-enumeration behaviour.
nmap -Pn -p25 --script smtp-enum-users __TARGET_IP__

# Check SMTP authentication/banner information where supported.
nmap -Pn -p25 --script smtp-ntlm-info __TARGET_IP__
```

**smtp-user-enum**

```bash
# Test a candidate username list using VRFY.
smtp-user-enum.pl -M VRFY -U __USER_LIST_FILE__ -t __TARGET_IP__ -p 25

# Repeat with EXPN.
smtp-user-enum.pl -M EXPN -U __USER_LIST_FILE__ -t __TARGET_IP__ -p 25

# Repeat with RCPT TO.
smtp-user-enum.pl -M RCPT -U __USER_LIST_FILE__ -t __TARGET_IP__ -p 25
```

If the installed executable is named differently, locate it with `pacman -Ql <package>`, `dpkg -L <package>` or `command -v`. On some distributions the PentestMonkey script is installed as `smtp-user-enum.pl`.

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `smtp-user-enum.pl` | Tool | Tests candidate usernames against SMTP. |
| `-M` | Flag | Selects the SMTP method: VRFY, EXPN or RCPT. |
| `-U` | Flag | Supplies a file containing candidate usernames, one per line. |
| `-t` | Flag | Selects the SMTP target. |
| `-p` | Flag | Selects the SMTP port. |
| `__USER_LIST_FILE__` | Placeholder | Path to a username list, such as a focused SecLists file. |

**Interpretation:** Compare responses for a likely valid name and a deliberately unlikely name. Mail servers may return generic responses to prevent enumeration. Treat a result as a lead and verify it through another permitted protocol.

## 3. SMTP over TLS

**Implicit TLS (usually port 465)**

```bash
# Establish a TLS connection to SMTPS.
openssl s_client -connect __TARGET_IP__:465 -crlf
```

**STARTTLS (often port 587 or 25)**

```bash
# Connect to SMTP submission and request STARTTLS.
openssl s_client -starttls smtp -connect __TARGET_IP__:587 -crlf
```

After a successful TLS handshake, issue SMTP commands such as `EHLO test.local`. Do not send credentials to a service until you understand whether the connection is encrypted.

## 4. POP3 mailbox enumeration and message retrieval

POP3 is especially useful when credentials have been discovered or when an authorised lab allows mailbox password changes through a mail-server administration interface.

```bash
# Connect to a POP3 service.
nc -nv __TARGET_IP__ 110
```

**Commands entered inside the POP3 session**

```text
USER __MAILBOX_USER__
PASS __MAILBOX_PASSWORD__
STAT
LIST
UIDL
RETR 1
TOP 1 20
QUIT
```

**Command meaning**

| POP3 command | Purpose |
|---|---|
| `USER` | Supplies the mailbox username. |
| `PASS` | Supplies the mailbox password. |
| `STAT` | Returns the message count and total message size. |
| `LIST` | Lists message numbers and sizes. |
| `UIDL` | Lists unique IDs for messages. |
| `RETR 1` | Retrieves message number 1. |
| `TOP 1 20` | Retrieves the headers and first 20 body lines of message 1, if supported. |
| `QUIT` | Ends the POP3 session. |

A response such as `+OK 1 613` from `STAT` means one message is available, with a total size of 613 octets. It does not mean the server contains only one mailbox.

**Important:** Authenticate as one mailbox per POP3 session. To inspect a different mailbox, close the session with `QUIT` and open a new connection. A POP3 account is a mail identity; it is not automatically a Linux operating-system account.

## 5. IMAP mailbox enumeration and message retrieval

```bash
# Connect to an IMAP service.
nc -nv __TARGET_IP__ 143
```

**Commands entered inside the IMAP session**

```text
a001 LOGIN "__MAILBOX_USER__" "__MAILBOX_PASSWORD__"
a002 LIST "" "*"
a003 SELECT INBOX
a004 SEARCH ALL
a005 FETCH 1 BODY.PEEK[]
a006 LOGOUT
```

Each IMAP command needs a unique client tag such as `a001`. Use TLS for port 993:

```bash
# Connect to implicit-TLS IMAPS.
openssl s_client -connect __TARGET_IP__:993 -crlf
```

## 6. Useful additional tools

```bash
# Use swaks to inspect SMTP behaviour and submit a controlled test message when permitted.
swaks --server __TARGET_IP__ --port 25 --from __TEST_SENDER__ --to __TEST_RECIPIENT__

# Check POP3 capabilities with Nmap.
nmap -Pn -p110 --script pop3-capabilities __TARGET_IP__

# Check IMAP capabilities with Nmap.
nmap -Pn -p143 --script imap-capabilities __TARGET_IP__
```

Use message submission only when allowed by the lab scope. Do not test open relay against third-party mail systems.

## 7. What to look for in messages

When a mailbox is accessible, inspect:
- Password-reset messages and temporary credentials.
- Internal hostnames, usernames and email aliases.
- Service notifications, backup reports and application alerts.
- Attachments and configuration snippets.
- References to SSH, VPN, databases or internal web applications.

Do not assume a credential found in email is still valid. Validate it against the relevant in-scope service, and do not confuse mailbox credentials with Linux credentials.

## Common mistakes

- Treating SMTP `250`, `252` or `550` responses as universally conclusive; server policy changes their meaning.
- Forgetting that SMTP, POP3 and IMAP are different protocols with different commands.
- Using plaintext `nc` against an implicit-TLS port.
- Trying a second POP3 user without opening a fresh session.
- Assuming a mailbox password is also the user's SSH password.
- Treating a successful SMTP connection as proof that a message was delivered.

## References

- [Nmap SMTP scripts](https://nmap.org/nsedoc/scripts/)
- [smtp-user-enum](https://github.com/pentestmonkey/smtp-user-enum)
- [RFC 5321 - SMTP](https://www.rfc-editor.org/rfc/rfc5321)
- [RFC 1939 - POP3](https://www.rfc-editor.org/rfc/rfc1939)
- [RFC 9051 - IMAP4rev2](https://www.rfc-editor.org/rfc/rfc9051)
