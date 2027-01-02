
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


## Additional Security Control Validation

**Validation date:** 2 January 2027

Following initial configuration, additional testing was conducted to verify Fail2Ban's detection, automated response and recovery capabilities.

### Runtime Policy Verification

| Parameter | Verified value |
|---|---|
| Service status | Active |
| Active jail | sshd |
| Monitoring backend | systemd |
| Maximum failures (maxretry) | 5 |
| Observation window (findtime) | 600 seconds |
| Ban duration (bantime) | 600 seconds |

The running configuration was verified using fail2ban-client.

### SSH Authentication Failure Detection

A controlled SSH connection was attempted using a non-existent user account while password authentication remained disabled.

The SSH journal recorded an invalid user authentication event originating from 10.0.2.2.

Fail2Ban subsequently recorded a matching detection event.

Correlation of both log sources confirmed that the SSH jail successfully recognised the authentication failure.

### Simulated Automatic Ban Testing

Repeated failure notifications were generated using the reserved documentation IP address 203.0.113.50.

| Event | Server time (UTC) |
|---|---|
| First simulated failure | 06:54:25 |
| Fifth simulated failure | 06:54:54 |
| Automatic ban | 06:54:55 |
| Automatic unban | 07:04:54 |

The observed ban duration was approximately 600 seconds, consistent with the configured policy.

### Live Intrusion Prevention Testing

During further testing, repeated invalid SSH authentication attempts from the Windows host triggered a ban against the VirtualBox NAT source address, 10.0.2.2.

Subsequent SSH connections were disrupted.

| Event | Server time (UTC) |
|---|---|
| First qualifying failure in sequence | 07:26:07 |
| Fifth qualifying failure | 07:26:28 |
| Automatic ban | 07:26:29 |
| Automatic unban | 07:36:28 |
| Successful SSH reconnection | 07:55:46 |

The observed ban duration was approximately 600 seconds.

### Administrative Recovery

Direct access through the VirtualBox console was established when the remote SSH session became unresponsive.

The Fail2Ban jail status and security logs were examined to investigate the disruption.

After the ban expired, authorised SSH access was successfully restored without disabling Fail2Ban, UFW or SSH key-based authentication.

### Final Validation Results

| Security requirement | Result |
|---|---|
| Active Fail2Ban service | Passed |
| Active SSH jail | Passed |
| Runtime policy verification | Passed |
| Authentication failure detection | Passed |
| Security log correlation | Passed |
| Simulated automatic banning | Passed |
| Live automatic banning | Passed |
| Automatic timed unbanning | Passed |
| Emergency console recovery | Passed |
| Authorised SSH reconnection | Passed |

### Troubleshooting and Lessons Learned

- Configuration verification alone does not establish security control effectiveness.
- Connection refusal differs from authentication failure.
- Simulated failures provide a safer method of testing ban thresholds.
- VirtualBox NAT can present multiple host connections through the same source IP.
- Repeated authentication failures may unintentionally block legitimate administrative access.
- Alternative console access is important for administrative recovery.
- Correlating SSH and Fail2Ban logs helps establish the sequence and cause of security events.

### Validation Limitations

Testing was performed exclusively within an authorised personal virtual laboratory.

The simulated failure test validated automated ban decisions and timed unbanning, rather than genuine network traffic from the reserved test address.

Live connection disruption, ban events and successful post-ban authentication were observed. However, the IP-specific firewall rule was not captured during an active ban.

These events represent controlled security testing, not an actual external cyberattack.

### Skills Demonstrated

- Host-based intrusion prevention
- SSH authentication monitoring
- Linux security log analysis
- Security event correlation
- Automated security response
- Security control validation
- Administrative access recovery
- Technical troubleshooting
- Evidence-based security documentation

**Assessment status: Completed.**

## Additional Supporting Evidence

[View Fail2Ban detection, automatic banning, unbanning and SSH recovery screenshots](evidence/evidence/fail2ban/README.md)

## Additional Validation — 2 January 2027

### 4. Runtime Policy Verification

![Runtime policy](image%2820270102-062519%29.jpg)

### 5. SSH Authentication Failure

![SSH failure](image%2820270102-064217%29.jpg)

### 6. Fail2Ban Detection

![Failure detection](image%2820270102-064913%29.jpg)

### 7. Simulated Automatic Ban and Unban

![Simulated ban](image%2820270102-070835%29.jpg)

### 8. Live SSH Connection Disruption

![SSH connection blocked](image%2820270102-073120%29.jpg)

### 10. Successful SSH Access Restoration

![SSH access restored](image%2820270102-075605%29.jpg)

