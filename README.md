# SOC Automation & Malware Detection Lab

## Objective

The SOC Automation Lab project aimed to design and implement an end-to-end Security Operations Center (SOC) workflow in a controlled lab environment. The objective was to simulate real-world malware execution on a Windows endpoint, ingest telemetry into a SIEM, detect malicious activity, enrich alerts with threat intelligence, and automate analyst notification using SOAR capabilities.

This lab demonstrates practical experience in log ingestion, detection engineering, alert enrichment, and automated incident response workflows.

---

## Skills Learned

- Advanced understanding of SIEM architecture and log ingestion pipelines  
- Endpoint telemetry analysis using Sysmon  
- SIEM configuration and rule tuning in Wazuh  
- Detection engineering using custom rule creation  
- Threat intelligence enrichment using VirusTotal API  
- SOAR workflow creation and automation using Shuffle  
- Incident management integration with TheHive  
- Log pipeline configuration with Elasticsearch and Cassandra  
- Hands-on malware simulation using Mimikatz  
- Alert-to-email automation for SOC analyst notification  

---

## Tools Used

- Windows 10 VM (Endpoint Simulation)  
- Sysmon – Endpoint telemetry collection  
- Wazuh – SIEM & log analysis  
- Elasticsearch – Log indexing and search  
- Cassandra – Backend database for TheHive  
- TheHive – Incident response platform  
- Shuffle – SOAR automation  
- VirusTotal – Threat intelligence enrichment  
- VirtualBox – Virtualization platform  
- DigitalOcean – Cloud infrastructure hosting  

---

## Lab Architecture Overview

This lab consisted of:

- Windows 10 endpoint running Sysmon and Wazuh agent  
- Wazuh SIEM server hosted on DigitalOcean  
- TheHive server hosted separately  
- Shuffle SOAR for automation workflows  
- Elasticsearch for indexing logs  
- Cassandra as TheHive’s database backend  

Attack simulation was performed on the Windows endpoint, and telemetry flowed through the pipeline for detection and automated response.

---

# Steps

---

## 1️⃣ Initial Lab Design

**Ref 1: Network / Infrastructure Diagram**

_Insert architecture diagram here_

Describe how telemetry flows from:

Windows Endpoint → Wazuh → Shuffle → VirusTotal → Email Notification

---

## 2️⃣ Windows 10 Client Setup

**Ref 2: Windows 10 Installation in VirtualBox**

- Installed Windows 10 in VirtualBox to simulate a corporate endpoint  
- Completed OS setup  
- Confirmed network connectivity  

---

## 3️⃣ Installing and Configuring Sysmon

**Ref 3: Sysmon Installation via PowerShell**

- Downloaded Sysmon  
- Applied configuration file  
- Verified service running  
- Confirmed logs in Event Viewer  

Sysmon enabled detailed process creation, hash logging, and command-line visibility.

---

## 4️⃣ Deploying Wazuh SIEM Server (DigitalOcean)

**Ref 4: Wazuh Server Deployment**

- Created DigitalOcean droplet  
- Configured firewall  
- Installed Wazuh  
- Updated and upgraded server packages  
- Accessed Wazuh dashboard via web interface  

---

## 5️⃣ Wazuh Agent Configuration (Windows Endpoint)

**Ref 5: Wazuh Agent Enrollment**

- Added agent in Wazuh dashboard  
- Copied enrollment command  
- Executed on Windows VM  
- Started Wazuh service  
- Verified successful agent connection  

---

## 6️⃣ Sysmon Log Ingestion into Wazuh

**Ref 6: ossec.conf Configuration**

- Modified Wazuh configuration to ingest Sysmon logs  
- Restarted Wazuh service  
- Confirmed logs appearing in dashboard  

---

## 7️⃣ Attack Simulation with Mimikatz

**Ref 7: Mimikatz Execution**

- Disabled Windows Defender (lab environment only)  
- Downloaded and extracted Mimikatz  
- Executed via PowerShell  
- Generated credential dumping telemetry  

This simulated a credential theft attack.

---

## 8️⃣ Detection Engineering in Wazuh

**Ref 8: Custom Rule Creation**

- Enabled `logall` in ossec.conf  
- Enabled archives in Filebeat  
- Created new index in Wazuh dashboard  
- Created custom detection rules  

Successfully detected Mimikatz execution events.

---

## 9️⃣ SOAR Automation with Shuffle

**Ref 9: Shuffle Workflow Builder**

Automation workflow:

1. Wazuh generates alert  
2. Shuffle receives webhook  
3. REGEX extracts file hash  
4. Hash sent to VirusTotal API  
5. Verdict evaluated  
6. Email notification sent to SOC analysts  

---

## 🔟 Threat Intelligence Enrichment

**Ref 10: VirusTotal API Integration**

- Extracted hash from Sysmon event  
- Submitted hash to VirusTotal  
- Evaluated detection ratio  

If malicious:
- Alert enriched with verdict  
- Automated email triggered  

This eliminated manual hash lookups and reduced analyst triage time.

---

## 1️⃣1️⃣ Email Alerting

**Ref 11: Email Node Configuration**

Configured email node in Shuffle to notify SOC analysts of confirmed malicious activity.

Email included:
- Hostname  
- File hash  
- VirusTotal verdict  
- Detection ratio  
- Timestamp  

---

# Future Improvements

- Full case creation automation in TheHive  
- Automatic host isolation  
- Integration with EDR for response actions  
- Slack / Teams notification integration  
- MITRE ATT&CK mapping  

---

# Project Outcome

This lab successfully demonstrated:

- Real-time telemetry ingestion  
- Malware detection using custom rules  
- Automated threat intelligence enrichment  
- End-to-end SOC automation  
- Reduced manual analyst workload  

The project reflects practical SOC analyst, detection engineering, and automation skills applicable to real-world environments.
