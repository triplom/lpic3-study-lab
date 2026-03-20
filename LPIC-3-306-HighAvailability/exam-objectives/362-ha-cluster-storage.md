# Topic 362 — HA Cluster Storage

## Overview

This topic covers DRBD (block-level replication), iSCSI (networked block storage), and cluster filesystems GFS2 and OCFS2.

---

## 362.1 — DRBD (Distributed Replicated Block Device)

DRBD mirrors a block device between two nodes in real time over the network. It functions like RAID 1, but across nodes.

### Concepts

| Term | Description |
|------|-------------|
| Primary | Node with read/write access |
| Secondary | Node with data copy; read-only or standby |
| Sync | Data transfer between primary and secondary |
| Split-brain | Both nodes think they are primary |
| Protocol A | Async — write complete when sent to network buffer (fastest, risk of data loss) |
| Protocol B | Semi-sync — write complete when received on secondary buffer |
| Protocol C | Sync — write complete when written to secondary disk (safest) |

### Installation & Configuration

```bash
# Install DRBD
apt install drbd-utils

# /etc/drbd.d/r0.res (resource configuration — same on both nodes)
resource r0 {
    protocol C;                          # Synchronous replication
    
    on node1.example.com {
        device    /dev/drbd0;            # DRBD device
        disk      /dev/sdb1;             # Underlying block device
        address   192.168.1.10:7789;     # Replication address
        meta-disk internal;              # Store metadata on same disk
    }
    
    on node2.example.com {
        device    /dev/drbd0;
        disk      /dev/sdb1;
        address   192.168.1.11:7789;
        meta-disk internal;
    }
}
```

### DRBD Setup Commands

```bash
# Initialize metadata on both nodes
drbdadm create-md r0

# Start DRBD on both nodes
systemctl start drbd
drbdadm up r0

# On node1 ONLY: promote to primary and force initial sync
drbdadm primary --force r0

# Check status
drbdadm status r0
cat /proc/drbd
drbdadm dstate r0    # Disk state
drbdadm cstate r0    # Connection state

# Create filesystem (on primary only, after sync)
mkfs.ext4 /dev/drbd0

# Mount (on current primary)
mount /dev/drbd0 /mnt/drbd

# Manual role change (graceful)
drbdadm secondary r0    # On current primary
drbdadm primary r0      # On new primary

# Verify sync progress
watch cat /proc/drbd
```

### DRBD States

```
# drbdadm status output fields:
# Role: Primary/Secondary
# Disk state: UpToDate/Outdated/Inconsistent/Failed
# Connection state: Connected/Connecting/StandAlone/SyncSource/SyncTarget
```

### DRBD with Pacemaker

```bash
# Create DRBD resource in Pacemaker
pcs resource create drbd_res ocf:linbit:drbd \
  drbd_resource=r0 \
  op monitor interval=30s role=Master \
  op monitor interval=60s role=Slave

# Create multi-state (master/slave) wrapper
pcs resource promotable drbd_res \
  promoted-max=1 promoted-node-max=1 \
  clone-max=2 clone-node-max=1 \
  notify=true

# Bind filesystem to DRBD primary
pcs resource create drbd_fs ocf:heartbeat:Filesystem \
  device=/dev/drbd0 directory=/mnt/drbd fstype=ext4

pcs constraint colocation add drbd_fs with Master drbd_res-clone INFINITY
pcs constraint order promote drbd_res-clone then start drbd_fs
```

---

## 362.2 — iSCSI

iSCSI transports SCSI commands over TCP/IP, enabling networked block storage.

### Terminology

| Term | Description |
|------|-------------|
| Target | iSCSI server providing storage |
| Initiator | iSCSI client consuming storage |
| LUN | Logical Unit Number — a virtual disk on the target |
| IQN | iSCSI Qualified Name (e.g., `iqn.2024-01.com.example:storage`) |
| Portal | IP:port of the target |
| ACL | Access control: which initiator IQNs can connect |

### iSCSI Target Setup

```bash
# Install targetcli
apt install targetcli-fb

# Configure target
targetcli

# In targetcli shell:
/backstores/block create name=lun0 dev=/dev/sdb
/iscsi create iqn.2024-01.com.example:storage
/iscsi/iqn.2024-01.com.example:storage/tpg1/luns create /backstores/block/lun0
/iscsi/iqn.2024-01.com.example:storage/tpg1/acls create iqn.2024-01.com.example:client1
/iscsi/iqn.2024-01.com.example:storage/tpg1/portals create 192.168.1.10 3260
saveconfig
exit

# Start target
systemctl start iscsid
systemctl enable iscsid
systemctl start targetclid
```

### iSCSI Initiator (Client)

```bash
# Install
apt install open-iscsi

# Discover targets on server
iscsiadm --mode discovery --type sendtargets --portal 192.168.1.10

# Login to target
iscsiadm --mode node \
  --targetname iqn.2024-01.com.example:storage \
  --portal 192.168.1.10:3260 \
  --login

# List connected sessions
iscsiadm --mode session

# Show initiator IQN
cat /etc/iscsi/initiatorname.iscsi

# Set to auto-login on boot
iscsiadm --mode node \
  --targetname iqn.2024-01.com.example:storage \
  --portal 192.168.1.10:3260 \
  --op update \
  --name node.startup \
  --value automatic

# Logout
iscsiadm --mode node \
  --targetname iqn.2024-01.com.example:storage \
  --login   # replace with --logout

# Multipath (multiple paths to same LUN)
apt install multipath-tools
multipath -ll              # Show multipath topology
```

---

## 362.3 — Cluster Filesystems (GFS2 & OCFS2)

Cluster filesystems allow multiple nodes to mount and write to the same block device simultaneously (unlike ext4/xfs which are single-node).

### GFS2 (Global File System 2)

```bash
# Install
apt install gfs2-utils dlm-controld

# Create GFS2 filesystem (on shared block device)
mkfs.gfs2 -j 2 -p lock_dlm -t mycluster:myvol /dev/drbd0
# -j 2      = 2 journal slots (one per node)
# -p lock_dlm = distributed lock manager
# -t cluster:volume = cluster name and volume name

# Mount GFS2
mount -t gfs2 /dev/drbd0 /mnt/gfs2

# GFS2 tools
gfs2_tool journals /dev/drbd0    # Show journals
gfs2_tool stats /mnt/gfs2        # Statistics
```

### OCFS2 (Oracle Cluster File System 2)

```bash
# Install
apt install ocfs2-tools

# Create OCFS2 filesystem
mkfs.ocfs2 --cluster-stack=pcmk --cluster-name=mycluster \
  --node-slots=2 /dev/sdb

# Configure OCFS2 cluster (o2cb)
o2cb configure            # Interactive
# or edit /etc/ocfs2/cluster.conf

# Mount OCFS2
mount -t ocfs2 /dev/sdb /mnt/ocfs2

# Status
o2cb status
```

---

## Practice Questions

1. DRBD Protocol C ensures data is written to disk on the secondary before acknowledging the write. What is the trade-off compared to Protocol A?
   > Protocol C is slower (synchronous) but guarantees no data loss; Protocol A is fastest but may lose data if the primary fails before the secondary receives it

2. In iSCSI terminology, what is the difference between a Target and an Initiator?
   > The Target is the iSCSI server providing storage (LUNs); the Initiator is the client that connects and accesses the LUNs

3. What `mkfs.gfs2` flag specifies the number of journal slots?
   > `-j <number>` (should match number of cluster nodes)

4. After DRBD is set up, what command promotes a resource to Primary role?
   > `drbdadm primary r0` (or `drbdadm primary --force r0` for initial sync)

5. Which DRBD replication protocol is recommended for WAN replication where latency would make synchronous replication impractical?
   > Protocol A (asynchronous) — though Protocol B (semi-synchronous) may also be used
