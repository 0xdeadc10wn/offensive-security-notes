# LDAP Pass-Back from an AD-Integrated Application

## Objective
Assess whether an application or device that connects to LDAP can be induced, through its supported configuration workflow, to disclose or send its configured bind credentials to an LDAP endpoint you control in an authorised lab.

## Minimal theory
Some appliances expose LDAP server, port, bind username and password settings. If the application performs a test bind after configuration changes, pointing it at a controlled listener may reveal the authentication attempt. This is application-specific, not a universal LDAP feature.

## Prerequisites
- Access to the application's LDAP configuration page or supported test workflow.
- Lab authorisation to change the LDAP endpoint.
- A listener reachable from the application host.

## Enumeration

**Kali / Linux**
```bash
# Identify LDAP and web services exposed by the lab target.
nmap -Pn -sV -p 80,443,389,636 __TARGET_IP__
# Inspect LDAP RootDSE where anonymous base queries are allowed.
ldapsearch -x -H ldap://__DC_IP__ -b '' -s base '(objectClass=*)' namingContexts defaultNamingContext dnsHostName
```

## Controlled listener

```bash
# Start a simple TCP listener on the port selected in the application configuration.
sudo nc -lvnp __PORT__
```

Configure the lab application to use the listener IP and port, then invoke only its normal connection-test or bind action. Observe whether it sends a bind request or other data. A plain TCP listener may show raw LDAP bytes rather than a neatly decoded username/password.

## Alternative: inspect LDAP traffic

```bash
# Capture LDAP traffic to inspect the bind exchange in Wireshark or tshark.
sudo tcpdump -ni __INTERFACE__ -s0 -w ldap-passback.pcap 'tcp port __PORT__'
```

## Command breakdown
- `nmap -sV`: identify exposed services and versions.
- `ldapsearch -x`: performs simple/anonymous LDAP search.
- `-H ldap://...`: LDAP server URI.
- `-b '' -s base`: queries only RootDSE.
- `nc -lvnp`: listen verbosely on a chosen TCP port without DNS resolution.
- `tcpdump -s0 -w`: capture full packets and write them to a PCAP file.
- `__PORT__`: listener port matching the application configuration.
- `__INTERFACE__`: Kali interface connected to the lab network.

## Verification
Confirm that the application host connected to the listener and determine whether an LDAP bind was attempted. Do not assume a TCP connection proves credentials were disclosed. LDAP simple binds are readable only if the transport is unencrypted; LDAPS or StartTLS changes what can be observed.

## Troubleshooting
- **No connection**: check routing, firewall, listener binding and the application test action.
- **Only binary data**: LDAP is a binary protocol; inspect the PCAP with Wireshark.
- **No credentials visible**: TLS may be enabled, the application may not bind during testing, or the bind identity may not be sent.
- **Connection refused**: verify listener port and address.

## OSCP notes
Treat this as an application-specific credential-discovery path. Do not change a production LDAP configuration. Record the exact application behaviour and whether the discovered credential is for LDAP, a local appliance account or another identity.

## References
- https://www.rfc-editor.org/rfc/rfc4511
- https://www.rfc-editor.org/rfc/rfc4513
