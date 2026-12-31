
# Phase 3: Automated Intrusion Prevention (Fail2Ban)

## Overview

**Implementation date:** December 31, 2026

**Environment:** Ubuntu Server, Oracle VirtualBox, Windows host

**Security tool:** Fail2Ban

**Status:** Implemented and configuration verified.
Automated ban enforcement testing pending.

## Security Objective

Implement an automated intrusion prevention control
that monitors SSH authentication events and temporarily
bans source IP addresses that exceed the configured
authentication failure threshold.

## Security Risks Addressed

- Repeated SSH authentication attempts
- Automated credential attacks
- Unauthorized remote access
- Insufficient monitoring of authentication failures
- Administrative overhead associated with manual blocking

## 1. Installation and Service Management

Installed Fail2Ban and verified that the service
was active and enabled to start automatically.

Service status was inspected using:

```bash
sudo systemctl status fail2ban
```

The service reported:

```text
Loaded: enabled
Active: active (running)
```

## 2. SSH Jail Configuration

Created and customized the local Fail2Ban
configuration file:

`/etc/fail2ban/jail.local`

Verified that the SSH jail was active and that
Fail2Ban monitored SSH authentication events
through the systemd journal.

The following effective policy values were confirmed:

| Setting | Value | Purpose |
|---|---|---|
| Jail | sshd | Monitor SSH authentication events |
| maxretry | 5 | Authentication failure threshold |
| findtime | 600 seconds | 10-minute detection window |
| bantime | 600 seconds | 10-minute temporary ban |

The intended policy is to temporarily ban a source
IP address when five qualifying authentication
failures are detected within ten minutes.

## 3. Configuration Troubleshooting

During configuration, Fail2Ban returned the error:

```text
File contains no section headers.
```

The error identified line 21 in:

`/etc/fail2ban/jail.local`

I investigated the configuration file, corrected
the formatting issue and successfully reloaded
Fail2Ban.

```bash
sudo fail2ban-client reload
sudo fail2ban-client -t
```

The subsequent configuration test returned:

```text
OK: configuration test is successful
```

## 4. Runtime Configuration Verification

Verified the active SSH jail using:

```bash
sudo fail2ban-client status
sudo fail2ban-client status sshd
```

Confirmed the effective security policy using:

```bash
sudo fail2ban-client get sshd maxretry
sudo fail2ban-client get sshd findtime
sudo fail2ban-client get sshd bantime
```

Observed values:

```text
maxretry: 5
findtime: 600
bantime: 600
```

The SSH jail displayed systemd journal matches
and authentication failure and ban counters.

## 5. Security Control Validation

| Validation Test | Result |
|---|---|
| Fail2Ban installation | Verified |
| Service active and enabled | Verified |
| SSH jail active | Verified |
| Systemd journal monitoring configured | Verified |
| Configuration syntax validation | Passed |
| Configuration reload | Successful |
| Authentication failure threshold | Verified |
| Detection window | Verified |
| Ban duration | Verified |
| Automatic IP ban enforcement | Pending |
| Automatic IP unban | Pending |

## 6. Testing Limitations

An initial connection test encountered VirtualBox
NAT port-forwarding issues.

A connection failure alone does not demonstrate
that Fail2Ban has detected an authentication
failure or enforced an IP ban.

Further controlled testing is required to verify
authentication failure detection, automatic
IP banning, firewall enforcement and unbanning.

Testing must be performed safely to avoid
blocking legitimate administrative access.

## 7. Lessons Learned

- The difference between installing a security
  service and verifying its operation.
- The purpose of Fail2Ban jails and filters.
- How authentication failure thresholds work.
- How to troubleshoot configuration syntax errors.
- How to verify effective runtime configuration.
- The importance of distinguishing network
  connection failures from authentication failures.
- Why successful configuration is not equivalent
  to successful security control enforcement.

## 8. Skills Demonstrated

- Linux security administration
- Automated intrusion prevention configuration
- SSH authentication monitoring
- Systemd service management
- Security policy configuration
- Configuration troubleshooting
- Security control verification
- Technical documentation

## Supporting Evidence


## Supporting Evidence

[View Fail2Ban configuration and validation screenshots](evidence/evidence/fail2ban/README.md)
