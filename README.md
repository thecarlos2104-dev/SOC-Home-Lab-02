
# SOC Home Lab #02
## Building a Security Operations Center with Splunk Enterprise

### Project Overview

This project focuses on building and securing a Security Operations Center (SOC) home lab to develop practical experience in security monitoring, threat detection, incident investigation, and SIEM administration.

The environment integrates Splunk Enterprise, Active Directory infrastructure, Windows Event Logs, and Sysmon to collect, analyze, and correlate security events.


All security simulations were conducted in an authorized, controlled virtual lab environment for educational purposes.

## Project Documentation

Explore the technical implementation, detection rules, security controls, and investigation evidence through the following sections.

| Section | Description |
|---|---|
| [Configuration Files](configurations/) | Splunk, Universal Forwarder and Sysmon configurations |
| [Detection Engineering](detections/README.md) | Four custom SPL detection rules and automated alerts |
| [SOC Dashboard](dashboards/README.md) | Eleven monitoring panels, JSON source and visual evidence |
| [Incident Investigation](incident-response/INC-2026-001-Report.md) | Incident investigation, timeline and supporting evidence |
| [Security Hardening](security-hardening/README.md) | PKI, TLS, NTP and security validation evidence |
| [Firewall Configuration](security-hardening/firewall-rules.md) | Network access control and firewall policies |

## Project Objectives


## Project Objectives

- Build and configure a functional SOC environment.
- Centralize Windows security logs using Splunk.
- Implement endpoint monitoring with Sysmon.
- Develop custom threat detection rules using SPL.
- Configure automated security alerts.
- Build a security operations dashboard.
- Conduct a simulated incident investigation.
- Secure log transmission using TLS and a private PKI.

## Technologies and Tools

| Technology | Purpose |
|---|---|
| Splunk Enterprise | SIEM and security monitoring |
| Splunk Universal Forwarder | Log collection and forwarding |
| Windows Server | Active Directory and DNS |
| Windows 11 | Endpoint monitoring |
| Ubuntu Server | SIEM hosting |
| Sysmon | Endpoint telemetry |
| PowerShell | Administration and controlled simulations |
| VirtualBox | Virtualization |
| OpenSSL | Certificate management and TLS validation |
| UFW | Linux firewall hardening |
| Chrony | Time synchronization |

## Lab Architecture

```mermaid
flowchart TD
    subgraph LAB["VirtualBox - SOC-LAB-NET"]
        DC["Windows Server - SERVER01<br/>Active Directory / DNS<br/>192.168.10.10"]
        WIN["Windows 11 - W11<br/>192.168.10.60<br/>Sysmon + Windows Event Logs"]
        UF["Splunk Universal Forwarder"]
        SIEM["Ubuntu Server<br/>192.168.10.100<br/>Splunk Enterprise"]
        FW["UFW Firewall"]
        CA["Private PKI<br/>SOC Lab Root CA"]

        WIN --> UF
        WIN -. DNS .-> DC
        UF -->|TLS TCP 9998| FW
        FW --> SIEM
        CA -. Certificate Trust .-> UF
        CA -. Signed Certificates .-> SIEM
    end

    SIEM --> DET["Detection Engineering<br/>4 Custom Detection Rules"]
    SIEM --> ALERT["Automated Security Alerts"]
    SIEM --> DASH["SOC Dashboard<br/>11 Monitoring Panels"]
    SIEM --> IR["Incident Investigation<br/>INC-2026-001"]

    WIN -->|HTTPS TCP 8000| FW

    style DC fill:#1e40af,color:#fff
    style WIN fill:#1e40af,color:#fff
    style UF fill:#334155,color:#fff
    style SIEM fill:#15803d,color:#fff
    style FW fill:#b91c1c,color:#fff
    style CA fill:#7e22ce,color:#fff
    style DET fill:#334155,color:#fff
    style ALERT fill:#334155,color:#fff
    style DASH fill:#334155,color:#fff
    style IR fill:#334155,color:#fff
```

| System | IP Address | Role |
|---|---|---|
| SERVER01 | 192.168.10.10 | Active Directory and DNS |
| W11 | 192.168.10.60 | Monitored Windows endpoint |
| Ubuntu Server | 192.168.10.100 | Splunk Enterprise SIEM |

- Domain: corp.local
- Network: 192.168.10.0/24
- Virtual Network: SOC-LAB-NET
- Secure Log Forwarding: TCP 9998
- Splunk Web HTTPS: TCP 8000

## Security Monitoring

The following Windows event sources were collected and analyzed:

- Windows Security Event Logs
- Windows System Event Logs
- Windows Application Event Logs
- Microsoft Windows Sysmon Operational Logs

Sysmon monitoring included process creation, network connections, DNS queries, selected file creation events, and registry activity.

## Detection Engineering

Four custom detection rules were implemented and tested.

| Detection ID | Detection Name | MITRE ATT&CK |
|---|---|---|
| SOC-001 | Multiple Failed Logon Attempts | T1110 |
| SOC-002 | Suspicious PowerShell Execution | T1059.001 |
| SOC-003 | Suspicious PowerShell Network Connection | T1571 |
| SOC-004 | Simulated DNS Indicator Detection | IOC-based detection |

All four alerts were successfully triggered through controlled security simulations.

These detections are lab-specific and require further tuning before production deployment.

## SOC Dashboard

A centralized security operations dashboard was developed with 11 monitoring panels covering:

- Security event metrics
- Endpoint activity
- Failed authentication attempts
- PowerShell execution
- Network connections
- Destination ports
- DNS activity
- Security event correlation

## Incident Investigation

### INC-2026-001

**Incident:** Suspicious PowerShell and Network Activity

The investigation involved:

- Reviewing endpoint telemetry.
- Analyzing PowerShell process execution.
- Correlating network connections and DNS activity.
- Tracking process activity using Sysmon Process GUIDs.
- Reconstructing an incident timeline.
- Documenting findings and incident disposition.

**Disposition:** True positive — authorized benign simulation.

**Status:** Closed.

## Security Hardening

The following security controls were implemented and validated:

- Linux firewall configuration using UFW.
- Restricted network access to Splunk services.
- Dedicated Splunk service account.
- Windows event log access permissions.
- NTP synchronization across lab systems.
- Private Certificate Authority.
- RSA 3072-bit certificates.
- TLS 1.2 and TLS 1.3 validation.
- Encrypted Universal Forwarder communication.
- Certificate and hostname verification for log forwarding.
- HTTPS access to Splunk Web.
- Rejection of untrusted certificates.
- Rejection of invalid certificate identities.
- Removal of the legacy plaintext log receiver.

### Secure Communication Results

| Security Control | Result |
|---|---|
| Encrypted Log Forwarding | Validated |
| HTTPS Web Access | Validated |
| Certificate Chain Verification | Passed |
| Certificate Identity Verification | Passed |
| Untrusted CA Rejection | Passed |
| Legacy Port 9997 | Disabled |
| Post-Hardening Log Ingestion | Successful |

The final controlled ingestion test recorded a latency of 746 milliseconds for a single event.

## Skills Demonstrated

- Security Operations
- SIEM Administration
- Detection Engineering
- Windows Event Log Analysis
- Endpoint Security Monitoring
- Incident Investigation
- Threat Hunting Fundamentals
- Linux Administration
- Network Security
- Public Key Infrastructure (PKI)
- Security Control Validation
- Technical Troubleshooting
- Technical Documentation

## Limitations and Future Improvements

- Expand monitoring to include Domain Controller security events.
- Integrate domain-joined endpoints.
- Improve detection accuracy and reduce false positives.
- Expand threat detection coverage.
- Harden remaining internal Splunk certificate configurations.
- Review internal HTTPS verification and shared secret settings.
- Implement additional incident response scenarios.

## Project Status

Technical implementation completed within the defined lab scope.

Portfolio documentation and evidence organization are in progress.

## Disclaimer

This project was developed exclusively for cybersecurity education, professional development, and defensive security research.

All simulations were conducted within an authorized virtual lab environment.

## Author

**Carlos Jimenez Joaquin**

Master of Science in Cybersecurity and Privacy

IT Infrastructure | Security Operations | Cybersecurity
