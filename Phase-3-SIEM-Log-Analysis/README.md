# Phase 3 — SIEM and Log Analysis

## 1. Project Objective

The objective of this phase was to use Splunk Enterprise to collect, search, and analyze Linux authentication logs to identify unusual activity and potential security threats.

The analysis focused on authentication failures, successful remote access, and suspicious command activity.

This phase built on the vulnerability assessment by examining system activity for evidence that could help identify potential security incidents.

## 2. Lab Environment

| Component | Description |
|---|---|
| SIEM Platform | Splunk Enterprise |
| SIEM Host | Windows computer |
| Log Source | Linux authentication log files |
| Index | `linux_auth_logs` |
| Log Analysis Language | Search Processing Language (SPL) |

The Linux authentication logs were imported into Splunk as separate log files. The Splunk installation was running on a separate Windows computer from the school lab virtual machine.

## 3. Tools Used

- **Splunk Enterprise** — Security information and event management platform used to ingest, search, and analyze log data.
- **Search Processing Language (SPL)** — Used to search, filter, and analyze security events.
- **Linux Authentication Logs** — Provided records of login attempts, authentication failures, and successful remote access.

## 4. Log Ingestion and Analysis Methodology

### Step 1 — Import Linux Authentication Logs

Two Linux authentication log files were imported into Splunk Enterprise.

The files were added to a separate index named:

```text
linux_auth_logs
```

**Purpose:** Organize the authentication events in a dedicated index for security analysis without overwriting the previously collected network proxy logs.

### Step 2 — Verify Log Ingestion

After importing the files, Splunk searches were used to verify that the events were successfully indexed.

The analysis confirmed a total of 47 events from the two log files.

**Purpose:** Confirm that the log data was available for investigation before analyzing suspicious activity.

### Step 3 — Examine Authentication Activity

Authentication events were reviewed to identify failed login attempts, invalid usernames, and successful SSH access.

**Purpose:** Identify unusual authentication patterns that could indicate attempted unauthorized access.

### Step 4 — Investigate Suspicious Activity

Events associated with successful remote access and subsequent command activity were reviewed.

The investigation included examining privileged commands and evidence of a script download.

**Purpose:** Build a clearer understanding of the activity surrounding the suspicious login.

## 5. Analysis Results and Key Findings

Splunk analysis identified **47 total events** across the two Linux authentication log files.

### Authentication Findings

- 22 failed password or invalid username events were identified.
- The failures involved two simulated source IP addresses.
- One successful SSH login to the `backup` account was identified.

These events indicated suspicious authentication activity that required further investigation.

### Suspicious Command Activity

Following the successful SSH login, the logs showed additional activity involving:

- Root-level command activity.
- Use of `wget` to download a file named `payload.sh`.
- Use of `chmod 755` to change the file's permissions.

**Important observation:** The available authentication logs did not establish whether `payload.sh` was executed.

The findings indicated potentially suspicious activity, but did not independently confirm successful system compromise.

## 6. Security Observations and Recommendations

Based on the log analysis, the following actions were recommended:

- Investigate repeated authentication failures and determine whether the activity was authorized.
- Verify whether the successful SSH login to the `backup` account was legitimate.
- Review account permissions and access controls, particularly for privileged accounts.
- Investigate the downloaded `payload.sh` file and determine whether it was authorized.
- Collect additional process execution and Linux audit logs to establish whether suspicious commands or scripts were executed.
- Configure Splunk alerts for repeated authentication failures and unusual login activity.
- Monitor privileged command execution and unexpected file downloads.

## 7. Phase 3 Conclusion

Splunk Enterprise provided a centralized platform for analyzing Linux authentication activity and identifying suspicious behavior.

The analysis identified repeated authentication failures, a successful SSH login, and subsequent command activity involving a downloaded script.

Although the findings raised security concerns, the available authentication logs did not confirm script execution or successful system compromise.

The suspicious activity identified during this phase provided the basis for Phase 4, where the events were investigated further, potential attacker behaviors were evaluated, and findings were mapped to the MITRE ATT&CK framework.

## 8. Skills Demonstrated

- SIEM configuration and log ingestion.
- Splunk Enterprise administration and navigation.
- Search Processing Language (SPL).
- Linux authentication log analysis.
- Identification of suspicious authentication patterns.
- Investigation of successful and failed SSH access.
- Review of privileged command activity.
- Security event analysis and documentation.

## 9. Disclaimer

This analysis was conducted for educational purposes using simulated lab data. The findings represent activity observed in the available log files and do not establish that a successful system compromise occurred.
