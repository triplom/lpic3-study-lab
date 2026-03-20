# Topic 301 — Samba Basics

## Overview

Samba implements SMB/CIFS file and print sharing, NetBIOS name resolution, and Windows network services on Linux. This topic covers the core daemon architecture and configuration fundamentals.

---

## 301.1 — Samba Concepts

### Samba Daemons

| Daemon | Function |
|--------|---------|
| `smbd` | File sharing and printing; authentication |
| `nmbd` | NetBIOS name resolution; WINS server |
| `winbindd` | Resolves Windows domain users/groups to Unix IDs |
| `samba` | AD DC mode (replaces smbd+nmbd in DC role) |

```bash
# Install Samba
apt install samba samba-common smbclient

# Start services
systemctl start smbd nmbd
systemctl enable smbd nmbd

# Check status
systemctl status smbd
samba-tool --version
```

### NetBIOS and SMB Basics

| Concept | Description |
|---------|-------------|
| NetBIOS name | 15-char hostname for Windows networking |
| WINS | Windows Internet Name Service — NetBIOS name to IP |
| Workgroup | Basic peer-to-peer Windows network grouping |
| SMB | Server Message Block — file sharing protocol |
| CIFS | Common Internet File System — SMB dialect |
| Samba role | Can be standalone, domain member, or AD DC |

---

## 301.2 — smb.conf

The main Samba configuration file is `/etc/samba/smb.conf`.

### Structure

```ini
[global]
   workgroup = WORKGROUP
   server string = Samba Server %v
   netbios name = MYSERVER
   security = user            # user | domain | ads
   map to guest = Bad User    # Map unknown users to guest
   log file = /var/log/samba/log.%m
   max log size = 1000
   logging = file

   # Performance
   socket options = TCP_NODELAY IPTOS_LOWDELAY
   read raw = yes
   write raw = yes

[homes]
   comment = Home Directories
   browseable = no
   read only = no
   valid users = %S

[printers]
   comment = All Printers
   path = /var/spool/samba
   browseable = no
   printable = yes

[shared]
   comment = Shared Files
   path = /srv/samba/shared
   browseable = yes
   read only = no
   guest ok = yes
   create mask = 0664
   directory mask = 0775
```

### Global Section Key Parameters

| Parameter | Description | Example |
|-----------|-------------|---------|
| `workgroup` | NT domain or workgroup name | `WORKGROUP` |
| `netbios name` | NetBIOS hostname | `MYSERVER` |
| `server string` | Description shown in browser | `File Server` |
| `security` | Authentication mode | `user`, `ads` |
| `realm` | Kerberos realm (AD mode) | `EXAMPLE.COM` |
| `map to guest` | Handle failed auth | `Bad User` |
| `interfaces` | Bind to specific interfaces | `eth0 127.0.0.1` |
| `hosts allow` | IP whitelist | `192.168.1. 127.` |
| `hosts deny` | IP blacklist | `ALL` |

### Share Section Key Parameters

| Parameter | Description |
|-----------|-------------|
| `path` | Filesystem path |
| `browseable` | Visible in network browser |
| `read only` | Read-only access |
| `writable` | Opposite of read only |
| `guest ok` | Allow unauthenticated access |
| `valid users` | Whitelist of allowed users/groups |
| `invalid users` | Blacklist |
| `write list` | Users with write access (even if share is read-only) |
| `create mask` | Default permissions for new files |
| `directory mask` | Default permissions for new directories |
| `force user` | Force all access to run as this user |
| `force group` | Force all access to run as this group |

---

## 301.3 — testparm & Configuration Tools

```bash
# Test smb.conf syntax
testparm
testparm /etc/samba/smb.conf

# Show effective config (all non-default values)
testparm -s

# Test specific parameter
testparm -s --parameter-name="security"

# Reload configuration without restarting
smbcontrol smbd reload-config
kill -HUP $(cat /var/run/samba/smbd.pid)

# List available parameters
testparm --show-all-parameters 2>&1 | head -30
```

---

## 301.4 — TDB Files (Samba Database Files)

Samba uses Trivial Database (TDB) files to store runtime state.

| File | Purpose |
|------|---------|
| `/var/lib/samba/private/secrets.tdb` | Machine passwords, domain secrets |
| `/var/lib/samba/wins.tdb` | WINS database |
| `/var/lib/samba/passdb.tdb` | Local Samba password database |
| `/var/lib/samba/account_policy.tdb` | Account policy settings |
| `/var/lib/samba/brlock.tdb` | Byte-range lock database |
| `/var/lib/samba/connections.tdb` | Active connections |
| `/var/cache/samba/gencache.tdb` | Generic cache |

```bash
# Inspect TDB files
tdbdump /var/lib/samba/wins.tdb
tdbtool /var/lib/samba/wins.tdb
# In tdbtool: keys, show, list, dump, etc.

# Backup TDB files (when Samba is stopped)
cp /var/lib/samba/*.tdb /backup/
```

---

## 301.5 — Samba Password Management

```bash
# Add Samba user (must have Linux account)
useradd -m alice
smbpasswd -a alice       # Add to Samba password database
smbpasswd alice          # Change password
smbpasswd -d alice       # Disable user
smbpasswd -e alice       # Enable user
smbpasswd -x alice       # Delete from Samba database

# List Samba users
pdbedit -L
pdbedit -Lv              # Verbose (shows all fields)
pdbedit -L -u alice      # Specific user

# Modify account (pdbedit)
pdbedit -u alice --set-nt-hash <hash>
pdbedit -u alice -a -x   # Delete user
```

---

## 301.6 — rpcclient

rpcclient allows low-level RPC calls to Samba/Windows servers.

```bash
# Connect to server
rpcclient //server -U username

# Anonymous connection
rpcclient //server -N

# Common commands within rpcclient session:
srvinfo                    # Server information
enumdomains                # List available domains
netshareenum               # List shares
netshareenumall            # List all shares including hidden
getdompwinfo               # Domain password policy
enumdomusers               # List domain users
enumdomgroups              # List domain groups
querydominfo               # Domain info
lsaquery                   # LSA info

# Run a single command
rpcclient //server -U user%pass -c "srvinfo"
rpcclient //server -U user%pass -c "netshareenum"
```

---

## Practice Questions

1. Which Samba daemon handles NetBIOS name resolution?
   > `nmbd`

2. What command tests smb.conf syntax and shows the effective configuration without comments?
   > `testparm -s`

3. A user can authenticate to Linux but cannot connect to Samba shares. What command adds the user to Samba's password database?
   > `smbpasswd -a username`

4. Where does Samba store machine account passwords and domain secrets?
   > `/var/lib/samba/private/secrets.tdb`

5. What `rpcclient` subcommand lists all shares including hidden ones?
   > `netshareenumall`
