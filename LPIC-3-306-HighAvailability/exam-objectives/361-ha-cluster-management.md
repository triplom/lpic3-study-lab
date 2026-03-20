# Topic 361 — HA Cluster Management

## Overview

This topic covers HA cluster concepts, load balancing with LVS/keepalived/HAProxy, and Pacemaker/Corosync cluster management.

---

## 361.1 — HA Concepts

### Key Terms

| Term | Definition |
|------|-----------|
| High Availability (HA) | System design that minimizes downtime |
| SPOF | Single Point of Failure — component whose failure stops the system |
| Failover | Automatic switch to standby when primary fails |
| Failback | Return to primary after recovery |
| Active/Active | Both nodes serve traffic simultaneously |
| Active/Passive | Primary serves; secondary is hot standby |
| Quorum | Minimum votes needed to form a cluster and take action |
| Split-brain | Nodes cannot communicate and both believe they are the primary |
| Fencing | Isolating a faulty node to prevent data corruption (STONITH) |
| STONITH | Shoot The Other Node In The Head — fencing mechanism |

### Quorum

```
Odd number of nodes preferred: 3, 5, 7
Quorum = majority (N/2 + 1)
3-node cluster: quorum = 2 (1 node can fail)
5-node cluster: quorum = 3 (2 nodes can fail)
2-node cluster: requires quorum disk or special config
```

---

## 361.2 — LVS (Linux Virtual Server)

LVS is a kernel-level load balancer built into Linux.

### LVS Modes

| Mode | Description | Requires |
|------|-------------|---------|
| NAT | Director translates IPs | Director on all paths |
| DR (Direct Routing) | Director changes MAC; server replies directly | Same L2 network |
| TUN (IP Tunneling) | Director encapsulates; server replies directly | IP tunneling support |

### keepalived

keepalived provides VRRP (Virtual Router Redundancy Protocol) for VIP failover and integrates with LVS for health checking.

```bash
# Install
apt install keepalived ipvsadm

# /etc/keepalived/keepalived.conf (master node)
vrrp_instance VI_1 {
    state MASTER
    interface eth0
    virtual_router_id 51
    priority 100              # Higher = preferred master
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass secretpass
    }
    virtual_ipaddress {
        192.168.1.100/24      # VIP (Virtual IP)
    }
}

virtual_server 192.168.1.100 80 {
    delay_loop 6
    lb_algo rr                # Round-robin (rr, wrr, lc, wlc, sh, dh)
    lb_kind DR                # DR / NAT / TUN
    protocol TCP

    real_server 192.168.1.10 80 {
        weight 1
        TCP_CHECK {
            connect_timeout 3
            connect_port 80
        }
    }
    real_server 192.168.1.11 80 {
        weight 1
        TCP_CHECK {
            connect_timeout 3
            connect_port 80
        }
    }
}

# /etc/keepalived/keepalived.conf (backup node)
# Same but: state BACKUP, priority 90

# Start keepalived
systemctl start keepalived
systemctl enable keepalived

# Check VRRP and IPVS state
ip addr show eth0            # Look for VIP
ipvsadm -L -n                # List LVS rules
```

---

## 361.3 — HAProxy

HAProxy is a TCP/HTTP load balancer and proxy, operating at L4/L7.

```bash
# Install
apt install haproxy

# /etc/haproxy/haproxy.cfg
global
    log /dev/log local0
    chroot /var/lib/haproxy
    stats socket /run/haproxy/admin.sock mode 660 level admin
    user haproxy
    group haproxy
    daemon
    maxconn 50000

defaults
    log     global
    mode    http           # http or tcp
    option  httplog
    option  dontlognull
    timeout connect 5s
    timeout client  30s
    timeout server  30s
    retries 3

frontend http_in
    bind *:80
    default_backend web_servers
    # ACL example
    acl is_api path_beg /api
    use_backend api_servers if is_api

backend web_servers
    balance roundrobin      # roundrobin, leastconn, source, uri
    option httpchk GET /health HTTP/1.0
    server web1 192.168.1.10:80 check weight 1
    server web2 192.168.1.11:80 check weight 1
    server web3 192.168.1.12:80 check weight 2   # Gets 2x traffic

backend api_servers
    balance leastconn
    server api1 192.168.1.20:8080 check

# Stats page
listen stats
    bind *:8404
    stats enable
    stats uri /stats
    stats refresh 30s
    stats auth admin:password

# Start HAProxy
systemctl start haproxy
systemctl enable haproxy

# Runtime management via socket
echo "show info" | socat stdio /run/haproxy/admin.sock
echo "show stat" | socat stdio /run/haproxy/admin.sock
echo "disable server web_servers/web2" | socat stdio /run/haproxy/admin.sock
echo "enable server web_servers/web2" | socat stdio /run/haproxy/admin.sock
```

---

## 361.4 — Pacemaker & Corosync

Pacemaker is the cluster resource manager; Corosync is the cluster communication layer.

### Architecture

```
┌─────────────────────────────────────┐
│           Pacemaker (CRM)           │
│   Resource agents, constraints,     │
│   policies, STONITH                 │
├─────────────────────────────────────┤
│           Corosync (Messaging)      │
│   Node membership, quorum,          │
│   reliable messaging                │
└─────────────────────────────────────┘
```

### Installation

```bash
# Install on all cluster nodes
apt install pacemaker corosync pcs crmsh

# Set pcs password (must match on all nodes)
passwd hacluster

# Start pcsd
systemctl start pcsd
systemctl enable pcsd
```

### Corosync Configuration

```bash
# /etc/corosync/corosync.conf
totem {
    version: 2
    cluster_name: mycluster
    transport: udpu
    interface {
        ringnumber: 0
        bindnetaddr: 192.168.1.0
        mcastport: 5405
        ttl: 1
    }
}

quorum {
    provider: corosync_votequorum
    two_node: 1              # For 2-node clusters
}

nodelist {
    node {
        ring0_addr: node1.example.com
        name: node1
        nodeid: 1
    }
    node {
        ring0_addr: node2.example.com
        name: node2
        nodeid: 2
    }
}

logging {
    to_logfile: yes
    logfile: /var/log/corosync/corosync.log
    to_syslog: yes
}
```

### pcs (Pacemaker/Corosync Shell)

```bash
# Authentication and cluster setup
pcs host auth node1 node2 -u hacluster
pcs cluster setup mycluster node1 node2
pcs cluster start --all
pcs cluster enable --all

# Cluster status
pcs status
pcs status resources
pcs status nodes
pcs status constraints

# Node management
pcs node standby node1         # Move node to standby
pcs node unstandby node1       # Return node to service
pcs node fence node1           # Fence a node

# Resource creation examples
# Virtual IP resource
pcs resource create VIP ocf:heartbeat:IPaddr2 \
  ip=192.168.1.100 cidr_netmask=24 \
  op monitor interval=30s

# Apache resource
pcs resource create WebServer ocf:heartbeat:apache \
  configfile=/etc/apache2/apache2.conf \
  statusurl="http://localhost/server-status" \
  op monitor interval=60s

# Resource constraints
pcs constraint colocation add WebServer with VIP INFINITY   # Must run together
pcs constraint order VIP then WebServer                     # VIP starts first
pcs constraint location VIP prefers node1=100               # Prefer node1

# Resource management
pcs resource move WebServer node2          # Move resource
pcs resource ban WebServer node1           # Prevent running on node1
pcs resource clear WebServer              # Clear location constraints
pcs resource enable WebServer
pcs resource disable WebServer

# STONITH (fencing)
pcs stonith create fence-node1 fence_ipmilan \
  ipaddr=192.168.1.200 login=admin passwd=password \
  pcmk_host_list=node1
pcs property set stonith-enabled=true
pcs stonith list

# Cluster properties
pcs property list
pcs property set no-quorum-policy=freeze    # freeze | ignore | stop | suicide
pcs property set default-resource-stickiness=100
```

### crm Shell (Alternative to pcs)

```bash
crm status                     # Cluster status
crm resource list              # List resources
crm resource start VIP         # Start resource
crm resource stop VIP          # Stop resource
crm resource move VIP node2    # Move resource
crm node standby node1         # Put node in standby
crm configure show             # Show full config
crm configure edit             # Edit config
crm_mon -1                     # One-shot status
crm_mon -f                     # Follow (continuous)
```

---

## Practice Questions

1. What is the minimum number of votes required for a 3-node cluster to maintain quorum?
   > 2 (majority = N/2 + 1 = 2)

2. What does STONITH stand for and what is its purpose in a cluster?
   > Shoot The Other Node In The Head — it forces a potentially faulty node offline to prevent split-brain data corruption

3. What `pcs` command creates a colocation constraint requiring that WebServer always runs on the same node as VIP?
   > `pcs constraint colocation add WebServer with VIP INFINITY`

4. In keepalived VRRP, which node becomes the master when all nodes are active?
   > The node with the highest `priority` value

5. What is the difference between Active/Active and Active/Passive HA configurations?
   > Active/Active: all nodes serve traffic simultaneously (load balanced); Active/Passive: primary serves, secondary is a hot standby that only activates on failure
