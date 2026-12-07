
# Detection Engineering

## Overview

This directory contains four custom Splunk SPL detections developed
and tested in an authorized SOC home lab environment.

The detections use Windows Security Event Logs and Sysmon telemetry
to identify potentially suspicious endpoint activity.

## Detection Inventory

| ID | Detection | Event ID | MITRE ATT&CK |
|---|---|---|---|
| SOC-001 | Multiple Failed Logon Attempts | 4625 | T1110 |
| SOC-002 | Suspicious PowerShell Execution | 1 | T1059.001 |
| SOC-003 | Suspicious Network Connection | 3 | T1571 |
| SOC-004 | Suspicious DNS Query | 22 | IOC-based |

## Detection Logic

### SOC-001 - Multiple Failed Logon Attempts

Identifies five or more failed authentication attempts associated
with the same host and username within a five-minute window.

### SOC-002 - Suspicious PowerShell Execution

Monitors PowerShell process creation for potentially suspicious
command-line arguments, including:

- EncodedCommand
- ExecutionPolicy Bypass
- WindowStyle Hidden
- FromBase64String
- Invoke-Expression

### SOC-003 - Suspicious Network Connection

Identifies outbound PowerShell connections to selected destination
ports: 4444, 5555, 8080, and 8888.

### SOC-004 - Suspicious DNS Query

Detects requests for the controlled test domain
soc-test-c2.invalid.

This rule demonstrates indicator-based DNS detection without
contacting actual malicious infrastructure.

## Alert Configuration

| Detection | Schedule | Search Window | Severity | Throttle |
|---|---|---|---|---|
| SOC-001 | Every minute | 5 minutes | Medium | 5 seconds |
| SOC-002 | Every minute | 5 minutes | Medium | 5 minutes |
| SOC-003 | Every minute | 5 minutes | Medium | 5 minutes |
| SOC-004 | Not confirmed | Not confirmed | Medium in SPL | Not confirmed |

## Validation

Detection logic was tested using controlled authentication
failures, benign PowerShell execution, authorized local network
connections, and simulated DNS indicators.

## Known Limitations

- Detections are designed for the current lab environment.
- Suspicious command-line arguments may have legitimate uses.
- Selected destination ports do not independently prove malicious
  activity or command-and-control communication.
- PowerShell suffix matching may include other executables
  ending in powershell.exe.
- SOC-004 detects a specific test domain rather than general
  malicious DNS behavior.
- SOC-004 scheduling requires additional verification.
- Additional baselining and false-positive tuning are recommended.

## Future Improvements

- Exact executable name matching.
- Detection threshold optimization.
- Active Directory security event integration.
- Expanded endpoint monitoring.
- Risk-based alert prioritization.
- Automated detection validation.
