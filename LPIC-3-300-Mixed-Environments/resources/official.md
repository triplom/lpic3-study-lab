# Official Resources — LPIC-3 300 (Mixed Environments)

## LPI Official

| Resource | URL |
|----------|-----|
| Exam 300-300 Objectives | https://www.lpi.org/our-certifications/exam-300-objectives |
| LPI Candidate Guide | https://www.lpi.org/certification/get-certified-with-lpi/lpi-exams |
| LPI Learning Materials | https://learning.lpi.org/ |
| LPI Exam Prep | https://lpic3prep.com/ |

---

## Samba Official

| Resource | URL |
|----------|-----|
| Samba Home | https://www.samba.org/ |
| Samba Documentation | https://www.samba.org/samba/docs/ |
| smb.conf manual page | `man smb.conf` |
| Samba Wiki (HowTos) | https://wiki.samba.org/index.php/Main_Page |
| Samba AD DC Setup | https://wiki.samba.org/index.php/Setting_up_Samba_as_an_Active_Directory_Domain_Controller |
| Winbind Configuration | https://wiki.samba.org/index.php/Setting_up_Samba_as_a_Domain_Member |
| CTDB Documentation | https://ctdb.samba.org/ |

---

## Kerberos Official

| Resource | URL |
|----------|-----|
| MIT Kerberos | https://web.mit.edu/kerberos/ |
| krb5.conf reference | https://web.mit.edu/kerberos/krb5-latest/doc/admin/conf_files/krb5_conf.html |
| Heimdal Kerberos | https://www.h5l.org/ |

---

## SSSD Official

| Resource | URL |
|----------|-----|
| SSSD Project | https://sssd.io/ |
| SSSD Documentation | https://sssd.io/docs/ |
| sssd.conf manual | `man sssd.conf` |
| sssd-ad manual | `man sssd-ad` |
| sssd-ldap manual | `man sssd-ldap` |
| sssd-ipa manual | `man sssd-ipa` |

---

## realmd Official

| Resource | URL |
|----------|-----|
| realmd project | https://www.freedesktop.org/software/realmd/ |
| realm manual | `man realm` |

---

## FreeIPA Official

| Resource | URL |
|----------|-----|
| FreeIPA Home | https://www.freeipa.org/ |
| FreeIPA Documentation | https://www.freeipa.org/page/Documentation |
| FreeIPA Quick Start | https://www.freeipa.org/page/Quick_Start_Guide |
| ipa command manual | `man ipa` |

---

## PAM Official

| Resource | URL |
|----------|-----|
| Linux-PAM | http://www.linux-pam.org/ |
| Linux-PAM System Admin Guide | http://www.linux-pam.org/Linux-PAM-html/Linux-PAM_SAG.html |
| pam.conf manual | `man pam.conf` |
| PAM module man pages | `man pam_unix`, `man pam_sss`, `man pam_mkhomedir`, etc. |

---

## NFS Official

| Resource | URL |
|----------|-----|
| Linux NFS Project | http://linux-nfs.org/ |
| exports manual | `man exports` |
| nfsd manual | `man nfsd` |
| idmapd.conf manual | `man idmapd.conf` |
| mount.nfs manual | `man mount.nfs` |

---

## Key Manual Pages

```bash
man smb.conf
man samba-tool
man testparm
man smbclient
man rpcclient
man net
man pdbedit
man smbpasswd
man sssd.conf
man sssd-ad
man sssd-ldap
man pam.conf
man nsswitch.conf
man krb5.conf
man kinit
man klist
man kadmin
man exports
man idmapd.conf
man wbinfo
man ipa
```

---

## RFC References

| RFC | Subject |
|-----|---------|
| RFC 4120 | Kerberos V5 (The Kerberos Network Authentication Service) |
| RFC 4121 | Kerberos V5 GSS-API Mechanism |
| RFC 2307 | LDAP Schema for NIS (RFC2307 — used by Samba with `--use-rfc2307`) |
| RFC 7530 | NFSv4 Protocol |
| RFC 3530 | NFSv4 (superseded by RFC 7530) |
| RFC 2307bis | Proposed LDAP User/Group schema extension |
