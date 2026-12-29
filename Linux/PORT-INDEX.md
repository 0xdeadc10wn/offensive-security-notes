# Linux Service and Port Index

Use this as a **recognition and follow-up checklist**, not as a list of ports to blindly attack. Prioritise the services that the scan actually identifies. Port numbers below are defaults; services can run on non-standard ports.

## Priority 1: commonly useful in Linux labs

| Port(s) | Transport | Service | First check | Dedicated guide |
|---:|---|---|---|---|
| 25 | TCP | SMTP | Banner, EHLO, VRFY/EXPN/RCPT behaviour | [Mail services](./Services/Mail-Services.md) |
| 110 / 995 | TCP | POP3 / POP3S | Capabilities, mailbox login, LIST/RETR | [Mail services](./Services/Mail-Services.md) |
| 143 / 993 | TCP | IMAP / IMAPS | Capabilities, mailbox access, folders and messages | [Mail services](./Services/Mail-Services.md) |
| 465 / 587 | TCP | SMTPS / SMTP submission | TLS handshake, SMTP capabilities and authentication | [Mail services](./Services/Mail-Services.md) |
| 111 | TCP/UDP | rpcbind / portmapper | List registered RPC programs | [RPC and NFS](./Services/RPC-NFS.md) |
| 2049 | TCP/UDP | NFS | Discover exports and test permitted mounts | [RPC and NFS](./Services/RPC-NFS.md) |
| 161 / 162 | UDP | SNMP / traps | Query system, interface, process and network OIDs | [SNMP](./Services/SNMP.md) |
| 873 | TCP | Rsync | List modules and inspect read permissions | [Rsync and TFTP](./Services/Rsync-TFTP.md) |
| 69 | UDP | TFTP | Identify service and test permitted file reads | [Rsync and TFTP](./Services/Rsync-TFTP.md) |

## Priority 2: application and data services

| Port(s) | Transport | Service | First check | Dedicated guide |
|---:|---|---|---|---|
| 3306 | TCP | MySQL / MariaDB | Banner, authentication, database permissions | [Databases and caches](./Services/Databases-and-Caches.md) |
| 5432 | TCP | PostgreSQL | Banner, authentication, databases and roles | [Databases and caches](./Services/Databases-and-Caches.md) |
| 6379 | TCP | Redis | PING, INFO, ACL/authentication state | [Databases and caches](./Services/Databases-and-Caches.md) |
| 11211 | TCP/UDP | Memcached | Version/stats and exposed cache data | [Databases and caches](./Services/Databases-and-Caches.md) |
| 27017 | TCP | MongoDB | Server info, authentication and database listing | [Databases and caches](./Services/Databases-and-Caches.md) |
| 4555 | TCP | Apache James RemoteManager (product-specific) | Identify James version and RemoteManager exposure | [Apache James 2.3.2](./Services/Apache-James-2.3.2.md) |

## Lower-frequency / legacy services worth recognising

| Port(s) | Transport | Service | First check | Dedicated guide |
|---:|---|---|---|---|
| 79 | TCP | Finger | Query exposed user/account information | [Legacy Unix services](./Services/Legacy-Unix-Services.md) |
| 113 | TCP | Ident / auth | Determine whether identd answers ownership queries | [Legacy Unix services](./Services/Legacy-Unix-Services.md) |
| 512 / 513 / 514 | TCP | rexec / rlogin / rsh (514 can also be syslog) | Identify exact service; check trust-based access carefully | [Legacy Unix services](./Services/Legacy-Unix-Services.md) |
| 1524 | TCP | No universal standard; sometimes an unusual shell/backdoor listener in old labs | Connect and identify the actual protocol; do not assume a shell | [Legacy Unix services](./Services/Legacy-Unix-Services.md) |
| 10000 | TCP | Often Webmin, but verify | HTTP banner and login page | Use the web-enumeration workflow |

## Quick focused scans

```bash
# Scan mail-related TCP services, including the James RemoteManager port.
nmap -Pn -sV -sC -p 25,110,143,465,587,993,995,4555 __TARGET_IP__

# Scan RPC and NFS-related services.
nmap -Pn -sV -p 111,2049 __TARGET_IP__
nmap -Pn -sV --script rpcinfo,nfs-showmount -p 111,2049 __TARGET_IP__

# Check common UDP infrastructure services.
sudo nmap -Pn -sU -sV -p 69,111,161,162 __TARGET_IP__

# Scan common data services.
nmap -Pn -sV -p 3306,5432,6379,873,11211,27017 __TARGET_IP__
```

## Reading the results correctly

- **Open:** a service accepted a connection or probe. Continue with protocol-aware enumeration.
- **Closed:** the host responded but no service is listening on that port at scan time.
- **Filtered:** a firewall or network condition prevented Nmap from deciding whether the port is open.
- **Open|filtered (common with UDP):** Nmap did not receive a response that proves either state. Use protocol-specific probes and consider scan limitations.
- **Unexpected service name:** use version detection and manual protocol checks; do not rely on the service-name table alone.

## Practical prioritisation

1. Enumerate mail, NFS/RPC, SNMP and rsync when present because they can expose users, messages, files, exports or configuration.
2. Check application/data services for unauthenticated access, weakly protected credentials and excessive permissions.
3. Investigate legacy services only when discovered; they are less common and may be misleading.
4. Record the evidence and revisit overlooked services after finding new usernames or credentials.

The index is a study aid, not a claim that every listed service is within every exam objective.
