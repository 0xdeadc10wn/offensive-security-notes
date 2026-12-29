# Linux Host Methodology

A practical workflow for enumerating and assessing Linux hosts in authorised labs and OSCP-style exercises. The focus is on service-led investigation: identify the exposed protocol, understand what information it can disclose, enumerate credentials and files, then follow evidence-backed access paths.

This section complements the Windows and Active Directory notes. It is not a port-number encyclopedia: use the [Linux Service and Port Index](./PORT-INDEX.md) as a checklist, then open the dedicated guide for the service you actually discovered.

## Workflow

1. **Discover TCP and UDP services.** Do not assume every useful service is on a familiar port.
2. **Identify the actual protocol and product.** A port number is only a hint; banners and version detection can be misleading.
3. **Enumerate unauthenticated functionality.** Check banners, capabilities, anonymous access, public exports/modules and user-enumeration behaviour.
4. **Enumerate authenticated functionality.** Where valid credentials are found, test the relevant service and inspect accessible data.
5. **Correlate identities.** A mail account, database account and Linux operating-system account are not automatically the same identity.
6. **Research version-specific weaknesses.** Confirm product, version, configuration and exploit prerequisites before using a proof of concept.
7. **Re-enumerate after access.** Record the current user, groups, privileges, processes, scheduled jobs, services and local files.

## Initial TCP and UDP scanning

**Kali / Linux**

```bash
# Find all TCP ports first; save the result for the service scan.
nmap -Pn -p- -T4 __TARGET_IP__ -oN tcp-all-ports.txt

# Identify services and versions on the ports discovered above.
nmap -Pn -sC -sV -p __TCP_PORT_LIST__ __TARGET_IP__ -oN tcp-services.txt

# Check common UDP services; UDP scans can take longer and may need elevated local privileges.
sudo nmap -Pn -sU --top-ports 100 -sV __TARGET_IP__ -oN udp-top-100.txt
```

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `nmap` | Command/tool | Scans the target and reports port states and service details. |
| `-Pn` | Flag | Skips host discovery and treats the target as online. |
| `-p-` | Flag | Scans all TCP ports from 1 to 65535. |
| `-T4` | Flag | Uses a faster timing profile; reduce it on an unstable VPN or fragile host. |
| `-sC` | Flag | Runs Nmap's default discovery scripts. |
| `-sV` | Flag | Attempts service/version detection. |
| `-p __TCP_PORT_LIST__` | Flag + placeholder | Re-scans only the comma-separated ports found in the full scan. |
| `-sU` | Flag | Performs UDP scanning. |
| `--top-ports 100` | Flag + value | Checks the 100 most common UDP ports, not every UDP port. |
| `-oN` | Flag | Saves output in normal text format. |
| `__TARGET_IP__` | Placeholder | Replace with the lab target IP. |

For a focused mixed scan, Nmap also accepts protocol-qualified ports:

```bash
# Scan selected TCP and UDP ports in one command.
sudo nmap -Pn -sS -sU -sV -p T:25,110,143,465,587,873,111,2049,3306,5432,6379,11211,27017,U:69,111,161,162 __TARGET_IP__
```

Here, `T:` identifies TCP ports and `U:` identifies UDP ports. Some services, such as RPC/NFS, may use both transports or dynamic ports.

## Start with the service you actually found

| Observation | First investigation |
|---|---|
| SMTP / POP3 / IMAP | [Mail services](./Services/Mail-Services.md) |
| Apache James RemoteManager on 4555 | [Apache James 2.3.2](./Services/Apache-James-2.3.2.md) |
| RPCbind / NFS | [RPC and NFS](./Services/RPC-NFS.md) |
| SNMP over UDP | [SNMP](./Services/SNMP.md) |
| Rsync / TFTP | [Rsync and TFTP](./Services/Rsync-TFTP.md) |
| Redis / SQL / Memcached / MongoDB | [Databases and caches](./Services/Databases-and-Caches.md) |
| Finger / r-services / unusual listeners | [Legacy Unix services](./Services/Legacy-Unix-Services.md) |

## After obtaining a Linux shell

Start with situational awareness:

```bash
# Identify the current user, groups and UID/GID.
id
groups

# Identify the host and operating-system version.
hostname
uname -a
cat /etc/os-release

# Inspect interfaces, routes and listening sockets.
ip -br addr
ip route
ss -lntup

# Inspect processes and scheduled tasks.
ps auxww
cat /etc/crontab
ls -la /etc/cron.d/

# Inspect privilege boundaries.
find / -type f -perm -4000 -ls 2>/dev/null
getcap -r / 2>/dev/null
```

Do not assume the absence of `sudo` means privilege escalation is impossible. Check the current identity, SUID/SGID files, capabilities, groups, scheduled tasks, services, writable paths and credentials. See the dedicated [Linux Privilege Escalation](./PRIVILEGE-ESCALATION.md) checklist for a repeatable follow-up workflow.

## Documentation conventions

Every service guide should contain:
- **Objective and minimal theory:** only what is needed to understand the protocol.
- **When to investigate:** what port, banner or scan result makes it relevant.
- **Enumeration:** primary commands and useful alternatives.
- **Command breakdown:** flags, parameters and placeholders.
- **Interpretation:** what output proves and what it does not prove.
- **Next steps:** files, credentials, permissions or related services to inspect.
- **Troubleshooting:** common errors and protocol-specific gotchas.

## Scope

These notes are intended for authorised labs and OSCP-oriented practice. A service appearing here is not a claim that it is guaranteed to appear in the exam. Prioritise common fundamentals first, then use the service index to recognise less frequent but realistic Linux services.

## Related sections

- [Network Enumeration](../Network-Enumeration/)
- [Windows](../Windows/README.md)
- [Active Directory](../Active-Directory/README.md)
- [Command and Placeholder Style Guide](../COMMAND-STYLE.md)
