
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

## Dashboard Screenshots

### 1. SOC Overview

Centralized security monitoring displaying 7,745 endpoint
events, 6,797 Sysmon events, and one monitored endpoint
during the selected 24-hour period.

![SOC Overview](01-soc-overview.webp)

### 2. Network and DNS Monitoring

Network traffic analysis, destination port distribution,
and frequently queried DNS domains.

![Network and DNS Monitoring](02-network-dns-monitoring.webp)

### 3. Threat Detection

Controlled detection of suspicious PowerShell execution
and outbound connections to selected destination ports.

![Threat Detection](03-threat-detection.webp)

### 4. Security Event Correlation

Correlation of process creation, network connections,
and DNS queries using Sysmon ProcessGuid.

The controlled investigation correlated six events
associated with the same PowerShell process.

![Security Event Correlation](04-event-correlation.webp)

## Observed Results

| Metric | Observed Value |
|---|---|
| Total Endpoint Events | 7,745 |
| Total Sysmon Events | 6,797 |
| Monitored Endpoints | 1 |
| Dashboard Panels | 11 |
| Correlated Incident Events | 6 |

These screenshots represent historical lab activity
captured during controlled testing on December 1, 2026.

TCP port 9997 appears in historical network telemetry
because the screenshots were captured before the
migration to encrypted forwarding on TCP port 9998.
