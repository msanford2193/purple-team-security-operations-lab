# Phase 4 — Incident Response and Threat Hunting

## 1. Project Objective

The objective of this phase was to investigate suspicious activity identified during the SIEM and log analysis conducted in Phase 3.

Using Splunk Enterprise and Linux authentication logs, the investigation focused on reconstructing activity, examining potential attacker behavior, assessing possible security impact, and developing incident response recommendations.

This phase built on the findings from Phase 3 by moving from identifying suspicious activity to investigating what occurred and determining what actions should be taken.

## 2. Lab Environment

| Component | Description |
|---|---|
| SIEM Platform | Splunk Enterprise |
| SIEM Host | Windows computer |
| Log Source | Linux authentication logs |
| Log Index | `linux_auth_logs` |
| Analysis Language | Search Processing Language (SPL) |
| Investigation Framework | MITRE ATT&CK |

## 3. Investigation Scope

The investigation focused on the suspicious activity identified in the authentication logs:

- Repeated SSH authentication failures from two source IP addresses.
- A successful SSH login to the `backup` account.
- Privileged command activity following successful authentication.
- A download of a file named `payload.sh`.
- A subsequent permission change using `chmod 755`.

The objective was to determine the sequence of events and identify activity requiring further investigation.

## 4. Key Findings

The investigation identified the following activity:

| Finding | Observation |
|---|---|
| Failed Authentication | 22 failed password or invalid username events from two source IP addresses. |
| Successful SSH Access | One successful SSH login to the `backup` account. |
| Privileged Activity | Commands executed with elevated privileges were identified in the logs. |
| File Download | A `wget` command downloaded `payload.sh`. |
| Permission Change | The `chmod 755` command changed the permissions of the downloaded file. |

The available authentication logs documented suspicious activity and potential payload staging. However, they did not confirm that the script was executed or that the system was successfully compromised.

## 5. MITRE ATT&CK Mapping

The observed activity was compared with the MITRE ATT&CK framework to evaluate potential attacker techniques.

| Technique ID | Technique | Observed Activity |
|---|---|---|
| T1110.001 | Password Guessing | Repeated authentication failures. |
| T1021.004 | SSH | Successful remote SSH authentication. |
| T1105 | Ingress Tool Transfer | Download of `payload.sh` using `wget`. |
| T1222.002 | Linux and Mac File and Directory Permissions | Permission change using `chmod`. |
| T1548.003 | Sudo and Sudo Caching | Privileged command activity involving `sudo`. |

**Note:** These mappings describe observed activity and potential attacker behaviors. They do not independently establish malicious intent or confirm a successful compromise.

## 6. Incident Response Recommendations

Based on the investigation, the following actions were recommended:

- Review the failed SSH authentication attempts and determine whether the source IP addresses are authorized.
- Verify whether the successful `backup` account login was legitimate.
- Review account permissions and restrict unnecessary administrative access.
- Preserve and examine the downloaded `payload.sh` file to determine its purpose.
- Collect additional process execution and system audit logs to determine whether the script was executed.
- If unauthorized access or malicious activity is confirmed, restrict the affected account, contain the system, and follow the organization's incident response procedures.

## 7. Phase Outcome

This phase demonstrated how SIEM log analysis can support incident investigation and threat hunting.

The investigation identified suspicious authentication activity, successful remote access, and potential payload staging. The findings were evaluated using the MITRE ATT&CK framework and used to develop incident response recommendations.

The available evidence did not confirm script execution or successful system compromise.

The investigation established the need for additional security controls and monitoring, leading into Phase 5 — Security Hardening and Validation.

## 8. Disclaimer

This investigation was conducted for educational purposes in a controlled lab environment. All security testing and analysis were performed using systems and log data designated for authorized educational use.

## 9. Assessment Evidence

Screenshots documenting the Splunk investigation, incident timeline, and MITRE ATT&CK analysis will be included in this section.
