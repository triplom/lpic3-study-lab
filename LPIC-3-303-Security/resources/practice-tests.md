# 303 Security — Practice Tests

## Official Practice Exams

| Provider | Notes |
|----------|-------|
| LPI Exam Prep | https://www.lpi.org/training/partner-training-list — LPI authorized partner list |
| Pearson VUE Practice Tests | Available when booking; check Pearson VUE portal |

## Recommended Third-Party Practice Sites

| Site | Format | Notes |
|------|--------|-------|
| examtopics.com | Community Q&A | Search "LPI 303-300" — verify answers carefully |
| itexams.com | Practice tests | Search for LPIC-3 303 |
| testprep.training | Simulated exams | Paid + free options |

## Self-Testing Strategy

### Method 1: Command Recall
For each command listed in the exam objectives, close your notes and type the full syntax from memory in a terminal. If you get it wrong, you'll see the error immediately.

### Method 2: Lab-Based Testing
Set up a fresh VM and work through these scenarios without notes:

```
Scenario 1: Build a PKI from scratch
- Create a root CA
- Create an intermediate CA signed by root
- Create a server cert signed by intermediate
- Verify the full chain
- Configure Apache with the cert

Scenario 2: Disk Encryption
- Format a disk partition with LUKS
- Add 2 key slots (different passphrases)
- Set up auto-mount via crypttab + fstab
- Backup the LUKS header

Scenario 3: Host Security
- Configure auditd to monitor /etc/sudoers
- Run rkhunter and AIDE baseline
- Set cgroup memory limit on a process
- Review and interpret audit logs

Scenario 4: Firewall
- Build a stateful firewall policy from scratch
- Block an IP using ipset
- Implement port forwarding with DNAT
- Save and verify persistence

Scenario 5: VPN
- Set up WireGuard point-to-point tunnel
- Verify connectivity
- Capture and verify encrypted traffic with tcpdump
```

### Method 3: Spaced Repetition
Use the exam objective questions at the end of each objective file in this repo as flashcard prompts. Review them in a different order each session.

## Key Areas That Frequently Appear in Exams

- openssl commands and their flags
- LUKS key slot management
- iptables chain names and table names (filter, nat, mangle, raw)
- SELinux context format (user:role:type:level)
- AppArmor profile permission flags
- nmap scan type flags (-sS, -sT, -sU, -sV, -sC, -A, -O)
- auditctl rule syntax (-w, -p, -a, -k)
