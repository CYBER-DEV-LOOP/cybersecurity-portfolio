# Digital Forensics Lab Design: Sentinel Ridge

The tool, process, and staffing plan for a fictional digital forensics laboratory, designed to produce evidence that holds up in court.

## Goals

- Cover every major evidence category with at least one forensically validated tool
- Follow the NIST SP 800-86 workflow: collection, examination, analysis, reporting
- Position the lab for ISO/IEC 17025 accreditation through ANAB

## Coverage

| Evidence category | Approach |
|-------------------|----------|
| Volatile memory | Capture in order of volatility, before the system is powered down |
| Storage media | Write-blocked imaging with hash verification |
| Network traffic | Packet capture and log analysis |
| Mobile devices | Commercial mobile extraction with a courtroom track record |
| OS artifacts | Registry, event log, and file system timeline analysis |

The report selected 10 tools in total, choosing tools with a NIST CFTT testing history, published court acceptance, or an open, auditable codebase. Each category has independent tools so findings can be cross-verified.

## Defensibility

- Tool selection weighed Daubert and Frye admissibility.
- Chain of custody and hash verification at every hand-off.
- Documented method validation and equipment traceability for accreditation.

## Technician certifications

| Cert | Focus |
|------|-------|
| GCFE | Windows forensic examination |
| GCFA | Advanced forensics and incident response |
| EnCE | Tool-specific examiner |
| CFCE | Law enforcement and courtroom credibility |

## Related coursework

- **Digital evidence report:** five evidence types (email, image EXIF metadata, mobile data, system and network logs, RAM), with the metadata and recovery challenges for each.
- **NTFS slack space analysis:** RAM slack vs. drive slack, comparison with FAT32 and ext4, data-hiding techniques, and tools that surface slack data.
- **Case studies:** forensic analysis of POS and ATM skimming prosecutions.
