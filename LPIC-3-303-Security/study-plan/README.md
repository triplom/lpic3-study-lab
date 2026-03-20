# 303 Security — Study Plan (8 Weeks)

> Adjust pace to your background. Security professionals may move faster through Topics 334–335.

---

## Week-by-Week Breakdown

### Week 1 — Cryptography Foundations (Topic 331 Part 1)
**Goal:** Understand X.509, PKI, and openssl basics

- [ ] Read [331-cryptography.md](../exam-objectives/331-cryptography.md) — PKI section
- [ ] Lab: Generate a self-signed CA and server cert with `openssl`
- [ ] Lab: Inspect a certificate (`openssl x509 -text -in cert.pem`)
- [ ] Study: Certificate chain validation, trust anchors, CRL vs OCSP

**Commands to master:**
```bash
openssl genrsa -out ca.key 4096
openssl req -new -x509 -key ca.key -out ca.crt -days 3650
openssl req -new -key server.key -out server.csr
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -out server.crt
```

---

### Week 2 — TLS & Encrypted Storage (Topic 331 Part 2)
**Goal:** Configure TLS for Apache, implement LUKS and eCryptfs

- [ ] Lab: Configure Apache with TLS using your self-signed cert
- [ ] Lab: Create and mount a LUKS-encrypted volume
- [ ] Lab: Set up eCryptfs home directory encryption
- [ ] Study: DNSSEC concepts and BIND configuration

**Commands to master:**
```bash
cryptsetup luksFormat /dev/sdX
cryptsetup luksOpen /dev/sdX myvolume
mkfs.ext4 /dev/mapper/myvolume
mount /dev/mapper/myvolume /mnt/secure
```

---

### Week 3 — Host Security: Hardening (Topic 332 Part 1)
**Goal:** System hardening, Mandatory Access Controls configuration

- [ ] Read [332-host-security.md](../exam-objectives/332-host-security.md)
- [ ] Lab: Configure `auditd` rules and review audit logs
- [ ] Study: cgroups v1 vs v2, ulimits, resource constraints
- [ ] Lab: Set per-user resource limits in `/etc/security/limits.conf`

**Commands to master:**
```bash
auditctl -w /etc/passwd -p wa -k passwd_changes
ausearch -k passwd_changes
aureport --summary
ulimit -a
systemctl show --property=CPUQuota <service>
```

---

### Week 4 — Host Security: Intrusion Detection (Topic 332 Part 2)
**Goal:** Implement rkhunter, AIDE, and chkrootkit

- [ ] Lab: Install and configure `rkhunter`; generate a baseline
- [ ] Lab: Install and configure `AIDE`; detect file changes
- [ ] Lab: Run `chkrootkit` and interpret output
- [ ] Study: Review output analysis and false positives

**Commands to master:**
```bash
rkhunter --update && rkhunter --check
aide --init && cp /var/lib/aide/aide.db.new /var/lib/aide/aide.db
aide --check
chkrootkit
```

---

### Week 5 — Access Control (Topic 333)
**Goal:** DAC/ACLs, SELinux, AppArmor

- [ ] Read [333-access-control.md](../exam-objectives/333-access-control.md)
- [ ] Lab: Set POSIX ACLs and extended attributes on files
- [ ] Lab: Work with SELinux modes, contexts, and boolean settings
- [ ] Lab: Create and enforce an AppArmor profile

**Commands to master:**
```bash
setfacl -m u:alice:rwx /data/project
getfacl /data/project
getenforce && setenforce 1
ls -Z && chcon -t httpd_sys_content_t /var/www/html/index.html
aa-status && aa-enforce /etc/apparmor.d/usr.sbin.nginx
```

---

### Week 6 — Network Security (Topic 334 Part 1)
**Goal:** FreeRADIUS, packet analysis, IDS/IPS

- [ ] Read [334-network-security.md](../exam-objectives/334-network-security.md)
- [ ] Lab: Capture and analyze traffic with `tcpdump` and `wireshark`
- [ ] Lab: Configure basic `snort` rules
- [ ] Study: FreeRADIUS concepts (EAP, PEAP, MSCHAPv2)

**Commands to master:**
```bash
tcpdump -i eth0 -w capture.pcap 'port 443'
tcpdump -r capture.pcap
snort -A console -c /etc/snort/snort.conf -i eth0
```

---

### Week 7 — Network Security: Firewall & VPN (Topic 334 Part 2)
**Goal:** iptables/ipset, OpenVPN, WireGuard, IPsec

- [ ] Lab: Build a stateful firewall with `iptables`
- [ ] Lab: Set up an OpenVPN server and client
- [ ] Lab: Configure a WireGuard tunnel
- [ ] Study: IPsec concepts (IKEv1/v2, ESP, AH)

**Commands to master:**
```bash
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -p tcp --dport 22 -j ACCEPT
iptables -P INPUT DROP
ipset create blacklist hash:ip
openvpn --config server.conf
wg-quick up wg0
```

---

### Week 8 — Threats, Vulnerability Assessment & Review (Topic 335)
**Goal:** Threat types, pen testing methodology, nmap, Metasploit

- [ ] Read [335-threats-vulnerability.md](../exam-objectives/335-threats-vulnerability.md)
- [ ] Lab: Full nmap scan pipeline (host discovery → service scan → NSE scripts)
- [ ] Lab: Run a basic Metasploit scan against a local VM
- [ ] Review all cheatsheets
- [ ] Take a full practice exam

**Commands to master:**
```bash
nmap -sn 192.168.1.0/24                      # Host discovery
nmap -sV -sC -O 192.168.1.100                # Service/OS detection
nmap --script vuln 192.168.1.100             # Vuln NSE scripts
msfconsole -q -x "db_nmap -sV 192.168.1.100; exit"
```

---

## Exam Day Tips

1. Read every question twice — fill-in-the-blank answers must be exact
2. Flag uncertain questions and return to them
3. Know command syntax by heart — man pages not available during exam
4. Focus on weight: cryptography and network security carry the most marks
5. Allow 10 minutes at the end to review flagged questions
