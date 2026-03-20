# Kerberos Commands Cheatsheet — LPIC-3 300

## Core Concepts

| Term | Meaning |
|------|---------|
| KDC | Key Distribution Center (AS + TGS) |
| AS | Authentication Server — issues TGT |
| TGS | Ticket Granting Server — issues service tickets |
| TGT | Ticket Granting Ticket — proves identity |
| Realm | Kerberos administrative domain (UPPERCASE by convention) |
| Principal | Identity in Kerberos: `user@REALM` or `service/host@REALM` |
| keytab | File storing long-term keys for non-interactive auth |
| ccache | Credential cache — stores active tickets |

---

## kinit — Obtain TGT

```bash
kinit username                         # prompt for password
kinit username@EXAMPLE.COM             # explicit realm
kinit -k -t /etc/krb5.keytab host/$(hostname)   # keytab auth (services)
kinit -l 8h username                   # set ticket lifetime
kinit -r 7d username                   # set renewable life
kinit -f username                      # request forwardable ticket
kinit -R                               # renew existing TGT
```

## klist — List Tickets

```bash
klist                                  # list cached tickets
klist -v                               # verbose (encryption types, flags)
klist -e                               # show encryption types
klist -f                               # show ticket flags (F=forwardable, R=renewable)
klist -c /tmp/krb5cc_1000              # specify cache file
klist -k /etc/krb5.keytab             # list keytab entries
klist -k -t /etc/krb5.keytab         # show timestamps in keytab
```

## kdestroy — Destroy Tickets

```bash
kdestroy                               # destroy default cache
kdestroy -c /tmp/krb5cc_1000          # destroy specific cache
kdestroy -A                            # destroy all caches (MIT 1.14+)
```

## kvno — Get Service Ticket (verify)

```bash
kvno host/server.example.com          # fetch ticket for SSH service
kvno cifs/fileserver.example.com      # fetch ticket for SMB/CIFS
kvno -k /etc/krb5.keytab host/$(hostname)  # use keytab
```

---

## ktutil — Keytab Utility

```bash
ktutil
  ktutil: rkt /etc/krb5.keytab        # read keytab
  ktutil: list                         # list entries
  ktutil: wkt /tmp/new.keytab         # write keytab
  ktutil: delent 1                     # delete entry #1
  ktutil: addent -password -p user@REALM -k 1 -e aes256-cts   # add entry
  ktutil: quit
```

## kadmin / kadmin.local

```bash
kadmin -p admin/admin                  # connect as admin principal
kadmin.local                           # local admin (on KDC, no auth)

# Inside kadmin:
kadmin: listprincs                     # list all principals
kadmin: addprinc username              # add user principal
kadmin: addprinc -randkey host/server.example.com   # service principal (random key)
kadmin: ktadd -k /etc/krb5.keytab host/server.example.com  # export to keytab
kadmin: delprinc username              # delete principal
kadmin: modprinc -expire "2027-01-01" username   # set expiry
kadmin: cpw username                   # change password
kadmin: getprinc username              # show principal details
kadmin: exit
```

---

## /etc/krb5.conf — Client Configuration

```ini
[libdefaults]
    default_realm = EXAMPLE.COM
    dns_lookup_realm = false
    dns_lookup_kdc = true
    ticket_lifetime = 24h
    renew_lifetime = 7d
    forwardable = true
    rdns = false

[realms]
    EXAMPLE.COM = {
        kdc = kdc.example.com
        admin_server = kdc.example.com
    }

[domain_realm]
    .example.com = EXAMPLE.COM
    example.com = EXAMPLE.COM
```

---

## Samba / Active Directory Kerberos

```bash
# Test Kerberos auth against AD
kinit administrator@SAMBA.LOCAL

# Get ticket for SMB service
kvno cifs/dc01.samba.local@SAMBA.LOCAL

# Samba keytab generation
samba-tool domain exportkeytab /etc/krb5.keytab --principal=HOST/server

# net ads kerberos
net ads kerberos kinit -U administrator
net ads info                           # show realm/KDC info

# Check Samba Kerberos config
testparm -s | grep -i kerberos
```

---

## Troubleshooting

```bash
# Clock skew (must be <5 min)
date
ntpdate -q ntp.example.com
chronyc tracking

# Test DNS SRV records for KDC
dig SRV _kerberos._udp.example.com
dig SRV _kerberos._tcp.example.com

# Enable Kerberos debug logging
KRB5_TRACE=/dev/stderr kinit username

# Check ccache location
echo $KRB5CCNAME

# Use specific ccache
KRB5CCNAME=/tmp/krb5cc_test kinit username

# Verify keytab works
kinit -k -t /etc/krb5.keytab host/$(hostname -f)
klist

# Test GSSAPI (SSH Kerberos)
ssh -v -K user@server.example.com 2>&1 | grep -i gss
```

---

## Encryption Types Reference

| enctype | Notes |
|---------|-------|
| `aes256-cts-hmac-sha1-96` | Preferred — strong |
| `aes128-cts-hmac-sha1-96` | Acceptable |
| `arcfour-hmac` | RC4 — legacy Windows compat |
| `des3-cbc-sha1` | Deprecated |
| `des-cbc-crc` | Disabled by default (insecure) |

---

## Ticket Flags

| Flag | Meaning |
|------|---------|
| `F` | Forwardable |
| `f` | Forwarded |
| `P` | Proxiable |
| `p` | Proxy |
| `R` | Renewable |
| `I` | Initial |
| `i` | Invalid |
| `H` | Hardware pre-auth |
| `A` | Pre-authenticated |

---

## Exam Quick Reference

| Task | Command |
|------|---------|
| Get TGT | `kinit user@REALM` |
| List tickets | `klist` |
| Destroy tickets | `kdestroy` |
| Check keytab | `klist -k /etc/krb5.keytab` |
| Add service key to keytab | `kadmin: ktadd -k /etc/krb5.keytab svc/host` |
| Debug auth | `KRB5_TRACE=/dev/stderr kinit user` |
| Renew TGT | `kinit -R` |
| Clock check | `date; chronyc tracking` |
