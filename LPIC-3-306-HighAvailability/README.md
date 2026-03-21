# LPIC-3 306 — High Availability & Storage Clusters

**Exam Code:** 306-300 | **Version:** 3.0 | **Cost:** ~USD $200 | **Duration:** 90 min / 60 questions

---

## Exam Topics at a Glance

| Topic | Title | Weight Focus |
|-------|-------|-------------|
| [361](./exam-objectives/361-ha-cluster-management.md) | HA Cluster Management | Concepts, LVS/keepalived/HAProxy (wt:8), Pacemaker/Corosync (wt:8) |
| [362](./exam-objectives/362-ha-cluster-storage.md) | HA Cluster Storage | DRBD (wt:6), iSCSI, GFS2/OCFS2 |
| [363](./exam-objectives/363-ha-distributed-storage.md) | HA Distributed Storage | GlusterFS (wt:5), Ceph (wt:8) |
| [364](./exam-objectives/364-single-node-ha.md) | Single Node HA | S.M.A.R.T/UPS, RAID/mdadm, LVM, network bonding |

---

## Lab Requirements

306 is the most complex exam — ideally requires:
- 2–3 node cluster (VMs recommended: KVM or Vagrant)
- Shared storage (can be simulated with loop devices or iSCSI targets)
- Ceph cluster (minimum 3 nodes)
- GlusterFS (minimum 2 nodes)

**Simulated single-node labs** are included for tools that can run standalone (mdadm, LVM, monit).

---

## Girus Warm-Up Labs

> **No direct Girus mapping** for LPIC-3 306 — the exam covers DRBD, Pacemaker/Corosync, GlusterFS, Ceph, and iSCSI, none of which have a corresponding Girus lab.
>
> The 306 labs use loop devices and local packages for single-node simulation. For multi-node tools (DRBD, Ceph, Pacemaker), a 2-3 node VM cluster is recommended.

---

## Sub-sections

- [Study Plan](./study-plan/README.md)
- [Exam Objectives](./exam-objectives/)
- [Cheatsheets](./cheatsheets/)
- [Resources](./resources/)
- [Labs](./labs/README.md)
