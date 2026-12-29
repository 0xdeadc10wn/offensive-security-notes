# OFFENSIVE SECURITY NOTES

`FIELD NOTES / TECHNICAL RESEARCH / LAB EXPERIENCES`

A personal, workflow-driven reference for techniques I investigate and practise while working through authorised penetration-testing labs.

The goal is not to collect commands without context. Each guide explains **what to look for, when to investigate it, how to interpret the result, and what to do next**.

## Contents

| Section | Purpose |
|---|---|
| [Network Enumeration](./Network-Enumeration/) | Nmap, port discovery, service identification and network-service investigation |
| [Assembly](./Assmembly/) | x86-64 Assembly, memory representation and low-level fundamentals |
| [Web Exploitation](./web-exploitation/) | Input discovery, XSS and web application testing methodology |
| [Linux](./Linux/README.md) | Linux host methodology, uncommon service/port enumeration, mail services, RPC/NFS, SNMP, file-transfer services and local privilege escalation |\n| [Windows](./Windows/README.md) | Standalone Windows enumeration, service investigation, initial access, credential discovery and local privilege escalation |
| [Active Directory](./Active-Directory/README.md) | Domain discovery, LDAP, Kerberos, authentication, lateral movement and domain attack paths |
| [Machine Reports](./Machines/README.md) | OSCP-style assessment reports for completed training machines |

## How to use these notes

1. Start with the relevant workflow or README.
2. Follow the decision points that match the services and access level discovered.
3. Use the commands as examples, not as a substitute for understanding their output.
4. Verify important findings manually before treating them as vulnerabilities.
5. Follow the linked references when a technique requires deeper study.

## Command examples

- [Command and Placeholder Style Guide](./COMMAND-STYLE.md): explains placeholders, command comments and how to read command breakdowns across the Linux, Windows and Active Directory guides.

## Documentation conventions

- **Objective:** What the check is intended to discover.
- **When to use:** The observation that makes the check relevant.
- **Enumeration:** Commands and practical examples.
- **Interpretation:** What a result means and what it does not prove.
- **Next step:** The most useful follow-up investigation.
- **References:** Primary documentation and further reading.

Commands are labelled by environment where practical: Kali/Linux, Windows CMD, PowerShell or SQL. Replace example values such as TARGET, DOMAIN, USER and DC_IP with values from an authorised lab.

## Scope and safety

- All practical testing is intended for systems I own or have explicit permission to assess.
- Do not publish passwords, hashes, tokens, private keys, VPN files, flags or other sensitive lab data.
- Respect platform rules and exam confidentiality requirements.
- Validate commands and tool syntax against the installed version before relying on them.

These notes are actively maintained and will evolve as techniques are tested and understood.
