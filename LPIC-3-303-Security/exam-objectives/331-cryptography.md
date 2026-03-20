# Topic 331 — Cryptography

## Overview

This topic covers the full cryptographic stack used in Linux environments: PKI/X.509 certificate management, TLS configuration, disk and filesystem encryption, and DNS security (DNSSEC).

---

## 331.1 — X.509 Certificates and Public Key Infrastructure

### Key Concepts

| Concept | Description |
|---------|-------------|
| X.509 | Standard format for public key certificates |
| CA (Certificate Authority) | Entity that signs and vouches for certificates |
| Root CA | Self-signed CA at the top of a trust chain |
| Intermediate CA | CA signed by root CA; signs end-entity certs |
| CSR | Certificate Signing Request — sent to CA for signing |
| CRL | Certificate Revocation List — list of revoked certs |
| OCSP | Online Certificate Status Protocol — real-time revocation check |
| SAN | Subject Alternative Name — lists additional hostnames/IPs in cert |

### Certificate Fields

```
Subject:        CN=example.com, O=Acme Corp, C=US
Issuer:         CN=My CA, O=Acme Corp, C=US
Validity:       Not Before / Not After
Public Key:     RSA 4096-bit
Extensions:
  Key Usage:    Digital Signature, Key Encipherment
  SAN:          DNS:example.com, DNS:www.example.com
  Basic Constraints: CA:FALSE
```

### Common openssl Commands

```bash
# Generate RSA private key
openssl genrsa -out server.key 4096

# Generate key with passphrase
openssl genrsa -aes256 -out ca.key 4096

# Create a self-signed certificate (CA)
openssl req -new -x509 -key ca.key -out ca.crt -days 3650 \
  -subj "/CN=My Root CA/O=Acme/C=US"

# Generate a CSR
openssl req -new -key server.key -out server.csr \
  -subj "/CN=example.com/O=Acme/C=US"

# Sign CSR with CA
openssl x509 -req -in server.csr \
  -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out server.crt -days 365

# Inspect certificate
openssl x509 -text -noout -in server.crt

# Inspect CSR
openssl req -text -noout -in server.csr

# Verify cert against CA
openssl verify -CAfile ca.crt server.crt

# Check cert expiry
openssl x509 -enddate -noout -in server.crt

# Convert PEM to DER
openssl x509 -in cert.pem -outform DER -out cert.der

# Convert PEM to PKCS#12 (PFX)
openssl pkcs12 -export -in server.crt -inkey server.key -out server.pfx

# Extract cert from PKCS#12
openssl pkcs12 -in server.pfx -nokeys -out server.crt

# Check which cert a key belongs to (compare modulus)
openssl rsa -modulus -noout -in server.key | md5sum
openssl x509 -modulus -noout -in server.crt | md5sum
```

### Certificate Chain Validation

```bash
# Build a bundle (server cert + intermediate CA)
cat server.crt intermediate.crt > bundle.pem

# Verify with full chain
openssl verify -CAfile root.crt -untrusted intermediate.crt server.crt
```

### System Trust Store

```bash
# Kali/Debian — add CA to system trust
cp myca.crt /usr/local/share/ca-certificates/myca.crt
update-ca-certificates

# Files affected
ls /etc/ssl/certs/            # symlinks to trusted certs
cat /etc/ssl/certs/ca-certificates.crt  # bundle used by most tools
```

---

## 331.2 — TLS and Transport Layer Security

### TLS Concepts

| Version | Status |
|---------|--------|
| SSLv2, SSLv3 | Deprecated — must be disabled |
| TLS 1.0, 1.1 | Deprecated — disable where possible |
| TLS 1.2 | Acceptable — widely supported |
| TLS 1.3 | Preferred — faster, more secure |

### Apache TLS Configuration

```bash
# Enable SSL module and default SSL site
a2enmod ssl
a2ensite default-ssl
systemctl restart apache2

# Minimal SSL VirtualHost
<VirtualHost *:443>
    ServerName example.com
    SSLEngine on
    SSLCertificateFile      /etc/ssl/certs/server.crt
    SSLCertificateKeyFile   /etc/ssl/private/server.key
    SSLCertificateChainFile /etc/ssl/certs/ca-chain.crt

    # Modern TLS settings
    SSLProtocol             all -SSLv3 -TLSv1 -TLSv1.1
    SSLCipherSuite          ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256
    SSLHonorCipherOrder     off
    SSLSessionTickets       off
</VirtualHost>
```

```bash
# Test TLS connection
openssl s_client -connect example.com:443 -showcerts

# Test specific TLS version
openssl s_client -connect example.com:443 -tls1_2
openssl s_client -connect example.com:443 -tls1_3

# Check supported ciphers
nmap --script ssl-enum-ciphers -p 443 example.com
```

---

## 331.3 — Encrypted Storage

### LUKS (Linux Unified Key Setup)

LUKS is the standard Linux disk encryption. It stores header metadata at the start of the device, supporting up to 8 key slots.

```bash
# Format device with LUKS (will DESTROY all data)
cryptsetup luksFormat /dev/sdb1

# Open (map) LUKS device
cryptsetup luksOpen /dev/sdb1 myencrypted

# Create filesystem on the mapped device
mkfs.ext4 /dev/mapper/myencrypted

# Mount it
mount /dev/mapper/myencrypted /mnt/secure

# Unmount and close
umount /mnt/secure
cryptsetup luksClose myencrypted

# Show LUKS header info
cryptsetup luksDump /dev/sdb1

# Add a new key slot (max 8 total)
cryptsetup luksAddKey /dev/sdb1

# Remove a key slot
cryptsetup luksKillSlot /dev/sdb1 1

# Backup LUKS header (CRITICAL — loss = data loss)
cryptsetup luksHeaderBackup /dev/sdb1 --header-backup-file luks-header.bak

# Restore LUKS header
cryptsetup luksHeaderRestore /dev/sdb1 --header-backup-file luks-header.bak
```

**Auto-mount via `/etc/crypttab` + `/etc/fstab`:**
```
# /etc/crypttab
myencrypted  /dev/sdb1  none  luks

# /etc/fstab
/dev/mapper/myencrypted  /mnt/secure  ext4  defaults  0 2
```

### eCryptfs (File-level Encryption)

```bash
# Install
apt install ecryptfs-utils

# Mount encrypted directory
mount -t ecryptfs /home/user/.private /home/user/Private

# Migrate home directory to eCryptfs
ecryptfs-migrate-home -u username

# Key management
ecryptfs-add-passphrase
ecryptfs-unwrap-passphrase ~/.ecryptfs/wrapped-passphrase
```

---

## 331.4 — DNSSEC

### DNSSEC Concepts

| Record | Purpose |
|--------|---------|
| DNSKEY | Stores public key (ZSK and KSK) |
| RRSIG | Cryptographic signature over an RR set |
| DS | Delegation Signer — links child zone to parent |
| NSEC/NSEC3 | Authenticated denial of existence |

### Key Types

- **ZSK (Zone Signing Key):** Signs individual RR sets in the zone
- **KSK (Key Signing Key):** Signs the DNSKEY RR set; referenced by DS in parent zone

### BIND DNSSEC Configuration

```bash
# Generate ZSK and KSK for a zone
dnssec-keygen -a ECDSAP256SHA256 -n ZONE example.com          # ZSK
dnssec-keygen -a ECDSAP256SHA256 -n ZONE -f KSK example.com   # KSK

# Sign zone file
dnssec-signzone -A -3 $(head -c 1000 /dev/random | sha1sum | cut -b 1-16) \
  -N INCREMENT -o example.com -t example.com.zone

# named.conf zone configuration for DNSSEC
zone "example.com" {
    type master;
    file "/etc/bind/zones/example.com.zone.signed";
    auto-dnssec maintain;
    inline-signing yes;
    key-directory "/etc/bind/keys";
};

# Verify DNSSEC signatures
dig +dnssec example.com A
dig +short DS example.com @parent-nameserver
```

---

## Practice Questions

1. You need to inspect the Subject Alternative Names in a certificate. Which openssl command and flag do you use?
   > `openssl x509 -text -noout -in cert.pem` — look for the `X509v3 Subject Alternative Name` extension

2. A LUKS-encrypted volume has 3 key slots used. What is the maximum number of additional passphrases you can add?
   > 5 (LUKS supports 8 key slots total)

3. Which DNSSEC record type provides authenticated denial of existence for a queried name?
   > `NSEC` or `NSEC3`

4. What is the difference between CRL and OCSP?
   > CRL is a downloadable list of revoked certificates (batch); OCSP provides real-time per-certificate status queries

5. After modifying `/etc/ssl/certs/`, what command must you run to update the system trust bundle?
   > `update-ca-certificates`
