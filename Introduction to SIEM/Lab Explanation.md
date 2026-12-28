# TryHackMe: Introduction to SIEM — Lab Explanation

| Field | Details |
|---|---|
| **Platform** | [TryHackMe — Introduction to SIEM](https://tryhackme.com/room/introtosiem) |
| **Category** | Blue Team / SOC Level 1 / Log Analysis |
| **Difficulty** | Easy |
| **Date** | 2026-12-28 |
| **Core Concepts** | SIEM Architecture, Log Sources & Ingestion, Correlation Rules, Alert Triage |

---

## Overview

**Introduction to SIEM** is a foundational Blue Team / SOC Analyst room on TryHackMe. It explains how a **Security Information and Event Management (SIEM)** system collects, centralizes, normalizes, and correlates logs from across an organization's network to detect threats in real time and guide incident response.

---

## 1. What Is a SIEM & Why Is It Needed?

Modern networks consist of dozens or thousands of endpoints, servers, firewalls, and cloud services—each generating its own logs in different formats. Monitoring them manually is impossible.

A **SIEM** solves this by:
* **Centralizing Log Storage:** Collecting logs from every host and network device into one searchable platform.
* **Normalizing & Correlating Events:** Linking seemingly harmless individual events together to spot attack patterns (e.g., multiple failed logins followed by a successful login and lateral movement).
* **Real-Time Alerting & Dashboards:** Flagging suspicious behavior automatically so SOC analysts can investigate and respond quickly.
* **Compliance & Threat Hunting:** Supporting regulatory auditing and allowing analysts to proactively hunt for threats missed by automated rules.

---

## 2. Network Visibility: Host-Centric vs. Network-Centric Logs

To achieve full visibility, a SIEM ingests two broad categories of telemetry:

| Log Category | What It Captures | Common Examples |
|---|---|---|
| **Host-Centric Logs** | Events occurring *inside* an individual endpoint or server (Windows Event Logs, Sysmon, Osquery). | Local file access, user authentication, process execution, Windows Registry modifications, PowerShell commands. |
| **Network-Centric Logs** | Communication *between* hosts or between internal devices and the internet. | SSH connections, VPN access, HTTP/HTTPS web traffic, FTP transfers, firewall/IDS alerts, network file shares. |

---

## 3. Log Sources & Log Ingestion Methods

### Common Log Locations
* **Windows:** Managed through **Windows Event Viewer** (Security, System, Application logs), where every activity is assigned a unique **Event ID** (e.g., `4688` for Process Creation, `104` for Event Log Cleared).
* **Linux:** Stored as plain text files under `/var/log/`, including:
  * `/var/log/httpd` — HTTP request, response, and error logs
  * `/var/log/auth.log` or `/var/log/secure` — Authentication and privilege events
  * `/var/log/cron` — Scheduled cronjob activity
  * `/var/log/kern.log` — Kernel-level events

### How Logs Reach the SIEM (Ingestion)
1. **Agent / Forwarder:** A lightweight program installed on endpoints (e.g., Splunk Universal Forwarder, Beats) that streams logs to the SIEM.
2. **Syslog:** A standard protocol widely used by Linux servers, routers, and firewalls to push logs to a central collector.
3. **Manual Upload:** Importing offline log files (JSON, CSV, raw logs) directly into the SIEM for ad-hoc investigation.
4. **Port Forwarding:** Configuring devices to forward event data over a designated network port to the SIEM server.

---

## 4. Correlation Rules, Dashboards & Alert Triage

Once logs are ingested, the SIEM evaluates them against **Correlation Rules**—logical conditions written by analysts to catch malicious behavior.

* **Example Rule (Log Clearing):**
  `IF Log_Source == WinEventLog AND EventID == 104 → Trigger "Event Log Cleared" Alert`
* **Example Rule (CryptoMiner Detection):**
  `IF Log_Source == WindowsEventLogs AND EventID == 4688 AND ProcessName matches (*miner* OR *crypt*) → Trigger "Potential CryptoMiner Activity" Alert`

### SOC Analyst Triage Workflow
When an alert fires on the SIEM dashboard, the analyst investigates the underlying logs and classifies the event:
* **False Positive (False Alarm):** Benign activity triggered the rule. **Action:** Tune the correlation rule to reduce alert fatigue and prevent future noise.
* **True Positive:** Confirmed suspicious or malicious activity. **Action:** Escalate/investigate further, contact the asset owner, isolate the compromised host, and block malicious IPs or hashes.

---

## 5. Practical Lab Walkthrough (Task 6)

In the interactive SIEM simulator at the end of the room, you walk through a live alert triage scenario:

1. **Trigger the Alert:** Clicking **Start Suspicious Activity** generates an alert for a suspicious process: `cudominer.exe`.
2. **Inspect the Event Log:** Navigating to the event details reveals that user **`Chris.fort`** executed `cudominer.exe` on workstation **`HR_02`**.
3. **Review the Detection Rule:** Examining the triggered correlation rule shows it monitors Windows Event ID `4688` (Process Creation) for process names containing `*miner*` or `*crypt*`—the term **`miner`** matched `cudominer.exe`.
4. **Classify & Take Action:** Because an unauthorized cryptocurrency miner running on an HR workstation is confirmed malicious activity, you classify the alert as a **True-Positive** and select the appropriate containment action, revealing the completion flag.

---

## Key Takeaway

A SIEM is only as effective as its **visibility** (ingesting both host-centric and network-centric logs) and its **rule tuning** (catching real threats like `Event ID 4688` malicious processes or `Event ID 104` log tampering while minimizing false alarms).
