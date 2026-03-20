# Topic 334 — Network Security

## Overview

This topic covers network authentication (FreeRADIUS), packet analysis, intrusion detection (Snort/OpenVAS), packet filtering (iptables/nftables/ipset), and VPN technologies (OpenVPN, WireGuard, IPsec).

---

## 334.1 — Network Hardening

### Network Sysctl Hardening

```bash
# /etc/sysctl.d/99-network-security.conf

# Disable IP forwarding (unless this is a router)
net.ipv4.ip_forward = 0
net.ipv6.conf.all.forwarding = 0

# Enable reverse path filtering (anti-spoofing)
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1

# Disable ICMP redirects
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv6.conf.all.accept_redirects = 0

# Ignore ICMP broadcast pings (Smurf attack)
net.ipv4.icmp_echo_ignore_broadcasts = 1

# Enable TCP SYN cookies (SYN flood protection)
net.ipv4.tcp_syncookies = 1

# Log martian packets (packets with impossible source addresses)
net.ipv4.conf.all.log_martians = 1

# Apply immediately
sysctl -p /etc/sysctl.d/99-network-security.conf
```

---

## 334.2 — FreeRADIUS

### Concepts

| Term | Meaning |
|------|---------|
| RADIUS | Remote Authentication Dial-In User Service |
| NAS | Network Access Server (e.g., switch, AP, VPN gateway) |
| EAP | Extensible Authentication Protocol |
| PEAP | Protected EAP — wraps EAP in TLS tunnel |
| MSCHAPv2 | Common inner auth method with PEAP |
| Shared Secret | Password between NAS and RADIUS server |

### Key Files

| File | Purpose |
|------|---------|
| `/etc/freeradius/3.0/radiusd.conf` | Main daemon config |
| `/etc/freeradius/3.0/clients.conf` | Define NAS clients + shared secrets |
| `/etc/freeradius/3.0/users` | Local user database |
| `/etc/freeradius/3.0/mods-enabled/` | Enabled module symlinks |
| `/etc/freeradius/3.0/sites-enabled/` | Enabled virtual server configs |

```bash
# Install FreeRADIUS
apt install freeradius

# Test configuration
freeradius -X    # Run in debug mode (foreground)

# Add a NAS client (clients.conf)
client 192.168.1.0/24 {
    secret = mysecretkey
    shortname = lan
}

# Add local user (users file)
alice  Cleartext-Password := "password123"
       Reply-Message := "Welcome, %{User-Name}"

# Test authentication from CLI
radtest alice password123 localhost 0 testing123

# Start/stop service
systemctl start freeradius
systemctl enable freeradius
```

---

## 334.3 — Packet Analysis

### tcpdump

```bash
# Capture on interface
tcpdump -i eth0

# Capture to file
tcpdump -i eth0 -w /tmp/capture.pcap

# Read from file
tcpdump -r /tmp/capture.pcap

# Capture with BPF filter
tcpdump -i eth0 'port 443'
tcpdump -i eth0 'host 192.168.1.100 and port 80'
tcpdump -i eth0 'tcp and not port 22'
tcpdump -i eth0 'src net 10.0.0.0/8'

# Show packet content (hex + ASCII)
tcpdump -i eth0 -X -s 0 'port 80'

# Don't resolve hostnames/ports (faster)
tcpdump -i eth0 -nn 'port 53'

# Count packets per second (stats)
tcpdump -i eth0 --print -w /dev/null

# Capture N packets then stop
tcpdump -i eth0 -c 100 -w capture.pcap
```

### Wireshark / tshark (CLI)

```bash
# Capture with tshark
tshark -i eth0 -w capture.pcap

# Read and filter pcap
tshark -r capture.pcap -Y 'http.request.method == "POST"'
tshark -r capture.pcap -Y 'dns' -T fields -e dns.qry.name

# Follow TCP stream (recreate session)
tshark -r capture.pcap -z follow,tcp,ascii,0

# Statistics
tshark -r capture.pcap -q -z io,stat,1     # Packets per second
tshark -r capture.pcap -q -z endpoints,tcp  # TCP endpoint summary
```

---

## 334.4 — Intrusion Detection / Vulnerability Scanning

### Snort

```bash
# Install
apt install snort

# Test config
snort -T -c /etc/snort/snort.conf

# Run in IDS mode (alert to console)
snort -A console -c /etc/snort/snort.conf -i eth0

# Run in packet logging mode
snort -l /var/log/snort -c /etc/snort/snort.conf -i eth0

# Snort rule syntax
# action proto src_ip src_port direction dst_ip dst_port (options)
alert tcp any any -> $HOME_NET 22 \
  (msg:"SSH brute force attempt"; \
   threshold:type both,track by_src,count 5,seconds 60; \
   classtype:attempted-admin; sid:1000001; rev:1;)

# Alert on NMAP SYN scan
alert tcp any any -> any any \
  (msg:"NMAP SYN Scan"; flags:S; threshold:type both,track by_src,count 5,seconds 3; \
   sid:1000002; rev:1;)
```

### OpenVAS / GVM

```bash
# Install GVM (Greenbone Vulnerability Manager)
apt install gvm

# Initial setup (downloads feed — takes time)
gvm-setup

# Start services
gvm-start

# Check status
gvm-check-setup

# Access web UI: https://localhost:9392
# Default credentials set during gvm-setup

# CLI scan with gvm-cli (optional)
gvm-cli socket --xml "<get_tasks/>"
```

---

## 334.5 — Packet Filtering

### iptables

```bash
# View rules
iptables -L -v -n
iptables -L -v -n --line-numbers

# Default drop policy
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT

# Allow established/related
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# Allow loopback
iptables -A INPUT -i lo -j ACCEPT

# Allow specific services
iptables -A INPUT -p tcp --dport 22 -j ACCEPT    # SSH
iptables -A INPUT -p tcp --dport 80 -j ACCEPT    # HTTP
iptables -A INPUT -p tcp --dport 443 -j ACCEPT   # HTTPS

# Allow from specific source
iptables -A INPUT -s 192.168.1.0/24 -p tcp --dport 22 -j ACCEPT

# Log before dropping
iptables -A INPUT -j LOG --log-prefix "DROPPED: " --log-level 4
iptables -A INPUT -j DROP

# NAT / Masquerading (for routing)
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE

# Save and restore rules
iptables-save > /etc/iptables/rules.v4
iptables-restore < /etc/iptables/rules.v4
```

### ipset

```bash
# Create an IP set
ipset create blacklist hash:ip
ipset create whitelist hash:net

# Add entries
ipset add blacklist 192.168.1.100
ipset add whitelist 10.0.0.0/8

# Use in iptables
iptables -A INPUT -m set --match-set blacklist src -j DROP
iptables -A INPUT -m set --match-set whitelist src -j ACCEPT

# List sets
ipset list
ipset list blacklist

# Save/restore
ipset save > /etc/ipset.rules
ipset restore < /etc/ipset.rules
```

### nftables

```bash
# Check status
nft list ruleset

# Basic nftables table
nft add table ip filter
nft add chain ip filter INPUT '{ type filter hook input priority 0; policy drop; }'
nft add chain ip filter OUTPUT '{ type filter hook output priority 0; policy accept; }'
nft add chain ip filter FORWARD '{ type filter hook forward priority 0; policy drop; }'

# Add rules
nft add rule ip filter INPUT ct state established,related accept
nft add rule ip filter INPUT iif lo accept
nft add rule ip filter INPUT tcp dport 22 accept
nft add rule ip filter INPUT tcp dport { 80, 443 } accept

# Delete a rule
nft delete rule ip filter INPUT handle 5

# Persistent config
nft list ruleset > /etc/nftables.conf
systemctl enable nftables
```

---

## 334.6 — VPN Technologies

### OpenVPN

```bash
# Generate PKI (using Easy-RSA)
apt install easy-rsa
make-cadir /etc/openvpn/easy-rsa
cd /etc/openvpn/easy-rsa
./easyrsa init-pki
./easyrsa build-ca nopass
./easyrsa gen-dh
./easyrsa build-server-full server nopass
./easyrsa build-client-full client1 nopass

# Server config (/etc/openvpn/server.conf)
port 1194
proto udp
dev tun
ca /etc/openvpn/easy-rsa/pki/ca.crt
cert /etc/openvpn/easy-rsa/pki/issued/server.crt
key /etc/openvpn/easy-rsa/pki/private/server.key
dh /etc/openvpn/easy-rsa/pki/dh.pem
server 10.8.0.0 255.255.255.0
push "redirect-gateway def1 bypass-dhcp"
push "dhcp-option DNS 8.8.8.8"
keepalive 10 120
cipher AES-256-GCM
user nobody
group nogroup
persist-key
persist-tun
verb 3

# Start server
systemctl start openvpn@server
systemctl enable openvpn@server

# Start client
openvpn --config client.ovpn
```

### WireGuard

```bash
# Install
apt install wireguard

# Generate key pair (server)
wg genkey | tee /etc/wireguard/server_private.key | wg pubkey > /etc/wireguard/server_public.key

# Generate key pair (client)
wg genkey | tee client_private.key | wg pubkey > client_public.key

# Server config (/etc/wireguard/wg0.conf)
[Interface]
Address = 10.0.0.1/24
ListenPort = 51820
PrivateKey = <server_private_key>

# Optional: NAT for internet routing
PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PreDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE

[Peer]
# Client 1
PublicKey = <client_public_key>
AllowedIPs = 10.0.0.2/32

# Client config
[Interface]
Address = 10.0.0.2/24
PrivateKey = <client_private_key>
DNS = 1.1.1.1

[Peer]
PublicKey = <server_public_key>
Endpoint = <server_ip>:51820
AllowedIPs = 0.0.0.0/0   # Route all traffic through VPN

# Start WireGuard
wg-quick up wg0
systemctl enable wg-quick@wg0

# Check status
wg show
```

### IPsec Concepts

| Term | Meaning |
|------|---------|
| IKE | Internet Key Exchange — negotiates SAs |
| IKEv1 | Phase 1 (ISAKMP SA) + Phase 2 (IPsec SA) |
| IKEv2 | Simplified, faster, supports MOBIKE |
| AH | Authentication Header — integrity only, no encryption |
| ESP | Encapsulating Security Payload — encryption + integrity |
| SA | Security Association — one-directional channel |
| SPD | Security Policy Database — what traffic to protect |
| SAD | Security Association Database — current SAs |
| Transport Mode | Encrypts payload only; IP header unchanged |
| Tunnel Mode | Encrypts entire packet; new IP header added |

```bash
# IPsec tools on Kali
apt install strongswan   # IKEv1/IKEv2

# Key config files (strongSwan)
/etc/ipsec.conf
/etc/ipsec.secrets

# Manage SAs
ip xfrm state list
ip xfrm policy list
```

---

## Practice Questions

1. What is the BPF filter to capture only HTTP traffic (port 80) from host 10.0.0.5 with tcpdump?
   > `tcpdump -i eth0 'host 10.0.0.5 and port 80'`

2. An iptables rule: `iptables -A INPUT -m set --match-set blacklist src -j DROP`. What must exist for this to work?
   > An ipset named `blacklist` created with `ipset create blacklist hash:ip`

3. What is the difference between OpenVPN's `tun` and `tap` device modes?
   > `tun` is a layer-3 (IP) tunnel; `tap` is a layer-2 (Ethernet) tunnel — `tap` can bridge networks and pass non-IP protocols

4. In IPsec, which protocol provides both encryption and integrity, as opposed to integrity only?
   > ESP (Encapsulating Security Payload); AH provides integrity only

5. A WireGuard peer has `AllowedIPs = 0.0.0.0/0`. What does this mean?
   > All traffic is routed through the WireGuard tunnel (full tunnel / default route override)
