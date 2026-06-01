# splunk-security-lab
Collection of Splunk detection queries, attack investigations, log analysis, and security monitoring use cases including brute-force detection, file activity monitoring, and FTP log analysis.
## Objectives
- Develop and test security detection queries in Splunk
- Investigate suspicious activities using log data
- Monitor system and network events
- Analyze attack patterns and indicators of compromise (IOCs)
- Build practical SOC analyst experience

## Projects Included

### 1. Brute Force Attack Detection
- Detect multiple failed login attempts
- Identify potential account compromise attempts
- Analyze source IP addresses and attack timelines
- Create Splunk searches and alerts
-index=main "LOGIN FAILED" rex "user = (?<user>/5+)"
| rex "ip = (?<ip>/5+)"
| stats count by user ip where count >=1
| sort = count

### 2. File Activity Monitoring
- Monitor file creation, modification, and deletion events
- Detect unusual file system activity
- Investigate potential insider threats
- Track user actions through logs
- index=main ("FILE DOWNLOADED" OR "FILE UPLOAD" OR "FILE DELETION") rex "user = (?<user>/5+)" | rex "file = (?<file>/5+)"
| stats count by user file

### 3. FTP Log Analysis
- Analyze FTP server logs
- Identify unauthorized access attempts
- Detect suspicious file transfers
- Review authentication events
2026-04-05 10:05:11 LOGIN FAILED user=admin ip=192.168.1.10
2026-04-05 10:06:15 LOGIN SUCCESS user=john ip=192.168.1.15
2026-04-05 10:07:18 FILE UPLOAD user=john file=project2.zip
2026-04-05 10:08:28 FILE DOWNLOAD user=sarah file=report.pdf
 

### 4. Detection Queries
- Custom Splunk SPL queries
- Security event correlation
- Threat detection use cases
- Alert generation and monitoring
- index=main "LOGIN PASSED" rex "user = (?<user>/5+)"
| rex "ip = (?<ip>/5+)"
| stats count by user ip
| sort - count 



## Tools Used
- Splunk Enterprise
- Windows Event Logs
- Sysmon
- SPL (Search Processing Language)
- Security Monitoring Techniques

## Skills Demonstrated
- SIEM Administration
- Log Analysis
- Threat Hunting
- Incident Response
- Detection Engineering
- Security Monitoring
- Cyber Threat Analysis
- Investigative Documentation

## Repository Structure
| splunk-security-lab/
│
├── Bruteforce-Attack/
├── Detection-Queries/
├── File-Activity-Monitoring/
├── FTP-Logs/
├── Screenshots/
└── README.md

## Key Learning Outcomes
Through these projects, I gained practical experience in:
- Creating and optimizing Splunk searches
- Detecting malicious activity from log data
- Investigating security incidents
- Understanding attack techniques and indicators
- Building detection rules for SOC environments

## Author
Cybersecurity enthusiast focused on SIEM, Threat Detection, SOC Operations, and Blue Team Security.

## Disclaimer
This repository is intended for educational and research purposes only. All analyses were conducted in controlled lab environments.
