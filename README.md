# Purple Team Security Operations Playbook

## Network Assessment, Vulnerability Management, and Threat Detection
![Purple Team Security Operations Playbook](images/purple-team-security-operations-banner.png)

## Project Overview

This project demonstrates a hands-on Purple Team security assessment combining offensive security testing with defensive monitoring, threat investigation, and security hardening.

The objective was to assess a deliberately vulnerable system, identify and prioritize security weaknesses, analyze system activity, investigate suspicious behavior, and implement and validate a security improvement.

The project follows a five-phase workflow demonstrating how findings from security assessments can guide investigation, remediation, and defensive improvements.

## Project Objectives

- Assess network exposure and identify potential security weaknesses.
- Perform vulnerability scanning and prioritize findings based on severity.
- Collect and analyze Linux authentication logs using Splunk Enterprise.
- Investigate suspicious activity and evaluate potential attacker behaviors using the MITRE ATT&CK framework.
- Implement a security improvement and validate its effectiveness.
- Document technical findings, recommendations, and remediation evidence.

## Project Phases

| Phase | Assessment Area | Primary Tools |
|---|---|---|
| 1 | Network Security Assessment | Kali Linux, Metasploitable, Nmap |
| 2 | Vulnerability Assessment and Management | Nessus Essentials |
| 3 | SIEM and Log Analysis | Splunk Enterprise, SPL |
| 4 | Incident Response and Threat Hunting | Splunk Enterprise, MITRE ATT&CK |
| 5 | Security Hardening and Validation | Kali Linux, Nmap, Linux terminal, xinetd, netstat |

## Key Project Results

- Identified 23 open TCP ports during the initial network assessment.
- Documented 69 vulnerability findings using Nessus Essentials.
- Analyzed 47 Linux authentication log events in Splunk.
- Identified suspicious authentication activity and investigated potential attacker behaviors.
- Disabled an exposed root-level bindshell listening on TCP port 1524.
- Validated that TCP port 1524 changed from open to closed.
- Confirmed that the number of open TCP ports decreased from 23 to 22 after remediation.

## Purple Team Methodology

The project followed this workflow:

**Assess → Evaluate → Monitor → Investigate → Improve → Validate**

This approach connects offensive security assessment with defensive monitoring and response to support continuous security improvement.

## Tools and Technologies

- **Kali Linux** — Security testing environment.
- **Metasploitable** — Deliberately vulnerable target system.
- **Nmap** — Network scanning and service identification.
- **Nessus Essentials** — Vulnerability assessment.
- **Splunk Enterprise** — Security log ingestion and analysis.
- **Search Processing Language (SPL)** — Searching and analyzing security events.
- **MITRE ATT&CK** — Framework for evaluating and categorizing attacker behaviors.
- **Linux terminal** — System configuration and remediation.
- **xinetd / netstat** — Service management and local network validation.

## Repository Contents

Explore the documentation and evidence for each project phase:

- [Phase 1 — Network Security Assessment](Phase-1-Network-Security-Assessment/)
- [Phase 2 — Vulnerability Assessment](Phase-2-Vulnerability-Assessment/)
- [Phase 3 — SIEM and Log Analysis](Phase-3-SIEM-Log-Analysis/)
- [Phase 4 — Incident Response and Threat Hunting](Phase-4-Incident-Response-Threat-Hunting/)
- [Phase 5 — Security Hardening and Validation](Phase-5-Security-Hardening-Validation/)

Each project phase folder contains:

- Objectives and assessment procedures.
- Tools and commands used.
- Technical findings and observations.
- Relevant screenshots and supporting evidence.
- Security recommendations and remediation results.

## Scope and Findings

The project was conducted in a controlled lab environment using a deliberately vulnerable target system. Suspicious authentication activity was identified and investigated; however, the available logs did not confirm script execution or successful system compromise.

The Phase 5 remediation specifically addressed the exposed root-level bindshell on TCP port 1524. Other identified services and vulnerabilities were not all remediated as part of this project.

## Disclaimer

This project was conducted for educational purposes in a controlled lab environment. All security testing was performed against systems designated for authorized testing.
