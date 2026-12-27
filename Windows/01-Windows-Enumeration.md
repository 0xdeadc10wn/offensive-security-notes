# Windows External Enumeration

## Objective

Build an accurate picture of an unfamiliar Windows target before attempting access. Identify exposed services, versions, application surfaces and likely follow-up paths.

## 1. Port and service discovery

From Kali/Linux:

~~~bash
# All TCP ports; useful as a discovery pass
nmap -Pn -p- -T4 TARGET -oN tcp-all-ports.txt

# Follow up with service detection and default scripts on discovered ports
nmap -Pn -sC -sV -p PORTS TARGET -oN tcp-services.txt

# UDP is separate from TCP; begin with a scoped/common-port pass
sudo nmap -Pn -sU --top-ports 100 TARGET -oN udp-common.txt
~~~

If the target drops probes or the VPN is unreliable, reduce timing, retry with a slower scan and verify ambiguous results. A port marked open|filtered on UDP is not proof that a service is running.

## 2. Windows-oriented port reference

| Port | Common service | Questions to ask |
|---:|---|---|
| 21 | FTP | Is anonymous access allowed? Are files exposed or writable? |
| 53 | DNS | Is this a domain environment? Are useful records exposed? |
| 80 / 443 | HTTP / HTTPS | Which server and application? Is there authentication or an exposed admin interface? |
| 88 | Kerberos | Is a Domain Controller likely? |
| 135 | MS-RPC endpoint mapper | Which RPC services are reachable? |
| 139 | NetBIOS Session Service | Is legacy SMB/NetBIOS exposed? |
| 389 / 636 | LDAP / LDAPS | Can domain objects or naming contexts be enumerated? |
| 445 | SMB | Which shares exist? What can anonymous or authenticated users read? |
| 1433 | Microsoft SQL Server | Which version and authentication mode? |
| 3389 | RDP | Is remote interactive login available with known credentials? |
| 5985 / 5986 | WinRM | Can a valid account obtain a remote PowerShell session? |
| 3268 / 3269 | Global Catalog | Is forest-wide directory enumeration relevant? |

Ports are conventions, not guarantees. Services can run on non-standard ports.

## 3. Verify service identity

Do not rely only on a port number. Use version detection, protocol-specific probes and application responses.

~~~bash
nmap -Pn -sV -sC -p 21,80,135,139,443,445,1433,3389,5985,5986 TARGET
~~~

For web services, collect the title, headers, redirects, technologies and content paths. For SMB, check dialects, signing and share access. For MSSQL, use SQL-specific Nmap scripts.

## 4. Identify likely Active Directory indicators

The combination of Kerberos (88), LDAP (389/636), DNS (53), SMB (445) and Global Catalog (3268/3269) strongly suggests a domain environment, especially when multiple services are present together.

Do not label a host a Domain Controller from one port alone. Confirm through DNS SRV records, LDAP naming contexts, SMB/NetBIOS information or domain-specific responses.

From Kali/Linux:

~~~bash
dig @TARGET _ldap._tcp.dc._msdcs.DOMAIN SRV
dig @TARGET _kerberos._tcp.DOMAIN SRV
~~~

Only use a discovered or otherwise justified domain name.

## 5. Build a service investigation plan

For every discovered service, record:

| Field | Example of what to record |
|---|---|
| Port and protocol | TCP/445 |
| Detected service | SMB |
| Version/banner | Exact Nmap result |
| Authentication | Anonymous, guest, named credentials or unknown |
| Exposure | Internet-facing, VPN-only, local-only or filtered |
| Follow-up | Share enumeration, RPC, protocol scripts, credential checks |
| Confidence | Confirmed, likely or unverified |

## 6. Common mistakes

- Scanning only the top 1,000 ports and assuming the attack surface is complete.
- Treating a filtered UDP port as a confirmed service.
- Assuming the service name reported by Nmap is correct without protocol verification.
- Ignoring web applications on non-standard ports.
- Treating SMB signing enabled/required as a complete assessment of SMB security.
- Running every NSE script indiscriminately instead of selecting scripts relevant to the service.
- Forgetting to record output and scan parameters.

## Quick checklist

~~~text
[ ] Full TCP port discovery completed
[ ] Discovered ports re-scanned with service/version detection
[ ] Relevant default or protocol-specific scripts run
[ ] UDP considered separately
[ ] Web services fingerprinted and content discovery planned
[ ] SMB/RPC investigated where exposed
[ ] MSSQL investigated where exposed
[ ] Domain indicators checked
[ ] Results saved and follow-up questions recorded
~~~

## References

- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Nmap Port Scanning Techniques](https://nmap.org/book/man-port-scanning-techniques.html)
- [HTB Academy - Attacking Common Services](https://academy.hackthebox.com/course/preview/attacking-common-services/the-concept-of-attacks)
- [HTB Academy - Active Directory LDAP](https://academy.hackthebox.com/course/preview/active-directory-ldap)
