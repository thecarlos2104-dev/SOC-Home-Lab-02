
# Incident Investigation Report

## INC-2026-001 — Suspicious PowerShell and Network Activity

## 1. Incident Summary

| Field | Details |
|---|---|
| Incident ID | INC-2026-001 |
| Incident Date | December 1, 2026 |
| Severity | Medium |
| Affected Endpoint | W11 |
| Source IP | 192.168.10.60 |
| Destination IP | 192.168.10.100 |
| Destination Port | 8888 |
| Investigation Platform | Splunk Enterprise |
| Data Source | Sysmon |
| Classification | Authorized Security Simulation |
| Disposition | True Positive - Benign Activity |
| Status | Closed |

## 2. Executive Summary

A controlled security investigation was conducted following
the identification of PowerShell process activity, an outbound
network connection, and suspicious DNS activity within an
authorized SOC home lab.

Using Splunk Enterprise and Sysmon telemetry, six events
associated with the same PowerShell process were correlated
to reconstruct the observed activity.

The investigation determined that the activity was part of
an authorized security simulation. No evidence of malicious
payload execution or data exfiltration was identified within
the reviewed event scope.

## 3. Investigation Objectives

- Identify the process responsible for the observed activity.
- Review the associated user account and endpoint.
- Correlate process, network, and DNS telemetry.
- Reconstruct the incident timeline.
- Evaluate potential security implications.
- Determine the appropriate incident disposition.

## 4. Data Sources

| Source | Event ID | Description |
|---|---|---|
| Sysmon | 1 | Process Creation |
| Sysmon | 3 | Network Connection |
| Sysmon | 22 | DNS Query |

## 5. Investigation Methodology

The investigation was performed using Splunk Search &
Reporting and the SOC Security Operations Dashboard.

Sysmon ProcessGuid was used as the primary correlation
identifier to associate process creation, network
connections, and DNS queries with the same process instance.

## 6. Incident Timeline

All timestamps are presented in UTC.

| Timestamp | Event ID | Observed Activity |
|---|---|---|
| 03:00:08.067 | 1 | PowerShell process created |
| 03:19:41.143 | 3 | Connection to 192.168.10.100:8888 |
| 03:29:15.196 | 22 | DNS query for splunk.com |
| 03:29:15.196 | 22 | DNS query for microsoft.com |
| 03:29:15.196 | 22 | DNS query for google.com |
| 03:29:32.690 | 22 | DNS query for soc-test-c2.invalid |

Total correlated events: 6

Observed activity duration: 29 minutes and 24.623 seconds.

## 7. Indicators and Observables

| Type | Value | Context |
|---|---|---|
| Process | powershell.exe | Windows PowerShell |
| Source IP | 192.168.10.60 | Monitored endpoint |
| Destination IP | 192.168.10.100 | Authorized lab server |
| Destination Port | 8888 | Controlled network test |
| Domain | soc-test-c2.invalid | Simulated DNS indicator |

These observables are specific to the controlled lab
environment and are not confirmed malicious indicators.

## 8. MITRE ATT&CK Mapping

| Technique | ID | Context |
|---|---|---|
| PowerShell | T1059.001 | PowerShell execution |
| Non-Standard Port | T1571 | Port-based detection hypothesis |

The technique mappings represent detection use cases.
They do not establish malicious intent or successful
command-and-control activity.

## 9. Investigation Findings

- Six events were correlated using the same ProcessGuid.
- The PowerShell process originated from the W11 endpoint.
- An outbound connection was observed on TCP port 8888.
- The process generated multiple DNS queries.
- The controlled test domain was identified successfully.
- The outbound network connection occurred before the
  simulated DNS indicator was observed.
- No causal relationship between the DNS indicator and
  the earlier network connection was established.

## 10. Incident Response Decision

The activity was confirmed to be an authorized simulation.

Production-style containment actions were not required.

The incident was classified as a true positive for the
tested detection behavior, with a benign final disposition.

## 11. Recommendations

- Expand endpoint and Active Directory telemetry coverage.
- Improve executable name matching.
- Tune detection rules to reduce false positives.
- Establish normal PowerShell and network activity baselines.
- Expand process correlation and investigation capabilities.
- Document and validate additional incident scenarios.

## 12. Lessons Learned

This investigation demonstrated the importance of:

- Centralized security event collection.
- Accurate time synchronization.
- Process-level event correlation.
- Distinguishing suspicious behavior from confirmed threats.
- Evidence-based incident classification.
- Clear incident response documentation.

## 13. Final Disposition

Incident status: Closed.

Root cause: Authorized security testing within an isolated
virtual lab.

Confirmed compromise: None identified within the reviewed
evidence.

Investigation outcome: Successful correlation and
documentation of controlled security activity.

## Disclaimer

This investigation was performed exclusively within an
authorized cybersecurity home lab for educational and
professional development purposes.

## Supporting Evidence

- [Incident Timeline CSV](INC-2026-001-Timeline.csv)
- [SOC Dashboard](../dashboards/README.md)

### Correlated Security Events

![Incident Correlation](../dashboards/04-event-correlation.webp)

The investigation correlated six historical Sysmon events
associated with the same PowerShell ProcessGuid.

The timeline was independently retrieved again from Splunk
to verify the original investigation findings.

