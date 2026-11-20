# Linux CLI Basics
2026-11-20 · TryHackMe · Pre Security / Operating Systems Basics

The room is a short mission as a new intern on a security team: find missing notes on a Linux machine, then work out what kind of system it is.

## Why the command line
Most web servers and security tools run on Linux. The command line works over SSH on remote machines, is faster than a GUI once you know it, and is usually all you have on a server you have gained access to during a test.

## Moving around and reading files
| Command | What it does |
|---|---|
| `pwd` | shows the current directory |
| `ls` | lists files |
| `ls -l` | long format: permissions, owner, size, date |
| `ls -la` | also shows hidden files, whose names start with `.` |
| `cd dir` | changes directory; `cd ..` goes up one level |
| `cat file` | prints a file |
| `find / -name file` | searches the whole file system by name |

## Investigating the system
| Command | What it does |
|---|---|
| `whoami` | shows the current user |
| `uname -a` | kernel version and architecture |
| `df -h` | disk usage in readable units |
| `cat /etc/os-release` | which Linux distribution it is |

## Things to remember
- Linux has one directory tree starting from `/`. Configuration lives in `/etc` and users' files in `/home`.
- Hidden files are easy to miss without `-a`. They often hold configuration and sometimes secrets, such as `.bash_history` or SSH keys in `.ssh`.
- `find` searches every directory it can read, so as a normal user you get "Permission denied" lines. Adding `2>/dev/null` hides them.

## Why it matters for pentesting
These are the first commands after getting a shell on a target: `whoami` to see which user I am, `uname -a` and `/etc/os-release` to identify the system, and `ls -la` and `find` to look for interesting files.

## Next
- Windows CLI Basics
