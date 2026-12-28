# 07 – Kernel Hardening

## 1. Objective

The purpose of this exercise is to harden kernel and network parameters with `sysctl`, then verify that the values are applied and persist after a reboot.

## 2. Environment

| Component | Configuration |
|---|---|
| Operating System | Ubuntu Server |
| Hostname | monitoring |
| Kernel | 7.0.0-56-generic |
| Tool | sysctl |

## 3. State Before Changes

```bash
uname -r
sudo sysctl -a 2>/dev/null > ~/sysctl-before.txt
grep -E "kptr_restrict|dmesg_restrict|ptrace_scope|rp_filter|accept_redirects|send_redirects|log_martians" ~/sysctl-before.txt
```

**Findings:**
- The server runs kernel `7.0.0-56-generic`, and the full sysctl configuration was saved to `~/sysctl-before.txt`.
- `kernel.dmesg_restrict`, `kernel.kptr_restrict` and `kernel.yama.ptrace_scope` are all `1`, so basic restrictions are already enabled.
- `rp_filter` is `2` (loose mode).
- IPv4 `accept_redirects` is `0` on `all`, `default` and the physical interfaces. It is `1` only on `lo`.
- `send_redirects` is `1`. A server that does not route traffic does not need it.
- `log_martians` is `0`, so packets with impossible addresses are not logged.
- IPv6 `accept_redirects` is `0` on `all` and `default`, but `1` on `eno8303`, `eno8403`, `idrac` and `lo`.

## 4. Configuration

File: `/etc/sysctl.d/99-hardening.conf`

```ini
# Kernel
kernel.kptr_restrict = 2
kernel.dmesg_restrict = 1
kernel.yama.ptrace_scope = 1
kernel.randomize_va_space = 2
kernel.unprivileged_bpf_disabled = 2

# Filesystem
fs.protected_hardlinks = 1
fs.protected_symlinks = 1
fs.suid_dumpable = 0

# Network
net.ipv4.tcp_syncookies = 1
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv6.conf.all.accept_redirects = 0
net.ipv6.conf.default.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.default.accept_source_route = 0
net.ipv4.conf.all.log_martians = 1
net.ipv4.icmp_echo_ignore_broadcasts = 1
```

```bash
sudo sysctl --system
sudo sysctl -a 2>/dev/null | grep -E '\.(rp_filter|send_redirects|accept_redirects)' | grep -E 'all|eno|idrac'
```

**Findings:**
- `sysctl --system` loaded `/etc/sysctl.d/99-hardening.conf` without errors.
- Files are applied in order, so later values in `99-hardening.conf` override the system defaults, for example `kernel.kptr_restrict` changed from `1` to `2`.
- Setting only `all` and `default` did not update every existing interface, so I added wildcard rules.
- On `eno8303`, `eno8403`, `idrac` and `lo`, `rp_filter` is now `1`, and `send_redirects` and IPv6 `accept_redirects` are `0`.

## 5. Verification

```bash
sudo reboot
```

After reboot:

```bash
sudo sysctl -a 2>/dev/null > ~/sysctl-after.txt
diff ~/sysctl-before.txt ~/sysctl-after.txt | grep -E "kernel\.|fs\.|\.all\.|\.default\."
dmesg
sudo ufw status
ping -c 3 1.1.1.1
```

| Test | Expected | Actual |
|---|---|---|
| Values after reboot | Same as in the config file | Success |
| `dmesg` without sudo | Operation not permitted | Operation not permitted|
| SSH login | Success | Success |
| Network and UFW | Working | Working |

UFW has its own file, `/etc/ufw/sysctl.conf`, which can override some network values such as `log_martians`.

**Findings:**
- The values were applied with `sysctl --system`.
- A regular user cannot read the kernel log with `dmesg`.
- SSH, the network connection and UFW still work after the changes.

## 6. Rollback

```bash
sudo rm /etc/sysctl.d/99-hardening.conf
sudo reboot
```

## 7. Summary

- [x] Initial values saved
- [x] Hardening file applied
- [x] Values persist after reboot
- [x] SSH, network and firewall still work

## 8. Evidence and Screenshots

### State Before
![Before](screenshots/01-before.png)

### Configuration
![Configuration](screenshots/02-config.png)

### Verification After Reboot
![After](screenshots/03-after.png)

## 9. Lessons Learned

- Setting `all` and `default` is not always enough. Existing interfaces can keep their old values, so I check each one and use wildcard rules where needed.
- Files loaded by `sysctl --system` are applied in order, and a later value overrides an earlier one. The output alone can be confusing, so I check the final values with `sysctl -a`.
- IPv4 and IPv6 settings are separate and need to be checked separately.
- Saving the state before changes makes it easy to compare and to roll back.
- After changing network settings, I test SSH, connectivity and the firewall.

---
