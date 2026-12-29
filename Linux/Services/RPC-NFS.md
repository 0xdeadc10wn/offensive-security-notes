# RPCbind and NFS Enumeration

## Objective

Use RPCbind to discover RPC services, identify NFS exports, and determine whether exported filesystems expose useful files or unsafe write permissions.

## Ports

- TCP/UDP 111: rpcbind / portmapper.
- TCP/UDP 2049: NFS.
- Mountd, lock manager and status services may use additional dynamic ports. Use RPC enumeration rather than assuming every NFS component uses only 111 and 2049.

## 1. Enumerate RPC services

```bash
# List registered RPC programs and their ports.
rpcinfo -p __TARGET_IP__

# Ask Nmap to enumerate the RPC portmapper.
nmap -Pn -sV -p111 --script rpcinfo __TARGET_IP__

# Check both common RPC and NFS ports.
nmap -Pn -sV -p111,2049 __TARGET_IP__
```

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `rpcinfo -p` | Command + flag | Queries the portmapper and lists registered RPC programs, versions, transports and ports. |
| `-p` | Flag | Requests the registered program list from the portmapper. |
| `--script rpcinfo` | Nmap option | Runs the RPC program-enumeration NSE script. |
| `__TARGET_IP__` | Placeholder | Replace with the target host IP. |

Look for NFS, mountd, nlockmgr and related RPC program entries.

## 2. Enumerate NFS exports

```bash
# Ask the NFS server which exports it makes visible to this client.
showmount -e __TARGET_IP__

# Use Nmap to enumerate NFS exports.
nmap -Pn -p111,2049 --script nfs-showmount __TARGET_IP__

# Run the NFS-related discovery scripts supported by the local Nmap installation.
nmap -Pn -p111,2049 --script 'nfs-*' __TARGET_IP__
```

An export list shows paths and the client address/range allowed to access them. It does not prove that the current user can read or write every listed path.

## 3. Mount an export for read-only inspection

```bash
# Create a local mount point.
sudo mkdir -p /mnt/nfs-lab

# Mount the discovered export read-only and disable device files, setuid and execution.
sudo mount -t nfs -o ro,nosuid,nodev,noexec __TARGET_IP__:/__EXPORT_PATH__ /mnt/nfs-lab

# Inspect the mounted files.
find /mnt/nfs-lab -maxdepth 3 -type f -ls

# Unmount when finished.
sudo umount /mnt/nfs-lab
```

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `mount -t nfs` | Command + option | Mounts a remote NFS filesystem. |
| `-o` | Flag | Supplies mount options. |
| `ro` | Mount option | Mounts read-only. |
| `nosuid` | Mount option | Ignores setuid/setgid bits on the mounted filesystem. |
| `nodev` | Mount option | Does not interpret device files on the mount. |
| `noexec` | Mount option | Prevents direct execution of binaries from the mount. |
| `__EXPORT_PATH__` | Placeholder | Replace with an export path shown by enumeration. |
| `umount` | Command | Unmounts the remote filesystem. |

Only test write access when the lab explicitly requires it and the scope permits modification.

## 4. Understand NFS permission behaviour

Investigate:
- Export path and allowed client networks.
- Read-only versus read/write export.
- `root_squash` and `no_root_squash`.
- UID/GID ownership shown on files.
- Sensitive backups, SSH keys, configuration files and scripts.
- Whether a writable export maps remote identities to expected local UIDs.

**Important:** `root_squash` commonly maps remote root to an unprivileged identity. Do not assume root on Kali is root on the NFS server. `no_root_squash` is a high-risk export setting, but its presence alone does not prove an exploitable path; the export must also be writable and accessible from the attacking host.

## 5. Common problems

- **showmount returns no exports:** mountd may be filtered, exports may be restricted by client IP, or NFS may be configured differently.
- **mount says access denied:** check export client restrictions and path spelling.
- **Mounted files look owned by unexpected numeric IDs:** compare UID/GID values; the names may not resolve locally.
- **rpcinfo shows dynamic ports:** account for them in subsequent scans and firewall checks.

## OSCP notes

RPC/NFS is a high-value Linux enumeration path. Always check port 111 when present, enumerate registered programs, inspect export permissions and look for backups or sensitive files. Keep the first mount read-only.

## References

- [Nmap rpcinfo](https://nmap.org/nsedoc/scripts/rpcinfo.html)
- [Nmap nfs-showmount](https://nmap.org/nsedoc/scripts/nfs-showmount.html)
- [NFS manual pages](https://man7.org/linux/man-pages/man5/exports.5.html)
