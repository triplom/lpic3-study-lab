# Girus Warm-Up Exercises — LPIC-3 303 Security

Practice Linux security fundamentals interactively in Girus **before** working through the full 303 labs.
Girus provides an in-browser terminal with guided tasks and automatic validation — no setup required.

> **Prerequisites:** Girus cluster running locally.
>
> ```bash
> # Verify Girus is running
> girus list clusters
> # Expected: girus cluster listed as active
>
> # Open the Girus web interface
> xdg-open http://localhost:8000
> ```

---

## Warm-Up Index

| Exercise | Girus Lab ID | Duration | Before 303 Lab |
|----------|-------------|----------|----------------|
| [WU-1: Linux Permissions and Access Control](#wu-1-linux-permissions-and-access-control) | `linux-permissoes-arquivos` | 20 min | Lab 4 (AppArmor), Lab 5 (SELinux) |
| [WU-2: User and Group Management](#wu-2-user-and-group-management) | `linux-gerenciamento-usuarios` | 20 min | Lab 3 (auditd) |
| [WU-3: System Monitoring and Processes](#wu-3-system-monitoring-and-processes) | `linux-monitoramento-sistema` | 20 min | Lab 3 (auditd), Lab 7 (nmap) |

**Total warm-up time:** ~1 hour

---

## WU-1: Linux Permissions and Access Control

**Girus Lab:** `linux-permissoes-arquivos` | **Duration:** 20 min | **Prepares you for:** 303 Lab 4, Lab 5

### Launch

```bash
girus lab start linux-permissoes-arquivos
# Then open http://localhost:8000 and follow guided tasks in the browser terminal
```

### What You Will Practice

- Standard `rwx` permission bits and `chmod` (numeric and symbolic)
- `chown` and `chgrp` for ownership changes
- SUID, SGID, and sticky bit — how they work and security implications
- Finding files with special bits using `find`
- Understanding how permissions relate to mandatory access control (AppArmor, SELinux)

### Step-by-Step Guide (do these inside the Girus terminal)

**Step 1 — Create a test sandbox**

```bash
mkdir -p /tmp/permlab/{shared,private,scripts}
cd /tmp/permlab
```

**Step 2 — Set basic permissions**

```bash
chmod 755 shared
chmod 700 private
chmod 750 scripts
ls -la
```

Expected output:

```
drwxr-xr-x  shared/
drwx------  private/
drwxr-x---  scripts/
```

**Step 3 — Create files and observe inheritance**

```bash
touch shared/public.txt private/secret.txt scripts/run.sh
ls -la shared/ private/ scripts/
```

> Note: files do NOT inherit directory permissions — new files get umask-filtered mode.

**Step 4 — Numeric chmod**

```bash
chmod 644 shared/public.txt    # rw-r--r--
chmod 600 private/secret.txt   # rw-------
chmod 750 scripts/run.sh       # rwxr-x---
ls -la shared/public.txt private/secret.txt scripts/run.sh
```

Expected output:

```
-rw-r--r-- shared/public.txt
-rw------- private/secret.txt
-rwxr-x--- scripts/run.sh
```

**Step 5 — Symbolic chmod**

```bash
chmod u+x,g-r shared/public.txt
chmod o-rwx private/secret.txt
ls -la shared/public.txt private/secret.txt
```

**Step 6 — SUID bit (security-relevant)**

```bash
cp /bin/cat /tmp/permlab/mycat
chmod u+s /tmp/permlab/mycat
ls -la /tmp/permlab/mycat
```

Expected output:

```
-rwsr-xr-x  /tmp/permlab/mycat
```

> **303 exam note:** SUID on executables allows running as the file owner (e.g., `passwd` runs as root). This is a common privilege escalation vector.

**Step 7 — SGID bit on directory**

```bash
chmod g+s shared/
ls -la
```

Expected output:

```
drwxr-sr-x  shared/
```

> Files created inside `shared/` inherit the directory's group — useful for collaborative directories.

**Step 8 — Sticky bit**

```bash
chmod +t shared/
ls -la
```

Expected output:

```
drwxr-sr-t  shared/
```

> Sticky bit on `/tmp` — only the owner can delete their own files even in world-writable directories.

**Step 9 — Find files with special bits**

```bash
# Find all SUID files on the system
find / -perm -4000 -type f 2>/dev/null | head -10

# Find all SGID files
find / -perm -2000 -type f 2>/dev/null | head -10

# Find world-writable files (potential security risk)
find / -perm -o+w -type f 2>/dev/null | grep -v /proc | head -10
```

**Step 10 — chown and chgrp**

```bash
# Create a group for the lab
sudo groupadd seclab 2>/dev/null || true
sudo chgrp seclab shared/public.txt
sudo chown root:seclab scripts/run.sh
ls -la shared/public.txt scripts/run.sh
```

### Validation Checklist

- [ ] Can explain the difference between `chmod 755` and `chmod u=rwx,go=rx`
- [ ] Can identify SUID (`s` in user execute), SGID (`s` in group execute), sticky (`t` in other execute)
- [ ] Can use `find -perm -4000` to enumerate SUID files (audit skill)
- [ ] Understands why world-writable files are a security risk (Topic 332)
- [ ] Connects permission basics to AppArmor profile enforcement (Lab 4)

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `Operation not permitted` on chown | Not running as root | Prefix with `sudo` |
| SUID bit silently ignored | Filesystem mounted `nosuid` | Use a filesystem without `nosuid` |
| `s` shows as `S` (uppercase) | Execute bit not set alongside SUID | `chmod u+sx file` |

### Cleanup

```bash
rm -rf /tmp/permlab
sudo groupdel seclab 2>/dev/null || true
```

---

## WU-2: User and Group Management

**Girus Lab:** `linux-gerenciamento-usuarios` | **Duration:** 20 min | **Prepares you for:** 303 Lab 3 (auditd)

### Launch

```bash
girus lab start linux-gerenciamento-usuarios
# Then open http://localhost:8000 and follow guided tasks in the browser terminal
```

### What You Will Practice

- Creating and modifying users with `useradd` / `usermod`
- Password management with `passwd` and `/etc/shadow`
- Group creation and membership (`groupadd`, `usermod -aG`)
- Account locking and expiry — key for access control audits
- Reading `/etc/passwd`, `/etc/shadow`, `/etc/group`

### Step-by-Step Guide (do these inside the Girus terminal)

**Step 1 — Inspect existing user database**

```bash
# View passwd structure (no passwords stored here)
head -5 /etc/passwd
```

Expected output:

```
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
...
```

> The `x` in field 2 means hashed password is in `/etc/shadow`.

```bash
# View shadow structure (requires root)
sudo head -3 /etc/shadow
```

Expected output:

```
root:$6$<salt>$<hash>:19000:0:99999:7:::
```

> Field format: `username:hashed_pwd:last_change:min:max:warn:inactive:expire:`

**Step 2 — Create users with specific settings**

```bash
# Create an auditor user (no home, no login shell)
sudo useradd -r -s /usr/sbin/nologin -c "Audit Service" auditor

# Create a regular user with home and bash
sudo useradd -m -s /bin/bash -c "Lab User" labuser303

# Verify creation
grep -E "^auditor:|^labuser303:" /etc/passwd
```

Expected output:

```
auditor:x:999:999:Audit Service:/home/auditor:/usr/sbin/nologin
labuser303:x:1001:1001:Lab User:/home/labuser303:/bin/bash
```

**Step 3 — Set and verify passwords**

```bash
echo "labuser303:SecurePass123!" | sudo chpasswd
sudo passwd -S labuser303
```

Expected output:

```
labuser303 P 03/21/2026 0 99999 7 -1
```

> `P` = password set; fields: min days, max days, warn days, inactive days

**Step 4 — Manage groups**

```bash
sudo groupadd security-team
sudo groupadd read-only-access

# Add labuser303 to both groups
sudo usermod -aG security-team,read-only-access labuser303

# Verify group membership
groups labuser303
id labuser303
```

Expected output:

```
labuser303 : labuser303 security-team read-only-access
uid=1001(labuser303) gid=1001(labuser303) groups=1001(labuser303),1002(security-team),1003(read-only-access)
```

**Step 5 — Account locking (audit-critical)**

```bash
# Lock the account
sudo passwd -l labuser303
sudo passwd -S labuser303
```

Expected output:

```
labuser303 L 03/21/2026 0 99999 7 -1
```

> `L` = locked. The shadow entry gets a `!` prefix on the hash.

```bash
# Verify the lock in shadow
sudo grep labuser303 /etc/shadow | cut -d: -f1-2
```

Expected output:

```
labuser303:!$6$...
```

```bash
# Unlock
sudo passwd -u labuser303
sudo passwd -S labuser303
```

**Step 6 — Password aging and expiry**

```bash
# Force password change on next login
sudo chage -d 0 labuser303

# Set max password age to 90 days, warn at 14
sudo chage -M 90 -W 14 labuser303

# Set account expiry date
sudo chage -E 2027-12-31 labuser303

# Review all aging info
sudo chage -l labuser303
```

Expected output:

```
Last password change                    : password must be changed
Password expires                        : password must be changed
Password inactive                       : never
Account expires                         : Dec 31, 2027
Minimum number of days between password change  : 0
Maximum number of days between password change  : 90
Number of days of warning before password expires: 14
```

**Step 7 — usermod operations**

```bash
# Change shell
sudo usermod -s /bin/sh labuser303

# Change comment (GECOS)
sudo usermod -c "Lab Security User" labuser303

# Lock and set expiry in one command
sudo usermod -L -e 2027-06-30 labuser303

grep labuser303 /etc/passwd
sudo chage -l labuser303
```

**Step 8 — Inspect /etc/group**

```bash
grep -E "^security-team:|^read-only-access:" /etc/group
```

Expected output:

```
security-team:x:1002:labuser303
read-only-access:x:1003:labuser303
```

### Validation Checklist

- [ ] Can read `/etc/passwd` and identify all 7 fields
- [ ] Can read `/etc/shadow` and identify hash algorithm from `$6$` (SHA-512) or `$y$` (yescrypt)
- [ ] Can lock/unlock accounts with `passwd -l` / `passwd -u`
- [ ] Can configure password aging with `chage`
- [ ] Understands difference between `useradd -r` (system account) and regular user
- [ ] Connects user management to `auditd` rules that track `useradd`/`usermod` syscalls (Lab 3)

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `useradd: user already exists` | User was created before | `userdel username` first |
| `usermod -aG` not working | Missing `-a` flag (append) | Always use `-aG` not just `-G` |
| `chpasswd` silently fails | Weak password policy (PAM) | Check `/etc/pam.d/common-password` |
| `passwd -S` shows `NP` | No password set | Set a password with `passwd` or `chpasswd` |

### Cleanup

```bash
sudo userdel -r labuser303 2>/dev/null || true
sudo userdel auditor 2>/dev/null || true
sudo groupdel security-team 2>/dev/null || true
sudo groupdel read-only-access 2>/dev/null || true
```

---

## WU-3: System Monitoring and Processes

**Girus Lab:** `linux-monitoramento-sistema` | **Duration:** 20 min | **Prepares you for:** 303 Lab 3 (auditd), Lab 7 (nmap/netstat)

### Launch

```bash
girus lab start linux-monitoramento-sistema
# Then open http://localhost:8000 and follow guided tasks in the browser terminal
```

### What You Will Practice

- Process inspection with `ps`, `top`, `pgrep`, `kill`
- Network connection monitoring with `ss` and `netstat`
- Log file analysis with `journalctl` and `/var/log/`
- Resource usage monitoring (CPU, memory, disk)
- Identifying suspicious processes and open ports — core audit skills

### Step-by-Step Guide (do these inside the Girus terminal)

**Step 1 — Process snapshot with ps**

```bash
# All processes, full format
ps aux | head -15
```

Expected output (truncated):

```
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root         1  0.0  0.1 167484 10244 ?        Ss   08:00   0:01 /sbin/init
root         2  0.0  0.0      0     0 ?        S    08:00   0:00 [kthreadd]
...
```

```bash
# Process tree (parent-child relationships)
ps auxf | head -30

# Find a specific process
pgrep -la ssh
pgrep -la cron
```

**Step 2 — Inspect a process in detail**

```bash
# Get sshd PID
SSHD_PID=$(pgrep sshd | head -1)
echo "sshd PID: $SSHD_PID"

# Full details
cat /proc/$SSHD_PID/status | head -20
cat /proc/$SSHD_PID/cmdline | tr '\0' ' ' && echo
ls -la /proc/$SSHD_PID/fd | head -10   # open file descriptors
```

Expected output (`/proc/PID/status` excerpt):

```
Name:   sshd
Umask:  0022
State:  S (sleeping)
Tgid:   <PID>
Pid:    <PID>
PPid:   1
...
```

**Step 3 — Network connections with ss**

```bash
# All listening TCP sockets
ss -tlnp
```

Expected output:

```
State    Recv-Q  Send-Q  Local Address:Port  Peer Address:Port  Process
LISTEN   0       128     0.0.0.0:22          0.0.0.0:*          users:(("sshd",pid=...,fd=3))
LISTEN   0       128     [::]:22             [::]:*             users:(("sshd",pid=...,fd=4))
```

```bash
# All connections (established + listening)
ss -tunap

# UDP sockets
ss -ulnp

# Summary
ss -s
```

**Step 4 — Port and socket audit (security-critical)**

```bash
# Find what process owns a port
ss -tlnp | grep :22
ss -tlnp | grep :80

# Identify unexpected listeners
ss -tlnp | awk 'NR>1 {print $5, $7}' | sort
```

> **303 exam note:** Knowing which process listens on which port is fundamental for network security audits. Unexpected listeners = potential backdoors.

**Step 5 — Resource monitoring**

```bash
# CPU and memory overview
free -h
```

Expected output:

```
               total        used        free      shared  buff/cache   available
Mem:            15Gi       3.2Gi       8.1Gi       512Mi       4.1Gi      11.5Gi
Swap:          2.0Gi          0B       2.0Gi
```

```bash
# Top CPU consumers
ps aux --sort=-%cpu | head -10

# Top memory consumers
ps aux --sort=-%mem | head -10

# Disk usage
df -h
du -sh /var/log/* 2>/dev/null | sort -rh | head -10
```

**Step 6 — Log analysis with journalctl**

```bash
# Recent system logs
journalctl -n 30 --no-pager

# Filter by service
journalctl -u ssh --no-pager -n 20

# Filter by priority (errors and above)
journalctl -p err --no-pager -n 20

# Show logs since boot
journalctl -b --no-pager -n 30

# Show failed units
systemctl --failed
```

**Step 7 — Traditional log files**

```bash
# Auth log (login attempts, sudo, su)
sudo tail -30 /var/log/auth.log 2>/dev/null || \
  sudo journalctl _COMM=sudo -n 20 --no-pager

# Syslog
sudo tail -20 /var/log/syslog 2>/dev/null || \
  sudo journalctl -n 20 --no-pager

# Failed login attempts
sudo grep "Failed password" /var/log/auth.log 2>/dev/null | tail -10 || \
  sudo journalctl _COMM=sshd | grep "Failed" | tail -10 --no-pager
```

**Step 8 — Process signals**

```bash
# Start a background process
sleep 9999 &
SLEEP_PID=$!
echo "sleep PID: $SLEEP_PID"

# Send signals
kill -SIGSTOP $SLEEP_PID    # pause
ps aux | grep $SLEEP_PID

kill -SIGCONT $SLEEP_PID    # resume
kill -SIGTERM $SLEEP_PID    # graceful terminate
sleep 1
kill -0 $SLEEP_PID 2>/dev/null && echo "still alive" || echo "terminated"
```

Expected output:

```
sleep PID: 12345
<process shown as 'T' state when stopped>
terminated
```

### Validation Checklist

- [ ] Can identify all listening ports and their owning processes using `ss -tlnp`
- [ ] Can read `/proc/PID/status` and `/proc/PID/cmdline` for process inspection
- [ ] Can filter `journalctl` by unit, priority, and time
- [ ] Can sort processes by CPU and memory with `ps aux --sort`
- [ ] Connects monitoring skills to `auditd` rule creation (Lab 3) — know what to watch for
- [ ] Can identify suspicious network listeners (Lab 7 — nmap context)

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `ss` shows no output | No network services running | Start `sshd`: `sudo systemctl start ssh` |
| `journalctl` permission denied | Not in `systemd-journal` group | Prefix with `sudo` |
| `/var/log/auth.log` missing | Kali uses journald by default | Use `sudo journalctl _COMM=sshd` |
| `kill: Operation not permitted` | Trying to kill root process as user | Use `sudo kill` for root processes |

### Cleanup

```bash
# Kill any leftover background jobs
kill $(jobs -p) 2>/dev/null || true
```

---

## Summary

| Warm-Up | Girus Lab | Key Skills Practiced | 303 Lab Link |
|---------|-----------|---------------------|-------------|
| WU-1 | `linux-permissoes-arquivos` | chmod, chown, SUID/SGID/sticky, find -perm | Lab 4 (AppArmor), Lab 5 (SELinux) |
| WU-2 | `linux-gerenciamento-usuarios` | useradd, usermod, chage, /etc/shadow, account locking | Lab 3 (auditd) |
| WU-3 | `linux-monitoramento-sistema` | ps, ss, journalctl, /proc inspection, signals | Lab 3, Lab 7 (nmap) |
