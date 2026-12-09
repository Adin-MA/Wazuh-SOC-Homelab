# SIEM Lab Setup With Wazuh
A hands-on SIEM laboratory built with Wazuh for centralized log monitoring, custom threat detection, Linux auditing, attack simulation, and automated incident response.

---

## Objective
To build a hands-on SIEM lab environment for:
- Log collection and centralized security monitoring
- Custom security event detection and analysis
- Auditd event aggregation, filtering, and normalization
- Automated incident response
- Attack simulation and security event investigation
- Linux system auditing and activity monitoring

---

## Architecture

This project follows a centralized SIEM architecture using Wazuh to collect and analyze security events from monitored Linux endpoints. It integrates a custom Python-based Auditd Event Normalizer to aggregate, filter, and enrich Linux audit records into structured JSON for SIEM ingestion. Wazuh processes incoming events using built-in and custom detection rules, triggers automated active responses, and delivers real-time security alerts through Telegram for incident monitoring.

<div align="center">
  <img src="Assets/Architecture/Architecture-v2.png" alt="Wazuh Architecture" width="800">
</div>

---

## Security Response Flow
``` bash
Attack Simulation
→ Monitored Endpoint
→ Log Collection
→ Wazuh Manager
→ Detection Engine
→ Alert Generation
→ Active Response
→ Telegram Notification
```

---

## Lab Environment
| Component | Platform | Description |
|-----------|----------|-------------|
| SIEM Server | Debian 13 + Wazuh | Centralized log collection, analysis, and alerting |
| Agent Endpoint | Ubuntu Server 26.04 | Monitored endpoint for log collection and attack simulation |
| Attack Host | Kali Linux 2025.4 | Security testing and attack simulation |
| Virtualization | VirtualBox 7.2.4 | Virtual lab environment |

---

## Detection Scenarios

| Scenario | Status | Demo |
|-----------|---------|---------|
| SSH Brute Force | ✅ | [`SSH Brute Force Demo`](./Demo/SSH_DEMO.md) |
| Root Activity | ✅ | [`Root Activity Demo`](./Demo/ROOT_ACTIVITY.md) |
| Privilege Escalation | ✅ | [`Privilege Escalation Demo`](./Demo/PRIVILEGE_ESCALATION.md) |
| Account Management | ✅ | [`Account Management Demo`](./Demo/ACCOUNT_MANAGEMENT.md) |
| File Integrity Monitoring | 🚧 | Coming Soon |
| Persistence Detection | ⏳ | Coming Soon |
| Firewall Configuration Changes | ⏳ | Coming Soon |
| Audit Configuration Changes | ⏳ | Coming Soon |

---

## Detection Features

| Feature | Status | Description |
|---------|:------:|-------------|
| Threshold-based Detection | ✅ | Detect repeated security events within a defined time window |
| Custom Wazuh Rules | ✅ | Custom detection logic for Linux security events |
| Active Response | ✅ | Automatic IP blocking using Wazuh |
| Telegram Notifications | ✅ | Real-time alert delivery |
| Auditd Integration | ✅ | Integrates Linux Auditd event collection with Wazuh |
| Auditd Event Normalization | ✅ | Process and normalize relevant Auditd events into structured JSON |
| MITRE ATT&CK Mapping | ⏳ | Map custom detection rules to relevant MITRE ATT&CK techniques |
| Event Correlation | ⏳ | Correlate multiple security events into a single activity or incident |
| Threat Scoring Engine | ⏳ | Assign risk scores based on correlated security activities |
| Risk-Based Response | ⏳ | Trigger automated responses based on accumulated risk scores |

### External Components

| Component | Purpose | Repository |
|-----------|---------|------------|
| Auditd Event Normalizer | Aggregates, filters, and normalizes Linux Auditd records into structured JSON for SIEM ingestion | [GitHub Repository](https://github.com/Adin-MA/Auditd-Event-Normalizer) |
| Session Risk Engine | Performs session-based behavioral analysis and risk scoring | Coming Soon |

---

## Project Overview
| Item | Value | Description |
|------|------:|-------------|
| Custom Wazuh Rules | 19 | Custom detection rules developed for the lab |
| Log Sources | 3 | Journald, `/var/log/auth.log`, and normalized Auditd events |
| Detection Scenarios | 4 | SSH brute-force, root activity, privilege escalation detection, and account management |
| Auditd Processing | Python | Custom Auditd Event Normalizer for event aggregation, filtering, and enrichment |
| Active Response | IP Blocking | Automatic IP blocking using Wazuh Active Response |
| Automation | Python | Custom integration and automation scripts |
| Event Correlation | Planned | Context-aware correlation of normalized security events |
| Threat Scoring Database | SQLite (Planned) | Store and track session-based risk scores |


---

## Repository Structure
| Directory | Purpose |
|------------|------------|
| [`/Assets`](./Assets) | Images and screenshots used in documentation |
| [`/Config`](./Config) | Wazuh rules and configuration files |
| [`/Demo`](./Demo) | Attack simulation and detection demonstrations |
| [`/Docs`](./Docs/DOCS.md) | Frequently used commands for setup, monitoring, testing, and troubleshooting  |
| [`/Scripts`](./Scripts/custom-telegram.py) | Custom automation and integration scripts |

---

## Current Status
Current Version: **v5.0** (Account Management Detection)

**Highlights**
- Custom Python-based Auditd Event Normalizer
- Auditd Event Aggregation, Filtering & Enrichment
- Structured JSON Output for SIEM Integration
- Raw Auditd Log Retention for Forensic Investigation
- Custom Account and Group Management Detection Rules
- Expanded Linux Account Management Monitoring Coverage

---

## What's New in v5.0
- Added a new Account Management detection scenario.
- Implemented detection for user account creation and deletion.
- Added detection for group creation and deletion.
- Implemented group membership modification detection.
- Expanded Linux account management monitoring through Auditd integration.
- Added detection evidence and scenario documentation.

---

## In Progress
- File Integrity Monitoring (FIM)
- Persistence Detection
- Firewall Configuration Change Detection
- Audit Configuration Change Detection
- Additional Detection Scenario Development and Validation

---

## Future Improvements
- MITRE ATT&CK mapping for custom detection rules.
- Context-aware event correlation.
- Session Risk Engine with SQLite-based behavioral scoring.
- Risk-based automated response.
- Enhanced threat hunting capabilities.
  
---

## Project Roadmap

| Version | Focus | Status |
|---------|-------|:------:|
| v1.x | Wazuh deployment, basic monitoring, SSH brute-force detection, and Active Response | ✅ |
| v2.x | Telegram notification integration and Root Activity monitoring | ✅ |
| v3.x | Privilege Escalation detection and Auditd integration | ✅ |
| v4.x | Auditd event filtering and normalization | ✅ |
| v5.x | Complete Remaining Security Detection Scenarios | 🚧 |
| v6.x | MITRE ATT&CK mapping for custom detection rules | ⏳ |
| v7.0 | Context-aware Event Correlation and Threat Scoring Engine | ⏳ |
| v7.1 | Risk-Based Alerting and Automated Response | ⏳ |
| v8.0 | End-to-end integration, validation, and final documentation | ⏳ |

---

## Notes
This is a personal cybersecurity learning project focused on SIEM engineering, detection engineering, and SOC analyst practices using Wazuh.
