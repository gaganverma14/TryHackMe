# TryHackMe: Network Security Essentials — Lab Answers

| Field | Details |
|---|---|
| **Platform** | [TryHackMe — Network Security Essentials](https://tryhackme.com/room/networksecurityessentials) |
| **Difficulty** | Easy |
| **Date** | 2026-12-29 |

---

## Tasks 1 – 5: Conceptual Overview & Lab Setup

| Task | Title | Requirement |
|---|---|---|
| Task 1 | Introduction | No answer needed (Complete the task) |
| Task 2 | Lab Connection | No answer needed (Connect to the Lab) |
| Task 3 | A Network - Overview | No answer needed (Continue to the Next task) |
| Task 4 | Network Visibility | No answer needed |
| Task 5 | Network Perimeter | No answer needed |

---

## Task 6: Network Perimeters: Monitoring and Protecting

*Log files located in `Desktop/Perimeter_logs`.*

| # | Question | Answer |
|---|---|---|
| 1 | Examine the firewall logs. Which IP address is performing the port scan? | `203.0.113.10` |
| 2 | In the WAF Logs, which single source IP is responsible for all the blocked web attacks? | `198.51.100.12` |
| 3 | In the VPN logs, how many brute-force attempts failed? | `90` |
| 4 | Which suspicious IP address was found attempting the brute-force attack against the VPN gateway? | `45.137.22.13` |

---

## Task 7: Perimeter Logs: Investigating the Breach

*Pre-ingested logs analyzed via Splunk at `http://<MACHINE_IP>:8000`.*

| # | Question | Answer |
|---|---|---|
| 1 | Examine the firewall logs. What external IP performed the most reconnaissance? | `203.0.113.45` |
| 2 | In the firewall log, Which internal host was targeted by scans? | `10.0.0.20` |
| 3 | Which username was targeted in VPN logs? | `svc_backup` |
| 4 | What internal IP was assigned after successful VPN login? | `10.8.0.23` |
| 5 | Which port was used for lateral SMB attempts? | `445` |
| 6 | In the IDS logs, which host beaconed to the C2? | `10.0.0.60` |
| 7 | During the investigation, which IP was observed to be associated with C2? | `198.51.100.77` |
| 8 | Which host showed the exfiltration attempts? | `10.0.0.51` |

---

## Task 8: Conclusion

| Task | Title | Requirement |
|---|---|---|
| Task 8 | Conclusion | No answer needed |

---

## Quick Analysis Reference

```bash
# Task 6: Count failed VPN authentication attempts in raw logs
grep -c "FAILED_AUTH" vpn_logs.txt

# Task 6: Find top blocked source IPs in WAF logs
grep "BLOCK" waf_logs.txt
```

```spl
# Task 7 (Splunk): Identify top external scanning IPs and targeted internal hosts
index=* sourcetype=*firewall* | stats count by src_ip, dest_ip | sort -count

# Task 7 (Splunk): Check VPN authentication targets and assigned internal IPs
index=* sourcetype=*vpn* | table _time, user, src_ip, assigned_ip, action

# Task 7 (Splunk): Inspect IDS alerts for C2 beaconing and data exfiltration
index=* sourcetype=*ids* | table _time, src_ip, dest_ip, dest_port, alert, signature
```
