# PHANTOM::RESPONSE — Incident Response Command Center

**Live:** [nexusfang-tech.github.io/ircc](https://nexusfang-tech.github.io/ircc/)

Interactive incident response command center combining a NIST SP 800-61r2 playbook engine, OSINT/attack surface mapper, malware behavior sandbox simulator, and real-time operations dashboard into a single platform.

## Modules

### 1. Dashboard
- Real-time operational overview with hand-drawn Canvas charts (no charting library)
- Incident volume bar chart (30-day), severity doughnut, live incident feed
- Attack vector breakdown with animated progress bars (Phishing, Exploited Apps, Compromised Creds, Supply Chain, Drive-by, Insider Threat)

### 2. IR Playbook Engine
- Full **NIST SP 800-61r2** implementation with 6 phases: Preparation, Detection & Analysis, Containment, Eradication, Recovery, Post-Incident
- Interactive checklists that log every action with timestamps
- 5 pre-loaded incidents with severity, status, and lead assignment
- Evidence tracker, containment action checklist, and incident log
- **Timeline export** — generates downloadable .txt file

### 3. Attack Surface / OSINT Mapper
- Domain reconnaissance with subdomain enumeration (25 possible subdomains, DNS record types)
- Technology stack fingerprinting across 10 categories (web server, framework, CMS, CDN, WAF, SSL, etc.)
- Vulnerability assessment with CVSS scores and CVE references
- Exposed services and ports with risk ratings

### 4. Malware Sandbox Simulator
- **6 real-world malware families:** Emotet, Cobalt Strike, LockBit 4.0, RedLine Stealer, AsyncRAT, XMRig
- Animated behavior timelines that play out step-by-step during detonation
- Process trees with PID tracking and suspicious process highlighting
- Network connections with C2/lateral movement/exfil classification
- Registry modifications and file operations logging
- YARA signature matches and MITRE ATT&CK technique mapping
- Threat score verdict with animated progress bar

## Tech Stack

`Vanilla JS` · `HTML Canvas` · `CSS Animations` · `GitHub Pages`

Single HTML file. Zero dependencies. No build step.

## Repo Description

> Incident Response Command Center — NIST SP 800-61r2 playbook engine with interactive checklists, OSINT/attack surface mapper, and malware behavior sandbox with 6 real-world malware family analyses. Single file, zero dependencies.
