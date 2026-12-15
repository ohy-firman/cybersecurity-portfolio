# Digital Forensics Investigation Report: DibimbingShop

**SIEM Alert Correlation, Log Audit & Vulnerability Root Cause**  
**Prepared by:** Firman | **Period:** August 2025 – August 2026  
**Environment:** Simulated Lab / Defensive Read-Only Investigation

> **Data & Lab Notice:** This case study is based on defensive, read-only forensic investigation artifacts from the DibimbingShop lab environment, analyzed between August 2025 and August 2026. No active exploitation or system modification was performed during the investigation.

---

## Table of Contents

- [Disclaimer](#disclaimer)
- [1. Executive Summary](#1-executive-summary)
  - [1.1. Background](#11-background)
  - [1.2. Project Objectives](#12-project-objectives)
  - [1.3. Forensic Artifacts](#13-forensic-artifacts)
  - [1.4. Findings Summary](#14-findings-summary)
  - [1.5. Investigation Timeline](#15-investigation-timeline)
- [2. Investigation & Technical Analysis](#2-investigation--technical-analysis)
  - [2.1. Scope & Methodology](#21-scope--methodology)
  - [2.2. Server & Application Findings](#22-server--application-findings)
  - [2.3. Risk Assessment](#23-risk-assessment)
  - [2.4. Post-Exploitation Analysis](#24-post-exploitation-analysis)
- [References](#references)

---

## Disclaimer

The digital forensic investigation documented in this report was conducted defensively and in a read-only manner across the server infrastructure and web application of DibimbingShop. All findings, event chronologies, and post-exploitation analyses presented here reflect information obtained solely from log observations, configurations, and SIEM alerts via the Wazuh Dashboard between August 2025 and August 2026 within the lab environment provided by dibimbing.id. Because this analysis is based on copies of digital evidence and artifacts available during the examination, it does not account for system status changes or data modifications caused by third-party actions outside that active investigation window.

In line with the agreed-upon Rules of Engagement, the investigation was carried out strictly without active exploitation or penetration testing on the target systems. This report focuses purely on a Blue Team perspective to identify security threats, server misconfigurations, and application vulnerabilities that have already occurred, and is not meant to serve as a comprehensive assessment of security controls beyond the scope of the available evidence.

---

## 1. Executive Summary

### 1.1. Background

A digital forensics investigation was carried out on the web application and server infrastructure of DibimbingShop, an online e-commerce platform, to identify potential security threats, analyze cyber incidents, and recommend appropriate mitigation measures for system reliability. Analysis covering August 2025 to August 2026 detected a series of external attack waves targeting the system and confirmed full system compromise (root access). The incident was driven by a mix of web application vulnerabilities and server security misconfigurations that attackers used as their primary entry point.

### 1.2. Project Objectives

1. Extract logs, configurations, and system artifacts defensively while preserving evidence integrity.
2. Identify initial access vectors, exploitation patterns, and privilege escalation through multi-log correlation.
3. Map system compromise, exposed sensitive data, server misconfigurations, and application flaws.
4. Provide actionable short-term containment steps and long-term security hardening recommendations.
5. Document the incident investigation systematically for technical portfolio presentation.

### 1.3. Forensic Artifacts

To support a comprehensive digital forensics investigation and meet data diversity standards in incident analysis, several digital evidence artifacts were identified and secured across different components of the target infrastructure. All of these evidence sources were collected to accurately reconstruct the attack timeline. The details used as the basis for the analysis are presented below:

| Artifact Type | File Path / Source | Description |
| :--- | :--- | :--- |
| SIEM Platform | Wazuh Platform | Automated security event detection and alert correlation |
| Web Server Access Log | `/var/log/apache2/access.log` | HTTP request traffic and attacker/scanner activity |
| Server Authentication Log | `/var/log/auth.log` | SSH login attempts and authentication events |
| Database Query Log | `/var/lib/mysql/srv974671.log` (`investigation_dump`) | Recorded SQL queries and database connections |
| Database Backup File | `/var/www/dibimbingshop/'DATABASE FILE'/dibimbingshop.sql` | Exposed SQL database dump |
| Application Source Code | `customer_register.php` | PHP application scripts audited for vulnerabilities |
| Server Configuration Files | `/etc/ssh/sshd_config`, `/etc/logrotate.d/mysql-server` | SSH access policy and log rotation configuration |

### 1.4. Findings Summary

A total of **12 findings** were identified across active attacks, server misconfigurations, and application vulnerabilities:

| No | Finding | Category | Severity |
| :--- | :--- | :--- | :--- |
| 1 | SSH Brute Force Followed by Root Compromise | Active Attack | Critical |
| 2 | Automated SQL Injection Attack to Application Database | Active Attack | Critical |
| 3 | Massive Database Exfiltration | Active Attack | Medium |
| 4 | Operating System Vulnerability Exploitation Attempt (Shellshock) | Active Attack | Informational / None |
| 5 | Insecure SSH Server Configuration | Server Misconfiguration | Critical |
| 6 | Exposed to Public Database Management Panel | Server Misconfiguration | Critical |
| 7 | Insecure MySQL Log File Permissions | Server Misconfiguration | Medium |
| 8 | Sensitive Data Exposure via Over-Logging | Server Misconfiguration | Medium |
| 9 | Missing Automatic Database Log Rotation | Server Misconfiguration | Medium |
| 10 | Exposed Database Dump in Public Web Directory | Application Vulnerability | Critical |
| 11 | Hardcoded Credentials in Application Source Code | Application Vulnerability | Critical |
| 12 | Missing Input Sanitization Leading to SQL Injection | Application Vulnerability | Critical |

### 1.5. Investigation Timeline

Below is a high-level chronology of events across the digital forensics investigation period:

| Period / Date | Key Event |
| :--- | :--- |
| **August 2025** | Permissive access policies and unencrypted/over-verbose internal logging detected early in the observation window, exposing credentials to risk during aggressive scanning. |
| **26 August 2025** | Initial web vulnerability scanning observed, highlighting missing input sanitization in the application. |
| **25 September 2025 & 7 October 2025** | Peak SSH brute force activity resulting in successful authentication and root compromise. |
| **25 September 2025 & 2 October 2025** | Automated SQL injection queries executed against unvalidated application inputs to enumerate and exploit the database. |
| **October – November 2025** | Repeated Shellshock (`CVE-2014-6271`) exploitation attempts detected by Wazuh, with no evidence of successful compromise. |
| **18 November 2025 & 28 April 2026** | Confirmed advanced data exfiltration incidents where the entire application database was remotely accessed and downloaded by external actors. |
| **4 March 2026** | File permission misconfiguration on the MySQL query log file allowed it to be freely read by non-admin users. |
| **21–23 May 2026** | Hardcoded credentials identified in application source code during re-assessment. |
| **13–14 July 2026** | Network misconfiguration exposed the database port to the public internet and triggered over 20,000 SSH brute force attempts. |
| **31 July 2026** | Database backup file (`dibimbingshop.sql`) found exposed in a public web directory. |
| **13–16 August 2026** | Continuous database log growth without automated logrotate coverage, creating disk space exhaustion risk. |

---

## 2. Investigation & Technical Analysis

### 2.1. Scope & Methodology

The investigation was performed strictly defensively in read-only mode using a restricted `analyst` account without active exploitation or system modification.

#### Target Scope
- **Target Application:** Dibimbing Shop (`http://dibishopdef.duckdns.org/`)
- **SIEM Platform:** Wazuh Dashboard (`https://dibishopdef.duckdns.org/`)
- **Host / IP:** `srv974671` (`31.97.222.73`)
- **Analysis Window:** August 2025 – August 2026

#### Rules of Engagement (RoE)
- **Allowed:** Read-only inspection of critical log directories (`auth.log`, Apache access logs, system logs, MySQL query logs), timeline correlation for persistence/intrusion patterns, and evidence-backed findings.
- **Prohibited:** Active exploitation, re-testing/penetration testing, and modifying, deleting, or writing new data on the target system.

#### Forensic Methods & Tools
- **Apache Web Server:** Access log and compressed rotated log inspection (`SSH`, `zcat`, `zgrep`)
- **Wazuh SIEM:** Security alert evaluation and event correlation (Wazuh Dashboard)
- **MariaDB / MySQL:** Query log and SQL dump inspection (`SSH`, `grep`)
- **SSH Service:** Auth log review and active `sshd_config` audit (`SSH`, `grep`)
- **PHP Web Application:** Source code and configuration inspection (`SSH`, `cat`, `grep`)
- **File System:** Permission and ACL auditing (`ls`, `getfacl`)

---

### 2.2. Server & Application Findings

#### 2.2.1. Finding 1: SSH Brute Force Followed by Root Compromise
- **Severity:** Critical (`10.0`) — `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H`
- **Source:** Wazuh SIEM Alert Rule `40112` (Level `12` — *Multiple authentication failures followed by a success.*)
- **MITRE ATT&CK:** `T1078` (Valid Accounts), `T1110` (Brute Force) | Tactics: Defense Evasion, Persistence, Privilege Escalation, Initial Access, Credential Access
- **Summary & Analysis:** Wazuh Rule `40112` recorded repeated failed SSH login attempts followed by successful logins (`Accepted password for root`), including `202.51.197.29` (25 Sep 2025), `180.251.183.9` (7 Oct 2025), and `103.3.220.38` (6 Mar 2026). Enabled by `PermitRootLogin yes` and `PasswordAuthentication yes` without rate limiting, attackers gained full administrative control (root access), creating high risk to Confidentiality, Integrity, and Availability.

<br><br>
![2.1 Wazuh Dashboard Alert - Finding 1](assets/2.1%20Wazuh%20Dashboard%20Alert%20-%20Finding%201.png)  
Figure 2.1 — Wazuh Dashboard Alert - Finding 1
<br><br>

#### 2.2.2. Finding 2: Automated SQL Injection Attack to Application Database
- **Severity:** Critical (`9.3`) — `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:L/A:N`
- **Source:** `/var/lib/mysql/srv974671.log`, `lfi_matches.txt`, and Apache access logs
- **MITRE ATT&CK:** `T1190` (Exploit Public-Facing Application), `T1082` (System Information Discovery), `T1005` (Data from Local System) | Tactics: Initial Access, Discovery, Collection
- **Summary & Analysis:** Automated exploitation payloads (consistent with `sqlmap` 1.9.9, UNION-based SQLi, `information_schema` enumeration) targeted public endpoints (such as `cart.php` and rotated access logs) from sources including `202.51.197.29`, `119.18.153.142`, `182.2.5.80`, `182.2.5.197`, and `182.2.4.52`. Root cause stemmed from unsanitized user input concatenated directly into SQL queries without prepared statements.

<br><br>
![2.2 SQL Injection Log](assets/2.2%20SQL%20Injection%20Log.png)  
Figure 2.2 — SQL Injection Log
<br><br>

#### 2.2.3. Finding 3: Massive Database Exfiltration
- **Severity:** Medium (`5.3`) — `CVSS:3.1/AV:N/AC:H/PR:H/UI:N/S:C/C:H/I:N/A:N`
- **Source:** `/var/lib/mysql/srv974671.log` (`investigation_dump`)
- **MITRE ATT&CK:** `T1021.004` (Remote Services: SSH), `T1572` (Protocol Tunneling), `T1048` (Exfiltration Over Alternative Protocol), `T1005` (Data from Local System) | Tactics: Lateral Movement, Command and Control, Exfiltration
- **Summary & Analysis:** MySQL general query logs on 28 April 2026 showed database queries accessing `dibimbing-shop` from `127.0.0.1` alongside client metadata indicating Win64 OS header and `HeidiSQL 12.5.0.6677`. This indicates SSH port forwarding (port `3306` tunneled to an external Windows client) after prior root access compromise, exposing tables such as `admins`, `customers`, and `payments`.

<br><br>
![2.3 Data Exfiltration Log](assets/2.3%20Data%20Exfiltration%20Log.png)  
Figure 2.3 — Data Exfiltration Log
<br><br>

#### 2.2.4. Finding 4: Operating System Vulnerability Exploitation Attempt (Shellshock)
- **Severity:** Informational / None (`0.0`) — `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:N`
- **Source:** Wazuh SIEM Alert Rule `31168` (Level `15` — *Shellshock attack detected*) & `/var/log/apache2/access.log`
- **MITRE ATT&CK:** `T1190` (Exploit Public-Facing Application), `T1068` (Exploitation for Privilege Escalation) | Tactics: Initial Access, Execution, Privilege Escalation
- **Summary & Analysis:** Multiple HTTP GET requests from `45.153.34.156`, `124.198.131.83`, and `193.26.115.195` (Oct–Nov 2025) carried `() { :; };` Shellshock payloads in the `User-Agent` header attempting to fetch a remote script (`rondo.qre.sh`) via `wget`, `busybox wget`, and `curl`. Although HTTP 200 was logged, forensic evidence showed no outbound payload execution or dropped malware artifacts.

<br><br>
![2.4 Wazuh Dashboard Alert - Finding 4](assets/2.4%20Wazuh%20Dashboard%20Alert%20-%20Finding%204.png)  
Figure 2.4 — Wazuh Dashboard Alert - Finding 4
<br><br>

#### 2.2.5. Finding 5: Insecure SSH Server Configuration
- **Severity:** Critical (`10.0`) — `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H`
- **Source:** `/etc/ssh/sshd_config` (`investigation_dump`)
- **MITRE ATT&CK:** `T1110.001` (Password Guessing), `T1078.003` (Local Accounts), `T1021.004` (Remote Services: SSH) | Tactics: Initial Access, Credential Access, Lateral Movement
- **Summary & Analysis:** Active `sshd_config` inspection confirmed `PasswordAuthentication yes` and `PermitRootLogin yes` alongside `PubkeyAuthentication yes` and `X11Forwarding yes`. Allowing password-based `root` login without hardening directly enabled brute force takeover with immediate administrative privileges.

<br><br>
![2.5 sshd_config](assets/2.5%20sshd_config.png)  
Figure 2.5 — sshd_config
<br><br>

#### 2.2.6. Finding 6: Exposed to Public Database Management Panel
- **Severity:** Critical (`10.0`) — `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H`
- **Source:** `/var/www/html/phpmyadmin` -> `/usr/share/phpmyadmin`
- **MITRE ATT&CK:** `T1190` (Exploit Public-Facing Application), `T1505.003` (Server Software Component: Web Shell) | Tactics: Initial Access, Persistence
- **Summary & Analysis:** A symbolic link at `/var/www/html/phpmyadmin` pointed directly to `/usr/share/phpmyadmin` (HTTP/1.1 200 OK on `/phpmyadmin/`), exposing the database management interface on the public web without IP restrictions. Combined with leaked credentials or SQL dumps, this creates a direct path to full database access or destruction.

<br><br>
![2.6 Root Access Directory to phpMyAdmin](assets/2.6%20Root%20Access%20Directory%20to%20phpMyAdmin.png)  
Figure 2.6 — Root Access Directory to phpMyAdmin
<br><br>
![2.7 Easy Access to phpMyAdmin](assets/2.7%20Easy%20Access%20to%20phpMyAdmin.png)  
Figure 2.7 — Easy Access to phpMyAdmin
<br><br>

#### 2.2.7. Finding 7: Insecure MySQL Log File Permissions
- **Severity:** Medium (`5.5`) — `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N`
- **Source:** `/var/lib/mysql/srv974671.log` (`investigation_dump`)
- **MITRE ATT&CK:** `T1083` (File and Directory Discovery), `T1005` (Data from Local System) | Tactics: Discovery, Collection
- **Summary & Analysis:** Audit of the database log artifact showed `-rw-r--r--` (`chmod 644`) permissions, allowing any local user on the system to read query log contents without elevated privileges.

<br><br>
![2.8 Access File Permission to srv974671.log](assets/2.8%20Access%20File%20Permission%20to%20srv974671.log.png)  
Figure 2.8 — Access File Permission to srv974671.log
<br><br>

#### 2.2.8. Finding 8: Sensitive Data Exposure via Over-Logging
- **Severity:** Medium (`6.1`) — `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:L`
- **Source:** `/var/lib/mysql/srv974671.log` (`investigation_dump`)
- **MITRE ATT&CK:** `T1005` (Data from Local System) | Tactic: Collection
- **Summary & Analysis:** Enabling MySQL General Query Log in production recorded unredacted SQL queries, including plaintext authentication/customer parameters (such as `customer_email` and `customer_pass`), while growing to ~82–85 MB. Paired with permissive file permissions, sensitive credentials were exposed locally in plaintext.

<br><br>
![2.9 Plaintext User Credential](assets/2.9%20Plaintext%20User%20Credential.png)  
Figure 2.9 — Plaintext User Credential
<br><br>

#### 2.2.9. Finding 9: Missing Automatic Database Log Rotation
- **Severity:** Medium (`6.2`) — `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H`
- **Source:** `srv974671.log` (`investigation_dump`) & `/etc/logrotate.d/mysql-server`
- **MITRE ATT&CK:** `T1499` (Endpoint Denial of Service) | Tactic: Impact
- **Summary & Analysis:** `/etc/logrotate.d/mysql-server` only targeted `/var/log/mysql.log` and `/var/log/mysql/*log`, while the ~85.5 MB `srv974671.log` resided outside the default path (`~/investigation_dump/`). Without rotation or cleanup, unbounded log growth risks exhausting server disk space and causing service/database outages.

<br><br>
![2.10 MySQL Directory Check](assets/2.10%20MySQL%20Directory%20Check.png)  
Figure 2.10 — MySQL Directory Check

<br><br>
![2.11 Log File Size logrotate.d](assets/2.11%20Log%20File%20Size%20logrotate.d.png)  
Figure 2.11 — Log File Size logrotate.d
<br><br>

#### 2.2.10. Finding 10: Exposed Database Dump in Public Web Directory
- **Severity:** Critical (`10.0`) — `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:L`
- **Source:** `/var/www/dibimbingshop/'DATABASE FILE'/dibimbingshop.sql`
- **MITRE ATT&CK:** `T1552.001` (Unsecured Credentials: Credentials In Files), `T1005` (Data from Local System), `T1041` (Exfiltration Over C2 Channel) | Tactics: Credential Access, Collection, Exfiltration
- **Summary & Analysis:** A raw SQL backup file (`dibimbingshop.sql`) was located in a web-accessible directory and downloadable over HTTP. Inspection showed plaintext `INSERT` statements containing `admins` and `customers` records, enabling immediate credential and customer data exposure.

<br><br>
![2.12 Database Query - DibimbingShop Admin Panel](assets/2.12%20Database%20Query%20-%20DibimbingShop%20Admin%20Panel.png)  
Figure 2.12 — Database Query - DibimbingShop Admin Panel
<br><br>

<br><br>
![2.13 Database Query - DibimbingShop Customers](assets/2.13%20Database%20Query%20-%20DibimbingShop%20Customers.png)  
Figure 2.13 — Database Query - DibimbingShop Customers
<br><br>

<br><br>
![2.14 Downloaded File via HTTP](assets/2.14%20Downloaded%20File%20via%20HTTP.png)  
Figure 2.14 — Downloaded File via HTTP
<br><br>

#### 2.2.11. Finding 11: Hardcoded Credentials in Application Source Code
- **Severity:** Critical (`10.0`) — `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H`
- **Source:** `/var/www/dibimbingshop/includes/db.php`
- **MITRE ATT&CK:** `T1552.001` (Unsecured Credentials: Credentials In Files), `T1078` (Valid Accounts) | Tactics: Initial Access, Credential Access
- **Summary & Analysis:** Database connection credentials (`mysqli_connect("localhost", "dibimbing-shop", "password", "dibimbing-shop")`) were hardcoded in plaintext inside `includes/db.php`, risking database compromise if source files or repositories are exposed.

<br><br>
![2.15 db.php Config File](assets/2.15%20db.php%20Config%20File.png)  
Figure 2.15 — db.php Config File
<br><br>

#### 2.2.12. Finding 12: Missing Input Sanitization Leading to SQL Injection
- **Severity:** Critical (`9.3`) — `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:L/A:N`
- **Source:** `/var/www/dibimbingshop/customer_register.php`
- **MITRE ATT&CK:** `T1190` (Exploit Public-Facing Application), `T1082` (System Information Discovery), `T1005` (Data from Local System) | Tactics: Initial Access, Discovery, Collection
- **Summary & Analysis:** User-supplied variables (`$c_name`, `$c_email`, `$c_pass`, etc.) in `customer_register.php` were concatenated directly into an `INSERT INTO customers` SQL string and executed via `mysqli_query()` without prepared statements or input parameterization, facilitating SQL injection.

<br><br>
![2.16 customer_register.php Config File](assets/2.16%20customer_register.php%20Config%20File.png)  
Figure 2.16 — customer_register.php Config File
<br><br>

---

### 2.3. Risk Assessment

Findings were evaluated using the **CIA Triad** and **CVSS v3.1** base scoring:

| No | Finding | CIA Impact | Severity | CVSS Score |
| :--- | :--- | :--- | :--- | :--- |
| 1 | SSH Brute Force Followed by Root Compromise | `C:H / I:H / A:H` | Critical | `10.0` |
| 2 | Automated SQL Injection Attack to Application Database | `C:H / I:L / A:L` | Critical | `9.3` |
| 3 | Massive Database Exfiltration | `C:H / I:L / A:L` | Medium | `5.3` |
| 4 | Operating System Vulnerability Exploitation Attempt (Shellshock) | `C:N / I:N / A:N` | Informational / None | `0.0` |
| 5 | Insecure SSH Server Configuration | `C:H / I:H / A:H` | Critical | `10.0` |
| 6 | Exposed to Public Database Management Panel | `C:H / I:H / A:H` | Critical | `10.0` |
| 7 | Insecure MySQL Log File Permissions | `C:H / I:L / A:L` | Medium | `5.5` |
| 8 | Sensitive Data Exposure via Over-Logging | `C:H / I:L / A:M` | Medium | `6.1` |
| 9 | Missing Automatic Database Log Rotation | `C:L / I:L / A:M` | Medium | `6.2` |
| 10 | Exposed Database Dump in Public Web Directory | `C:H / I:H / A:L` | Critical | `10.0` |
| 11 | Hardcoded Credentials in Application Source Code | `C:H / I:H / A:H` | Critical | `10.0` |
| 12 | Missing Input Sanitization Leading to SQL Injection | `C:H / I:L / A:L` | Critical | `9.3` |

*Severity scale reference: Critical (`9.0–10.0`), High (`7.0–8.9`), Medium (`4.0–6.9`), Low (`0.1–3.9` / `0.0` for non-exploited/informational).*

---

### 2.4. Post-Exploitation Analysis

#### 2.4.1. Event Correlation & Attack Chain

Forensic analysis across all log artifacts indicates that these incidents are interconnected rather than isolated events, forming structured attack chains across the infrastructure:

| Phase | Technique | Evidence & Correlation |
| :--- | :--- | :--- |
| Initial Access | `T1110.001` Brute Force: Password Guessing | Brute-force password guessing that succeeded in `root` login due to overly permissive settings in Finding 5. |
| Initial Access | `T1190` Exploit Public-Facing Application | Automated exploitation using SQLMap 1.9.9 to map the database, leveraging unvalidated input in Finding 12. |
| Exfiltration | `T1048` Exfiltration Over Alternative Protocol | Remote data theft using HeidiSQL over an SSH tunnel after gaining root access on the server. |
| Execution | `T1059.004` Command and Scripting Interpreter: Unix Shell | Standalone OS command execution attempt via HTTP header against GNU Bash with no follow-on impact. |
| Credential Access | `T1078.003` Valid Accounts: Local Accounts | Active `PermitRootLogin` and `PasswordAuthentication` settings acting as the root cause of the brute-force success in Finding 1. |
| Persistence | `T1505.003` Server Software Component: Web Shell | Access to the management panel symlink in a public directory, opening direct database access and easing persistent access. |
| Discovery | `T1083` File and Directory Discovery | Database log file permission misconfiguration (`chmod 644`) allowing regular users to inspect log contents. |
| Collection | `T1005` Data from Local System | Over-verbose query logging exposing sensitive data, recording Admin Panel and Customer passwords in plaintext inside logs. |
| Impact | `T1499` Endpoint Denial of Service | Unconfigured automated `logrotate` causing the log file to grow to ~85 MB, creating a risk of disk exhaustion. |
| Exfiltration | `T1041` Exfiltration Over C2 Channel | Placing the `dibimbingshop.sql` backup file in a public directory so credentials and customer data could be downloaded over HTTP. |
| Credential Access | `T1552.001` Credentials In Files | Plaintext database password in `db.php` that can be leveraged alongside Finding 6 to access the database. |
| Initial Access | `T1190` Exploit Public-Facing Application | Direct variable string concatenation in `customer_register.php` without Prepared Statements, enabling the SQL injection in Finding 2. |

#### 2.4.2. Root Cause Summary

1. **Insecure SSH & Access Configuration:** Default/permissive SSH authentication settings and publicly exposed admin interfaces without strict access controls or rate limiting.
2. **Insecure Application Coding Practices:** Direct SQL string concatenation without prepared statements and hardcoded database credentials in PHP source files.
3. **Weak Operational & Log Hygiene:** Storing database dumps under web-accessible paths, running verbose query logging in production, permissive log file permissions, and unaligned `logrotate` configuration.

#### 2.4.3. Remediation Recommendations

##### Immediate Hotfixes
1. Disable `PasswordAuthentication` and `PermitRootLogin` in SSH; enforce SSH key-based authentication.
2. Move `dibimbingshop.sql` out of public web directories to a restricted location.
3. Block identified malicious source IPs/ranges (`45.153.34.156`, `180.251.183.9`, `119.18.153.142`, `202.51.197.29`, and `182.2.0.0/16`) at the firewall.
4. Remove the public `/var/www/html/phpmyadmin` symlink or restrict access strictly to authorized internal IPs/VPN.
5. Rotate/reset all exposed administrator, database, and customer credentials.
6. Patch GNU Bash (`CVE-2014-6271`) to current vendor-supported versions.
7. Restrict log file permissions (e.g., `chmod 600`) and disable production General Query Log verbosity.

##### Strategic Planning

1. Disable `PasswordAuthentication` and `PermitRootLogin`, and enforce SSH key-based authentication.
2. Implement prepared statements using PDO or `mysqli` across all application input functions.
3. Move all database credentials from source code files into environment variables outside the web root.
4. Implement `Fail2ban` to automatically rate-limit failed SSH login attempts.
5. Align system `logrotate` configuration with the active database log storage path.
6. Deploy a Web Application Firewall (WAF) based on the OWASP Core Rule Set on the front-end server.
7. Optimize continuous monitoring in Wazuh SIEM by adding more specific custom alert rules.
8. Ensure all passwords in the database are hashed using strong algorithms such as `bcrypt` or `Argon2`.
9. Schedule periodic system penetration testing at least quarterly.
10. Apply HTTP security headers on the Apache web server such as `HSTS`, `CSP`, and `X-Frame-Options`.
11. Conduct secure coding training based on OWASP Top 10 guidelines for the development team.

---

## References

- CVE Record. (2014). *CVE-2014-6271*. https://www.cve.org/CVERecord?id=CVE-2014-6271
- Palatty, N. J. (2026). *The Total Guide On CVSS (Common Vulnerability Scoring System)*. Astra Security.