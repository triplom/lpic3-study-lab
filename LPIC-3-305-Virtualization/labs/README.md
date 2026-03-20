# 305 Virtualization — Labs

All labs are designed for **Kali Linux**. Install prerequisites as noted.

---

## Prerequisites

```bash
# KVM/libvirt
apt install -y qemu-kvm libvirt-daemon-system libvirt-clients virtinst bridge-utils

# Docker
apt install -y docker.io
systemctl start docker
systemctl enable docker
usermod -aG docker $USER   # Add yourself to docker group (re-login after)

# LXC
apt install -y lxc lxc-utils

# Vagrant (with libvirt provider)
apt install -y vagrant vagrant-libvirt
```

---

## Lab 1 — qemu-img Disk Operations

**Objective:** Master disk image creation, conversion, and inspection (Topic 351)

```bash
mkdir -p /tmp/disklab && cd /tmp/disklab

# Create different format images
qemu-img create -f raw disk_raw.img 1G
qemu-img create -f qcow2 disk_qcow2.qcow2 1G

# Inspect each
qemu-img info disk_raw.img
qemu-img info disk_qcow2.qcow2

# Compare sizes (qcow2 is sparse — much smaller on disk)
ls -lh disk_raw.img disk_qcow2.qcow2
du -sh disk_raw.img disk_qcow2.qcow2   # Actual disk usage

# Convert raw → qcow2
qemu-img convert -f raw -O qcow2 disk_raw.img converted.qcow2
qemu-img info converted.qcow2

# Resize a qcow2 image
qemu-img resize converted.qcow2 +2G
qemu-img info converted.qcow2 | grep "virtual size"

# Create a qcow2 with backing file (overlay/snapshot)
qemu-img create -f qcow2 -b disk_qcow2.qcow2 overlay.qcow2
qemu-img info overlay.qcow2   # Note "backing file" field

# qcow2 internal snapshots
qemu-img snapshot -c before_change disk_qcow2.qcow2
qemu-img snapshot -l disk_qcow2.qcow2
qemu-img snapshot -a before_change disk_qcow2.qcow2   # Revert
qemu-img snapshot -d before_change disk_qcow2.qcow2   # Delete

# Cleanup
cd && rm -rf /tmp/disklab
```

---

## Lab 2 — Docker Fundamentals

**Objective:** Core Docker operations (Topic 352)

```bash
# Verify Docker
docker version
docker info

# Pull and run
docker pull alpine
docker run --rm alpine echo "Hello from Alpine"
docker run -it alpine /bin/sh

# Named container with port mapping
docker run -d --name webserver -p 8080:80 nginx
docker ps
curl http://localhost:8080

# Container management
docker logs webserver
docker exec -it webserver /bin/bash
docker stats webserver --no-stream
docker inspect webserver | python3 -m json.tool | head -50

# Stop and remove
docker stop webserver
docker rm webserver
```

---

## Lab 3 — Build a Custom Docker Image

**Objective:** Write and build Dockerfiles (Topic 352)

```bash
mkdir -p /tmp/dockerlab && cd /tmp/dockerlab

# Create a simple web app
cat > app.py << 'EOF'
from http.server import HTTPServer, BaseHTTPRequestHandler
import datetime

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        body = f"LPIC-3 Lab Server | Time: {datetime.datetime.now()}".encode()
        self.send_response(200)
        self.send_header("Content-Type", "text/plain")
        self.send_header("Content-Length", len(body))
        self.end_headers()
        self.wfile.write(body)
    def log_message(self, format, *args):
        pass

HTTPServer(("0.0.0.0", 8080), Handler).serve_forever()
EOF

# Write Dockerfile
cat > Dockerfile << 'EOF'
FROM python:3.11-slim

LABEL maintainer="lpic3-lab"
LABEL description="LPIC-3 Study App"

WORKDIR /app

COPY app.py .

RUN useradd -m appuser

USER appuser

EXPOSE 8080

CMD ["python3", "app.py"]
EOF

# Build
docker build -t lpic3-app:1.0 .

# Run
docker run -d --name lpic3 -p 8080:8080 lpic3-app:1.0
sleep 1
curl http://localhost:8080

# Check image layers
docker history lpic3-app:1.0

# Cleanup
docker stop lpic3
docker rm lpic3
docker rmi lpic3-app:1.0
cd && rm -rf /tmp/dockerlab
```

---

## Lab 4 — Docker Compose Multi-Service App

**Objective:** Deploy multi-container application (Topic 352)

```bash
mkdir -p /tmp/composelab && cd /tmp/composelab

# Create docker-compose.yml
cat > docker-compose.yml << 'EOF'
version: '3.8'

services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/share/nginx/html:ro
    networks:
      - frontend
    depends_on:
      - api

  api:
    image: python:3.11-slim
    working_dir: /app
    volumes:
      - ./api:/app
    command: python3 server.py
    networks:
      - frontend
      - backend
    expose:
      - "5000"

networks:
  frontend:
  backend:
EOF

# Create API
mkdir api html
cat > api/server.py << 'EOF'
from http.server import HTTPServer, BaseHTTPRequestHandler
class H(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b'{"status": "ok"}')
    def log_message(self, *args): pass
HTTPServer(("0.0.0.0", 5000), H).serve_forever()
EOF

echo "<h1>LPIC-3 Compose Lab</h1>" > html/index.html

# Start
docker compose up -d
docker compose ps
docker compose logs web
curl http://localhost:8080

# Scale API
docker compose up -d --scale api=2

# Cleanup
docker compose down
cd && rm -rf /tmp/composelab
```

---

## Lab 5 — Linux Namespaces Demo

**Objective:** Observe namespace isolation (Topic 352)

```bash
# Hostname isolation (UTS namespace)
echo "Host hostname: $(hostname)"
unshare --uts /bin/bash -c "hostname isolated-test; hostname"
echo "Host hostname unchanged: $(hostname)"

# PID namespace (new process tree starting at PID 1)
unshare --pid --fork --mount-proc /bin/bash -c "ps aux | head -5"

# Network namespace
ip netns add testns
ip netns list
ip netns exec testns ip link list     # Only loopback
ip netns exec testns ip addr          # Only loopback
ip netns delete testns

# Mount namespace
mkdir -p /tmp/testmount
unshare --mount /bin/bash -c "
  mount tmpfs /tmp/testmount -t tmpfs;
  mount | grep testmount;
  echo 'mount visible inside namespace'
"
mount | grep testmount && echo "VISIBLE ON HOST" || echo "NOT visible on host (correct)"
```

---

## Lab 6 — Vagrant Lab (Requires VirtualBox or libvirt)

**Objective:** Create and manage VMs with Vagrant (Topic 353)

```bash
apt install -y vagrant

mkdir -p /tmp/vagrantlab && cd /tmp/vagrantlab

# Initialize
vagrant init debian/bullseye64

# Customize Vagrantfile
cat > Vagrantfile << 'EOF'
Vagrant.configure("2") do |config|
  config.vm.box = "debian/bullseye64"
  config.vm.hostname = "lpic3-vagrant"
  config.vm.network "private_network", ip: "192.168.56.100"

  config.vm.provider "virtualbox" do |vb|
    vb.memory = 512
    vb.cpus = 1
  end

  config.vm.provision "shell", inline: <<-SHELL
    apt-get update -qq
    apt-get install -y -qq nginx
    systemctl enable nginx
    systemctl start nginx
    echo "Provisioned $(date)" > /vagrant/provision_done.txt
  SHELL
end
EOF

vagrant up
vagrant status
vagrant ssh -c "nginx -v"
vagrant snapshot save initial
vagrant halt

# Cleanup
vagrant destroy -f
cd && rm -rf /tmp/vagrantlab
```

---

## Lab 7 — cloud-init NoCloud Testing

**Objective:** Test cloud-init user-data locally (Topic 353)

```bash
apt install -y cloud-image-utils

mkdir -p /tmp/cloudinit && cd /tmp/cloudinit

# Create user-data
cat > user-data << 'EOF'
#cloud-config
hostname: my-cloud-instance
users:
  - name: labuser
    shell: /bin/bash
    sudo: ALL=(ALL) NOPASSWD:ALL
packages:
  - nginx
runcmd:
  - systemctl enable nginx
  - systemctl start nginx
  - echo "cloud-init ran at $(date)" > /tmp/cloud-init-proof.txt
final_message: "System ready after $UPTIME seconds"
EOF

# Create meta-data
cat > meta-data << 'EOF'
instance-id: lab-instance-001
local-hostname: my-cloud-instance
EOF

# Validate syntax
cloud-init schema --config-file user-data && echo "Valid!" || echo "Invalid!"

# Create NoCloud seed ISO
cloud-localds seed.iso user-data meta-data
ls -lh seed.iso

echo "seed.iso created. Attach as second disk to a cloud image VM."
echo "Example:"
echo "  qemu-system-x86_64 -enable-kvm -hda ubuntu-cloud.qcow2 -hdb seed.iso -m 1024 -nographic"

cd && rm -rf /tmp/cloudinit
```
