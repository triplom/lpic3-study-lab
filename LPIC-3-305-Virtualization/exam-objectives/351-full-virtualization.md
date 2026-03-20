# Topic 351 — Full Virtualization

## Overview

Full virtualization provides complete hardware abstraction allowing unmodified guest OSes to run. This topic focuses on KVM/QEMU/libvirt — the highest-weight area on the 305 exam.

---

## 351.1 — Virtualization Concepts

### Types of Virtualization

| Type | Description | Examples |
|------|-------------|---------|
| Full Virtualization | Complete hardware emulation; guest runs unmodified | KVM, VirtualBox, VMware |
| Paravirtualization | Guest OS modified to use hypervisor API | Xen (PV mode), VMware tools |
| Hardware-Assisted Virtualization | CPU extensions (Intel VT-x, AMD-V) | KVM + Intel VT-x |
| OS-Level Virtualization | Kernel namespaces + cgroups; shared kernel | Containers (Docker, LXC) |

### Hypervisor Types

| Type | Runs on | Examples |
|------|---------|---------|
| Type 1 (bare-metal) | Directly on hardware | KVM (Linux kernel), Xen, ESXi |
| Type 2 (hosted) | On top of host OS | VirtualBox, VMware Workstation |

> **KVM is Type 1** — it's a kernel module that turns Linux into a hypervisor.

### CPU Virtualization Extensions

```bash
# Check if CPU supports hardware virtualization
egrep -c '(vmx|svm)' /proc/cpuinfo   # >0 means supported
# vmx = Intel VT-x
# svm = AMD-V

# Check KVM module is loaded
lsmod | grep kvm
# kvm_intel or kvm_amd + kvm

# Load KVM module
modprobe kvm_intel   # or kvm_amd
```

---

## 351.2 — Xen

### Xen Concepts

| Term | Description |
|------|-------------|
| Hypervisor | Runs directly on hardware |
| Dom0 | Privileged domain; runs Linux; controls hardware |
| DomU | Unprivileged guest domains |
| PV (Paravirtual) | Modified guest kernel; better performance on older hardware |
| HVM (Hardware Virtual Machine) | Unmodified guest; uses CPU extensions |
| PVHVM | PV drivers in HVM guest for better I/O |

```bash
# Xen management (xl toolstack)
xl list                # List all domains
xl create domain.cfg   # Create domain from config
xl destroy <domain>    # Force stop domain
xl shutdown <domain>   # Graceful shutdown
xl console <domain>    # Attach to console
xl info                # Xen host information
xl top                 # Real-time domain stats
```

---

## 351.3 — QEMU

QEMU is a machine emulator and virtualizer. With KVM, it provides hardware-accelerated virtualization.

### QEMU Direct Usage

```bash
# Create a disk image
qemu-img create -f qcow2 vm.qcow2 20G

# Boot a VM directly with QEMU (no libvirt)
qemu-system-x86_64 \
  -enable-kvm \
  -m 2048 \
  -smp 2 \
  -hda vm.qcow2 \
  -cdrom install.iso \
  -boot d \
  -vnc :0

# QEMU monitor (press Ctrl+Alt+2 in QEMU window, or use -monitor tcp)
qemu-system-x86_64 -monitor tcp:127.0.0.1:4444,server,nowait ...
# Then: nc 127.0.0.1 4444
```

### qemu-img Commands

```bash
# Create disk images
qemu-img create -f raw disk.raw 20G
qemu-img create -f qcow2 disk.qcow2 20G        # QEMU native; supports snapshots
qemu-img create -f qcow2 -b base.qcow2 overlay.qcow2  # Overlay (backing file)

# Get info
qemu-img info disk.qcow2

# Convert between formats
qemu-img convert -f qcow2 -O raw disk.qcow2 disk.raw
qemu-img convert -f raw -O qcow2 disk.raw disk.qcow2
qemu-img convert -f vmdk -O qcow2 disk.vmdk disk.qcow2

# Resize
qemu-img resize disk.qcow2 +10G
qemu-img resize disk.qcow2 30G    # Set absolute size

# Snapshot within qcow2
qemu-img snapshot -c snap1 disk.qcow2   # Create
qemu-img snapshot -l disk.qcow2         # List
qemu-img snapshot -a snap1 disk.qcow2   # Apply (revert)
qemu-img snapshot -d snap1 disk.qcow2   # Delete
```

### Disk Image Formats

| Format | Description | Features |
|--------|-------------|---------|
| `raw` | Flat image; maximum compatibility | Simple, fast, no snapshots |
| `qcow2` | QEMU native | Snapshots, compression, encryption, thin provisioning |
| `vmdk` | VMware format | VMware compatibility |
| `vhd`/`vhdx` | Hyper-V format | Microsoft compatibility |
| `qed` | Legacy QEMU format | Deprecated |

---

## 351.4 — libvirt & virsh

libvirt is the standard management API/daemon for KVM (and Xen, LXC, etc.).

### Architecture

```
virsh (CLI) ─────┐
virt-manager    ─┤──→  libvirtd (daemon)  ──→  QEMU/KVM processes
Cockpit         ─┘         │
                      /var/run/libvirt/
                      /etc/libvirt/qemu/*.xml   ← VM definitions
```

### virsh — VM Lifecycle

```bash
virsh list                    # List running VMs
virsh list --all              # List all VMs (including stopped)

virsh start <name>            # Start VM
virsh shutdown <name>         # Graceful shutdown (via ACPI)
virsh destroy <name>          # Force stop (like pulling power)
virsh reboot <name>           # Reboot VM
virsh suspend <name>          # Pause VM
virsh resume <name>           # Resume paused VM

virsh autostart <name>        # Enable autostart on host boot
virsh autostart --disable <name>
```

### virsh — Configuration

```bash
virsh dumpxml <name>          # Show VM XML config
virsh edit <name>             # Edit VM XML config (opens $EDITOR)
virsh define /path/to/vm.xml  # Define VM from XML file
virsh undefine <name>         # Remove VM definition (doesn't delete disk)

virsh dominfo <name>          # Basic VM info
virsh domstats <name>         # Detailed stats
virsh vcpuinfo <name>         # vCPU info
virsh domblklist <name>       # List block devices
virsh domiflist <name>        # List network interfaces
```

### virsh — Resource Management

```bash
# CPU
virsh setvcpus <name> 4 --live --config   # Set vCPUs (running + persist)

# Memory
virsh setmem <name> 2097152 --live        # Set memory in KiB (2 GiB)
virsh setmaxmem <name> 4194304 --config   # Set max memory

# Disk attach/detach
virsh attach-disk <name> /dev/sdb vdb --live
virsh detach-disk <name> vdb --live

# Network interface
virsh attach-interface <name> network default --model virtio --live
virsh detach-interface <name> bridge --mac 52:54:00:xx:xx:xx --live
```

### virsh — Snapshots

```bash
virsh snapshot-create-as <name> snap1 "Before upgrade"   # Create snapshot
virsh snapshot-list <name>                               # List snapshots
virsh snapshot-info <name> snap1                        # Snapshot details
virsh snapshot-revert <name> snap1                      # Revert to snapshot
virsh snapshot-delete <name> snap1                      # Delete snapshot
```

### virsh — Storage Pools

```bash
virsh pool-list --all             # List storage pools
virsh pool-info default           # Info about 'default' pool
virsh vol-list default            # List volumes in pool
virsh vol-info <volname> default  # Volume info
virsh vol-create-as default newdisk.qcow2 20G --format qcow2
virsh vol-delete newdisk.qcow2 default
```

### virsh — Networks

```bash
virsh net-list --all             # List networks
virsh net-info default           # Default NAT network info
virsh net-dumpxml default        # Network XML config
virsh net-start default          # Start network
virsh net-autostart default      # Autostart network
```

### virt-install — Creating VMs

```bash
virt-install \
  --name myvm \
  --ram 2048 \
  --vcpus 2 \
  --disk path=/var/lib/libvirt/images/myvm.qcow2,size=20,format=qcow2 \
  --os-variant ubuntu22.04 \
  --network network=default \
  --graphics vnc,listen=127.0.0.1 \
  --cdrom /path/to/ubuntu.iso \
  --noautoconsole

# Install from PXE
virt-install --name pxevm --ram 1024 --vcpus 1 \
  --disk size=10 --network network=default \
  --pxe --os-variant generic

# Install with cloud image (no ISO)
virt-install --name cloudvm --ram 1024 --vcpus 1 \
  --disk /path/to/ubuntu-cloud.qcow2 \
  --import --os-variant ubuntu22.04 \
  --cloud-init user-data=user-data.yaml
```

---

## Practice Questions

1. What flag does `egrep` search for to confirm Intel hardware virtualization support in `/proc/cpuinfo`?
   > `vmx` (AMD uses `svm`)

2. What virsh command changes the number of vCPUs for a running AND persistently configured VM?
   > `virsh setvcpus <name> <count> --live --config`

3. What is the difference between `virsh shutdown` and `virsh destroy`?
   > `shutdown` sends an ACPI signal for graceful shutdown; `destroy` immediately kills the process (like pulling the power plug)

4. Which `qemu-img` format supports snapshots, compression, and thin provisioning natively?
   > `qcow2`

5. A VM's configuration must survive undefine + redefine. Which command exports the full XML definition?
   > `virsh dumpxml <name> > vm.xml`
