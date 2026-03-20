# LPIC-3 300 — Mixed Environments

**Exam Code:** 300-300 | **Version:** 3.0 | **Cost:** ~USD $200 | **Duration:** 90 min / 60 questions

---

## Exam Topics at a Glance

| Topic | Title | Focus |
|-------|-------|-------|
| [301](./exam-objectives/301-samba-basics.md) | Samba Basics | smbd/nmbd, smb.conf, testparm, rpcclient |
| [302](./exam-objectives/302-samba-active-directory.md) | Samba + Active Directory | DC setup, DNS, Kerberos, Winbind, FSMO roles |
| [303](./exam-objectives/303-samba-share-config.md) | Samba Share Configuration | CIFS shares, ACLs, DFS, print shares, CUPS |
| [304](./exam-objectives/304-samba-client-config.md) | Samba Client Configuration | PAM, NSS, SSSD, Kerberos, CIFS mounts |
| [305](./exam-objectives/305-identity-management-nfs.md) | Linux Identity Management & NFS | FreeIPA, NFSv4, LDAP, AD trust |

---

## Lab Requirements

This exam requires a more complex lab environment:
- Samba AD DC (can run in Docker or a VM)
- Windows client (optional but helpful for GPO testing)
- FreeIPA server (for Topic 305)
- Multiple Linux clients for NFS and Kerberos testing

**Recommended lab approach:** Use Docker Compose or KVM VMs.

---

## Sub-sections

- [Study Plan](./study-plan/README.md)
- [Exam Objectives](./exam-objectives/)
- [Cheatsheets](./cheatsheets/)
- [Resources](./resources/)
- [Labs](./labs/README.md)
