# LVM & RAID Commands Cheatsheet — LPIC-3 306

## mdadm — Software RAID

### RAID Levels Reference

| Level | Min Disks | Redundancy | Read Perf | Write Perf | Usable Space |
|-------|-----------|------------|-----------|------------|--------------|
| RAID 0 | 2 | None | High | High | 100% |
| RAID 1 | 2 | 1 disk loss | High | Normal | 50% |
| RAID 5 | 3 | 1 disk loss | High | Moderate | (N-1)/N |
| RAID 6 | 4 | 2 disk loss | High | Lower | (N-2)/N |
| RAID 10 | 4 | 1 per mirror | High | High | 50% |

### Create Arrays

```bash
# RAID 1 (mirror) with 2 disks
mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb /dev/sdc

# RAID 5 with 3 disks + 1 spare
mdadm --create /dev/md0 --level=5 --raid-devices=3 \
  --spare-devices=1 /dev/sdb /dev/sdc /dev/sdd /dev/sde

# RAID 6 with 4 disks
mdadm --create /dev/md0 --level=6 --raid-devices=4 \
  /dev/sdb /dev/sdc /dev/sdd /dev/sde

# RAID 10 with 4 disks
mdadm --create /dev/md0 --level=10 --raid-devices=4 \
  /dev/sdb /dev/sdc /dev/sdd /dev/sde

# Use loop devices for testing
dd if=/dev/zero of=/tmp/disk{1,2,3}.img bs=1M count=100
losetup /dev/loop1 /tmp/disk1.img
losetup /dev/loop2 /tmp/disk2.img
losetup /dev/loop3 /tmp/disk3.img
mdadm --create /dev/md0 --level=5 --raid-devices=3 \
  /dev/loop1 /dev/loop2 /dev/loop3
```

### Manage Arrays

```bash
# Show array status
mdadm --detail /dev/md0
cat /proc/mdstat

# Save config
mdadm --detail --scan >> /etc/mdadm/mdadm.conf
# Or:
mdadm --detail --scan > /etc/mdadm/mdadm.conf

# Stop and assemble
mdadm --stop /dev/md0
mdadm --assemble /dev/md0 /dev/sdb /dev/sdc /dev/sdd
mdadm --assemble --scan                     # use mdadm.conf

# Fail and remove a disk (simulate failure)
mdadm /dev/md0 --fail /dev/sdc
mdadm /dev/md0 --remove /dev/sdc

# Add replacement disk
mdadm /dev/md0 --add /dev/sdc

# Add spare
mdadm /dev/md0 --add /dev/sde              # auto-becomes spare

# Grow array (add disk to RAID 5)
mdadm --grow /dev/md0 --raid-devices=4 --add /dev/sde

# Watch rebuild
watch cat /proc/mdstat

# Mark disk as faulty and test rebuild
mdadm --manage /dev/md0 --fail /dev/sdb
cat /proc/mdstat
```

### mdadm.conf

```
# /etc/mdadm/mdadm.conf
DEVICE partitions
ARRAY /dev/md0 metadata=1.2 UUID=<uuid>
```

```bash
update-initramfs -u                        # update initrd after config change
```

---

## LVM — Logical Volume Manager

### Concept Hierarchy

```
Physical Disks / Partitions / Loop Devices
        │
        ▼
PV — Physical Volumes (pvcreate)
        │
        ▼
VG — Volume Group (vgcreate)
        │
        ├── LV — Logical Volume (lvcreate)
        │       │
        │       ▼
        │   Filesystem (mkfs.ext4 / mkfs.xfs)
        │
        └── LV (thin pool, snapshot, etc.)
```

### Physical Volumes (PV)

```bash
pvcreate /dev/sdb                          # init PV
pvcreate /dev/sdb /dev/sdc                 # multiple
pvdisplay                                  # verbose info
pvdisplay /dev/sdb
pvs                                        # summary table
pvscan                                     # scan for PVs
pvremove /dev/sdb                          # remove PV label
pvmove /dev/sdb                            # move data off PV (before removal)
pvmove /dev/sdb /dev/sdd                   # move to specific PV
```

### Volume Groups (VG)

```bash
vgcreate myvg /dev/sdb                     # create VG
vgcreate myvg /dev/sdb /dev/sdc           # multi-PV VG
vgdisplay myvg
vgs
vgscan
vgextend myvg /dev/sdd                    # add PV to VG
vgreduce myvg /dev/sdb                    # remove PV (after pvmove)
vgremove myvg
vgrename myvg newvg
vgchange -a y myvg                        # activate VG
vgchange -a n myvg                        # deactivate VG
vgmerge myvg othervg                      # merge VGs
vgsplit myvg newvg /dev/sdd               # split VG
```

### Logical Volumes (LV)

```bash
lvcreate -L 10G -n mylv myvg              # 10 GB LV
lvcreate -l 100%FREE -n mylv myvg         # use all free space
lvcreate -l 50%VG -n mylv myvg            # 50% of VG
lvcreate -l +2G -n mylv myvg              # add 2 GB

lvdisplay /dev/myvg/mylv
lvs
lvscan

# Resize LV
lvextend -L +5G /dev/myvg/mylv
lvextend -l +100%FREE /dev/myvg/mylv
lvreduce -L -2G /dev/myvg/mylv            # dangerous without fs resize

# Extend LV and filesystem in one step
lvextend -L +5G -r /dev/myvg/mylv         # -r resizes filesystem too

# Manual filesystem resize after lvextend
resize2fs /dev/myvg/mylv                  # ext4 (online OK)
xfs_growfs /mountpoint                    # xfs (online OK, must be mounted)

# Rename LV
lvrename myvg oldlv newlv

# Remove LV
lvremove /dev/myvg/mylv

# Activate/deactivate
lvchange -a y /dev/myvg/mylv
lvchange -a n /dev/myvg/mylv
```

### LVM Snapshots

```bash
# Create snapshot (COW — Copy on Write)
lvcreate -L 2G -s -n mysnap /dev/myvg/mylv

# Mount snapshot (read-only by default)
mount -o ro /dev/myvg/mysnap /mnt/snap

# Mount snapshot read-write
mount /dev/myvg/mysnap /mnt/snap

# Check snapshot usage
lvdisplay /dev/myvg/mysnap | grep -i snap

# Restore from snapshot (merge — original LV must be inactive)
umount /dev/myvg/mylv
lvconvert --merge /dev/myvg/mysnap
lvchange -a y /dev/myvg/mylv

# Remove snapshot
umount /mnt/snap
lvremove /dev/myvg/mysnap
```

### LVM Thin Provisioning

```bash
# Create thin pool
lvcreate -L 20G --thinpool mypool myvg

# Create thin volumes (can exceed physical space)
lvcreate -V 10G --thin -n thin1 myvg/mypool
lvcreate -V 10G --thin -n thin2 myvg/mypool

# Thin snapshot (space-efficient)
lvcreate -s --name thinsnap myvg/thin1

# Monitor pool usage
lvs -a -o +devices,seg_monitor
```

### LVM Striping and Mirroring

```bash
# Striped LV across 2 PVs (performance)
lvcreate -L 10G -i 2 -I 64 -n stripelv myvg

# Mirrored LV (built-in redundancy)
lvcreate -L 10G -m 1 -n mirrorlv myvg     # 2-way mirror

# RAID 5 via LVM
lvcreate --type raid5 -i 2 -L 10G -n raidlv myvg
```

---

## LVM on MD RAID (Combined)

```bash
# 1. Create RAID array
mdadm --create /dev/md0 --level=5 --raid-devices=3 /dev/sdb /dev/sdc /dev/sdd

# 2. Create LVM on top of RAID
pvcreate /dev/md0
vgcreate datavg /dev/md0
lvcreate -L 50G -n datalv datavg

# 3. Create filesystem
mkfs.ext4 /dev/datavg/datalv
mount /dev/datavg/datalv /data
```

---

## Filesystem Commands Reference

```bash
mkfs.ext4 /dev/myvg/mylv
mkfs.xfs /dev/myvg/mylv

# Ext4 resize (online)
resize2fs /dev/myvg/mylv

# XFS grow (online, must be mounted)
xfs_growfs /mountpoint

# Check filesystem usage
df -h /mountpoint
du -sh /directory
```

---

## Troubleshooting

```bash
# Array degraded?
cat /proc/mdstat
mdadm --detail /dev/md0

# PV missing?
pvs --all                               # shows missing PVs
vgchange --partial -a y myvg           # activate with missing PV

# LV activation fails
lvchange -a y /dev/myvg/mylv
dmesg | tail -20

# Snapshot full (100% used)?
lvdisplay /dev/myvg/mysnap | grep Allocated
# Extend snapshot
lvextend -L +1G /dev/myvg/mysnap

# Rebuild status
watch -n 1 cat /proc/mdstat
```

---

## Exam Quick Reference

| Task | Command |
|------|---------|
| Create RAID 1 | `mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb /dev/sdc` |
| Check RAID status | `cat /proc/mdstat` |
| Save RAID config | `mdadm --detail --scan > /etc/mdadm/mdadm.conf` |
| Add failed disk replacement | `mdadm /dev/md0 --add /dev/sdc` |
| Create PV | `pvcreate /dev/sdb` |
| Create VG | `vgcreate myvg /dev/sdb` |
| Create LV | `lvcreate -L 10G -n mylv myvg` |
| Extend LV + FS | `lvextend -L +5G -r /dev/myvg/mylv` |
| Create snapshot | `lvcreate -L 2G -s -n snap /dev/myvg/mylv` |
| Restore snapshot | `lvconvert --merge /dev/myvg/snap` |
| Add PV to VG | `vgextend myvg /dev/sdd` |
| Move data off PV | `pvmove /dev/sdb` |
