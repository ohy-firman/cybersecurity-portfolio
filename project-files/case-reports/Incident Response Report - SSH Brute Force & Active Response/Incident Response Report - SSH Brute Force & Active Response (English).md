# Incident Response Report: SSH Brute Force & Active Response

**SIEM Alert Correlation, Account Lockout & Firewall Containment**  
**Prepared by:** Firman | **Date:** September 2026  
**Environment:** Simulated Lab / Defensive Detection & Containment Exercise

> **Data & Lab Notice:** This report documents a controlled Blue Team simulation conducted in a dedicated lab environment using Wazuh SIEM, Windows 11 Pro, and Kali Linux. No production systems or external targets were accessed.

---

## Table of Contents

- [1. Executive Summary](#1-executive-summary)
- [2. Lab Environment](#2-lab-environment)
  - [2.1. Environment Setup](#21-environment-setup)
  - [2.2. Time Synchronization (NTP Check)](#22-time-synchronization-ntp-check)
- [3. Detection & Incident Analysis](#3-detection--incident-analysis)
  - [3.1. Attack Simulation](#31-attack-simulation)
  - [3.2. Default Alert Detection in Wazuh](#32-default-alert-detection-in-wazuh)
  - [3.3. MITRE ATT&CK Mapping](#33-mitre-attck-mapping)
- [4. Containment, Eradication & Recovery (Response Actions)](#4-containment-eradication--recovery-response-actions)
  - [4.1. Custom Rule Configuration](#41-custom-rule-configuration)
  - [4.2. Verification of Custom Detection Alert](#42-verification-of-custom-detection-alert)
  - [4.3. Automated Active Response & Isolation](#43-automated-active-response--isolation)
- [5. Recommendations & Lessons Learned](#5-recommendations--lessons-learned)
  - [5.1. Immediate Actions](#51-immediate-actions)
  - [5.2. Long-Term Prevention](#52-long-term-prevention)
- [6. Conclusion](#6-conclusion)

---

## 1. Executive Summary

This post-incident report documents the detection, correlation, and containment of simulated SSH authentication brute-force activity targeting a Windows 11 Pro endpoint (`192.168.150.11`) from a Kali Linux host (`192.168.150.99`) within a Wazuh SIEM lab. Enabling Windows audit policies surfaced default authentication failure and lockout telemetry, while tuning custom XML correlation rule `100300` raised detection fidelity to Level 12. Containment was paired with Active Response (`firewall-drop`) configuration and verified through account lockout and administrative recovery.

---

## 2. Lab Environment

### 2.1. Environment Setup

| Role | Hostname | Operating System | IP Address | Account / Notes |
| :--- | :--- | :--- | :--- | :--- |
| Wazuh Manager | `wazuh-server` | Ubuntu 26 | `192.168.150.10` | User: `wazuh`; centralized rules & Active Response |
| Target Endpoint | `WINDOWS` | Windows 11 Pro 10.0.26200.8037 | `192.168.150.11` | Agent `002` (v4.14.7), SSH on TCP/22, user `Firman` |
| Simulated Attacker | `kali` | Kali GNU/Linux 2026.3 | `192.168.150.99` | Agent `001` (v4.14.7), user `firman` |

<br><br>
![2.1 Wazuh Active Agents](assets/2.1-wazuh-agents-active.png)  
Figure 2.1 — Wazuh Active Agents
<br><br>

### 2.2. Time Synchronization (NTP Check)

Clock synchronization was verified across the lab hosts prior to correlation so event timestamps align in `Asia/Jakarta (WIB, +0700)`:

- **Wazuh Manager (`wazuh-server`):** `timedatectl` confirmed `System clock synchronized: yes` and `NTP service: active` (`2026-09-21 17:31:18 WIB`).
- **Kali Linux (`kali`):** `timedatectl` confirmed `System clock synchronized: yes` and `NTP service: active` (`2026-09-21 17:32:32 WIB`).
- **Windows 11 (`WINDOWS`):** `w32tm /query /status` confirmed Stratum 3 synchronization against `id.pool.ntp.org` (`103.169.192.230`).

<br><br>
![2.2 NTP Wazuh Server](assets/2.2-ntp-wazuh-server.png)  
Figure 2.2 — NTP Wazuh Server
<br><br>

<br><br>
![2.3 NTP Kali Linux](assets/2.3-ntp-kali-linux.png)  
Figure 2.3 — NTP Kali Linux
<br><br>

<br><br>
![2.4 NTP Windows 11](assets/2.4-ntp-windows-11.png)  
Figure 2.4 — NTP Windows 11
<br><br>

---

## 3. Detection & Incident Analysis

### 3.1. Attack Simulation

Password-guessing traffic was generated from Kali Linux using Hydra against SSH on the target endpoint:

```bash
hydra -l Firman -P /usr/share/wordlists/rockyou.txt -t 4 -vV -I 192.168.150.11 ssh
```

<br><br>
![3.1 Hydra SSH Brute Force](assets/3.1-hydra-ssh-bruteforce.png)  
Figure 3.1 — Hydra SSH Brute Force
<br><br>

Before alerts appeared in Wazuh, Windows Local Security Policy was updated to enable **Audit account management** (`Success, Failure`) and **Audit logon events** (`Success, Failure`), followed by `gpupdate /force` in an elevated PowerShell session so agent telemetry captured authentication events.

<br><br>
![3.2 Windows Local Security Policy](assets/3.2-windows-local-security-policy.png)  
Figure 3.2 — Windows Local Security Policy
<br><br>

<br><br>
![3.3 Group Policy Update Force](assets/3.3-gpupdate-force.png)  
Figure 3.3 — Group Policy Update Force
<br><br>

### 3.2. Default Alert Detection in Wazuh

With auditing active on Windows 11, Wazuh recorded **133 hits** between `2026-09-22 00:30:00` and `01:00:00` (peak activity around `00:54:00`–`00:57:00` WIB):

- **Rule `60122` (Level `5`):** *Logon Failure - Unknown user or bad password*
- **Rule `60115` (Level `9`):** *User account locked out (multiple login errors)*

<br><br>
![3.4 Wazuh Default Alerts 60115 & 60122](assets/3.4-wazuh-default-alerts-60115-60122.png)  
Figure 3.4 — Wazuh Default Alerts 60115 & 60122
<br><br>

### 3.3. MITRE ATT&CK Mapping

| Rule ID | Alert Description | Tactics | Techniques | Analytical Notes |
| :--- | :--- | :--- | :--- | :--- |
| `60122` | Logon Failure - Unknown user or bad password | Credential Access (context) / Impact | `T1110` (Brute Force), `T1531` (Account Access Removal) | Repeated failed password attempts precede lockout; aligns primarily with brute-force activity. |
| `60115` | User account locked out (multiple login errors) | Credential Access, Impact | `T1110` (Brute Force), `T1531` (Account Access Removal) | Lockout policy triggered by sustained failures disrupts legitimate account availability. |

---

## 4. Containment, Eradication & Recovery (Response Actions)

### 4.1. Custom Rule Configuration

To correlate repeated authentication failures across SSH and Windows event IDs from a single source IP, custom rule `100300` was added to `/var/ossec/etc/rules/local_rules.xml`:

```xml
<group name="bruteforce_correlation,">
  <rule id="100300" level="12" frequency="3" timeframe="120" ignore="60">
    <!-- Match SSH login failures (5710, 5763) and Windows Event 4625 (60109, 60106) -->
    <if_matched_sid>5710</if_matched_sid>
    <if_matched_sid>5763</if_matched_sid>
    <if_matched_sid>5503</if_matched_sid>
    <if_matched_sid>5760</if_matched_sid>
    <if_matched_sid>60109</if_matched_sid>
    <if_matched_sid>60106</if_matched_sid>

    <!-- Group events coming from the same source IP address -->
    <same_srcip />

    <description>Correlated Bruteforce Detected: Multiple authentication failures from same IP within 2 minutes</description>
    <mitre>
      <id>T1110</id>
    </mitre>
  </rule>
</group>
```

<br><br>
![4.1 Local Rules 100300](assets/4.1-local-rules-100300.png)  
Figure 4.1 — Local Rules 100300
<br><br>

Automated containment was also configured in `/var/ossec/etc/ossec.conf` using `firewall-drop` scoped to rule `100300`:

```xml
<active-response>
  <disabled>no</disabled>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>100300</rules_id>
  <timeout>180</timeout>
  <repeated_offenders>60,300,900</repeated_offenders>
</active-response>
```

<br><br>
![4.2 OSSEC Config Firewall Drop](assets/4.2-ossec-conf-firewall-drop.png)  
Figure 4.2 — OSSEC Config Firewall Drop
<br><br>

### 4.2. Verification of Custom Detection Alert

After restarting the manager (`systemctl restart wazuh-manager`) and re-testing authentication attempts, Wazuh generated **1 hit** for rule `100300` (Level `12`, `2026-09-22 13:18:17.590`) on Windows 11. Follow-up SSH attempts against `192.168.150.11` returned `Permission denied, please try again.`, confirming access restriction on the target account.

<br><br>
![4.3 Wazuh Alert 100300 Level 12](assets/4.3-wazuh-alert-100300-level-12.png)  
Figure 4.3 — Wazuh Alert 100300 Level 12
<br><br>

<br><br>
![4.4 SSH Permission Denied & Lockout](assets/4.4-ssh-permission-denied-lockout.png)  
Figure 4.4 — SSH Permission Denied & Lockout
<br><br>

### 4.3. Automated Active Response & Isolation

- **Observed Containment:** Account lockout on `WINDOWS` halted password-guessing progress during the test window.
- **Configuration Note:** `firewall-drop` Active Response was configured on the manager for rule `100300`, though firewall-level packet drop verification was not separately captured in the final screenshots.
- **Recovery & Validation:** Once testing concluded, the `Firman` account was re-enabled via elevated PowerShell (`net user Firman /active:yes`), and an interactive SSH session to `firman@WINDOWS` confirmed restored access.

<br><br>
![4.5 Locked Account Access Restored on Windows](assets/4.5-net-user-active-yes.png)  
Figure 4.5 — Locked Account Access Restored on Windows
<br><br>

<br><br>
![4.6 SSH Session Restored](assets/4.6-ssh-session-restored.png)  
Figure 4.6 — SSH Session Restored
<br><br>

---

## 5. Recommendations & Lessons Learned

### 5.1. Immediate Actions

1. Restrict SSH (TCP/22) reachability to a bastion host or VPN rather than broad network exposure.
2. Disable password-based SSH authentication and enforce SSH key-based authentication.
3. Add trusted management/scanner CIDRs to Wazuh Active Response allowlists before enabling `firewall-drop` broadly.

### 5.2. Long-Term Prevention

1. Pair account lockout thresholds with MFA and centralized identity monitoring.
2. Maintain `local_rules.xml`, `ossec.conf`, and Active Response scripts under version control with syntax validation (`wazuh-logtest` / config checks).
3. Capture dedicated Active Response execution logs (`active-responses.log`) and firewall drop counters during tabletop/lab verification.

---

## 6. Conclusion

The simulated SSH brute-force exercise confirmed a True Positive detection path from Windows audit telemetry to Wazuh correlation rule `100300`. Combining custom correlation rules with account lockout controls and preparing `firewall-drop` Active Response shortens containment time while highlighting the value of separating configured automation from verified firewall evidence.