# LXC Command Reference

## Container Lifecycle

```bash
lxc-create -n <name> -t download -- -d ubuntu -r focal -a amd64
lxc-create -n <name> -t ubuntu

lxc-start -n <name>
lxc-start -n <name> -F                 # Foreground
lxc-stop -n <name>
lxc-stop -n <name> -k                  # Kill
lxc-restart -n <name>

lxc-ls
lxc-ls --fancy
lxc-info -n <name>
lxc-ps --lxcpath /var/lib/lxc          # Processes

lxc-attach -n <name>                   # Open shell
lxc-attach -n <name> -- command        # Run specific command

lxc-destroy -n <name>                  # Delete
lxc-copy -n source -N destination      # Clone
```

## Snapshots

```bash
lxc-snapshot -n <name>                 # Create
lxc-snapshot -n <name> -L             # List
lxc-snapshot -n <name> -r snap0       # Restore
lxc-snapshot -n <name> -d snap0       # Delete
```

## Key Paths

```
/var/lib/lxc/<name>/          ← Container root
/var/lib/lxc/<name>/config    ← Configuration
/var/lib/lxc/<name>/rootfs/   ← Filesystem
/etc/lxc/default.conf         ← Global defaults
```

## Configuration Options (config file)

```
lxc.uts.name = mycontainer             # Hostname
lxc.rootfs.path = dir:/var/lib/lxc/mycontainer/rootfs

# Networking
lxc.net.0.type = veth
lxc.net.0.link = lxcbr0
lxc.net.0.flags = up
lxc.net.0.ipv4.address = 10.0.3.50/24
lxc.net.0.ipv4.gateway = 10.0.3.1

# cgroups limits
lxc.cgroup2.memory.max = 536870912    # 512 MB
lxc.cgroup2.cpu.max = 50000 100000   # 50% CPU

# Capabilities
lxc.cap.drop = sys_admin

# Mount bind
lxc.mount.entry = /host/path /var/lib/lxc/mycontainer/rootfs/mountpoint none bind 0 0
```

## Diagnostics

```bash
lxc-checkconfig                        # Verify kernel support
lxc-info -n <name>
lxc-monitor -n <name>                  # Watch state changes
```
