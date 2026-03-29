# LPIC-3 & LPIC-OT Study Lab

A comprehensive, hands-on study repository for LPI certifications. Labs are designed to run on **Kali Linux** using tools available out-of-the-box or easily installed via `apt`.

> **LPIC-3 Prerequisite:** Active LPIC-2 certification is required before sitting any LPIC-3 exam.
> **LPIC-OT Prerequisite:** None required (LPIC-1 equivalent experience recommended).

---

## Certifications Covered

### LPIC-3: Advanced Linux Professional

LPIC-3 is the **highest level** of LPI's multi-level professional certification program. Each specialty is an independent certification — passing any one exam grants you the LPIC-3 designation for that domain.

| Exam Code | Title | Weight Areas | Recommended Order |
|-----------|-------|-------------|-------------------|
| [303-300](./LPIC-3-303-Security/) | Security | Cryptography, Host Security, Access Control, Network Security, Threats | **1st** |
| [305-300](./LPIC-3-305-Virtualization/) | Virtualization & Containerization | KVM/libvirt, Docker, LXC, Vagrant, cloud-init | **2nd** |
| [300-300](./LPIC-3-300-Mixed-Environments/) | Mixed Environments | Samba, Active Directory, FreeIPA, NFS | **3rd** |
| [306-300](./LPIC-3-306-HighAvailability/) | High Availability & Storage Clusters | Pacemaker, DRBD, Ceph, GlusterFS, LVM, RAID | **4th** |

### LPIC-OT: Open Technology Track

LPIC-OT certifications focus on modern cloud-native and DevOps tooling. No LPIC prerequisite required.

| Exam Code | Title | Weight Areas | Track |
|-----------|-------|-------------|-------|
| [701-200](./LPIC-OT-701-DevOps/) | DevOps Tools Engineer | Git, Docker/Podman, Kubernetes, Helm, Prometheus, Security | Open Technology |

---

## Exam Details (All Exams)

| Detail | Value |
|--------|-------|
| Duration | 90 minutes |
| Questions | 60 (multiple-choice + fill-in-the-blank) |
| Cost | ~USD $200 (varies by country) |
| Delivery | Pearson VUE test centers or OnVUE online proctoring |
| Languages | English and Japanese |
| Validity | 5 years (renewable) |
| Versions | All currently at v3.0 |

---

## Recommended Study Order & Rationale

### 1. LPIC-3 303 — Security
- Most lab-friendly on Kali Linux: `openssl`, `nmap`, `iptables`, `wireshark`, `tcpdump`, `metasploit`, `openvpn`, `wireguard` are all pre-installed
- Directly relevant to penetration testing and security work
- [Start studying 303 →](./LPIC-3-303-Security/README.md)

### 2. LPIC-3 305 — Virtualization & Containerization
- Docker and QEMU/KVM available on Kali with minimal setup
- Strong overlap with DevOps and cloud-native work
- [Start studying 305 →](./LPIC-3-305-Virtualization/README.md)

### 3. LPIC-3 300 — Mixed Environments
- Requires a Samba/Active Directory lab environment (can use Docker or VMs)
- Tools available: `samba`, `sssd`, `krb5-user`, `freeipa-client`
- [Start studying 300 →](./LPIC-3-300-Mixed-Environments/README.md)

### 4. LPIC-3 306 — High Availability & Storage Clusters
- Most complex; ideally needs a multi-node environment (VMs or containers)
- Tools: `mdadm`, `lvm2`, `corosync`, `pacemaker`, `ceph`
- [Start studying 306 →](./LPIC-3-306-HighAvailability/README.md)

---

## Repository Structure

```
lpic3-study-lab/
├── README.md                          ← You are here
├── LPIC-3-303-Security/
│   ├── README.md                      ← Cert overview + quick-start
│   ├── study-plan/README.md           ← Week-by-week schedule
│   ├── exam-objectives/               ← Deep-dive per topic
│   ├── cheatsheets/                   ← Quick-reference cards
│   ├── resources/                     ← Courses, docs, practice tests
│   └── labs/README.md                 ← Hands-on labs
├── LPIC-3-305-Virtualization/         ← Same structure
├── LPIC-3-300-Mixed-Environments/     ← Same structure
├── LPIC-3-306-HighAvailability/       ← Same structure
└── LPIC-OT-701-DevOps/                ← DevOps Tools Engineer (LPIC-OT)
    ├── README.md
    ├── study-plan/README.md           ← 10-week study plan
    ├── exam-objectives/               ← 4 topic files (701–704)
    ├── cheatsheets/                   ← Git, Docker, kubectl, PromQL, tips
    ├── resources/                     ← Courses, official docs, practice tests
    └── labs/README.md                 ← 7 hands-on labs
```

---

## Quick-Start

```bash
# Clone the repo
git clone https://github.com/triplom/lpic3-study-lab.git
cd lpic3-study-lab

# Start with the 303 Security cert (recommended first)
cd LPIC-3-303-Security
cat README.md

# Run a quick lab (example: TLS with openssl)
cd labs
cat README.md
```

---

## Tools Available on Kali Linux

| Domain | Tools |
|--------|-------|
| Cryptography | `openssl`, `gpg`, `cryptsetup` (LUKS), `ecryptfs-utils` |
| Network Security | `iptables`, `nftables`, `nmap`, `wireshark`, `tcpdump`, `snort`, `openvpn`, `wireguard` |
| Threat Assessment | `metasploit-framework`, `nmap`, `nikto`, `openvas` |
| Virtualization | `qemu-kvm`, `libvirt-daemon`, `virsh`, `docker.io`, `lxc` |
| High Availability | `mdadm`, `lvm2`, `corosync`, `pacemaker`, `drbd-utils` |
| Identity / Directory | `samba`, `sssd`, `krb5-user`, `ldap-utils` |
| DevOps / Containers | `git`, `docker`, `docker compose`, `kubectl`, `helm`, `podman`, `trivy` |

---

## Girus Integration

[Girus](https://github.com/badtuxx/girus-cli) is an open-source local interactive lab platform by LINUXtips. Run guided exercises locally before tackling each cert's hands-on labs.

```bash
# Start Girus cluster (if not already running)
girus create cluster

# List all available labs
girus lab list

# Launch a specific lab
girus lab start <lab-id>

# Open in browser
xdg-open http://localhost:8000
```

| Cert | Recommended Girus Labs |
|------|----------------------|
| 303 Security | `linux-permissoes-arquivos`, `linux-gerenciamento-usuarios`, `linux-monitoramento-sistema` |
| 305 Virtualization | `docker-fundamentos`, `docker-gerenciamento-containers`, `docker-compose` |
| 300 Mixed Env | `linux-gerenciamento-usuarios`, `linux-shell-script` |
| 306 HA & Storage | `linux-monitoramento-sistema`, `linux-gerenciamento-processos` |
| 701 DevOps | `docker-fundamentos`, `docker-compose`, `kubernetes-fundamentos`, `kubernetes-deployments` |

See each cert's `labs/girus-warmups.md` for full guided exercises.

---

## Related Projects

| Project | Relationship |
|---------|-------------|
| [cka-study-lab](https://github.com/triplom/cka-study-lab) | **Strongest overlap** — LPIC-3 305 Virtualization (Docker, KVM, LXC) and LPIC-OT 701 DevOps (Kubernetes, Helm, Prometheus, CI/CD) map directly to CKA domains. Study 305+701 alongside CKA for maximum coverage. |
| [kali-hacking-lab](https://github.com/triplom/kali-hacking-lab) | **Security depth** — LPIC-3 303 Security and the hacking lab share the same toolset: `openssl`, `nmap`, `iptables`, `wireshark`, `metasploit`, `openvpn`. 303 gives the defender's theory; the hacking lab gives practical offensive application. |
| [machine-learning-lab](https://github.com/triplom/machine-learning-lab) | **Infrastructure for AI** — LPIC-3 305 and LPIC-OT 701 cover containerising and deploying ML workloads with Docker and Kubernetes; Prometheus monitoring applies to ML model observability |
| [python_learning](https://github.com/triplom/python_learning) | **Scripting foundation** — LPIC-OT 701 DevOps uses Python for automation, CI/CD scripting, and infrastructure tooling; Modules 04–07 of python_learning are the relevant prerequisite |

---

## Official Resources

- [LPI Certification Overview](https://www.lpi.org/our-certifications/lpic-3-overview)
- [Exam 300 Objectives](https://www.lpi.org/our-certifications/exam-300-objectives)
- [Exam 303 Objectives](https://www.lpi.org/our-certifications/exam-303-objectives)
- [Exam 305 Objectives](https://www.lpi.org/our-certifications/exam-305-objectives)
- [Exam 306 Objectives](https://www.lpi.org/our-certifications/exam-306-objectives)
- [Exam 701 Objectives](https://www.lpi.org/our-certifications/exam-701-objectives/)
