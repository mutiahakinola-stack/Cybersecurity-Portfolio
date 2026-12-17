## Patch Management, Privilege Auditing & Log Forensics (Continued)
- Configured automated security updates via `unattended-upgrades` and verified kernel version (`uname -r`) running in memory (`7.0.0-44-generic`).
- Audited user accounts, privileges, and listening sockets (`ss`, `id`, `/etc/passwd`) and inspected authentication/service activity using `journalctl` and `nft list ruleset`.

##Phase 5: Kernel Hardening (`sysctl`), AppArmor & AIDE File-Integrity Monitoring

##Kernel Parameter Hardening (`sysctl`)
- Applied hardened kernel network and system parameters via `/etc/sysctl.d/` drop-in configuration and reloaded active runtime values with `sudo sysctl --system`.
- Focused on reducing network attack surface (such as restricting IP forwarding when not routing, ignoring bogus ICMP error responses, and tightening reverse-path filtering / SYN flood protections).

##Mandatory Access Control (`AppArmor`)
- Verified AppArmor status and enforced profiles (`aa-status` / `apparmor_status`) so confined daemons and services operate within explicit capability and file-access boundaries even if a process is compromised.

##File-Integrity Monitoring (`AIDE`)
- Initialized the AIDE baseline database (`aideinit`) and moved/verified the reference database so unexpected additions, modifications, or permission changes to critical system files can be detected and audited.

##Verification & Snapshot Hygiene
- Verified active configurations after reload/reboot and saved a clean VM snapshot outside active testing so the baseline state remains reproducible.
