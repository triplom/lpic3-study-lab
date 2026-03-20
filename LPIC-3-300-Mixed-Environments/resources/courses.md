# Courses & Training — LPIC-3 300 (Mixed Environments)

## Paid Courses

### Udemy — LPI LPIC-3 Exam 300: Mixed Environments
- **URL:** https://www.udemy.com/course/linux-lpi-lpic-3-exam-300-mixed-environments-exam/
- **Provider:** Udemy
- **Language:** English
- **Topics:** Samba, Active Directory, Winbind, SSSD, FreeIPA, NFS, Kerberos
- **Recommended:** Yes — most comprehensive video course available for 300-300

### Linux Foundation Training
- **URL:** https://training.linuxfoundation.org/
- **Notes:** Offers Samba and Linux administration courses; not 300-specific

---

## Free Resources

### Samba Official Documentation
- https://www.samba.org/samba/docs/
- Covers smb.conf, samba-tool, Winbind, VFS modules

### SSSD Documentation
- https://sssd.io/docs/
- Official SSSD config reference

### FreeIPA Documentation
- https://www.freeipa.org/page/Documentation
- Installation, user/group management, HBAC, sudo, AD trust

### MIT Kerberos Documentation
- https://web.mit.edu/kerberos/krb5-latest/doc/
- krb5.conf reference, kinit/klist/kadmin manuals

### Red Hat Identity Management Docs
- https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/
- Excellent practical guides for SSSD, realmd, FreeIPA, Kerberos

### Samba Wiki
- https://wiki.samba.org/
- HowTo guides for AD DC, Winbind, CTDB

---

## YouTube

### Learn Linux TV
- Channel: https://www.youtube.com/@LearnLinuxTV
- Topics: Samba, NFS, Linux administration

### NetworkChuck
- Channel: https://www.youtube.com/@NetworkChuck
- Covers Active Directory and Linux integration topics

---

## Books

| Title | Author | Notes |
|-------|--------|-------|
| *Samba-3 by Example* | John Terpstra | Free online; Samba 3 concepts still relevant |
| *The Official Samba-3 HOWTO and Reference Guide* | Jelmer Vernooij, et al. | Free PDF from samba.org |
| *Linux System Administration* (various) | — | General reference |

---

## Practice Environments

### Vagrant-based AD lab
```bash
# Spin up a Samba DC + client in VMs using Vagrant
vagrant init ubuntu/focal64
vagrant up
```

### Docker-based Samba
```bash
docker run -it --rm \
  -p 139:139 -p 445:445 \
  dperson/samba -s "share;/share;yes;no;yes"
```

### FreeIPA Docker
```bash
docker run -it --rm \
  -h ipa.example.com \
  --name freeipa \
  freeipa/freeipa-server:fedora-latest
```

---

## Exam Registration

- **LPI Marketplace:** https://lpi.org/our-certifications/exam-300-objectives
- **Pearson VUE (testing centers):** https://home.pearsonvue.com/lpi
- **OnVUE (online proctored):** Available through Pearson VUE portal
- **Price:** ~USD $200 (varies by country)
