# Group Policy Object (GPO) Permission Abuse

## Objective
Identify a GPO that the current principal can modify and determine whether that GPO applies to a valuable user or computer.

## Minimal theory
A GPO contains policy settings and may include scripts or files stored in SYSVOL. Editing a GPO is useful only if it is linked to the relevant scope and the target processes the changed policy.

## Prerequisites
- Authenticated domain context.
- Permission to read GPO and OU links.
- Evidence of edit rights on the GPO and policy scope.
- Lab permission before changing policy.

## Enumeration

**PowerShell**
```powershell
# List domain GPOs.
Get-GPO -All | Select-Object DisplayName,Id,GpoStatus
# Inspect links and inheritance for an OU.
Get-GPInheritance -Target '__OU_DN__'
# Read GPO permissions.
Get-GPPermission -Guid '__GPO_GUID__' -All
```

**CMD.exe**
```cmd
REM Generate a Group Policy results report for the current computer.
gpresult /r
REM Generate a detailed HTML report.
gpresult /h "%TEMP%\gp-report.html"
```

## SYSVOL inspection

**Kali / Linux**
```bash
# List SYSVOL and inspect readable policy content.
smbclient //__DC_IP__/SYSVOL -U '__DOMAIN_FQDN__/__USERNAME__'
```

## Command breakdown
- `Get-GPO -All`: lists GPOs in the domain.
- `Get-GPInheritance`: shows linked GPOs and inheritance for a target OU/domain.
- `Get-GPPermission`: displays security permissions on a GPO.
- `gpresult /r`: reports resultant policy for current user/computer.
- `gpresult /h`: writes an HTML report.
- `__OU_DN__` and `__GPO_GUID__`: replace with the target OU distinguished name and GPO GUID.

## Execution
Do not change a GPO merely because it is visible. First establish the exact edit permission, link, security filtering, WMI filtering and target computer/user. In a lab, use the supported Group Policy Management tools to make a reversible test change, then force/await policy refresh only on the designated target.

## Verification
On the target, run `gpresult /r` or `gpresult /h` and confirm the policy applies. Verify the expected setting changed. Restore the original GPO state after the exercise.

## Troubleshooting
- **GPO not applied**: check link, OU location, security filtering, WMI filter and inheritance.
- **Access denied**: read access is not edit access.
- **No RSAT cmdlets**: install/load GroupPolicy module where permitted.
- **Policy refresh delayed**: understand normal refresh intervals and use only approved lab refresh methods.

## OSCP notes
Treat GPO abuse as conditional. Focus on identifying write permissions and proving that the GPO affects a relevant target. Avoid broad policy changes.

## References
- https://learn.microsoft.com/en-us/powershell/module/grouppolicy/
- https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview
