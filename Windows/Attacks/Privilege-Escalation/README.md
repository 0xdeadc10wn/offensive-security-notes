# Windows Privilege Escalation

A practical index for assessing a Windows host after obtaining an initial shell. Start with the central workflow, then open the guide that matches the evidence you found.

Parent methodology: [Windows Local Privilege Escalation](../../06-Privilege-Escalation.md)

## How to use these notes

1. Confirm the current identity, groups, privileges, OS build and architecture.
2. Enumerate services, scheduled tasks, applications, startup items and credential locations.
3. Follow evidence. A service running as SYSTEM, a writable directory or an unusual privilege is only a lead until its impact is proven.
4. For each finding, identify the exact object you can influence and the privileged process that consumes it.
5. Validate the required permissions, execution identity and trigger before attempting a lab exploit.
6. Verify the resulting identity with whoami and record the evidence.

## Attack guides

| Category | Guide | Investigate when |
|---|---|---|
| Services | [Service misconfiguration](./01-Service/Service-Misconfiguration.md) | A service binary, configuration or parent directory may be writable. |
| Services | [Service DACL abuse](./01-Service/Service-DACL-Abuse.md) | The current user may have rights to change, start or stop a service. |
| Services | [Unquoted service paths](./01-Service/Unquoted-Service-Paths.md) | A service executable path contains spaces and is not quoted. |
| Services | [Privileged service abuse](./01-Service/Privileged-Service-Abuse.md) | A privileged application exposes a management interface, API, plugin or script feature. |
| Services | [Service DLL hijacking](./01-Service/Service-DLL-Hijacking.md) | A privileged service may load a DLL from a location the user can influence. |
| Scheduled tasks | [Scheduled task abuse](./02-Scheduled-Tasks/Scheduled-Task-Abuse.md) | A privileged task uses a writable action, script or task definition. |
| Token privileges | [Token privilege abuse](./03-Token-Privileges/Token-Privileges.md) | whoami /priv shows a potentially useful assigned privilege. |
| Files and registry | [AlwaysInstallElevated](./04-File-and-Registry/AlwaysInstallElevated.md) | Both machine and user installer policy values may be enabled. |
| Files and registry | [Registry abuse](./04-File-and-Registry/Registry-Abuse.md) | A relevant registry key or value has weak permissions or unsafe data. |
| Files and registry | [Writable directories](./04-File-and-Registry/Writable-Directories.md) | A privileged process uses files from a directory writable by the current user. |
| Files and registry | [Startup and autorun abuse](./04-File-and-Registry/Startup-and-Autorun-Abuse.md) | A startup item or autorun target may be writable. |
| DLL hijacking | [DLL hijacking](./05-DLL-Hijacking/DLL-Hijacking.md) | A privileged application may load a DLL from an unsafe search location. |
| Groups | [Privileged groups](./06-Privileged-Groups/Privileged-Groups.md) | The current account belongs to a powerful local group. |
| UAC | [UAC assessment](./07-UAC/UAC-Bypass.md) | The current account is already a local administrator but has a filtered token. |
| Kernel | [Kernel and driver exploitation](./08-Kernel/Kernel-Exploitation.md) | The exact build, patch level and vulnerable component match a known issue. |
| Local software | [Local application exploitation](./09-Local-Software-Exploitation/Local-Application-Exploitation.md) | An installed application or third-party component has a relevant local vulnerability. |

Credential discovery is documented separately: [Windows Credential Discovery](../../05-Credential-Discovery.md). Credentials can provide another account or service context, so revisit this guide whenever new credentials are found.

## Command conventions

- Commands run on the Windows target are shown in **PowerShell** and **CMD.exe** where both can perform the same task.
- Each command block identifies the shell. PowerShell commands are not CMD commands, and CMD commands are not PowerShell commands.
- If there is no direct native equivalent, the guide says so and gives the closest practical alternative.
- Replace every value written as __LIKE_THIS__ with the real value from the lab.
- Read the command breakdown before running a command. Some commands only enumerate; others change system state.
- Kali/Linux commands are labelled separately and do not need artificial Windows equivalents.
- Never place real passwords, flags, hashes, tokens or private keys in public notes.

See the repository [Command and Placeholder Style Guide](../../../COMMAND-STYLE.md) for the full format.

## Evidence checklist

For every potential path, record:

| Question | Evidence to collect |
|---|---|
| What object is interesting? | Service, task, key, directory, application or privilege name. |
| Who controls it? | Current user, group, service account and effective ACL. |
| What runs with higher privileges? | Service account, task principal or process identity. |
| What can the current user change? | Binary, script, config, registry value, DLL path or task definition. |
| What triggers execution? | Service start, scheduled trigger, logon, application action or reboot. |
| Is the path actually exploitable? | Reproducible evidence that the user-controlled change reaches a privileged process. |
| How was success verified? | whoami, token details and the resulting security context. |

## Important distinctions

- A service running as SYSTEM is not automatically vulnerable.
- A writable service binary is different from a writable service object's DACL.
- A standard user is not automatically able to bypass UAC. UAC bypass techniques generally require an existing local-administrator context with a filtered token.
- A listed token privilege is not automatically enabled or exploitable.
- A kernel CVE must match the exact affected build, component and prerequisites.
- A successful command execution is not proof of SYSTEM. Verify the actual identity.

## Suggested study order

1. Service misconfiguration, service DACLs and unquoted paths.
2. Scheduled tasks, token privileges and privileged groups.
3. Writable files/directories, registry, startup items and AlwaysInstallElevated.
4. DLL and privileged-service abuse.
5. UAC, local application vulnerabilities and kernel/driver research.

Keep this index focused. Add a new technique only when it represents a reusable attack class, not merely a different tool or one machine's steps.
