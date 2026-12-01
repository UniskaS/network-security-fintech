# Securing the FinTech Pty Ltd Enterprise Network

A layered, defence-in-depth redesign of a financial company's network (Melbourne HQ + two branch offices), built and tested in **Cisco Packet Tracer**.

**Context:** Group project (team of 2) for NIT3006 Advanced Network Security, Victoria University, 2026.

## The problem
The baseline network was completely flat: every device (workstations, servers, ATMs, cameras, guest laptops) could reach every other device. Management used Telnet and HTTP, inter-site traffic crossed the WAN in clear text, and there was no central authentication, no perimeter and no DMZ. One compromised machine meant full access to everything.

## Topology
![Topology](images/topology.png)

```
Internet (EXT-Host) → ISP-RTR → HQ-ASA → HQ-SW → HQ-RTR ═ IPsec VPN ═ B1-RTR / B2-RTR
                                   ↓ DMZ
                                HQ-Web
```

## What was built

| # | Control | Implementation | Why |
|---|---------|----------------|-----|
| 1 | VLAN segmentation | 12 VLANs across 3 switches, router-on-a-stick sub-interfaces, central DHCP with `ip helper-address`, unused ports shut down in blackhole VLAN 999 | Containment and least privilege |
| 2 | SSH & HTTPS | SSHv2 with 2048-bit RSA keys on all 6 devices, Telnet disabled, VTY access-class limiting SSH to the management VLAN via a jump host, HTTPS only on the web server | Encrypt management traffic and separate the management plane from the data plane |
| 3 | Site-to-site IPsec VPN | Hub-and-spoke; ISAKMP (AES-256, SHA, DH group 5) + ESP transform set; crypto maps on WAN interfaces | The WAN is untrusted |
| 4 | TACACS+ AAA | Central authentication for all devices, admin (priv 15) and read-only (priv 1) roles, local fallback to prevent lockout | Accountability and central control |
| 5 | Extended ACLs | Named ACLs inbound on each VLAN sub-interface (banking, HR, IT, ATM, guest, monitor) | Routing enables, ACLs control |
| 6 | Cisco ASA firewall | Inside (100) / DMZ (50) / outside (0) zones; outside→DMZ only TCP 443; DMZ→inside only TCP 8443 to the app server | Isolate the most exposed server |

## Verification
Every control was tested, not just configured.

**Segmentation:** named VLANs with their access ports, unused ports isolated in VLAN 999
![VLAN table](images/vlan-brief.png)

**IPsec VPN:** both tunnels `QM_IDLE / ACTIVE` at the hub
![ISAKMP SA](images/isakmp-sa-hub.png)

Branch 1 spoke showing an active ESP association (AES-256 / SHA-HMAC) with packets encapsulated and decapsulated
![IPsec SA at Branch 1](images/ipsec-sa-branch1.png)

**Access control:** extended named ACLs per VLAN
![ACLs](images/acl-hit-counters.png)

**ASA firewall:** outside→DMZ permits only TCP 443; DMZ→inside permits only TCP 8443 to the app server
![ASA access lists](images/asa-access-lists.png)

An external host is blocked from reaching the internal database...
![External host blocked](images/external-host-blocked.png)

...while HTTPS to the DMZ web server succeeds
![HTTPS allowed](images/https-to-dmz-allowed.png)

## A problem I solved
After enabling TACACS+, every SSH login failed with `% Login invalid` even though the key and credentials matched. Using `debug aaa authentication`, I found two causes: the server's client entry used the wrong source IP (the router sources TACACS+ from its VLAN 50 sub-interface, not the management interface), and enabling `aaa new-model` had cleared the login method from the VTY lines. Fixing both restored central authentication.

## Key takeaways
- Defence in depth: no single control is enough on its own
- The source address a device uses matters as much as the credentials in AAA
- Troubleshoot from Layer 1 upward before blaming higher-layer configuration

## Tools
Cisco Packet Tracer · Cisco IOS · Cisco ASA · TACACS+ · IPsec · SSH

## Repository structure
```
├── README.md
├── images/        # topology and verification screenshots
└── network-security.pkt   # Packet Tracer project file
```

## Notes
All passwords, keys and pre-shared secrets are redacted or omitted. This is a lab environment built for educational purposes.

## Author
**Uniska Sthapit** – Bachelor of IT (Network and System Computing), Victoria University Sydney
[GitHub](https://github.com/UniskaSthapit)
