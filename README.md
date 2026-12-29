## About Me

I work in Cybersecurity and Security Operations (SOC), with a strong focus on:

* Detection Engineering
* Security Operations Center (SOC)
* Incident Detection & Response
* SIEM Administration & Log Ingestion
* Detection Rule Engineering & Tuning
* Linux & Windows Telemetry Analysis

I enjoy turning raw security telemetry into actionable detections, documenting false positives, and sharing technical breakdowns on [behindthecve](https://www.youtube.com/@behindthecve).

---

## Security Stack

### SIEM / Monitoring
![Splunk](https://img.shields.io/badge/SPLUNK-000000?style=for-the-badge&logo=splunk&logoColor=white)
![Wazuh](https://img.shields.io/badge/WAZUH-0066CC?style=for-the-badge)

### Detection & Threat Hunting
[![Sigma]([https://img.shields.io/badge/SIGMA-DETECTION%20RULES-333333?style=for-the-badge)](https://github.com/mohammadsadeghsharifi/sigma-rules](https://github.com/mohammadsadeghsharifi/detection-rules/blob/main/suspicious_linux_discovery_commands.yml))
![Sysmon](https://img.shields.io/badge/SYSMON-WINDOWS%20TELEMETRY-0078D6?style=for-the-badge)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE%20ATT%26CK-MAPPING-8B0000?style=for-the-badge)

### Platforms & Tooling
![Linux](https://img.shields.io/badge/LINUX-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Windows](https://img.shields.io/badge/WINDOWS-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Docker](https://img.shields.io/badge/DOCKER-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/GIT-F05032?style=for-the-badge&logo=git&logoColor=white)

---

## Detection Engineering

My primary focus is building, validating, and tuning detection rules with clear MITRE ATT&CK mappings and lab test evidence.

* Featured repository: [detection-rules](https://github.com/mohammadsadeghsharifi/detection-rules)

```text
Telemetry Sources (Sysmon / Auditd / Firewall)
        │
        ▼
Log Ingestion (Splunk / Wazuh)
        │
        ▼
Detection Logic (Sigma / SPL) + Tuning
        │
        ▼
Alerting & Triage
