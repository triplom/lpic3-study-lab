# Exam Tips — LPIC-3 306 (High Availability & Storage Clusters)

## Exam Facts

| Item | Detail |
|------|--------|
| Exam code | 306-300 |
| Questions | 60 |
| Duration | 90 minutes |
| Passing score | ~500/800 |
| Format | Multiple choice + fill-in-the-blank |
| Prerequisite | Active LPIC-2 |
| Price | ~USD $200 |

---

## Topic Weights (306-300 v3.0)

| Topic | Weight |
|-------|--------|
| 361 — High Availability Cluster Management | 28% |
| 362 — High Availability Cluster Storage | 20% |
| 363 — High Availability Distributed Storage | 28% |
| 364 — Single Node High Availability | 24% |

> **361 and 363 are tied for heaviest** — Pacemaker/Corosync and Ceph/GlusterFS are exam priorities.

---

## High-Frequency Topics to Know Cold

### Pacemaker / Corosync (Topic 361)

- **Quorum:** Majority needed = `(N/2) + 1`; `no-quorum-policy = stop/freeze/ignore/suicide`
- **STONITH:** "Shoot The Other Node In The Head" — fencing mechanism; always required in production
- `pcs cluster setup`, `pcs cluster start --all`, `pcs cluster status`
- `pcs resource create`, `pcs resource move`, `pcs resource ban`, `pcs resource clear`
- `pcs constraint location`, `pcs constraint order`, `pcs constraint colocation`
- Resource types: `ocf:heartbeat:IPaddr2`, `systemd:service`, `ocf:linbit:drbd`
- `crm_mon -1` — one-shot cluster status
- `corosync.conf` — ring configuration, quorum settings
- `pacemaker.log` location: `/var/log/pacemaker/pacemaker.log` or `/var/log/cluster/`

### keepalived / VRRP (Topic 361)

- VRRP — Virtual Router Redundancy Protocol (RFC 5798)
- `keepalived.conf` sections: `vrrp_instance`, `virtual_server`
- `virtual_router_id` must match on all nodes (1-255)
- `priority` determines MASTER (highest wins)
- `advert_int` — advertisement interval (seconds)
- `auth_type PASS` — simple password auth
- LVS modes: `NAT`, `DR` (Direct Routing), `TUN` (tunneling)
- `ipvsadm -L -n` — list IPVS rules
- `keepalived --log-console --log-detail -D` — debug

### HAProxy (Topic 361)

- `frontend` → `backend` → `server`
- Balance algorithms: `roundrobin`, `leastconn`, `source`, `static-rr`, `uri`
- Health checks: `check inter 2s fall 3 rise 2`
- `haproxy -f /etc/haproxy/haproxy.cfg -c` — config check
- Stats page: `stats uri /haproxy-stats`
- Modes: `mode http` vs `mode tcp`

### DRBD (Topic 362)

- **Replication protocols:**
  - Protocol A — async (fire and forget) — lowest latency, data loss risk
  - Protocol B — semi-sync (ACK on receive) — compromise
  - Protocol C — synchronous (ACK on disk write) — safest, **default for HA**
- `drbdadm up resource`, `drbdadm primary resource`, `drbdadm secondary resource`
- `drbdadm -- --overwrite-data-of-peer primary resource` — force primary after split-brain
- `/etc/drbd.conf` or `/etc/drbd.d/*.res`
- `cat /proc/drbd` — current status
- `drbdadm dstate resource` — disk state
- `drbdadm cstate resource` — connection state
- States: `StandAlone`, `Connecting`, `Connected`, `SyncSource`, `SyncTarget`

### iSCSI (Topic 362)

- iSCSI target default port: **3260/TCP**
- `targetcli` — interactive iSCSI target configuration
- Initiator config: `/etc/iscsi/initiatorname.iscsi`
- `iscsiadm -m discovery -t st -p server` — discover targets
- `iscsiadm -m node --login` — connect
- IQN format: `iqn.YYYY-MM.domain:identifier`

### GFS2 / OCFS2 (Topic 362)

- **GFS2** — Red Hat cluster filesystem; requires DLM
- **OCFS2** — Oracle cluster filesystem
- Both require a cluster lock manager
- `mkfs.gfs2 -p lock_dlm -t clustername:fsname -j 2 /dev/sdb`
- Mount: `mount -t gfs2 /dev/sdb /mnt`

### Ceph (Topic 363)

- Components: MON (monitor), OSD (object storage), MDS (metadata — CephFS), MGR (manager), RGW (RADOS Gateway — S3/Swift)
- `ceph status` / `ceph -s` — cluster health
- `ceph osd tree` — OSD hierarchy
- `ceph osd pool create mypool 128` — create pool (pg_num = power of 2)
- `ceph health detail` — detailed health messages
- `rbd create mypool/myimage --size 10240` — create RBD image
- `rbd map mypool/myimage` — map as block device
- `ceph fs new myfs cephfs_meta cephfs_data` — create CephFS
- CRUSH algorithm — placement rules for data distribution
- `cephadm bootstrap` — deploy first MON
- CephX auth: `ceph auth get-or-create client.name mon 'allow r' osd 'allow rw pool=data'`

### GlusterFS (Topic 363)

- Volume types: **Distribute** (JBOD-like), **Replicate** (HA), **Stripe** (performance), **Distributed-Replicate** (common combo)
- `gluster peer probe server2` — add peer
- `gluster volume create myvol replica 2 server1:/brick server2:/brick` — replicated volume
- `gluster volume start myvol`
- `gluster volume info myvol`
- `gluster volume status myvol`
- Mount: `mount -t glusterfs server1:/myvol /mnt`

### S.M.A.R.T. / Disk Monitoring (Topic 364)

- `smartctl -a /dev/sda` — full SMART data
- `smartctl -t short /dev/sda` — run short self-test
- `smartctl -H /dev/sda` — health check
- `/etc/smartd.conf` — smartd configuration
- Key attributes: **Reallocated Sectors** (5), **Pending Sectors** (197), **Uncorrectable** (198)

### NUT — Network UPS Tools (Topic 364)

- `upsd` — UPS data server
- `upsmon` — UPS monitoring daemon
- `/etc/nut/ups.conf` — UPS device config
- `/etc/nut/upsmon.conf` — monitoring config
- `/etc/nut/nut.conf` — mode: standalone/netserver/netclient
- `upsc myups@localhost` — query UPS status
- Shutdown command on low battery: `upsmon` triggers `upssched`

---

## Common Traps

| Trap | Reality |
|------|---------|
| DRBD Protocol A is safest | No — Protocol C (synchronous) is safest; A has data loss risk |
| Any quorum works | `(N/2)+1` required; 2-node needs `two_node: 1` or SBD |
| STONITH optional | In production it is mandatory; without it, split-brain can corrupt data |
| GFS2 works without cluster | GFS2 requires DLM; it is a **cluster** filesystem |
| Ceph MON = OSD | Different roles: MON = state; OSD = storage |
| iSCSI = NFS | iSCSI presents block device; NFS presents filesystem |
| LVM snapshot = backup | Snapshot is not a backup — it lives on same VG |
| RAID 5 can lose 2 disks | RAID 5 tolerates only **1** disk loss; RAID 6 tolerates 2 |

---

## Fill-in-the-Blank Likely Commands

```bash
pcs cluster setup                    # configure corosync cluster
pcs cluster start --all              # start cluster on all nodes
pcs status                           # cluster status
pcs resource create                  # create resource
crm_mon -1                           # one-shot status
corosync-cfgtool -s                  # check corosync ring status
drbdadm up resource                  # bring DRBD resource online
drbdadm primary resource             # promote to primary
cat /proc/drbd                       # DRBD status
iscsiadm -m discovery -t st -p host  # discover iSCSI targets
iscsiadm -m node --login             # login to iSCSI target
ceph status                          # Ceph cluster health
ceph osd pool create pool 128        # create Ceph pool
rbd create pool/image --size 1024    # create RBD image
gluster peer probe server2           # add GlusterFS peer
gluster volume create vol replica 2  # create replicated volume
mdadm --create /dev/md0              # create RAID array
lvcreate -s -n snap /dev/vg/lv      # create LVM snapshot
smartctl -a /dev/sda                 # full SMART report
upsc myups@localhost                 # query UPS status
```

---

## Key Config Files

| File | Purpose |
|------|---------|
| `/etc/corosync/corosync.conf` | Corosync ring/quorum configuration |
| `/etc/pacemaker/` | Pacemaker CIB and state |
| `/etc/drbd.conf` / `/etc/drbd.d/` | DRBD resource definitions |
| `/etc/target/` | iSCSI target config (targetcli) |
| `/etc/iscsi/initiatorname.iscsi` | iSCSI initiator IQN |
| `/etc/iscsi/iscsid.conf` | iSCSI initiator settings |
| `/etc/glusterfs/` | GlusterFS config |
| `/etc/ceph/ceph.conf` | Ceph cluster config |
| `/etc/keepalived/keepalived.conf` | keepalived VRRP config |
| `/etc/haproxy/haproxy.cfg` | HAProxy configuration |
| `/etc/mdadm/mdadm.conf` | Software RAID config |
| `/etc/smartd.conf` | S.M.A.R.T. monitoring |
| `/etc/nut/ups.conf` | NUT UPS device config |
| `/etc/nut/upsmon.conf` | NUT monitoring config |
| `/proc/drbd` | DRBD live status |
| `/proc/mdstat` | Software RAID live status |

---

## Study Priority Order

1. **Topic 361** (28%) — Pacemaker, Corosync, keepalived, HAProxy
2. **Topic 363** (28%) — Ceph, GlusterFS
3. **Topic 364** (24%) — mdadm, LVM, SMART, NUT, bonding
4. **Topic 362** (20%) — DRBD, iSCSI, GFS2, OCFS2

---

## Last-Minute Reminders

- Quorum = majority of votes; 2-node clusters need special config (`two_node: 1`)
- STONITH/fencing is **required** — exam expects you to know this
- DRBD Protocol C = synchronous = safest for HA
- DRBD split-brain resolution: `drbdadm -- --overwrite-data-of-peer primary`
- iSCSI target port = **3260**
- IQN format: `iqn.YYYY-MM.reverse-domain:name`
- Ceph minimum for production: 3 MONs, 3+ OSDs
- GlusterFS replica volumes provide HA; distribute volumes do NOT
- `pcs constraint colocation` = run resources together
- `pcs constraint order` = define start order
- `lvextend -r` = extend LV AND resize filesystem in one step
