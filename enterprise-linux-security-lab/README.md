
# Enterprise Linux Security Hardening Lab

## Project Overview

This project is an ongoing, independent cybersecurity
competency assessment designed to develop practical skills
in Linux infrastructure security, security monitoring,
and security control validation.

Unlike my earlier guided Linux administration project,
this assessment is driven by simulated enterprise business
requirements, independent research, implementation,
troubleshooting, and evidence-based verification.

## Lab Environment

- Operating system: Ubuntu Server
- Hypervisor: Oracle VirtualBox
- Host operating system: Windows
- Networking: NAT with SSH port forwarding
- Remote administration: OpenSSH and Windows Terminal
- Security tools: UFW, Fail2Ban, systemd journal

## Project Objectives

- Implement secure remote administration.
- Restrict unauthorized network traffic.
- Detect suspicious SSH authentication activity.
- Validate security controls through controlled testing.
- Investigate and interpret security event logs.
- Develop independent troubleshooting skills.

## Implementation Progress

| Security Control | Status |
| --- | --- |
| SSH Security Hardening | Completed |
| UFW Firewall Hardening | Completed |
| Fail2Ban Intrusion Prevention | In Progress |
| User and Privilege Management | Planned |
| Kernel Hardening | Planned |
| AppArmor | Planned |
| AIDE File Integrity Monitoring | Planned |
| Security Auditing and Documentation | Planned |

## Verified Results

### Phase 1: SSH Security Hardening

- Implemented public-key authentication.
- Disabled password-based SSH authentication.
- Disabled direct root SSH login.
- Validated SSH configuration syntax.
- Verified successful authorized authentication and
  rejection of non-key authentication.

### Phase 2: Firewall Hardening

- Implemented a default-deny incoming traffic policy.
- Maintained legitimate outgoing traffic and SSH access.
- Enabled firewall logging.
- Generated controlled unauthorized network traffic.
- Confirmed blocked connections through kernel logs.
- Verified firewall configuration persistence.

### Phase 3: Fail2Ban

- Installed and enabled Fail2Ban.
- Configured an active SSH protection jail.
- Verified effective retry and ban settings.
- Automated detection and ban enforcement testing
  is currently in progress.

## Learning Approach

I use technical documentation and AI-assisted research
to support troubleshooting while independently
implementing security requirements and verifying
configuration changes against actual system behavior.

## Project Status

Ongoing — December 2026.

All testing is conducted within my own authorized
virtual laboratory environment.

