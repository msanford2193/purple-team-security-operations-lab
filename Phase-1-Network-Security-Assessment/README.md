# Phase 1 — Network Security Assessment

## 1. Project Objective

The objective of this phase was to perform a network security assessment of a deliberately vulnerable system using Kali Linux and Nmap.

The assessment focused on identifying open TCP ports, exposed network services, service versions, and potential security weaknesses.

The results established an initial security baseline and provided information for the vulnerability assessment conducted in Phase 2.

## 2. Lab Environment

| Component | Description |
|---|---|
| Attacker System | Kali Linux |
| Attacker IP | 10.0.2.5 |
| Target System | Metasploitable |
| Target IP | 10.0.2.8 |
| Scanning Tool | Nmap |

The assessment was performed in a controlled virtual lab environment.

## 3. Tools Used

- **Kali Linux** — Security testing environment used to conduct the network assessment.
- **Metasploitable** — Deliberately vulnerable target system.
- **Nmap** — Network scanning tool used to identify open ports, running services, and service versions.
- **ICMP/Ping** — Used to verify network connectivity between the attacker and target systems.

## 4. Assessment Methodology

### Step 1 — Verify Network Connectivity

Before scanning, network connectivity between Kali Linux and Metasploitable was verified.

```bash
ping 10.0.2.8
```

**Purpose:** Confirm that the target system was reachable before beginning the assessment.

### Step 2 — Perform an Initial Network Scan

The first Nmap scan was used to identify open TCP ports on the target.

```bash
nmap 10.0.2.8
```

**Purpose:** Identify accessible network ports and determine which services may be exposed.

### Step 3 — Perform Service and Version Detection

A second scan was conducted to identify the services running on the open ports and their reported versions.

```bash
nmap -sV 10.0.2.8
```

**Purpose:** Gather additional information about exposed services and identify outdated software that may require further investigation.

## 5. Assessment Results and Key Findings

The initial assessment identified **23 open TCP ports** on the Metasploitable target system.

Several exposed services and older software versions were identified.

### Notable Findings

| Port | Service | Identified Version / Observation |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 |
| 23 | Telnet | Linux telnetd |
| 25 | SMTP | Postfix smtpd |
| 53 | DNS | ISC BIND 9.4.2 |
| 80 | HTTP | Apache 2.2.8 |
| 1524 | Bindshell | Exposed root-level shell |

These findings highlighted several areas requiring additional security review.

### Key Security Observations

- Multiple network services were accessible on the target system.
- Older service versions presented potential security risks requiring vulnerability assessment.
- Insecure protocols such as FTP and Telnet were exposed.
- Database and other network services increased the system's attack surface.
- An exposed root-level bindshell was identified on TCP port 1524, representing a critical security concern.

## 6. Security Recommendations

Based on the initial assessment, the following actions were recommended:

- Investigate outdated software versions and associated vulnerabilities.
- Identify unnecessary network services and evaluate their exposure.
- Prioritize investigation and remediation of the exposed root-level bindshell on TCP port 1524.
- Evaluate insecure protocols and consider more secure alternatives.
- Perform a vulnerability assessment to identify and prioritize additional security risks.

## 7. Phase 1 Conclusion

The network assessment identified 23 open TCP ports and several exposed services requiring further investigation.

Nmap provided an initial view of the target system's security posture and established a baseline for subsequent assessment activities.

The findings from this phase guided Phase 2, where Nessus Essentials was used to evaluate identified weaknesses, determine their severity, and prioritize vulnerabilities for remediation.

## 8. Skills Demonstrated

- Network reconnaissance and security assessment.
- Network connectivity verification.
- TCP port scanning with Nmap.
- Service and version detection.
- Identification of exposed network services.
- Security risk identification and documentation.
- Technical reporting and security recommendations.

## Disclaimer

This assessment was conducted for educational purposes in a controlled lab environment using a deliberately vulnerable target system. All testing was performed against systems designated for authorized security testing.
