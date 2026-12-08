
# Security Hardening

## Overview

This phase focused on reducing the attack surface of the
SOC environment, securing communications, improving time
synchronization, and validating implemented security controls.

## 1. Linux Firewall Hardening

UFW was configured to restrict inbound access to authorized
lab systems while maintaining required SOC functionality.

- Default inbound policy: Deny
- Default outbound policy: Allow
- Firewall logging: Enabled
- SSH access restricted to the authorized endpoint.
- Splunk services restricted to authorized lab systems.

[Detailed Firewall Configuration](firewall-rules.md)

## 2. Service Account Security

- Splunk Enterprise runs under a dedicated splunk account.
- Universal Forwarder uses NT SERVICE\SplunkForwarder.
- Event Log Readers permissions were configured to allow
  access to required Windows event sources.
- Sysmon operates under its required LocalSystem account.
- Certificate private keys are protected by restrictive
  filesystem permissions.

## 3. Time Synchronization

Time synchronization was configured and validated across
the lab environment to improve event correlation accuracy.

| System | Synchronization Method |
|---|---|
| Ubuntu Server | Chrony / NTP |
| Active Directory Server | Windows Time / External NTP |
| Windows 11 | Windows Time |
| Physical Host | Windows Time |

Clock drift was investigated and reduced through
synchronization of the endpoint and physical host.

## 4. Private PKI Infrastructure

A private Certificate Authority was created using OpenSSL.

| Component | Configuration |
|---|---|
| Root CA | SOC Lab Root CA |
| Key Algorithm | RSA 3072-bit |
| Signature Algorithm | SHA-256 |
| Root CA Validity | 10 years |
| Server Certificate Validity | 1 year |
| Server Identity | splunk.corp.local |
| Root CA Private Key | Password-protected |
| Server Private Key Permissions | 600 |

The Root CA was used to issue certificates for secure
Splunk communications.

Private keys, credentials, and sensitive cryptographic
material are intentionally excluded from this repository.

## 5. Encrypted Log Forwarding

The original plaintext receiver on TCP port 9997 was
replaced with an encrypted receiver on TCP port 9998.

Security controls:

- TLS 1.2 and TLS 1.3.
- Custom CA-signed server certificate.
- Certificate chain verification.
- Server hostname verification.
- Rejection of invalid certificate identities.
- Rejection of untrusted Certificate Authorities.
- Legacy plaintext receiver disabled.

The implementation uses server certificate authentication.
Mutual TLS was not implemented.

## 6. Splunk Web HTTPS

Splunk Web was migrated from HTTP to HTTPS on TCP port 8000.

The private Root CA was imported into the Windows 11
current-user trusted root certificate store.

HTTPS validation confirmed:

- TLS 1.3 negotiation.
- AES-256-GCM encryption.
- Successful certificate verification.
- Successful hostname verification.
- Successful browser access.
- Continued log ingestion following the service restart.

## 7. Security Control Testing

| Test | Result |
|---|---|
| TLS 1.2 Handshake | Passed |
| TLS 1.3 Handshake | Passed |
| Certificate Chain Verification | Passed |
| Server Identity Verification | Passed |
| Invalid Certificate Identity Rejection | Passed |
| Untrusted CA Rejection | Passed |
| Trusted CA Recovery | Passed |
| Legacy TCP 9997 Connectivity | Blocked |
| Secure TCP 9998 Connectivity | Passed |
| Splunk Web HTTPS | Passed |
| Post-Hardening Event Ingestion | Passed |

## 8. Observed Ingestion Latency

| Validation Test | Observed Latency |
|---|---|
| Initial TLS Validation | 22.982 seconds |
| TLS-Only Validation | 4.786 seconds |
| Post-HTTPS Validation | 0.746 seconds |

These measurements represent individual controlled
validation events, not a formal performance benchmark.

They demonstrate successful log delivery after the
security configuration changes.

## 9. Before and After

| Security Control | Before | After |
|---|---|---|
| Log Forwarding | Plain TCP | TLS |
| Receiver Port | 9997 | 9998 |
| Splunk Web | HTTP | HTTPS |
| Forwarding Certificate | No TLS certificate | Custom CA-signed |
| Forwarding Certificate Verification | Not configured | Enabled |
| Firewall | Inactive | Active |
| Time Synchronization | Inconsistent | Configured and validated |
| Negative Certificate Testing | Not performed | Passed |

## 10. Remaining Security Improvements

The following controls were identified during the
internal security assessment but were not fully remediated:

- Internal Splunk management certificate replacement.
- Internal certificate and hostname verification.
- Embedded Python HTTPS certificate verification.
- Shared secret hardening.
- Windows Firewall effective policy review.
- Mutual TLS implementation.

A separate management certificate was generated and
validated but was not confirmed as deployed.

These improvements remain outside the completed
hardening scope of this project.

## 11. Skills Demonstrated

- Linux Security Administration
- Network Access Control
- Public Key Infrastructure
- X.509 Certificate Management
- TLS Configuration and Troubleshooting
- Certificate Trust Validation
- Security Baseline Assessment
- Positive and Negative Security Testing
- Log Transport Security
- Security Control Documentation

## Conclusion

The implemented controls reduced network exposure and
secured the primary log forwarding and web access channels
while preserving SOC functionality.

The environment remains a controlled educational lab
rather than a fully hardened production deployment.


## Security Validation Evidence

### 1. Automated Detection Rules

![Detection Rules](01-automated-detection-rules.webp)

### 2. NTP Synchronization

![NTP Synchronization](02-ntp-synchronization.webp)

### 3. Private Root CA Validation

![Root CA](03-root-ca-validation.webp)

### 4. Server Certificate Validation

![Server Certificate](04-server-certificate-validation.png)

### 5. Invalid Certificate Identity Rejection

![Identity Rejection](05-invalid-certificate-rejection.png)

### 6. Untrusted CA Rejection

![Untrusted CA](06-untrusted-ca-rejection.png)

### 7. Trusted CA Recovery

![TLS Recovery](07-trusted-ca-recovery.webp)

### 8. Encrypted Log Ingestion

![Encrypted Log Ingestion](08-encrypted-log-ingestion.webp)

