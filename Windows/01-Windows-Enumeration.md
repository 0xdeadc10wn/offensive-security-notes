# Windows External Enumeration

## Objective

Build an accurate picture of an unfamiliar Windows target before attempting access. Identify exposed services, versions, application surfaces and likely follow-up paths.

> **Command format:** Replace values written as `__LIKE_THIS__` with the matching target or lab value. See the [Command and Placeholder Style Guide](../COMMAND-STYLE.md) for placeholder names, comments and command breakdowns.

## 1. Port and service discovery

From Kali/Linux:

~~~bash
# Discover all TCP ports on the target
nmap -Pn -p- -T4 __TARGET_IP__ -oN tcp-all-ports.txt

# Check the services and versions on the ports found above
nmap -Pn -sC -sV -p __PORT_LIST__ __TARGET_IP__ -oN tcp-services.txt

# Check a sample of commonly used UDP ports
sudo nmap -Pn -sU --top-ports 100 __TARGET_IP__ -oN udp-common.txt
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `nmap` | Command/tool | Scans a target and reports open ports and detected services. |
| `sudo` | Command | Runs the scan with elevated local permissions. This is commonly needed for UDP scans. |
| `__TARGET_IP__` | Placeholder | Replace with the IP address of the target machine. |
| `-Pn` | Flag | Skips host discovery and scans the target as if it is online. |
| `-p-` | Flag | Scans all TCP ports from 1 to 65535. |
| `-p __PORT_LIST__` | Flag + placeholder | Scans only the comma-separated ports found in the first scan. |
| `__PORT_LIST__` | Placeholder | Replace with the discovered ports, for example `21,80,445`. |
| `-T4` | Flag | Uses a faster timing profile. Reduce it if the target or VPN is unstable. |
| `-oN` | Flag | Saves the results in normal text format to the file that follows it. |
| `-sC` | Flag | Runs Nmap's default discovery scripts against the selected ports. |
| `-sV` | Flag | Attempts to identify the service and its version. |
| `-sU` | Flag | Scans UDP ports instead of TCP ports. |
| `--top-ports 100` | Flag + value | Scans the 100 most commonly used UDP ports. This is a starting point, not a complete UDP scan. |

If the target drops probes or the VPN is unreliable, reduce timing, retry with a slower scan and verify ambiguous results. A UDP port marked open|filtered is not proof that a service is running.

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
# Run default discovery scripts and detect versions on the selected ports
nmap -Pn -sV -sC -p 21,80,135,139,443,445,1433,3389,5985,5986 __TARGET_IP__
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `nmap` | Command/tool | Scans the target and reports open ports and detected services. |
| `__TARGET_IP__` | Placeholder | Replace with the target machine's IP address. |
| `-Pn` | Flag | Skips host discovery and treats the target as online. |
| `-sV` | Flag | Attempts to identify service names and versions. |
| `-sC` | Flag | Runs Nmap's default discovery scripts. |
| `-p` | Flag | Selects the ports to scan. |
| `21,80,135,139,443,445,1433,3389,5985,5986` | Port list | Common FTP, web, RPC, SMB, MSSQL, RDP and WinRM ports. |

For web services, collect the title, headers, redirects, technologies and content paths. For SMB, check dialects, signing and share access. For MSSQL, use SQL-specific Nmap scripts.

## 4. Identify likely Active Directory indicators

The combination of Kerberos (88), LDAP (389/636), DNS (53), SMB (445) and Global Catalog (3268/3269) strongly suggests a domain environment, especially when multiple services are present together.

Do not label a host a Domain Controller from one port alone. Confirm through DNS SRV records, LDAP naming contexts, SMB/NetBIOS information or domain-specific responses.

From Kali/Linux:

~~~bash
# Ask the Domain Controller's DNS service for LDAP service records
dig @__DC_IP__ _ldap._tcp.dc._msdcs.__DOMAIN_FQDN__ SRV

# Ask the Domain Controller's DNS service for Kerberos service records
dig @__DC_IP__ _kerberos._tcp.__DOMAIN_FQDN__ SRV
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `dig` | Command/tool | Sends a DNS query and displays the response. |
| `@__DC_IP__` | DNS server + placeholder | The `@` selects the DNS server to ask. Replace the placeholder with the Domain Controller's IP address. |
| `_ldap._tcp.dc._msdcs` | Fixed DNS syntax | Identifies the LDAP service record used to locate Domain Controllers. |
| `_kerberos._tcp` | Fixed DNS syntax | Identifies the Kerberos-over-TCP service record. |
| `__DOMAIN_FQDN__` | Placeholder | Replace with the full DNS domain name, such as `corp.example.local`. |
| `SRV` | Record type | Requests a service record, which can return the service host and port. |

These records can help identify the hostnames providing LDAP and Kerberos. Confirm the returned hostnames and IP addresses. Only use a discovered or otherwise justified domain name.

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
