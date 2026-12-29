# Linux Privilege Escalation Enumeration

## Objective

Build a clear picture of the current Linux security context and identify evidence-backed paths to a more privileged account. This guide is an enumeration checklist; a suspicious setting is a lead, not proof of exploitable privilege escalation.

## 1. Identify the current context

```bash
# Display UID, GID and supplementary groups.
id
groups

# Identify the current account and shell.
whoami
whoami -a 2>/dev/null || true
echo "$SHELL"

# Identify host and OS details.
hostname
uname -a
cat /etc/os-release
```

**What matters:** username, numeric UID/GID, group membership, kernel/architecture, distribution and shell. Re-run these after switching users or obtaining a different shell.

## 2. Check privilege-management tools

```bash
# See which privilege-management commands are installed and in PATH.
command -v sudo su doas pkexec

# If sudo exists, inspect the current sudo policy.
sudo -l

# Check whether su is available; it will require a valid target-account password.
su --help 2>&1 | head
```

The absence of `sudo` is not itself a vulnerability. It means `sudo -l` is unavailable and you should continue with other privilege boundaries. `su` requires valid credentials for the account you want to become. `doas` and `pkexec` only help when installed and appropriately configured.

## 3. Enumerate SUID and SGID files

```bash
# Find SUID files.
find / -type f -perm -4000 -ls 2>/dev/null

# Find SGID files.
find / -type f -perm -2000 -ls 2>/dev/null

# Inspect permissions and the real path of a suspicious binary.
ls -l __FILE_PATH__
readlink -f __FILE_PATH__
file __FILE_PATH__
```

**Command breakdown**
- `-perm -4000`: requires the SUID bit to be set.
- `-perm -2000`: requires the SGID bit to be set.
- `-type f`: limits results to regular files.
- `-ls`: prints detailed file metadata.
- `2>/dev/null`: hides permission-denied errors; it does not mean every path was successfully searched.

Compare unusual SUID/SGID binaries against known system packages and trusted references. Do not assume every SUID binary is exploitable.

## 4. Enumerate Linux capabilities

```bash
# Find files with assigned Linux capabilities.
getcap -r / 2>/dev/null

# Inspect a selected binary and its package ownership.
ls -l __FILE_PATH__
file __FILE_PATH__
```

Capabilities grant specific privileges to a process without necessarily granting full root. Record the exact capability, executable path, owner, version and how the executable is used. A capability such as `cap_net_raw` is not equivalent to root.

## 5. Inspect PATH and command resolution

```bash
# Display the current PATH order.
echo "$PATH"

# Show which executable will run for a command.
command -v __COMMAND_NAME__
type -a __COMMAND_NAME__

# Inspect common writable directories and the current directory.
ls -ld /tmp /var/tmp /dev/shm .
```

PATH order can matter when a privileged script invokes a command by its short name instead of an absolute path. However, a writable directory in PATH is only a lead. You must also prove that a privileged process runs with that PATH and invokes a replaceable command in a controllable way. Do not replace system commands or modify services on machines outside an authorised lab.

## 6. Check writable directories and files

```bash
# Find writable directories in likely assessment locations.
find /tmp /var/tmp /dev/shm /opt /usr/local /home -type d -writable -ls 2>/dev/null

# Find writable regular files in selected locations.
find /etc /opt /usr/local /var -type f -writable -ls 2>/dev/null

# Inspect ACLs on an interesting path when getfacl is installed.
getfacl -p __FILE_PATH__
```

Pay attention to scripts, service executables, configuration files, backup locations, parent-directory permissions and files that are executed by a more privileged process.

## 7. Inspect scheduled tasks and timers

```bash
# Inspect the system crontab and cron drop-in directory.
cat /etc/crontab
ls -la /etc/cron.d/

# Inspect common cron directories.
ls -la /etc/cron.hourly /etc/cron.daily /etc/cron.weekly /etc/cron.monthly 2>/dev/null

# List systemd timers and their associated units.
systemctl list-timers --all 2>/dev/null
```

For each task, identify its run-as identity, executable/script, arguments, trigger and write permissions on the script and every parent directory. A task running as root is not enough; the current user needs a meaningful way to influence its execution or input.

## 8. Inspect processes, services and listeners

```bash
# List processes with full command lines.
ps auxww

# List running systemd services.
systemctl list-units --type=service --state=running 2>/dev/null

# List listening TCP/UDP sockets and owning processes where permitted.
ss -lntup

# Inspect a selected service's unit definition.
systemctl cat __SERVICE_NAME__ 2>/dev/null
```

Look for custom services, unusual arguments, writable scripts, credentials in command lines and local-only services that may be reachable after gaining a foothold.

## 9. Search for credentials and configuration

```bash
# Search likely application and user locations for common credential keywords.
grep -RniE 'password|passwd|pwd|token|secret|api[_-]?key' /home /opt /var/www /etc 2>/dev/null

# Find common application/configuration files in likely locations.
find /home /opt /var/www /etc -type f \( -name '*.conf' -o -name '*.ini' -o -name '*.env' -o -name '*.config' -o -name '*.bak' \) -ls 2>/dev/null

# Inspect shell history files that are readable by the current user.
find /home -maxdepth 3 -type f \( -name '.bash_history' -o -name '.zsh_history' \) -readable -ls 2>/dev/null
```

A discovered secret may be stale or belong to an application rather than a Linux account. Validate it only against relevant in-scope services. Do not publish real credentials in notes.

## 10. Common interpretation mistakes

- **No sudo:** not a finding by itself; continue enumerating other mechanisms.
- **Root-owned symlink:** ownership of the symlink does not make the target execute as root. Inspect the target file and its permissions.
- **Writable /tmp in PATH:** only relevant if a privileged process uses that PATH and invokes a controllable relative command.
- **Capability present:** understand the exact capability and executable behaviour; do not equate it with root.
- **SUID present:** determine whether the binary's functionality permits a privilege boundary to be crossed.
- **Root process found:** a process running as root does not mean the current user can control it.
- **Cron entry found:** prove the task's execution context, trigger and controllable input/script.

## OSCP notes

Run a repeatable baseline before trying techniques. Prioritise identity/groups, SUID/SGID, capabilities, PATH, writable locations, cron/systemd, processes/services, listeners and credential/configuration hunting. Follow the evidence instead of running every privilege-escalation script blindly.

## References

- [Linux capabilities manual](https://man7.org/linux/man-pages/man7/capabilities.7.html)
- [find manual](https://man7.org/linux/man-pages/man1/find.1.html)
- [systemd timers](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html)
- [getcap manual](https://man7.org/linux/man-pages/man8/getcap.8.html)
