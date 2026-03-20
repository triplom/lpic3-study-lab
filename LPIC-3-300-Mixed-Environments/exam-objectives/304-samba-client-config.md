# Topic 304 — Samba Client Configuration

## Overview

This topic covers configuring Linux systems as Samba/AD domain members, integrating with PAM and NSS for authentication, SSSD, Kerberos configuration, and mounting CIFS shares.

---

## 304.1 — PAM and NSS Integration

### NSS (Name Service Switch)

NSS determines where to look up users, groups, hosts, etc.

```bash
# /etc/nsswitch.conf
passwd:     files sss          # For SSSD
group:      files sss
shadow:     files sss

# Or with Winbind
passwd:     files winbind
group:      files winbind

# Test NSS lookups
getent passwd alice            # Look up user
getent group "Domain Users"   # Look up group
getent hosts myserver         # Look up host
```

### PAM (Pluggable Authentication Modules)

```bash
# Key PAM files
/etc/pam.d/common-auth         # Authentication
/etc/pam.d/common-account      # Account validation
/etc/pam.d/common-session      # Session setup
/etc/pam.d/common-password     # Password changes

# /etc/pam.d/common-auth with SSSD
auth    [success=2 default=ignore]  pam_unix.so nullok_secure
auth    [success=1 default=ignore]  pam_sss.so use_first_pass
auth    requisite                   pam_deny.so
auth    required                    pam_permit.so

# /etc/pam.d/common-session (create home directory)
session optional pam_sss.so
session required pam_mkhomedir.so skel=/etc/skel umask=0022
```

---

## 304.2 — SSSD (System Security Services Daemon)

SSSD provides a unified interface for identity and authentication. It caches results for offline login capability.

```bash
# Install
apt install sssd sssd-tools libnss-sss libpam-sss adcli

# /etc/sssd/sssd.conf
[sssd]
domains = example.com
config_file_version = 2
services = nss, pam, sudo

[domain/example.com]
default_shell = /bin/bash
krb5_store_password_if_offline = True
cache_credentials = True
krb5_realm = EXAMPLE.COM
realmd_tags = manages-system joined-with-adcli
id_provider = ad
fallback_homedir = /home/%u@%d
ad_domain = example.com
use_fully_qualified_names = False     # alice instead of alice@example.com
ldap_id_mapping = True
access_provider = ad

# Permissions (sssd.conf must be 0600)
chmod 0600 /etc/sssd/sssd.conf

# Start SSSD
systemctl start sssd
systemctl enable sssd

# Join domain with realm (recommended)
apt install realmd
realm join --user=administrator example.com
realm list
realm leave example.com

# Join with adcli directly
adcli join example.com -U administrator
```

### SSSD Administration

```bash
# Force cache refresh
sss_cache -G                   # Invalidate group cache
sss_cache -U                   # Invalidate user cache
sss_cache -E                   # Invalidate everything

# Look up users/groups
id alice@example.com
id alice                        # If use_fully_qualified_names = False

# Debug mode
sssd --logger=stderr --debug-level=5

# Logs
journalctl -u sssd
/var/log/sssd/
```

---

## 304.3 — Kerberos Client Configuration

```bash
# Install
apt install krb5-user

# /etc/krb5.conf
[libdefaults]
    default_realm = EXAMPLE.COM
    forwardable = true
    renewable = true
    noaddresses = true

[realms]
    EXAMPLE.COM = {
        kdc = dc1.example.com
        admin_server = dc1.example.com
        default_domain = example.com
    }

[domain_realm]
    .example.com = EXAMPLE.COM
    example.com = EXAMPLE.COM

# Get a ticket
kinit alice@EXAMPLE.COM
kinit -l 8h alice@EXAMPLE.COM     # Ticket lifetime 8 hours

# List tickets
klist

# Renew ticket
kinit -R

# Destroy ticket
kdestroy

# Test Kerberos authentication
kvno host/server.example.com
```

---

## 304.4 — Mounting CIFS Shares

```bash
# Manual mount
mount -t cifs //server/share /mnt/share \
  -o username=alice,password=secret,domain=EXAMPLE

# With Kerberos ticket (no password needed)
mount -t cifs //server/share /mnt/share \
  -o sec=krb5,cruid=$(id -u)

# Mount options
# sec=ntlm      NTLM authentication (legacy)
# sec=ntlmv2    NTLMv2 (more secure)
# sec=krb5      Kerberos authentication
# sec=krb5i     Kerberos with integrity
# uid=1000      Map remote files to local UID
# gid=1000      Map remote files to local GID
# file_mode=0640
# dir_mode=0750

# /etc/fstab persistent mount
//server/share /mnt/share cifs credentials=/etc/samba/creds,uid=alice,gid=alice,_netdev 0 0

# /etc/samba/creds (mode 0600)
username=alice
password=secret
domain=EXAMPLE

# smbclient (CLI interaction)
smbclient //server/share -U alice
smbclient //server/share -k    # Kerberos
```

---

## 304.5 — Group Policy (GPO) on Linux

```bash
# Samba can apply some Windows GPOs to Linux clients
# Requires: samba-gpupdate or samba with GP support

# Check applicable GPOs
samba-gpupdate --rsop      # Resultant Set of Policy (dry run)

# Apply GPOs
samba-gpupdate

# GP-related smb.conf settings
[global]
   apply group policies = yes
```

---

## Practice Questions

1. Which PAM module creates home directories for domain users on first login?
   > `pam_mkhomedir.so`

2. What SSSD parameter makes domain users appear as `alice` instead of `alice@example.com`?
   > `use_fully_qualified_names = False`

3. What command invalidates all SSSD cache entries?
   > `sss_cache -E`

4. What CIFS mount option uses Kerberos for authentication (no password prompt)?
   > `sec=krb5` (with a valid Kerberos ticket from `kinit`)

5. What command joins a Linux system to an AD domain using the `realmd` tool?
   > `realm join --user=administrator example.com`
