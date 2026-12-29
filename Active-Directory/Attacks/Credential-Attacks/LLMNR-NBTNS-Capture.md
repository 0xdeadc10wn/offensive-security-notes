# LLMNR / NBT-NS Poisoning and NetNTLM Capture

## Objective
In an authorised lab, identify whether name-resolution fallback can expose NetNTLM challenge-response material when a client requests a nonexistent hostname.

## Minimal theory
Windows name resolution may fall back to LLMNR or NBT-NS. A responder on the same network can answer the request and receive an authentication attempt. The captured challenge-response is not a plaintext password.

## Prerequisites
- Kali host on the same reachable lab network/VPN segment.
- A permitted test environment where poisoning is explicitly in scope.
- Correct interface name.

## Enumeration

```bash
# Identify the network interfaces and addresses on Kali.
ip -br address
# Observe LLMNR and NetBIOS name-service traffic.
sudo tcpdump -ni __INTERFACE__ 'udp port 5355 or udp port 137'
```

## Capture in a lab

```bash
# Start Responder on the lab-facing interface.
sudo responder -I __INTERFACE__ -dwv
```

Alternative capture/relay workflow should only be used when explicitly authorised and when the relay target and protections are understood.

## Command breakdown
- `ip -br address`: concise interface/address listing.
- `tcpdump -ni`: capture without name resolution; `-i` selects interface.
- `udp port 5355 or udp port 137`: BPF filter for LLMNR and NetBIOS Name Service.
- `responder`: tool that can answer selected local name-resolution requests and capture authentication attempts.
- `-I`: interface to listen on.
- `-d`: enables the tool's DHCP-related responses where supported by the version.
- `-w`: enables its WPAD proxy server.
- `-v`: verbose output.

## Verification
Responder may save NetNTLMv2 challenge-response material under its log directory. Identify the account and format, then perform offline password auditing only if permitted:
```bash
# Audit a captured NetNTLMv2 response using Hashcat mode 5600.
hashcat -m 5600 __CAPTURE_FILE__ __WORDLIST__
# Display recovered values.
hashcat -m 5600 __CAPTURE_FILE__ --show
```

## Troubleshooting
- **No traffic**: confirm same network segment, interface and that a client actually performs a failed name lookup.
- **No captured authentication**: a name query alone does not guarantee a client sends credentials.
- **Responder binds wrong interface**: check `ip -br address` and select the VPN interface.
- **Hashcat cannot parse**: use the correct capture line and mode.

## OSCP notes
Understand the distinction between LLMNR/NBT-NS poisoning, NetNTLM capture and NTLM relay. SMB signing and EPA/channel binding can affect relay paths. Never poison networks outside the authorised lab.

## References
- https://github.com/ ಸುರ? 
- https://hashcat.net/wiki/doku.php?id=example_hashes
