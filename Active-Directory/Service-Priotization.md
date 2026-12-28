# Active Directory Service Prioritization

Use this as a default enumeration order when these services are exposed. It is a starting point, not a rigid sequence: follow interesting findings immediately.

| Priority | Service (Port) | Reason | What to enumerate |
|---:|---|---|---|
| 1 | **DNS (53 TCP/UDP)** | Identifies the domain and AD infrastructure. | Domain/DC hostnames, A/AAAA/PTR records, LDAP/Kerberos SRV records, zone transfers. |
| 2 | **SMB (445)** | Often exposes useful files and domain information. | Null sessions, shares and permissions, SYSVOL/NETLOGON, sensitive files, SMB signing. |
| 3 | **LDAP (389/636)** | Exposes Active Directory directory objects. | RootDSE, naming contexts, users, groups, computers, SPNs, descriptions, GPOs and ACLs. |
| 4 | **Kerberos (88/464)** | Reveals authentication attack opportunities. | Valid usernames, pre-authentication settings, AS-REP roastable accounts, SPNs, delegation, encryption types. |
| 5 | **RPC / NetBIOS (135/139)** | May disclose host and domain details. | Anonymous access, users, groups, SIDs/RIDs, domain information, password policy. |
| 6 | **HTTP/HTTPS (80/443)** | May expose applications and AD-related web services. | Virtual hosts, directories, login portals, application details, exposed files/configs, AD CS web enrollment. |
| 7 | **MSSQL (1433)** | May provide database access or a route to the host. | Authentication, logins, databases, roles/permissions, linked servers, stored procedures. |
| 8 | **Global Catalog (3268/3269)** | Provides forest-wide directory information. | Users, groups, computers and SPNs across domains. |
| 9 | **WinRM (5985/5986)** | May allow remote management with valid credentials. | Authentication, credential validation, remote access permissions. |
| 10 | **RDP (3389)** | May provide interactive access to the machine. | NLA, authentication, valid credentials, remote logon permissions. |

