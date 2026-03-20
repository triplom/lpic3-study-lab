# Exam Tips — LPIC-3 300 (Mixed Environments)

## Exam Facts

| Item | Detail |
|------|--------|
| Exam code | 300-300 |
| Questions | 60 |
| Duration | 90 minutes |
| Passing score | ~500/800 |
| Format | Multiple choice + fill-in-the-blank |
| Prerequisite | Active LPIC-2 |
| Price | ~USD $200 |

---

## Topic Weights (300-300 v3.0)

| Topic | Weight |
|-------|--------|
| 301 — Samba Basics | 8% |
| 302 — Samba and Active Directory | 22% |
| 303 — Samba Share Configuration | 20% |
| 304 — Samba Client Configuration | 18% |
| 305 — Linux Identity Management and File Sharing | 32% |

> **305 is the heaviest topic** (FreeIPA, SSSD, PAM, NSS, NFS) — prioritize it.

---

## High-Frequency Topics to Know Cold

### Samba
- `smb.conf` syntax: `[global]`, `[homes]`, `[printers]`, custom shares
- `testparm` — always run after editing smb.conf
- `smbpasswd -a user` vs `pdbedit -a -u user`
- Samba DC provisioning: `samba-tool domain provision --use-rfc2307`
- FSMO roles: `samba-tool fsmo show` / `samba-tool fsmo transfer`
- `smbclient`, `rpcclient`, `net` commands
- VFS modules: `vfs objects = acl_xattr recycle shadow_copy2`
- DFS: `host msdfs = yes` / `msdfs root = yes` / `msdfs proxy`

### Active Directory / Kerberos
- Kerberos ticket flow: AS → TGT → TGS → service ticket
- `kinit`, `klist`, `kdestroy`, `kvno`
- Clock skew limit: **5 minutes** (hard limit — very common exam question)
- `krb5.conf`: `[libdefaults]`, `[realms]`, `[domain_realm]`
- keytab: `ktadd`, `ktutil`, `klist -k`
- `kadmin` vs `kadmin.local` (local = on KDC, no password)
- Samba DC Kerberos: uses MIT or Heimdal depending on build

### SSSD
- Config file: `/etc/sssd/sssd.conf` — **must be mode 0600**
- `id_provider`, `auth_provider`, `access_provider` keys
- `use_fully_qualified_names = false` → short usernames
- `ldap_id_mapping = true` → map SIDs to UID/GID automatically
- `sss_cache -E` — flush cache
- `sssctl domain-status`, `sssctl user-checks`
- `realm join` / `realm list` / `realm permit`

### PAM
- Four module types: `auth`, `account`, `session`, `password`
- Control flags: `required`, `requisite`, `sufficient`, `optional`
- `pam_mkhomedir.so` — auto-create home directory on first login
- `pam_access.so` — access control via `/etc/security/access.conf`
- `pam_limits.so` — resource limits via `/etc/security/limits.conf`
- `pam_sss.so` — SSSD integration
- `pam_winbind.so` — Winbind integration
- `/etc/pam.d/` per-service files vs `/etc/pam.conf`

### NSS
- `/etc/nsswitch.conf` — controls lookup order
- Common sources: `files`, `sss`, `ldap`, `winbind`, `nis`
- `getent passwd/group/hosts` — test NSS resolution

### NFS
- NFSv4 default port: **2049 (TCP)**
- `/etc/exports` syntax: `dir host(options)`
- `exportfs -ra` — reload exports
- `mount -t nfs4 server:/share /mnt`
- Kerberos NFS security flavors: `krb5`, `krb5i` (integrity), `krb5p` (privacy)
- `/etc/idmapd.conf` — UID/GID mapping for NFSv4
- `nfsidmap` — manual ID mapping flush

### FreeIPA
- Install: `ipa-server-install`
- Client join: `ipa-client-install`
- `ipa user-add`, `ipa group-add`, `ipa host-add`
- HBAC rules: `ipa hbacrule-add`, `ipa hbacrule-add-service`
- Sudo rules: `ipa sudorule-add`
- AD trust: `ipa trust-add --type=ad example.com --admin --password`

---

## Common Traps

| Trap | Reality |
|------|---------|
| `testparm` validates syntax only | It does NOT test network or auth |
| `smbpasswd` changes Samba password only | Use `passwd` for system password |
| Winbind and SSSD are mutually exclusive | Don't configure both for the same domain |
| SSSD config must be 0600 | Will fail to start if permissions wrong |
| NFSv4 requires `rpcbind` | NFSv3 needs portmapper; v4 uses fixed port 2049 |
| Kerberos clock skew | 5-minute window — NTP is mandatory |
| `realm join` auto-configures SSSD | Manual smb.conf still needed for file shares |
| `use_fully_qualified_names = false` | Without this, users need `user@DOMAIN` format |

---

## Fill-in-the-Blank Likely Commands

```bash
testparm                             # validate smb.conf
samba-tool domain provision          # create Samba AD DC
samba-tool fsmo show                 # show FSMO role holders
net ads join -U administrator        # join AD (Winbind)
realm join example.com               # join domain (SSSD)
kinit user@REALM                     # get Kerberos TGT
klist                                # list tickets
kdestroy                             # destroy tickets
sss_cache -E                         # flush SSSD cache
getent passwd username               # test NSS lookup
pdbedit -L                           # list Samba users
rpcclient -U user //server           # RPC client
exportfs -ra                         # reload NFS exports
ipa-client-install                   # join FreeIPA domain
```

---

## Key Config Files

| File | Purpose |
|------|---------|
| `/etc/samba/smb.conf` | Samba configuration |
| `/etc/sssd/sssd.conf` | SSSD (mode 0600) |
| `/etc/nsswitch.conf` | NSS lookup order |
| `/etc/pam.d/` | PAM per-service configs |
| `/etc/krb5.conf` | Kerberos client config |
| `/etc/exports` | NFS exports |
| `/etc/idmapd.conf` | NFSv4 ID mapping |
| `/etc/security/access.conf` | PAM access control |
| `/etc/security/limits.conf` | PAM resource limits |
| `/var/lib/samba/` | Samba databases (TDB files) |
| `/var/log/samba/` | Samba logs |
| `/var/log/sssd/` | SSSD logs |

---

## Study Priority Order

1. **Topic 305** (32%) — FreeIPA, SSSD, PAM/NSS, NFS with Kerberos
2. **Topic 302** (22%) — Samba AD DC, samba-tool, Winbind
3. **Topic 303** (20%) — Share config, VFS modules, Windows ACLs
4. **Topic 304** (18%) — Client auth (SSSD vs Winbind), CIFS, GPOs
5. **Topic 301** (8%) — Samba basics, daemons, smb.conf structure

---

## Last-Minute Reminders

- Clock skew = **5 minutes** for Kerberos
- SSSD config = **mode 0600**
- `testparm` after every smb.conf change
- NFSv4 uses port **2049** only (no portmapper needed)
- `samba-tool` is the primary AD management tool
- `realm` (from realmd) automates SSSD/Kerberos setup
- HBAC in FreeIPA controls which users can login to which hosts
- `use_fully_qualified_names = false` lets users login without `@DOMAIN`
