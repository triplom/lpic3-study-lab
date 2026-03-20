# Hands-On Labs — LPIC-3 306 (High Availability & Storage Clusters)

All labs run on **Kali Linux** using loop devices and locally available packages.  
No extra VMs needed for labs 1-5. Labs 6-7 note where multi-node is preferred.

---

## Prerequisites

```bash
sudo apt update
sudo apt install -y \
  mdadm lvm2 \
  smartmontools \
  nut nut-client \
  haproxy \
  keepalived \
  targetcli-fb open-iscsi \
  glusterfs-server glusterfs-client \
  ceph-common \
  pacemaker corosync pcs \
  python3 curl wget
```

---

## Lab 1 — Software RAID with Loop Devices

**Objective:** Create and manage RAID 1, 5 arrays; simulate disk failure; observe rebuild.  
**Topics:** 364

```bash
# Step 1: Create virtual disk images
mkdir -p /tmp/raidlab
for i in 1 2 3 4; do
  dd if=/dev/zero of=/tmp/raidlab/disk${i}.img bs=1M count=200 status=progress
done

# Step 2: Attach loop devices
for i in 1 2 3 4; do
  sudo losetup /dev/loop${i} /tmp/raidlab/disk${i}.img
done
lsblk /dev/loop1 /dev/loop2 /dev/loop3 /dev/loop4

# Step 3: Create RAID 1 (mirror)
sudo mdadm --create /dev/md10 \
  --level=1 --raid-devices=2 \
  /dev/loop1 /dev/loop2
cat /proc/mdstat

# Step 4: Create RAID 5
sudo mdadm --create /dev/md11 \
  --level=5 --raid-devices=3 \
  /dev/loop2 /dev/loop3 /dev/loop4
cat /proc/mdstat

# Wait for sync (check with watch)
watch -n 2 cat /proc/mdstat
# Press Ctrl+C when done

# Step 5: Inspect arrays
sudo mdadm --detail /dev/md10
sudo mdadm --detail /dev/md11

# Step 6: Create filesystem on RAID 1 and use it
sudo mkfs.ext4 /dev/md10
sudo mkdir -p /mnt/raid1
sudo mount /dev/md10 /mnt/raid1
echo "RAID 1 test file" | sudo tee /mnt/raid1/test.txt
ls -la /mnt/raid1/

# Step 7: Simulate disk failure in RAID 1
sudo mdadm /dev/md10 --fail /dev/loop1
sudo mdadm --detail /dev/md10 | grep -E "State|Active|Failed"
cat /proc/mdstat

# Step 8: Remove and replace failed disk
sudo mdadm /dev/md10 --remove /dev/loop1
# Re-attach (simulates new disk)
sudo losetup -d /dev/loop1
dd if=/dev/zero of=/tmp/raidlab/disk1_new.img bs=1M count=200 status=progress
sudo losetup /dev/loop1 /tmp/raidlab/disk1_new.img
sudo mdadm /dev/md10 --add /dev/loop1

# Watch rebuild
watch -n 1 cat /proc/mdstat
# Press Ctrl+C when FinishedRebuilding

# Step 9: Save mdadm config
sudo mdadm --detail --scan | sudo tee /etc/mdadm/mdadm.conf

# Cleanup
sudo umount /mnt/raid1 2>/dev/null
sudo mdadm --stop /dev/md10 /dev/md11
for i in 1 2 3 4; do sudo losetup -d /dev/loop${i} 2>/dev/null; done
rm -rf /tmp/raidlab /mnt/raid1
```

**What you learn:**
- Creating RAID 1 and RAID 5 with `mdadm`
- Monitoring `/proc/mdstat`
- Simulating and recovering from disk failure
- Saving RAID config to `mdadm.conf`

---

## Lab 2 — LVM: Create, Extend, Snapshot, Restore

**Objective:** Full LVM lifecycle — PV/VG/LV, extend, snapshot, restore.  
**Topics:** 364

```bash
# Step 1: Create virtual disks for LVM
mkdir -p /tmp/lvmlab
for i in 1 2 3; do
  dd if=/dev/zero of=/tmp/lvmlab/pv${i}.img bs=1M count=300 status=progress
done

for i in 1 2 3; do
  sudo losetup /dev/loop1${i} /tmp/lvmlab/pv${i}.img
done

# Step 2: Initialize Physical Volumes
sudo pvcreate /dev/loop11 /dev/loop12 /dev/loop13
sudo pvs
sudo pvdisplay /dev/loop11

# Step 3: Create Volume Group
sudo vgcreate labvg /dev/loop11 /dev/loop12
sudo vgs
sudo vgdisplay labvg

# Step 4: Create Logical Volume
sudo lvcreate -L 400M -n datalv labvg
sudo lvs
sudo lvdisplay /dev/labvg/datalv

# Step 5: Format and mount
sudo mkfs.ext4 /dev/labvg/datalv
sudo mkdir -p /mnt/lvm
sudo mount /dev/labvg/datalv /mnt/lvm
df -h /mnt/lvm

# Write test data
for i in $(seq 1 10); do
  echo "File $i content: $(date)" | sudo tee /mnt/lvm/file${i}.txt > /dev/null
done
ls -la /mnt/lvm/

# Step 6: Extend LVM (add PV to VG first)
sudo vgextend labvg /dev/loop13
sudo vgs

# Extend LV by 200M and resize filesystem
sudo lvextend -L +200M -r /dev/labvg/datalv
df -h /mnt/lvm

# Step 7: Create snapshot
sudo lvcreate -L 100M -s -n datasnapshot /dev/labvg/datalv
sudo lvs

# Modify data after snapshot
echo "DATA CHANGED AFTER SNAPSHOT" | sudo tee /mnt/lvm/changed.txt
ls /mnt/lvm/

# Step 8: Mount snapshot (read-only view of old state)
sudo mkdir -p /mnt/snap
sudo mount -o ro /dev/labvg/datasnapshot /mnt/snap
echo "=== Snapshot contents (before change) ==="
ls /mnt/lvm/changed.txt 2>/dev/null && echo "changed.txt in LV" || true
ls /mnt/snap/changed.txt 2>/dev/null || echo "changed.txt NOT in snapshot (correct)"

# Step 9: Restore from snapshot
sudo umount /mnt/lvm
sudo umount /mnt/snap
sudo lvconvert --merge /dev/labvg/datasnapshot
sudo lvchange -a n /dev/labvg/datalv
sudo lvchange -a y /dev/labvg/datalv
sudo mount /dev/labvg/datalv /mnt/lvm
echo "=== After restore ==="
ls /mnt/lvm/changed.txt 2>/dev/null || echo "changed.txt gone (restored to snapshot)"

# Cleanup
sudo umount /mnt/lvm 2>/dev/null
sudo lvremove -f /dev/labvg/datalv
sudo vgremove -f labvg
sudo pvremove /dev/loop11 /dev/loop12 /dev/loop13
for i in 1 2 3; do sudo losetup -d /dev/loop1${i} 2>/dev/null; done
rm -rf /tmp/lvmlab /mnt/lvm /mnt/snap
```

**What you learn:**
- Complete LVM lifecycle
- Extending VG with new PV (`vgextend`)
- Extending LV + filesystem in one step (`lvextend -r`)
- Snapshot creation and read-only mounting
- Snapshot merge/restore

---

## Lab 3 — S.M.A.R.T. Disk Monitoring

**Objective:** Use smartctl to query disk health and run self-tests.  
**Topics:** 364

```bash
# Step 1: Install smartmontools
sudo apt install -y smartmontools

# Step 2: Check what disks are available
lsblk
sudo fdisk -l 2>/dev/null | grep "^Disk /dev/sd"

# Step 3: Full SMART report (use first disk found, or /dev/sda)
DISK=$(lsblk -d -o NAME,TYPE | awk '$2=="disk"{print "/dev/"$1; exit}')
echo "Using disk: $DISK"

sudo smartctl -a $DISK

# Step 4: Health check only
sudo smartctl -H $DISK

# Step 5: SMART capability info
sudo smartctl -c $DISK

# Step 6: Run short self-test (non-destructive, ~2 min)
sudo smartctl -t short $DISK
echo "Short test started — waiting 90 seconds..."
sleep 90

# Check test result
sudo smartctl -l selftest $DISK

# Step 7: Run conveyance test (if supported)
sudo smartctl -t conveyance $DISK 2>&1 || echo "Conveyance test not supported on this disk"

# Step 8: Key attributes to check
echo ""
echo "=== Critical SMART Attributes ==="
sudo smartctl -A $DISK | grep -E "Reallocated|Pending|Uncorrectable|Spin_Retry|Seek_Error"

# Step 9: Configure smartd to monitor
sudo tee /etc/smartd.conf > /dev/null <<EOF
# Monitor all disks; alert on failure; run short test weekly
DEVICESCAN -a -n standby -s S/../.././02 -m root
EOF

sudo systemctl restart smartd 2>/dev/null || sudo smartd -d onecheck || true
```

**What you learn:**
- `smartctl -a` — full disk report
- `smartctl -H` — health check
- `smartctl -t short` — run self-test
- `smartctl -l selftest` — view test log
- Critical attributes (5=Reallocated, 197=Pending, 198=Uncorrectable)

---

## Lab 4 — HAProxy HTTP Load Balancer

**Objective:** Configure HAProxy to load-balance between two backend servers.  
**Topics:** 361

```bash
# Step 1: Start two simple HTTP backends (Python)
mkdir -p /tmp/halab/backend1 /tmp/halab/backend2

echo "<h1>Backend Server 1</h1>" > /tmp/halab/backend1/index.html
echo "<h1>Backend Server 2</h1>" > /tmp/halab/backend2/index.html

# Start backends on different ports
python3 -m http.server 8081 --directory /tmp/halab/backend1 &
PID1=$!
python3 -m http.server 8082 --directory /tmp/halab/backend2 &
PID2=$!

echo "Backends started: PID $PID1 (port 8081), PID $PID2 (port 8082)"
sleep 1

# Test backends directly
curl -s http://localhost:8081/
curl -s http://localhost:8082/

# Step 2: Configure HAProxy
sudo cp /etc/haproxy/haproxy.cfg /etc/haproxy/haproxy.cfg.bak 2>/dev/null || true

sudo tee /etc/haproxy/haproxy.cfg > /dev/null <<'EOF'
global
    log /dev/log local0
    maxconn 4096
    daemon

defaults
    log     global
    mode    http
    option  httplog
    option  dontlognull
    timeout connect 5000ms
    timeout client  50000ms
    timeout server  50000ms

frontend web_frontend
    bind *:80
    default_backend web_backends

backend web_backends
    balance roundrobin
    option httpchk GET /
    server backend1 127.0.0.1:8081 check inter 2s fall 3 rise 2
    server backend2 127.0.0.1:8082 check inter 2s fall 3 rise 2

listen stats
    bind *:8404
    stats enable
    stats uri /haproxy-stats
    stats refresh 10s
EOF

# Step 3: Validate and start
sudo haproxy -f /etc/haproxy/haproxy.cfg -c
sudo systemctl restart haproxy || sudo haproxy -f /etc/haproxy/haproxy.cfg -D
sleep 1

# Step 4: Test load balancing
echo "=== Load balancing test (5 requests) ==="
for i in $(seq 1 5); do
  curl -s http://localhost/ | grep -o "Backend Server [0-9]"
done

# Step 5: Check stats page
echo ""
echo "=== HAProxy stats available at http://localhost:8404/haproxy-stats ==="
curl -s http://localhost:8404/haproxy-stats 2>/dev/null | grep -o "backend[^<]*" | head -5 || true

# Step 6: Simulate backend failure
echo ""
echo "=== Killing backend1 to simulate failure ==="
kill $PID1
sleep 3

echo "After backend1 failure:"
for i in $(seq 1 5); do
  curl -s http://localhost/ | grep -o "Backend Server [0-9]"
done

# Cleanup
kill $PID1 $PID2 2>/dev/null
sudo systemctl stop haproxy 2>/dev/null || true
sudo mv /etc/haproxy/haproxy.cfg.bak /etc/haproxy/haproxy.cfg 2>/dev/null || true
rm -rf /tmp/halab
```

**What you learn:**
- HAProxy `frontend`/`backend`/`listen` sections
- Round-robin load balancing
- Health checks (`check inter fall rise`)
- Observing failover behavior
- HAProxy stats page

---

## Lab 5 — iSCSI Target and Initiator (Local)

**Objective:** Configure an iSCSI target using targetcli; connect as initiator.  
**Topics:** 362

```bash
# Step 1: Install required packages
sudo apt install -y targetcli-fb open-iscsi

# Step 2: Create a loop device as backing store
dd if=/dev/zero of=/tmp/iscsi_disk.img bs=1M count=500
sudo losetup /dev/loop20 /tmp/iscsi_disk.img

# Step 3: Configure iSCSI target with targetcli
sudo targetcli <<'EOF'
cd /backstores/block
create name=disk0 dev=/dev/loop20
cd /iscsi
create iqn.2026-03.com.lab:target1
cd iqn.2026-03.com.lab:target1/tpg1/luns
create /backstores/block/disk0
cd ../acls
create iqn.2026-03.com.lab:initiator1
cd /
saveconfig
ls
exit
EOF

# Step 4: Start iSCSI target
sudo systemctl enable --now iscsid
sudo systemctl status target

# Step 5: Configure initiator IQN
sudo tee /etc/iscsi/initiatorname.iscsi > /dev/null <<'EOF'
InitiatorName=iqn.2026-03.com.lab:initiator1
EOF
sudo systemctl restart iscsid

# Step 6: Discover and login to target
sudo iscsiadm -m discovery -t st -p 127.0.0.1
sudo iscsiadm -m node -T iqn.2026-03.com.lab:target1 -p 127.0.0.1 --login

# Step 7: Verify new block device appeared
sleep 2
lsblk | grep -E "sd|NAME"
sudo iscsiadm -m session

# Step 8: Create filesystem and use the iSCSI disk
ISCSI_DEV=$(lsblk -d -o NAME,TRAN | awk '$2=="iscsi"{print "/dev/"$1}' | head -1)
echo "iSCSI device: $ISCSI_DEV"

if [ -n "$ISCSI_DEV" ]; then
  sudo mkfs.ext4 $ISCSI_DEV
  sudo mkdir -p /mnt/iscsi
  sudo mount $ISCSI_DEV /mnt/iscsi
  echo "iSCSI storage is working!" | sudo tee /mnt/iscsi/test.txt
  cat /mnt/iscsi/test.txt
  sudo umount /mnt/iscsi
fi

# Cleanup
sudo iscsiadm -m node -T iqn.2026-03.com.lab:target1 -p 127.0.0.1 --logout
sudo targetcli /iscsi delete iqn.2026-03.com.lab:target1
sudo targetcli /backstores/block delete disk0
sudo losetup -d /dev/loop20
rm -f /tmp/iscsi_disk.img /mnt/iscsi 2>/dev/null
```

**What you learn:**
- `targetcli` interactive iSCSI target configuration
- Backstores (block, fileio, ramdisk)
- ACL-based access control (IQN matching)
- `iscsiadm` discovery and login
- iSCSI as a block device for filesystems

---

## Lab 6 — GlusterFS Replicated Volume (Single Node Demo)

**Objective:** Create a GlusterFS volume and mount it.  
**Note:** Replication requires 2+ nodes; this demonstrates single-node setup.  
**Topics:** 363

```bash
# Step 1: Install and start GlusterFS
sudo apt install -y glusterfs-server glusterfs-client
sudo systemctl enable --now glusterd

# Step 2: Create brick directories
sudo mkdir -p /srv/gluster/brick1 /srv/gluster/brick2

# Step 3: Create a distributed volume (single node)
sudo gluster volume create gvol1 \
  $(hostname):/srv/gluster/brick1 \
  force

sudo gluster volume start gvol1

# Step 4: Check volume info
sudo gluster volume info gvol1
sudo gluster volume status gvol1

# Step 5: Mount the GlusterFS volume
sudo mkdir -p /mnt/gluster
sudo mount -t glusterfs localhost:/gvol1 /mnt/gluster

# Step 6: Use the volume
echo "GlusterFS is working!" | sudo tee /mnt/gluster/test.txt
ls -la /mnt/gluster/
cat /mnt/gluster/test.txt

# Step 7: Check peer status
sudo gluster peer status

# Step 8: Demonstrate volume expansion concept
echo ""
echo "=== In a multi-node setup, replicated volume creation would be: ==="
echo "gluster volume create gvol-ha replica 2 node1:/brick node2:/brick"
echo ""
echo "=== Add brick to existing volume: ==="
echo "gluster volume add-brick gvol1 node2:/brick"

# Cleanup
sudo umount /mnt/gluster
sudo gluster volume stop gvol1 --mode=script
sudo gluster volume delete gvol1 --mode=script
sudo rm -rf /srv/gluster /mnt/gluster
sudo systemctl stop glusterd
```

**What you learn:**
- GlusterFS server setup
- `gluster volume create/start/info/status`
- Mounting GlusterFS volume with `-t glusterfs`
- Peer management concept
- Difference between distribute and replicate volumes

---

## Lab 7 — LVM Thin Provisioning

**Objective:** Create a thin pool and over-provisioned thin volumes.  
**Topics:** 364

```bash
# Step 1: Create backing storage
dd if=/dev/zero of=/tmp/thinpv.img bs=1M count=500
sudo losetup /dev/loop30 /tmp/thinpv.img

# Step 2: Create LVM infrastructure
sudo pvcreate /dev/loop30
sudo vgcreate thinvg /dev/loop30

# Step 3: Create thin pool (200M physical)
sudo lvcreate -L 200M --thinpool thinpool thinvg
sudo lvs

# Step 4: Create thin volumes (over-provisioned — total > physical)
sudo lvcreate -V 100M --thin -n thin1 thinvg/thinpool
sudo lvcreate -V 100M --thin -n thin2 thinvg/thinpool
sudo lvcreate -V 100M --thin -n thin3 thinvg/thinpool   # over-provisioned!

sudo lvs thinvg

# Step 5: Create filesystems
sudo mkfs.ext4 /dev/thinvg/thin1
sudo mkfs.ext4 /dev/thinvg/thin2

sudo mkdir -p /mnt/thin1 /mnt/thin2
sudo mount /dev/thinvg/thin1 /mnt/thin1
sudo mount /dev/thinvg/thin2 /mnt/thin2

# Step 6: Check actual pool usage
sudo lvs -o name,lv_size,data_percent,pool_lv thinvg

# Step 7: Write data and observe pool growth
dd if=/dev/urandom of=/mnt/thin1/data.bin bs=1M count=50 status=progress
sudo lvs -o name,data_percent,pool_lv thinvg

# Step 8: Create thin snapshot (space-efficient)
sudo lvcreate -s --name thin1snap thinvg/thin1
sudo lvs

# Cleanup
sudo umount /mnt/thin1 /mnt/thin2 2>/dev/null
sudo lvremove -f thinvg/thin1snap thinvg/thin1 thinvg/thin2 thinvg/thin3 thinvg/thinpool
sudo vgremove -f thinvg
sudo pvremove /dev/loop30
sudo losetup -d /dev/loop30 2>/dev/null
rm -f /tmp/thinpv.img
rm -rf /mnt/thin1 /mnt/thin2
```

**What you learn:**
- Thin pool creation
- Over-provisioning concept
- `data_percent` monitoring
- Thin volume snapshots

---

## Summary

| Lab | Topics | Key Skills |
|-----|--------|------------|
| 1 — Software RAID | 364 | mdadm, RAID 1/5, failure/rebuild, /proc/mdstat |
| 2 — LVM Full Lifecycle | 364 | PV/VG/LV, extend, snapshot, restore |
| 3 — S.M.A.R.T. Monitoring | 364 | smartctl, self-test, key attributes |
| 4 — HAProxy Load Balancer | 361 | frontend/backend, roundrobin, health checks |
| 5 — iSCSI Target & Initiator | 362 | targetcli, iscsiadm, IQN, ACLs |
| 6 — GlusterFS Volume | 363 | glusterd, volume create/mount, peers |
| 7 — LVM Thin Provisioning | 364 | thin pool, over-provisioning, thin snapshots |
