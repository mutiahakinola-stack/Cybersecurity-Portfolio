 Ubuntu Server Hardening & Access Control Lab

Hands-on Linux administration and system hardening lab built on an isolated Ubuntu Server virtual machine (Oracle VirtualBox NAT) to enforce defense-in-depth access controls, host-level firewalling, automated intrusion prevention, and system auditing.

## Architecture & Environment
- **Hypervisor:** Oracle VirtualBox (Isolated NAT Network with Host Port Forwarding)
- **Operating System:** Ubuntu Server LTS (`7.0.0-44-generic` kernel)
- **Access Model:** Encrypted SSH over loopback bridge (`127.0.0.1` → `10.0.2.15:22`)

## Security Controls Implemented

### 1. Cryptographic SSH Authentication (`ed25519`)
- Replaced password-based remote logins with asymmetric `ed25519` key-pair authentication.
- Enforced strict directory and key permissions (`chmod 700 ~/.ssh` and `chmod 600 ~/.ssh/authorized_keys`).
- Deployed modular drop-in hardening configuration (`/etc/ssh/sshd_config.d/01-hardening.conf`):
  ```text
  PubkeyAuthentication yes
  PasswordAuthentication no
  KbdInteractiveAuthentication no

1. Validated syntax with sudo sshd -t, reloaded ssh.service, and audited active memory parameters via sudo sshd -T.

2. Host-Based Firewall (UFW)
Configured Uncomplicated Firewall (ufw) with a default-deny incoming and default-allow outgoing policy.

Explicitly allowed port 22/tcp prior to activation to maintain uninterrupted administrative access.

3. Automated Intrusion Prevention (Fail2Ban + nftables)
Configured /etc/fail2ban/jail.local monitoring sshd via backend = systemd (maxretry = 5, bantime = 1h).

Verified live kernel-level packet filtering by testing simulated IP bans and auditing active nftables drop rules (sudo nft list ruleset).
4. Patch Management, Privilege Auditing & Log Forensics
Verified daily automated security updates via unattended-upgrades and patched the Linux kernel to 7.0.0-44-generic.

Audited listening network sockets (sudo ss -tulnp) to confirm only SSH (:22) is exposed externally while local DNS (127.0.0.53:53) remains bound to loopback.

Inspected authentication events and session lifecycle logs via journalctl -u ssh (systemd journal).

Audited /etc/passwd (confirming root as sole UID 0 account) and /etc/shadow permissions (640, root:shadow).
