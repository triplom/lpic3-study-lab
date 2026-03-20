# Practice Tests & Study Resources — LPIC-3 300 (Mixed Environments)

## Official LPI Practice Resources

| Resource | URL | Notes |
|----------|-----|-------|
| LPI Exam 300 Objectives | https://www.lpi.org/our-certifications/exam-300-objectives | Free — study against the official objectives |
| LPI Learning Portal | https://learning.lpi.org/ | Free learning materials from LPI |

---

## Third-Party Practice Exams

| Platform | Notes |
|----------|-------|
| **Examtopics** | Community-contributed questions; search "LPIC-3 300" |
| **Itexams** | Practice dumps; verify answers independently |
| **Udemy** (course quizzes) | Quizzes bundled with the Udemy LPIC-3 300 course |
| **Boson** | High-quality simulated exams (check availability for 300-300) |

> **Caution:** Brain dump sites may contain outdated or incorrect answers. Always cross-reference with official docs.

---

## Self-Assessment Questions by Topic

### Topic 301 — Samba Basics

1. Which daemons make up a complete Samba server?
   - `smbd`, `nmbd`, `winbindd`, `samba` (AD DC mode)

2. What command validates `smb.conf` syntax without restarting?
   - `testparm`

3. Where does Samba store its TDB (Trivial Database) files?
   - `/var/lib/samba/`

4. What is the difference between `smbpasswd -a` and `pdbedit -a`?
   - Both add Samba users; `pdbedit` is more flexible and supports multiple backends

5. Which Samba log level shows the most detail?
   - Level 10 (very verbose; production: 0-3)

---

### Topic 302 — Samba and Active Directory

1. What command provisions a Samba AD DC?
   - `samba-tool domain provision --use-rfc2307 --interactive`

2. How do you list FSMO role holders?
   - `samba-tool fsmo show`

3. What is the purpose of `--use-rfc2307` during provisioning?
   - Enables POSIX attributes (UID, GID, shell, home) in the AD schema

4. How do you transfer the PDC Emulator role?
   - `samba-tool fsmo transfer --role=pdc`

5. Which tool manages AD users on a Samba DC?
   - `samba-tool user add/delete/list`

---

### Topic 303 — Samba Share Configuration

1. What VFS module enables Windows ACLs stored as xattrs?
   - `acl_xattr`

2. How do you enable shadow copies (Previous Versions)?
   - `vfs objects = shadow_copy2`

3. What configuration enables DFS referrals in a share?
   - `msdfs root = yes` (with `host msdfs = yes` in `[global]`)

4. How do you configure a share accessible without authentication?
   - `guest ok = yes` / `public = yes`

5. What does `force group = +groupname` do?
   - Forces all files created in the share to be owned by `groupname`

---

### Topic 304 — Samba Client Configuration

1. What is the difference between SSSD and Winbind for AD integration?
   - Both provide NSS/PAM; SSSD is more feature-rich (caching, FreeIPA support, offline login); Winbind is Samba-native

2. Which file configures SSSD for AD authentication?
   - `/etc/sssd/sssd.conf` (must be mode 0600)

3. What command joins a Linux host to an AD domain using realmd?
   - `realm join example.com`

4. How do you mount a CIFS share with Kerberos auth?
   - `mount -t cifs //server/share /mnt -o sec=krb5,cruid=username`

5. What does `use_fully_qualified_names = false` in sssd.conf do?
   - Allows login with short username (`user`) instead of `user@DOMAIN.COM`

---

### Topic 305 — Identity Management and File Sharing

1. What command installs a FreeIPA server?
   - `ipa-server-install`

2. How do you create an HBAC rule allowing `sysadmins` to SSH to `webserver`?
   - `ipa hbacrule-add allow_sysadmin_ssh`, then add service, host, user group

3. What Kerberos principal format is used for NFS?
   - `nfs/hostname@REALM`

4. What NFS security option provides encryption (privacy)?
   - `sec=krb5p`

5. What file configures NFSv4 ID mapping?
   - `/etc/idmapd.conf`

6. How do you add an AD trust in FreeIPA?
   - `ipa trust-add --type=ad example.com --admin administrator --password`

---

## Practice Lab Checklist

Use these to verify hands-on readiness:

- [ ] Configure Samba as a standalone file server with multiple shares
- [ ] Provision a Samba AD DC and join a client to it
- [ ] Configure Winbind on a domain member and test `wbinfo -u`
- [ ] Join a host to an AD domain using `realm join` and SSSD
- [ ] Configure PAM to auto-create home directories for domain users
- [ ] Mount an NFSv4 share and verify permissions
- [ ] Create FreeIPA users, groups, HBAC rules, sudo rules
- [ ] Get and verify Kerberos tickets with `kinit` / `klist`
- [ ] Troubleshoot SSSD with `sss_cache -E` and log analysis

---

## Recommended Study Sequence

| Week | Focus |
|------|-------|
| 1-2 | Topic 302 — Samba AD DC, samba-tool, FSMO |
| 3-4 | Topic 303-304 — Shares, VFS, SSSD, Winbind |
| 5-6 | Topic 305 — FreeIPA, SSSD, PAM, NFS, Kerberos |
| 7 | Topic 301 — Samba basics, daemons, TDB |
| 8 | Full practice tests + lab review |
