
# Linux Firewall Hardening

## Objective

Reduce the attack surface of the Splunk Enterprise server by restricting inbound network access to authorized lab systems.

## Environment

- Operating System: Ubuntu Server
- Firewall: Uncomplicated Firewall (UFW)
- Server IP: 192.168.10.100
- Lab Network: 192.168.10.0/24

## Default Firewall Policies

| Direction | Policy |
|---|---|
| Incoming | Deny |
| Outgoing | Allow |
| Routed | Disabled |

Firewall logging: Enabled (Low)

## Authorized Inbound Connections

| Port | Protocol | Source | Purpose |
|---|---|---|---|
| 22 | TCP | 192.168.10.60 | SSH Administration |
| 8000 | TCP | 192.168.10.0/24 | Splunk Web HTTPS |
| 8089 | TCP | 192.168.10.60 | Splunk Management API |
| 9998 | TCP | 192.168.10.60 | Encrypted Log Forwarding |

## Implementation Commands

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.10.60 to any port 22 proto tcp
sudo ufw allow from 192.168.10.0/24 to any port 8000 proto tcp
sudo ufw allow from 192.168.10.60 to any port 8089 proto tcp
sudo ufw allow from 192.168.10.60 to any port 9998 proto tcp
sudo ufw logging low
sudo ufw enable
```

## Verification

```bash
sudo ufw status verbose
sudo ss -tulnp
```

## Security Validation Results

- UFW firewall enabled.
- Default inbound traffic denied.
- SSH access restricted to the authorized Windows endpoint.
- Splunk Web access restricted to the lab subnet.
- Management API access restricted.
- Legacy plaintext receiver on TCP 9997 disabled.
- Secure log forwarding on TCP 9998 validated.
- Successful log ingestion after firewall and TLS hardening.

## Limitations

- Management API certificate hardening remains a future improvement.
- Firewall rules are specific to the isolated lab environment.
- Additional network segmentation may be implemented in future labs.

## Conclusion

The firewall configuration reduces unnecessary network exposure while preserving the operational functionality of the SOC environment.
