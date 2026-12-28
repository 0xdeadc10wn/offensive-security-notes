# Active Directory Discovery and Enumeration

## Objective

Identify the domain structure and enumerate directory objects, relationships and exposed services. Start with unauthenticated information where available, then repeat with valid domain credentials because authenticated users can usually see more directory data.

> **Command format:** Replace values written as `__LIKE_THIS__` with the matching target or lab value. See the [Command and Placeholder Style Guide](../COMMAND-STYLE.md) for placeholder names, command comments and breakdown labels.

## 1. Discover likely Domain Controllers

From Kali/Linux:

~~~bash
# Scan selected ports and identify the services exposed by the target.
nmap -Pn -sV -p 53,88,135,139,389,445,464,636,3268,3269 __TARGET_IP__
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `nmap` | Command/tool | Scans a target and reports open ports and detected services. |
| `53,88,135,139,389,445,464,636,3268,3269` | Argument/value | TCP ports commonly used by DNS, Kerberos, RPC, LDAP, SMB and Global Catalog. |
| `__TARGET_IP__` | Placeholder | IP address of the target machine. |
| `-Pn` | Flag/option | Skips host discovery and scans the target as if it is online. |
| `-sV` | Flag/option | Attempts to identify the service and its version. |
| `-p` | Flag/option | Selects the ports to scan. The numbers after it are the TCP port list. |


If the domain name is known, query its service records:

~~~bash
# Ask DNS for the specified domain service record.
dig @__DC_IP__ _ldap._tcp.dc._msdcs.__DOMAIN_FQDN__ SRV
# Ask DNS for the specified domain service record.
dig @__DC_IP__ _kerberos._tcp.__DOMAIN_FQDN__ SRV
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `dig` | Command/tool | Sends a DNS query and displays the DNS response. |
| `__DC_IP__` | Placeholder | IP address of the Domain Controller. |
| `@` | Fixed syntax | Tells dig that the next value is the DNS server to query. |
| `__DOMAIN_FQDN__` | Placeholder | Full DNS domain name, for example corp.example.local. |
| `SRV` | Argument / query value | DNS record type used to request service records, which can identify a service host and port. |
| `_ldap._tcp.dc._msdcs` | Fixed syntax | Fixed DNS service-record name used to locate LDAP on Domain Controllers. |
| `_kerberos._tcp` | Fixed syntax | Fixed DNS service-record name used to locate Kerberos over TCP. |


These records can identify directory and Kerberos services. Confirm the discovered hostnames and IP addresses.

## 2. Identify LDAP naming contexts

Anonymous RootDSE query, if permitted:

~~~bash
# Query LDAP for the requested directory information.
ldapsearch -x -H ldap://__DC_IP__ -b '' -s base '(objectClass=*)' namingContexts defaultNamingContext rootDomainNamingContext dnsHostName
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `ldapsearch` | Command/tool | Sends a search request to an LDAP directory. |
| `__DC_IP__` | Placeholder | IP address of the Domain Controller. |
| `-x` | Flag/option | For ldapsearch, uses simple authentication instead of SASL. |
| `-H` | Flag/option | For ldapsearch, sets the LDAP server URI. |
| `-b` | Flag/option | For ldapsearch, sets the starting point for the search. |
| `''` | Argument/value | An empty search base selects the RootDSE entry, which has no DN. |
| `-s` | Flag/option | For ldapsearch, sets the search scope. |
| `base` | Argument/value | Limits the RootDSE query to that single entry. |
| `(objectClass=*)` | LDAP filter | Matches the RootDSE entry. |
| `namingContexts` | LDAP attribute | Lists naming contexts supported by the directory server. |
| `ldap://` | Fixed syntax | Fixed URI scheme that tells ldapsearch to connect using LDAP. |
| `defaultNamingContext` | Argument / query value | LDAP attribute that identifies the main domain naming context. |
| `rootDomainNamingContext` | Argument / query value | LDAP attribute that identifies the forest root domain naming context. |
| `dnsHostName` | Argument / query value | LDAP attribute that returns the server's DNS hostname. |
| `dn` | Argument / query value | LDAP attribute that requests the distinguished name of each matching entry. |


The default naming context helps build the LDAP base DN. For example, a DNS domain example.local commonly maps to __DOMAIN_DN__. Confirm the actual value returned; do not guess the DN.

## 3. Built-in Windows discovery

On a domain-joined Windows host:

~~~cmd
REM Display Windows system information.
systeminfo | findstr /B /C:"Domain"
REM Display the current logon domain or workgroup.
echo %USERDOMAIN%
REM Display the server that handled the current logon.
echo %LOGONSERVER%
REM Display information about the current Windows identity.
whoami /upn
REM Query domain or Domain Controller information.
nltest /dsgetdc:__DOMAIN_FQDN__
REM Query domain or Domain Controller information.
nltest /dclist:__DOMAIN_FQDN__
REM List the requested domain users or groups.
net user /domain
REM List the requested domain users or groups.
net group /domain
REM List the requested domain users or groups.
net group "Domain Admins" /domain
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `systeminfo` | Command/tool | Displays Windows operating-system and computer information. |
| `findstr` | Command/tool | Filters command output and prints lines that match the search text. |
| `echo` | Command/tool | Prints the supplied text or expands an environment variable. |
| `%USERDOMAIN%` | Environment variable | Shows the current logon domain or workgroup. |
| `%LOGONSERVER%` | Environment variable | Shows the server that handled the current logon. |
| `|` | Fixed syntax | Sends the output of the command on the left into the command on the right. |
| `/C:` | Flag/option | For findstr, searches for the exact text supplied after the colon. |
| `/B` | Flag/option | For findstr, matches text at the beginning of a line. |
| `whoami` | Command/tool | Displays the identity of the current Windows user. |
| `/upn` | Flag/option | For whoami, displays the current user's User Principal Name. |
| `nltest` | Command/tool | Windows command used to query domain and Domain Controller information. |
| `__DOMAIN_FQDN__` | Placeholder | Full DNS domain name, for example corp.example.local. |
| `/dsgetdc:` | Flag/option | For nltest, requests information about a Domain Controller for the named domain. |
| `/dclist:` | Flag/option | For nltest, lists Domain Controllers known for the named domain. |
| `net` | Command/tool | Windows command used to query or manage users, groups and account policy. |
| `/domain` | Flag/option | For the net command, requests domain account information instead of local computer information. |


Some commands require a suitable domain context or may be restricted. An error is not proof that the object does not exist.

PowerShell with the ActiveDirectory module (RSAT):

~~~powershell
# Display domain information.
Get-ADDomain
# Display forest information.
Get-ADForest
# List or query Domain Controllers.
Get-ADDomainController -Filter *
# Query the selected type of Active Directory object.
Get-ADUser -Filter * -Properties Enabled,MemberOf,ServicePrincipalName
# Query the selected type of Active Directory object.
Get-ADComputer -Filter * -Properties OperatingSystem,LastLogonDate
# Query the selected type of Active Directory object.
Get-ADGroup -Filter *
# Query the selected type of Active Directory object.
Get-ADOrganizationalUnit -Filter *
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `Get-ADDomain` | Command/tool | PowerShell cmdlet that displays information about an AD domain. |
| `Get-ADForest` | Command/tool | PowerShell cmdlet that displays information about an AD forest. |
| `Get-ADDomainController` | Command/tool | PowerShell cmdlet that finds Domain Controllers. |
| `Get-ADUser` | Command/tool | PowerShell cmdlet that queries AD user objects. |
| `Get-ADComputer` | Command/tool | PowerShell cmdlet that queries AD computer objects. |
| `Get-ADGroup` | Command/tool | PowerShell cmdlet that queries AD group objects. |
| `Get-ADOrganizationalUnit` | Command/tool | PowerShell cmdlet that queries AD Organizational Units. |
| `-Filter` | Parameter | Sets which directory objects the cmdlet should return. |
| `*` | Argument/value | Wildcard that matches all objects allowed by the current query and permissions. |
| `-Properties` | Parameter | Requests additional directory attributes in the result. |


The module may not be installed on the target or attack host. Use LDAP or approved collection tooling where it is unavailable.

## 4. Linux-side LDAP enumeration

After identifying the base DN:

~~~bash
# Query LDAP for the requested directory information.
ldapsearch -x -H ldap://__DC_IP__ -b '__DOMAIN_DN__' '(objectClass=domainDNS)' dn
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `ldapsearch` | Command/tool | Sends a search request to an LDAP directory. |
| `__DC_IP__` | Placeholder | IP address of the Domain Controller. |
| `-x` | Flag/option | For ldapsearch, uses simple authentication instead of SASL. |
| `-H` | Flag/option | For ldapsearch, sets the LDAP server URI. |
| `-b` | Flag/option | For ldapsearch, sets the starting LDAP distinguished name for the search. |
| `__DOMAIN_DN__` | Placeholder | Replace with the domain's LDAP name, such as DC=corp,DC=example,DC=local. |
| `ldap://` | Fixed syntax | Fixed URI scheme that tells ldapsearch to connect using LDAP. |
| `(objectClass=domainDNS)` | LDAP filter | Selects the Active Directory domain object, whose objectClass includes domainDNS. |
| `dn` | Argument / query value | LDAP attribute that requests the distinguished name of each matching entry. |


Authenticated LDAP queries can use a permitted account. Avoid placing passwords in command history; use the client's interactive bind or protected credential option.

Useful object attributes to understand:
- Users: sAMAccountName, userPrincipalName, memberOf, userAccountControl, servicePrincipalName.
- Computers: dNSHostName, operatingSystem, operatingSystemVersion, memberOf.
- Groups: member, memberOf, groupType.
- Domain: distinguishedName, objectSid, domainFunctionality.
- GPOs: gPCFileSysPath and links to OUs/domains.

## 5. SMB and RPC as directory clues

~~~bash
# Check SMB information or access on the target.
nxc smb __DC_IP__
# Check SMB information or access on the target.
nxc smb __DC_IP__ -u __USERNAME__ -p '__PASSWORD__' --shares
# Collect SMB, NetBIOS and RPC information from the target.
enum4linux-ng -A __DC_IP__
# Connect to the target's RPC service using the supplied account.
rpcclient -U '__DOMAIN_FQDN__/__USERNAME__' __DC_IP__
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `nxc` | Command/tool | NetExec. Runs the selected network protocol module against a target. |
| `__DC_IP__` | Placeholder | IP address of the Domain Controller. |
| `__USERNAME__` | Placeholder | Account name to use. |
| `__PASSWORD__` | Placeholder | Password for that account. Do not put real passwords in public notes or shell history. |
| `-u` | Flag/option | For NetExec, supplies the username. |
| `-p` | Flag/option | For NetExec, supplies the account password. |
| `--shares` | Flag/option | For NetExec, requests SMB share enumeration. |
| `enum4linux-ng` | Command/tool | Collects information from SMB, NetBIOS and RPC services. |
| `-A` | Flag/option | For enum4linux-ng, runs its broader enumeration option set. |
| `rpcclient` | Command/tool | Connects to a server's MS-RPC services. |
| `__DOMAIN_FQDN__` | Placeholder | Full DNS domain name, for example corp.example.local. |
| `-U` | Flag/option | For rpcclient, supplies the user/account name. |


Use anonymous enumeration only if allowed. With rpcclient, commands such as querydominfo, enumdomusers and enumdomgroups may be available depending on permissions.

## 6. BloodHound collection and analysis

BloodHound represents AD objects as nodes and permissions or relationships as edges. It helps identify paths that are hard to see through isolated user/group queries.

A common SharpHound collection approach in an authorised Windows lab is:

~~~powershell
# Collect the selected Active Directory data for BloodHound.
.\SharpHound.exe -c Default
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `SharpHound.exe` | Program | Collects Active Directory data for BloodHound. |
| `-c` | Flag/option | For SharpHound, selects the data collection method. |
| `Default` | Argument / query value | SharpHound's default collection set for the version being used. |


Collection options vary by SharpHound version. Read that version's help and scope the collection appropriately. Do not assume a collection includes every edge type.

Review:
- High-value groups and their members.
- Computers where collected users have local admin rights.
- ACL relationships on users, groups, computers and OUs.
- GPO links and permissions.
- Trust relationships.
- Delegation settings.
- Sessions and local group membership, where collected.

BloodHound is a map for investigation. Verify the underlying AD object attributes and permissions before attempting an attack path.

## 7. Enumeration notes to record

~~~text
DNS domain:
NetBIOS domain:
Domain Controller hostname/IP:
Forest:
Base DN:
Domain functional level:
Users and service accounts:
High-value groups:
Computers and operating systems:
SPNs:
OUs and GPOs:
Trusts:
Delegation:
Accessible SMB shares:
Collection account and scope:
Unverified assumptions:
~~~

## Common mistakes

- Treating a Windows workgroup as an AD domain.
- Guessing the domain name from a NetBIOS computer name.
- Using the wrong LDAP base DN.
- Assuming unauthenticated LDAP failure means authenticated LDAP will also fail.
- Treating userAccountControl as a complete description of account security.
- Assuming that BloodHound's absence of an edge proves that no relationship exists.

## References

- [HTB Academy - Active Directory LDAP](https://academy.hackthebox.com/course/preview/active-directory-ldap)
- [HTB Academy - Active Directory BloodHound](https://academy.hackthebox.com/course/preview/active-directory-bloodhound)
- [Microsoft - Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview)
- [Microsoft - Get-ADUser](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-aduser)
