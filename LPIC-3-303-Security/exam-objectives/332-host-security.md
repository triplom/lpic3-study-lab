# Topic 332 — Host Security

## Overview

Host security covers system hardening, resource control via cgroups and ulimits, and intrusion detection using auditd, rkhunter, AIDE, and chkrootkit.

---

## 332.1 — System Hardening

### Hardening Checklist

```bash
# Disable unused services
systemctl disable bluetooth
systemctl disable avahi-daemon
systemctl disable cups

# List all enabled services
systemctl list-unit-files --state=enabled

# Lock inactive accounts
passwd -l username
usermod -L username

# Set strong password policy in /etc/login.defs
PASS_MAX_DAYS   90
PASS_MIN_DAYS   1
PASS_WARN_AGE   14
PASS_MIN_LEN    12

# Check for UID 0 accounts (should only be root)
awk -F: '($3 == 0) {print}' /etc/passwd

# Find world-writable files
find / -xdev -type f -perm -0002 -ls 2>/dev/null

# Find SUID/SGID binaries
find / -xdev \( -perm -4000 -o -perm -2000 \) -type f -ls 2>/dev/null

# Secure /tmp with noexec,nosuid
# /etc/fstab: tmpfs /tmp tmpfs defaults,noexec,nosuid,nodev 0 0

# Kernel hardening via sysctl
sysctl -w net.ipv4.ip_forward=0
sysctl -w net.ipv4.conf.all.rp_filter=1
sysctl -w kernel.randomize_va_space=2
sysctl -w net.ipv4.tcp_syncookies=1

# Persist sysctl settings
echo "net.ipv4.ip_forward=0" >> /etc/sysctl.d/99-hardening.conf
sysctl -p /etc/sysctl.d/99-hardening.conf
```

### SSH Hardening

```bash
# /etc/ssh/sshd_config best practices
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
X11Forwarding no
AllowUsers alice bob
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 2
Protocol 2
```

---

## 332.2 — Resource Control (cgroups & ulimits)

### ulimits

```bash
# View current limits for the session
ulimit -a

# Key limits
ulimit -n 65535      # max open file descriptors
ulimit -u 512        # max user processes
ulimit -v 1048576    # max virtual memory (KB)

# Set per-user limits in /etc/security/limits.conf
# <domain> <type> <item> <value>
alice   hard   nproc   512
alice   soft   nproc   256
@devs   hard   nofile  8192
*       soft   core    0        # Disable core dumps by default

# Verify limits for a running process
cat /proc/<PID>/limits
```

### cgroups v2

```bash
# Check cgroup version
mount | grep cgroup

# List cgroups
systemd-cgls

# Set CPU quota on a systemd service (50% of one CPU)
systemctl set-property myapp.service CPUQuota=50%

# Set memory limit
systemctl set-property myapp.service MemoryMax=512M

# View resource usage
systemd-cgtop

# Manual cgroup creation (cgroups v2)
mkdir /sys/fs/cgroup/mygroup
echo "100000 1000000" > /sys/fs/cgroup/mygroup/cpu.max   # 10% CPU
echo "536870912" > /sys/fs/cgroup/mygroup/memory.max     # 512 MB
echo $$ > /sys/fs/cgroup/mygroup/cgroup.procs
```

---

## 332.3 — auditd — Linux Audit System

### Architecture

```
Application/Syscall → kernel audit subsystem → auditd daemon → /var/log/audit/audit.log
                                                             → ausearch / aureport (analysis)
```

### Configuration Files

| File | Purpose |
|------|---------|
| `/etc/audit/auditd.conf` | Daemon configuration (log rotation, buffer) |
| `/etc/audit/rules.d/*.rules` | Persistent audit rules |
| `/var/log/audit/audit.log` | Raw audit events |

### Common Audit Rules

```bash
# Watch file for writes and attribute changes
auditctl -w /etc/passwd -p wa -k passwd_watch
auditctl -w /etc/sudoers -p wa -k sudoers_changes
auditctl -w /etc/shadow -p wa -k shadow_watch

# Watch directory recursively
auditctl -w /etc/pam.d/ -p wa -k pam_changes

# Audit a syscall (e.g., unlink/rmdir executed by root)
auditctl -a always,exit -F arch=b64 -S unlink -S unlinkat -F auid=0 -k root_deletes

# Audit privilege escalation (su/sudo)
auditctl -w /bin/su -p x -k privilege_escalation
auditctl -w /usr/bin/sudo -p x -k privilege_escalation

# List active rules
auditctl -l

# Delete all rules
auditctl -D

# Persistent rules file
# /etc/audit/rules.d/custom.rules
-w /etc/passwd -p wa -k passwd_watch
-a always,exit -F arch=b64 -S execve -k command_exec

# Reload persistent rules
augenrules --load
```

### Searching & Reporting

```bash
# Search by key
ausearch -k passwd_watch

# Search by user
ausearch -ua 1000

# Search by time range
ausearch -ts today -k passwd_watch

# Summary report
aureport --summary

# Authentication report
aureport --auth

# Failed logins
aureport --auth --failed

# Executable report
aureport --exe

# Anomaly report
aureport --anomaly
```

---

## 332.4 — Intrusion Detection

### rkhunter (Rootkit Hunter)

```bash
# Install
apt install rkhunter

# Update signatures
rkhunter --update

# Generate property database (baseline)
rkhunter --propupd

# Full system check
rkhunter --check

# Check with verbose output
rkhunter --check --rwo       # Report warnings only

# Check specific test
rkhunter --check --skip-keypress --tests shared_libs

# Configuration file
/etc/rkhunter.conf
  ALLOWHIDDENDIR=/dev/.udev
  SCRIPTWHITELIST=/usr/bin/lsof
```

### AIDE (Advanced Intrusion Detection Environment)

```bash
# Install
apt install aide

# Initialize database (snapshot of current state)
aide --init
# Creates: /var/lib/aide/aide.db.new
cp /var/lib/aide/aide.db.new /var/lib/aide/aide.db

# Check for changes against baseline
aide --check

# Update database after intentional changes
aide --update
cp /var/lib/aide/aide.db.new /var/lib/aide/aide.db

# Configuration
/etc/aide/aide.conf
  database=file:/var/lib/aide/aide.db
  database_out=file:/var/lib/aide/aide.db.new

# Define what to check (AIDE rule macros)
# NORMAL = p+i+n+u+g+s+m+c+md5
/etc            NORMAL
/bin            NORMAL
!/var/log       # Exclude (expected to change)
```

### chkrootkit

```bash
# Install
apt install chkrootkit

# Run full check
chkrootkit

# Check specific test
chkrootkit lkm         # loadable kernel modules
chkrootkit sniffer     # network sniffers

# Quiet mode (only show infected)
chkrootkit -q

# Configuration
/etc/chkrootkit.conf
  RUN_DAILY="true"
  RUN_DAILY_OPTS="-q"
```

---

## Practice Questions

1. Which `auditctl` flag specifies the key (tag) for an audit rule?
   > `-k <keyname>`

2. After modifying AIDE-monitored files intentionally (e.g., a software update), which two commands should you run to update the baseline?
   > `aide --update` then `cp /var/lib/aide/aide.db.new /var/lib/aide/aide.db`

3. A process must be limited to 256 MB of RAM via cgroups v2. Which file do you write the value to?
   > `memory.max` in the cgroup directory (e.g., `/sys/fs/cgroup/mygroup/memory.max`)

4. What is the difference between `auditctl -w` and `auditctl -a`?
   > `-w` watches a file/directory using inotify-style watch rules; `-a` adds a syscall-level audit rule

5. `rkhunter --propupd` is used to:
   > Update the rkhunter property database (baseline) — run after legitimate system changes to avoid false positives
