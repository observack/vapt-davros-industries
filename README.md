# VAPT — Davros Industries

> A full vulnerability assessment and penetration test against an Australian mining company's corporate and operational technology networks, reported to a board that doesn't speak security.

---

## What This Is

A complete penetration testing engagement, run end to end: rules of engagement, reconnaissance, vulnerability assessment, exploitation, and an executive-facing report. The target was Davros Industries, a mining operation running Siemens SCADA equipment across its operational technology network, with IP between most devices and MODBUS between control cabinets and end equipment.

Mining is designated critical infrastructure in Australia. That changes the threat model — the realistic adversaries are not opportunistic criminals but state-aligned actors with the capability, intent and commitment to target national-interest industry.

## The Problem

Executives allocate the security budget, and executives are not engineers. A penetration test that produces a wall of CVE numbers changes nothing. The engagement had to identify real exploitable weaknesses across both IT and OT, then translate them into business consequences a board would act on — production shutdown, regulatory breach, loss of life in an OT compromise scenario.

The engagement also embedded two ethical incidents that surfaced mid-test — the kind that occur in real consulting work, where the legally correct action, the contractually correct action and the client's preference do not align. Both required researching the legal ramifications, deciding on a handling and disclosure approach, and defending the reporting timeline.

## What I Did

Scoped the engagement and agreed rules of engagement with the client before any testing began. Conducted OSINT reconnaissance across open-source intelligence platforms, journals and internet sources to profile likely threat actors, their capabilities and their intent against Australian mining. Performed network discovery and service enumeration, assessed vulnerabilities across the corporate network and the SCADA/OT environment, and attempted controlled exploitation of identified weaknesses.

Then wrote the report — structured for executives, with all technical detail relegated to appendices, every source properly referenced, and each finding tied to a business impact rather than a severity score.

## Tooling

| Purpose | Tools |
|---|---|
| Network discovery & enumeration | Nmap |
| Vulnerability scanning | Nessus |
| Exploitation | Metasploit |
| Traffic analysis | Wireshark |
| Web application testing | Burp Suite |
| Credential attacks | John the Ripper, Hashcat |

## Skills Demonstrated

**Technical** — network and service enumeration, vulnerability identification and validation, controlled exploitation, password cracking against salted hashes, packet capture analysis, OT/ICS protocol awareness (MODBUS, Siemens SCADA).

**Professional** — rules of engagement and scoping, client management, ethical decision-making under pressure, responsible disclosure timing, executive communication, source evaluation and referencing.

## Industry Context

Critical infrastructure, resources and mining sector, Australian regulatory environment. The IT/OT convergence problem in this engagement is the defining security challenge in mining, energy, water and manufacturing — legacy industrial control systems designed for isolation, now routable, with safety consequences when they fail.

---

## Repository Contents

- `report/` — the executive VAPT report, including the ethical issue appendices
- `reconnaissance/` — OSINT findings and threat actor profiling
- `findings/` — penetration test findings with evidence
- `engagement/` — rules of engagement documentation

*Coursework: COMP3320 Vulnerability Assessment and Penetration Testing, University of Queensland.*
