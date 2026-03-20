# Hands-On Labs — LPIC-3 300 (Mixed Environments)

All labs run on **Kali Linux** using packages available via `apt`.  
Most labs use **loop devices or Docker** — no extra VMs needed.

---

## Prerequisites

```bash
sudo apt update
sudo apt install -y samba samba-common-bin smbclient \
  winbind libpam-winbind libnss-winbind krb5-user \
  sssd sssd-tools realmd adcli \
  nfs-kernel-server nfs-common \
  freeipa-client ldap-utils \
  pamtester
```

---

## Lab 1 — Samba Standalone File Server

**Objective:** Configure a Samba share accessible by guest and authenticated users.  
**Topics:** 301, 303

```bash
# Step 1: Backup and reset smb.conf
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.bak
sudo tee /etc/samba/smb.conf > /dev/null <<'EOF'
[global]
    workgroup = WORKGROUP
    server string = Kali Samba Server
    security = user
    map to guest = Bad User
    log file = /var/log/samba/%m.log
    max log size = 50
    dns proxy = no

[public]
    comment = Public Share (no auth)
    path = /srv/samba/public
    browseable = yes
    read only = no
    guest ok = yes
    create mask = 0644
    directory mask = 0755

[private]
    comment = Private Share (auth required)
    path = /srv/samba/private
    browseable = yes
    read only = no
    valid users = sambauser
    create mask = 0640
    directory mask = 0750
EOF

# Step 2: Create directories
sudo mkdir -p /srv/samba/public /srv/samba/private
sudo chmod 0777 /srv/samba/public
sudo chown root:root /srv/samba/private

# Step 3: Create Samba user
sudo useradd -M -s /sbin/nologin sambauser 2>/dev/null || true
echo -e "password\npassword" | sudo smbpasswd -a sambauser -s

# Step 4: Validate and start
sudo testparm -s
sudo systemctl restart smbd nmbd
sudo systemctl status smbd

# Step 5: Test guest access
smbclient //localhost/public -N -c "ls"

# Step 6: Test authenticated access
smbclient //localhost/private -U sambauser%password -c "ls"

# Step 7: Create test files
smbclient //localhost/public -N -c "put /etc/hostname test.txt; ls"

# Cleanup
sudo systemctl stop smbd nmbd
sudo rm -rf /srv/samba/public /srv/samba/private
sudo smbpasswd -x sambauser 2>/dev/null || true
sudo userdel sambauser 2>/dev/null || true
```

**What you learn:**
- smb.conf structure and sections
- `testparm` usage
- Guest vs authenticated shares
- `smbclient` for testing

---

## Lab 2 — Samba Homes Share + VFS Recycle Bin

**Objective:** Configure automatic home directory shares with VFS recycle bin.  
**Topics:** 303

```bash
sudo tee /etc/samba/smb.conf > /dev/null <<'EOF'
[global]
    workgroup = WORKGROUP
    security = user
    map to guest = Never

[homes]
    comment = Home Directories
    browseable = no
    read only = no
    create mask = 0700
    directory mask = 0700
    valid users = %S
    vfs objects = recycle
    recycle:repository = .recycle
    recycle:keeptree = yes
    recycle:versions = yes
    recycle:touch = yes
    recycle:maxsize = 0
EOF

# Add test user
sudo useradd -m labuser 2>/dev/null || true
echo -e "labpass\nlabpass" | sudo smbpasswd -a labuser -s
echo -e "labpass\nlabpass" | sudo passwd labuser --stdin 2>/dev/null || \
  echo "labpass" | sudo chpasswd <<< "labuser:labpass"

sudo testparm -s
sudo systemctl restart smbd

# Test: upload and delete a file (recycle bin activated)
smbclient //localhost/labuser -U labuser%labpass -c "
  put /etc/hostname testfile.txt
  ls
  rm testfile.txt
  ls
  ls .recycle
"

# Cleanup
sudo systemctl stop smbd
sudo userdel -r labuser 2>/dev/null || true
sudo smbpasswd -x labuser 2>/dev/null || true
```

**What you learn:**
- `[homes]` special share
- VFS recycle module
- Recycle bin parameters

---

## Lab 3 — Kerberos Client Configuration (MIT)

**Objective:** Configure krb5.conf and understand Kerberos ticket management.  
**Note:** This lab uses a mock realm — for full auth you need a real KDC.  
**Topics:** 302, 304, 305

```bash
# Step 1: Install MIT Kerberos tools
sudo apt install -y krb5-user

# Step 2: Review /etc/krb5.conf structure
sudo tee /etc/krb5.conf > /dev/null <<'EOF'
[libdefaults]
    default_realm = LAB.LOCAL
    dns_lookup_realm = false
    dns_lookup_kdc = false
    ticket_lifetime = 24h
    renew_lifetime = 7d
    forwardable = true
    rdns = false

[realms]
    LAB.LOCAL = {
        kdc = dc01.lab.local
        admin_server = dc01.lab.local
    }

[domain_realm]
    .lab.local = LAB.LOCAL
    lab.local = LAB.LOCAL
EOF

# Step 3: Understand ticket tools
echo "=== Available Kerberos tools ==="
which kinit klist kdestroy kvno ktutil kadmin

echo ""
echo "=== kinit usage ==="
kinit --help 2>&1 | head -20 || true

echo ""
echo "=== klist - no tickets yet ==="
klist 2>&1 || echo "(no tickets — expected)"

# Step 4: Inspect keytab if available
if [ -f /etc/krb5.keytab ]; then
  echo "=== System keytab contents ==="
  sudo klist -k /etc/krb5.keytab
else
  echo "No system keytab present (expected on workstation)"
fi

# Step 5: Clock check (important — 5 min skew limit)
echo ""
echo "=== Current time (Kerberos requires <5min skew) ==="
date
timedatectl show | grep -E 'NTPSynchronized|TimeUSec'
```

**What you learn:**
- krb5.conf structure
- kinit/klist/kdestroy/kvno commands
- Clock synchronization requirement
- Keytab inspection

---

## Lab 4 — SSSD with Local File Backend (Demo Mode)

**Objective:** Understand SSSD configuration structure and NSS integration.  
**Note:** Full AD/LDAP requires a real backend; this lab explores config and tools.  
**Topics:** 304, 305

```bash
# Step 1: Install SSSD
sudo apt install -y sssd sssd-tools

# Step 2: Create sssd.conf with files provider (works without AD)
sudo tee /etc/sssd/sssd.conf > /dev/null <<'EOF'
[sssd]
services = nss, pam
domains = LOCAL
config_file_version = 2

[domain/LOCAL]
id_provider = files
auth_provider = files
EOF

sudo chmod 0600 /etc/sssd/sssd.conf
sudo chown root:root /etc/sssd/sssd.conf

# Step 3: Start SSSD
sudo systemctl restart sssd
sudo systemctl status sssd

# Step 4: Test NSS resolution
echo "=== getent passwd root ==="
getent passwd root

echo ""
echo "=== getent group sudo ==="
getent group sudo

# Step 5: SSSD cache management
echo ""
echo "=== SSSD cache flush ==="
sudo sss_cache -E && echo "Cache flushed"

# Step 6: SSSD status tools
echo ""
echo "=== sssctl info ==="
sudo sssctl domain-list 2>/dev/null || echo "sssctl: requires running domain"

# Step 7: Test sssd.conf for an AD domain (no activation)
sudo tee /tmp/sssd-ad-example.conf > /dev/null <<'EOF'
[sssd]
services = nss, pam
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
fallback_homedir = /home/%u
use_fully_qualified_names = false
ldap_id_mapping = true

[nss]
[pam]
EOF

echo ""
echo "=== Example AD config written to /tmp/sssd-ad-example.conf ==="
cat /tmp/sssd-ad-example.conf
```

**What you learn:**
- SSSD config structure and providers
- Required file permissions (0600)
- `sss_cache` usage
- NSS integration with `getent`

---

## Lab 5 — PAM Exploration and pam_mkhomedir

**Objective:** Understand PAM stack structure and test pam_mkhomedir.  
**Topics:** 304, 305

```bash
# Step 1: Install pamtester
sudo apt install -y pamtester libpam-runtime

# Step 2: View PAM stack for SSH
echo "=== /etc/pam.d/sshd ==="
cat /etc/pam.d/sshd 2>/dev/null | head -30 || echo "No sshd pam config"

# Step 3: View common auth
echo ""
echo "=== /etc/pam.d/common-auth ==="
cat /etc/pam.d/common-auth 2>/dev/null

echo ""
echo "=== /etc/pam.d/common-session ==="
cat /etc/pam.d/common-session 2>/dev/null

# Step 4: List available PAM modules
echo ""
echo "=== Available PAM modules ==="
ls /lib/$(uname -m)-linux-gnu/security/ 2>/dev/null || \
ls /lib/security/ 2>/dev/null | head -20

# Step 5: Test pam_mkhomedir manually
echo ""
echo "=== Testing pam_mkhomedir ==="
sudo useradd -M -s /bin/bash mkhomedir_test 2>/dev/null || true
echo "mkhomedir_test:testpass" | sudo chpasswd

# Check home doesn't exist
ls -la /home/mkhomedir_test 2>/dev/null && echo "EXISTS" || echo "Home does not exist yet"

# Enable mkhomedir in common-session (backup first)
sudo cp /etc/pam.d/common-session /etc/pam.d/common-session.bak
if ! grep -q pam_mkhomedir /etc/pam.d/common-session; then
  echo "session required pam_mkhomedir.so skel=/etc/skel umask=0077" | \
    sudo tee -a /etc/pam.d/common-session
fi

# Simulate login to trigger mkhomedir
echo "testpass" | pamtester login mkhomedir_test authenticate open_session 2>&1 || true
ls -la /home/mkhomedir_test 2>/dev/null && echo "Home created!" || echo "Home not yet created"

# Cleanup
sudo userdel -r mkhomedir_test 2>/dev/null || true
sudo mv /etc/pam.d/common-session.bak /etc/pam.d/common-session
```

**What you learn:**
- PAM stack structure (auth/account/session/password)
- Control flags (required/requisite/sufficient/optional)
- pam_mkhomedir for auto home directory creation
- pamtester for testing PAM chains

---

## Lab 6 — NFS Server and Client

**Objective:** Configure NFSv4 server and mount from client.  
**Topics:** 305

```bash
# Step 1: Install NFS
sudo apt install -y nfs-kernel-server nfs-common

# Step 2: Create export directory
sudo mkdir -p /srv/nfs/shared
sudo mkdir -p /srv/nfs/readonly
echo "NFS shared content" | sudo tee /srv/nfs/shared/test.txt
echo "NFS readonly content" | sudo tee /srv/nfs/readonly/readme.txt
sudo chmod 777 /srv/nfs/shared
sudo chmod 755 /srv/nfs/readonly

# Step 3: Configure /etc/exports
sudo tee /etc/exports > /dev/null <<'EOF'
# NFSv4 exports
/srv/nfs/shared    127.0.0.1(rw,sync,no_subtree_check,no_root_squash)
/srv/nfs/readonly  127.0.0.1(ro,sync,no_subtree_check)
EOF

# Step 4: Export and start NFS
sudo exportfs -ra
sudo exportfs -v
sudo systemctl restart nfs-kernel-server
sudo systemctl status nfs-kernel-server

# Step 5: Mount from localhost (NFSv4)
sudo mkdir -p /mnt/nfs-shared /mnt/nfs-readonly
sudo mount -t nfs4 127.0.0.1:/srv/nfs/shared /mnt/nfs-shared
sudo mount -t nfs4 127.0.0.1:/srv/nfs/readonly /mnt/nfs-readonly

# Step 6: Test access
ls -la /mnt/nfs-shared/
ls -la /mnt/nfs-readonly/
cat /mnt/nfs-readonly/readme.txt

# Step 7: Test write to shared
echo "Written via NFS" > /mnt/nfs-shared/fromclient.txt && echo "Write OK" || echo "Write FAILED"

# Step 8: Attempt write to readonly (should fail)
echo "test" > /mnt/nfs-readonly/fail.txt 2>&1 || echo "Write to readonly DENIED (expected)"

# Step 9: Show active mounts
mount | grep nfs

# Cleanup
sudo umount /mnt/nfs-shared /mnt/nfs-readonly
sudo rm -rf /srv/nfs /mnt/nfs-shared /mnt/nfs-readonly
sudo systemctl stop nfs-kernel-server
```

**What you learn:**
- `/etc/exports` syntax
- `exportfs -ra` for reloading
- NFSv4 mounting
- ro vs rw export options
- root_squash behavior

---

## Lab 7 — Samba User Database Management

**Objective:** Practice Samba user management with smbpasswd and pdbedit.  
**Topics:** 301, 302

```bash
# Ensure smbd is running
sudo apt install -y samba
sudo tee /etc/samba/smb.conf > /dev/null <<'EOF'
[global]
    workgroup = WORKGROUP
    security = user
    passdb backend = tdbsam
EOF
sudo systemctl restart smbd

# Create system users
for u in alice bob charlie; do
  sudo useradd -M -s /sbin/nologin $u 2>/dev/null || true
done

# Add to Samba with smbpasswd
echo -e "alicepass\nalicepass" | sudo smbpasswd -a alice -s
echo -e "bobpass\nbobpass"     | sudo smbpasswd -a bob -s

# Add charlie with pdbedit
echo -e "charliepass\ncharliepass" | sudo smbpasswd -a charlie -s
sudo pdbedit -r -u charlie --set-nt-username="Charlie Brown"

# List users
echo "=== smbpasswd style list ==="
sudo smbpasswd -L 2>/dev/null || true

echo ""
echo "=== pdbedit list (verbose) ==="
sudo pdbedit -L -v

echo ""
echo "=== pdbedit list (sam format) ==="
sudo pdbedit -L -w

# Disable and re-enable user
sudo smbpasswd -d alice
echo "Alice disabled:"
sudo pdbedit -L -v -u alice | grep "Account Flags"

sudo smbpasswd -e alice
echo "Alice re-enabled:"
sudo pdbedit -L -v -u alice | grep "Account Flags"

# Delete bob
sudo smbpasswd -x bob
echo "Bob deleted:"
sudo pdbedit -L | grep bob || echo "(bob removed)"

# Inspect TDB files
echo ""
echo "=== Samba TDB files ==="
ls -la /var/lib/samba/*.tdb 2>/dev/null || ls -la /var/lib/samba/private/*.tdb 2>/dev/null

# Cleanup
for u in alice bob charlie; do
  sudo smbpasswd -x $u 2>/dev/null || true
  sudo userdel $u 2>/dev/null || true
done
sudo systemctl stop smbd
```

**What you learn:**
- `smbpasswd` vs `pdbedit` differences
- Samba user account flags
- TDB backend and file locations
- Enabling/disabling Samba accounts

---

## Summary

| Lab | Topics | Key Skills |
|-----|--------|------------|
| 1 — Standalone File Server | 301, 303 | smb.conf, testparm, smbclient |
| 2 — Homes + VFS Recycle | 303 | [homes], vfs objects, recycle |
| 3 — Kerberos Client Config | 302, 304, 305 | krb5.conf, kinit, klist, clock |
| 4 — SSSD Demo Mode | 304, 305 | sssd.conf, sss_cache, getent |
| 5 — PAM & pam_mkhomedir | 304, 305 | PAM stack, pamtester, mkhomedir |
| 6 — NFS Server & Client | 305 | /etc/exports, exportfs, nfs4 mount |
| 7 — Samba User Database | 301, 302 | smbpasswd, pdbedit, TDB files |
