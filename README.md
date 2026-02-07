# SOC Analyst I Home Lab: SSH Brute Force Detection

## Overview

This project simulates a real-world SOC Analyst I workflow by generating and detecting SSH brute-force activity on a Linux server and ingesting those logs into Splunk Enterprise for analysis.
The goal of this lab is to demonstrate end-to-end log ingestion, monitoring, troubleshooting, and analysis, using only free and open-source tools.

## Objectives

- Build a realistic SOC-style lab environment
- Monitor Linux authentication logs
- Simulate malicious SSH login attempts
- Ingest logs into Splunk using a Universal Forwarder
- Detect and analyze failed login activity
- Practice real SOC troubleshooting techniques
- Document findings in a portfolio

## Tools & Technologies

| **Tool**                     | **Purpose** |
|------------------------------|----------------------|
| Windows 11                   | Host system & Splunk server |
| Oracle VM VirtualBox         | Virtualization platform |
| Ubuntu Server                | Target Linux system |
| Splunk Enterprise (Free)     | SIEM & log analysis |
| Splunk Universal Forwarder   | Log forwarding agent |
| Windows PowerShell           | Attack generation |
| OpenSSH                      | SSH service & attack simulation |
| Netcat (nc)                  | Network connectivity testing |
| GitHub                       | Documentation |

## Lab Architecture
- Windows 11 Host
  - Runs Splunk Enterprise
  - Receives logs on port 9997
  - Used for analysis and detection
- Ubuntu Server VM
  - Runs OpenSSH
  - Generates authentication logs
  - Runs Splunk Universal Forwarder
- Splunk Universal Forwarder
  - Monitors /var/log/auth.log
  - Tags events with sourcetype=linux_secure
  - Forwards logs to Splunk Enterprise
- SOC Analyst
  - Searches logs
  - Detects SSH brute-force activity
  - Investigates failed login attempts

## Repository Structure

```
soc-home-lab-brute-force/
├─ logs/
│ ├─ failed-ssh-login-attempts.txt
│ └─ troubleshooting-log.md
├─ reports/
│ └─ IR-001-failed-ssh-attempts.md
├─ setup/
│ ├─ setup-instructions.md
│ └─ splunk-queries.md
├─ .gitignore
├─ LICENSE
├─ README.md
```

## Skills Demonstrated

- Technical Skills
  - Linux system administration
  - SSH configuration & authentication logs
  - SIEM ingestion and analysis
  - Splunk Universal Forwarder configuration
  - Network troubleshooting (ports, firewalls, IPs)
  - Log parsing and event detection

- SOC Analyst Skills
  - Log validation and verification
  - SOC alert triage
  - Attack simulation
  - Brute-force detection
  - Root-cause analysis
  - Troubleshooting ingestion pipelines
  - Incident documentation and reporting

## Lessons Learned

- Always verify network connectivity first (nc, ping)
- Forwarder being “active” does not guarantee ingestion
- Sourcetype consistency is critical in Splunk
- Time picker mistakes can hide valid data
- Real SOC work involves quite a lot of troubleshooting

## Next Improvements

- Create Splunk alerts for brute-force detection
- Add dashboards for failed login trends
- Add a successful login and compare patterns
- Include additional log sources (syslog, web logs)
- Simulate privilege escalation attempts

## Tags

Cybersecurity • SOC Analyst • SIEM • Splunk • Splunk Universal Forwarder • Log Analysis • Linux Security • SSH • Brute Force Detection • Authentication Logs • Incident Detection • Network Troubleshooting • Virtualization • Ubuntu Server • Windows • Home Lab