# Intro to LAN

2026-12-10 · TryHackMe

## What I learned

- A LAN (local area network) connects devices in one place. Common topologies: star (every device to a central switch, the most common), bus, ring and mesh, each with trade-offs in cost and resilience.
- Subnetting splits a network into smaller parts for organisation and control.
- ARP (Address Resolution Protocol) maps an IP address to a device's MAC address on the local network.
- DHCP (Dynamic Host Configuration Protocol) hands out IP addresses automatically to devices joining the network.

## Why it matters

Knowing how a LAN is laid out and how devices find each other is the base for network recon. ARP in particular is the target of attacks like ARP spoofing, where an attacker ties their own MAC to someone else's IP to intercept traffic.

## Next

- OSI model.
