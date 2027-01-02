# Command and Placeholder Style Guide

This guide explains how to read the command examples across the Linux, Windows and Active Directory notes.

## 1. Placeholders: values you must replace

Every value that the reader must supply is written between double underscores.

| Placeholder | Replace it with |
|---|---|
| `__TARGET_IP__` | IP address of the target machine |
| `__DC_IP__` | IP address of the Domain Controller |
| `__DOMAIN_FQDN__` | Full DNS domain name, for example corp.example.local |
| `__DNS_SERVER_IP__` | IP address of the DNS server to query; it may be the Domain Controller in a lab |
| `__NETBIOS_DOMAIN__` | Short Windows/NetBIOS domain name, for example CORP; do not assume it is the DNS FQDN |
| `__DC_HOST__` | Domain Controller hostname, when a tool requires a hostname instead of an IP |
| `__SPN_ACCOUNT__` | Account name associated with the SPN you are investigating |
| `__WORDLIST__` | Path to an authorised wordlist used for offline password auditing |
| `__NT_HASH__` | NT hash value, where a tool explicitly supports NT-hash authentication |
| `__DOMAIN_DN__` | LDAP domain name, for example DC=corp,DC=example,DC=local |
| `__APP_DIRECTORY__` | Directory path of the application being inspected |
| `__USERNAME__` | Account name being used |
| `__PASSWORD__` | Account password, only where the example requires one |
| `__USER_LIST_FILE__` | File containing usernames, one per line |
| `__SHARE_NAME__` | SMB share name |
| `__SERVICE_NAME__` | Windows service name |
| `__RID__` | Relative ID of a domain user or group |
| `__ATTACKER_IP__` | Kali/VPN address reachable from the target |
| `__FILE_NAME__` | File name being transferred or inspected |
| `__FILE_PATH__` | Full path to a file |
| `__DIRECTORY_PATH__` | Full path to a directory |
| `__PORT__` | Port number |
| `__PORT_LIST__` | Comma-separated list of port numbers |\n| `__TCP_PORT_LIST__` | Comma-separated list of TCP ports discovered during enumeration |\n| `__TARGET_HOST__` | Target hostname or FQDN, when a protocol requires a name rather than an IP |\n| `__USER_LIST_FILE__` | Path to a newline-separated username list |\n| `__MAILBOX_USER__` | Mail-server account name; not automatically a Linux account |\n| `__MAILBOX_PASSWORD__` | Password for a mail-server account |\n| `__DB_USER__` | Database account name |\n| `__DATABASE_NAME__` | Database/schema name |\n| `__MODULE_NAME__` | Rsync module name discovered from the server |\n| `__EXPORT_PATH__` | NFS export path returned by enumeration |\n| `__COMMUNITY__` | SNMP community string provided or discovered within an authorised lab |\n| `__SERVICE_NAME__` | Local service or systemd unit name |\n| `__COMMAND_NAME__` | Executable name to resolve through PATH |
| `__TICKET_CACHE__` | Path to a Kerberos ccache file created or obtained in an authorised lab |
| `__BASE64_TICKET__` | Base64-encoded Kerberos ticket data in the format expected by the tool |
| `__DOMAIN_SID__` | Domain SID, for example S-1-5-21-... |
| `__TICKET_USER__` | Identity name represented in a forged Kerberos ticket |
| `__SERVICE_ACCOUNT_NT_HASH__` | NT hash of the account that runs the target service |
| `__KRBTGT_NT_HASH__` | NT hash of the domain KRBTGT account |
| `__TARGET_SPN__` | Exact service principal name to which a ticket is requested |
| `__IMPERSONATED_USER__` | User identity to impersonate through an allowed delegation path |
| `__DELEGATION_ACCOUNT__` | Account configured and authorised for delegation |
| `__TARGET_COMPUTER_ACCOUNT__` | Target computer's AD account name, commonly ending in `# Command and Placeholder Style Guide

This guide explains how to read the command examples across the Linux, Windows and Active Directory notes.

## 1. Placeholders: values you must replace

Every value that the reader must supply is written between double underscores.

| Placeholder | Replace it with |
|---|---|
| `__TARGET_IP__` | IP address of the target machine |
| `__DC_IP__` | IP address of the Domain Controller |
| `__DOMAIN_FQDN__` | Full DNS domain name, for example corp.example.local |
| `__DNS_SERVER_IP__` | IP address of the DNS server to query; it may be the Domain Controller in a lab |
| `__NETBIOS_DOMAIN__` | Short Windows/NetBIOS domain name, for example CORP; do not assume it is the DNS FQDN |
| `__DC_HOST__` | Domain Controller hostname, when a tool requires a hostname instead of an IP |
| `__SPN_ACCOUNT__` | Account name associated with the SPN you are investigating |
| `__WORDLIST__` | Path to an authorised wordlist used for offline password auditing |
| `__NT_HASH__` | NT hash value, where a tool explicitly supports NT-hash authentication |
| `__DOMAIN_DN__` | LDAP domain name, for example DC=corp,DC=example,DC=local |
| `__APP_DIRECTORY__` | Directory path of the application being inspected |
| `__USERNAME__` | Account name being used |
| `__PASSWORD__` | Account password, only where the example requires one |
| `__USER_LIST_FILE__` | File containing usernames, one per line |
| `__SHARE_NAME__` | SMB share name |
| `__SERVICE_NAME__` | Windows service name |
| `__RID__` | Relative ID of a domain user or group |
| `__ATTACKER_IP__` | Kali/VPN address reachable from the target |
| `__FILE_NAME__` | File name being transferred or inspected |
| `__FILE_PATH__` | Full path to a file |
| `__DIRECTORY_PATH__` | Full path to a directory |
| `__PORT__` | Port number |
| `__PORT_LIST__` | Comma-separated list of port numbers |\n| `__TCP_PORT_LIST__` | Comma-separated list of TCP ports discovered during enumeration |\n| `__TARGET_HOST__` | Target hostname or FQDN, when a protocol requires a name rather than an IP |\n| `__USER_LIST_FILE__` | Path to a newline-separated username list |\n| `__MAILBOX_USER__` | Mail-server account name; not automatically a Linux account |\n| `__MAILBOX_PASSWORD__` | Password for a mail-server account |\n| `__DB_USER__` | Database account name |\n| `__DATABASE_NAME__` | Database/schema name |\n| `__MODULE_NAME__` | Rsync module name discovered from the server |\n| `__EXPORT_PATH__` | NFS export path returned by enumeration |\n| `__COMMUNITY__` | SNMP community string provided or discovered within an authorised lab |\n| `__SERVICE_NAME__` | Local service or systemd unit name |\n |

Replace the complete placeholder, including both pairs of underscores. Do not include the underscores in the real value.

Example:

~~~bash
# Ask the DNS server at 192.0.2.10 for LDAP service records in corp.example.local
dig @192.0.2.10 _ldap._tcp.dc._msdcs.corp.example.local SRV
~~~

Here, the IP and domain are example values. The DNS service-record name and SRV record type are fixed command syntax.

**Example command breakdown**

| Part | Type | Meaning |
|---|---|---|
| dig | Command/tool | Sends a DNS query and displays the response. |
| @192.0.2.10 | Server value | Tells dig to send the query to this DNS server. The address is an example and must be replaced with the DNS server you intend to query. |
| _ldap._tcp.dc._msdcs.corp.example.local | DNS query name | Names the LDAP service record for the example domain. Replace the domain portion with the domain you are assessing. |
| SRV | Record type | Requests a DNS service record, which can return the service host and port. |

## 2. How to identify command parts

| Label | Meaning |
|---|---|
| **Command/tool** | The program being run |
| **Flag/option** | A switch that changes what the program does |
| **Placeholder** | A value you must replace |
| **Fixed syntax** | A required part of the command that normally stays as written |
| **Argument/value** | A value supplied to a command or flag |
| **Filter/attribute** | A query condition or data field requested from a service |

Capital letters alone do not mean that a word is a placeholder. Use the labels in the breakdown under each command.

## 3. Comments in command blocks

Comments explain what a command is for:

- Bash and PowerShell comments begin with #.
- Windows CMD comments begin with REM.

Comments are not executed as part of the command. Interactive commands entered inside tools such as smbclient or rpcclient are shown separately where needed. Do not add shell comments to an interactive prompt unless that tool supports them.

## 4. What the breakdown explains

The breakdown directly below a command identifies its tool, flags, placeholders and important fixed syntax. It also explains what information the command is expected to return and how that information is used in the assessment.

## 5. Password handling

Some examples show a password placeholder to make the syntax clear. Never put real passwords, hashes, tokens or other secrets in public notes, screenshots or GitHub. Prefer an interactive prompt or a tool's supported secret-handling option when available.

## 6. Windows shell coverage: PowerShell and CMD.exe

For each Windows-side task in a dedicated attack guide, show both PowerShell and CMD.exe commands whenever both shells can perform the same operation.

### Required presentation

Label the shell before every command block.

**PowerShell**

~~~powershell
# PowerShell command and explanation comment
Get-Service
~~~

**CMD.exe**

~~~cmd
REM CMD command and explanation comment
sc.exe query
~~~

These examples illustrate shell labels and comment syntax. A guide must choose commands that actually perform the same requested task; do not assume their output or capabilities are identical.

### Command explanations

For each shell version:

- Explain what the command does.
- Explain important flags, parameters, operators and arguments.
- Identify placeholders and the values the reader must replace.
- Describe the useful parts of expected output.
- State version or tooling requirements when relevant.

### Do not invent equivalents

Not every PowerShell cmdlet has a native CMD built-in equivalent, and some older Windows utilities may be absent on modern systems. If no genuine CMD equivalent exists, say **No direct native CMD equivalent**. When useful, show an explicit alternative, such as launching PowerShell from CMD, but label it as invoking PowerShell rather than presenting it as a CMD command.

Likewise, if a task has a native CMD command but no direct PowerShell equivalent, state that and show the practical way to run it from PowerShell.

### Using CMD from an Evil-WinRM PowerShell session

Evil-WinRM normally provides a PowerShell prompt. A one-off CMD command can be run from that prompt with:

~~~powershell
# Run whoami /priv through CMD and return to the PowerShell prompt.
cmd.exe /c "whoami /priv"
~~~

To open an interactive CMD session:

~~~powershell
# Start an interactive CMD shell inside the remote session.
cmd.exe
~~~

Run exit at the CMD prompt to return to the PowerShell prompt. The command after /c is executed by CMD; PowerShell syntax such as pipelines and cmdlets should not be placed inside that quoted CMD command.

### Scope of the rule

The dual-shell requirement applies to commands executed on Windows. Kali/Linux commands, Impacket, NetExec, BloodHound and other external tools do not need artificial PowerShell or CMD equivalents. Explain which machine and shell each command runs on.


## 7. Linux command coverage

Linux service guides label commands as Kali/Linux or as commands entered inside a protocol client (for example, SMTP, POP3, IMAP, Redis or a database shell). Interactive protocol commands are not shell commands and should be shown in their own text blocks.

For Linux examples:

- Explain the purpose of every important tool and flag.
- Distinguish target-side commands from commands executed on Kali.
- Mark values to replace with double-underscore placeholders.
- Explain meaningful protocol response codes or output fields.
- Include a safe enumeration command before any state-changing operation.
- Prefer read-only inspection first; clearly label actions that change passwords, create accounts, send messages, mount filesystems or modify remote state.

A Linux tool does not need a Windows PowerShell/CMD equivalent. Do not invent cross-platform equivalents when the protocols or tool capabilities differ.
