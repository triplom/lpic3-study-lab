# LPIC-3 303 — Security

**Exam Code:** 303-300 | **Version:** 3.0 | **Cost:** ~USD $200 | **Duration:** 90 min / 60 questions

This is the most lab-friendly LPIC-3 exam for Kali Linux users. The majority of tools are pre-installed.

---

## Exam Topics at a Glance

| Topic | Title | Weight |
|-------|-------|--------|
| [331](./exam-objectives/331-cryptography.md) | Cryptography | High |
| [332](./exam-objectives/332-host-security.md) | Host Security | High |
| [333](./exam-objectives/333-access-control.md) | Access Control | Medium |
| [334](./exam-objectives/334-network-security.md) | Network Security | High |
| [335](./exam-objectives/335-threats-vulnerability.md) | Threats & Vulnerability Assessment | Medium |

---

## Quick-Start Checklist

- [ ] Read through each exam objective file in `exam-objectives/`
- [ ] Work through the labs in `labs/README.md`
- [ ] Review cheatsheets before exam day
- [ ] Complete at least one practice test (see `resources/practice-tests.md`)

---

## Key Tools on Kali (Pre-installed)

```bash
openssl version          # TLS/PKI/X.509
gpg --version            # GnuPG encryption
cryptsetup --version     # LUKS disk encryption
iptables --version       # Firewall/packet filtering
nftables                 # Modern firewall framework
nmap --version           # Network scanning
wireshark --version      # Packet analysis
tcpdump --version        # CLI packet capture
metasploit-framework     # Penetration testing
snort --version          # IDS/IPS
openvpn --version        # VPN
wg --version             # WireGuard VPN
```

---

## Girus Warm-Up Labs

Run these Girus exercises before the hands-on labs to build foundational skills.

```bash
# Linux permissions — relevant to Topic 333 (Access Control)
girus lab start linux-permissoes-arquivos

# User/group management — relevant to Topic 332 (Host Security)
girus lab start linux-gerenciamento-usuarios

# System monitoring — relevant to Topic 332 (Host Security)
girus lab start linux-monitoramento-sistema

# Open browser
xdg-open http://localhost:8000
```

See [labs/girus-warmups.md](./labs/girus-warmups.md) for full guided exercises with expected outputs and validation checklists.

---

## Sub-sections

- [Study Plan](./study-plan/README.md)
- [Exam Objectives](./exam-objectives/)
- [Cheatsheets](./cheatsheets/)
- [Resources](./resources/)
- [Labs](./labs/README.md)
- [Girus Warm-Ups](./labs/girus-warmups.md)
