# What is Networking?

2026-12-09 · TryHackMe

## What I learned

Networking basics:

- A network is two or more devices connected together to share data.
- Every device on a network has an IP address that identifies it. Private addresses (like `192.168.x.x`) are used inside a local network; public ones face the internet.
- Each device also has a MAC address, a hardware-level identifier.
- `ping` uses the ICMP protocol to check whether another device is reachable and how long the round trip takes. Syntax: `ping <ip or url>`.

## Why it matters

Networking is the ground that everything in web security stands on. The HTTP requests and responses I work with in headercheck and Burp all travel over this stack, so understanding IP addresses, protocols and how devices talk to each other is essential for a pentester. `ping` is also a basic recon step: checking whether a host is alive before testing it.

## Next

- Continue the networking fundamentals rooms, then back to PortSwigger and headercheck.
