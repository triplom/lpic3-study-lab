# Practice Tests & Study Resources — LPIC-3 306 (High Availability & Storage Clusters)

## Official LPI Practice Resources

| Resource | URL | Notes |
|----------|-----|-------|
| LPI Exam 306 Objectives | https://www.lpi.org/our-certifications/exam-306-objectives | Free — study against the official objectives |
| LPI Learning Portal | https://learning.lpi.org/ | Free learning materials from LPI |

---

## Third-Party Practice Exams

| Platform | Notes |
|----------|-------|
| **Examtopics** | Community-contributed questions; search "LPIC-3 306" |
| **Itexams** | Practice dumps; verify answers independently |
| **Boson** | Check availability for 306-300 specifically |

> **Caution:** For 306, community brain dumps are sparse. Hands-on labs and official docs are the best preparation.

---

## Self-Assessment Questions by Topic

### Topic 361 — High Availability Cluster Management

1. How many votes are needed for quorum in a 3-node cluster?
   - 2 (majority: N/2 + 1 = 2)

2. What is STONITH and why is it required?
   - "Shoot The Other Node In The Head" — ensures a failed node cannot corrupt shared storage; prevents split-brain data loss

3. What does `no-quorum-policy = freeze` do?
   - Resources are frozen (not started/stopped) when quorum is lost

4. Which `pcs` command creates a cluster resource from an OCF agent?
   - `pcs resource create myip ocf:heartbeat:IPaddr2 ip=192.168.1.100 cidr_netmask=24 op monitor interval=10s`

5. What is the difference between `pcs resource move` and `pcs resource ban`?
   - `move` = temporary constraint to another node; `ban` = permanent location constraint preventing running on a node

6. Which keepalived parameter determines the MASTER?
   - `priority` — highest value wins MASTER election

---

### Topic 362 — High Availability Cluster Storage

1. Which DRBD protocol ensures data is written to disk on both nodes before ACK?
   - Protocol C (synchronous)

2. How do you force a DRBD node to primary after split-brain?
   - `drbdadm -- --overwrite-data-of-peer primary resource`

3. What is the default TCP port for iSCSI?
   - **3260**

4. What is the IQN format?
   - `iqn.YYYY-MM.com.example:identifier`

5. Which command discovers iSCSI targets on a server?
   - `iscsiadm -m discovery -t st -p 192.168.1.10`

6. What does GFS2 require that standard ext4 does not?
   - A distributed lock manager (DLM) — GFS2 is a cluster filesystem

---

### Topic 363 — High Availability Distributed Storage

1. What are the 5 main Ceph components?
   - MON (monitor), OSD (object storage daemon), MDS (metadata server — CephFS only), MGR (manager), RGW (RADOS gateway)

2. What algorithm does Ceph use for data placement?
   - CRUSH (Controlled Replication Under Scalable Hashing)

3. How do you check Ceph cluster health?
   - `ceph status` or `ceph -s` or `ceph health detail`

4. What is the minimum number of MONs for a production Ceph cluster?
   - 3 (odd number for quorum)

5. Which GlusterFS volume type provides high availability?
   - Replicated volume (`gluster volume create vol replica 2 ...`)

6. Which GlusterFS volume type provides only performance (no HA)?
   - Distributed volume (default — no replication)

7. How do you add a peer to a GlusterFS trusted pool?
   - `gluster peer probe server2`

---

### Topic 364 — Single Node High Availability

1. What SMART attribute indicates pending reallocation (bad sectors)?
   - Attribute 197 — Current Pending Sector Count

2. Which mdadm command shows the current rebuild status?
   - `cat /proc/mdstat`

3. How do you save the mdadm configuration?
   - `mdadm --detail --scan > /etc/mdadm/mdadm.conf`

4. How many disks can a RAID 5 array lose before data loss?
   - **1**

5. How do you extend a logical volume and its filesystem simultaneously?
   - `lvextend -L +5G -r /dev/myvg/mylv`

6. How do you create a LVM snapshot?
   - `lvcreate -L 2G -s -n mysnap /dev/myvg/mylv`

7. What NUT daemon serves UPS data to the network?
   - `upsd`

8. What NUT daemon monitors UPS and triggers shutdown?
   - `upsmon`

9. What command queries a UPS status via NUT?
   - `upsc myups@localhost`

---

## Practice Lab Checklist

Verify hands-on readiness with these tasks:

- [ ] Create RAID 1, 5, and 10 arrays using loop devices
- [ ] Simulate disk failure and rebuild in mdadm
- [ ] Create PV, VG, LV, extend LV, resize filesystem
- [ ] Create and restore an LVM snapshot
- [ ] Configure an iSCSI target with targetcli and connect with iscsiadm
- [ ] Configure HAProxy for HTTP load balancing
- [ ] Configure keepalived with VRRP on two interfaces
- [ ] Check disk SMART data and run self-test
- [ ] Configure NUT for UPS monitoring
- [ ] Explore Ceph status commands with a demo cluster
- [ ] Create and mount a GlusterFS replicated volume

---

## Recommended Study Sequence

| Week | Focus |
|------|-------|
| 1-2 | Topic 361 — Pacemaker, Corosync, keepalived, HAProxy |
| 3-4 | Topic 363 — Ceph architecture, GlusterFS volumes |
| 5-6 | Topic 364 — mdadm, LVM, SMART, NUT, bonding |
| 7-8 | Topic 362 — DRBD, iSCSI, GFS2 |
| 9-10 | Full review, practice tests, lab repetition |
