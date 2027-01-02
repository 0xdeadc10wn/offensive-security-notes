# Active Directory Decision Guide

## Purpose

Use this file when you have discovered something and are unsure what to investigate next. It is a **decision guide**, not a list of every AD tool.

The workflow is:

~~~text
Observe something
      |
      v
Record exactly what you found
      |
      v
Check what access level it gives you
      |
      v
Choose the next test that fits the evidence
      |
      v
Verify the result and update your notes
~~~

Use these guides for the detailed commands:

- [01 - Discovery and Enumeration](./01-Discovery-and-Enumeration.md)
- [02 - Kerberos](./02-Kerberos.md)
- [03 - Authentication Assessment](./03-Authentication-Attacks.md)
- [04 - Lateral Movement](./04-Lateral-Movement.md)
- [05 - Domain Privilege Escalation](./05-Domain-Privilege-Escalation.md)
- [Service Prioritization](./Service-Priotization.md)

All commands below are for authorised labs and assessments. Replace every `__PLACEHOLDER__` with a value you have confirmed. Use only services shown as open in your scan. Do not spray credentials or run large password lists without explicit scope and a known lockout policy.

## 1. First question: what do you actually have?

| Finding | What it gives you | First useful action |
|---|---|---|
| Only a target IP and AD-like ports | A suspected domain environment, not a known domain | Identify DC, DNS domain and naming context |
| A NetBIOS domain such as `CORP` | A short Windows domain label | Find and confirm the DNS FQDN before using DNS SRV or LDAP base-DN commands |
| A DNS FQDN such as `corp.example.local` | A domain name to use in protocol queries | Identify DC and query RootDSE/SRV records |
| One or more usernames | Candidate identities, not credentials | Check account context and consider AS-REP roasting if Kerberos is available |
| A username and password | A credential pair | Validate it carefully against the service where it came from, then other exposed in-scope services |
| An NTLM hash | Password-equivalent material for some NTLM paths | Identify whether it is a domain or local account, then test an in-scope protocol that supports hash authentication |
| An SPN | A service identity linked to an AD account | With valid domain credentials, enumerate/request TGS material for Kerberoasting |
| A readable SMB share | Files, scripts, policy data or configuration | Browse it and search for credentials, GPP files, scripts, backups and domain clues |
| An AS-REP or TGS hash | Offline-auditing material | Identify its exact format and attempt offline password auditing |
| A BloodHound path | A possible relationship/permission path | Verify the underlying ACL, group membership, session or delegation edge before acting |

## 2. Domain name unknown: discover before querying

If the scan did not reveal the DNS domain, do not guess `__DOMAIN_FQDN__`.

Use this order:

1. If LDAP is open, query RootDSE for `defaultNamingContext`, `rootDomainNamingContext` and `dnsHostName`.
2. If LDAP is unavailable or anonymous queries are denied, collect SMB/NetBIOS/RPC clues with `nxc smb`, `enum4linux-ng` or permitted RPC enumeration.
3. Try a DNS PTR lookup against the DNS server if one is known.
4. If you have a Windows shell, inspect `USERDNSDOMAIN`, `USERDOMAIN` and `whoami /upn`.
5. Confirm the DNS FQDN. Only then build the LDAP base DN or query `_ldap` / `_kerberos` SRV records.

Detailed commands and interpretation: [01 - Discover the domain when the FQDN is unknown](./01-Discovery-and-Enumeration.md#1a-identify-the-domain-when-the-fqdn-is-unknown).

## 3. You found a username, but no password

### Ask: is Kerberos available and do you know the domain?

- If the domain is still unknown, finish Section 2 first.
- If you have one candidate username, test that username directly for the no-pre-authentication condition.
- If you have several candidate usernames, place one username per line in a file and test the list.
- If the account requires pre-authentication, that account is not an AS-REP roast target through this condition. Do not keep repeating the same check.

Open [02 - Kerberos: AS-REP Roasting](./02-Kerberos.md#3-as-rep-roasting-account-does-not-require-pre-authentication).

A username alone is not proof that the account exists, is enabled or belongs to the domain you are testing. Verify the source and domain context.

## 4. You found a password: where should you test it?

A password found in `Groups.xml`, a script, a backup file or an application config may belong to a local account, a domain user, a service account or an unrelated application. **Do not assume it is a domain password.**

### Credential-validation order

1. **Test the credential where it was discovered.** If a file or application identifies the account context, start there.
2. **Check the account format.** Determine whether it is `DOMAIN\user`, `user@domain`, a local user on a named host, or an application-only account.
3. **Use the open-port list.** Test only protocols actually exposed by the target and allowed by the assessment.
4. **Use one known credential pair for a single validation check.** This is not password spraying. Stop if you see lockout or repeated-failure warnings.
5. **Record authentication separately from authorization.** A successful login does not mean the account is an administrator.

### Service-by-service checks

Run these only when the matching port/service was discovered and the target is in scope. Use the domain context that matches the account. Some services require the short NetBIOS domain; others accept the DNS FQDN or UPN format.

**SMB (TCP 445)**

~~~bash
# Validate one known credential against SMB and enumerate shares if access succeeds.
nxc smb __DC_IP__ -d __NETBIOS_DOMAIN__ -u __USERNAME__ -p '__PASSWORD__' --shares
~~~

Alternative SMB client check:

~~~bash
# Attempt an SMB session using the known domain account; smbclient prompts for the password.
smbclient -L //__DC_IP__ -U '__DOMAIN_FQDN__/__USERNAME__'
~~~

The SMB client prompts for the password. A listed share is not automatically readable; test access to each relevant share and record permissions.

**LDAP (TCP 389 / 636)**

~~~bash
# Validate one known domain credential against LDAP using NetExec.
nxc ldap __DC_IP__ -d __NETBIOS_DOMAIN__ -u __USERNAME__ -p '__PASSWORD__'
~~~

If authentication works, continue with permitted directory enumeration: RootDSE, users, groups, computers, SPNs, descriptions and object permissions. If anonymous RootDSE failed earlier, authenticated LDAP may expose more.

**WinRM (TCP 5985 / 5986)**

~~~bash
# Check whether the account can authenticate to WinRM.
nxc winrm __TARGET_IP__ -d __NETBIOS_DOMAIN__ -u __USERNAME__ -p '__PASSWORD__'
~~~

Successful authentication and remote PowerShell permission are related but not identical. Confirm whether the account is allowed to use the remote-management endpoint before assuming a shell is available.

**MSSQL (TCP 1433 or discovered SQL port)**

~~~bash
# Check the supplied credential against the discovered MSSQL service.
nxc mssql __TARGET_IP__ -d __NETBIOS_DOMAIN__ -u __USERNAME__ -p '__PASSWORD__'
~~~

A successful database login does not automatically provide operating-system command execution. Enumerate database roles and permissions separately.

**RDP (TCP 3389)**

~~~bash
# Check RDP authentication where the installed NetExec version supports the RDP module.
nxc rdp __TARGET_IP__ -d __NETBIOS_DOMAIN__ -u __USERNAME__ -p '__PASSWORD__'
~~~

A valid password may still be blocked by Remote Desktop logon rights, NLA policy or account restrictions.

**Other exposed services**

If SSH, FTP, a web login or another service is open, assess that service separately. A domain password is not guaranteed to be accepted by every service. Do not assume a failed SMB login means the password is wrong everywhere.

### If the credential came from Groups.xml / GPP

Check the file's surrounding policy context and account name:

- Was it a local user created on member computers?
- Was it a domain account?
- Does the policy path or XML identify a group, scheduled task, service or local-account preference?
- Is the password old or possibly rotated?

Test the most plausible account context first. A GPP password can be useful without being a Domain Admin credential.


### NetExec argument reference

The same common options are used by the SMB, LDAP, WinRM, MSSQL and RDP protocol modules shown above. Confirm module-specific options with `nxc <protocol> --help`.

| Part | Type | Meaning |
|---|---|---|
| `nxc` | Tool | NetExec command-line tool |
| `smb`, `ldap`, `winrm`, `mssql`, `rdp` | Protocol module | Selects the service/protocol to test |
| `__DC_IP__` / `__TARGET_IP__` | Placeholder | IP address of the DC or target service host |
| `-d` | Flag | Supplies the domain context; use the short NetBIOS domain when the module expects it |
| `-u` | Flag | Supplies the username |
| `-p` | Flag | Supplies the plaintext password |
| `-H` | Flag | Supplies an NT hash for protocols that support pass-the-hash |
| `--shares` | Flag | Enumerates SMB shares and access information |
| `--local-auth` | Flag | Treats the account as local to the target rather than a domain account |

The examples use `-p` to make the syntax visible. Be aware that command-line passwords can be recorded in shell history and process listings. Prefer a tool's interactive prompt or protected credential-handling option where available. Never put real credentials into public notes.

## 5. You found an NTLM hash

First establish whose hash it is:

- Domain user or local user?
- Which host was it taken from?
- Is it an NT hash, NetNTLM challenge-response capture or another format?

These are not interchangeable.

If it is a known NT hash and SMB is open, a single in-scope pass-the-hash validation may be relevant:

~~~bash
# Test one known NT hash against SMB; the account context must be correct.
nxc smb __TARGET_IP__ -d __NETBIOS_DOMAIN__ -u __USERNAME__ -H __NT_HASH__
~~~

For a local account, NetExec may need the local-authentication option:

~~~bash
# Test a known local account hash against the local machine's SMB service.
nxc smb __TARGET_IP__ -u __USERNAME__ -H __NT_HASH__ --local-auth
~~~

Do not add `--local-auth` to every command by habit. Use it only when the account is local to that target. A NetNTLMv2 capture is not a pass-the-hash NT hash; identify the format before selecting a technique.

If suitable domain NT hash or Kerberos key material is available, learn Overpass-the-Hash / Pass-the-Key from the lateral-movement notes. A password hash alone does not prove domain privilege.

## 6. You found an SPN

Ask these questions:

1. Have you confirmed the domain FQDN and Domain Controller?
2. Do you have valid domain credentials?
3. Does the SPN belong to a normal user/service account rather than only a computer account?
4. Is the assessment allowed to request and audit Kerberos service tickets?

If yes, enumerate SPN-bearing accounts and decide whether to request all tickets or only a specific account. The valid account used to authenticate to AD is not necessarily the SPN-bearing account.

Open [02 - Kerberos: SPN enumeration and Kerberoasting](./02-Kerberos.md#4-spn-enumeration-and-kerberoasting).

If no SPNs are returned, continue with the other authenticated LDAP/SMB checks. Do not invent an SPN or assume Kerberoasting must be available.

## 7. You found an SMB share

### First enumerate the share list and access level

~~~bash
# List shares using a known account.
nxc smb __DC_IP__ -d __NETBIOS_DOMAIN__ -u __USERNAME__ -p '__PASSWORD__' --shares
# List shares anonymously only if the server permits it.
smbclient -L //__DC_IP__ -N
~~~

For each interesting share:

1. Record whether it is readable, writable or denied.
2. Browse directories before downloading large amounts of data.
3. Prioritise `SYSVOL` and `NETLOGON` on a Domain Controller, plus deployment, backup, software, user and scripts shares.
4. Look for Group Policy Preferences XML, scripts, unattended install files, configuration files, backups and credentials.
5. Do not assume every readable file is a credential. Check context and validate findings.

If you find `Groups.xml` with a `cpassword` attribute, investigate GPP password recovery. After recovering a password, return to Section 4 and validate the account carefully.

## 8. You obtained AS-REP or TGS material

- Identify whether the string is `$krb5asrep$...` or `$krb5tgs$...`.
- Check the encryption type in the material.
- Select the matching John/Hashcat format; do not reuse a mode from a different ticket type.
- Audit offline with an authorised wordlist.
- If the password is recovered, return to Section 4. Validate the credential before attempting any further action.
- If it does not crack, document that result and continue with other evidence. A failed crack is not a failed assessment.

## 9. LDAP or BloodHound reveals a relationship

| Finding | What to verify next |
|---|---|
| User belongs to a high-value group | Confirm effective group membership and nested groups |
| User has an SPN | Assess Kerberoasting only if the authentication prerequisites are met |
| `userAccountControl` indicates pre-auth is not required | Assess AS-REP Roasting |
| Interesting `memberOf` / `member` relationship | Confirm nested group membership and its actual permissions |
| `GenericAll`, `GenericWrite`, `WriteDACL` or `WriteOwner` | Inspect the object, exact ACE, inherited rights and abuse conditions |
| Delegation attribute is set | Identify delegation type, trusted principal, allowed services and affected user/computer accounts |
| Replication rights are present | Verify the exact replication permissions and whether they allow DCSync |
| GPO can be modified by the current principal | Confirm which computers/users the GPO applies to and what write rights exist |

Use [05 - Domain Privilege Escalation](./05-Domain-Privilege-Escalation.md) for ACL/GPO paths. Use BloodHound as a lead generator and verify the underlying permission before attempting an abuse path.

## 10. Fast decision map

~~~text
START: AD-like services discovered
 |
 +-- Domain FQDN unknown?
 |     +-- Yes: RootDSE -> SMB/RPC clues -> PTR -> confirm FQDN
 |     +-- No: record DC IP + FQDN
 |
 +-- Username found, no password?
 |     +-- Kerberos/domain known -> AS-REP condition check
 |
 +-- Password found?
 |     +-- Identify account context
 |     +-- Validate where found first
 |     +-- Test only other exposed, in-scope services
 |     +-- If valid domain credential -> LDAP + SPN enumeration
 |
 +-- NT hash found?
 |     +-- Identify NT hash vs NetNTLM capture
 |     +-- Check account context and supported authentication paths
 |
 +-- SMB share found?
 |     +-- Enumerate permissions and files
 |     +-- Check SYSVOL/NETLOGON/GPP/scripts/backups
 |
 +-- SPN found?
 |     +-- Valid domain credential -> enumerate/request TGS
 |     +-- Offline audit returned material
 |
 +-- ACL/delegation/replication path found?
       +-- Verify exact rights and prerequisites before testing
~~~

## 11. What to write in your lab notes

~~~text
Target IP:
Suspected Domain Controller:
DNS FQDN:
NetBIOS domain:
Domain DN:
Open AD-related services:
Anonymous access tested:
Usernames discovered:
Credentials discovered (store privately, not in public notes):
Account type/context:
Services where credential was validated:
SPNs discovered:
AS-REP/TGS material obtained:
Shares and permissions:
Interesting LDAP objects/groups/ACLs:
BloodHound paths to verify:
What worked:
What failed:
Next evidence-based action:
~~~

## Working rule

**A discovery is not an attack by itself.** Record what the result proves, what it does not prove, the prerequisite for the next technique and the safest way to verify it. Follow the evidence instead of running every tool in the repository.
