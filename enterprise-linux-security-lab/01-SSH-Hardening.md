
# Phase 1: SSH Security Hardening

## Overview

**Date completed:** December 23, 2026

**Environment:** Ubuntu Server, Oracle VirtualBox, Windows host

**Status:** Implemented and validated

## Security Objective

Secure remote administrative access to a Linux server
by enforcing SSH key-based authentication, disabling
password-based authentication, and restricting direct
root access.

## Security Risks Addressed

- Password brute-force attacks against SSH
- Unauthorized remote access
- Direct remote access to the root account
- Administrative lockout during configuration changes

## Implementation

Configured VirtualBox NAT port forwarding to allow
SSH access from the Windows host through port 2224,
forwarded to port 22 on the Ubuntu server.

Configured SSH public-key authentication while retaining
the private key on the Windows host.

Created an SSH configuration drop-in file:

`/etc/ssh/sshd_config.d/01-hardening.conf`

Applied the following authentication settings:

```text
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
```

Configured the SSH server to prohibit direct root login:

```text
PermitRootLogin no
```

Validated the SSH configuration syntax and reloaded
the SSH service to apply configuration changes.

## Security Control Validation

| Test | Result |
|---|---|
| SSH configuration syntax check | Passed |
| SSH login using key-based authentication | Successful |
| SSH connection with public-key authentication disabled on the client | Rejected |
| Effective PermitRootLogin configuration | no |
| Administrative SSH access after hardening | Successful |
| VirtualBox recovery snapshot | Created |

The rejected non-key connection returned:

```text
Permission denied (publickey).
```

The effective root login setting was verified using:

```bash
sudo sshd -T | grep permitrootlogin
```

Output:

```text
permitrootlogin no
```

## Troubleshooting and Lessons Learned

During implementation, I encountered difficulties
with SSH configuration directives, terminal text
editors, and service management commands.

Through research and troubleshooting, I developed
a better understanding of:

- The difference between the SSH client and SSH daemon.
- The difference between commented and active
  configuration directives.
- Configuration syntax validation before applying changes.
- Verifying effective configuration rather than assuming
  that editing a file has applied a security control.
- Testing legitimate access after security changes.

## Recovery and Change Management

Created a VirtualBox snapshot named:

`Phase1-SSH-Hardened-Verified`

This provides a recovery point for subsequent
security hardening activities.

## Validation Limitations

The effective root login restriction was confirmed
through the SSH daemon configuration. A separate
post-change root login rejection test has not yet
been documented.

## Skills Demonstrated

- Linux security administration
- OpenSSH configuration
- Public-key authentication
- Access control
- VirtualBox networking
- Security control validation
- Technical troubleshooting
- Change management


## Supporting Evidence

[View SSH hardening screenshots and validation results](evidence/ssh/README.md)

