# 03 – Firewall Hardening

## 1. Objective

In exercise 01 UFW was already active and allowed SSH only from my PC. The purpose of this exercise is to add rate limiting, improve logging and test that the firewall really blocks other traffic.

## 2. Environment

| Component | Configuration |
|---|---|
| Operating System | Ubuntu Server |
| Hostname | monitoring |
| Firewall | UFW |
| Server IP | 192.168.50.151 |
| Allowed Client | 192.168.50.252 |

## 3. State Before Hardening

```bash
sudo ufw status verbose
sudo ufw status numbered
sudo ufw status verbose > ~/ufw-before.txt
```

**Findings:**

- UFW is already active, with logging set to `low`.
- Default policy: deny incoming, allow outgoing, routed traffic disabled.
- There is one rule: SSH (`22/tcp`) to `192.168.50.151` is allowed only from the client `192.168.50.252`.
- No other inbound allow rules are listed.


## 4. Rate Limiting for SSH

This changes the existing allow rule to a limit rule: UFW blocks an IP that opens 6 or more connections within 30 seconds.

```bash
sudo ufw limit from 192.168.50.252 to 192.168.50.151 port 22 proto tcp
sudo ufw status numbered
```

**Findings:**
- The existing SSH rule changed from `ALLOW IN` to `LIMIT IN`; no second rule was added.
- The restriction is the same as before: only `192.168.50.252` can reach port 22 on `192.168.50.151`.
- UFW will now block this client temporarily if it opens 6 or more connections within 30 seconds, including successful ones.

## 5. Logging

```bash
sudo ufw logging medium
sudo ufw status verbose
```

**Findings:**
- The UFW logging level was raised from `low` to `medium`.
- `low` logs blocked packets and packets matching rules that have logging enabled. `medium` also logs invalid packets, new connections and allowed packets that don't match the default policy.
- UFW rate-limits these log messages, so not every packet is recorded.
- The firewall policy and the SSH rule did not change.

## 6. Tests

From my PC:

```bash
ssh mocanu@192.168.50.151
```

From a **different device** on the same network:

```bash
nmap -Pn -p 22,80,443 192.168.50.151
```

Rate limit, from my PC (run last, it blocks me for a short time):

```bash
for i in {1..8}; do ssh -o BatchMode=yes mocanu@192.168.50.151 true; echo $?; done
```

| Test | Expected | Actual |
|---|---|---|
| SSH from my PC | Success | _TODO_ |
| Scan from another device | Ports filtered | _TODO_ |
| 8 fast connections | Last ones time out | _TODO_ |

## 7. Log Review

```bash
sudo grep "UFW" /var/log/ufw.log | tail -n 20
```

**Findings:** _TODO (blocked source IPs and ports)_

## 8. Rollback

```bash
sudo ufw allow from 192.168.50.252 to 192.168.50.151 port 22 proto tcp
sudo ufw logging low
```

## 9. Summary

- [x] SSH rate limiting enabled
- [x] Logging set to medium
- [x] Access from my PC still works
- [ ] Other devices are blocked
- [ ] Blocked traffic appears in the logs

## 10. Evidence and Screenshots

### State Before
![Before](screenshots/01-before.png)

### Rules After
![Rules](screenshots/02-rules.png)

### Tests
![Tests](screenshots/03-tests.png)

### Firewall Logs
![Logs](screenshots/04-logs.png)

## 11. Lessons Learned

_TODO: what I learned, what went wrong and how I fixed it_

---
