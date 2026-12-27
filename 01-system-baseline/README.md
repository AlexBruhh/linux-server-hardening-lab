# 01 – System Security Baseline

## 1. Objective

The purpose of this exercise is to perform an initial security assessment of my Ubuntu Server.

Before making any security changes, I wanted to understand the current state of the system, identify exposed network services, review running system services and check which user accounts have administrative privileges. This baseline will help me compare the system before and after hardening. I made no changes as part of this assessment.

## 2. Environment

| Component | Configuration |
|---|---|
| Operating System | Ubuntu Server |
| Hostname | monitoring |
| Access Method | SSH |
| Environment | Private Local Network |
| Server IP | 192.168.50.151 |
| Assessment Type | Initial Security Baseline |

## 3. System Information

I started by checking the operating system, hostname and Linux kernel version.

```bash
hostnamectl
cat /etc/os-release
uname -r
```

- Operating system: Ubuntu Server
- Ubuntu version: 26.04.01 LTS
- Kernel version: 7.0.0-56-generic
- Hostname: monitoring

## 4. Network Exposure Assessment

I checked which network ports were listening and which services were associated with them.

```bash
sudo ss -tulpn
```

- SSH is listening on TCP port 22 on all IPv4 and IPv6 interfaces.
- The local DNS resolver (`systemd-resolved`) listens on loopback addresses.
- Chrony listens locally on UDP port 323 for time synchronization.
- DHCP traffic is handled by `systemd-networkd` on the network interfaces.
- I found no unexpected listening services.

Although SSH listens on all network interfaces, incoming access is restricted by the UFW firewall rules.

## 5. Firewall Assessment

```bash
sudo ufw status verbose
```

| Setting | Value |
|---|---|
| Firewall Status | Active |
| Incoming Policy | Deny |
| Outgoing Policy | Allow |
| Routed Policy | Disabled |
| Logging | Enabled (Low) |

| Destination | Port | Protocol | Action | Source |
|---|---|---|---|---|
| 192.168.50.151 | 22 | TCP | ALLOW IN | 192.168.50.252 |

Only my personal machine (`192.168.50.252`) is allowed to reach SSH on the server. No other UFW allow rules were displayed.

## 6. Running Services Assessment

```bash
systemctl --type=service --state=running
```

I identified 23 running services.

| Service | Purpose | Assessment |
|---|---|---|
| `fail2ban` | Protects against repeated authentication failures | Security-related |
| `ssh` | Remote server administration | Requires hardening |
| `rsyslog` | System logging | Security-related |
| `systemd-journald` | Collects system logs | Security-related |
| `unattended-upgrades` | Automatic security updates | Security-related |
| `chrony` | Time synchronization | Expected |
| `systemd-networkd` | Network management | Expected |
| `systemd-resolved` | DNS resolution | Expected |
| `cron` | Scheduled tasks | Expected |
| `ModemManager` | Modem management | Further investigation |
| `multipathd` | Storage multipath management | Further investigation |
| `udisks2` | Disk management | Further investigation |

Other running services included D-Bus, polkit, fwupd, snapd, getty, networkd-dispatcher, systemd-logind, systemd-udevd, thermald, upower and the user session manager.

I don't want to disable a service before understanding its purpose, dependencies and impact.

## 7. User and Privilege Assessment

```bash
getent group sudo
getent passwd
```

- `mocanu` (UID 1000) is the only regular interactive user. It is my primary administrative account and belongs to the `sudo` group.
- The `root` account has UID 0 and uses `/bin/bash`.
- System accounts such as `www-data`, `syslog` and `sshd` use non-interactive shells.

This is expected for my personal server.

## 8. SSH Authentication Configuration

```bash
sudo sshd -T | grep -Ei '^(permitrootlogin|passwordauthentication|pubkeyauthentication|maxauthtries) '
```

| Setting | Current Value | Assessment |
|---|---|---|
| `PermitRootLogin` | `no` | Secure |
| `PasswordAuthentication` | `yes` | Requires hardening |
| `PubkeyAuthentication` | `yes` | Secure |
| `MaxAuthTries` | `3` | Secure |

```bash
sudo sshd -T | grep -i '^allowusers'
```

SSH Logins are allowed for "mocanu" and "mocanualexandru"

Password authentication allows password guessing from any source allowed to connect. The UFW source rule and Fail2Ban reduce this risk. I will disable it after confirming that key login works.

## 9. Review of Potentially Unnecessary Services

```bash
systemctl is-enabled ModemManager multipathd udisks2
mmcli -L
sudo multipath -ll
lsblk -f
```

| Service | Enabled | Used by the Server | Assessment |
|---|---|---|---|
| `ModemManager` | Yes | No modem detected | Can be disabled |
| `multipathd` | Yes | No multipath devices detected | Can be disabled |
| `udisks2` | Yes | Not confirmed | Keep for now, investigate further |

The system uses a single disk (`sda`) with LVM for the root filesystem. LVM does not depend on `multipathd`. `udisks2` needs a dependency check before any decision.

## 10. Authentication Log Review

I looked for failed logins, unknown users and unexpected source IP addresses.

```bash
sudo journalctl -u ssh --since "30 days ago" --no-pager | grep -E "Accepted|Failed|Invalid user"
sudo grep "sudo" /var/log/auth.log | tail -n 20
sudo fail2ban-client status sshd
```

| Check | Result | Assessment |
|---|---|---|
| Successful SSH logins | 5, all as `mocanu` with a password | Expected, but keys are preferred |
| Failed password attempts | 7 | Explained (my own tests) |
| Invalid usernames | `utilizator`, and `mocanu` before it was allowed in SSH | Explained |
| Source IPs | Only `192.168.50.252` | Expected (my machine) |
| Sudo commands (last 20 log lines) | Assessment commands only | Expected |
| Fail2Ban | 0 failed, 0 banned | Detection to be tested |

The failed attempts happened during my own testing, before I added Fail2Ban. `mocanu` appeared as an invalid user because it was not yet in the SSH allowed users list. I still need a controlled failed login to confirm that Fail2Ban detects it.

## 11. Summary and Next Steps

The firewall denies incoming traffic by default and allows SSH only from my machine. Fail2Ban and automatic updates are running. The main things left to do:

1. Set up and test key login, then disable password authentication.
2. Test Fail2Ban detection.
3. Disable `ModemManager` and `multipathd`.
4. Check what depends on `udisks2`.

## 12. Evidence and Screenshots

### System Information
![System Information](screenshots/01-system-info.png)

### Listening Network Ports
![Open Ports](screenshots/02-open-ports.png)

### Firewall Configuration
![Firewall Status](screenshots/03-firewall-status.png)

### Running Services
![Running Services](screenshots/04-running-services.png)

### Administrative Users
![Sudo Users](screenshots/05-sudo-users.png)

### SSH Authentication Configuration
![SSH Config](screenshots/06-ssh-auth-configuration.png)

### Review of Potentially Unnecessary Services
![Unnecessary Services](screenshots/07-review-of-potentially-unnecessary-services.png)

### Detailed Review of Authentication Logs
![Auth Logs](screenshots/08-detailed-review-auth-logs.png)

## 13. Lessons Learned

This exercise showed me why a baseline matters before applying any hardening. I learned how to:

- Inspect listening ports with `ss`, and tell a listening service apart from what the firewall lets through.
- Review UFW policies and rules.
- List running services with `systemctl` and check whether a service is actually needed before disabling it.
- Distinguish regular users from system accounts and find who has admin rights.
- Check the effective SSH configuration with `sshd -T`.
- Review SSH logs with `journalctl` and trace `sudo` activity in `/var/log/auth.log`.
- Check a Fail2Ban jail: a running service does not prove that detection works.

---

**Project:** Linux Server Hardening Lab  
**Exercise:** 01 – System Security Baseline  
**Status:** Initial assessment completed – further investigation pending