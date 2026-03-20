# Topic 333 — Access Control

## Overview

This topic covers three layers of Linux access control: traditional DAC (Discretionary Access Control) including POSIX ACLs and extended attributes, and Mandatory Access Control (MAC) via SELinux and AppArmor.

---

## 333.1 — Discretionary Access Control (DAC)

### Standard Unix Permissions

```bash
# Permission bits: owner/group/other × read/write/execute
ls -l /etc/passwd
# -rw-r--r-- 1 root root 3401 Jan 1 00:00 /etc/passwd
# ^  ^  ^
# |  |  other: r--
# |  group: r--
# owner: rw-

chmod 644 file.txt          # Symbolic: rw-r--r--
chmod u+x,g-w file.txt      # Relative changes
chmod o= file.txt           # Remove all other permissions

# Special bits
chmod u+s binary            # SUID — runs as file owner
chmod g+s directory         # SGID — new files inherit group
chmod +t /tmp               # Sticky bit — only owner can delete
```

### POSIX ACLs

ACLs extend the standard 3-bit model to support fine-grained per-user/per-group permissions.

```bash
# View ACLs
getfacl /data/project

# Set ACL for a specific user
setfacl -m u:alice:rwx /data/project
setfacl -m u:bob:r-x /data/project

# Set ACL for a specific group
setfacl -m g:developers:rwx /data/project

# Remove a user's ACL entry
setfacl -x u:alice /data/project

# Remove all ACL entries (revert to standard permissions)
setfacl -b /data/project

# Default ACLs (inherited by new files/dirs)
setfacl -d -m u:alice:rwx /data/project

# Recursive ACL setting
setfacl -R -m u:alice:rwx /data/project

# Copy ACLs between files
getfacl file1 | setfacl --set-file=- file2

# Backup and restore ACLs
getfacl -R /data > acls.txt
setfacl --restore=acls.txt
```

**ACL output explained:**
```
# file: /data/project
# owner: root
# group: staff
user::rwx           ← file owner
user:alice:rwx      ← named user
group::r-x          ← owning group
group:developers:rw-← named group
mask::rwx           ← effective permission mask
other::r-x          ← everyone else
```

### Extended Attributes (xattr)

```bash
# View extended attributes
getfattr -d file.txt
attr -l file.txt

# Set an extended attribute
setfattr -n user.comment -v "confidential" file.txt
attr -s description -V "project file" file.txt

# Remove an extended attribute
setfattr -x user.comment file.txt

# Namespaces: user, trusted, security, system
# user.*   — set by regular users (if filesystem supports)
# security.* — used by SELinux
# trusted.* — requires CAP_SYS_ADMIN
```

---

## 333.2 — SELinux

### Core Concepts

| Concept | Description |
|---------|-------------|
| Subject | Process attempting an action |
| Object | File, socket, process being acted upon |
| Context | Security label: `user:role:type:level` |
| Policy | Rules defining allowed subject→object transitions |
| Type Enforcement | Primary SELinux mechanism (type = domain for processes) |
| AVC | Access Vector Cache — logs denied access |

### SELinux Modes

```bash
# Check current mode
getenforce        # Enforcing / Permissive / Disabled
sestatus          # Detailed status

# Change mode at runtime
setenforce 1      # Enforcing
setenforce 0      # Permissive (logs but does not block)

# Persistent mode in /etc/selinux/config (or /etc/sysconfig/selinux)
SELINUX=enforcing   # enforcing | permissive | disabled
```

### Working with Contexts

```bash
# View context of files
ls -Z /var/www/html/
# -rw-r--r--. root root system_u:object_r:httpd_sys_content_t:s0 index.html

# View context of processes
ps auxZ | grep httpd

# Change file context
chcon -t httpd_sys_content_t /var/www/html/index.html
chcon -R -t httpd_sys_content_t /var/www/html/

# Restore default context (from policy)
restorecon -v /var/www/html/index.html
restorecon -Rv /var/www/html/

# Set persistent file context (survives restorecon)
semanage fcontext -a -t httpd_sys_content_t "/data/web(/.*)?"
restorecon -Rv /data/web/
```

### SELinux Booleans

```bash
# List all booleans
getsebool -a

# Get specific boolean
getsebool httpd_can_network_connect

# Set boolean (runtime only)
setsebool httpd_can_network_connect on

# Set boolean persistently
setsebool -P httpd_can_network_connect on

# Useful booleans
httpd_can_network_connect      # Apache can make outbound connections
httpd_enable_homedirs          # Apache can serve ~/public_html
ftp_home_dir                   # FTP can access home dirs
ssh_sysadm_login               # SSH admins can log in as sysadm_r
```

### Troubleshooting SELinux Denials

```bash
# View AVC denials
grep "avc:.*denied" /var/log/audit/audit.log

# Get human-readable explanation and fix suggestions
audit2why < /var/log/audit/audit.log

# Generate policy module from denials
audit2allow -a -M mymodule
semodule -i mymodule.pp

# List installed policy modules
semodule -l
```

---

## 333.3 — AppArmor

### Core Concepts

| Concept | Description |
|---------|-------------|
| Profile | Per-executable policy defining allowed access |
| Enforce mode | Blocks policy violations; logs them |
| Complain mode | Logs violations but does not block |
| Abstraction | Reusable policy snippets (e.g., `/etc/apparmor.d/abstractions/`) |

### AppArmor Commands

```bash
# Check AppArmor status
aa-status
apparmor_status

# Load a profile
apparmor_parser -r /etc/apparmor.d/usr.sbin.nginx

# Put a profile in enforce mode
aa-enforce /etc/apparmor.d/usr.sbin.nginx

# Put a profile in complain mode (for testing/debugging)
aa-complain /etc/apparmor.d/usr.sbin.nginx

# Disable a profile
aa-disable /etc/apparmor.d/usr.sbin.nginx

# Generate a new profile interactively
aa-genprof /usr/sbin/myapp   # Run the app during profiling, then save

# Scan logs and add missing rules
aa-logprof

# List profiles and modes
aa-status
```

### Profile Syntax

```
# /etc/apparmor.d/usr.sbin.nginx

#include <tunables/global>

/usr/sbin/nginx {
  #include <abstractions/base>
  #include <abstractions/nameservice>

  capability net_bind_service,
  capability setuid,
  capability setgid,

  /usr/sbin/nginx mr,          # read + mmap
  /etc/nginx/** r,             # read config
  /var/www/html/** r,          # read web content
  /var/log/nginx/*.log w,      # write logs
  /run/nginx.pid rw,           # read/write PID file

  network tcp,                 # TCP networking

  deny /etc/shadow r,          # explicit deny
}
```

**Permission flags:**
| Flag | Meaning |
|------|---------|
| `r` | read |
| `w` | write |
| `x` | execute |
| `m` | mmap (memory map) |
| `k` | file locking |
| `l` | link |
| `ix` | inherit profile on exec |
| `px` | switch to target profile on exec |
| `Cx` | run child in its own profile |

### AppArmor Logs

```bash
# View AppArmor audit messages
grep apparmor /var/log/syslog
grep apparmor /var/log/kern.log

# Example denied message
# apparmor="DENIED" operation="open" profile="/usr/sbin/nginx"
# name="/etc/shadow" pid=1234 comm="nginx" ...
```

---

## SELinux vs AppArmor Comparison

| Feature | SELinux | AppArmor |
|---------|---------|----------|
| Policy basis | Labels (security contexts) | File paths |
| Complexity | High | Lower |
| Default in | RHEL/Fedora/CentOS | Ubuntu/Debian/Kali |
| Profile location | `/etc/selinux/` | `/etc/apparmor.d/` |
| Troubleshooting | `audit2why`, `audit2allow` | `aa-logprof`, syslog |
| Runtime mode change | `setenforce` | `aa-enforce`/`aa-complain` |

---

## Practice Questions

1. A file has ACL `user:bob:r-x` but `getfacl` shows `mask::r--`. What is Bob's effective permission?
   > `r--` — the mask limits effective permissions (ACL entry ANDed with mask)

2. After moving a file to `/var/www/html/` by copying from `/home/`, the web server cannot read it. SELinux is enforcing. What is the likely fix?
   > `restorecon -v /var/www/html/file.html` to restore the correct `httpd_sys_content_t` context

3. Which AppArmor command transitions a profile from complain to enforce mode?
   > `aa-enforce /etc/apparmor.d/<profile>`

4. What does `semanage fcontext` do that `chcon` does not?
   > `semanage fcontext` sets a persistent context mapping in the SELinux policy database; `chcon` sets the context on the file but it is overwritten by `restorecon`

5. Which file stores the persistent SELinux mode setting?
   > `/etc/selinux/config` (the `SELINUX=` line)
