# Samba Commands Cheatsheet

## smb.conf

```bash
testparm                          # Validate syntax
testparm -s                       # Show effective config (no comments)
testparm --show-all-parameters    # All available parameters
smbcontrol smbd reload-config     # Reload config without restart
```

## Samba Services

```bash
systemctl start smbd nmbd         # Classic mode
systemctl start samba-ad-dc       # AD DC mode
smbstatus                         # Active connections
smbstatus --shares                # Shares only
smbstatus --locks                 # Locked files
```

## User Management

```bash
smbpasswd -a alice                # Add user
smbpasswd alice                   # Change password
smbpasswd -d alice                # Disable
smbpasswd -e alice                # Enable
smbpasswd -x alice                # Delete

pdbedit -L                        # List users
pdbedit -Lv                       # Verbose list
pdbedit -L -u alice               # Specific user
```

## samba-tool (AD DC)

```bash
samba-tool domain provision       # Provision new DC
samba-tool domain level show      # Functional level
samba-tool fsmo show              # FSMO role holders
samba-tool fsmo transfer --role=pdc

samba-tool user create alice 'Pass@1'
samba-tool user setpassword alice --newpassword='New@1'
samba-tool user disable/enable alice
samba-tool user delete alice
samba-tool user list
samba-tool user show alice

samba-tool group add engineers
samba-tool group addmembers engineers alice,bob
samba-tool group list

samba-tool dns query localhost example.com @ ALL
samba-tool dns add localhost example.com web A 10.0.0.10
```

## Domain Operations (net)

```bash
net ads join -U administrator     # Join AD domain
net ads leave -U administrator    # Leave AD domain
net ads testjoin                  # Verify domain membership
net ads info                      # AD domain info
net ads status                    # Machine account status
```

## Winbind

```bash
wbinfo -u                         # List domain users
wbinfo -g                         # List domain groups
wbinfo -a user%pass               # Test authentication
wbinfo -i alice                   # User info + UID
wbinfo -n DOMAIN\\alice           # Name → SID
wbinfo -s S-1-5-...               # SID → name
```

## smbclient

```bash
smbclient -L //server -N          # List shares (anonymous)
smbclient -L //server -U alice    # List shares (auth)
smbclient //server/share -U alice # Connect to share
smbclient //server/share -k       # Kerberos auth

# Inside session:
ls, cd, get, put, mget, mput, recurse, prompt
```

## rpcclient

```bash
rpcclient //server -U user%pass -c "srvinfo"
rpcclient //server -N -c "netshareenum"
rpcclient //server -U user -c "enumdomusers"
rpcclient //server -U user -c "enumdomgroups"
```

## Kerberos

```bash
kinit alice@EXAMPLE.COM           # Get ticket
klist                             # List tickets
kinit -R                          # Renew ticket
kdestroy                          # Destroy tickets
kvno host/server.example.com      # Check service ticket
```

## CIFS Mounting

```bash
mount -t cifs //server/share /mnt -o username=alice,password=pass
mount -t cifs //server/share /mnt -o sec=krb5,cruid=$(id -u)

# /etc/fstab entry
//server/share /mnt cifs credentials=/etc/samba/creds,_netdev 0 0

# /etc/samba/creds (chmod 0600)
username=alice
password=secret
domain=EXAMPLE
```

## SSSD

```bash
realm join --user=administrator example.com
realm leave example.com
realm list

sss_cache -E                      # Invalidate all cache
sss_cache -U                      # Invalidate user cache
sss_cache -G                      # Invalidate group cache

getent passwd alice               # Test NSS
id alice                          # Test user resolution
```
