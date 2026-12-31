# Windows Privilege Escalation

A practical index for Windows local privilege escalation after obtaining an initial shell. Use the workflow first, then open the guide that matches the evidence from the target.

**Workflow:** [Windows Local Privilege Escalation](../../06-Privilege-Escalation.md)

## How to use the guides

1. Identify the current user, groups, token privileges, Windows build and architecture.
2. Enumerate services, scheduled tasks, installed applications, startup items and credential locations.
3. Match each finding to a guide below.
4. Confirm the current user's effective permissions and identify the privileged process that uses the object.
5. Confirm the trigger and prerequisites before testing in an authorised lab.
6. Verify the resulting identity with whoami.

## Service guides

| Guide | Investigate when |
|---|---|
| [Service misconfiguration](./01-Service/Service-Misconfiguration.md) | The service executable or a relevant parent directory may be writable. |
| [Service DACL abuse](./01-Service/Service-DACL-Abuse.md) | The current user may have excessive rights over the service object, such as changing its configuration. |
| [Unquoted service paths](./01-Service/Unquoted-Service-Paths.md) | A service executable path contains spaces and is not quoted. |
| [Privileged service abuse](./01-Service/Privileged-Service-Abuse.md) | A privileged application exposes a management interface, API, plugin or script feature. |
| [Service DLL hijacking](./01-Service/Service-DLL-Hijacking.md) | A privileged service may load a DLL from a location the current user can influence. |

## Other privilege-escalation guides

| Category | Guide | Investigate when |
|---|---|---|
| Scheduled tasks | [Scheduled task abuse](./02-Scheduled-Tasks/Scheduled-Task-Abuse.md) | A privileged task uses a writable action, script, executable or task definition. |
| Token privileges | [Token privilege abuse](./03-Token-Privileges/Token-Privileges.md) | whoami /priv shows a potentially useful assigned privilege. |
| Installer policy | [AlwaysInstallElevated](./04-File-and-Registry/AlwaysInstallElevated.md) | Both machine-wide and current-user installer policy values may be enabled. |
| Registry | [Registry abuse](./04-File-and-Registry/Registry-Abuse.md) | A privileged process reads a registry key or value the current user can modify. |
| Files and directories | [Writable directories](./04-File-and-Registry/Writable-Directories.md) | A privileged process uses files from a directory writable by the current user. |
| Startup items | [Startup and autorun abuse](./04-File-and-Registry/Startup-and-Autorun-Abuse.md) | A startup item or its target may be writable. |
| DLL loading | [DLL hijacking](./05-DLL-Hijacking/DLL-Hijacking.md) | A privileged application may load a DLL from an unsafe search location. |
| Local groups | [Privileged groups](./06-Privileged-Groups/Privileged-Groups.md) | The current account belongs to a group that grants useful local rights. |
| UAC | [UAC assessment](./07-UAC/UAC-Bypass.md) | The current account is already a local administrator but has a filtered token. |
| Kernel and drivers | [Kernel and driver exploitation](./08-Kernel/Kernel-Exploitation.md) | The exact build, patch level or driver matches a known vulnerability. |
| Local software | [Local application exploitation](./09-Local-Software-Exploitation/Local-Application-Exploitation.md) | An installed application or third-party component has a relevant local vulnerability. |

Credential discovery is documented separately in [Windows Credential Discovery](../../05-Credential-Discovery.md). A newly found credential may provide another account or service context, so revisit these guides when credentials are discovered.

## Command conventions

- Windows commands are shown in **PowerShell** and **CMD.exe** when both shells support the same task.
- Each code block is labelled with the shell where the command should run.
- When no direct native equivalent exists, the guide says so and gives the closest practical alternative.
- Replace values written as __LIKE_THIS__ with information collected from the lab.
- Read the command explanation before running it. Some commands only enumerate; others change configuration or system state.
- Kali/Linux commands are labelled separately.
- Do not put real passwords, flags, hashes, tokens or private keys in public notes.

See the [Command and Placeholder Style Guide](../../../COMMAND-STYLE.md) for the repository-wide format.

## Prove the path

For every potential escalation, record:

| Question | Evidence |
|---|---|
| What object is vulnerable? | Exact service, task, file, directory, registry key, DLL or privilege. |
| Who controls it? | Current user, group membership and effective permissions. |
| Who consumes it? | Service account, task principal or process identity. |
| What can be changed? | Executable, script, configuration, registry value, DLL path or task definition. |
| What triggers it? | Service start, task trigger, logon, application action or reboot. |
| What is the result? | Verified identity after execution. |

## Common false positives

- A service running as SYSTEM is not automatically vulnerable.
- Write access to a file is different from write access to the service object.
- Read access to a registry key does not mean the key can be changed.
- A writable folder matters only when a privileged process uses content from it.
- A token privilege may be disabled or unusable for the attempted operation.
- A UAC policy value does not prove a particular bypass works.
- An application or kernel CVE must match the exact affected version and prerequisites.

## Suggested study order

1. Service misconfiguration, service DACLs and unquoted service paths.
2. Scheduled tasks, token privileges and privileged groups.
3. Writable files/directories, registry, startup items and AlwaysInstallElevated.
4. DLL hijacking and privileged service management interfaces.
5. UAC, local application vulnerabilities and kernel/driver research.

Keep this index short. Put the full explanation in the dedicated technique file, not here.
