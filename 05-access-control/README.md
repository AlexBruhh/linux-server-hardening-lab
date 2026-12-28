# 05 – Access Control

## 1. Objective

The purpose of this exercise is to apply the principle of least privilege: review users and permissions, then create a limited user that can run only one command with `sudo`.

## 2. Environment

| Component | Configuration |
|---|---|
| Operating System | Ubuntu Server |
| Hostname | monitoring |
| Admin User | mocanu |
| Test User | labuser |

## 3. State Before Changes

```bash
getent group sudo
sudo -l
sudo ls -l /etc/sudoers.d/
ls -ld /home/*
ls -l /etc/passwd /etc/shadow
sudo find / -xdev -perm -4000 -type f
```

**Findings:**
- `mocanu` is the only member listed in the `sudo` group.
- `mocanu` can run all commands as any user and group (`(ALL : ALL) ALL`). No `NOPASSWD` rule is listed.
- `/etc/sudoers.d/` contains only the default `README`, so no extra rules are defined there.
- The only home directory, `/home/mocanu`, has mode `750`: other users cannot access it.
- `/etc/passwd` is `644 root:root` and `/etc/shadow` is `640 root:shadow`. Regular users cannot read the password hashes.
- The search found 15 SUID files on the root filesystem, all under `/usr/bin` or `/usr/lib`. None of them is in a home or temporary directory.
- `/usr/lib/cargo/bin/sudo` and `su` belong to the Rust implementation (`sudo-rs`), and `/usr/bin/sudo.ws` is the classic `sudo`.

## 4. Limited User

```bash
sudo adduser labuser
id labuser
```

**Findings:**
- `labuser` was created with UID `1001` and its own primary group, `labuser` (GID `1001`).
- It is also a member of the `users` group (GID `100`).
- It is not a member of the `sudo` group, so it has no sudo rights through that group.

## 5. Limited Sudo Rule

```bash
sudo visudo -f /etc/sudoers.d/labuser
```

Content:

```
labuser ALL=(root) /usr/bin/systemctl status ssh --no-pager
```

```bash
sudo visudo -c
```

**Findings:**
- A separate sudo rule for `labuser` was created in `/etc/sudoers.d/labuser` using `visudo`.
- The rule allows `labuser` to run only `/usr/bin/systemctl status ssh --no-pager`, as `root`.
- The arguments are part of the rule, so other `systemctl` actions such as `restart` or `stop` are not allowed.
- `visudo -c` reported no syntax errors.

## 6. Home Directory Permissions

```bash
sudo chmod 750 /home/mocanu /home/labuser
ls -ld /home/*
```

**Findings:**
- Both `/home/labuser` and `/home/mocanu` have mode `750` (`drwxr-x---`), each owned by its own user and group.
- The owner has full access, the group can read and enter the directory, and other users have no access.
- `/home/mocanu` already had mode `750` before this step, so the command did not change its permissions.
- `labuser` got `Permission denied` when trying to list `/home/mocanu`, which confirms the restriction.

## 7. Tests

```bash
sudo -iu labuser
sudo -l
sudo /usr/bin/systemctl status ssh --no-pager
sudo cat /etc/shadow
ls /home/mocanu
exit
```

| Test | Expected | Actual |
|---|---|---|
| Allowed command | Success | Success |
| Read `/etc/shadow` | Denied | Denied |
| Open `/home/mocanu` | Permission denied | Permission denied |
| SSH as `labuser` | Denied by `AllowUsers` |

**Findings:**
- `sudo -l` lists only `/usr/bin/systemctl status ssh --no-pager` for `labuser`.
- The same command without `--no-pager` was refused, because the arguments must match the rule.

## 8. Rollback

```bash
sudo rm /etc/sudoers.d/labuser
sudo deluser --remove-home labuser
```
**Findings:**
- The `labuser` sudo rule was removed from `/etc/sudoers.d/`.
- The first `deluser` attempt failed because a `labuser` shell was still running (process 5346).
- After exiting both shells, the deletion succeeded, and `id labuser` returned `no such user`.

## 9. Summary

- [x] Users and permissions reviewed
- [x] Limited user created
- [x] Sudo restricted to one command
- [x] Home directories protected
- [x] Denied actions tested

## 10. Evidence and Screenshots

### State Before
![Before](screenshots/01-before.png)

### Limited User and Sudo Rule
![User](screenshots/02-user-sudo.png)

### Permissions
![Permissions](screenshots/03-permissions.png)

### Tests
![Tests](screenshots/04-tests.png)

## 11. Lessons Learned

- A user needs only the rights required for the task. `labuser` could check the SSH service status but could not read `/etc/shadow`.
- A sudo rule with arguments is strict: `systemctl status ssh` was refused without `--no-pager`.
- `visudo -c` checks only the syntax. I use `sudo -l` as the user to confirm that a rule is in place.
- Home directories with mode `750` kept `labuser` out of `/home/mocanu`.
- `su mocanu` opens a new shell on top of the current one; it does not close the `labuser` session. I need to use `exit` before deleting a user.

---
