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

**Expected outputs:**

```
# /proc/mdstat after RAID 1 creation
Personalities : [raid1]
md10 : active raid1 loop1[0] loop2[1]
      203776 blocks super 1.2 [2/2] [UU]

# mdadm --detail /dev/md10 (excerpt)
          State : clean
 Active Devices : 2
Working Devices : 2
 Failed Devices : 0

# After disk failure simulation
          State : clean, degraded
 Active Devices : 1
 Failed Devices : 1
          Array Size : 203776 (199.0 MiB 208.7 MB)

# After adding new disk — rebuild progress in /proc/mdstat
md10 : active raid1 loop1[2] loop2[1]
       203776 blocks super 1.2 [2/1] [_U]
       [==>..................]  recovery = 12.5% (25472/203776) finish=0.1min
```

**Validation checklist:**

- [ ] `/proc/mdstat` shows `[UU]` for healthy RAID 1 (both members active)
- [ ] `mdadm --detail /dev/md10` shows `State: clean` before failure simulation
- [ ] After `--fail`, state changes to `degraded` and `/proc/mdstat` shows `[_U]`
- [ ] After `--add` of replacement disk, rebuild starts automatically
- [ ] `mdadm --detail --scan` produces output that can be saved to `mdadm.conf`

**Common errors:**

| Error | Cause | Fix |
|-------|-------|-----|
| `mdadm: loop device busy` | Loop device from previous run | `sudo losetup -d /dev/loopN` |
| RAID creation hangs at sync | Normal — takes time on slow VMs | Use `watch cat /proc/mdstat` to monitor |
| `mdadm: Cannot open /dev/md10` | Array not created | Check `dmesg` for errors |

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

**Expected outputs:**

```
# pvs after pvcreate
  PV          VG    Fmt  Attr PSize   PFree
  /dev/loop11 labvg lvm2 a--  296.00m 296.00m
  /dev/loop12 labvg lvm2 a--  296.00m 296.00m

# lvs after lvcreate
  LV       VG    Attr       LSize   Pool Origin ...
  datalv   labvg -wi-a----- 400.00m

# df -h after mount
Filesystem              Size  Used Avail Use% Mounted on
/dev/mapper/labvg-datalv 384M   28K  357M   1% /mnt/lvm

# After snapshot
  LV           VG    Attr       LSize   Pool Origin  Data%
  datasnapshot labvg swi-a-s--- 100.00m      datalv  0.00
  datalv       labvg owi-a----- 600.00m

# After restore — changed.txt should be gone
changed.txt NOT in snapshot — restored to snapshot state
```

**Validation checklist:**

- [ ] `pvs` shows 3 physical volumes after `pvcreate`
- [ ] `vgs` shows `labvg` with correct PE count before and after `vgextend`
- [ ] `lvextend -r` extends both the LV and filesystem in one step (no separate `resize2fs`)
- [ ] Snapshot mounted read-only does NOT contain `changed.txt` (file created after snapshot)
- [ ] After `lvconvert --merge`, `changed.txt` is absent (data restored to snapshot state)

**Common errors:**

| Error | Cause | Fix |
|-------|-------|-----|
| `Can't open /dev/loopXX` | Loop device occupied | `losetup -a` to see all; detach with `losetup -d` |
| `lvextend: Insufficient free space` | VG not extended yet | Run `vgextend labvg /dev/loop13` first |
| Snapshot merge fails | LV still mounted | `umount /mnt/lvm` before `lvconvert --merge` |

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

**Expected outputs:**

```
# smartctl -H /dev/sda
smartctl 7.x.x ... [x86_64-linux-x.x.x] (local build)
=== START OF READ SMART DATA SECTION ===
SMART overall-health self-assessment test result: PASSED

# smartctl -t short /dev/sda
Please wait 2 minutes for test to complete.
Test will complete after Sat Mar 21 10:02:00 2026

# smartctl -l selftest /dev/sda (excerpt)
SMART Self-test log structure revision number 1
Num  Test_Description    Status                  Remaining  LifeTime(hours)  LBA_of_first_error
# 1  Short offline       Completed without error       00%      1234         -

# Critical attributes (healthy disk shows VALUE >> THRESH)
  5 Reallocated_Sector_Ct   0x0033  100  100  010  ...  0
197 Current_Pending_Sector  0x0032  100  100  000  ...  0
198 Offline_Uncorrectable   0x0030  100  100  000  ...  0
```

**Validation checklist:**

- [ ] `smartctl -H` returns `PASSED` (or explains why unsupported — e.g. virtual disk)
- [ ] Short self-test starts without error (may return unsupported on VMs — expected)
- [ ] `smartctl -l selftest` shows test log entry after waiting 90 seconds
- [ ] Critical attributes 5, 197, 198 are visible in `smartctl -A` output
- [ ] `/etc/smartd.conf` written with `DEVICESCAN` directive

**Common errors:**

| Error | Cause | Fix |
|-------|-------|-----|
| `SMART support is: Unavailable` | Virtual disk (VM/loop) | Normal on VMs; use real hardware or `-d sat` flag |
| `Operation not permitted` | Not root | Prefix with `sudo` |
| Short test returns immediately | Drive doesn't support it | `smartctl -c` to check supported test types |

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

**Expected outputs:**

```
# Load balancing test — alternates between backends
Backend Server 1
Backend Server 2
Backend Server 1
Backend Server 2
Backend Server 1

# haproxy -c (config validation)
Configuration file is valid

# After backend1 failure (5 requests all go to backend2)
Backend Server 2
Backend Server 2
Backend Server 2
Backend Server 2
Backend Server 2
```

**Validation checklist:**

- [ ] `haproxy -f /etc/haproxy/haproxy.cfg -c` passes validation
- [ ] 5 test requests alternate between `Backend Server 1` and `Backend Server 2` (round-robin)
- [ ] After killing backend1, all 5 requests return `Backend Server 2`
- [ ] HAProxy stats page accessible at `http://localhost:8404/haproxy-stats`
- [ ] Config `fall 3 rise 2` health check parameters are set

**Common errors:**

| Error | Cause | Fix |
|-------|-------|-----|
| `haproxy -c` fails | Config syntax error | Check indentation; `global`/`defaults` must be lowercase |
| Port 80 permission denied | Need root for ports < 1024 | Use `sudo systemctl restart haproxy` |
| Load balancing not alternating | Session sticky mode | Confirm `balance roundrobin` and no `cookie` stickiness |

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

**Expected outputs:**

```
# targetcli ls (after config)
o- / ...............................................................[...]
  o- backstores .....................................................[...]
  | o- block .....................................[Storage Objects: 1]
  |   o- disk0 ...........[/dev/loop20 (500.0MiB) write-thru activated]
  o- iscsi ......................................................[Targets: 1]
  | o- iqn.2026-03.com.lab:target1 ........................[TPGs: 1]
  |   o- tpg1 ......................................[no-gen-acls, no-auth]
  |     o- acls ................................................[ACLs: 1]
  |     | o- iqn.2026-03.com.lab:initiator1 ............[Mapped LUNs: 1]
  |     o- luns ................................................[LUNs: 1]
  |       o- lun0 ....................[block/disk0 (default_tg_pt_gp)]

# iscsiadm -m discovery -t st -p 127.0.0.1
127.0.0.1:3260,1 iqn.2026-03.com.lab:target1

# lsblk after login (new iSCSI block device appears)
sdb    8:16   0  500M  0 disk   (iSCSI device)

# After mkfs and mount
iSCSI storage is working!
```

**Validation checklist:**

- [ ] `targetcli ls` shows target with 1 ACL and 1 LUN configured
- [ ] `iscsiadm -m discovery` finds `iqn.2026-03.com.lab:target1` at `127.0.0.1:3260`
- [ ] New block device appears in `lsblk` after initiator login
- [ ] Filesystem created and mounted successfully on the iSCSI device
- [ ] Test file written and read from iSCSI mount point

**Common errors:**

| Error | Cause | Fix |
|-------|-------|-----|
| `iscsiadm: No records found` | Discovery failed or target not listening | Check `systemctl status target` |
| `iscsiadm: Login failed` | ACL mismatch (IQN wrong) | Verify `/etc/iscsi/initiatorname.iscsi` matches ACL exactly |
| Block device not appearing | `iscsid` not running | `sudo systemctl start iscsid` before login |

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

**Expected outputs:**

```
# gluster volume info gvol1
Volume Name: gvol1
Type: Distribute
Volume ID: <uuid>
Status: Started
Snapshot Count: 0
Number of Bricks: 1
Transport-type: tcp
Bricks:
Brick1: <hostname>:/srv/gluster/brick1
Options Reconfigured:
        transport.address-family: inet
        nfs.disable: on

# gluster volume status gvol1
Status of volume: gvol1
Gluster process                             TCP Port  RDMA Port  Online  Pid
Brick <hostname>:/srv/gluster/brick1        49152     0          Y       <pid>

# After write test
GlusterFS is working!

# gluster peer status (single node)
Number of Peers: 0
```

**Validation checklist:**

- [ ] `gluster volume info gvol1` shows `Status: Started`
- [ ] GlusterFS volume mounted at `/mnt/gluster` without errors
- [ ] Test file written and readable via the GlusterFS mount
- [ ] `gluster peer status` shows 0 peers (single-node demo — expected)
- [ ] Understand that production deployment requires `replica 2` and 2+ nodes

**Common errors:**

| Error | Cause | Fix |
|-------|-------|-----|
| `glusterd is not running` | Service not started | `sudo systemctl start glusterd` |
| `Mount failed: transport endpoint not connected` | GlusterFS daemon stopped | `sudo systemctl status glusterd` |
| `Volume create failed: Brick not available` | Brick directory missing | `sudo mkdir -p /srv/gluster/brick1` |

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

**Expected outputs:**

```
# lvs after creating thin pool and thin volumes
  LV         VG     Attr       LSize   Pool     Origin Data%  Meta%
  thin1      thinvg Vwi-a-tz-- 100.00m thinpool        0.00
  thin2      thinvg Vwi-a-tz-- 100.00m thinpool        0.00
  thin3      thinvg Vwi-a-tz-- 100.00m thinpool        0.00
  thinpool   thinvg twi-a-tz-- 200.00m                  0.06   10.84

# After writing 50MB to thin1
  LV       Data%
  thin1    50.00
  thinpool 25.12    (only the physically used space)

# lvs after thin snapshot
  LV         VG     Attr       LSize   Pool     Origin Data%
  thin1      thinvg owi-a-tz-- 100.00m thinpool        50.00
  thin1snap  thinvg Vwi-a-tz-- 100.00m thinpool thin1   0.00
```

**Validation checklist:**

- [ ] `lvs thinvg` shows `thinpool` with `t` attribute (thin pool)
- [ ] Three thin volumes created totaling 300MB on a 200MB pool (over-provisioned)
- [ ] `data_percent` for `thinpool` increases after writing 50MB to `thin1`
- [ ] Thin snapshot created with `lvcreate -s` shows `Origin: thin1`
- [ ] `thin1` and `thin2` mount successfully as ext4 filesystems

**Common errors:**

| Error | Cause | Fix |
|-------|-------|-----|
| `Insufficient free space` on thin3 | Thin pool too small | Increase pool: `lvcreate -L 300M --thinpool` |
| `thin1snap` creation fails | Snapshot requires thin origin | Ensure `thin1` is a thin volume (`Vwi`) not regular LV |
| `data_percent` shows 0 after write | COW not triggered | Check if `dd` wrote to the mounted filesystem, not the raw LV |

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
