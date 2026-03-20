# Topic 364 — Single Node HA

## Overview

This topic covers hardware monitoring (S.M.A.R.T, UPS), software RAID with mdadm, LVM advanced features, and network redundancy (bonding, VLANs).

---

## 364.1 — Monitoring & Hardware HA

### S.M.A.R.T (Self-Monitoring, Analysis and Reporting Technology)

```bash
# Install
apt install smartmontools

# Check if drive supports SMART
smartctl -i /dev/sda

# Quick health test
smartctl -H /dev/sda

# All SMART data
smartctl -a /dev/sda

# Short self-test (takes ~2 min)
smartctl -t short /dev/sda

# Long self-test (hours on large drives)
smartctl -t long /dev/sda

# View test results
smartctl -l selftest /dev/sda

# Key attributes to watch:
# 5   = Reallocated Sectors Count (bad sectors)
# 187 = Reported Uncorrectable Errors
# 188 = Command Timeout
# 197 = Current Pending Sector Count
# 198 = Uncorrectable Sector Count

# Enable automatic monitoring (smartd)
# /etc/smartd.conf
/dev/sda -a -o on -S on -s (S/../.././02|L/../../6/03) -m admin@example.com

systemctl start smartd
systemctl enable smartd
```

### UPS (Uninterruptible Power Supply) with NUT

```bash
# Install NUT (Network UPS Tools)
apt install nut nut-client

# /etc/nut/ups.conf
[myups]
    driver = usbhid-ups
    port = auto
    desc = "Office UPS"

# /etc/nut/upsd.conf
LISTEN 127.0.0.1 3493

# /etc/nut/upsd.users
[admin]
    password = secret
    actions = SET FSD
    instcmds = ALL

[upsmon]
    password = monpass
    upsmon master

# /etc/nut/upsmon.conf
MONITOR myups@localhost 1 upsmon monpass master
SHUTDOWNCMD "/sbin/shutdown -h +0"
NOTIFYCMD /usr/sbin/upssched

# /etc/nut/nut.conf
MODE=standalone

# Start NUT
systemctl start nut-server nut-client nut-monitor

# Check UPS status
upsc myups@localhost
upsc myups@localhost ups.status    # OL=Online, OB=On Battery, LB=Low Battery
upscmd -u admin -p secret myups shutdown.return
```

### monit

```bash
# Install
apt install monit

# /etc/monit/monitrc
set daemon 60              # Check interval: 60 seconds
set logfile /var/log/monit.log
set mailserver localhost
set alert admin@example.com

# Monitor a process
check process nginx with pidfile /var/run/nginx.pid
    start program = "/bin/systemctl start nginx"
    stop  program = "/bin/systemctl stop nginx"
    if failed host localhost port 80 protocol http
       request / with timeout 10 seconds
       then restart
    if 5 restarts within 5 cycles then timeout

# Monitor filesystem
check filesystem data with path /data
    if space usage > 80% then alert
    if space usage > 90% then exec "/usr/local/bin/cleanup.sh"

# Monitor CPU/memory
check system localhost
    if loadavg (1min) > 4 then alert
    if memory usage > 90% then alert
    if cpu usage > 95% for 10 cycles then alert

# Commands
monit status
monit start nginx
monit stop nginx
monit restart nginx
monit reload                # Reload config
```

---

## 364.2 — Software RAID (mdadm)

### RAID Levels

| Level | Min Disks | Redundancy | Performance |
|-------|-----------|-----------|-------------|
| RAID 0 | 2 | None | Read+Write fast (stripe) |
| RAID 1 | 2 | 1 disk failure | Read fast, write normal |
| RAID 5 | 3 | 1 disk failure | Good read; parity write overhead |
| RAID 6 | 4 | 2 disk failures | Better redundancy than RAID 5 |
| RAID 10 | 4 | 1 disk per mirror | Best performance + redundancy |

### mdadm Commands

```bash
# Create RAID arrays
# RAID 1 (mirror)
mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb /dev/sdc

# RAID 5
mdadm --create /dev/md0 --level=5 --raid-devices=3 /dev/sdb /dev/sdc /dev/sdd

# RAID 5 with hot spare
mdadm --create /dev/md0 --level=5 --raid-devices=3 \
  --spare-devices=1 /dev/sdb /dev/sdc /dev/sdd /dev/sde

# RAID 10
mdadm --create /dev/md0 --level=10 --raid-devices=4 \
  /dev/sdb /dev/sdc /dev/sdd /dev/sde

# Status and monitoring
cat /proc/mdstat
mdadm --detail /dev/md0
mdadm --query /dev/sdb        # Which array is this disk part of?
mdadm --detail --scan          # All arrays

# Mark disk as failed
mdadm --manage /dev/md0 --fail /dev/sdc

# Remove failed disk
mdadm --manage /dev/md0 --remove /dev/sdc

# Add replacement disk
mdadm --manage /dev/md0 --add /dev/sdc

# Add hot spare
mdadm --manage /dev/md0 --add-spare /dev/sde

# Persist configuration
mdadm --detail --scan >> /etc/mdadm/mdadm.conf
update-initramfs -u

# Stop and start arrays
mdadm --stop /dev/md0
mdadm --assemble /dev/md0 /dev/sdb /dev/sdc
mdadm --assemble --scan       # Assemble all from mdadm.conf

# Grow array (add disk)
mdadm --grow /dev/md0 --raid-devices=4 --add /dev/sde
mdadm --grow /dev/md0 --size=max        # Use new space
```

---

## 364.3 — LVM Advanced

### LVM Architecture

```
Physical disk/partition (PV)
  └── Volume Group (VG) ← pool of storage
        └── Logical Volume (LV) ← like a virtual partition
```

### Core Commands

```bash
# PV management
pvcreate /dev/sdb /dev/sdc
pvdisplay
pvs                          # Summary
pvremove /dev/sdb

# VG management
vgcreate myvg /dev/sdb /dev/sdc
vgdisplay myvg
vgs
vgextend myvg /dev/sdd       # Add PV to VG
vgreduce myvg /dev/sdb       # Remove PV from VG
vgremove myvg

# LV management
lvcreate -L 10G -n mylv myvg
lvcreate -l 50%VG -n mylv myvg    # 50% of VG size
lvcreate -l 100%FREE -n mylv myvg # All free space
lvdisplay myvg/mylv
lvs
lvremove myvg/mylv

# Resize LV
lvextend -L +5G myvg/mylv
lvextend -l +100%FREE myvg/mylv

# Resize filesystem too (ext4)
resize2fs /dev/myvg/mylv

# Or in one command
lvextend -L +5G -r myvg/mylv   # -r = resize filesystem too

# Shrink (ext4 only — must unmount)
umount /mnt/data
e2fsck -f /dev/myvg/mylv
resize2fs /dev/myvg/mylv 15G
lvreduce -L 15G myvg/mylv
```

### LVM Snapshots

```bash
# Create snapshot (COW — Copy on Write)
lvcreate -L 2G -s -n mylv_snap /dev/myvg/mylv
# -s = snapshot, -n = name, target = origin LV

# Mount snapshot (read-only for backup)
mount -o ro /dev/myvg/mylv_snap /mnt/snapshot

# Restore from snapshot (merge back)
umount /mnt/data
lvconvert --merge myvg/mylv_snap
# After merge, snapshot LV is removed automatically

# Remove snapshot
lvremove myvg/mylv_snap
```

### LVM Thin Provisioning

```bash
# Create thin pool
lvcreate -L 50G --thinpool mypool myvg

# Create thin volumes from pool (over-provisioned)
lvcreate -V 100G --thin -n thin1 myvg/mypool
lvcreate -V 100G --thin -n thin2 myvg/mypool
# Total provisioned: 200G but pool only has 50G

# Monitor pool usage
lvs -a myvg
lvdisplay myvg/mypool

# Thin snapshot
lvcreate -s --name thin1_snap myvg/thin1
```

---

## 364.4 — Network Redundancy

### Network Bonding

Bonding combines multiple NICs for redundancy and/or throughput.

| Mode | Name | Description |
|------|------|-------------|
| mode=0 | balance-rr | Round-robin (throughput, needs switch config) |
| mode=1 | active-backup | Failover only; one active at a time |
| mode=2 | balance-xor | XOR-based load balancing |
| mode=3 | broadcast | Transmit on all interfaces |
| mode=4 | 802.3ad | LACP (requires switch support) |
| mode=5 | balance-tlb | Adaptive transmit load balancing |
| mode=6 | balance-alb | Adaptive load balancing (no switch config needed) |

```bash
# Install bonding support
apt install ifenslave

# /etc/network/interfaces (Debian/Kali)
auto bond0
iface bond0 inet static
    address 192.168.1.10
    netmask 255.255.255.0
    gateway 192.168.1.1
    bond-slaves eth0 eth1
    bond-mode active-backup
    bond-miimon 100            # MII link monitoring interval (ms)
    bond-downdelay 200
    bond-updelay 200

auto eth0
iface eth0 inet manual
    bond-master bond0

auto eth1
iface eth1 inet manual
    bond-master bond0

# Check bonding status
cat /proc/net/bonding/bond0
ip addr show bond0
```

### VLANs

```bash
# Install VLAN utilities
apt install vlan

# Create VLAN interface
ip link add link eth0 name eth0.100 type vlan id 100
ip addr add 192.168.100.10/24 dev eth0.100
ip link set eth0.100 up

# /etc/network/interfaces persistent VLAN
auto eth0.100
iface eth0.100 inet static
    address 192.168.100.10
    netmask 255.255.255.0
    vlan-raw-device eth0

# Show VLANs
cat /proc/net/vlan/config
ip -d link show eth0.100
```

---

## Practice Questions

1. A RAID 5 array has 3 disks. What is the maximum number of simultaneous disk failures it can tolerate?
   > 1 disk failure

2. What mdadm command adds a failed/removed disk back to a degraded RAID array?
   > `mdadm --manage /dev/md0 --add /dev/sdc`

3. What LVM command extends a logical volume AND automatically resizes the ext4 filesystem on it?
   > `lvextend -L +5G -r /dev/myvg/mylv` (the `-r` flag triggers `resize2fs`)

4. What SMART attribute number indicates the count of reallocated bad sectors?
   > Attribute 5 (Reallocated Sectors Count)

5. Which network bonding mode is called `active-backup` and uses only one interface at a time for failover?
   > mode=1 (active-backup)
