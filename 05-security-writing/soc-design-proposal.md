# Security Operations Center (SOC) Design Proposal

A multi-part IT proposal to stand up a SOC for **Canyon Aeronautics**, a fictional defense contractor that builds aircraft and spacecraft parts for the U.S. government.

## Proposal sections

**1. Security culture summary**
- How cyber operations, cybercrime, and cyber law relate
- The company's current security culture
- SOC roles: manager, Tier 1/2/3 analysts, security engineer
- How a SOC analyst contributes to the security program

**2. Tools and technologies**
- Five hardware and five software tools mapped to NIST SP 800-53 controls

**3. Security survey and gap analysis**
- Assets, threats, risk ratings, and controls
- Insider threat and legal authorities
- The seven phases of a cyber operation and alternate environments

**4. Hardware and software requirements**
- Firewalls, switches, SIEM, EDR, vulnerability management, and SOAR
- Vendor comparison tables
- Three-year cost estimate of about $252K
- Cost-benefit analysis using IBM breach-cost data

## Supporting analysis

- **Log collection sizing:** estimating events per second (EPS) per source, choosing between agent-based and agentless collection, and turning EPS into storage needs.
- **Syslog strategy (RFC 5424):** case study of the 2017 Equifax breach, where an expired monitoring certificate left encrypted traffic uninspected.

## Frameworks

NIST SP 800-53 Rev. 5, NIST SP 800-92 (log management), MITRE guidance on SOC design.
