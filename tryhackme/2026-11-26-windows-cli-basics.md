# Windows CLI Basics

2026-11-26 · TryHackMe · Pre Security

## What I learned

The same basics as in Linux CLI Basics, but in the Windows Command Prompt (cmd): moving between folders without the mouse, finding a file when I only know its name, reading files in the terminal and collecting basic system and network information.

## Navigating and finding files

```
cd                 shows the current folder
cd Documents       moves into a folder
cd ..              moves up one level
dir                lists files and folders
dir /a             also shows hidden files
dir /s notes.txt   searches this folder and every subfolder for the file
type notes.txt     prints a text file
cls                clears the screen
```

Windows paths start with a drive letter and use backslashes, for example `C:\Users\Public\Documents`. File names are not case sensitive, unlike on Linux.

## Gathering system information

```
whoami          the current user
hostname        the computer's name
systeminfo      OS version and build, installed updates, memory
ipconfig        IP address, subnet mask and default gateway
ipconfig /all   also the MAC address and DNS servers
```

## Linux vs Windows

| Task | Linux | Windows (cmd) |
|---|---|---|
| Where am I | `pwd` | `cd` |
| List files, hidden ones too | `ls -la` | `dir /a` |
| Read a file | `cat file` | `type file` |
| Find a file by name | `find / -name file` | `dir /s file` from `C:\` |
| Current user | `whoami` | `whoami` |
| System information | `uname -a` | `systeminfo` |

## Why it matters for pentesting

Most workplaces run Windows, so these are the first commands after getting a shell on a Windows host. `whoami` tells which account I am running as, `systeminfo` shows the exact OS version and which updates are installed, and `ipconfig` shows which networks the machine is connected to.

## Next

Operating System Security.
