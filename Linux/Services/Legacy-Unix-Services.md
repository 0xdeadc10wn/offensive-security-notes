# Legacy Unix Services: Finger, Ident and r-services

## Objective

Recognise older Unix information and remote-login services that occasionally appear in CTF/OSCP-style labs. These services are less common than SSH/FTP/HTTP, so enumerate them when discovered rather than spending time scanning them blindly.

## Ports

| Port | Service | Purpose |
|---:|---|---|
| 79/TCP | Finger | May disclose user/session information |
| 113/TCP | Ident / auth | Reports the user associated with a TCP connection, when available |
| 512/TCP | rexec | Remote command execution service |
| 513/TCP | rlogin | Remote interactive login |
| 514/TCP | rsh or syslog depending on transport/service | Remote shell or logging; verify the actual protocol |
| 1524/TCP | No universal service assignment | In old labs may be an unexpected shell listener; identify before interacting |

## 1. Identify the service

```bash
# Check the legacy service ports and identify what is actually listening.
nmap -Pn -sV -sC -p79,113,512,513,514,1524 __TARGET_IP__
```

Do not identify a service based only on its port number. In particular, TCP/514 may be rsh while UDP/514 is commonly syslog.

## 2. Finger (79)

```bash
# Query the Finger service for its default listing, if supported.
finger @__TARGET_IP__

# Query a specific candidate account.
finger __USERNAME__@__TARGET_IP__

# Use Nmap's Finger script where available.
nmap -Pn -p79 --script finger __TARGET_IP__
```

Finger may disclose account names, login state, idle time or other user information. Many systems disable it or restrict its output.

## 3. Ident (113)

Ident is not a general username-dump service. It answers a query about the owner of a particular TCP connection between two ports.

Use Nmap service detection and the `auth-owners` script when there is a relevant TCP connection to investigate. The script's usefulness depends on having a connection tuple it can query:

```bash
# Identify ident service and attempt to associate existing connections with local users.
nmap -Pn -sV -p113 --script auth-owners __TARGET_IP__
```

A result may be unavailable if the daemon is disabled, the connection tuple is not active or firewall rules block the query.

## 4. rlogin / rsh / rexec

```bash
# Identify which r-services ports are exposed.
nmap -Pn -sV -p512,513,514 __TARGET_IP__
```

These protocols may rely on legacy host-based trust such as `/etc/hosts.equiv` or per-user `.rhosts` files. If access is explicitly available in the lab, test with the corresponding client:

```bash
# Attempt rlogin only when the service is confirmed and the lab permits it.
rlogin -l __USERNAME__ __TARGET_IP__

# Show client syntax for remote shell execution.
man rsh
```

Do not assume a username alone is sufficient. Trust configuration, source host, reserved source ports and server policy affect authentication. Avoid guessing credentials or attempting trust abuse outside scope.

## 5. Unexpected listener on 1524

```bash
# Connect to identify the service banner or protocol.
nc -nv __TARGET_IP__ 1524
```

Some old training systems use this port for a preconfigured shell/backdoor, but it has no universal meaning. If it returns a shell, verify the remote identity and permissions with `id`; do not assume the shell is root.

## Command breakdown

- `finger`: queries the Finger protocol.
- `@__TARGET_IP__`: asks the target for its default Finger listing.
- `auth-owners`: Nmap script that may query identd to identify the owner of a connection.
- `rlogin`: legacy remote interactive login client.
- `rsh`: legacy remote command client.
- `nc -nv`: opens a raw TCP connection without name resolution.

## OSCP notes

These are recognition-level checks. Focus on identifying the service accurately, understanding the trust/authentication model and recording any information disclosed. Do not treat a port match as proof of a vulnerable configuration.

## References

- [Nmap NSE scripts](https://nmap.org/nsedoc/scripts/)
- [RFC 1413 - Identification Protocol](https://www.rfc-editor.org/rfc/rfc1413)
- [Finger Protocol RFC 1288](https://www.rfc-editor.org/rfc/rfc1288)
