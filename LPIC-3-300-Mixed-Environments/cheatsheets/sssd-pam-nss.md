# SSSD / PAM / NSS Cheatsheet — LPIC-3 300

## Architecture Overview

```
User login
    │
    ▼
PAM (Pluggable Auth Modules)         ← authentication stack
    │
    ▼
SSSD (System Security Services Daemon)
    ├── id_provider  → NSS (getent passwd/group)
    ├── auth_provider → Kerberos / LDAP / AD
    └── access_provider → access control rules
    │
    ▼
Backend: AD / LDAP / Kerberos / FreeIPA / local
```

---

## SSSD

### Key Files

| File | Purpose |
|------|---------|
| `/etc/sssd/sssd.conf` | Main config (mode 0600, owned root) |
| `/var/log/sssd/` | Per-domain and per-service logs |
| `/var/lib/sss/db/` | Cache databases |
| `/var/lib/sss/pipes/` | UNIX sockets |

### sssd.conf Structure

```ini
[sssd]
services = nss, pam, sudo
domains = EXAMPLE.COM
config_file_version = 2

[domain/EXAMPLE.COM]
id_provider = ad
auth_provider = ad
access_provider = ad
ad_domain = example.com
ad_server = dc01.example.com
krb5_realm = EXAMPLE.COM
cache_credentials = true
default_shell = /bin/bash
fallback_homedir = /home/%u@%d
use_fully_qualified_names = false    # use short names (user vs user@EXAMPLE.COM)
ldap_id_mapping = true               # auto-map UID/GID from AD SID

[nss]
homedir_substring = /home

[pam]
offline_credentials_expiration = 2   # days cached creds valid
```

### SSSD with FreeIPA

```ini
[domain/ipa.example.com]
id_provider = ipa
auth_provider = ipa
access_provider = ipa
ipa_domain = ipa.example.com
ipa_server = ipa01.ipa.example.com
krb5_realm = IPA.EXAMPLE.COM
cache_credentials = true
```

### SSSD with plain LDAP

```ini
[domain/ldap.example.com]
id_provider = ldap
auth_provider = ldap
ldap_uri = ldap://ldap.example.com
ldap_search_base = dc=example,dc=com
ldap_tls_reqcert = demand
ldap_tls_cacert = /etc/ssl/certs/ca.crt
```

### SSSD Commands

```bash
systemctl enable --now sssd
systemctl restart sssd
systemctl status sssd

# Invalidate cache (force fresh lookup)
sss_cache -E                          # clear everything
sss_cache -u username                 # clear specific user
sss_cache -g groupname                # clear specific group

# Debug: increase log level temporarily
sssd --logger=stderr -d 7             # level 0-9

# Check logs
journalctl -u sssd -f
tail -f /var/log/sssd/sssd_EXAMPLE.COM.log

# Test NSS via SSSD
getent passwd username
getent group groupname
id username
```

---

## realmd — Join AD/IPA Domain

```bash
# Discover domain
realm discover example.com

# Join AD domain
realm join -U administrator example.com
realm join --computer-ou="OU=Linux,DC=example,DC=com" example.com

# Join with specific client software
realm join --client-software=sssd example.com

# Leave domain
realm leave example.com

# Show current join status
realm list

# Permit/deny users
realm permit username@example.com
realm permit --all                    # permit all domain users
realm deny --all                      # deny all (lock down)
```

---

## NSS — Name Service Switch

### /etc/nsswitch.conf

```
passwd:     files sss
shadow:     files sss
group:      files sss
hosts:      files dns
networks:   files
services:   files sss
netgroup:   sss
automount:  sss
```

- `files` = /etc/passwd, /etc/group, etc.
- `sss` = SSSD
- `ldap` = direct LDAP (without SSSD)
- `winbind` = Winbind (Samba)
- `nis` = NIS/YP

### NSS Test Commands

```bash
getent passwd username               # lookup user
getent passwd                        # list all users (including SSSD)
getent group groupname               # lookup group
getent hosts hostname                # lookup host
getent services ssh                  # lookup service port
```

---

## PAM — Pluggable Authentication Modules

### Key Files

| Path | Purpose |
|------|---------|
| `/etc/pam.conf` | Old single-file config |
| `/etc/pam.d/` | Per-service config directory |
| `/etc/pam.d/common-auth` | Shared auth stack (Debian/Ubuntu) |
| `/etc/pam.d/system-auth` | Shared auth stack (RHEL/CentOS) |
| `/lib/security/` or `/lib64/security/` | PAM module objects (.so) |

### PAM Module Types (column 2)

| Type | When called |
|------|-------------|
| `auth` | Verify identity (password/token) |
| `account` | Account validity (expired? locked?) |
| `session` | Setup/teardown (mount homedirs, env) |
| `password` | Password change |

### PAM Control Flags (column 3)

| Flag | Meaning |
|------|---------|
| `required` | Must pass; failure continues stack but eventually fails |
| `requisite` | Must pass; failure stops stack immediately |
| `sufficient` | If passes, skip remaining (unless prior required failed) |
| `optional` | Failure ignored (unless only module) |
| `[success=N skip=N default=die]` | Complex control |

### Example /etc/pam.d/sshd

```
auth    required    pam_env.so
auth    sufficient  pam_unix.so nullok
auth    required    pam_sss.so use_authtok
account required    pam_unix.so
account sufficient  pam_localuser.so
account required    pam_sss.so
session required    pam_unix.so
session optional    pam_sss.so
session required    pam_mkhomedir.so skel=/etc/skel umask=0077
```

### Common PAM Modules

| Module | Purpose |
|--------|---------|
| `pam_unix.so` | Traditional /etc/passwd auth |
| `pam_sss.so` | SSSD auth |
| `pam_ldap.so` | Direct LDAP auth |
| `pam_krb5.so` | Direct Kerberos auth |
| `pam_winbind.so` | Winbind (Samba AD) auth |
| `pam_mkhomedir.so` | Create home dir on first login |
| `pam_access.so` | /etc/security/access.conf |
| `pam_limits.so` | /etc/security/limits.conf |
| `pam_env.so` | Set env from /etc/environment |
| `pam_tally2.so` | Login failure counting (legacy) |
| `pam_faillock.so` | Login failure / account locking |
| `pam_permit.so` | Always succeeds |
| `pam_deny.so` | Always fails |
| `pam_time.so` | Time-based access (/etc/security/time.conf) |

### pam_mkhomedir — Auto-create home dirs

```bash
# In /etc/pam.d/common-session:
session required pam_mkhomedir.so skel=/etc/skel umask=0077

# Or enable via authconfig (RHEL):
authconfig --enablemkhomedir --update
```

### pam_access — Access control

```
# /etc/security/access.conf format:
# permission : user/group : origin
+  : root : LOCAL
+  : @admins : ALL
-  : ALL : ALL
```

### authconfig / authselect (RHEL)

```bash
# RHEL 7 authconfig
authconfig --enablesssd --enablesssdauth --enablemkhomedir --update

# RHEL 8+ authselect
authselect list
authselect select sssd with-mkhomedir --force
authselect current
```

### pam-auth-update (Debian/Ubuntu)

```bash
pam-auth-update                      # interactive menu
pam-auth-update --enable mkhomedir
```

---

## Winbind (Samba Integration with PAM/NSS)

```ini
# /etc/samba/smb.conf
[global]
    security = ADS
    realm = EXAMPLE.COM
    workgroup = EXAMPLE
    winbind use default domain = yes
    winbind enum users = yes
    winbind enum groups = yes
    template homedir = /home/%U
    template shell = /bin/bash
    idmap config * : backend = tdb
    idmap config * : range = 3000-7999
    idmap config EXAMPLE : backend = ad
    idmap config EXAMPLE : range = 10000-999999
```

```bash
# Join domain
net ads join -U administrator

# Start Winbind
systemctl enable --now winbind

# Test Winbind
wbinfo -u                            # list users
wbinfo -g                            # list groups
wbinfo -a user%password              # test auth
wbinfo -i username                   # show user info
getent passwd EXAMPLE\\username      # via NSS

# NSS config for Winbind
# /etc/nsswitch.conf:
# passwd: files winbind
# group:  files winbind
```

---

## Troubleshooting Quick Reference

```bash
# SSSD not resolving users
sss_cache -E && systemctl restart sssd
getent passwd username

# Check SSSD domain connectivity
sssctl domain-status EXAMPLE.COM
sssctl user-checks username

# PAM debug
pamtester sshd username authenticate   # test PAM chain

# Check Kerberos ticket after SSSD login
klist

# See what NSS provider returns
getent passwd username
id username

# Check logs
journalctl -u sssd -n 50
tail -100 /var/log/sssd/sssd_EXAMPLE.COM.log
tail -100 /var/log/sssd/sssd_pam.log

# Fix permissions on sssd.conf
chmod 0600 /etc/sssd/sssd.conf
chown root:root /etc/sssd/sssd.conf
```

---

## Exam Quick Reference

| Task | Command/File |
|------|-------------|
| Join AD domain | `realm join example.com` |
| List joined domains | `realm list` |
| Flush SSSD cache | `sss_cache -E` |
| Test NSS lookup | `getent passwd user` |
| Auto-create homedirs | `pam_mkhomedir.so` in pam session |
| SSSD config | `/etc/sssd/sssd.conf` (mode 0600) |
| NSS config | `/etc/nsswitch.conf` |
| PAM per-service config | `/etc/pam.d/<service>` |
| Winbind user test | `wbinfo -a user%pass` |
