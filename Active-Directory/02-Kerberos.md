# Kerberos in Active Directory

## Objective

> **Command format:** Replace values written as `__LIKE_THIS__` with the matching target or lab value. See the [Command and Placeholder Style Guide](../COMMAND-STYLE.md) for placeholder names, command comments and breakdown labels.


Understand how Kerberos authentication works in a Windows domain, recognise the accounts and configurations relevant to common Kerberos assessments, and distinguish AS-REP roasting from Kerberoasting.

## 1. Core concepts

Kerberos is ticket-based network authentication. In a typical AD domain:
- The Key Distribution Center (KDC) runs on a Domain Controller.
- The Authentication Service issues Ticket-Granting Tickets (TGTs).
- The Ticket-Granting Service issues service tickets (TGSs) for services.
- Service Principal Names (SPNs) associate a service instance with an account.
- Tickets are protected using keys derived from account secrets.

Common Kerberos ports include TCP/UDP 88. Time synchronisation matters because excessive clock skew can cause ticket validation failures.

## 2. Identify Kerberos and domain context

~~~bash
# Scan selected ports and identify the services exposed by the target.
nmap -Pn -sV -p 88,464 __DC_IP__
# Ask DNS for the specified domain service record.
dig @__DC_IP__ _kerberos._tcp.__DOMAIN_FQDN__ SRV
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `nmap` | Command/tool | Scans a target and reports open ports and detected services. |
| `__DC_IP__` | Placeholder | IP address of the Domain Controller. |
| `-Pn` | Flag/option | Skips host discovery and scans the target as if it is online. |
| `-sV` | Flag/option | Attempts to identify the service and its version. |
| `-p` | Flag/option | Selects the ports to scan. |
| `88,464` | Argument/value | TCP ports for Kerberos and the Kerberos password-change service. |
| `dig` | Command/tool | Sends a DNS query and displays the DNS response. |
| `__DOMAIN_FQDN__` | Placeholder | Full DNS domain name, for example corp.example.local. |
| `SRV` | Argument / query value | DNS record type used to request service records, which can identify a service host and port. |
| `_kerberos._tcp` | Fixed syntax | Fixed DNS service-record name used to locate Kerberos over TCP. |


On Windows:

~~~cmd
REM Run this command as part of the enumeration or access check described in this section.
echo %USERDOMAIN%
REM Run this command as part of the enumeration or access check described in this section.
echo %LOGONSERVER%
REM Query domain or Domain Controller information.
nltest /dsgetdc:__DOMAIN_FQDN__
REM Display the Windows Time service status.
w32tm /query /status
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `nltest` | Command/tool | Windows command used to query domain and Domain Controller information. |
| `__DOMAIN_FQDN__` | Placeholder | Full DNS domain name, for example corp.example.local. |
| `/dsgetdc:` | Flag/option | For nltest, requests information about a Domain Controller for the named domain. |
| `w32tm` | Command/tool | Windows Time command used to query or manage time settings. |
| `/query` | Flag/option | For w32tm, requests information instead of changing settings. |
| `/status` | Flag/option | For w32tm, displays the current time service status. |


## 3. SPNs and Kerberoasting

A Service Principal Name identifies a service instance. A domain account with one or more SPNs may be eligible for a service-ticket request by an authenticated domain user.

The returned service-ticket material can be assessed offline. The risk depends heavily on the account's password strength, encryption type and operational controls. An SPN is not itself proof of a weak password.

With Impacket, a common lab command is:

~~~bash
# Find SPN accounts and, where requested, obtain service-ticket material.
impacket-GetUserSPNs '__DOMAIN_FQDN__/__USERNAME__' -dc-ip __DC_IP__ -request
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `impacket-GetUserSPNs` | Command/tool | Finds accounts with SPNs and can request their Kerberos service tickets. |
| `__DOMAIN_FQDN__` | Placeholder | Full DNS domain name, for example corp.example.local. |
| `__USERNAME__` | Placeholder | Account name to use. |
| `__PASSWORD__` | Placeholder | Password for that account. Do not put real passwords in public notes or shell history. |
| `__DC_IP__` | Placeholder | IP address of the Domain Controller. |
| `-dc-ip` | Flag/option | Sets the IP address of the Domain Controller. |
| `-request` | Flag/option | For GetUserSPNs, requests service tickets for accounts with SPNs. |


When the password is omitted from the account argument, Impacket normally prompts for it. This avoids placing the password directly in the command line. The script may also be named GetUserSPNs.py depending on the installation. Use its help output to confirm syntax.

With Rubeus in an authorised Windows lab, the kerberoast operation can request and format service-ticket material. Options vary by version; check the binary's help.

When a ticket hash is obtained, identify its format before selecting an offline password-auditing mode. Do not assume every returned ticket is the same encryption type.

## 4. AS-REP roasting

Kerberos pre-authentication normally requires a client to prove knowledge of its key before the KDC returns an AS response. If an account is configured not to require pre-authentication, an unauthenticated requester who knows the account name may be able to obtain material for offline password auditing.

With Impacket:

~~~bash
# Check the supplied account list for accounts that do not require Kerberos pre-authentication.
impacket-GetNPUsers '__DOMAIN_FQDN__/' -usersfile __USER_LIST_FILE__ -dc-ip __DC_IP__ -format hashcat -no-pass
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `impacket-GetNPUsers` | Command/tool | Checks user accounts for the Kerberos no-pre-authentication condition. |
| `__DOMAIN_FQDN__` | Placeholder | Full DNS domain name, for example corp.example.local. |
| `__USER_LIST_FILE__` | Placeholder | Path to a text file containing one username per line. |
| `__DC_IP__` | Placeholder | IP address of the Domain Controller. |
| `-usersfile` | Flag/option | For GetNPUsers, reads usernames from the specified file. |
| `-dc-ip` | Flag/option | Sets the IP address of the Domain Controller. |
| `-format` | Flag/option | Selects the output format. |
| `-no-pass` | Flag/option | Does not ask for a password. |


Use the tool's help to confirm options for the installed version. The test requires a valid target account name; it does not mean arbitrary usernames will return useful data.

## 5. Distinguish the two techniques

| Property | AS-REP roasting | Kerberoasting |
|---|---|---|
| Account condition | Pre-authentication not required | Account has an SPN |
| Authentication needed | No valid domain credential is required to request for a known username | Usually requires an authenticated domain principal |
| Material returned | AS-REP response material | Service-ticket material |
| Main password target | User account password | Service account password |
| Main defensive control | Require Kerberos pre-authentication | Strong random service-account passwords; prefer gMSA where appropriate |

## 6. Common failure causes

- Wrong domain name or username.
- Incorrect DC address or DNS configuration.
- Clock skew.
- Account not configured for the relevant condition.
- SPN belongs to a different account than expected.
- Ticket encryption/format mismatch during offline auditing.
- Tool syntax differs between packaged versions.
- Network path blocks Kerberos traffic.

## 7. Defensive interpretation

- Require pre-authentication for normal user accounts.
- Use long, unique service-account passwords or group Managed Service Accounts.
- Minimise privileged group membership for service identities.
- Monitor unusual ticket-request patterns and account configuration changes.
- Avoid using human-managed passwords for long-lived service identities.

## References

- [Microsoft - Kerberos authentication overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview)
- [HTB Academy - Active Directory Enumeration & Attacks](https://academy.hackthebox.com/course/preview/active-directory-enumeration--attacks/introduction-to-active-directory-enumeration--attacks)
- [Impacket](https://github.com/fortra/impacket)
- [Rubeus](https://github.com/GhostPack/Rubeus)
