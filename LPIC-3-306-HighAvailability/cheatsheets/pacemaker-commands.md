# Pacemaker & Ceph Quick Reference

## Pacemaker / pcs

```bash
# Cluster setup
pcs host auth node1 node2 -u hacluster
pcs cluster setup mycluster node1 node2
pcs cluster start --all
pcs cluster enable --all

# Status
pcs status
pcs status resources
pcs status nodes
crm_mon -1             # One-shot status
crm_mon -f             # Follow (live)

# Node management
pcs node standby node1
pcs node unstandby node1
pcs node fence node1

# Resource creation
pcs resource create VIP ocf:heartbeat:IPaddr2 ip=192.168.1.100 cidr_netmask=24
pcs resource create WebServer ocf:heartbeat:apache configfile=/etc/apache2/apache2.conf

# Resource management
pcs resource start/stop/restart VIP
pcs resource move VIP node2
pcs resource ban VIP node1
pcs resource clear VIP

# Constraints
pcs constraint colocation add WebServer with VIP INFINITY
pcs constraint order VIP then WebServer
pcs constraint location VIP prefers node1=100
pcs constraint list

# STONITH
pcs property set stonith-enabled=true
pcs stonith list
pcs stonith show fence-node1

# Properties
pcs property list
pcs property set no-quorum-policy=freeze
```

## DRBD (drbdadm)

```bash
drbdadm create-md r0         # Initialize metadata
drbdadm up r0                # Bring resource up
drbdadm down r0              # Take resource down
drbdadm primary r0           # Promote to primary
drbdadm primary --force r0   # Force (initial sync)
drbdadm secondary r0         # Demote to secondary
drbdadm status r0            # Show status
cat /proc/drbd               # All resources status
drbdadm dstate r0            # Disk state
drbdadm cstate r0            # Connection state
```

## Ceph

```bash
# Cluster health
ceph status
ceph health detail
ceph -w                        # Watch events

# Storage usage
ceph df
ceph osd df
ceph osd tree

# OSD management
ceph osd ls
ceph osd in/out/down <id>
ceph osd rm <id>

# Pool management
ceph osd pool create mypool 64
ceph osd pool ls detail
ceph osd pool set mypool size 3
ceph osd pool delete mypool mypool --yes-i-really-really-mean-it

# Authentication
ceph auth ls
ceph auth get client.admin
ceph auth get-or-create client.alice mon 'allow r' osd 'allow rw pool=mypool'
ceph auth del client.alice
```

## RBD (RADOS Block Device)

```bash
rbd create --size 10G mypool/myimage
rbd ls mypool
rbd info mypool/myimage
rbd map mypool/myimage         # Returns /dev/rbd0
rbd unmap /dev/rbd0
rbd resize mypool/myimage --size 20G

# Snapshots
rbd snap create mypool/myimage@snap1
rbd snap ls mypool/myimage
rbd snap rollback mypool/myimage@snap1
rbd snap rm mypool/myimage@snap1
```

## GlusterFS

```bash
# Peers
gluster peer probe node2
gluster peer status
gluster peer detach node2

# Volumes
gluster volume create myvol replica 2 node1:/brick node2:/brick
gluster volume start myvol
gluster volume stop myvol
gluster volume delete myvol
gluster volume status
gluster volume info myvol

# Expansion
gluster volume add-brick myvol node3:/brick
gluster volume rebalance myvol start/status

# Remove brick
gluster volume remove-brick myvol node3:/brick start
gluster volume remove-brick myvol node3:/brick commit

# Healing
gluster volume heal myvol
gluster volume heal myvol info
```

## mdadm (Software RAID)

```bash
# Create
mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb /dev/sdc
mdadm --create /dev/md0 --level=5 --raid-devices=3 /dev/sdb /dev/sdc /dev/sdd

# Status
cat /proc/mdstat
mdadm --detail /dev/md0

# Disk management
mdadm --manage /dev/md0 --fail /dev/sdc
mdadm --manage /dev/md0 --remove /dev/sdc
mdadm --manage /dev/md0 --add /dev/sdc

# Persist
mdadm --detail --scan >> /etc/mdadm/mdadm.conf
```

## LVM

```bash
# Setup
pvcreate /dev/sdb
vgcreate myvg /dev/sdb
lvcreate -L 10G -n mylv myvg

# Extend
vgextend myvg /dev/sdc
lvextend -L +5G -r myvg/mylv     # -r also resizes filesystem

# Snapshots
lvcreate -L 2G -s -n snap /dev/myvg/mylv
lvconvert --merge myvg/snap       # Restore from snapshot

# Thin
lvcreate -L 50G --thinpool mypool myvg
lvcreate -V 100G --thin -n thin1 myvg/mypool
```
