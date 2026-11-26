# Operating System Security

2026-11-26 · TryHackMe · Pre Security

## What I learned

Operating system security protects the confidentiality, integrity and availability (CIA) of the system and its data. The room covered three common weaknesses:

- **Weak authentication:** easy or reused passwords. Authentication can be based on something you know, something you have or something you are.
- **Weak file permissions:** when the principle of least privilege is broken, the wrong users can read or change files.
- **Malicious programs:** for example a trojan that gives an attacker access, or ransomware that locks files.

## How I found it

On a Linux machine over SSH I went from a normal user to root:

1. Logged in over SSH as a low-privileged user and checked the account with `whoami`.
2. Looked around with `ls` and `cat`.
3. Logged in as a second user whose password was on a list of the most common passwords.
4. Read that user's command history with `history`. It showed the root password.
5. Switched to root with `su - root`.

## Vulnerability

**What the flaw was:** weak passwords, and the root password left in a user's shell history.

**Why it happened:** the second user had one of the most common passwords. A password typed at the shell prompt by mistake is saved to `~/.bash_history` like any other command.

**How to fix it:**

- Long, unique passwords from a password manager, and SSH keys instead of passwords.
- Never type secrets on the command line, and remove them from the history if it happens.
- Personal accounts with `sudo` instead of a shared root password, and no root login over SSH.

## Next

Recap with Echo.
