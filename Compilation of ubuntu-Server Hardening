# Ubuntu Server Hardening & Defense-in-Depth Lab

A hands-on Linux system hardening and security engineering lab built on **Ubuntu Server (Kernel 7.0.0-44-generic)** inside **VirtualBox**. This project implements layered host security controls—covering cryptographic SSH authentication, default-deny firewalling, automated intrusion prevention, log forensics, kernel parameter hardening, application confinement, and file-integrity monitoring.


## Architecture Overview

Traffic flows through a defense-in-depth pipeline before reaching any system service:

```text
[Windows Host (127.0.0.1:2222)]
       │  VirtualBox NAT Port Forwarding
       
[UFW / nftables Kernel Firewall] ── Drops all ports except 22/tcp
       │
       
[Fail2Ban (systemd backend)] ──── Bans IPs after 5 failed attempts (1h)
       │
       
[OpenSSH Daemon (Port 22)] ────── Enforces ed25519 key-only authentication
       │
       
[Hardened Linux Host] ─────────── sysctl kernel rules + AppArmor + AIDE FIM

Lab Environment

Guest OS: Ubuntu Server 26.04 LTS (7.0.0-44-generic)
Hypervisor: Oracle VirtualBox (NAT networking with 127.0.0.1:2222 -> 10.0.2.15:22 port forwarding)
Snapshot Strategy: Verified clean baselines saved after each phase (Phase4-Audited-Baseline, Phase5-Kernel-AppArmor-AIDE)

Implementation Phases
##Phase 1: Baseline Provisioning & SSH Cryptographic Hardening
Configured isolated VM networking via VirtualBox NAT port forwarding (2222 -> 22) to prevent unauthenticated LAN exposure.
Generated an ed25519 SSH key pair on the host machine and deployed the public key to ~/.ssh/authorized_keys with strict directory (700) and file (600) permissions.
Created /etc/ssh/sshd_config.d/01-hardening.conf to enforce key-only authentication:
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
PubkeyAuthentication yes
Verification: Validated active runtime configuration using sudo sshd -T (confirming config reload from disk into RAM) and verified passwordless key login from Windows Terminal.
##Phase 2: Network Perimeter Hardening (UFW)
Configured Uncomplicated Firewall (UFW) over the kernel's nftables packet filter with a default-deny ingress policy (deny incoming, allow outgoing).
Explicitly permitted SSH (22/tcp) prior to enabling the firewall to prevent administrative lockout.
Verification: Confirmed active ruleset with sudo ufw status verbose and audited listening sockets via sudo ss -tulnp to ensure only sshd (0.0.0.0:22) faces external interfaces while local DNS (127.0.0.53:53) remains bound to loopback.
##Phase 3: Automated Intrusion Prevention (Fail2Ban)
Deployed Fail2Ban with a local override file (/etc/fail2ban/jail.local) configured to monitor the systemd journal (backend = systemd).
Hardened the [sshd] jail with maxretry = 5 and bantime = 1h, integrated directly with nftables to drop malicious traffic at the kernel level.
Verification: Confirmed active jail status via sudo fail2ban-client status sshd.
##Phase 4: Security Auditing, Patch Management & Live Ban Testing
Log Forensics: Audited authentication events via journalctl -u ssh, confirming Accepted publickey sessions and automatic rejection of invalid usernames.
Patch & Account Integrity: Verified automated security patching via unattended-upgrades, confirmed root is the sole UID 0 account in /etc/passwd, and verified shadow password protections (/etc/shadow).
Live Kernel Ban Validation: Because VirtualBox NAT routes host traffic through a single gateway IP (10.0.2.2), tested enforcement safely using a reserved documentation IP (203.0.113.50):

sudo fail2ban-client set sshd banip 203.0.113.50
sudo nft list ruleset | grep -A 5 203.0.113.50
sudo fail2ban-client set sshd unbanip 203.0.113.50

##Phase 5: Kernel Hardening, Application Confinement & File Integrity Monitoring
Kernel Hardening (sysctl): Created /etc/sysctl.d/99-hardening.conf and applied rules into live memory via sudo sysctl --system:
Enabled strict reverse-path filtering (net.ipv4.conf.all.rp_filter = 1) and disabled source routing and ICMP redirects to prevent IP spoofing and routing manipulation.
Enabled SYN flood protection (net.ipv4.tcp_syncookies = 1).
Restricted non-root access to kernel logs (kernel.dmesg_restrict = 1) and kernel memory pointers (kernel.kptr_restrict = 2).
Application Confinement (AppArmor): Installed apparmor-utils and audited confinement state via sudo aa-status, verifying rsyslogd runs actively in enforce mode.
File Integrity Monitoring (AIDE): Installed AIDE, initialized a cryptographic baseline database (sudo aideinit -> /var/lib/aide/aide.db), and executed a live tampering test:
Created a test file (sudo touch /etc/aide-tamper-test) and ran sudo aide --config /etc/aide/aide.conf --check.
Confirmed AIDE detected Added entries: 1 (f++++++++++++++++: /etc/aide-tamper-test), then removed the test artifact to restore a clean baseline.

  Key Operational Takeaways
Disk vs. Runtime State: Editing configuration files (sshd_config.d, jail.local, sysctl.d) does not alter security posture until the service or kernel explicitly reloads the rules into memory.
Safe Testing Under NAT: Testing intrusion prevention behind hypervisor NAT requires reserved test IPs (203.0.113.0/24) rather than live failed logins from the host to avoid self-lockout.
Layered Defense: No single control is relied upon alone—even if an attacker bypasses network filtering, ed25519 keys, sysctl hardening, AppArmor confinement, and AIDE integrity alerts provide overlapping detection and containment.
