# 305 Virtualization — Study Plan (7 Weeks)

---

## Week 1 — Virtualization Concepts & KVM Basics (Topic 351)
- [ ] Read [351-full-virtualization.md](../exam-objectives/351-full-virtualization.md) — concepts section
- [ ] Check KVM support: `egrep -c '(vmx|svm)' /proc/cpuinfo`
- [ ] Install libvirt: `apt install qemu-kvm libvirt-daemon-system virtinst`
- [ ] Lab: Create a VM with `virt-install`

```bash
virt-install --name testvm --ram 1024 --vcpus 1 \
  --disk size=10 --os-variant debian11 \
  --cdrom /path/to/debian.iso --graphics vnc
```

## Week 2 — libvirt & virsh Deep Dive (Topic 351)
- [ ] Master virsh commands (list, start, stop, define, dump, edit)
- [ ] Work with VM snapshots (virsh snapshot-create, snapshot-list, snapshot-revert)
- [ ] Understand VM XML configuration (domains, networks, storage pools)
- [ ] Lab: Clone a VM, modify resources, take and restore a snapshot

## Week 3 — Disk Image Management & QEMU (Topic 351)
- [ ] Learn qemu-img commands (create, info, convert, resize, snapshot)
- [ ] Understand disk formats: raw, qcow2, vmdk, vhd/vhdx
- [ ] Lab: Create, resize, and convert disk images

```bash
qemu-img create -f qcow2 disk.qcow2 20G
qemu-img info disk.qcow2
qemu-img resize disk.qcow2 +10G
qemu-img convert -f qcow2 -O raw disk.qcow2 disk.raw
```

## Week 4 — Container Foundations & LXC (Topic 352)
- [ ] Read [352-container-virtualization.md](../exam-objectives/352-container-virtualization.md)
- [ ] Understand Linux namespaces: PID, NET, MNT, UTS, IPC, USER
- [ ] Understand cgroups v2 in container context
- [ ] Lab: Create, start, and manage LXC containers

```bash
lxc-create -n mycontainer -t download -- -d ubuntu -r focal -a amd64
lxc-start -n mycontainer
lxc-attach -n mycontainer
```

## Week 5 — Docker Deep Dive (Topic 352)
- [ ] Docker architecture: daemon, client, images, containers, registries
- [ ] Dockerfile best practices
- [ ] Networking: bridge, host, overlay, none
- [ ] Volumes vs bind mounts
- [ ] Docker Compose

## Week 6 — Docker Advanced & Orchestration Concepts (Topic 352)
- [ ] Docker security: namespaces, capabilities, seccomp, AppArmor
- [ ] Docker Swarm basics (not deep — awareness level)
- [ ] Kubernetes awareness (pod, deployment, service — concepts only)
- [ ] Lab: Multi-container app with Docker Compose

## Week 7 — VM Deployment & Provisioning + Review (Topic 353)
- [ ] Read [353-vm-deployment-provisioning.md](../exam-objectives/353-vm-deployment-provisioning.md)
- [ ] cloud-init: user-data, meta-data, NoCloud datasource
- [ ] Vagrant: Vagrantfile, providers, provisioners, boxes
- [ ] Packer: template structure (source, build blocks)
- [ ] OpenStack/Terraform: awareness-level concepts
- [ ] Take a practice exam
