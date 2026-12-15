# Windows Domain Security Lab

Built a three-server Windows Server domain in VMware for a fictional federal contractor, then layered on network security controls and a vulnerability scanning setup mapped to NIST SP 800-53 Rev. 5.

## Architecture

| Server | Role |
|--------|------|
| Server 1 | Domain controller: AD DS, DNS, Group Policy Management |
| Server 2 | Member server: IIS web server with .NET Framework |
| Server 3 | Member server |

- All three VMs run on an isolated VMware LAN segment.
- A second NAT adapter was added only when a server needed internet access for updates.

## What I did

**1. Domain build**
- Installed Windows Server with Desktop Experience on all three VMs.
- Promoted Server 1 to domain controller and joined Servers 2 and 3 to the domain.
- Installed IIS and .NET Framework on Server 2.

**2. IPsec**
- Created a Windows Defender Firewall connection security rule between the servers.
- Verified with a ping test and the Main Mode security association: Kerberos authentication, AES-CBC-128 encryption, SHA-1 integrity.

**3. DNSSEC**
- Followed the zone-signing procedure on the domain controller with RSA/SHA-512 keys (2432-bit KSK, 1408-bit ZSK).

**4. Vulnerability scanning**
- Installed and activated Tenable Nessus Professional.
- Troubleshot the networking needed to download plugins: restored the VMware NAT and DHCP services, added DNS forwarders, raised the VM's memory to 8 GB, and added Defender exclusions for Nessus.

**5. Hardening framework**
- Studied DISA STIGs and CIS Benchmarks and mapped planned controls to NIST SP 800-53: RA-5 (vulnerability scanning), SI-2 (flaw remediation), CM-6 (configuration settings), CA-7 (continuous monitoring).

## Lessons learned

- **An isolated lab needs a planned path for updates.** A scanner is only as current as its plugin feed. The Nessus plugin compilation never finished in the time available, so scans couldn't run. I documented the blocker honestly and wrote the remediation plan around the controls above.
- **Expected warnings are not errors.** The DNS delegation warning during DC promotion is normal in a new forest.
- **IPsec "Default" settings negotiate older algorithms** (SHA-1). Production rules should specify stronger integrity and encryption.

## Related work

- Enterprise security program roadmap presentation (10 slides)
- Compliance mapping of the Computer Security Act of 1987 and GLBA to NIST SP 800-53 Rev. 5
