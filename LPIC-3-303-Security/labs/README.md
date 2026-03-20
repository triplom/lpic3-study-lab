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
