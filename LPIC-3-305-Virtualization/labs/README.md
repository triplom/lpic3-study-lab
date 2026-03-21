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

## Girus Warm-Up Index

Run these before the corresponding labs.

| Warm-Up | Girus Lab ID | Maps to 305 Lab |
|---------|-------------|----------------|
| [WU-1: Docker Fundamentals](girus-warmups.md#wu-1-docker-fundamentals) | `docker-fundamentos` | Lab 2, Lab 3 |
| [WU-2: Container Management](girus-warmups.md#wu-2-container-management) | `docker-gerenciamento-containers` | Lab 2 |
| [WU-3: Docker Compose](girus-warmups.md#wu-3-docker-compose) | `docker-compose` | Lab 4 |

```bash
girus lab start docker-fundamentos
xdg-open http://localhost:8000
```

---

## Lab 1 — qemu-img Disk Operations

**Objective:** Master disk image creation, conversion, and inspection (Topic 351)

**Time:** ~25 minutes

### Step 1: Create images

```bash
mkdir -p /tmp/disklab && cd /tmp/disklab

qemu-img create -f raw disk_raw.img 1G
qemu-img create -f qcow2 disk_qcow2.qcow2 1G
```

**Expected output:**
```
Formatting 'disk_raw.img', fmt=raw size=1073741824
Formatting 'disk_qcow2.qcow2', fmt=qcow2 cluster_size=65536 extended_l2=off compression_type=zlib size=1073741824 ...
```

### Step 2: Inspect and compare

```bash
qemu-img info disk_raw.img
qemu-img info disk_qcow2.qcow2
```

**Expected output (`disk_raw.img`):**
```
image: disk_raw.img
file format: raw
virtual size: 1 GiB (1073741824 bytes)
disk size: 1 GiB
```

**Expected output (`disk_qcow2.qcow2`):**
```
image: disk_qcow2.qcow2
file format: qcow2
virtual size: 1 GiB (1073741824 bytes)
disk size: 196 KiB       ← sparse, much smaller on disk
cluster_size: 65536
Format specific information:
    compat: 1.1
```

```bash
ls -lh disk_raw.img disk_qcow2.qcow2
du -sh disk_raw.img disk_qcow2.qcow2
```

**Expected output (`du -sh`):**
```
1.0G    disk_raw.img
196K    disk_qcow2.qcow2    ← qcow2 is sparse
```

### Step 3: Convert and resize

```bash
qemu-img convert -f raw -O qcow2 disk_raw.img converted.qcow2
qemu-img resize converted.qcow2 +2G
qemu-img info converted.qcow2 | grep "virtual size"
```

**Expected output:**
```
virtual size: 3 GiB (3221225472 bytes)
```

### Step 4: Overlay (backing file)

```bash
qemu-img create -f qcow2 -b disk_qcow2.qcow2 overlay.qcow2
qemu-img info overlay.qcow2
```

**Expected output (excerpt):**
```
image: overlay.qcow2
file format: qcow2
virtual size: 1 GiB
backing file: disk_qcow2.qcow2
backing file format: qcow2
```

### Step 5: Internal snapshots

```bash
qemu-img snapshot -c before_change disk_qcow2.qcow2
qemu-img snapshot -l disk_qcow2.qcow2
```

**Expected output:**
```
Snapshot list:
ID        TAG               VM SIZE                DATE       VM CLOCK     ICOUNT
1         before_change         0 B 2026-03-21 10:00:00          0:00:00.000     0
```

```bash
qemu-img snapshot -a before_change disk_qcow2.qcow2   # Revert
qemu-img snapshot -d before_change disk_qcow2.qcow2   # Delete
```

### Validation Checklist

- [ ] `qemu-img info disk_qcow2.qcow2` shows `disk size` much smaller than 1 GiB
- [ ] `converted.qcow2` shows `virtual size: 3 GiB` after resize
- [ ] `overlay.qcow2` shows `backing file: disk_qcow2.qcow2` in info
- [ ] Snapshot created, listed, reverted, and deleted without error

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `qemu-img: command not found` | Not installed | `apt install -y qemu-utils` |
| `Could not open backing file` | Backing file path wrong | Use absolute path or run from same directory |
| `resize: Can't resize an image which has snapshots` | Snapshots exist | Delete snapshots before resize |
| `convert: error while writing` | Disk space full | Use `/tmp` and ensure enough free space |

### Cleanup

```bash
cd && rm -rf /tmp/disklab
```

---

## Lab 2 — Docker Fundamentals

> **Girus Warmup:** Run `girus lab start docker-fundamentos` before this lab.

**Objective:** Core Docker operations (Topic 352)

**Time:** ~20 minutes

### Step 1: Verify Docker

```bash
docker version
docker info | grep -E "Server Version|Operating System|CPUs|Total Memory"
```

**Expected output (`version` excerpt):**
```
Client:
 Version:           27.x.x
Server:
 Engine:
  Version:          27.x.x
```

**Expected output (`info` excerpt):**
```
Server Version: 27.x.x
Operating System: Kali GNU/Linux Rolling
CPUs: 4
Total Memory: 7.7GiB
```

### Step 2: Pull and run containers

```bash
docker pull alpine
docker run --rm alpine echo "Hello from Alpine"
```

**Expected output:**
```
latest: Pulling from library/alpine
...
Status: Downloaded newer image for alpine:latest
Hello from Alpine
```

### Step 3: Named container with port mapping

```bash
docker run -d --name webserver -p 8080:80 nginx
docker ps
```

**Expected output (`docker ps`):**
```
CONTAINER ID   IMAGE   COMMAND                  CREATED        STATUS        PORTS                  NAMES
abc123def456   nginx   "/docker-entrypoint.…"   5 seconds ago  Up 4 seconds  0.0.0.0:8080->80/tcp   webserver
```

```bash
curl -s http://localhost:8080 | grep -o '<title>[^<]*</title>'
```

**Expected output:**
```
<title>Welcome to nginx!</title>
```

### Step 4: Container management commands

```bash
docker logs webserver
docker exec -it webserver /bin/bash -c "nginx -v && exit"
docker stats webserver --no-stream
```

**Expected output (`stats`):**
```
CONTAINER ID   NAME        CPU %   MEM USAGE / LIMIT   MEM %   NET I/O       BLOCK I/O
abc123def456   webserver   0.00%   3.5MiB / 7.7GiB     0.04%   1.2kB / 0B    0B / 0B
```

```bash
docker inspect webserver | python3 -m json.tool | grep -A3 '"IPAddress"'
```

### Step 5: Stop and remove

```bash
docker stop webserver
docker rm webserver
docker ps -a | grep webserver && echo "Still exists" || echo "Removed"
```

**Expected output:**
```
Removed
```

### Validation Checklist

- [ ] `docker version` shows both client and server versions
- [ ] `docker run --rm alpine echo` outputs `Hello from Alpine`
- [ ] `curl http://localhost:8080` returns nginx welcome page
- [ ] `docker stats` shows resource usage for container
- [ ] Container removed cleanly after stop+rm

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `permission denied while trying to connect to the Docker daemon` | Not in docker group | `sudo usermod -aG docker $USER && newgrp docker` |
| `port is already allocated` | Port 8080 in use | Use `-p 8081:80` instead |
| `Unable to find image 'nginx:latest'` | No internet/DNS | Check network or use `docker pull nginx` first |
| Container exits immediately | No foreground process | Add `-d` for detached or use `sleep infinity` |

---

## Lab 3 — Build a Custom Docker Image

> **Girus Warmup:** Run `girus lab start docker-gerenciamento-containers` before this lab.

**Objective:** Write and build Dockerfiles (Topic 352)

**Time:** ~25 minutes

### Step 1: Create app

```bash
mkdir -p /tmp/dockerlab && cd /tmp/dockerlab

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
```

### Step 2: Write Dockerfile

```bash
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
```

### Step 3: Build the image

```bash
docker build -t lpic3-app:1.0 .
```

**Expected output:**
```
[+] Building x.xs (10/10) FINISHED
 => [internal] load build definition from Dockerfile
 => [internal] load metadata for docker.io/library/python:3.11-slim
 => [1/4] FROM docker.io/library/python:3.11-slim
 => [2/4] WORKDIR /app
 => [3/4] COPY app.py .
 => [4/4] RUN useradd -m appuser
 => exporting to image
 => => naming to docker.io/library/lpic3-app:1.0
```

### Step 4: Run and test

```bash
docker run -d --name lpic3 -p 8080:8080 lpic3-app:1.0
sleep 1
curl http://localhost:8080
```

**Expected output:**
```
LPIC-3 Lab Server | Time: 2026-03-21 10:05:32.123456
```

### Step 5: Inspect image layers

```bash
docker history lpic3-app:1.0
```

**Expected output (excerpt):**
```
IMAGE         CREATED       CREATED BY                                SIZE
abc123def456  30 seconds    CMD ["python3" "app.py"]                   0B
<missing>     30 seconds    USER appuser                               0B
<missing>     30 seconds    RUN useradd -m appuser                     5.3MB
<missing>     30 seconds    COPY app.py .                              800B
...
```

### Step 6: Cleanup

```bash
docker stop lpic3
docker rm lpic3
docker rmi lpic3-app:1.0
cd && rm -rf /tmp/dockerlab
```

### Validation Checklist

- [ ] `docker build` completes without errors (exit 0)
- [ ] `curl http://localhost:8080` returns server response with timestamp
- [ ] `docker history lpic3-app:1.0` shows all layers
- [ ] Container runs as non-root user (`docker exec lpic3 whoami` → `appuser`)
- [ ] Image and container cleaned up after lab

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `failed to solve: failed to read dockerfile` | Dockerfile not in build context | Run `docker build` from directory containing Dockerfile |
| `useradd: Permission denied` | Base image too restricted | Use `adduser` or `--no-create-home` flag |
| `Connection refused` on `curl` | Container still starting | Add `sleep 2` before curl |
| Image layer cache stale | Old dependencies | `docker build --no-cache -t ...` |

---

## Lab 4 — Docker Compose Multi-Service App

> **Girus Warmup:** Run `girus lab start docker-compose` before this lab.

**Objective:** Deploy multi-container application (Topic 352)

**Time:** ~25 minutes

### Step 1: Create project structure

```bash
mkdir -p /tmp/composelab && cd /tmp/composelab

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
```

### Step 2: Start and verify

```bash
docker compose up -d
sleep 3
docker compose ps
```

**Expected output:**
```
NAME                SERVICE   STATUS    PORTS
composelab-api-1    api       running   5000/tcp
composelab-web-1    web       running   0.0.0.0:8080->80/tcp
```

```bash
curl http://localhost:8080
```

**Expected output:**
```html
<h1>LPIC-3 Compose Lab</h1>
```

### Step 3: View logs

```bash
docker compose logs web
```

**Expected output (excerpt):**
```
composelab-web-1  | /docker-entrypoint.sh: Configuration complete; ready for start up
composelab-web-1  | 2026/03/21 10:00:00 [notice] 1#1: start worker processes
```

### Step 4: Scale API service

```bash
docker compose up -d --scale api=2
docker compose ps
```

**Expected output:**
```
NAME                SERVICE   STATUS    PORTS
composelab-api-1    api       running
composelab-api-2    api       running
composelab-web-1    web       running   0.0.0.0:8080->80/tcp
```

### Step 5: Cleanup

```bash
docker compose down
cd && rm -rf /tmp/composelab
```

**Expected output:**
```
[+] Running 3/3
 ✔ Container composelab-api-1  Removed
 ✔ Container composelab-web-1  Removed
 ✔ Network composelab_frontend Removed
```

### Validation Checklist

- [ ] `docker compose ps` shows both services `running`
- [ ] `curl http://localhost:8080` returns HTML content
- [ ] `docker compose logs web` shows nginx startup messages
- [ ] Scaling to 2 API instances works
- [ ] `docker compose down` removes all containers and networks

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `service "api" failed to build` | API code missing | Check `./api/server.py` exists |
| `port is already allocated` | Port 8080 in use | Change `ports` to `"8081:80"` |
| `depends_on` not waiting | depends_on only checks start, not health | Use `healthcheck` + `condition: service_healthy` |
| `network not found` | Compose project name mismatch | Use `docker compose down` to clean up old networks |

---

## Lab 5 — Linux Namespaces Demo

**Objective:** Observe namespace isolation (Topic 352)

**Time:** ~15 minutes

### Step 1: UTS namespace (hostname isolation)

```bash
echo "Host hostname: $(hostname)"
unshare --uts /bin/bash -c "hostname isolated-test; hostname"
echo "Host hostname unchanged: $(hostname)"
```

**Expected output:**
```
Host hostname: KALI-LAPTOP
isolated-test
Host hostname unchanged: KALI-LAPTOP
```

### Step 2: PID namespace

```bash
unshare --pid --fork --mount-proc /bin/bash -c "ps aux | head -5"
```

**Expected output:**
```
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.0  0.0  ...   bash
root           2  0.0  0.0  ...   ps aux
```

_PID 1 is bash — new process tree, isolated from host._

### Step 3: Network namespace

```bash
ip netns add testns
ip netns list
ip netns exec testns ip link list
ip netns exec testns ip addr
ip netns delete testns
```

**Expected output (`ip link list` inside namespace):**
```
1: lo: <LOOPBACK> mtu 65536 qdisc noop state DOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
```

_Only loopback exists — completely isolated network._

### Step 4: Mount namespace

```bash
mkdir -p /tmp/testmount
unshare --mount /bin/bash -c "
  mount tmpfs /tmp/testmount -t tmpfs;
  mount | grep testmount;
  echo 'mount visible inside namespace'
"
mount | grep testmount && echo "VISIBLE ON HOST" || echo "NOT visible on host (correct)"
```

**Expected output:**
```
tmpfs on /tmp/testmount type tmpfs (rw,relatime)
mount visible inside namespace
NOT visible on host (correct)
```

### Validation Checklist

- [ ] Hostname inside UTS namespace differs from host
- [ ] PID 1 inside PID namespace is bash (not systemd)
- [ ] Network namespace has only loopback interface
- [ ] Mount inside mount namespace is invisible to host

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `unshare: operation not permitted` | Unprivileged user restrictions | Run as root or enable `kernel.unprivileged_userns_clone=1` |
| `mount: /proc: permission denied` | Missing `--mount-proc` | Add `--mount-proc` to PID namespace command |
| Namespace still listed after delete | Open handles | Check `ip netns exec testns ip link delete` first |

---

## Lab 6 — Vagrant Lab (Requires VirtualBox or libvirt)

**Objective:** Create and manage VMs with Vagrant (Topic 353)

**Time:** ~30 minutes

### Step 1: Install and setup

```bash
apt install -y vagrant
mkdir -p /tmp/vagrantlab && cd /tmp/vagrantlab
```

### Step 2: Create Vagrantfile

```bash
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
```

### Step 3: Start the VM

```bash
vagrant up
```

**Expected output (excerpt):**
```
Bringing machine 'default' up with 'virtualbox' provider...
==> default: Importing base box 'debian/bullseye64'...
==> default: Booting VM...
==> default: Machine booted and ready!
==> default: Configuring and enabling network interfaces...
==> default: Running provisioner: shell...
    default: Installing nginx...
```

### Step 4: Verify and manage

```bash
vagrant status
vagrant ssh -c "nginx -v"
vagrant snapshot save initial
vagrant halt
```

**Expected output (`vagrant status`):**
```
Current machine states:
default                   running (virtualbox)
```

### Step 5: Cleanup

```bash
vagrant destroy -f
cd && rm -rf /tmp/vagrantlab
```

### Validation Checklist

- [ ] `vagrant up` completes without errors
- [ ] `vagrant ssh -c "nginx -v"` shows nginx version
- [ ] `provision_done.txt` exists in project directory
- [ ] Snapshot `initial` created successfully
- [ ] VM destroyed cleanly with `vagrant destroy -f`

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `VBoxManage: error` | VirtualBox kernel module not loaded | `sudo modprobe vboxdrv` |
| `Box 'debian/bullseye64' not found` | First-time download, slow | Wait for box download |
| SSH timeout | VM networking issue | Check VirtualBox host-only adapter settings |
| `vagrant: command not found` | Not installed | `apt install vagrant` |

---

## Lab 7 — cloud-init NoCloud Testing

**Objective:** Test cloud-init user-data locally (Topic 353)

**Time:** ~20 minutes

### Step 1: Install tools

```bash
apt install -y cloud-image-utils
mkdir -p /tmp/cloudinit && cd /tmp/cloudinit
```

### Step 2: Create user-data

```bash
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

cat > meta-data << 'EOF'
instance-id: lab-instance-001
local-hostname: my-cloud-instance
EOF
```

### Step 3: Validate and create seed ISO

```bash
cloud-init schema --config-file user-data && echo "Valid!" || echo "Invalid!"
```

**Expected output:**
```
Valid!
```

```bash
cloud-localds seed.iso user-data meta-data
ls -lh seed.iso
```

**Expected output:**
```
-rw-r--r-- 1 root root 372K Mar 21 10:00 seed.iso
```

### Step 4: Instructions for use

```bash
echo "seed.iso created. Attach as second disk to a cloud image VM."
echo "Example:"
echo "  qemu-system-x86_64 -enable-kvm -hda ubuntu-cloud.qcow2 -hdb seed.iso -m 1024 -nographic"

cd && rm -rf /tmp/cloudinit
```

### Validation Checklist

- [ ] `cloud-init schema` returns `Valid!`
- [ ] `seed.iso` created with non-zero size
- [ ] `user-data` contains `#cloud-config` header (required first line)
- [ ] `meta-data` has `instance-id` and `local-hostname`

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `cloud-init schema: schema validation` error | YAML syntax error | Check indentation (2 spaces, no tabs) |
| `cloud-localds: command not found` | Package not installed | `apt install cloud-image-utils` |
| `#cloud-config` not first line | Editor added blank line | Ensure `#cloud-config` is exactly line 1 |
| `genisoimage: not found` | Missing dependency | `apt install genisoimage` |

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
