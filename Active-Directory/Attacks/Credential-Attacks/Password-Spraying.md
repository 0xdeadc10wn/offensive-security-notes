# Password Spraying

## Objective
Test one or a small number of likely passwords against a list of domain accounts. Unlike brute force, spraying limits attempts per account to reduce lockout risk. Only perform this in an authorised lab or assessment and follow the stated lockout policy.

## Minimal theory
Authentication is attempted against a domain service such as SMB, LDAP or Kerberos. A successful result validates the credential pair; it does not automatically grant local administrator or remote logon rights.

## Prerequisites
- Domain name, DC/target IP and a username list.
- A password candidate supported by lab evidence or the assessment rules.
- Knowledge of lockout threshold, observation window and permitted attempt rate.

## Enumeration

**Kali / Linux**
```bash
# Check a single known account before any broader test.
nxc smb __DC_IP__ -u '__USERNAME__' -p '__PASSWORD__' -d '__DOMAIN_FQDN__'
# Enumerate domain users where the service permits it.
nxc smb __DC_IP__ -u '__USERNAME__' -p '__PASSWORD__' -d '__DOMAIN_FQDN__' --users
```

## Execution

**Kali / Linux, SMB**
```bash
# In a lab with an explicitly permitted test window, try one candidate against the supplied user list.
nxc smb __DC_IP__ -u __USER_LIST_FILE__ -p '__PASSWORD__' -d '__DOMAIN_FQDN__' --continue-on-success
```

**Alternative: Kerberos pre-authentication check**
```bash
# Test a candidate password against the supplied user list through Kerberos.
kerbrute passwordspray -d __DOMAIN_FQDN__ --dc __DC_IP__ __USER_LIST_FILE__ '__PASSWORD__'
```

## Command breakdown
- `nxc smb`: NetExec's SMB module.
- `__DC_IP__`: Domain Controller IP.
- `-u`: Username or username-list file, depending on the tool.
- `-p`: Password candidate.
- `-d`: Domain name.
- `--users`: Requests user enumeration.
- `--continue-on-success`: Continues testing after a valid credential is found. It does **not** make spraying safe from lockouts.
- `kerbrute passwordspray`: Performs a Kerberos password-spray operation.
- `--dc`: Selects the KDC/DC to contact.

## Verification and next steps
A success marker means the service accepted the credentials. Record the exact account, service and host. Then test permitted access separately:
```bash
nxc smb __TARGET_IP__ -u '__USERNAME__' -p '__PASSWORD__' -d '__DOMAIN_FQDN__' --shares
nxc winrm __TARGET_IP__ -u '__USERNAME__' -p '__PASSWORD__' -d '__DOMAIN_FQDN__
```
Share access and WinRM access are different permissions.

## Troubleshooting
- **STATUS_LOGON_FAILURE**: check domain format, username format, password and account state.
- **STATUS_ACCOUNT_LOCKED_OUT**: stop immediately; do not retry.
- **No response / timeout**: verify routing, port reachability and target IP.
- **Kerberos clock errors**: synchronise the lab clock where permitted.

## OSCP notes
Prefer one carefully justified candidate over broad guessing. Never assume a common password is safe to spray. Password spraying is a credential-validation technique, not a privilege-escalation technique.

## References
- https://www.netexec.wiki/
- https://github.com/ropnop/kerbrute
