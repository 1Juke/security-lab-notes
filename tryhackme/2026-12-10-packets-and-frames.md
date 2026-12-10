# Packets & Frames

2026-12-10 · TryHackMe

## What I learned

- A frame is layer 2 (data link) and moves data between devices on the local network using MAC addresses. A packet is layer 3 (network) and moves data across networks using IP addresses.
- TCP is connection-oriented and reliable: it sets up a connection with a three-way handshake (SYN, SYN-ACK, ACK) and confirms delivery. UDP is connectionless and fast, with no delivery guarantee.
- Ports identify which service on a device a connection is meant for.

## Why it matters

TCP, UDP and ports are the basis of port scanning (e.g. with nmap), a core recon step: finding which services are open on a target. The three-way handshake is also what a SYN scan plays with. And the HTTP traffic I work with in headercheck and Burp rides on top of TCP.

## Next

- Continue the networking path, then back to PortSwigger and headercheck.
