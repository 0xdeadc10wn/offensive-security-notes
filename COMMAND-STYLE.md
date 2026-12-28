# Command and Placeholder Style Guide

This guide explains how to read the command examples in the Windows and Active Directory notes.

## 1. Placeholders: values you must replace

Every value that the reader must supply is written between double underscores.

| Placeholder | Replace it with |
|---|---|
| `__TARGET_IP__` | IP address of the target machine |
| `__DC_IP__` | IP address of the Domain Controller |
| `__DOMAIN_FQDN__` | Full DNS domain name, for example `corp.example.local` |
| `__DOMAIN_DN__` | LDAP domain name, for example `DC=corp,DC=example,DC=local` |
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
| `__PORT_LIST__` | Comma-separated list of port numbers |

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
| `dig` | Command/tool | Sends a DNS query and displays the response. |
| `@192.0.2.10` | Server value | Tells dig to send the query to this DNS server. The address is an example and must be replaced with the DNS server you intend to query. |
| `_ldap._tcp.dc._msdcs.corp.example.local` | DNS query name | Names the LDAP service record for the example domain. Replace the domain portion with the domain you are assessing. |
| `SRV` | Record type | Requests a DNS service record, which can return the service host and port. |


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

Comments explain what a command is for. In Bash and PowerShell, comments begin with `#`. In Windows CMD, comments begin with `REM`. Comments are not executed as part of the command.

Interactive commands entered inside tools such as smbclient or rpcclient are shown separately where needed. Do not add shell comments to an interactive prompt unless that tool supports them.

## 4. What the breakdown explains

The breakdown directly below a command identifies its tool, flags, placeholders and important fixed syntax. It also explains what information the command is expected to return and how that information is used in the assessment.

## 5. Password handling

Some examples show a password placeholder to make the syntax clear. Never put real passwords, hashes, tokens or other secrets in public notes, screenshots or GitHub. Prefer an interactive prompt or a tool's supported secret-handling option when available.
