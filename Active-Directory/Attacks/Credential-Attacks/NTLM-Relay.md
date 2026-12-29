# NTLM Relay

## Objective
Relay an NTLM authentication attempt to another service when the target and protocol protections permit it. A relay is not password cracking: the authentication exchange is forwarded to a destination.

## Minimal theory
A relay can succeed when the destination accepts NTLM and protections such as SMB signing, EPA or channel binding do not prevent the relevant relay path. Identify the exact source, destination and protocol before testing.

## Prerequisites
- Explicit authorisation for poisoning/relay activity.
- A reachable target service that accepts NTLM.
- A source authentication event.
- A relay target with compatible protocol and protections.

## Enumeration

```bash
# Check SMB signing and host information on a target.
nxc smb __TARGET_IP__
# Enumerate SMB signing across a lab subnet.
nxc smb __SUBNET_CIDR__ --gen-relay-list relay-targets.txt
# Identify common directory and SMB services.
nmap -Pn -sV -p 139,445,389,636 __TARGET_IP__
```

## Controlled relay example

```bash
# Start the Impacket SMB relay listener using a prepared in-scope target list.
impacket-ntlmrelayx -tf relay-targets.txt -smb2support
```

A separate authorised source event is required for a relay attempt. Do not trigger unsolicited authentication against systems outside the lab.

## Command breakdown
- `nxc smb`: NetExec SMB module.
- `--gen-relay-list`: writes hosts whose SMB configuration appears suitable for the tool's relay-list criteria.
- `impacket-ntlmrelayx`: Impacket NTLM relay tool.
- `-tf`: target file containing relay destinations.
- `-smb2support`: enables SMB2 support in the relay listener.

## Verification
Review relay output for the destination, authenticated identity and result. A captured NetNTLM challenge-response is not proof that a relay succeeded. Confirm access using the exact destination service and identity.

## Troubleshooting
- **SMB signing required**: SMB-to-SMB relay is generally blocked by signing requirements.
- **EPA/channel binding**: may block HTTP-to-LDAP or other relay paths.
- **No incoming authentication**: the listener does not create an authentication event by itself.
- **Target list empty**: verify reachability, signing detection and subnet scope.

## OSCP notes
Know the difference between capture, cracking and relay. Understand SMB signing and LDAP protections at a conceptual and enumeration level. Treat relay tooling as a controlled lab technique, not a default first move.

## References
- https://github.com/fortra/impacket
- https://www.netexec.wiki/
