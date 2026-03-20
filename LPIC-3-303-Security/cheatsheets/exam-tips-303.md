# LPIC-3 303 Security — Exam Tips & Common Gotchas

## High-Weight Topics (Study These Most)

1. **openssl** — certificate generation, inspection, verification, TLS testing
2. **iptables** — rule syntax, table/chain structure, NAT
3. **SELinux/AppArmor** — modes, contexts, booleans, troubleshooting
4. **LUKS** — luksFormat, luksOpen, key slots, header backup
5. **nmap** — scan types (-sS, -sU, -sV, -sC, -A), NSE scripts
6. **auditd** — rule syntax (-w/-a), ausearch, aureport

---

## Fill-in-the-Blank Traps (Exact Command Required)

| Answer expected | Common wrong answer |
|-----------------|---------------------|
| `cryptsetup luksFormat` | `cryptsetup format` |
| `restorecon` | `serestorecon` |
| `semanage fcontext` | `semanage context` |
| `iptables-save` | `iptables --save` |
| `augenrules --load` | `service auditd reload` |
| `wg-quick up wg0` | `wireguard up wg0` |
| `aa-enforce` | `apparmor-enforce` |

---

## Topic 331 — Cryptography Tips

- **Key slot count:** LUKS supports **8** key slots (0–7)
- **luksHeaderBackup** is critical: losing it means losing the data permanently
- `openssl x509 -text -noout` — `-noout` suppresses the base64 cert output; `-text` shows human-readable fields
- The **mask** in an ACL is the **maximum effective permission** for named users/groups
- DNSSEC: **KSK** signs the DNSKEY RRset; **ZSK** signs everything else
- NSEC vs NSEC3: NSEC3 adds **salt + hash** to prevent zone enumeration (zone walking)

---

## Topic 332 — Host Security Tips

- `auditctl -w` watches files via **inotify**; the `-p` flag specifies permissions: `r`ead, `w`rite, `e`xecute, `a`ttribute
- `aide --init` creates a **new** database (`.db.new`); you must **manually copy** it to `.db`
- `rkhunter --propupd` updates the property database after intentional system changes
- `ulimit -H` sets hard limit; `-S` sets soft limit; users cannot exceed hard limit
- cgroups v2 uses `memory.max`, `cpu.max`; cgroups v1 used `memory.limit_in_bytes`

---

## Topic 333 — Access Control Tips

- `setfacl -d` sets **default** ACL (inherited by new files in directory)
- `setfacl -b` removes **all** ACLs; `setfacl -x u:bob` removes just one entry
- `chcon` changes context **now** but `restorecon` will revert it; use `semanage fcontext` for permanence
- `setsebool -P` makes boolean **persistent** across reboots
- AppArmor `ix` = inherit (stay in current profile); `px` = switch to named profile
- `aa-logprof` scans logs interactively; `audit2allow` does similar for SELinux

---

## Topic 334 — Network Security Tips

- tcpdump **BPF filters** use `port`, `host`, `net`, `src`, `dst` — not `--port`
- `iptables -A` **appends** to chain; `-I` **inserts** at position (default: 1 = top)
- State module: `ESTABLISHED,RELATED` handles return traffic; `NEW` is for initial connection
- WireGuard `AllowedIPs = 0.0.0.0/0` = **full tunnel** (route all traffic through VPN)
- OpenVPN `tun` = layer 3 (IP); `tap` = layer 2 (Ethernet/bridging)
- IPsec: **AH** = integrity only; **ESP** = encryption + integrity; **ESP is preferred**

---

## Topic 335 — Threats & Assessment Tips

- nmap `-sS` = SYN (stealth) — requires root; `-sT` = TCP connect — no root needed
- nmap `-A` = `-sV -sC -O --traceroute` (aggressive, all detection)
- Metasploit: `auxiliary` modules have no payload; `exploit` modules do
- `msfvenom -p` = payload; `-e` = encoder; `-f` = format; `-o` = output file
- CVSS score 9.0–10.0 = **Critical**; 7.0–8.9 = **High**
- Penetration test order: Recon → VA → Exploitation → Post-Exploitation → Report

---

## Exam Strategy

- **Time:** 90 min / 60 questions = 1.5 min per question. Flag hard ones, come back.
- **Fill-in-the-blank:** Must be exact. No partial credit. When unsure, think "what would I type in the terminal?"
- **Multiple choice:** Eliminate obviously wrong answers first (usually 2 of 4 are clearly wrong)
- **Know defaults:** default iptables policy is ACCEPT; default SELinux mode on RHEL is Enforcing; AppArmor profiles default to enforce when loaded
- **Read all answers:** Sometimes two answers look correct; the "most complete" or "most specific" is usually right
