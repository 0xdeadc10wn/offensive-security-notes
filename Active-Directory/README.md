# Active Directory Methodology

A workflow for discovering, enumerating and assessing an Active Directory environment in an authorised lab or engagement.

Active Directory centralises identities, computers, groups, policies, services and trust relationships. Domain assessment differs from standalone Windows local privilege escalation: useful relationships often span many objects and hosts.

## The workflow

1. **Identify the domain environment:** Discover likely Domain Controllers, domain names, DNS and directory services.
2. **Enumerate directory objects:** Users, groups, computers, OUs, SPNs, policies, trusts and delegated permissions.
3. **Understand authentication:** Kerberos, NTLM, pre-authentication, service tickets and password policy.
4. **Validate credentials:** Check the correct account context and permitted services without causing lockouts.
5. **Analyse relationships:** Group membership, ACLs, delegation, GPO rights and attack paths.
6. **Move laterally only when justified:** Confirm credentials, administrative rights and network access for the destination.
7. **Assess domain privilege escalation:** Identify a concrete path to a more privileged principal and verify every prerequisite.

## Domain indicators

| Port | Service | Why it matters |
|---:|---|---|
| 53 | DNS | Domain and service discovery |
| 88 | Kerberos | Domain authentication |
| 135 | RPC endpoint mapper | Remote management and directory-related RPC |
| 139 / 445 | NetBIOS / SMB | Shares, authentication and remote administration |
| 389 / 636 | LDAP / LDAPS | Directory queries |
| 464 | Kerberos password change | Kerberos-related password operations |
| 3268 / 3269 | Global Catalog | Forest-wide directory search |
| 5985 / 5986 | WinRM | Remote PowerShell management |

A port alone does not prove the host is a Domain Controller. Confirm with DNS SRV records, LDAP naming contexts, domain metadata and host information.

## Detailed guides

- [01 - Domain discovery and enumeration](./01-Discovery-and-Enumeration.md)
- [02 - Kerberos](./02-Kerberos.md)
- [03 - Authentication attacks and credential validation](./03-Authentication-Attacks.md)
- [04 - Lateral movement](./04-Lateral-Movement.md)
- [05 - Domain privilege escalation and attack paths](./05-Domain-Privilege-Escalation.md)

## Important distinctions

- A domain user is not automatically a local administrator on domain computers.
- A successful LDAP bind does not imply write permissions.
- A discovered SPN is not itself a vulnerability.
- A Kerberoastable account is not automatically crackable.
- A BloodHound edge is a relationship to investigate, not proof that the complete path is currently exploitable.
- A local administrator on one workstation is not automatically a Domain Admin.
- A valid credential may be restricted by logon rights, network controls or account policy.

## Documentation and scope

Record the domain, Domain Controller, collection method, account context, object relationships and evidence supporting each conclusion. Avoid collecting more directory data than the authorised scope requires.

Never publish domain passwords, hashes, Kerberos tickets, private keys, VPN configuration or machine flags.

## References

- [HTB Academy - Active Directory LDAP](https://academy.hackthebox.com/course/preview/active-directory-ldap)
- [HTB Academy - Active Directory Enumeration & Attacks](https://academy.hackthebox.com/course/preview/active-directory-enumeration--attacks/introduction-to-active-directory-enumeration--attacks)
- [HTB Academy - Active Directory BloodHound](https://academy.hackthebox.com/course/preview/active-directory-bloodhound)
- [Microsoft - Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview)
