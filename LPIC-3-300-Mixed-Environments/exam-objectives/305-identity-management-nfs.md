# Topic 305 — Linux Identity Management & NFS

## Overview

This topic covers FreeIPA (an integrated identity management solution), NFSv4 with Kerberos, and AD trust relationships.

---

## 305.1 — FreeIPA

FreeIPA integrates LDAP (389-ds), Kerberos (MIT KDC), DNS, and certificate management into a single platform. It is Red Hat/Fedora's answer to Active Directory for Linux environments.

### Key Components

| Component | Function |
|-----------|---------|
| 389-ds | LDAP directory server |
| MIT Kerberos KDC | Authentication |
| Dogtag | Certificate Authority (CA) |
| Bind/named | DNS |
| SSSD | Client-side authentication |
| Web UI | https://ipa.example.com/ |

### Installation

```bash
# On RHEL/Fedora/CentOS (primary platform)
dnf install ipa-server ipa-server-dns
ipa-server-install \
  --realm=EXAMPLE.COM \
  --ds-password=DirManagerPass \
  --admin-password=AdminPass \
  --setup-dns \
  --forwarder=8.8.8.8

# On Debian/Ubuntu (client only)
apt install freeipa-client sssd

# Configure client
ipa-client-install \
  --server=ipa.example.com \
  --domain=example.com \
  --principal=admin \
  --password=AdminPass
```

### FreeIPA Management (ipa CLI)

```bash
# Authenticate
kinit admin

# User management
ipa user-add alice --first=Alice --last=Smith --password
ipa user-mod alice --title="Developer"
ipa user-disable alice
ipa user-enable alice
ipa user-del alice
ipa user-find
ipa user-show alice

# Group management
ipa group-add engineers --desc="Engineering Team"
ipa group-add-member engineers --users=alice,bob
ipa group-remove-member engineers --users=alice
ipa group-find
ipa group-show engineers

# Host management
ipa host-add client.example.com --ip-address=192.168.1.100
ipa host-del client.example.com

# Service management (for Kerberos service tickets)
ipa service-add nfs/nfsserver.example.com
ipa service-show nfs/nfsserver.example.com

# HBAC (Host-Based Access Control)
ipa hbacrule-add allow-engineers-to-servers --servicecat=all
ipa hbacrule-add-user allow-engineers-to-servers --groups=engineers
ipa hbacrule-add-host allow-engineers-to-servers --hosts=server1.example.com

# Sudo rules
ipa sudorule-add engineers-sudo --cmdcat=all --hostcat=all
ipa sudorule-add-user engineers-sudo --groups=engineers

# DNS management
ipa dnszone-add example.com
ipa dnsrecord-add example.com web --a-rec=192.168.1.10
ipa dnsrecord-del example.com web --a-rec=192.168.1.10

# Certificates (IPA CA)
ipa cert-request --principal=host/client.example.com client.csr
ipa cert-show <serial>
ipa cert-revoke <serial> --revocation-reason=0
```

### IPA Web Interface

```
https://ipa.example.com/
Username: admin
Password: <admin_password>
```

---

## 305.2 — AD Trust with FreeIPA

FreeIPA can establish a cross-realm trust with Active Directory, allowing AD users to access IPA resources.

```bash
# Prerequisites on IPA server
ipa-adtrust-install --netbios-name=IPADOMAIN

# Create trust with AD
ipa trust-add --type=ad ad.example.com \
  --admin=Administrator \
  --password

# List trusts
ipa trust-find
ipa trust-show ad.example.com

# Show trust topology
ipa topologysuffix-show domain

# Allow AD users to log into IPA systems
# Create an external group for AD users
ipa group-add ad-admins-external --external
ipa group-add-member ad-admins-external --external "AD\Domain Admins"

# Create POSIX group referencing external group
ipa group-add ad-admins-posix
ipa group-add-member ad-admins-posix --groups=ad-admins-external
```

---

## 305.3 — NFSv4

NFSv4 is the current NFS version with improved security (mandatory Kerberos support), stateful protocol, and ACL support.

### NFS vs NFSv4

| Feature | NFSv3 | NFSv4 |
|---------|-------|-------|
| Stateful | No | Yes |
| Security | AUTH_SYS only | Kerberos mandatory support |
| Port | Multiple (mountd, etc.) | Single (TCP 2049) |
| ACLs | No | Yes (NFSv4 ACLs) |
| Locking | Separate lockd/statd | Built in |

### NFS Server Setup

```bash
# Install
apt install nfs-kernel-server

# /etc/exports
/srv/nfs         192.168.1.0/24(rw,sync,no_subtree_check)
/srv/nfs/public  *(ro,sync,no_root_squash)

# With Kerberos (NFSv4 + GSSAPI)
/srv/nfs         192.168.1.0/24(rw,sync,sec=krb5p,no_subtree_check)
# sec=krb5   = Kerberos authentication (integrity not guaranteed)
# sec=krb5i  = Kerberos + integrity
# sec=krb5p  = Kerberos + privacy (encryption) — most secure

# Export management
exportfs -a           # Export all from /etc/exports
exportfs -r           # Re-read /etc/exports
exportfs -v           # Show current exports
exportfs -u client:/path   # Un-export

# NFS service
systemctl start nfs-kernel-server
systemctl enable nfs-kernel-server
```

### NFS Client

```bash
# Show exports from server
showmount -e nfsserver
showmount -a nfsserver    # Show all mounts

# Mount NFSv4
mount -t nfs4 nfsserver:/srv/nfs /mnt/nfs
mount -t nfs4 -o sec=krb5p nfsserver:/srv/nfs /mnt/nfs

# /etc/fstab persistent mount
nfsserver:/srv/nfs /mnt/nfs nfs4 sec=krb5p,_netdev,auto 0 0

# Unmount
umount /mnt/nfs
```

### Kerberos for NFS

```bash
# Register NFS service principal in IPA
ipa service-add nfs/nfsserver.example.com

# Get and store the keytab
ipa-getkeytab -s ipa.example.com \
  -p nfs/nfsserver.example.com \
  -k /etc/krb5.keytab

# On clients: enable gssd (GSSAPI daemon)
systemctl start gssd
systemctl enable gssd

# /etc/idmapd.conf (UID/GID mapping for NFSv4)
[General]
Verbosity = 0
Pipefs-Directory = /run/rpc_pipefs
Domain = example.com

[Mapping]
Nobody-User = nobody
Nobody-Group = nogroup

# Restart idmapd
systemctl restart nfs-idmapd
```

---

## Practice Questions

1. Which FreeIPA command creates a cross-realm trust with Active Directory?
   > `ipa trust-add --type=ad ad.example.com --admin=Administrator --password`

2. What NFSv4 security option provides Kerberos authentication with full encryption?
   > `sec=krb5p`

3. Which FreeIPA feature controls which users can log into which hosts with which services?
   > HBAC (Host-Based Access Control) rules (`ipa hbacrule-*`)

4. What daemon on NFS clients handles GSSAPI/Kerberos authentication for NFSv4?
   > `gssd` (rpc.gssd)

5. In FreeIPA, what is the difference between an external group and a POSIX group?
   > An external group holds references to AD users/groups (no POSIX attributes); a POSIX group has UID/GID and is used for Linux access. They are linked: external group → POSIX group.
