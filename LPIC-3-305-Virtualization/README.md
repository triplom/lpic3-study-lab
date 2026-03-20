# LPIC-3 305 — Virtualization & Containerization

**Exam Code:** 305-300 | **Version:** 3.0 | **Cost:** ~USD $200 | **Duration:** 90 min / 60 questions

---

## Exam Topics at a Glance

| Topic | Title | Key Weight Areas |
|-------|-------|-----------------|
| [351](./exam-objectives/351-full-virtualization.md) | Full Virtualization | KVM/QEMU/libvirt (weight:9), Xen basics, disk image management |
| [352](./exam-objectives/352-container-virtualization.md) | Container Virtualization | Docker (weight:9), LXC (weight:6), namespaces/cgroups concepts (weight:7) |
| [353](./exam-objectives/353-vm-deployment-provisioning.md) | VM Deployment & Provisioning | cloud-init (weight:3), Vagrant (weight:3), Packer, Terraform/OpenStack awareness |

---

## Quick-Start Checklist

- [ ] Read exam objectives for all 3 topics
- [ ] Work through the labs in `labs/README.md`
- [ ] Review cheatsheets before exam day
- [ ] Take at least one practice exam (see `resources/practice-tests.md`)

---

## Key Tools on Kali

```bash
# KVM/libvirt
virsh --version
qemu-img --version
qemu-system-x86_64 --version

# Docker
docker --version
docker compose version

# LXC
lxc-start --version

# Vagrant
vagrant --version
```

---

## Sub-sections

- [Study Plan](./study-plan/README.md)
- [Exam Objectives](./exam-objectives/)
- [Cheatsheets](./cheatsheets/)
- [Resources](./resources/)
- [Labs](./labs/README.md)
