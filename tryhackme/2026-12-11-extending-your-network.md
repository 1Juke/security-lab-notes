# Extending Your Network — TryHackMe (recap)

Date: 2026-12-11
Module: Network Fundamentals

## What I learned

**Port forwarding**
- Opens specific ports on a router so a service running *inside* a LAN can be reached from *outside* (the internet).
- Without it, a service is only reachable within the same local network.
- Configured on the router/firewall; it maps a public port to an internal device:port (e.g. public :80 → 192.168.1.10:80).

**Firewalls**
- A firewall controls incoming/outgoing traffic against a set of rules (ACLs — Access Control Lists), deciding allow/deny by source/destination IP, port, and protocol.
- Two main types:
  - **Stateful** — tracks the whole connection and its state; one bad action can get the entire connection blocked; more resource-heavy but "smarter".
  - **Stateless** — applies static rules to individual packets; does not track connection state; lighter and good for high/predictable traffic, but less context-aware.
- Firewalls can act at different OSI layers: L3/L4 packet filtering, or L7 application-aware (e.g. a web application firewall, WAF).

**VPN (Virtual Private Network)**
- Creates an encrypted tunnel so devices on separate networks can communicate securely over the internet, as if they were on the same private LAN.
- Gives privacy (traffic is encrypted) and connectivity between remote sites.
- Protocols: **PPP** (handles auth/encryption, not routable on its own), **PPTP** (easy, cross-platform, but weak encryption), **IPSec** (strong, built on the IP layer, harder to configure).

**LAN devices**
- **Router** — connects different networks and routes traffic between them (Layer 3). This is where port forwarding is configured.
- **Switch** — connects devices inside one network and forwards frames by MAC address (Layer 2).
  - *Managed* switch — configurable (VLANs, monitoring, QoS). *Unmanaged* — plug-and-play, no config.
- **VLAN** — splits one physical network into separate logical networks, for segmentation and security (e.g. keep finance separate from sales).

## Why it matters (security)
- **Port forwarding = attack surface.** Every forwarded port is a service exposed to the internet; in recon, mapping exposed/forwarded ports is one of the first steps.
- **Firewalls are a control I'll have to understand and test.** Stateful vs stateless changes how traffic is filtered and what evasion is possible; L7 firewalls/WAFs sit in front of web apps, which is directly relevant to web app pentesting.
- **VPNs:** weak protocols like PPTP are a real finding (outdated/weak encryption). VPNs also matter for secure remote testing and, in engagements, for pivoting between network segments.
- **VLANs = network segmentation**, a core defense. Checking whether segmentation actually holds (and attacks like VLAN hopping) is part of network testing.

## Next
- This is the last room in the intro Network Fundamentals module. Logical next step: the web-focused modules (How the Web Works — DNS, HTTP in detail), since web application pentesting is the goal.
