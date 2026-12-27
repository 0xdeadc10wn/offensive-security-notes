# Active Directory Discovery and Enumeration

## Objective

Identify the domain structure and enumerate directory objects, relationships and exposed services. Start with unauthenticated information where available, then repeat with valid domain credentials because authenticated users can usually see more directory data.

## 1. Discover likely Domain Controllers

From Kali/Linux:

~~~bash
nmap -Pn -sV -p53,88,135,139,389,445,464,636,3268,3269 TARGET
~~~

If the domain name is known, query its service records:

~~~bash
dig @DC_IP _ldap._tcp.dc._msdcs.DOMAIN SRV
dig @DC_IP _kerberos._tcp.DOMAIN SRV
~~~

These records can identify directory and Kerberos services. Confirm the discovered hostnames and IP addresses.

## 2. Identify LDAP naming contexts

Anonymous RootDSE query, if permitted:

~~~bash
ldapsearch -x -H ldap://DC_IP -s base namingcontexts defaultNamingContext rootDomainNamingContext dnsHostName
~~~

The default naming context helps build the LDAP base DN. For example, a DNS domain example.local commonly maps to DC=example,DC=local. Confirm the actual value returned; do not guess the DN.

## 3. Built-in Windows discovery

On a domain-joined Windows host:

~~~cmd
systeminfo | findstr /B /C:"Domain"
echo %USERDOMAIN%
echo %LOGONSERVER%
whoami /upn
nltest /dsgetdc:DOMAIN
nltest /dclist:DOMAIN
net user /domain
net group /domain
net group "Domain Admins" /domain
~~~

Some commands require a suitable domain context or may be restricted. An error is not proof that the object does not exist.

PowerShell with the ActiveDirectory module (RSAT):

~~~powershell
Get-ADDomain
Get-ADForest
Get-ADDomainController -Filter *
Get-ADUser -Filter * -Properties Enabled,MemberOf,ServicePrincipalName
Get-ADComputer -Filter * -Properties OperatingSystem,LastLogonDate
Get-ADGroup -Filter *
Get-ADOrganizationalUnit -Filter *
~~~

The module may not be installed on the target or attack host. Use LDAP or approved collection tooling where it is unavailable.

## 4. Linux-side LDAP enumeration

After identifying the base DN:

~~~bash
ldapsearch -x -H ldap://DC_IP -b 'DC=example,DC=local' '(objectClass=domain)' dn
~~~

Authenticated LDAP queries can use a permitted account. Avoid placing passwords in command history; use the client's interactive bind or protected credential option.

Useful object attributes to understand:
- Users: sAMAccountName, userPrincipalName, memberOf, userAccountControl, servicePrincipalName.
- Computers: dNSHostName, operatingSystem, operatingSystemVersion, memberOf.
- Groups: member, memberOf, groupType.
- Domain: distinguishedName, objectSid, domainFunctionality.
- GPOs: gPCFileSysPath and links to OUs/domains.

## 5. SMB and RPC as directory clues

~~~bash
nxc smb DC_IP
nxc smb DC_IP -u USER -p 'PASSWORD' --shares
enum4linux-ng -A DC_IP
rpcclient -U 'DOMAIN/USER' DC_IP
~~~

Use anonymous enumeration only if allowed. With rpcclient, commands such as querydominfo, enumdomusers and enumdomgroups may be available depending on permissions.

## 6. BloodHound collection and analysis

BloodHound represents AD objects as nodes and permissions or relationships as edges. It helps identify paths that are hard to see through isolated user/group queries.

A common SharpHound collection approach in an authorised Windows lab is:

~~~powershell
.\SharpHound.exe -c Default
~~~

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
