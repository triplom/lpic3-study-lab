# 306 High Availability — Study Plan (10 Weeks)

---

## Week 1 — HA Concepts + keepalived (Topic 361 Part 1)
- [ ] Read [361-ha-cluster-management.md](../exam-objectives/361-ha-cluster-management.md) — concepts section
- [ ] Learn quorum calculation: quorum = N/2 + 1
- [ ] Install keepalived: `apt install keepalived`
- [ ] Configure VRRP for VIP failover on two VMs
- [ ] Test failover by stopping keepalived on master

## Week 2 — HAProxy Load Balancing (Topic 361 Part 2)
- [ ] Install HAProxy: `apt install haproxy`
- [ ] Configure frontend/backend for HTTP load balancing
- [ ] Enable stats page
- [ ] Test with `curl` and `socat` admin socket
- [ ] Practice different balance algorithms (roundrobin, leastconn, source)

## Week 3 — Pacemaker & Corosync Basics (Topic 361 Part 3)
- [ ] Install: `apt install pacemaker corosync pcs`
- [ ] Configure 2-node Corosync cluster
- [ ] Use `pcs cluster setup` to create cluster
- [ ] Create a VIP resource and a filesystem resource

## Week 4 — Pacemaker Advanced (Topic 361 Part 4)
- [ ] Configure resource constraints (colocation, order, location)
- [ ] Practice STONITH configuration (fence_ipmilan or fence_virsh)
- [ ] Test node failover and resource migration
- [ ] Read `crm_mon` output fluently

## Week 5 — DRBD Block Replication (Topic 362)
- [ ] Read [362-ha-cluster-storage.md](../exam-objectives/362-ha-cluster-storage.md)
- [ ] Configure DRBD between two VMs (using loop devices as backing)
- [ ] Practice `drbdadm up/primary/secondary/status`
- [ ] Understand Protocol A vs B vs C
- [ ] Integrate DRBD with Pacemaker as a master/slave resource

## Week 6 — iSCSI (Topic 362)
- [ ] Set up iSCSI target with `targetcli`
- [ ] Configure initiator and connect
- [ ] Practice `iscsiadm` commands (discovery, login, session)
- [ ] Understand IQN format

## Week 7 — GlusterFS (Topic 363 Part 1)
- [ ] Read [363-ha-distributed-storage.md](../exam-objectives/363-ha-distributed-storage.md)
- [ ] Install GlusterFS on 2-3 VMs
- [ ] Create replicated volume and mount it
- [ ] Practice `gluster peer probe`, `volume start/stop`, `rebalance`
- [ ] Test self-healing after simulated brick failure

## Week 8 — Ceph (Topic 363 Part 2)
- [ ] Study Ceph architecture: OSD, MON, MGR, MDS, RGW
- [ ] Deploy Ceph cluster (3 nodes or single-node with cephadm)
- [ ] Create a pool and RBD image
- [ ] Mount RBD as a block device
- [ ] Understand CRUSH map concept

## Week 9 — Single Node HA: RAID, LVM, Bonding (Topic 364)
- [ ] Read [364-single-node-ha.md](../exam-objectives/364-single-node-ha.md)
- [ ] Create RAID 1 and RAID 5 arrays with mdadm (loop devices)
- [ ] Practice LVM: pvcreate, vgcreate, lvcreate, snapshots, thin provisioning
- [ ] Configure network bonding (mode 1 = active-backup)
- [ ] Set up a VLAN interface

## Week 10 — S.M.A.R.T, monit, UPS + Review (Topic 364)
- [ ] Practice `smartctl -a`, `smartctl -t short`
- [ ] Configure `monit` to monitor a service
- [ ] Study UPS/NUT concepts
- [ ] Review all cheatsheets
- [ ] Take a full practice exam
