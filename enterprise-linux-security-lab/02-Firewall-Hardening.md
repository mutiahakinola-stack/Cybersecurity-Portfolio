
# Phase 2: Network Security Hardening (UFW)

## Overview

**Date completed:** December 28, 2026

**Environment:** Ubuntu Server, Oracle VirtualBox, Windows host

**Security tool:** Uncomplicated Firewall (UFW)

**Status:** Implemented and validated

## Security Objective

Reduce the server's network attack surface by
implementing a default-deny inbound firewall policy,
restricting unnecessary network access, preserving
authorized SSH connectivity, and monitoring blocked traffic.

## Security Risks Addressed

- Unauthorized network connections
- Exposure of unnecessary network services
- Reconnaissance and port probing
- Insufficient visibility into blocked network traffic
- Administrative lockout during firewall configuration

## 1. Baseline Security Assessment

Before implementing the firewall, I checked its
initial status using:

```bash
sudo ufw status
```

The firewall was initially inactive.

I inspected listening network sockets and associated
processes using:

```bash
sudo ss -tunlp
```

I identified SSH listening on TCP port 22 and
examined other local network services.

## 2. Firewall Implementation

Before enabling the firewall, I explicitly permitted
SSH traffic to prevent administrative lockout.

```bash
sudo ufw allow 22/tcp
sudo ufw enable
```

I configured and verified the following firewall policy:

- Incoming traffic: Deny by default
- Outgoing traffic: Allow by default
- Routed traffic: Disabled
- Logging: Enabled (low)
- Authorized inbound service: SSH (TCP port 22)

The SSH allow rule was present for both IPv4 and IPv6.

I verified the active firewall configuration using:

```bash
sudo ufw status verbose
```

## 3. Controlled Network Security Testing

To validate firewall enforcement, I configured a
temporary VirtualBox NAT port-forwarding rule for
TCP port 21, which was not permitted by the firewall.

| Test | Windows Host Port | Ubuntu Guest Port |
|---|---|---|
| Authorized SSH | 2224 | 22 |
| Blocked test traffic | 2226 | 21 |

The test was conducted within my personal virtual
lab environment.

The objective was to confirm that unauthorized
traffic was blocked while legitimate SSH access
remained available.

## 4. Firewall Log Monitoring and Analysis

I monitored kernel firewall events in real time using:

```bash
sudo journalctl -kf | grep --line-buffered "UFW BLOCK"
```

The system recorded multiple blocked TCP packets
during the controlled test.

Observed log fields included:

| Log Field | Observed Value |
|---|---|
| Action | UFW BLOCK |
| Source IP | 10.0.2.2 |
| Destination IP | 10.0.2.15 |
| Destination port | 21 |
| Protocol | TCP |
| TCP flag | SYN |
| Incoming interface | enp0s3 |

These events confirmed that the firewall blocked
the test connection attempts.

The source address reflected the VirtualBox NAT
network rather than an external attacker.

## 5. Security Control Validation

| Validation Test | Result |
|---|---|
| Initial firewall status inspected | Passed |
| Listening network sockets identified | Passed |
| UFW activated | Passed |
| Default-deny incoming policy | Verified |
| Default-allow outgoing policy | Verified |
| SSH access permitted | Verified |
| Unauthorized TCP test traffic blocked | Verified |
| Firewall event logging | Verified |
| Successful SSH login after hardening | Passed |

## 6. Troubleshooting and Lessons Learned

During implementation, I encountered challenges
with platform-specific networking commands,
VirtualBox NAT port forwarding, and locating
firewall logs.

Through troubleshooting, I learned:

- The difference between Windows and Linux
  networking commands.
- The difference between host and guest ports
  in a virtualized environment.
- The importance of permitting administrative
  access before enabling a firewall.
- How to inspect listening sockets using ss.
- How to monitor and interpret kernel firewall
  events using journalctl.
- Why configuration verification alone is not
  sufficient to prove firewall enforcement.

## 7. Validation Limitations

Firewall enforcement was tested using controlled
TCP traffic targeting port 21 within the lab.

The observed events represent simulated blocked
connections, not a real-world security incident.

Removal of the temporary NAT testing rule has
not yet been documented.

## 8. Skills Demonstrated

- Linux host-based firewall administration
- Network security hardening
- TCP/IP fundamentals
- Network socket enumeration
- Firewall rule management
- VirtualBox NAT networking
- Security log monitoring and analysis
- Security control validation
- Technical troubleshooting

## Supporting Evidence

[View firewall configuration, testing and log analysis screenshots](evidence/firewall/README.md)
