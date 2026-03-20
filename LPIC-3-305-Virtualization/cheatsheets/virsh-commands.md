# virsh Command Reference

## VM Lifecycle

```bash
virsh list                          # Running VMs
virsh list --all                    # All VMs
virsh start <name>                  # Start VM
virsh shutdown <name>               # Graceful shutdown (ACPI)
virsh destroy <name>                # Force kill
virsh reboot <name>                 # Reboot
virsh suspend <name>                # Pause
virsh resume <name>                 # Resume
virsh autostart <name>              # Enable autostart
virsh autostart --disable <name>    # Disable autostart
```

## Configuration

```bash
virsh dumpxml <name>                # Show XML config
virsh edit <name>                   # Edit XML (opens $EDITOR)
virsh define /path/vm.xml           # Define from XML file
virsh undefine <name>               # Remove definition
virsh dominfo <name>                # Basic info
virsh domstats <name>               # Resource stats
virsh vcpuinfo <name>               # CPU pinning info
virsh domblklist <name>             # Block devices
virsh domiflist <name>              # Network interfaces
```

## Resource Management

```bash
# CPU
virsh setvcpus <name> 4 --live --config

# Memory (in KiB)
virsh setmem <name> 2097152 --live
virsh setmaxmem <name> 4194304 --config

# Disk
virsh attach-disk <name> /dev/sdb vdb --live
virsh detach-disk <name> vdb --live

# NIC
virsh attach-interface <name> network default --model virtio --live
virsh detach-interface <name> bridge --mac 52:54:00:xx:xx:xx --live
```

## Snapshots

```bash
virsh snapshot-create-as <name> snap1 "Description"
virsh snapshot-list <name>
virsh snapshot-info <name> snap1
virsh snapshot-revert <name> snap1
virsh snapshot-delete <name> snap1
virsh snapshot-current <name>
```

## Storage Pools

```bash
virsh pool-list --all
virsh pool-info default
virsh vol-list default
virsh vol-info <vol> default
virsh vol-create-as default newdisk.qcow2 20G --format qcow2
virsh vol-clone src.qcow2 dst.qcow2 --pool default
virsh vol-delete newdisk.qcow2 default
```

## Networks

```bash
virsh net-list --all
virsh net-info default
virsh net-dumpxml default
virsh net-start default
virsh net-destroy default
virsh net-autostart default
virsh net-define /path/net.xml
virsh net-undefine mynet
```

## QEMU Image Management

```bash
# Create
qemu-img create -f qcow2 disk.qcow2 20G
qemu-img create -f raw disk.raw 20G
qemu-img create -f qcow2 -b base.qcow2 overlay.qcow2   # Backing file

# Info
qemu-img info disk.qcow2

# Convert
qemu-img convert -f qcow2 -O raw disk.qcow2 disk.raw
qemu-img convert -f vmdk -O qcow2 disk.vmdk disk.qcow2

# Resize
qemu-img resize disk.qcow2 +10G
qemu-img resize disk.qcow2 30G

# Snapshots
qemu-img snapshot -c snap1 disk.qcow2
qemu-img snapshot -l disk.qcow2
qemu-img snapshot -a snap1 disk.qcow2
qemu-img snapshot -d snap1 disk.qcow2
```

## Disk Formats Quick Reference

| Format | Snapshots | Thin Provision | Compress | Compatibility |
|--------|-----------|---------------|----------|--------------|
| raw | No | No | No | Universal |
| qcow2 | Yes | Yes | Yes | KVM native |
| vmdk | Limited | Yes | No | VMware |
| vhd/vhdx | Yes | Yes | No | Hyper-V |
