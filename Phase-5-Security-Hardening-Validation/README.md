# Phase 5 — Security Hardening and Validation

## 1. Project Objective

The objective of this phase was to apply security hardening measures to address a vulnerability identified during the earlier network assessment and vulnerability analysis.

The investigation identified an exposed root-level bindshell listening on TCP port 1524. This phase focused on disabling the vulnerable service, verifying the configuration change, and performing local and remote scans to confirm that the service was no longer accessible.

## 2. Lab Environment

| Component | Description |
|---|---|
| Attacker System | Kali Linux |
| Target System | Metasploitable |
| Target IP Address | `10.0.2.8` |
| Network Scanning Tool | Nmap |
| Configuration File | `/etc/inetd.conf` |
| Service Manager | xinetd |
| Local Verification | netstat |

## 3. Security Hardening Scope

The remediation focused on the exposed bindshell service:

- Identify the process managing TCP port 1524.
- Back up the original `/etc/inetd.conf` configuration file.
- Disable the vulnerable `ingreslock` service entry.
- Restart xinetd to apply the configuration change.
- Verify that port 1524 was no longer listening locally.
- Perform remote Nmap scans to confirm the port was closed and check that other previously identified services remained available.

## 4. Remediation Steps and Commands

### Step 4.1 — Back Up the Configuration File

Before making changes, the original `/etc/inetd.conf` file was backed up to preserve the existing configuration.

**Linux Commands:**

```bash
sudo cp /etc/inetd.conf /etc/inetd.conf.bak
ls -l /etc/inetd.conf*
```

The backup was verified by confirming that both the original configuration file and backup file existed.

![Configuration Backup](20-phase5-inetd-config-backup.png)

### Step 4.2 — Disable the Vulnerable Service

The `ingreslock` entry in `/etc/inetd.conf` was identified as the configuration responsible for launching the root-level bindshell.

**Linux Command:**

```bash
sudo grep -n "ingreslock" /etc/inetd.conf
```

The vulnerable entry was commented out in the configuration file:

```text
#ingreslock stream tcp nowait root /bin/bash bash -i
```

The change prevented inetd-compatible service management through xinetd from launching the exposed shell.

![Disabled Service Configuration](21-phase5-inetd-config-disabled.png)

### Step 4.3 — Restart xinetd

After disabling the vulnerable configuration entry, the xinetd service was restarted to apply the change.

**Linux Command:**

```bash
sudo /etc/init.d/xinetd restart
```

The service restart completed successfully.

### Step 4.4 — Verify the Port Is No Longer Listening

Local verification was performed on the Metasploitable target to confirm that TCP port 1524 was no longer listening.

**Linux Command:**

```bash
sudo netstat -lntp | grep 1524
```

The command returned no output, confirming that no service was listening on port 1524.

![Local Port Validation](28-phase5-port-1524-local-validation.png)

Remote verification was then performed from Kali Linux using Nmap.

**Kali Linux Command:**

```bash
sudo nmap -sV -p 1524 10.0.2.8
```

The scan reported TCP port 1524 as **closed**, confirming that the bindshell was no longer accessible remotely.

![Remote Port Validation](29-phase5-nmap-port-1524-closed.png)

### Step 4.5 — Verify Remaining Network Services

After confirming that TCP port 1524 was closed, a full Nmap scan was performed from Kali Linux to verify that the target remained accessible and that other previously identified open services remained open.

**Kali Linux Command:**

```bash
sudo nmap -sV 10.0.2.8
```

The scan identified 22 open TCP ports, compared with the original 23 open ports identified during Phase 1. The target remained reachable, and the other previously identified services remained available.

![Full Network Scan After Remediation](30-phase5-full-nmap-post-remediation.png)

## 5. Results and Findings

The remediation successfully disabled the exposed root-level bindshell on TCP port 1524.

**Key Results:**
- The vulnerable `ingreslock` entry was commented out in `/etc/inetd.conf`.
- Local verification confirmed that port 1524 was no longer listening.
- Remote Nmap scanning confirmed that port 1524 was closed.
- The full network scan identified 22 remaining open TCP ports, compared with 23 before remediation.
- The target remained reachable, and the other previously identified open services remained open.

The results confirmed that the targeted remediation was successful. Additional security hardening is still needed to address the remaining exposed services.

## 6. Conclusion

Phase 5 demonstrated the importance of applying targeted security improvements and validating the results. The exposed root-level bindshell was successfully disabled, and local and remote testing confirmed that TCP port 1524 was no longer accessible.

The final scan verified that the target remained reachable while the number of open TCP ports decreased from 23 to 22. This completed the remediation and validation phase of the Purple Team Security Operations Playbook.
