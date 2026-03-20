# Topic 363 — HA Distributed Storage

## Overview

This topic covers GlusterFS and Ceph — the two most important distributed storage systems on the LPIC-3 306 exam. Ceph carries the highest weight (8).

---

## 363.1 — GlusterFS

GlusterFS is a distributed filesystem that aggregates storage across multiple servers.

### Volume Types

| Type | Description | Min Nodes |
|------|-------------|-----------|
| Distribute | Stripes data across bricks (no redundancy) | 2 |
| Replicate | Copies data across bricks (like RAID 1) | 2 |
| Distribute-Replicate | Combines both — distributes with redundancy | 4 |
| Stripe | Stripes single files across bricks (deprecated) | 2 |
| Disperse | Erasure coding — tolerates N brick failures | 3 |

### Installation

```bash
# Install on all nodes
apt install glusterfs-server glusterfs-client

# Start service
systemctl start glusterd
systemctl enable glusterd
```

### GlusterFS Management

```bash
# Peer management (run from one node)
gluster peer probe node2.example.com
gluster peer probe node3.example.com
gluster peer status
gluster peer detach node3.example.com

# Volume creation
# Replicated volume (2 copies)
gluster volume create myvol replica 2 \
  node1:/data/brick1 node2:/data/brick1

# Distributed-replicated (4 bricks, 2 replicas)
gluster volume create myvol replica 2 \
  node1:/data/brick1 node2:/data/brick1 \
  node3:/data/brick2 node4:/data/brick2

# Disperse (erasure coding) — 3 bricks, 1 redundancy
gluster volume create myvol disperse 3 redundancy 1 \
  node1:/data/brick1 node2:/data/brick1 node3:/data/brick1

# Start volume
gluster volume start myvol

# Status and info
gluster volume status
gluster volume info myvol
gluster volume info all

# Stop and delete volume
gluster volume stop myvol
gluster volume delete myvol

# Add brick (expand)
gluster volume add-brick myvol node4:/data/brick1
gluster volume rebalance myvol start   # Redistribute data
gluster volume rebalance myvol status

# Remove brick
gluster volume remove-brick myvol node4:/data/brick1 start
gluster volume remove-brick myvol node4:/data/brick1 status
gluster volume remove-brick myvol node4:/data/brick1 commit

# Heal (fix split-brain)
gluster volume heal myvol
gluster volume heal myvol info
gluster volume heal myvol statistics
```

### Mounting GlusterFS

```bash
# Native FUSE mount
mount -t glusterfs node1:myvol /mnt/gluster

# /etc/fstab
node1:myvol /mnt/gluster glusterfs defaults,_netdev 0 0

# NFS mount (via Ganesha or built-in)
mount -t nfs -o vers=3 node1:/myvol /mnt/gluster

# SMB via Samba
# (Samba VFS plugin: glusterfs)
```

### GlusterFS Tuning

```bash
# Enable/disable features
gluster volume set myvol performance.cache-size 256MB
gluster volume set myvol network.ping-timeout 10
gluster volume set myvol auth.allow 192.168.1.*

# View all options
gluster volume get myvol all

# Reset option
gluster volume reset myvol performance.cache-size
```

---

## 363.2 — Ceph

Ceph is a unified distributed storage platform providing object storage (RADOS), block storage (RBD), and filesystem (CephFS) on a single cluster.

### Architecture

```
Clients
  │
  ├── RADOS Gateway (RGW) ← S3/Swift API (object)
  ├── RBD (RADOS Block Device) ← Block storage
  └── CephFS (MDS) ← POSIX filesystem

RADOS (Reliable Autonomic Distributed Object Store)
  ├── OSD (Object Storage Daemon) × many  ← Actual data storage
  ├── MON (Monitor) × 3+               ← Cluster state/quorum
  ├── MGR (Manager) × 2                ← Metrics, web dashboard
  └── MDS (Metadata Server) × 1+       ← CephFS only
```

### Key Concepts

| Term | Description |
|------|-------------|
| RADOS | The core distributed object store |
| OSD | Manages one disk; handles data I/O and replication |
| MON | Maintains cluster map; provides quorum |
| MGR | Collects metrics; runs dashboard and plugins |
| MDS | Manages CephFS metadata |
| Pool | Logical partition of storage (like a namespace) |
| PG | Placement Group — maps objects to OSDs |
| CRUSH | Controlled Replication Under Scalable Hashing — data placement algorithm |
| Replication | Default: 3 copies (min_size=2) |
| Erasure Coding | Alternative to replication; stores data + parity chunks |

### Installation with cephadm

```bash
# Install cephadm
apt install cephadm

# Bootstrap first MON
cephadm bootstrap \
  --mon-ip 192.168.1.10 \
  --initial-dashboard-user admin \
  --initial-dashboard-password password

# Add OSDs
ceph orch daemon add osd node1:/dev/sdb
ceph orch daemon add osd node2:/dev/sdb
ceph orch daemon add osd node3:/dev/sdb

# Add additional hosts
ssh-copy-id -f -i /etc/ceph/ceph.pub root@node2
ceph orch host add node2
ceph orch host add node3

# Deploy all services
ceph orch apply osd --all-available-devices

# Dashboard access
ceph mgr services   # Show dashboard URL
```

### ceph CLI — Cluster Management

```bash
# Overall health
ceph status
ceph health
ceph health detail

# Watch events
ceph -w

# Cluster info
ceph df                        # Space usage
ceph osd df                    # OSD usage
ceph osd tree                  # OSD hierarchy (CRUSH tree)
ceph mon dump                  # Monitor info
ceph quorum_status

# OSD management
ceph osd ls                    # List OSD IDs
ceph osd stat
ceph osd in <id>               # Mark OSD in (active)
ceph osd out <id>              # Mark OSD out (data migrates away)
ceph osd down <id>             # Mark OSD down
ceph osd rm <id>               # Remove OSD
ceph osd crush remove osd.<id>

# Pool management
ceph osd pool create mypool 64 64   # Create pool: 64 PGs
ceph osd pool ls
ceph osd pool ls detail
ceph osd pool rename mypool newname
ceph osd pool delete mypool mypool --yes-i-really-really-mean-it
ceph osd pool set mypool size 3        # Replication factor
ceph osd pool set mypool min_size 2
ceph osd pool get mypool all
```

### RBD (RADOS Block Device)

```bash
# Create block device image
rbd create --size 10G mypool/myimage

# List images
rbd ls mypool
rbd info mypool/myimage

# Map to local block device (on client)
rbd map mypool/myimage
# Output: /dev/rbd0

# Map and mount
rbd map mypool/myimage
mkfs.ext4 /dev/rbd0
mount /dev/rbd0 /mnt/ceph

# Unmap
umount /mnt/ceph
rbd unmap /dev/rbd0

# Snapshots
rbd snap create mypool/myimage@snap1
rbd snap ls mypool/myimage
rbd snap rollback mypool/myimage@snap1
rbd snap rm mypool/myimage@snap1
rbd snap purge mypool/myimage

# Resize image
rbd resize mypool/myimage --size 20G
```

### CephFS

```bash
# Create CephFS
ceph fs new mycephfs cephfs_meta cephfs_data
# (first create pools: ceph osd pool create cephfs_meta 16 && ceph osd pool create cephfs_data 64)

# List filesystems
ceph fs ls
ceph fs status mycephfs

# Mount CephFS with kernel client
mount -t ceph node1:6789:/ /mnt/cephfs -o name=admin,secret=$(ceph auth get-key client.admin)

# Or with ceph-fuse
ceph-fuse /mnt/cephfs

# /etc/fstab
node1:/ /mnt/cephfs ceph name=admin,secretfile=/etc/ceph/admin.secret,_netdev 0 0
```

### Ceph Object Storage (RGW)

```bash
# Deploy RADOS Gateway
ceph orch apply rgw default

# Create S3 user
radosgw-admin user create --uid=alice --display-name="Alice" --email=alice@example.com
radosgw-admin user info --uid=alice

# Access via s3cmd or awscli
s3cmd --configure      # Enter RGW endpoint + access/secret keys
s3cmd ls               # List buckets
s3cmd mb s3://mybucket
s3cmd put file.txt s3://mybucket/
```

### Ceph Authentication (CephX)

```bash
# List keyrings/users
ceph auth ls
ceph auth get client.admin

# Create user with specific capabilities
ceph auth get-or-create client.alice \
  mon 'allow r' \
  osd 'allow rw pool=mypool' > /etc/ceph/ceph.client.alice.keyring

# Check capabilities
ceph auth get client.alice

# Delete user
ceph auth del client.alice
```

---

## Practice Questions

1. In GlusterFS, what volume type provides both distribution and replication simultaneously?
   > Distributed-Replicate volume

2. What is the minimum number of Ceph MON nodes recommended for production to maintain quorum?
   > 3 (odd number required; 3 allows 1 MON failure)

3. What GlusterFS command rebalances data after adding a new brick?
   > `gluster volume rebalance myvol start`

4. What Ceph component is responsible for data placement decisions using the CRUSH algorithm?
   > OSDs use the CRUSH map; the algorithm runs on the client/OSD to determine which OSDs hold each object

5. Which Ceph interface provides an S3-compatible object storage API?
   > RADOS Gateway (RGW), also called `radosgw`
