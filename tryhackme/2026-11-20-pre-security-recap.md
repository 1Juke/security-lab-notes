# Pre Security recap
2026-11-20 · TryHackMe · Pre Security path

Rooms I completed before starting this log, with the main ideas from each.

## Introduction to Cyber Security
- **Offensive Security Intro:** offensive security means finding weaknesses the way an attacker would, but with permission, so they can be fixed first. Penetration testers and red teams do this professionally.
- **Defensive Security Intro:** the other side: preventing, detecting and responding to attacks. SOC analysts monitor alerts and incident responders contain breaches.
- **Careers in Cyber:** an overview of security roles. My target role is web application penetration tester.

## Computer Fundamentals
- **Inside a Computer System:** the CPU executes instructions, RAM holds what is running right now and loses it at power-off, and storage keeps data permanently. At boot, firmware checks the hardware and hands control to the operating system.
- **Computer Types:** computers range from servers and laptops to embedded chips in everyday devices. Embedded and IoT devices are often poorly protected, with default passwords and rare updates.
- **Client-Server Basics:** a client sends a request and a server responds. Every web application works this way, so web pentesting is largely about manipulating that conversation. The server must never trust what the client sends.
- **Virtualisation Basics:** a hypervisor runs several isolated virtual machines on one physical computer. Containers share the host's kernel and are lighter. My own lab works like this: a Kali Linux VM in Hyper-V and test applications in Docker.
- **Cloud Computing Fundamentals:** renting computing power and services instead of owning hardware. Security is shared: the provider secures the platform, and the customer must configure their own services securely.

## Operating Systems Basics (so far)
- **Operating Systems: Introduction:** the OS manages hardware for programs: CPU time, memory, files and devices. It also separates users and privileges, which is why moving from a normal user to administrator or root is a major step for an attacker.
- **Windows Basics:** navigating Windows, managing files, installing and removing software, and checking the system with Task Manager and Windows Security.
- **Linux CLI Basics:** see [its own entry](2026-11-20-linux-cli-basics.md).

## Next
- Windows CLI Basics
- Operating System Security
