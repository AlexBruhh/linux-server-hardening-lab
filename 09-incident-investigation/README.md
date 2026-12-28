# 09 – Incident Investigation

## 1. Objective

The purpose of this exercise is to simulate a small security incident on my own lab server, then detect, investigate, contain and document it.

## 2. Environment

| Component | Configuration |
|---|---|
| Operating System | Ubuntu Server |
| Hostname | monitoring |
| Sources | journald, auditd, Fail2Ban, UFW |
| Scenario | Failed logins and a suspicious new account |

## 3. Simulation

This is a controlled test. I need console access, because Fail2Ban will block my PC.

From my PC, several times:

```bash
ssh intruder@192.168.50.151
```

On the server:

```bash
date
sudo useradd -m svc-backup
sudo usermod -aG sudo svc-backup
echo '*/5 * * * * date >> /tmp/beacon.log' | sudo crontab -u svc-backup -
```

## 4. Detection

```bash
sudo fail2ban-client status sshd
sudo journalctl -u ssh --since "1 hour ago" --no-pager
getent group sudo
```

**Findings:**
- Fail2Ban SSH jail was active, but no failed attempts or banned IP addresses were recorded at the time of inspection.
- SSH logs revealed multiple connection attempts using the non-existent user `intruder` from `192.168.50.252`.
- The SSH server logged `Invalid user intruder` and `Connection closed by invalid user` events.
- The Fail2Ban regex test successfully matched existing `Invalid user` events in the systemd journal.
- The `svc-backup` account was found in the `sudo` group, confirming that it had administrative privileges.
- No successful SSH authentication or IP ban was confirmed during this detection stage.


## 5. Investigation

```bash
sudo ausearch -k identity -ts recent -i
sudo journalctl --since "1 hour ago" --no-pager | grep -E "useradd|usermod|crontab|sudo"
id svc-backup
sudo crontab -u svc-backup -l
last -n 10
ps -u svc-backup
sudo ss -tulpn
```


## 8. Incident Report


| Field | Value |
|---|---|
| What happened | A controlled security incident was simulated by creating a suspicious user account named `svc-backup`, granting it sudo privileges and scheduling a cron job. Multiple SSH connection attempts were also made using an invalid username. |
| How it was detected | The incident was investigated using Fail2Ban, systemd journal logs, user and group information, cron configuration and audit logs. SSH logs revealed multiple `Invalid user intruder` events. |
| Impact | The simulated account was granted administrative privileges and had a scheduled task. No successful unauthorized SSH access was confirmed. |
| Actions taken | The suspicious account and its scheduled task were created for testing purposes. Cleanup and removal were planned as part of the containment stage. |
| Prevention | Enforce SSH key-based authentication, restrict SSH access to trusted IP addresses, monitor failed authentication attempts with Fail2Ban, audit privileged account creation and monitor scheduled tasks. |


## 9. Evidence and Screenshots

### Detection
![Detection](screenshots/01-detection.png)

### Investigation
![Investigation](screenshots/02-investigation.png)


## 10. Lessons Learned

- **Log analysis is essential:** SSH logs can reveal suspicious authentication attempts, including attempts using non-existent usernames.
- **Detection and prevention are different:** Although Fail2Ban was active and its regex successfully matched historical events, no live IP ban was confirmed. A working configuration must also be tested in real conditions.
- **Privileged accounts require monitoring:** A newly created account added to the `sudo` group can introduce a serious security risk.
- **Scheduled tasks can hide persistence:** Cron jobs can execute commands periodically and should be included in incident investigations.
- **Evidence must be correlated:** Investigating an incident requires checking authentication logs, user accounts, group memberships, scheduled tasks and running processes.
- **Investigation should come before cleanup:** Collecting logs and system information before removing suspicious accounts is important for preserving evidence.


---