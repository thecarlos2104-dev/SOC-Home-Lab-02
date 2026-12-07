
# SOC Security Operations Dashboard

## Overview

This dashboard was developed using Splunk Dashboard Studio
to provide centralized visibility into endpoint security events,
authentication failures, suspicious process execution,
network activity, and DNS queries.

## Dashboard Components

| Panel | Visualization | Purpose |
|---|---|---|
| Total Endpoint Events | KPI | Monitor collected endpoint events |
| Total Sysmon Events | KPI | Monitor Sysmon telemetry volume |
| Monitored Endpoints | KPI | Track endpoint visibility |
| Sysmon Endpoint Activity | Bar Chart | Analyze activity by event type |
| Failed Logon Attempts Over Time | Line Chart | Identify authentication trends |
| Top 10 Destination Ports | Bar Chart | Analyze network activity |
| Top 10 DNS Queries | Bar Chart | Monitor DNS activity |
| Suspicious PowerShell Execution | Table | Identify suspicious command lines |
| Suspicious Network Connections | Table | Investigate selected outbound connections |
| Failed DNS Queries | Table | Analyze NXDOMAIN activity |
| Correlated Security Events | Table | Correlate endpoint activity |

## Technical Implementation

- Splunk Dashboard Studio
- 11 visualizations
- 11 SPL data sources
- Global time range filtering
- Custom XML field extraction
- Windows Security Event Logs
- Sysmon endpoint telemetry
- ProcessGuid-based event correlation
- Dark-themed SOC monitoring interface

## Incident Investigation

The dashboard supports the correlation of Sysmon process
creation, network connections, and DNS queries through
the ProcessGuid field.

This capability was used during the investigation of
INC-2026-001, a controlled PowerShell and network
activity simulation.

## Dashboard Source

The JSON source file is available in this directory:

[soc-security-operations.json](soc-security-operations.json)

## Deployment

1. Open Splunk Dashboard Studio.
2. Create a new dashboard.
3. Open the source code editor.
4. Paste the provided JSON configuration.
5. Save the dashboard.
6. Verify that the required event sources are available.

## Requirements

- Splunk Enterprise
- Windows Security Event Logs
- Sysmon Operational Logs
- Index: main
- Monitored host: W11

## Known Limitations

- The dashboard is designed for the current lab environment.
- Domain Controller telemetry is not yet integrated.
- Suspicious activity does not necessarily indicate compromise.
- PowerShell executable matching requires further tuning.
- Production deployment requires additional baselining
  and performance testing.
