# NTDS.dit Extraction with Volume Shadow Copy

## Objective
In an authorised lab, understand how a principal with sufficient backup or administrative rights can obtain a consistent copy of the AD database and SYSTEM hive for offline analysis.

## Minimal theory
The NTDS.dit database is normally locked while AD DS is running. Volume Shadow Copy can create a point-in-time snapshot. The database alone is not enough to recover password hashes; the SYSTEM hive contains the boot key material needed by offline tooling.

## Prerequisites
- Administrative or equivalent backup privileges on the Domain Controller.
- Permission to create/read a shadow copy.
- Sufficient disk space and an approved lab scope.

## Enumeration

**PowerShell**
```powershell
# Check current identity and enabled privileges.
whoami /all
# List existing shadow copies.
vssadmin list shadows
```

**CMD.exe**
```cmd
REM Display the current security context and privileges.
whoami /all
REM List existing Volume Shadow Copy snapshots.
vssadmin list shadows
```

## Execution overview
Use the approved backup workflow for the lab to create a snapshot and copy the database and SYSTEM hive from the snapshot. Avoid deleting or altering existing snapshots.

Example commands for inspecting the relevant files after they have been copied to an authorised analysis host:

```bash
# Extract domain account hashes from the copied database and SYSTEM hive.
impacket-secretsdump -ntds __NTDS_COPY__ -system __SYSTEM_HIVE_COPY__ LOCAL
```

## Command breakdown
- `vssadmin list shadows`: lists snapshots; it does not create one.
- `whoami /all`: displays identity, groups and privileges.
- `impacket-secretsdump -ntds`: selects the copied AD database.
- `-system`: supplies the SYSTEM hive needed to derive the boot key.
- `LOCAL`: tells secretsdump to parse the supplied local database files.
- `__NTDS_COPY__` / `__SYSTEM_HIVE_COPY__`: paths to copies made within the lab.

## Verification
Successful parsing reports domain accounts and password-derived material. Protect the output as sensitive. Do not confuse access to a file with having the privileges needed to create a consistent copy.

## Troubleshooting
- **Access denied**: confirm backup/administrator rights and snapshot access.
- **Database parse error**: ensure the NTDS.dit and SYSTEM hive are from the same snapshot.
- **Missing boot key**: provide the correct SYSTEM hive.
- **No space**: check snapshot storage limits and stop rather than disrupting the DC.

## OSCP notes
For OSCP preparation, understand the privilege requirement and the role of VSS, NTDS.dit and SYSTEM. Prioritise credential discovery and directory replication concepts; this is an additional scenario rather than a guaranteed exam path.

## References
- https://github.com/fortra/impacket
- https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/vssadmin
