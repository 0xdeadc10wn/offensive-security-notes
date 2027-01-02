# Active Directory Authentication Assessment

## Objective

Assess how domain credentials are accepted, identify weak password practices and understand where NTLM/Kerberos authentication can be abused. All authentication testing must stay within the authorised scope and respect account lockout policy.

> **Command format:** Replace values written as __LIKE_THIS__ with the matching target or lab value. See the [Command and Placeholder Style Guide](../COMMAND-STYLE.md) for placeholder names, command comments and breakdown labels.

## 1. Understand the account and domain policy first

Before testing passwords, identify:
- Domain name and Domain Controller.
- Whether the account is local or domain-based.
- Password policy and lockout threshold/duration.
- Whether smart-card or MFA requirements apply.
- Which services are in scope.
- Whether the engagement explicitly permits password spraying or relay testing.

On a domain-joined Windows host:

~~~cmd
REM Display the domain account password and lockout policy.
net accounts /domain
~~~

With the ActiveDirectory PowerShell module:

~~~powershell
# Display the domain's default password and lockout policy.
Get-ADDefaultDomainPasswordPolicy
~~~

Do not guess a lockout threshold. If policy cannot be established, avoid multi-account password testing.

## 2. Validate a known credential

Test a known credential against the service where it was discovered first. If further validation is justified and in scope, use a single low-impact authentication check against the intended protocol.

Examples with NetExec:

~~~bash
# Check SMB information or access on the target.
nxc smb __TARGET_IP__ -u __USERNAME__ -p '__PASSWORD__'

# Check whether the supplied account can authenticate to WinRM.
nxc winrm __TARGET_IP__ -u __USERNAME__ -p '__PASSWORD__'

# Check whether the supplied account can authenticate to MSSQL.
nxc mssql __TARGET_IP__ -u __USERNAME__ -p '__PASSWORD__'
~~~

Record the account format, service, authentication result and privilege level. A successful authentication is not automatically administrative access.

Exact protocol support and options depend on the installed NetExec version. Use nxc --help and protocol-specific help.

## 3. Password spraying

Password spraying tests a small number of likely passwords across many accounts, instead of trying many passwords against one account. It can still lock accounts and generate alerts.

Only perform it when:
- The rules of engagement explicitly allow it.
- The lockout policy is understood.
- The account list is in scope and obtained legitimately.
- Rate limits and stop conditions are defined.
- The test is coordinated with the engagement plan.

Do not use an uncontrolled loop or a large password list. A single failed authentication can have operational consequences in a real domain.

## 4. AS-REP Roasting and Kerberoasting

These are Kerberos account-configuration/password-auditing techniques. They now have separate guides in the [Kerberos section](./02-Kerberos/README.md):

- [AS-REP Roasting](./02-Kerberos/02-AS-REP-Roasting.md) targets accounts that do not require Kerberos pre-authentication.
- [Kerberoasting](./02-Kerberos/03-Kerberoasting.md) requests service tickets for SPN-bearing accounts using valid domain credentials.

They should not be confused with password spraying or NTLM relay.

## 5. NTLM and Pass-the-Hash concepts

NTLM is a challenge-response authentication protocol. In an authorised lab, a captured or otherwise legitimately obtained NT hash may sometimes authenticate to a service without recovering the plaintext password. This is commonly called Pass-the-Hash.

Conditions vary by protocol, host policy and tool. Do not assume an NT hash will work everywhere, and do not treat a hash as harmless just because it is not plaintext.

Use only hashes obtained in the authorised environment. Do not publish them in public notes.

## 6. NTLM relay: prerequisites, not assumptions

Relay attacks forward authentication material to another service. Feasibility depends on the source, destination and protocol protections.

Investigate:
- SMB signing requirements.
- LDAP signing and channel binding.
- Extended Protection for Authentication (EPA).
- Whether the target service accepts the relayed authentication.
- Whether the relayed identity has useful permissions.
- Network reachability and engagement authorisation.

SMB signing not being required on one host does not, by itself, prove a viable relay path. Confirm all relevant conditions and destination protections.

## 7. Account and authentication observations

| Finding | Interpretation / next step |
|---|---|
| Credential works on SMB | Enumerate permitted shares and local/domain context |
| Credential works on WinRM | Confirm remote-management rights and current identity |
| Credential works on RDP | Confirm interactive logon and user/group rights |
| Account has SPN | Assess Kerberoasting conditions; do not assume weak password |
| Account does not require pre-auth | Assess AS-REP exposure |
| SMB signing not required | Record relay-relevant condition; assess destination protections |
| Repeated failures or lockout warnings | Stop testing and reassess scope/policy |

## 8. Defensive recommendations

- Use long, unique passwords and managed service accounts.
- Enforce appropriate lockout and monitoring controls.
- Prefer Kerberos and reduce unnecessary NTLM use.
- Require SMB signing where appropriate.
- Configure LDAP signing and channel binding.
- Use EPA for supported services.
- Monitor authentication anomalies and service-ticket activity.

## References

- [Microsoft - Kerberos authentication overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview)
- [Microsoft - NTLM overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/ntlm-overview)
- [Microsoft - SMB security enhancements](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-security)
- [HTB Academy - Active Directory Enumeration & Attacks](https://academy.hackthebox.com/course/preview/active-directory-enumeration--attacks/introduction-to-active-directory-enumeration--attacks)
