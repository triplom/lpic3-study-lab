# Topic 302 — Samba and Active Directory

## Overview

This topic covers setting up Samba as an Active Directory Domain Controller, integrating Linux systems as AD domain members, and managing Kerberos authentication.

---

## 302.1 — Samba as AD Domain Controller

### Provision a Samba AD DC

```bash
# Install
apt install samba samba-ad-dc krb5-user winbind

# Stop and disable classic services
systemctl stop smbd nmbd winbind
systemctl disable smbd nmbd winbind
systemctl unmask samba-ad-dc

# Provision the domain (interactive)
samba-tool domain provision \
  --use-rfc2307 \
  --realm=EXAMPLE.COM \
  --domain=EXAMPLE \
  --adminpass='Admin@12345' \
  --server-role=dc \
  --dns-backend=SAMBA_INTERNAL

# Start Samba AD DC
systemctl start samba-ad-dc
systemctl enable samba-ad-dc

# Verify
samba-tool domain level show
samba-tool fsmo show
```

### Key Generated Files

```
/etc/samba/smb.conf               ← Auto-generated (do not manually edit much)
/var/lib/samba/private/krb5.conf  ← Kerberos config (copy to /etc/krb5.conf)
/var/lib/samba/private/secrets.ldb ← DC secrets
```

---

## 302.2 — FSMO Roles

| Role | Count | Purpose |
|------|-------|---------|
| PDC Emulator | 1 per domain | Password sync, time master, GPO editing |
| RID Master | 1 per domain | Allocates RID pools for SID creation |
| Infrastructure Master | 1 per domain | Maintains cross-domain references |
| Schema Master | 1 per forest | Controls AD schema changes |
| Domain Naming Master | 1 per forest | Controls adding/removing domains |

```bash
# Show FSMO role holders
samba-tool fsmo show

# Transfer a role
samba-tool fsmo transfer --role=pdc

# Seize a role (when holder is offline)
samba-tool fsmo seize --role=rid
```

---

## 302.3 — Samba AD Administration

```bash
# User management
samba-tool user create alice 'Alice@Pass1'
samba-tool user setpassword alice --newpassword='NewPass1'
samba-tool user disable alice
samba-tool user enable alice
samba-tool user delete alice
samba-tool user list
samba-tool user show alice

# Group management
samba-tool group add engineers
samba-tool group addmembers engineers alice,bob
samba-tool group removemembers engineers alice
samba-tool group list
samba-tool group listmembers engineers

# Computer accounts
samba-tool computer list

# DNS management
samba-tool dns serverinfo localhost
samba-tool dns query localhost example.com @ ALL
samba-tool dns add localhost example.com web A 192.168.1.10
samba-tool dns delete localhost example.com web A 192.168.1.10

# Domain info
samba-tool domain info 127.0.0.1
samba-tool domain level show

# Time sync (AD DCs must have accurate time)
net time set -S localhost
```

---

## 302.4 — DNS for Samba AD

Samba AD requires DNS to function. Options:

| Backend | Pros | Cons |
|---------|------|------|
| SAMBA_INTERNAL | Easy setup; no BIND needed | Less flexible |
| BIND9_DLZ | Full BIND features; dynamic updates | More complex |
| NONE | Manual DNS management | Manual work |

```bash
# Verify DNS is working
host -t SRV _kerberos._tcp.example.com localhost
host -t SRV _ldap._tcp.example.com localhost
host -t A dc1.example.com localhost

# DNS with BIND9_DLZ
# /etc/bind/named.conf.local additions:
dlz "example.com" {
    database "dlopen /usr/lib/x86_64-linux-gnu/samba/bind9/dlz_bind9_12.so";
};
```

---

## 302.5 — Kerberos

```bash
# /etc/krb5.conf (copy from /var/lib/samba/private/krb5.conf)
[libdefaults]
    default_realm = EXAMPLE.COM
    dns_lookup_realm = false
    dns_lookup_kdc = true

[realms]
    EXAMPLE.COM = {
        kdc = dc1.example.com
        admin_server = dc1.example.com
    }

[domain_realm]
    .example.com = EXAMPLE.COM
    example.com = EXAMPLE.COM

# Get a Kerberos ticket
kinit administrator@EXAMPLE.COM
kinit alice@EXAMPLE.COM

# List tickets
klist

# Destroy tickets
kdestroy

# Verify Kerberos is working against Samba DC
kinit administrator@EXAMPLE.COM
smbclient //dc1.example.com/netlogon -k
```

---

## 302.6 — Winbind (Domain Member)

Winbind maps Windows domain identities to Unix UIDs/GIDs.

```bash
# smb.conf for domain member
[global]
   workgroup = EXAMPLE
   realm = EXAMPLE.COM
   security = ADS
   winbind use default domain = yes
   winbind enum users = yes
   winbind enum groups = yes
   idmap config * : backend = tdb
   idmap config * : range = 3000-7999
   idmap config EXAMPLE : backend = rid
   idmap config EXAMPLE : range = 10000-99999

# Join the domain
net ads join -U administrator

# Start Winbind
systemctl start winbind

# Test Winbind
wbinfo -u              # List domain users
wbinfo -g              # List domain groups
wbinfo -a user%pass    # Test authentication
wbinfo -i alice        # Get user info (UID mapping)
wbinfo -n EXAMPLE\\alice  # Translate name to SID
wbinfo -s S-1-5-...    # Translate SID to name

# NSS integration
# /etc/nsswitch.conf
passwd:    files winbind
group:     files winbind
shadow:    files

# Test NSS
getent passwd alice
getent group "Domain Users"
```

---

## 302.7 — net and smbclient

```bash
# Domain operations (net)
net ads info              # AD domain info
net ads status            # Machine account status
net ads join -U admin     # Join AD domain
net ads leave -U admin    # Leave AD domain
net ads testjoin          # Verify domain membership
net rpc rights grant "EXAMPLE\Domain Admins" SeMachineAccountPrivilege -U admin

# smbclient — browse and interact with shares
smbclient -L //server -N              # List shares (anonymous)
smbclient -L //server -U alice        # List shares (authenticated)
smbclient //server/share -U alice     # Connect to share

# Inside smbclient session
ls                   # List files
cd <dir>             # Change directory
get <file>           # Download file
put <file>           # Upload file
mget *.txt           # Download multiple
mput *.txt           # Upload multiple
recurse              # Toggle recursive mode
prompt               # Toggle confirmation
```

---

## Practice Questions

1. What `samba-tool` command shows which DC holds each FSMO role?
   > `samba-tool fsmo show`

2. How many FSMO roles exist in a single-domain forest?
   > 5 (PDC Emulator, RID Master, Infrastructure Master, Schema Master, Domain Naming Master)

3. What Winbind configuration backend maps Windows RIDs to Linux UIDs algorithmically?
   > `rid` (e.g., `idmap config DOMAIN : backend = rid`)

4. What command verifies that the current machine is properly joined to an AD domain?
   > `net ads testjoin`

5. The Kerberos realm must match what format in Samba AD configuration?
   > Uppercase, e.g., `EXAMPLE.COM` (uppercase form of the DNS domain)
