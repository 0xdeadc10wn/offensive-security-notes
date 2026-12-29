# Active Directory Methodology

Practical Active Directory enumeration and attack-path notes for authorised labs and assessments. The goal is to identify useful information, test access carefully and follow evidence-backed paths rather than memorise directory theory.

## Start with the workflow

1. [01 - Discovery and enumeration](./01-Discovery-and-Enumeration.md): identify the domain and Domain Controller, query LDAP, enumerate SMB/RPC and collect BloodHound data.
2. [02 - Kerberos](./02-Kerberos.md): identify SPNs, assess Kerberoasting and check for AS-REP roasting.
3. [03 - Authentication assessment](./03-Authentication-Attacks.md): validate known credentials and understand password-spraying and relay conditions.
4. [04 - Lateral movement](./04-Lateral-Movement.md): check whether an account can access another in-scope machine.
5. [05 - Domain privilege escalation](./05-Domain-Privilege-Escalation.md): verify ACL, group, GPO, delegation, replication and certificate-based paths.

## Attack catalogue

Use the [Active Directory Attack Index](./ATTACK-INDEX.md) as the central checklist of techniques to learn and practise. It separates core OSCP-focused topics from additional techniques and links to individual command-focused attack guides under `Attacks/`. Use the index as the study checklist, then open the corresponding guide for enumeration, primary and alternative commands, parameter explanations, verification and troubleshooting.

## Command format

All command examples follow the shared [Command and Placeholder Style Guide](../COMMAND-STYLE.md). Values such as `__DC_IP__` and `__DOMAIN_FQDN__` are placeholders that must be replaced.

For Windows-side tasks, the dedicated attack guides will provide both PowerShell and CMD.exe examples whenever both shells support the operation. Each command and important flag will be explained. If a native equivalent does not exist in one shell, the guide will say so and provide the closest practical alternative where useful.

## Working rules

- Start with the services actually exposed by the scan.
- Separate unauthenticated checks from authenticated enumeration.
- Confirm the domain name and LDAP base DN instead of guessing.
- Validate credentials carefully and respect account lockout policy.
- Treat BloodHound paths and tool output as leads that need verification.
- Keep credentials, hashes, tokens and lab flags out of public notes.
- Record evidence, command output and the next question to investigate.

## Useful references

- [HTB Academy - Active Directory Enumeration & Attacks](https://academy.hackthebox.com/course/preview/active-directory-enumeration--attacks/introduction-to-active-directory-enumeration--attacks)
- [HTB Academy - Active Directory LDAP](https://academy.hackthebox.com/course/preview/active-directory-ldap)
- [HTB Academy - Active Directory BloodHound](https://academy.hackthebox.com/course/preview/active-directory-bloodhound)
- [Impacket](https://github.com/fortra/impacket)
- [NetExec](https://www.netexec.wiki/)
- [BloodHound](https://github.com/SpecterOps/BloodHound)
