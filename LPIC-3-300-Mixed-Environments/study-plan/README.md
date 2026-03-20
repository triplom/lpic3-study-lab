# 300 Mixed Environments — Study Plan (10 Weeks)

---

## Week 1 — Samba Fundamentals (Topic 301 Part 1)
- [ ] Read [301-samba-basics.md](../exam-objectives/301-samba-basics.md)
- [ ] Install Samba: `apt install samba smbclient`
- [ ] Configure a basic workgroup share
- [ ] Test with `testparm -s`
- [ ] Add a Samba user with `smbpasswd -a`

## Week 2 — Samba Basics Deep Dive (Topic 301 Part 2)
- [ ] Explore smb.conf parameters (valid users, write list, create mask)
- [ ] Lab: Configure homes share and guest share
- [ ] Inspect TDB files with `tdbdump`
- [ ] Practice `rpcclient` commands against local Samba server

## Week 3 — Samba as AD DC (Topic 302 Part 1)
- [ ] Read [302-samba-active-directory.md](../exam-objectives/302-samba-active-directory.md)
- [ ] Provision a Samba AD DC (in a VM)
- [ ] Practice `samba-tool user`, `samba-tool group`, `samba-tool dns`
- [ ] Learn the 5 FSMO roles

## Week 4 — Kerberos & Winbind (Topic 302 Part 2)
- [ ] Configure `/etc/krb5.conf` for Samba realm
- [ ] Get Kerberos tickets with `kinit`
- [ ] Join a Linux client to AD with `net ads join`
- [ ] Configure Winbind + NSS; test with `wbinfo -u`, `getent passwd`

## Week 5 — Share Configuration & ACLs (Topic 303)
- [ ] Read [303-samba-share-config.md](../exam-objectives/303-samba-share-config.md)
- [ ] Configure Windows ACLs with `vfs objects = acl_xattr`
- [ ] Set up a DFS root share
- [ ] Practice `smbstatus` monitoring

## Week 6 — Print Services (Topic 303 + CUPS)
- [ ] Install CUPS: `apt install cups`
- [ ] Configure Samba print$ share for driver hosting
- [ ] Practice `lpstat`, `lpr`, `lpq`, `cupsaccept`
- [ ] Add a virtual printer for testing

## Week 7 — Samba Client & PAM/NSS (Topic 304)
- [ ] Read [304-samba-client-config.md](../exam-objectives/304-samba-client-config.md)
- [ ] Configure SSSD for AD authentication
- [ ] Test `getent passwd` and `id` commands
- [ ] Mount CIFS share with `mount.cifs` and Kerberos

## Week 8 — SSSD & realmd (Topic 304)
- [ ] Join domain with `realm join`
- [ ] Configure PAM with `pam_mkhomedir.so`
- [ ] Test offline authentication (disconnect from network, login as domain user)
- [ ] Clear SSSD cache with `sss_cache -E`

## Week 9 — FreeIPA (Topic 305 Part 1)
- [ ] Read [305-identity-management-nfs.md](../exam-objectives/305-identity-management-nfs.md)
- [ ] Install FreeIPA client: `apt install freeipa-client`
- [ ] Practice `ipa user-*` and `ipa group-*` commands
- [ ] Study HBAC rules concept

## Week 10 — NFSv4 + AD Trust + Review (Topic 305 Part 2)
- [ ] Set up NFSv4 server and client
- [ ] Configure `/etc/exports` with `sec=krb5p`
- [ ] Mount NFS with Kerberos: `mount -t nfs4 -o sec=krb5p`
- [ ] Study IPA-AD trust concepts
- [ ] Take a full practice exam
