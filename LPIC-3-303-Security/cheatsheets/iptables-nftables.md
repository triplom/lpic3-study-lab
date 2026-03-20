# iptables & nftables Quick Reference

## iptables

### View Rules
```bash
iptables -L -v -n                    # All chains, verbose, no DNS
iptables -L INPUT -v -n --line-numbers
iptables -t nat -L -v -n             # NAT table
iptables -t mangle -L -v -n          # Mangle table
```

### Default Policies
```bash
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT
```

### Common Rules
```bash
# Allow established/related
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# Allow loopback
iptables -A INPUT -i lo -j ACCEPT

# Allow specific port
iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# Allow from IP range
iptables -A INPUT -s 192.168.0.0/16 -j ACCEPT

# Block specific IP
iptables -A INPUT -s 1.2.3.4 -j DROP

# Rate limiting (SSH brute-force protection)
iptables -A INPUT -p tcp --dport 22 -m limit --limit 3/min -j ACCEPT
iptables -A INPUT -p tcp --dport 22 -j DROP

# Log + drop
iptables -A INPUT -j LOG --log-prefix "DROP: " --log-level 4
iptables -A INPUT -j DROP
```

### NAT
```bash
# Masquerade (SNAT with dynamic IP)
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE

# Static SNAT
iptables -t nat -A POSTROUTING -o eth0 -j SNAT --to-source 203.0.113.5

# DNAT (port forwarding)
iptables -t nat -A PREROUTING -p tcp --dport 8080 -j DNAT --to-destination 192.168.1.5:80
```

### Delete Rules
```bash
iptables -D INPUT 3                  # Delete rule #3 from INPUT
iptables -F INPUT                    # Flush all INPUT rules
iptables -F                          # Flush ALL chains
iptables -X                          # Delete user-defined chains
iptables -Z                          # Zero packet/byte counters
```

### Persistence
```bash
# Save
iptables-save > /etc/iptables/rules.v4
ip6tables-save > /etc/iptables/rules.v6

# Restore
iptables-restore < /etc/iptables/rules.v4

# Auto-restore on boot (Debian/Kali)
apt install iptables-persistent
```

---

## ipset

```bash
# Create sets
ipset create blacklist hash:ip
ipset create networks hash:net
ipset create portset bitmap:port range 1-1024

# Populate
ipset add blacklist 10.0.0.1
ipset add networks 192.168.0.0/24

# Use with iptables
iptables -A INPUT -m set --match-set blacklist src -j DROP

# List/inspect
ipset list
ipset list blacklist

# Destroy
ipset destroy blacklist

# Persistence
ipset save > /etc/ipset.rules
ipset restore < /etc/ipset.rules
```

---

## nftables

```bash
# View entire ruleset
nft list ruleset

# Basic setup
nft add table ip filter
nft add chain ip filter INPUT  '{ type filter hook input  priority 0; policy drop; }'
nft add chain ip filter OUTPUT '{ type filter hook output priority 0; policy accept; }'

# Add rules
nft add rule ip filter INPUT ct state established,related accept
nft add rule ip filter INPUT iif lo accept
nft add rule ip filter INPUT tcp dport 22 accept
nft add rule ip filter INPUT tcp dport { 80, 443 } accept
nft add rule ip filter INPUT drop

# List with handles
nft list chain ip filter INPUT -a

# Delete rule by handle
nft delete rule ip filter INPUT handle 5

# Flush chain
nft flush chain ip filter INPUT

# Persistence
nft list ruleset > /etc/nftables.conf
systemctl enable nftables
```

---

## Quick Decision: iptables vs nftables

| Need | Use |
|------|-----|
| Legacy systems / existing scripts | iptables |
| Modern Kali/Debian default | nftables |
| Better performance + atomicity | nftables |
| LPIC-3 303 exam | Know both |
