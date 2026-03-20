# Topic 353 — VM Deployment & Provisioning

## Overview

This topic covers automated VM provisioning and configuration. Key tools: cloud-init (weight:3), Vagrant (weight:3), and awareness of Packer, Terraform, and OpenStack.

---

## 353.1 — cloud-init

cloud-init is the industry-standard multi-distribution package for cross-platform cloud instance initialization.

### How cloud-init Works

```
Boot → cloud-init reads metadata from datasource
     → applies user-data configuration
     → first-boot: installs packages, creates users, runs commands
     → subsequent boots: respects already-applied config
```

### Datasources

| Datasource | Provider |
|-----------|---------|
| EC2 | AWS |
| OpenStack | OpenStack |
| GCE | Google Cloud |
| Azure | Microsoft Azure |
| NoCloud | Local testing (ISO or files) |
| ConfigDrive | OpenStack alternate |

### user-data Formats

```yaml
#cloud-config                    ← This header is required (MIME type detection)

# Create users
users:
  - name: alice
    sudo: ALL=(ALL) NOPASSWD:ALL
    groups: sudo
    shell: /bin/bash
    ssh_authorized_keys:
      - ssh-rsa AAAA...

# Update + install packages
package_update: true
package_upgrade: true
packages:
  - nginx
  - git
  - htop

# Write files
write_files:
  - path: /etc/nginx/conf.d/myapp.conf
    content: |
      server {
        listen 80;
        server_name example.com;
        root /var/www/html;
      }
    owner: root:root
    permissions: '0644'

# Run commands (once, at first boot)
runcmd:
  - systemctl enable nginx
  - systemctl start nginx
  - echo "Provisioned $(date)" >> /var/log/cloud-init-custom.log

# Set hostname
hostname: myserver

# Configure SSH
ssh_pwauth: false
disable_root: true

# Timezone
timezone: America/Sao_Paulo

# Final message
final_message: "cloud-init complete after $UPTIME seconds"
```

### NoCloud Datasource (Local Testing)

```bash
# Create user-data file
cat > user-data.yaml << 'EOF'
#cloud-config
hostname: myvm
users:
  - name: admin
    sudo: ALL=(ALL) NOPASSWD:ALL
    shell: /bin/bash
packages:
  - nginx
EOF

# Create meta-data file
cat > meta-data.yaml << 'EOF'
instance-id: myinstance001
local-hostname: myvm
EOF

# Create NoCloud ISO (for passing to QEMU/KVM)
apt install cloud-image-utils
cloud-localds seed.iso user-data.yaml meta-data.yaml

# Use with QEMU (attach as second disk)
qemu-system-x86_64 -enable-kvm \
  -hda ubuntu-cloud.qcow2 \
  -hdb seed.iso \
  -m 1024 -nographic
```

### cloud-init Commands

```bash
# Run cloud-init (for testing — use with caution on running systems)
cloud-init init

# Show cloud-init status
cloud-init status
cloud-init status --wait       # Block until complete

# Show collected instance data
cloud-init query --all
cloud-init query userdata
cloud-init query v1.local_hostname

# Clear cloud-init state (re-run on next boot)
cloud-init clean
cloud-init clean --logs

# Validate user-data syntax
cloud-init schema --config-file user-data.yaml

# Show logs
cat /var/log/cloud-init.log
cat /var/log/cloud-init-output.log
```

---

## 353.2 — Vagrant

Vagrant provides a declarative workflow for creating and managing virtual machine environments.

### Architecture

```
Vagrantfile → Vagrant CLI → Provider (VirtualBox/KVM/libvirt) → VM
                         → Provisioner (shell/ansible/puppet)  → Config
```

### Providers

| Provider | Notes |
|---------|-------|
| VirtualBox | Default; free; cross-platform |
| libvirt | Recommended for Linux/KVM |
| VMware | Paid plugin |
| Docker | Uses Docker containers as "VMs" |
| Hyper-V | Windows |

### Vagrantfile

```ruby
# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|

  # Base box
  config.vm.box = "debian/bullseye64"

  # Network
  config.vm.network "forwarded_port", guest: 80, host: 8080
  config.vm.network "private_network", ip: "192.168.56.10"
  config.vm.network "public_network"   # Bridged

  # Shared folder
  config.vm.synced_folder "./data", "/vagrant/data"

  # Hostname
  config.vm.hostname = "myserver"

  # Provider-specific settings
  config.vm.provider "virtualbox" do |vb|
    vb.name = "myserver"
    vb.memory = 2048
    vb.cpus = 2
  end

  # libvirt provider
  config.vm.provider "libvirt" do |lv|
    lv.memory = 2048
    lv.cpus = 2
    lv.driver = "kvm"
  end

  # Shell provisioner
  config.vm.provision "shell", inline: <<-SHELL
    apt-get update
    apt-get install -y nginx
    systemctl enable nginx
    systemctl start nginx
  SHELL

  # Shell provisioner from file
  config.vm.provision "shell", path: "bootstrap.sh"

  # Ansible provisioner
  config.vm.provision "ansible" do |ansible|
    ansible.playbook = "playbook.yml"
  end

end
```

### Multi-Machine Vagrantfile

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/focal64"

  config.vm.define "web" do |web|
    web.vm.hostname = "web"
    web.vm.network "private_network", ip: "192.168.56.10"
    web.vm.provision "shell", inline: "apt-get install -y nginx"
  end

  config.vm.define "db" do |db|
    db.vm.hostname = "db"
    db.vm.network "private_network", ip: "192.168.56.11"
    db.vm.provision "shell", inline: "apt-get install -y postgresql"
  end
end
```

### Vagrant Commands

```bash
vagrant init ubuntu/focal64           # Create Vagrantfile with given box
vagrant up                            # Create + start VM
vagrant up --provider=libvirt         # Specify provider
vagrant halt                          # Stop VM (graceful)
vagrant destroy                       # Stop and delete VM
vagrant destroy -f                    # Force destroy without prompt

vagrant status                        # VM status
vagrant global-status                 # All VMs across all Vagrantfiles

vagrant ssh                           # SSH into VM
vagrant ssh web                       # SSH into named VM (multi-machine)

vagrant reload                        # Halt + start (re-reads Vagrantfile)
vagrant reload --provision            # Reload and re-run provisioners

vagrant provision                     # Re-run provisioners on running VM

vagrant snapshot save mysnap          # Create snapshot
vagrant snapshot restore mysnap       # Restore snapshot
vagrant snapshot list                 # List snapshots
vagrant snapshot delete mysnap        # Delete snapshot

# Box management
vagrant box add ubuntu/focal64
vagrant box list
vagrant box update
vagrant box remove ubuntu/focal64

# Package running VM as new box
vagrant package --output mybox.box
vagrant box add mybox mybox.box
```

---

## 353.3 — Packer

Packer automates the creation of machine images for multiple platforms from a single template.

### Packer Template (HCL2 format)

```hcl
# ubuntu.pkr.hcl

packer {
  required_plugins {
    qemu = {
      version = ">= 1.0.0"
      source  = "github.com/hashicorp/qemu"
    }
  }
}

variable "version" {
  type    = string
  default = "1.0"
}

source "qemu" "ubuntu" {
  iso_url      = "https://releases.ubuntu.com/22.04/ubuntu-22.04-live-server-amd64.iso"
  iso_checksum = "sha256:..."

  disk_size        = "10240"
  memory           = 2048
  cpus             = 2
  format           = "qcow2"
  output_directory = "output-ubuntu"
  vm_name          = "ubuntu-${var.version}.qcow2"

  http_directory = "http"          # Serve preseed/autoinstall files
  boot_command   = [
    "<enter><wait>",
    "..."
  ]

  ssh_username    = "ubuntu"
  ssh_password    = "ubuntu"
  ssh_timeout     = "30m"

  headless = true
}

build {
  name    = "ubuntu-build"
  sources = ["source.qemu.ubuntu"]

  provisioner "shell" {
    inline = [
      "sudo apt-get update",
      "sudo apt-get install -y nginx",
      "sudo systemctl enable nginx"
    ]
  }

  provisioner "ansible" {
    playbook_file = "provision.yml"
  }

  post-processor "compress" {
    output = "ubuntu-${var.version}.qcow2.gz"
  }
}
```

```bash
# Packer commands
packer init ubuntu.pkr.hcl      # Download required plugins
packer validate ubuntu.pkr.hcl  # Validate template syntax
packer build ubuntu.pkr.hcl     # Build image
packer build -var "version=2.0" ubuntu.pkr.hcl
```

---

## 353.4 — OpenStack & Terraform (Awareness Level)

### OpenStack Key Services

| Service | Codename | Function |
|---------|----------|---------|
| Compute | Nova | VM lifecycle management |
| Networking | Neutron | Virtual networking |
| Image | Glance | VM image store |
| Storage | Cinder | Block storage |
| Object Storage | Swift | S3-like object storage |
| Identity | Keystone | Authentication/authorization |
| Dashboard | Horizon | Web UI |

### Terraform (Infrastructure as Code)

```hcl
# Example: Provision a VM via libvirt provider
provider "libvirt" {
  uri = "qemu:///system"
}

resource "libvirt_volume" "myvm_disk" {
  name   = "myvm.qcow2"
  pool   = "default"
  source = "https://cloud.debian.org/images/cloud/bullseye/latest/debian-11-genericcloud-amd64.qcow2"
  format = "qcow2"
}

resource "libvirt_domain" "myvm" {
  name   = "myvm"
  memory = "1024"
  vcpu   = 1

  disk {
    volume_id = libvirt_volume.myvm_disk.id
  }

  network_interface {
    network_name = "default"
  }

  cloudinit = libvirt_cloudinit_disk.commoninit.id
}
```

```bash
terraform init        # Initialize + download providers
terraform plan        # Show what will change
terraform apply       # Apply changes
terraform destroy     # Destroy all managed resources
```

---

## Practice Questions

1. Which `cloud-init` user-data header tells cloud-init to interpret the file as YAML cloud-config?
   > `#cloud-config` (must be the first line)

2. What Vagrant command re-runs provisioners on an already-running VM without restarting it?
   > `vagrant provision`

3. In Packer, what is the purpose of a `post-processor`?
   > Post-processors run after the build completes to transform or upload the artifact (e.g., compress it, push to a registry, create a Vagrant box)

4. Which cloud-init datasource is used for local testing without a cloud provider?
   > `NoCloud`

5. A Vagrantfile has `config.vm.network "forwarded_port", guest: 80, host: 8080`. What does this do?
   > Forwards port 8080 on the host to port 80 in the guest VM, allowing access via `http://localhost:8080`
