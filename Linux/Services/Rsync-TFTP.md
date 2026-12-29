# Rsync and TFTP Enumeration

## Objective

Check whether file-transfer services expose modules, directories or configuration/backup files that can provide useful information or credentials.

## 1. Rsync (TCP 873)

Rsync can expose named modules. A module may allow anonymous listing, download or, in some cases, upload. Test permissions carefully.

**Enumeration**

```bash
# Identify rsync and its version.
nmap -Pn -sV -p873 __TARGET_IP__

# List available rsync modules.
rsync --list-only rsync://__TARGET_IP__/

# List files in a discovered module.
rsync --list-only rsync://__TARGET_IP__/__MODULE_NAME__/
```

**Download an exposed module for offline inspection**

```bash
# Download readable files from a module into a local directory.
mkdir -p ./rsync-download
rsync -av rsync://__TARGET_IP__/__MODULE_NAME__/ ./rsync-download/
```

**Nmap alternative**

```bash
# Enumerate rsync modules with Nmap.
nmap -Pn -p873 --script rsync-list-modules __TARGET_IP__
```

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `rsync://` | URI scheme | Selects the rsync daemon protocol. |
| `--list-only` | Flag | Lists remote files without downloading them. |
| `-a` | Flag | Archive mode for the local sync operation. |
| `-v` | Flag | Verbose output. |
| `__MODULE_NAME__` | Placeholder | Replace with a module name returned by enumeration. |

Look for backups, source code, deployment files, SSH material, configuration files and scripts. A listed module does not necessarily allow writing.

## 2. TFTP (UDP 69)

TFTP is a simple file-transfer protocol. It has no normal user authentication, so server configuration and network restrictions are important. Many servers allow only specific files or directories.

**Enumeration**

```bash
# Check UDP port 69.
sudo nmap -Pn -sU -sV -p69 __TARGET_IP__

# Run Nmap's TFTP filename-enumeration script if installed. This script tests a list of candidate filenames and is intrusive; use it only when the lab scope permits:
sudo nmap -Pn -sU -p69 --script tftp-enum __TARGET_IP__
```

**Manual client**

```bash
# Start the local TFTP client.
tftp __TARGET_IP__
```

Commands inside the TFTP client:

```text
verbose
binary
get __REMOTE_FILE__
quit
```

Only attempt `put` when the lab explicitly authorises writing to the server. Prefer downloading a permitted file into a dedicated working directory and inspect it locally.

## Command breakdown

- `-sU`: performs UDP scanning.
- `tftp-enum`: Nmap script that attempts to identify exposed TFTP filenames, depending on the local script/version.
- `verbose`: toggles TFTP client transfer details.
- `binary`: selects binary transfer mode, appropriate for archives and executables.
- `get`: downloads a remote file.
- `__REMOTE_FILE__`: replace with a filename discovered through enumeration or provided by the lab.

## Common problems

- **Rsync shows no modules:** the daemon may require a module name, use authentication, or not allow anonymous listing.
- **Rsync permission denied:** module visibility and read/write rights are separate.
- **TFTP timeout:** UDP filtering, server allowlists or filename restrictions may apply.
- **TFTP file not found:** path and case may matter; TFTP servers often restrict clients to a configured root directory.

## OSCP notes

Rsync and TFTP are not always present, but they are worth recognising. The goal is to discover exposed files and configuration—not to assume every transfer service is writable.

## References

- [Nmap rsync-list-modules](https://nmap.org/nsedoc/scripts/rsync-list-modules.html)
- [Nmap NSE scripts](https://nmap.org/nsedoc/scripts/)
- [rsync manual](https://download.samba.org/pub/rsync/rsync.1)
