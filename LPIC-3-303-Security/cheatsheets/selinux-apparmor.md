# SELinux & AppArmor Quick Reference

## SELinux

### Status & Mode
```bash
getenforce                            # Enforcing / Permissive / Disabled
sestatus                              # Full status
setenforce 1                          # Enforcing (runtime)
setenforce 0                          # Permissive (runtime)

# Persistent mode
/etc/selinux/config
  SELINUX=enforcing   # or permissive / disabled
```

### Contexts
```bash
ls -Z /var/www/html/                  # File contexts
ps auxZ                               # Process contexts
id -Z                                 # Current user context

# Change context (runtime only)
chcon -t httpd_sys_content_t file.html
chcon -R -t httpd_sys_content_t /var/www/html/

# Restore to policy default (survives restorecon)
restorecon -v file.html
restorecon -Rv /var/www/html/

# Set persistent context
semanage fcontext -a -t httpd_sys_content_t "/data/web(/.*)?"
restorecon -Rv /data/web/

# List fcontext rules
semanage fcontext -l | grep httpd
```

### Booleans
```bash
getsebool -a                          # List all booleans
getsebool httpd_can_network_connect   # Get specific
setsebool httpd_can_network_connect on          # Runtime
setsebool -P httpd_can_network_connect on       # Persistent

# Useful booleans (memorize for exam)
httpd_can_network_connect            # Apache → outbound TCP
httpd_enable_homedirs                # Apache → ~/public_html
ftp_home_dir                         # FTP → home dirs
ssh_sysadm_login                     # SSH as sysadm_r
allow_execstack                      # Allow exec of stack memory
```

### Troubleshooting
```bash
# View denials
grep "avc:.*denied" /var/log/audit/audit.log

# Human-readable explanation
audit2why < /var/log/audit/audit.log

# Generate + install policy fix
audit2allow -a -M myfix
semodule -i myfix.pp

# List installed modules
semodule -l

# Disable/enable module
semodule -d mymodule
semodule -e mymodule
```

### SELinux Users & Roles
```bash
semanage user -l                      # List SELinux users
semanage login -l                     # List Linux user → SELinux user mappings
semanage login -a -s staff_u alice    # Map alice to staff_u
```

---

## AppArmor

### Status & Control
```bash
aa-status                             # Show all profiles + modes
apparmor_status                       # Same as above

# Modes
aa-enforce /etc/apparmor.d/profile    # Enforce mode
aa-complain /etc/apparmor.d/profile   # Complain (log only)
aa-disable /etc/apparmor.d/profile    # Disable profile

# Load / reload profile
apparmor_parser -r /etc/apparmor.d/profile
apparmor_parser -R /etc/apparmor.d/profile    # Remove
```

### Profile Locations
```
/etc/apparmor.d/              ← Active profiles
/etc/apparmor.d/abstractions/ ← Reusable snippets
/etc/apparmor.d/tunables/     ← Variables (e.g., @{HOME})
/var/cache/apparmor/          ← Compiled cache
```

### Profile Syntax Cheatsheet
```
/path/to/binary {
  #include <abstractions/base>
  capability net_bind_service,        ← Linux capability
  network tcp,                        ← Networking
  /etc/myapp/** r,                    ← Read config
  /var/log/myapp/*.log w,             ← Write logs
  /usr/bin/myapp mr,                  ← Execute (mmap)
  /tmp/ rw,                           ← Read/write dir
  deny /etc/shadow r,                 ← Explicit deny
}
```

### Permission Flags
| Flag | Meaning |
|------|---------|
| `r` | read |
| `w` | write (implies append) |
| `a` | append only |
| `x` | execute |
| `m` | mmap with PROT_EXEC |
| `k` | file locking |
| `l` | link |
| `ix` | inherit current profile on exec |
| `px` | switch to named profile on exec |
| `ux` | unconfined execute (dangerous) |

### Workflow: Create New Profile
```bash
# 1. Generate skeleton profile while running the app
aa-genprof /usr/sbin/myapp

# 2. (In another terminal) Run the application through its normal operations

# 3. Back in aa-genprof: press S to scan logs, F to finish

# 4. Review generated profile
cat /etc/apparmor.d/usr.sbin.myapp

# 5. Put in enforce mode
aa-enforce /etc/apparmor.d/usr.sbin.myapp

# 6. If denials occur in production
aa-logprof     # Scans logs and suggests profile additions
```

### Logs
```bash
grep apparmor /var/log/syslog
grep apparmor /var/log/kern.log
journalctl | grep apparmor

# Key fields in a denial log entry:
# apparmor="DENIED" operation="open" profile="..." name="..." comm="..."
```
