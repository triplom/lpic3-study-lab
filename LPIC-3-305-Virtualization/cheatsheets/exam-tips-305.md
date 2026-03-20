# LPIC-3 305 Virtualization — Exam Tips

## Topic Weights (Focus Most Time Here)

| Weight | Topic |
|--------|-------|
| **9** | Docker (352.3) |
| **9** | KVM/libvirt/virsh (351.4) |
| **7** | Namespaces & cgroups concepts (352.1) |
| **6** | LXC (352.2) |
| **3** | cloud-init (353.1) |
| **3** | Vagrant (353.2) |

---

## Topic 351 — Virtualization Tips

- KVM is **Type 1** (bare-metal) even though it runs on Linux — it IS the hypervisor as a kernel module
- Check hardware virt support: `egrep -c '(vmx|svm)' /proc/cpuinfo` — `vmx`=Intel, `svm`=AMD
- `virsh shutdown` → ACPI signal (graceful); `virsh destroy` → immediate kill (no graceful)
- `virsh undefine` removes the XML definition but **does NOT delete disk images**
- `virsh dumpxml` to export; `virsh define` to import VM definition
- `qcow2` supports: snapshots, thin provisioning, encryption, compression; `raw` does not
- `--live` flag = change on running VM; `--config` = persist to XML; use **both** to do both

## Topic 352 — Container Tips

- Namespace types to memorize: **PID, NET, MNT, UTS, IPC, USER, CGROUP** (TIME is newer)
- UTS = hostname/domain isolation (people often confuse this)
- `docker stop` sends **SIGTERM** then **SIGKILL** after timeout (default 10s)
- `docker kill` sends **SIGKILL** immediately
- `ENTRYPOINT` is the fixed executable; `CMD` provides default args — CMD **can** be overridden at `docker run`; ENTRYPOINT typically cannot (unless `--entrypoint` flag)
- `COPY` vs `ADD`: prefer `COPY` for local files; `ADD` is needed for tarballs/URLs
- `docker run -v /host:/container` = bind mount (host path controls); `-v name:/container` = named volume (Docker controls)
- Named volumes stored at `/var/lib/docker/volumes/<name>/_data`
- Network drivers: **bridge** (default, isolated), **host** (shares host stack), **overlay** (multi-host/Swarm), **none** (no network), **macvlan** (own MAC on host net)

## Topic 353 — Provisioning Tips

- cloud-init user-data MUST start with `#cloud-config` (first line, exactly)
- `cloud-init clean` wipes state so it re-runs on next boot (useful for testing)
- `cloud-init status --wait` blocks until cloud-init completes
- Vagrant: `vagrant up` = create + start; `vagrant reload` = halt + start + re-read Vagrantfile
- `vagrant provision` re-runs provisioners without restarting the VM
- Vagrant `synced_folder` default: `.` on host → `/vagrant` in guest

---

## Fill-in-the-Blank Traps

| Correct | Common Wrong |
|---------|-------------|
| `virsh dumpxml` | `virsh exportxml` |
| `virsh snapshot-create-as` | `virsh snapshot-create` (this works too but less common) |
| `qemu-img convert -f <src_fmt> -O <dst_fmt>` | forgetting `-f` or `-O` |
| `docker compose up -d` | `docker-compose up -d` (old syntax; both may be tested) |
| `lxc-create -n name -t template` | `lxc-new` |
| `cloud-init clean` | `cloud-init reset` |
| `vagrant provision` | `vagrant re-provision` |

---

## Exam Strategy

- Know `virsh` commands cold — they appear frequently
- Understand Docker networking drivers and when to use each
- Know the difference between volumes and bind mounts
- Linux namespaces: know all 7 types and what each isolates
- cloud-init and Vagrant are lower weight — know concepts and key commands
- Packer/OpenStack/Terraform = awareness only; don't over-study
