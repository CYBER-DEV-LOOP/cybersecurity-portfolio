# Attack and Detect Lab

A two-VM lab for practicing offense and defense together: run an attack, then hunt for its traces on the victim.

## Setup

| VM | Role | Tools |
|----|------|-------|
| Kali Linux | Attacker | Metasploit (msfconsole, msfvenom), Nmap, Burp Suite |
| Windows | Defender / target | Sysmon, Event Viewer, Wireshark, Process Hacker |

- Both VMs sit on a **host-only / internal network**, so attack traffic never reaches my home network or the internet.

## Workflow

1. **Recon:** scan the target with Nmap.
2. **Exploit:** run a Metasploit module or payload against the Windows VM.
3. **Detect:** review Sysmon and Windows event logs for process creation, network connections, and logons tied to the attack.
4. **Analyze traffic:** inspect the Wireshark capture to see what the exploit looks like on the wire.
5. **Document:** record which artifacts would let a SOC analyst catch the same activity.

## Why both sides

Attacking and then digging through the forensic artifacts builds red and blue team skills at the same time. It also shows exactly which log sources a detection depends on.

## Practice platforms

TryHackMe, Hack The Box, VulnHub, Blue Team Labs Online, DVWA.
