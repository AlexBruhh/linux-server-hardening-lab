# 06 – System Auditing

## 1. Objective

The purpose of this exercise is to record changes to important system files with `auditd`, verify that the events are logged and run a security scan with Lynis.

## 2. Environment

| Component | Configuration |
|---|---|
| Operating System | Ubuntu Server |
| Hostname | monitoring |
| Audit Tool | auditd |
| Scanner | Lynis |

## 3. State Before Changes

```bash
systemctl is-active auditd
dpkg -l auditd lynis
```

**Findings:**
- `auditd` is not installed, and `systemctl is-active auditd` returns `inactive`.
- `lynis` is not installed.
- No `auditd` audit rules are being applied or logged by the daemon, and no Lynis baseline scan exists yet.

## 4. Installation

```bash
sudo apt update
sudo apt install auditd lynis
sudo systemctl enable --now auditd
```


## 5. Audit Rules

File: `/etc/audit/rules.d/hardening.rules`

```
-w /etc/passwd -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/group -p wa -k identity
-w /etc/sudoers -p wa -k sudo_changes
-w /etc/sudoers.d/ -p wa -k sudo_changes
-w /etc/ssh/sshd_config -p wa -k ssh_config
-w /etc/ssh/sshd_config.d/ -p wa -k ssh_config
```

```bash
sudo augenrules --load
sudo auditctl -l
```

**Findings:**
- All 7 watch rules were loaded and are listed by `auditctl -l`.
- `-p wa` records writes and attribute changes to the watched files and directories.
- The rules are grouped by key: `identity`, `sudo_changes` and `ssh_config`.
- `augenrules` warned that old style watch rules are slower. This did not stop the rules from loading.
- Auditing is enabled (`enabled 1`) and no events were lost (`lost 0`).

## 6. Detection Tests

```bash
sudo useradd audittest
sudo userdel audittest
sudo touch /etc/sudoers.d/audit-test
sudo rm /etc/sudoers.d/audit-test
sudo touch /etc/ssh/sshd_config.d/audit-test
sudo rm /etc/ssh/sshd_config.d/audit-test
```

```bash
sudo ausearch -k identity -i | tail -n 20
sudo ausearch -k sudo_changes -i | tail -n 20
sudo ausearch -k ssh_config -i | tail -n 20
```

| Test | Expected | Actual |
|---|---|---|
| User created and deleted | Event with key `identity` | Success |
| File added in `sudoers.d` | Event with key `sudo_changes` | Success |
| File added in `sshd_config.d` | Event with key `ssh_config` | Success |
| Rules after reboot | `auditctl -l` shows them | Success |

## 7. Reports

```bash
sudo aureport --summary
sudo aureport --auth | tail -n 20
```

**Findings:**
- The report covers about 9 minutes (09:06:54 to 09:15:34) and contains 204 events.
- It recorded 16 configuration changes and 5 changes to accounts, groups or roles.
- All 3 audit keys appear in the logs.
- There are 4 AVC events and 4 failed syscalls. I did not investigate them in this step.
- No logins or authentication events were recorded in this period, so `aureport --auth` is empty. This does not mean that no one ever logged in to the server.

## 8. Security Scan

```bash
sudo lynis audit system
sudo grep -E "hardening_index|warning|suggestion" /var/log/lynis-report.dat
```

| Result | Value |
|---|---|
| Hardening index | 67 |
| Warnings | 0 |
| Suggestions I will apply | SSH-7408: disable TCP and agent forwarding, set LogLevel VERBOSE, MaxSessions 2, ClientAliveCountMax 2 |

## 9. Rollback

```bash
sudo rm /etc/audit/rules.d/hardening.rules
sudo augenrules --load
sudo reboot
```

## 10. Summary

- [x] auditd installed and running
- [x] Audit rules loaded
- [x] File changes detected
- [x] Rules persist after reboot
- [x] Lynis scan reviewed

## 11. Evidence and Screenshots

### Audit Rules
![Rules](screenshots/01-rules.png)


## 12. Lessons Learned

## 12. Lessons Learned

- `auditd` records who changed an important file, when, and with which command. `auid` still shows the original user when `sudo` is used.
- Keys such as `identity`, `sudo_changes` and `ssh_config` make events much easier to find with `ausearch`.
- Rules saved in `/etc/audit/rules.d/` can be loaded with `augenrules` and are meant to persist after a reboot, which I check with `auditctl -l`.
- `tail -n 20` can hide earlier events: my output showed `userdel` but not `useradd`. Searching for the command with `grep` is more reliable.
- Lynis suggestions are not mandatory. I choose them based on what the server needs, because some can break features I use.

---
