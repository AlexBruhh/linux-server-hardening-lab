# 04 – Fail2Ban Configuration

## 1. Objective

In exercise 01 Fail2Ban was running but I had not proved that it detects anything. The purpose of this exercise is to configure the `sshd` jail and test that it bans an IP address.

## 2. Environment

| Component | Configuration |
|---|---|
| Operating System | Ubuntu Server |
| Hostname | monitoring |
| Tool | Fail2Ban |
| Server IP | 192.168.50.151 |
| Test Client | 192.168.50.252 |

## 3. State Before Configuration

```bash
sudo systemctl status fail2ban --no-pager
sudo fail2ban-client status sshd
sudo fail2ban-client get sshd maxretry
sudo fail2ban-client get sshd findtime
sudo fail2ban-client get sshd bantime
```


**Findings:**
- Fail2Ban is installed, enabled and currently running successfully.
- The SSH jail allows a maximum of `3` failed authentication attempts before banning an IP address.
- `findtime` is set to `600` seconds (10 minutes), meaning failed attempts are counted within this time window.
- `bantime` is set to `600` seconds (10 minutes), meaning banned IP addresses remain blocked for 10 minutes.
- The configuration provides basic protection against SSH brute-force attacks.
- No configuration changes were made during this assessment; the existing Fail2Ban settings were inspected.


## 4. Jail Configuration

File: `/etc/fail2ban/jail.d/sshd.local`

```ini
[sshd]
enabled   = true
port      = 22
backend   = systemd
maxretry  = 3
findtime  = 10m
bantime   = 10m
banaction = ufw
```

```bash
sudo fail2ban-client -t
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
```

**Findings:**
- The SSH jail is enabled and configured to monitor SSH authentication attempts using the `systemd` backend.
- The jail monitors port `22` and bans IP addresses after `3` failed authentication attempts within `10` minutes.
- The ban duration is set to `10` minutes.
- The `ufw` action is configured to block banned IP addresses through the firewall.
- The Fail2Ban configuration test completed successfully with `OK: configuration test is successful`.
- The Fail2Ban service restarted successfully after applying the configuration.
- The SSH jail is active, with no failed authentication attempts or banned IP addresses recorded at the time of verification.


## 5. Detection Test

I need console access first, because the ban blocks my PC.

From my PC, a few times, about 10 seconds apart:

```bash
ssh mocanu@192.168.50.151
```

On the server console:

```bash
sudo fail2ban-client status sshd
sudo ufw status numbered
sudo tail -n 20 /var/log/fail2ban.log
```

## 6. Unban

```bash
sudo fail2ban-client set sshd unbanip 192.168.50.252
```


## 7. Rollback

```bash
sudo rm /etc/fail2ban/jail.d/sshd.local
sudo systemctl restart fail2ban
```

---
