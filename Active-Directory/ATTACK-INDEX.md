# Active Directory Attack Index

A practical attack catalogue for authorised labs and OSCP/PEN-200 preparation. The scope is deliberately focused on techniques worth recognising, enumerating and practising on Windows domain machines. It is not an encyclopedia of every enterprise Active Directory attack.

## How to use this index

- **Core**: prioritise for hands-on OSCP-style practice.
- **Additional**: useful techniques to recognise and practise when a lab exposes the right conditions.
- A link in the **Current reference** column opens relevant material already in the repository. Each listed technique links to a dedicated command-focused guide where available; the original overview files remain useful as methodology references.
- Guides are separated by technique so the index stays a checklist rather than becoming one giant chapter.

## 1. Credential access and authentication attacks

| Attack | Priority | Current reference |
|---|---|---|
| Password Spraying | Core | [Password Spraying](./Attacks/Credential-Attacks/Password-Spraying.md) |
| AS-REP Roasting | Core | [AS-REP Roasting](./Attacks/Credential-Attacks/AS-REP-Roasting.md) |
| Kerberoasting | Core | [Kerberoasting](./Attacks/Credential-Attacks/Kerberoasting.md) |
| Credential Hunting | Core | [Credential Hunting](./Attacks/Credential-Attacks/Credential-Hunting.md) |
| Group Policy Preferences (GPP) Password Extraction | Additional | [GPP Password Extraction](./Attacks/Credential-Attacks/GPP-Password-Extraction.md) |
| Cached Credential Discovery | Additional | [Cached Credential Discovery](../Windows/Attacks/Credential-Discovery/Cached-Credentials.md) |
| LLMNR/NBT-NS Poisoning and NetNTLM Capture | Additional | [NTLM Relay](./Attacks/Credential-Attacks/NTLM-Relay.md) |
| NTLM Relay | Additional | [NTLM relay prerequisites](./03-Authentication-Attacks.md#6-ntlm-relay-prerequisites-not-assumptions) |
| LDAP Pass-Back from AD-integrated applications | Additional · Return-derived | [LDAP Pass-Back](./Attacks/Credential-Attacks/LDAP-Pass-Back.md) |
| DCSync | Core · Requires replication rights | [DCSync](./Attacks/Credential-Attacks/DCSync.md) |
| NTDS.dit extraction through a Volume Shadow Copy | Additional | [NTDS.dit via VSS](./Attacks/Credential-Attacks/NTDS-dit-VSS.md) |

## 2. NTLM hash and Kerberos ticket attacks

| Attack | Priority | Current reference |
|---|---|---|
| Pass-the-Hash (PtH) | Core | [Pass-the-Hash](./Attacks/Hash-and-Ticket-Attacks/Pass-the-Hash.md) |
| Overpass-the-Hash | Core | [Overpass-the-Hash](./Attacks/Hash-and-Ticket-Attacks/Overpass-the-Hash.md) |
| Pass-the-Ticket (PtT) | Core | [Kerberos core concepts](./02-Kerberos.md#1-core-concepts) |
| Silver Ticket | Additional | [Kerberos core concepts](./02-Kerberos.md#1-core-concepts) |
| Golden Ticket | Additional | [Kerberos core concepts](./02-Kerberos.md#1-core-concepts) |

## 3. Lateral movement and remote execution

| Technique | Priority | Current reference |
|---|---|---|
| WinRM / WinRS | Core | [WinRM / WinRS](./Attacks/Lateral-Movement/WinRM-and-WinRS.md) |
| PsExec-style service execution over SMB | Core | [SMB PsExec-style](./Attacks/Lateral-Movement/SMB-PsExec.md) / [WMI](./Attacks/Lateral-Movement/WMI-Remote-Execution.md) |
| WMI remote execution | Core | [WMI and service-based remote execution](./04-Lateral-Movement.md#6-wmi-and-service-based-remote-execution) |
| DCOM remote execution | Additional | [WMI and service-based remote execution](./04-Lateral-Movement.md#6-wmi-and-service-based-remote-execution) |

## 4. Domain privilege escalation and delegated permissions

| Attack / technique | Priority | Current reference |
|---|---|---|
| AD ACL Abuse: GenericAll, GenericWrite, WriteDACL and WriteOwner | Core | [AD ACL Abuse](./Attacks/Domain-Privilege-Escalation/ACL-Abuse.md) |
| ForceChangePassword abuse | Core · ACL sub-technique | [ACL misconfigurations](./05-Domain-Privilege-Escalation.md#3-acl-misconfigurations) |
| Group membership abuse (for example, AddMember) | Core · ACL sub-technique | [AD ACL Abuse](./Attacks/Domain-Privilege-Escalation/ACL-Abuse.md) |
| GPO permission abuse | Additional | [GPO Abuse](./Attacks/Domain-Privilege-Escalation/GPO-Abuse.md) |

## 5. Windows post-foothold privilege escalation

These are Windows host privilege-escalation techniques, not attacks against the AD directory service itself. They belong here because OSCP-style domain exercises can require compromising a Windows host and then escalating locally.

| Technique | Priority | Current reference |
|---|---|---|
| Windows service misconfiguration | Core | [Service Misconfiguration](../Windows/Attacks/Privilege-Escalation/Service-Misconfiguration.md) |
| Service DACL abuse (SERVICE_CHANGE_CONFIG, start/stop rights and related permissions) | Core | [Services](../Windows/06-Privilege-Escalation.md#3-services) |
| Built-in privileged group abuse (Server Operators, Backup Operators, Print Operators) | Core | [Privileged Groups](../Windows/Attacks/Privilege-Escalation/Privileged-Groups.md) / [Token Privileges](../Windows/Attacks/Privilege-Escalation/Token-Privileges.md) |
| Windows token privilege abuse (for example, SeBackupPrivilege, SeRestorePrivilege and SeImpersonatePrivilege) | Core | [User rights and built-in groups](../Windows/06-Privilege-Escalation.md#2-check-user-rights-and-built-in-groups) |
| Scheduled task abuse | Core | [Scheduled Task Abuse](../Windows/Attacks/Privilege-Escalation/Scheduled-Task-Abuse.md) |

## Dedicated guide layout as pages are written

The attack-specific pages will be added incrementally under this layout:

~~~text
Active-Directory/
└── Attacks/
    ├── Credential-Attacks/
    ├── Hash-and-Ticket-Attacks/
    ├── Lateral-Movement/
    └── Domain-Privilege-Escalation/

Windows/
└── Attacks/
    └── Privilege-Escalation/
~~~

The current overview guides remain useful as workflow and reference material. Dedicated attack pages hold the practical commands and procedure.

## Required structure for every dedicated attack guide

1. **Objective**: what the technique achieves.
2. **Concept**: the underlying mechanism, explained at the level needed to use it.
3. **Prerequisites**: access, permissions, services and configuration required.
4. **Enumeration**: how to discover whether the technique applies.
5. **Tools**: relevant built-in utilities and external tools.
6. **Execution**: commands with explanations of the command, flags, arguments and placeholders.
7. **Verification**: how to confirm the result and understand the output.
8. **Troubleshooting**: common errors, causes and safe checks.
9. **OSCP notes**: practical observations, limitations and useful variations.
10. **References**: authoritative documentation and tool documentation.

### Windows command requirement

For Windows-side tasks, include both **PowerShell** and **CMD.exe** commands whenever both shells support the same operation. Explain each command and its important parameters. If there is no genuine CMD equivalent, state that clearly instead of inventing one. When useful, show how to invoke one shell from the other, and identify shell-specific syntax.

See the [Command and Placeholder Style Guide](../COMMAND-STYLE.md) for the full command-format standard.

## Scope boundaries

The initial roadmap intentionally excludes dedicated guides for AD CS ESC paths, Shadow Credentials, Resource-Based Constrained Delegation, DCShadow, advanced forest-trust attacks and other enterprise-focused techniques. They can be added later if they become relevant to the next certification stage.

**A topic marked Core is a study priority, not a guarantee that it will appear in any particular exam or lab.**
