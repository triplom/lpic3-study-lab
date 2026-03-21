# LPIC-3 303 Security — Hands-On Labs

All labs run on **Kali Linux**. Tools used are pre-installed or installable via `apt`.

---

## Lab Environment Setup

```bash
# Verify key tools are available
openssl version
cryptsetup --version
iptables --version
nmap --version
wireshark --version || tshark --version
wg --version
auditctl --version || dpkg -l auditd
```

---

## Girus Warm-Up Index

Run these before starting the labs.

| Warm-Up | Girus Lab ID | Maps to 303 Lab |
|---------|-------------|----------------|
| [WU-1: Linux Permissions](girus-warmups.md#wu-1-linux-permissions-and-access-control) | `linux-permissoes-arquivos` | Lab 4 (AppArmor/Access Control) |
| [WU-2: User Management](girus-warmups.md#wu-2-user-and-group-management) | `linux-gerenciamento-usuarios` | Lab 3 (auditd) |
| [WU-3: System Monitoring](girus-warmups.md#wu-3-system-monitoring-and-processes) | `linux-monitoramento-sistema` | Lab 3 (auditd), Lab 7 (nmap) |

```bash
girus lab start linux-permissoes-arquivos
xdg-open http://localhost:8000
```

---

## Lab 1 — Build a PKI from Scratch

> **No direct Girus mapping** — practice the full OpenSSL workflow manually.

**Objective:** Practice X.509 cert generation (Topic 331)

**Time:** ~30 minutes

### Step 1: Create directory structure

```bash
mkdir -p /tmp/pkilab/{ca,server,client}
cd /tmp/pkilab
```

### Step 2: Create Root CA

```bash
openssl genrsa -out ca/ca.key 4096
openssl req -new -x509 -key ca/ca.key -out ca/ca.crt -days 3650 \
  -subj "/CN=Lab Root CA/O=LPIC3Lab/C=US"
```

**Expected output:**
```
Generating RSA private key, 4096 bit long modulus (2 primes)
...
```

```bash
openssl x509 -noout -text -in ca/ca.crt | grep -E "Subject:|Issuer:|Not After"
```

**Expected output:**
```
        Issuer: CN = Lab Root CA, O = LPIC3Lab, C = US
        Subject: CN = Lab Root CA, O = LPIC3Lab, C = US
        Not After : Mar 21 00:00:00 2036 GMT
```

### Step 3: Create server key and CSR

```bash
openssl genrsa -out server/server.key 2048
openssl req -new -key server/server.key -out server/server.csr \
  -subj "/CN=labserver.local/O=LPIC3Lab/C=US"
```

### Step 4: Sign server cert with CA

```bash
openssl x509 -req -in server/server.csr \
  -CA ca/ca.crt -CAkey ca/ca.key -CAcreateserial \
  -out server/server.crt -days 365
```

**Expected output:**
```
Signature ok
subject=CN = labserver.local, O = LPIC3Lab, C = US
Getting CA Private Key
```

### Step 5: Verify and inspect

```bash
openssl verify -CAfile ca/ca.crt server/server.crt
```

**Expected output:**
```
server/server.crt: OK
```

```bash
openssl x509 -text -noout -in server/server.crt | head -20
```

### Step 6: Confirm key matches cert (modulus check)

```bash
openssl rsa -modulus -noout -in server/server.key | md5sum
openssl x509 -modulus -noout -in server/server.crt | md5sum
```

**Expected output (both lines must match):**
```
a1b2c3d4e5f6...  -
a1b2c3d4e5f6...  -
```

### Step 7: Test TLS handshake

```bash
openssl s_server -cert server/server.crt -key server/server.key \
  -CAfile ca/ca.crt -port 4443 &
sleep 1
echo | openssl s_client -connect localhost:4443 -CAfile ca/ca.crt 2>&1 | \
  grep -E "Verify return|subject|issuer"
```

**Expected output:**
```
subject=CN = labserver.local, O = LPIC3Lab, C = US
issuer=CN = Lab Root CA, O = LPIC3Lab, C = US
Verify return code: 0 (ok)
```

```bash
kill %1 2>/dev/null; true
```

### Validation Checklist

- [ ] `openssl verify` returns `server/server.crt: OK`
- [ ] Modulus hashes match between key and cert
- [ ] `s_client` shows `Verify return code: 0 (ok)`
- [ ] Cert issuer is `Lab Root CA`, subject is `labserver.local`

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `unable to get local issuer certificate` | Wrong CA file | Use `-CAfile ca/ca.crt` pointing to the actual CA |
| `modulus hashes don't match` | Key and cert don't belong together | Regenerate CSR from the same key |
| `unable to write 'random state'` | Permission issue | Run from `/tmp` or user-writable directory |
| `s_server: Address already in use` | Port 4443 busy | `kill $(lsof -ti:4443)` |

---

## Lab 2 — LUKS Encrypted Volume (Loop Device)

**Objective:** Practice LUKS disk encryption (Topic 331)

**Time:** ~20 minutes

### Step 1: Create disk image and loop device

```bash
dd if=/dev/zero of=/tmp/encrypted.img bs=1M count=100
LOOP=$(losetup -f --show /tmp/encrypted.img)
echo "Loop device: $LOOP"
```

**Expected output:**
```
100+0 records in
100+0 records out
104857600 bytes (105 MB, 100 MiB) copied, ...
Loop device: /dev/loop0
```

### Step 2: Format with LUKS

```bash
cryptsetup luksFormat $LOOP
# Type YES (uppercase) then enter passphrase twice
```

**Expected output:**
```
WARNING!
========
This will overwrite data on /dev/loop0 irrevocably.

Are you sure? (Type 'yes' in capital letters): YES
Enter passphrase for /dev/loop0:
Verify passphrase:
```

### Step 3: Open, format, and mount

```bash
cryptsetup luksOpen $LOOP mylab
mkfs.ext4 /dev/mapper/mylab
mkdir -p /mnt/secure
mount /dev/mapper/mylab /mnt/secure
echo "Secret data" > /mnt/secure/secret.txt
ls -la /mnt/secure/
```

**Expected output (`ls`):**
```
total 20
drwxr-xr-x  3 root root  4096 Mar 21 10:00 .
drwxr-xr-x 12 root root  4096 Mar 21 10:00 ..
drwx------  2 root root 16384 Mar 21 10:00 lost+found
-rw-r--r--  1 root root    12 Mar 21 10:01 secret.txt
```

### Step 4: Inspect LUKS header

```bash
umount /mnt/secure
cryptsetup luksClose mylab
cryptsetup luksDump $LOOP | grep -E "Version:|UUID:|keyslot"
```

**Expected output:**
```
Version:        2
UUID:           xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
  Keyslots:
```

### Step 5: Add backup key slot

```bash
cryptsetup luksAddKey $LOOP
# Enter existing passphrase, then new backup passphrase

cryptsetup luksDump $LOOP | grep -i "key slot"
```

### Step 6: Backup the LUKS header

```bash
cryptsetup luksHeaderBackup $LOOP --header-backup-file /tmp/luks-header.bak
ls -lh /tmp/luks-header.bak
```

**Expected output:**
```
-rw------- 1 root root 16M Mar 21 10:05 /tmp/luks-header.bak
```

### Step 7: Cleanup

```bash
losetup -d $LOOP
```

### Validation Checklist

- [ ] `cryptsetup luksOpen` succeeded with correct passphrase
- [ ] Filesystem mounted and file written to `/mnt/secure/`
- [ ] `luksDump` shows UUID and keyslot info
- [ ] Header backup file exists and is owner-readable only (`-rw-------`)
- [ ] Second key slot added successfully

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `Failed to write to key storage` | `luksFormat` not run as root | Use `sudo` |
| `Device or resource busy` on `luksClose` | Filesystem still mounted | `umount /mnt/secure` first |
| `No key available with this passphrase` | Wrong passphrase | Re-enter correct passphrase |
| Loop device not found | `losetup` failed | Check `losetup -l` for existing devices |

---

## Lab 3 — auditd Monitoring

> **Girus Warmup:** Run `girus lab start linux-monitoramento-sistema` before this lab.

**Objective:** Configure and test Linux audit system (Topic 332)

**Time:** ~20 minutes

### Step 1: Install and start auditd

```bash
apt install -y auditd audispd-plugins
systemctl start auditd
systemctl is-active auditd
```

**Expected output:**
```
active
```

### Step 2: Add audit rules

```bash
auditctl -w /etc/passwd -p wa -k passwd_mod
auditctl -w /etc/sudoers -p wa -k sudoers_mod
auditctl -w /tmp -p x -k tmp_exec

auditctl -l
```

**Expected output:**
```
-w /etc/passwd -p wa -k passwd_mod
-w /etc/sudoers -p wa -k sudoers_mod
-w /tmp -p x -k tmp_exec
```

### Step 3: Trigger an audit event

```bash
echo "# test comment" >> /etc/passwd
ausearch -k passwd_mod
```

**Expected output (excerpt):**
```
type=SYSCALL msg=audit(1234567890.123:456): arch=c000003e syscall=257 success=yes ...
type=PATH msg=audit(1234567890.123:456): ... name="/etc/passwd" nametype=NORMAL ...
```

### Step 4: Human-readable search

```bash
ausearch -k passwd_mod -i
```

**Expected output (excerpt):**
```
type=SYSCALL ... comm="bash" exe="/usr/bin/bash" key=passwd_mod
type=PATH ... name="/etc/passwd" ...
```

### Step 5: Audit reports

```bash
aureport --summary
aureport --auth
aureport --file
```

**Expected output (`--summary` excerpt):**
```
Summary Report
======================
Range of time in logs: ...
Number of changes in configuration: 0
Number of changes to accounts, groups, or roles: 0
Number of logins: x
Number of failed logins: x
Number of authentications: x
Number of failed authentications: x
Number of users: x
...
```

### Step 6: Cleanup

```bash
sed -i '$ d' /etc/passwd   # Remove the test line added earlier
auditctl -D
```

**Expected output:**
```
No rules
```

### Validation Checklist

- [ ] `systemctl is-active auditd` shows `active`
- [ ] `auditctl -l` shows 3 rules (passwd, sudoers, tmp)
- [ ] `ausearch -k passwd_mod` returns at least 1 event
- [ ] `aureport --summary` shows non-zero log entries
- [ ] `/etc/passwd` test line removed cleanly

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `auditctl: Error sending add rule` | auditd not running | `systemctl start auditd` |
| `ausearch` returns nothing | Rule not triggered yet | Ensure the watched operation happened after rule was added |
| `auditd.service failed` | Permission denied | Run as root |
| `No log found` | Log rotation | Check `/var/log/audit/audit.log` exists |

---

## Lab 4 — AppArmor Profile

> **Girus Warmup:** Run `girus lab start linux-permissoes-arquivos` before this lab.

**Objective:** Work with AppArmor profiles (Topic 333)

**Time:** ~25 minutes

### Step 1: Check AppArmor status

```bash
aa-status
```

**Expected output (excerpt):**
```
apparmor module is loaded.
xx profiles are loaded.
xx profiles are in enforce mode.
xx profiles are in complain mode.
```

### Step 2: Create a test script to profile

```bash
cat > /usr/local/bin/testapp.sh << 'EOF'
#!/bin/bash
cat /etc/hostname
echo "running" > /tmp/testapp.out
EOF
chmod +x /usr/local/bin/testapp.sh
```

### Step 3: Create and load AppArmor profile manually

```bash
cat > /etc/apparmor.d/usr.local.bin.testapp.sh << 'EOF'
#include <tunables/global>

/usr/local/bin/testapp.sh {
  #include <abstractions/base>
  #include <abstractions/bash>

  /usr/local/bin/testapp.sh r,
  /bin/bash ix,
  /bin/cat ix,
  /etc/hostname r,
  /tmp/testapp.out w,
}
EOF

apparmor_parser -r /etc/apparmor.d/usr.local.bin.testapp.sh
```

**Expected output (no output = success).**

### Step 4: Put profile in enforce mode

```bash
aa-enforce /etc/apparmor.d/usr.local.bin.testapp.sh
aa-status | grep testapp
```

**Expected output:**
```
   /usr/local/bin/testapp.sh
```
_(Listed under enforce mode)_

### Step 5: Test allowed operation

```bash
/usr/local/bin/testapp.sh
```

**Expected output:**
```
KALI-LAPTOP
```

_(Or whatever the hostname is — no AppArmor denial.)_

### Step 6: Test denied operation and check denial log

```bash
# Try reading /etc/shadow (not in profile)
su -c "cat /etc/shadow" nobody 2>&1 | head -3
sleep 1
grep apparmor /var/log/syslog | tail -5
```

**Expected output (syslog):**
```
kernel: [xxx] audit: type=1400 audit(...): apparmor="DENIED" operation="open" profile="/usr/local/bin/testapp.sh" ...
```

### Validation Checklist

- [ ] `aa-status` shows profile loaded
- [ ] `/usr/local/bin/testapp.sh` runs and outputs hostname
- [ ] `/tmp/testapp.out` file created by script
- [ ] AppArmor denials appear in syslog for denied operations
- [ ] `aa-enforce` shows profile in enforce mode

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `apparmor_parser: invalid syntax` | Typo in profile | Check `{}` brackets and `,` terminators |
| Profile not loading | AppArmor kernel module not loaded | `modprobe apparmor` |
| `Permission denied` on allowed file | Profile doesn't include the path | Add path to profile and reload |
| Denial not appearing in syslog | auditd not running | `systemctl start auditd` |

---

## Lab 5 — Stateful Firewall with iptables

**Objective:** Build and test a stateful packet filter (Topic 334)

**Time:** ~20 minutes

### Step 1: Save current rules

```bash
iptables-save > /tmp/iptables-backup.rules
echo "Backup saved to /tmp/iptables-backup.rules"
```

### Step 2: Flush and set policy

```bash
iptables -F
iptables -X
iptables -Z
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT
```

### Step 3: Add rules

```bash
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -p tcp --dport 22 -j ACCEPT
iptables -A INPUT -p icmp --icmp-type echo-request -j ACCEPT

iptables -L -v -n --line-numbers
```

**Expected output:**
```
Chain INPUT (policy DROP 0 packets, 0 bytes)
num   pkts bytes target  prot  opt  in   out   source     destination
1        0     0 ACCEPT  all   --   lo   any   0.0.0.0/0  0.0.0.0/0
2        0     0 ACCEPT  all   --   any  any   anywhere   anywhere    state RELATED,ESTABLISHED
3        0     0 ACCEPT  tcp   --   any  any   anywhere   anywhere    tcp dpt:ssh
4        0     0 ACCEPT  icmp  --   any  any   anywhere   anywhere    icmp echo-request

Chain FORWARD (policy DROP 0 packets, 0 bytes)

Chain OUTPUT (policy ACCEPT 0 packets, 0 bytes)
```

### Step 4: Test connectivity

```bash
ping -c 2 127.0.0.1
```

**Expected output:**
```
PING 127.0.0.1 (127.0.0.1) 56(84) bytes of data.
64 bytes from 127.0.0.1: icmp_seq=1 ttl=64 time=0.038 ms
64 bytes from 127.0.0.1: icmp_seq=2 ttl=64 time=0.042 ms
--- 127.0.0.1 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss
```

### Step 5: Add ipset blacklist

```bash
ipset create blacklist hash:ip 2>/dev/null || ipset flush blacklist
ipset add blacklist 192.0.2.1
iptables -I INPUT 1 -m set --match-set blacklist src -j DROP

iptables -L INPUT 1 -n
```

**Expected output:**
```
target  prot  opt  source    destination
DROP    all   --   anywhere  anywhere   match-set blacklist src
```

### Step 6: Restore original rules

```bash
iptables-restore < /tmp/iptables-backup.rules
echo "Rules restored"
iptables -L -n | head -5
```

**Expected output:**
```
Rules restored
Chain INPUT (policy ACCEPT)
...
```

### Validation Checklist

- [ ] Backup file `/tmp/iptables-backup.rules` created before changes
- [ ] `iptables -L -n` shows DROP policies on INPUT and FORWARD
- [ ] Loopback ping succeeds (rule 1 allows loopback)
- [ ] SSH rule present (port 22)
- [ ] `ipset list blacklist` shows `192.0.2.1`
- [ ] Rules successfully restored from backup

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `iptables: Module ip_set not found` | ipset kernel module missing | `modprobe ip_set` |
| SSH session dropped after setting DROP | SSH rule not added before policy change | Add SSH rule before setting DROP policy |
| `iptables-restore: line X failed` | Backup file corrupt | Re-run `iptables-save > backup` |
| `can't initialize iptables table` | Running without root | Use `sudo` |

---

## Lab 6 — WireGuard VPN

**Objective:** Create a WireGuard tunnel (Topic 334)

**Time:** ~20 minutes

### Step 1: Install and generate keys

```bash
apt install -y wireguard

wg genkey | tee /etc/wireguard/wg0_private.key | wg pubkey > /etc/wireguard/wg0_public.key
SERVER_PRIV=$(cat /etc/wireguard/wg0_private.key)
SERVER_PUB=$(cat /etc/wireguard/wg0_public.key)

wg genkey | tee /tmp/client_priv.key | wg pubkey > /tmp/client_pub.key
CLIENT_PRIV=$(cat /tmp/client_priv.key)
CLIENT_PUB=$(cat /tmp/client_pub.key)

echo "Server public key: $SERVER_PUB"
echo "Client public key: $CLIENT_PUB"
```

### Step 2: Create server config

```bash
cat > /etc/wireguard/wg0.conf << EOF
[Interface]
Address = 10.99.0.1/24
ListenPort = 51820
PrivateKey = $SERVER_PRIV

[Peer]
PublicKey = $CLIENT_PUB
AllowedIPs = 10.99.0.2/32
EOF

cat /etc/wireguard/wg0.conf
```

**Expected output (excerpt):**
```
[Interface]
Address = 10.99.0.1/24
ListenPort = 51820
PrivateKey = <base64-key>

[Peer]
PublicKey = <base64-key>
AllowedIPs = 10.99.0.2/32
```

### Step 3: Create client config

```bash
cat > /tmp/wg-client.conf << EOF
[Interface]
Address = 10.99.0.2/24
PrivateKey = $CLIENT_PRIV

[Peer]
PublicKey = $SERVER_PUB
Endpoint = 127.0.0.1:51820
AllowedIPs = 10.99.0.1/32
PersistentKeepalive = 25
EOF
```

### Step 4: Start server interface

```bash
wg-quick up wg0
wg show
```

**Expected output (`wg show`):**
```
interface: wg0
  public key: <server-pubkey>
  private key: (hidden)
  listening port: 51820

peer: <client-pubkey>
  allowed ips: 10.99.0.2/32
```

### Step 5: Simulate client in network namespace

```bash
ip netns add client-ns
ip netns exec client-ns ip link set lo up
ip link add wg-client type wireguard
ip link set wg-client netns client-ns
ip netns exec client-ns wg setconf wg-client /tmp/wg-client.conf
ip netns exec client-ns ip addr add 10.99.0.2/24 dev wg-client
ip netns exec client-ns ip link set wg-client up

ip netns exec client-ns ping -c 3 10.99.0.1
```

**Expected output:**
```
PING 10.99.0.1 (10.99.0.1) 56(84) bytes of data.
64 bytes from 10.99.0.1: icmp_seq=1 ttl=64 time=0.5 ms
64 bytes from 10.99.0.1: icmp_seq=2 ttl=64 time=0.4 ms
64 bytes from 10.99.0.1: icmp_seq=3 ttl=64 time=0.4 ms
--- 10.99.0.1 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss
```

### Step 6: Cleanup

```bash
ip netns exec client-ns ip link delete wg-client
ip netns delete client-ns
wg-quick down wg0
```

### Validation Checklist

- [ ] `wg show` displays server pubkey and listening port 51820
- [ ] Client config has correct server public key in `[Peer]`
- [ ] Ping from client namespace to server `10.99.0.1` succeeds
- [ ] `wg show` shows peer with `latest handshake` after ping
- [ ] Both interfaces cleaned up after lab

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `RTNETLINK: Operation not permitted` | Not running as root | Use `sudo` |
| `wg-quick: wg0 already exists` | Interface not cleaned up | `wg-quick down wg0` first |
| Ping fails between namespaces | Keys swapped | Verify client config has server pubkey in `[Peer]` |
| `wg: Invalid argument` | Malformed key | Regenerate keys with `wg genkey \| wg pubkey` |

---

## Lab 7 — nmap Recon Pipeline

> **Girus Warmup:** Run `girus lab start linux-monitoramento-sistema` for process and network monitoring.

**Objective:** Full recon scan pipeline (Topic 335)

**Time:** ~15 minutes

### Step 1: Host discovery

```bash
TARGET=127.0.0.1
nmap -sn $TARGET
```

**Expected output:**
```
Starting Nmap 7.x ...
Nmap scan report for localhost (127.0.0.1)
Host is up (0.000024s latency).
Nmap done: 1 IP address (1 host up) scanned in x.xx seconds
```

### Step 2: Port scan

```bash
nmap -sS -p- --min-rate 5000 $TARGET -oG /tmp/ports.grep
grep "Ports:" /tmp/ports.grep
```

**Expected output (example):**
```
Host: 127.0.0.1 ()    Ports: 22/open/tcp//ssh///, 80/open/tcp//http///...
```

### Step 3: Service version detection

```bash
nmap -sV -sC -p 22,80,443 $TARGET -oN /tmp/services.txt
cat /tmp/services.txt
```

**Expected output (excerpt):**
```
PORT    STATE  SERVICE VERSION
22/tcp  open   ssh     OpenSSH 9.x (protocol 2.0)
80/tcp  closed http
443/tcp closed https
```

### Step 4: NSE scripts

```bash
nmap --script "default and safe" $TARGET 2>/dev/null | head -30
```

### Step 5: OS detection

```bash
nmap -O $TARGET 2>/dev/null | grep -E "OS:|Running:"
```

**Expected output:**
```
OS details: Linux 4.x-5.x
Running: Linux 4.x|5.x
```

### Step 6: Full scan with XML output

```bash
nmap -A $TARGET -oX /tmp/full_scan.xml 2>/dev/null
echo "XML report saved. Lines: $(wc -l < /tmp/full_scan.xml)"
```

### Step 7: Metasploit import (optional)

```bash
msfconsole -q -x "db_import /tmp/full_scan.xml; hosts; services; exit" 2>/dev/null || \
  echo "Metasploit import: run 'db_import /tmp/full_scan.xml' in msfconsole"
```

### Validation Checklist

- [ ] `nmap -sn` shows `Host is up`
- [ ] Port scan output saved to `/tmp/ports.grep`
- [ ] Service version scan identifies SSH version
- [ ] XML report created at `/tmp/full_scan.xml`
- [ ] No scan errors (check for `FAILED` in output)

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `You requested a scan type which requires root` | `-sS` needs root | Run with `sudo nmap` |
| `0 hosts up` | Firewall blocking probes | Use `-Pn` to skip host discovery |
| Scan takes too long | Rate limiting | Add `--min-rate 5000` |
| XML output empty | Parse error | Add `2>/dev/null` or check with `--open` |

---

## Cleanup After All Labs

```bash
# Remove temporary files
rm -rf /tmp/pkilab /tmp/encrypted.img /tmp/wg-client.conf
rm -f /tmp/client_priv.key /tmp/client_pub.key /tmp/luks-header.bak
rm -f /tmp/ports.grep /tmp/services.txt /tmp/full_scan.xml
rm -f /usr/local/bin/testapp.sh /tmp/testapp.out /tmp/test_denied.sh

# Remove AppArmor test profile
rm -f /etc/apparmor.d/usr.local.bin.testapp.sh
apparmor_parser --remove /usr/local/bin/testapp.sh 2>/dev/null

# Remove auditd test rules
auditctl -D

# Remove WireGuard test keys
rm -f /etc/wireguard/wg0_private.key /etc/wireguard/wg0_public.key /etc/wireguard/wg0.conf

echo "Cleanup complete"
```

All labs run on **Kali Linux**. Tools used are pre-installed or installable via `apt`.

---

## Lab Environment Setup

```bash
# Verify key tools are available
openssl version
cryptsetup --version
iptables --version
nmap --version
wireshark --version || tshark --version
wg --version
auditctl --version || dpkg -l auditd
```

---

## Lab 1 — Build a PKI from Scratch

**Objective:** Practice X.509 cert generation (Topic 331)

**Time:** ~30 minutes

```bash
# Create working directory
mkdir -p /tmp/pkilab/{ca,server,client}
cd /tmp/pkilab

# Step 1: Create Root CA key and self-signed cert
openssl genrsa -out ca/ca.key 4096
openssl req -new -x509 -key ca/ca.key -out ca/ca.crt -days 3650 \
  -subj "/CN=Lab Root CA/O=LPIC3Lab/C=US"

# Step 2: Create server key and CSR
openssl genrsa -out server/server.key 2048
openssl req -new -key server/server.key -out server/server.csr \
  -subj "/CN=labserver.local/O=LPIC3Lab/C=US"

# Step 3: Sign the server cert with the CA
openssl x509 -req -in server/server.csr \
  -CA ca/ca.crt -CAkey ca/ca.key -CAcreateserial \
  -out server/server.crt -days 365

# Step 4: Verify
openssl verify -CAfile ca/ca.crt server/server.crt

# Step 5: Inspect
openssl x509 -text -noout -in server/server.crt | head -40

# Step 6: Confirm key matches cert
openssl rsa -modulus -noout -in server/server.key | md5sum
openssl x509 -modulus -noout -in server/server.crt | md5sum
# Both hashes should match

# Step 7: Test TLS with openssl s_server / s_client
openssl s_server -cert server/server.crt -key server/server.key \
  -CAfile ca/ca.crt -port 4443 &
sleep 1
openssl s_client -connect localhost:4443 -CAfile ca/ca.crt
```

**Expected outcome:** Server starts, client connects, cert verified.

---

## Lab 2 — LUKS Encrypted Volume (Loop Device)

**Objective:** Practice LUKS disk encryption (Topic 331)

**Time:** ~20 minutes

```bash
# Create a 100MB file to use as a disk image
dd if=/dev/zero of=/tmp/encrypted.img bs=1M count=100

# Set up as a loop device
LOOP=$(losetup -f --show /tmp/encrypted.img)
echo "Loop device: $LOOP"

# Format with LUKS
cryptsetup luksFormat $LOOP
# Type: YES (uppercase) and enter passphrase

# Open the LUKS volume
cryptsetup luksOpen $LOOP mylab

# Create filesystem
mkfs.ext4 /dev/mapper/mylab

# Mount it
mkdir -p /mnt/secure
mount /dev/mapper/mylab /mnt/secure

# Create a test file
echo "Secret data" > /mnt/secure/secret.txt
ls -la /mnt/secure/

# Unmount and close
umount /mnt/secure
cryptsetup luksClose mylab

# Inspect LUKS header
cryptsetup luksDump $LOOP

# Add a second key slot (backup passphrase)
cryptsetup luksAddKey $LOOP
# Enter existing passphrase, then new passphrase

# Check key slots
cryptsetup luksDump $LOOP | grep -i "key slot"

# Backup the header
cryptsetup luksHeaderBackup $LOOP --header-backup-file /tmp/luks-header.bak
ls -la /tmp/luks-header.bak

# Cleanup
losetup -d $LOOP
```

---

## Lab 3 — auditd Monitoring

**Objective:** Configure and test Linux audit system (Topic 332)

**Time:** ~20 minutes

```bash
# Install auditd if needed
apt install -y auditd audispd-plugins

# Start auditd
systemctl start auditd

# Add watch rules
auditctl -w /etc/passwd -p wa -k passwd_mod
auditctl -w /etc/sudoers -p wa -k sudoers_mod
auditctl -w /tmp -p x -k tmp_exec

# Verify rules
auditctl -l

# Trigger an event
echo "# test comment" >> /etc/passwd

# Search audit log
ausearch -k passwd_mod
ausearch -k passwd_mod -i   # interpret UIDs to names

# Run a report
aureport --summary
aureport --auth
aureport --file

# Cleanup test event (revert /etc/passwd change)
sed -i '$ d' /etc/passwd   # Remove last line
```

---

## Lab 4 — AppArmor Profile

**Objective:** Work with AppArmor profiles (Topic 333)

**Time:** ~25 minutes

```bash
# Check AppArmor status
aa-status

# Put an existing profile in complain mode
aa-complain /usr/sbin/sshd 2>/dev/null || \
  aa-complain /etc/apparmor.d/usr.sbin.sshd

# Create a simple test script to profile
cat > /usr/local/bin/testapp.sh << 'EOF'
#!/bin/bash
cat /etc/hostname
echo "running" > /tmp/testapp.out
EOF
chmod +x /usr/local/bin/testapp.sh

# Generate a profile
aa-genprof /usr/local/bin/testapp.sh &
GENPROF_PID=$!

# Run the app (in another terminal or background)
sleep 2
/usr/local/bin/testapp.sh

# Press S in aa-genprof to scan, then F to finish
# (If running non-interactively, kill aa-genprof and inspect /etc/apparmor.d/)
kill $GENPROF_PID 2>/dev/null

# View the generated profile
cat /etc/apparmor.d/usr.local.bin.testapp.sh 2>/dev/null || echo "Profile not generated (interactive required)"

# Manually create and load a simple profile
cat > /etc/apparmor.d/usr.local.bin.testapp.sh << 'EOF'
#include <tunables/global>

/usr/local/bin/testapp.sh {
  #include <abstractions/base>
  #include <abstractions/bash>

  /usr/local/bin/testapp.sh r,
  /bin/bash ix,
  /bin/cat ix,
  /etc/hostname r,
  /tmp/testapp.out w,
}
EOF

# Load the profile
apparmor_parser -r /etc/apparmor.d/usr.local.bin.testapp.sh

# Put it in enforce mode
aa-enforce /etc/apparmor.d/usr.local.bin.testapp.sh

# Test: allowed operation
/usr/local/bin/testapp.sh

# Test: denied operation (accessing /etc/shadow)
cat > /tmp/test_denied.sh << 'EOF'
#!/bin/bash
cat /etc/shadow
EOF
chmod +x /tmp/test_denied.sh

# Check syslog for AppArmor denials
sleep 1
grep apparmor /var/log/syslog | tail -5
```

---

## Lab 5 — Stateful Firewall with iptables

**Objective:** Build and test a stateful packet filter (Topic 334)

**Time:** ~20 minutes

```bash
# Save current rules (to restore after lab)
iptables-save > /tmp/iptables-backup.rules

# Flush existing rules
iptables -F
iptables -X
iptables -Z

# Set default DROP policy
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT

# Allow loopback
iptables -A INPUT -i lo -j ACCEPT

# Allow established/related
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# Allow SSH (adjust interface as needed)
iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# Allow ICMP (ping)
iptables -A INPUT -p icmp --icmp-type echo-request -j ACCEPT

# Test connectivity
ping -c 2 127.0.0.1    # Should work (loopback)
curl -s --max-time 5 http://example.com -o /dev/null && echo "HTTP OK" || echo "HTTP Blocked"

# Add ipset blacklist
ipset create blacklist hash:ip 2>/dev/null || ipset flush blacklist
ipset add blacklist 192.0.2.1    # RFC5737 test IP
iptables -I INPUT 1 -m set --match-set blacklist src -j DROP

# Show final rules
iptables -L -v -n --line-numbers

# Restore original rules
iptables-restore < /tmp/iptables-backup.rules
echo "Rules restored"
```

---

## Lab 6 — WireGuard VPN

**Objective:** Create a WireGuard tunnel (Topic 334)

**Time:** ~20 minutes

```bash
# Install WireGuard
apt install -y wireguard

# Generate server keys
wg genkey | tee /etc/wireguard/wg0_private.key | wg pubkey > /etc/wireguard/wg0_public.key
SERVER_PRIV=$(cat /etc/wireguard/wg0_private.key)
SERVER_PUB=$(cat /etc/wireguard/wg0_public.key)

# Generate client keys
wg genkey | tee /tmp/client_priv.key | wg pubkey > /tmp/client_pub.key
CLIENT_PRIV=$(cat /tmp/client_priv.key)
CLIENT_PUB=$(cat /tmp/client_pub.key)

# Create server config
cat > /etc/wireguard/wg0.conf << EOF
[Interface]
Address = 10.99.0.1/24
ListenPort = 51820
PrivateKey = $SERVER_PRIV

[Peer]
PublicKey = $CLIENT_PUB
AllowedIPs = 10.99.0.2/32
EOF

# Create client config
cat > /tmp/wg-client.conf << EOF
[Interface]
Address = 10.99.0.2/24
PrivateKey = $CLIENT_PRIV

[Peer]
PublicKey = $SERVER_PUB
Endpoint = 127.0.0.1:51820
AllowedIPs = 10.99.0.1/32
PersistentKeepalive = 25
EOF

# Start the server interface
wg-quick up wg0

# Start client (using a network namespace to simulate separate host)
ip netns add client-ns
ip netns exec client-ns ip link set lo up

# Bring up WireGuard in the namespace
ip link add wg-client type wireguard
ip link set wg-client netns client-ns
ip netns exec client-ns wg setconf wg-client /tmp/wg-client.conf
ip netns exec client-ns ip addr add 10.99.0.2/24 dev wg-client
ip netns exec client-ns ip link set wg-client up

# Test connectivity (client → server)
ip netns exec client-ns ping -c 3 10.99.0.1

# Check WireGuard status
wg show

# Cleanup
ip netns exec client-ns ip link delete wg-client
ip netns delete client-ns
wg-quick down wg0
```

---

## Lab 7 — nmap Recon Pipeline

**Objective:** Full recon scan pipeline (Topic 335)

**Time:** ~15 minutes

```bash
# Target: localhost (safe to scan)
TARGET=127.0.0.1

# Step 1: Host discovery
nmap -sn $TARGET

# Step 2: Port scan
nmap -sS -p- --min-rate 5000 $TARGET -oG /tmp/ports.grep

# Step 3: Service version detection
nmap -sV -sC -p 22,80,443 $TARGET -oN /tmp/services.txt
cat /tmp/services.txt

# Step 4: NSE scripts
nmap --script "default and safe" $TARGET

# Step 5: OS detection
nmap -O $TARGET

# Step 6: Full aggressive scan
nmap -A $TARGET -oX /tmp/full_scan.xml

# Step 7: Import to Metasploit (if msfconsole available)
msfconsole -q -x "db_import /tmp/full_scan.xml; hosts; services; exit" 2>/dev/null || \
  echo "Metasploit import: run 'db_import /tmp/full_scan.xml' in msfconsole"
```

---

## Cleanup After All Labs

```bash
# Remove temporary files
rm -rf /tmp/pkilab /tmp/encrypted.img /tmp/wg-client.conf
rm -f /tmp/client_priv.key /tmp/client_pub.key /tmp/luks-header.bak
rm -f /tmp/ports.grep /tmp/services.txt /tmp/full_scan.xml
rm -f /usr/local/bin/testapp.sh /tmp/testapp.out /tmp/test_denied.sh

# Remove AppArmor test profile
rm -f /etc/apparmor.d/usr.local.bin.testapp.sh
apparmor_parser --remove /usr/local/bin/testapp.sh 2>/dev/null

# Remove auditd test rules
auditctl -D

# Remove WireGuard test keys
rm -f /etc/wireguard/wg0_private.key /etc/wireguard/wg0_public.key /etc/wireguard/wg0.conf
```
