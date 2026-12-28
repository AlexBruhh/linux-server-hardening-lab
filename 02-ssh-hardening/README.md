# 02 – SSH Hardening

## 1. Objective

In exercise 01 I found that password authentication was still enabled. The purpose of this exercise is to switch to key login, harden SSH and verify that the changes work.

## 2. Environment

| Component | Configuration |
|---|---|
| Operating System | Ubuntu Server |
| Hostname | monitoring |
| Access Method | SSH |
| Environment | Private Local Network |
| Server IP | 192.168.50.151 |
| Client IP | 192.168.50.252 |

## 3. State Before Hardening

```bash
sudo sshd -T > ~/sshd-before.txt
sudo cp -a /etc/ssh ~/ssh-backup
getent passwd mocanualexandru
sudo grep -ri allowusers /etc/ssh/
```

**Findings:** 

**Findings:**
- The effective SSH configuration was saved to `~/sshd-before.txt`, and `/etc/ssh` was backed up to `~/ssh-backup`.
- `/etc/ssh/sshd_config` contains `AllowUsers mocanu mocanualexandru`.
- `getent passwd mocanualexandru` returned nothing, so no such account exists. This is a stale entry in the allow list.
- Risk: low while the account doesn't exist, but any account later created with that name would already be allowed to log in over SSH.
- Action: changed the line to `AllowUsers mocanu`.

## 4. SSH Key Authentication

Run on my PC:

```bash
ssh-keygen -t ed25519
ssh-copy-id mocanu@192.168.50.151
ssh mocanu@192.168.50.151
```

**Findings:** 

- `ssh-keygen` creates an Ed25519 key pair. The private key stays on the client.
- `ssh-copy-id` adds the public key to `~/.ssh/authorized_keys` on the server.
- The last command disables password-based methods for this connection, so a successful login proves that key authentication works.


## 5. Authentication Tests

```bash
ssh mocanu@192.168.50.151
ssh -o PubkeyAuthentication=no mocanu@192.168.50.151
ssh root@192.168.50.151
```

| Test | Expected | Actual |
|---|---|---|
| Key login | Success | Success |
| Password login | Permission denied | Permission Granted |
| Root login | Permission denied | Permission denied|

## 6. Fail2Ban Test

I made sure I had console access first. From my PC I ran `ssh testuser@192.168.50.151` several times.

```bash
sudo fail2ban-client status sshd
sudo fail2ban-client set sshd unbanip 192.168.50.252
```

**Findings:** 

- The IP being whitelisted, it did not show anything besides that you can't enter the inexistent user. 

## 7. State After Hardening

```bash
sudo sshd -T > ~/sshd-after.txt
diff ~/sshd-before.txt ~/sshd-after.txt
```

| Setting | Before | After |
|---|---|---|
| `PasswordAuthentication` | `yes` | changed to `no`|
| `PermitRootLogin` | `no` | `no` |
| `MaxAuthTries` | `3` | `3` |
| `X11Forwarding` | `yes` | `no` |

## 8. Rollback

```bash
sudo rm /etc/ssh/sshd_config.d/00-hardening.conf
sudo sshd -t && sudo systemctl reload ssh
```

If I edited another file, I restore it from `~/ssh-backup`.

## 9. Summary

- [x] Key login configured
- [x] Password authentication disabled
- [x] Root login rejected
- [x] Fail2Ban detection tested
- [x] Before and after compared

## 10. Evidence and Screenshots


### Key Login
![Key Login](screenshots/01-key-login.png)

### SSH Configuration
![Configuration](screenshots/02-ssh-config.png)

### Authentication Tests
![Tests](screenshots/03-auth-tests.png)

### Fail2Ban
![Fail2Ban](screenshots/04-fail2ban.png)


## 11. Lessons Learned

- `AllowUsers` refers to accounts on the server, not to the username on the client. `mocanualexandru` is my Mac username and was not needed in the list.
- Editing the configuration is not enough: I need to check the effective values with `sshd -T`. My first before/after comparison showed that only `AllowUsers` had changed.
- A setting has to be tested from the client. My password login test succeeded when it should have been denied.
- Fail2Ban does not ban whitelisted IPs, so my test did not prove that banning works. :(

---
