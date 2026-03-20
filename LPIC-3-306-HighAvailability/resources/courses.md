# Courses & Training — LPIC-3 306 (High Availability & Storage Clusters)

## Paid Courses

### Udemy — Search "LPIC-3 306" or "Linux High Availability"
- **URL:** https://www.udemy.com/
- Search terms: "LPIC-3 306", "Linux Pacemaker Corosync", "Linux HA cluster"
- Note: Dedicated 306-300 courses are limited; topic-specific courses (Ceph, GlusterFS, Pacemaker) are widely available

### Linux Foundation Training — LFS458 / CL310
- **URL:** https://training.linuxfoundation.org/
- *LFS458: Kubernetes Administration* (adjacent topic — container clustering)
- *LFS430: Linux Enterprise Automation* (infrastructure automation)

### Red Hat Training (RH436 / EX436)
- **URL:** https://www.redhat.com/en/services/training/rh436-red-hat-high-availability-clustering
- RH436: Red Hat High Availability Clustering
- EX436: Red Hat Certified Specialist in High Availability Clustering
- Covers Pacemaker, Corosync, GFS2, DRBD — directly relevant to LPIC-3 306

---

## Free Resources

### Pacemaker / ClusterLabs
- https://clusterlabs.org/
- Official Pacemaker and Corosync documentation

### DRBD Documentation
- https://linbit.com/drbd-user-guide/
- Complete DRBD 9 user guide from LINBIT

### Ceph Documentation
- https://docs.ceph.com/en/latest/
- Official Ceph docs — architecture, operations, CephFS, RBD, RGW

### GlusterFS Documentation
- https://docs.gluster.org/
- Official GlusterFS admin guide

### HAProxy Documentation
- https://www.haproxy.org/#docs
- Configuration manual and architecture overview

### keepalived Documentation
- https://keepalived.readthedocs.io/
- VRRP configuration and LVS setup

### NUT (Network UPS Tools)
- https://networkupstools.org/docs/
- Configuration guide for ups.conf and upsmon.conf

---

## YouTube

### Learn Linux TV
- https://www.youtube.com/@LearnLinuxTV
- Topics: Pacemaker clustering, storage administration

### IBM Technology
- https://www.youtube.com/@IBMTechnology
- Topics: Ceph, GlusterFS, distributed storage concepts

### TechWorld with Nana
- https://www.youtube.com/@TechWorldwithNana
- Topics: Container orchestration, distributed systems

---

## Books

| Title | Author | Notes |
|-------|--------|-------|
| *Linux High Availability Cluster with Pacemaker* | — | Community guides at clusterlabs.org |
| *Ceph: The Definitive Guide* | — | O'Reilly; Ceph architecture deep dive |
| *Pro Linux High Availability Clustering* | Sander van Vugt | Prentice Hall; covers Pacemaker, DRBD, GFS2 |

---

## Practice Environments

### Vagrant Multi-Node Cluster
```bash
# Vagrantfile for 2-node HA lab
cat > Vagrantfile <<'EOF'
Vagrant.configure("2") do |config|
  (1..2).each do |i|
    config.vm.define "node#{i}" do |node|
      node.vm.box = "ubuntu/focal64"
      node.vm.hostname = "node#{i}"
      node.vm.network "private_network", ip: "192.168.56.#{10+i}"
      node.vm.provider "virtualbox" do |v|
        v.memory = 1024
        v.cpus = 1
      end
    end
  end
end
EOF
vagrant up
```

### Docker — Ceph Lab (single node)
```bash
docker run -d \
  --name ceph-demo \
  -e CEPH_DEMO_UID=demo \
  -e CEPH_DEMO_ACCESS_KEY=demo \
  -e CEPH_DEMO_SECRET_KEY=demo \
  -e MON_IP=127.0.0.1 \
  -e CEPH_PUBLIC_NETWORK=127.0.0.0/8 \
  ceph/demo:latest
```

### Loop Device Labs (single machine)
```bash
# Create virtual disks for RAID/LVM labs
for i in 1 2 3 4; do
  dd if=/dev/zero of=/tmp/disk${i}.img bs=1M count=200
  losetup /dev/loop${i} /tmp/disk${i}.img
done
```

---

## Exam Registration

- **LPI Marketplace:** https://lpi.org/our-certifications/exam-306-objectives
- **Pearson VUE:** https://home.pearsonvue.com/lpi
- **Price:** ~USD $200 (varies by country)
