# Topic 303 — Samba Share Configuration

## Overview

This topic covers configuring Samba file shares with fine-grained access control, DFS (Distributed File System), print sharing, and CUPS integration.

---

## 303.1 — File Share Configuration

### Basic Share Types

```ini
# Public read-write share
[public]
   path = /srv/samba/public
   browseable = yes
   read only = no
   guest ok = yes
   create mask = 0664
   directory mask = 0775
   force group = smbusers

# Private user share
[private]
   path = /srv/samba/private
   browseable = no
   read only = no
   valid users = alice bob @team
   write list = alice
   create mask = 0660
   directory mask = 0770

# Read-only share with write list exception
[docs]
   path = /srv/docs
   read only = yes
   write list = @editors
   valid users = @staff @editors
```

### Advanced Share Parameters

```ini
# Hide unreadable files
hide unreadable = yes

# Follow symlinks
follow symlinks = yes
wide links = no          # Security: don't allow links outside share

# Prevent file deletion
delete readonly = no

# Recycle bin
vfs objects = recycle
recycle:repository = .recycle
recycle:keeptree = yes
recycle:versions = yes
recycle:maxsize = 0       # No size limit (0 = unlimited)

# Audit logging
vfs objects = full_audit
full_audit:prefix = %u|%I|%m|%S
full_audit:success = mkdir rename unlink rmdir pwrite
full_audit:failure = connect
full_audit:facility = LOCAL7
full_audit:priority = NOTICE

# Shadow copies (VSS-compatible)
vfs objects = shadow_copy2
shadow:snapdir = .snapshots
shadow:basedir = /srv/samba
shadow:sort = desc
```

---

## 303.2 — Windows ACLs with Samba

Samba can store Windows-style ACLs using extended attributes.

```ini
# Enable Windows ACL support
[global]
   vfs objects = acl_xattr
   map acl inherit = yes
   store dos attributes = yes

[secured]
   path = /srv/secured
   read only = no
   valid users = @domain_users
```

```bash
# Set filesystem ACLs using samba-tool or Windows Explorer
# From Linux: use samba-tool ntacl
samba-tool ntacl show /srv/secured/
samba-tool ntacl set "O:DAG:DAD:(A;OICI;FA;;;DA)(A;OICI;FA;;;SY)" /srv/secured/

# Ensure xattr support on filesystem
# /etc/fstab: add 'user_xattr' mount option for ext4
# (xfs supports xattr by default)
tune2fs -l /dev/sdb1 | grep features  # Check ext4 features
```

---

## 303.3 — DFS (Distributed File System)

Samba supports Microsoft DFS, allowing share namespaces that span multiple servers.

```ini
# Enable DFS in smb.conf
[global]
   host msdfs = yes

# DFS share (root)
[dfs_share]
   path = /srv/dfs
   msdfs root = yes
   msdfs proxy = no
   read only = no
```

```bash
# Create DFS proxy links
mkdir /srv/dfs
ln -s msdfs:server1\\data /srv/dfs/data
ln -s msdfs:server1\\data,server2\\data /srv/dfs/data_replicated  # Failover

# List DFS links
ls -la /srv/dfs/
```

---

## 303.4 — Print Shares with CUPS

```bash
# Install CUPS and Samba printing
apt install cups cups-client printer-driver-foo2zjs

# Basic CUPS setup
systemctl start cups
systemctl enable cups

# Add printer (command line)
lpadmin -p MyPrinter -E -v socket://192.168.1.50:9100 -m drv:///sample.drv/generic.ppd
lpadmin -p MyPrinter -o media=A4

# smb.conf print configuration
[global]
   printing = cups
   printcap name = cups
   load printers = yes

[printers]
   comment = All Printers
   path = /var/spool/samba
   browseable = no
   printable = yes
   guest ok = yes
   read only = yes
   create mask = 0700

[print$]
   comment = Printer Drivers
   path = /var/lib/samba/printers
   browseable = yes
   read only = yes
   write list = root @wheel
```

```bash
# CUPS management commands
lpstat -s          # Show scheduler status
lpstat -t          # All status
lpr -P MyPrinter document.txt    # Print
lpq -P MyPrinter                 # Queue status
lprm -P MyPrinter 123            # Remove job
cupsaccept MyPrinter             # Accept jobs
cupsreject MyPrinter             # Reject jobs
cupsenable MyPrinter             # Enable printing
cupsdisable MyPrinter            # Disable printing
```

---

## 303.5 — smbstatus & Monitoring

```bash
# Show active Samba connections
smbstatus

# Show shares only
smbstatus --shares

# Show locked files
smbstatus --locks

# Show processes
smbstatus --processes

# Show version
smbstatus --version
```

---

## Practice Questions

1. Which smb.conf parameter allows specific users to write to a read-only share?
   > `write list`

2. What VFS object must be listed in `vfs objects` to store Windows ACLs in extended attributes?
   > `acl_xattr`

3. What smb.conf global parameter must be set to `yes` to enable DFS root shares?
   > `host msdfs = yes`

4. What is the function of the `[print$]` share?
   > It serves printer driver files to Windows clients for automatic driver installation

5. Which command shows all active Samba locks and open files?
   > `smbstatus --locks` (or `smbstatus` for all info)
