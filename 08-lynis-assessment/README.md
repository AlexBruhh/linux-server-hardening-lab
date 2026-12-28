# 08 – Lynis Security Assessment

## 1. Objective

The purpose of this exercise is to audit the hardened server with Lynis, analyze the warnings and suggestions, apply a few of them and compare the results.

## 2. Environment

| Component | Configuration |
|---|---|
| Operating System | Ubuntu Server |
| Hostname | monitoring |
| Tool | Lynis |
| Scan Type | Local system audit |

## 3. Installation

```bash
lynis show version
```

**Findings:**
- Lynis was already installed.

## 4. First Scan

```bash
sudo lynis audit system
sudo grep -E "^(hardening_index|warning\[\]|suggestion\[\])" /var/log/lynis-report.dat
sudo cp /var/log/lynis-report.dat ~/lynis-before.dat
```

**Findings:**
- The hardening index is 67.
- There is one warning: Lynis found one or more vulnerable packages (`PKGS-7392`).
- Most suggestions concern authentication policy, packages, network protocols and logging.
- Only two SSH suggestions remain (`Port` and `TCPKeepAlive`), because other SSH settings were already hardened in an earlier exercise.

## 5. Analysis

```bash
sudo lynis show details TEST-ID
```

**Findings:**
- `lynis show details PKGS-7392` shows 1 security update, for the `sudo` package.
- The test received 0 of 25 hardening points.

## 6. Remediation

**Change 1: Security update for `sudo` (`PKGS-7392`)**

```bash
sudo apt install --only-upgrade sudo
```

`sudo` was upgraded from `1.9.17p2-1ubuntu3.3` to `1.9.17p2-1ubuntu3.4`.

Undo: not recommended, because it would bring back the vulnerable version.

**Change 2: Local Fail2Ban configuration (`DEB-0880`)**

```bash
sudo cp -n /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
sudo fail2ban-client -t
sudo systemctl restart fail2ban
```

Local changes can now be made in `jail.local`, which package updates do not overwrite.

Undo:

```bash
sudo rm /etc/fail2ban/jail.local
sudo systemctl restart fail2ban
```


## 7. Summary

- [x] First scan completed
- [x] Findings analyzed
- [x] Selected changes applied
- [x] SSH and services still work

## 8. Evidence and Screenshots

### First Scan
![First Scan](screenshots/01-first-scan.png)

### Details
![Details](screenshots/02-details.png)

## 10. Lessons Learned

## 10. Lessons Learned

- A hardening index is a guide, not a goal. I choose changes based on what the server actually needs.
- Warnings come first: the only one was a pending security update for `sudo`.
- `lynis show details <TEST-ID>` shows why a finding was raised, here the exact package.
- I skipped changing the SSH port, because UFW already allows SSH only from one IP.
- I skipped separate partitions for `/home` and `/var`, because repartitioning is too much for this lab.
- Every change should have a way to undo it, but rolling back a security update is not a good idea.

---
