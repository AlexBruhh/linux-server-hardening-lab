# Linux Server Hardening Lab

A hands-on lab where I assess and harden my own Ubuntu Server, one exercise at a time, and document what I did and how I tested it.

## Environment

| Component | Value |
|---|---|
| Server | Ubuntu Server 26.04 LTS (`monitoring`) |
| Network | Private local network |
| Access | SSH |

## Exercises

| # | Exercise |
|---|---|---|
| 01 | [System Security Baseline](01-system-hardening/)
| 02 | [SSH Hardening](02-ssh-hardening/)  |
| 03 | [Firewall Hardening](03-firewall-hardening/) 
| 04 | [Fail2Ban Configuration](04-fail2ban/) 
| 05 | [Access Control](05-access-control/) 
| 06 | [System Auditing](06-system-auditing/) 
| 07 | [Kernel Hardening](07-kernel-hardening/) 
| 08 | [Lynis Security Assessment](08-lynis-assessment/) 
| 09 | [Incident Investigation](09-incident-investigation/) 

## Tools

UFW, OpenSSH, Fail2Ban, auditd, sysctl, Lynis, journald

## Approach

1. Record the state before making a change.
2. Apply one change at a time, with a rollback ready.
3. Test that it works.
4. Document the results with evidence.

## Notes

All commands and tests are run by me on my own server. I use AI to help plan the exercises and write the documentation.
