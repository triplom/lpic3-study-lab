# openssl Command Reference

## Key Generation

```bash
# RSA key (no passphrase)
openssl genrsa -out server.key 4096

# RSA key with AES-256 passphrase
openssl genrsa -aes256 -out ca.key 4096

# EC key (P-256)
openssl ecparam -name prime256v1 -genkey -noout -out ec.key

# Remove passphrase from key
openssl rsa -in server-enc.key -out server.key
```

## Certificate Operations

```bash
# Self-signed cert (CA)
openssl req -new -x509 -key ca.key -out ca.crt -days 3650

# Generate CSR
openssl req -new -key server.key -out server.csr

# Sign CSR with CA
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key \
  -CAcreateserial -out server.crt -days 365

# Inspect certificate
openssl x509 -text -noout -in server.crt

# Check expiry
openssl x509 -enddate -noout -in server.crt

# Verify cert chain
openssl verify -CAfile ca.crt server.crt

# Match key to cert (compare modulus hash)
openssl rsa -modulus -noout -in server.key | md5sum
openssl x509 -modulus -noout -in server.crt | md5sum
```

## Format Conversion

```bash
# PEM → DER
openssl x509 -in cert.pem -outform DER -out cert.der

# DER → PEM
openssl x509 -in cert.der -inform DER -outform PEM -out cert.pem

# PEM → PKCS#12 (PFX)
openssl pkcs12 -export -in server.crt -inkey server.key \
  -certfile ca.crt -out server.pfx

# PKCS#12 → PEM
openssl pkcs12 -in server.pfx -out server.pem -nodes
```

## TLS Testing

```bash
# Connect and show cert
openssl s_client -connect host:443 -showcerts

# Test specific TLS version
openssl s_client -connect host:443 -tls1_2
openssl s_client -connect host:443 -tls1_3

# Test with SNI
openssl s_client -connect host:443 -servername hostname

# Show full session info
openssl s_client -connect host:443 -sess_out session.pem
```

## Symmetric Encryption

```bash
# Encrypt file
openssl enc -aes-256-cbc -salt -in plain.txt -out enc.bin

# Decrypt file
openssl enc -d -aes-256-cbc -in enc.bin -out plain.txt

# Encrypt with explicit key/iv
openssl enc -aes-256-cbc -K <hex_key> -iv <hex_iv> -in file -out file.enc
```

## Hashing & HMAC

```bash
# File hash
openssl dgst -sha256 file.txt
openssl dgst -sha512 file.txt

# HMAC
openssl dgst -sha256 -hmac "secretkey" file.txt
```

## Random Data

```bash
# Generate random bytes (hex)
openssl rand -hex 32

# Generate random bytes (base64)
openssl rand -base64 32
```
