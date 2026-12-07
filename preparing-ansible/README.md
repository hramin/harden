# Linux Server Hardening & Preparation (`preparing-ansible`)

[نسخه فارسی](README.fa.md)

Lean, idempotent Ansible playbook for hardening and preparing **Ubuntu 22.04 / 24.04 / 26.04 LTS** and **Rocky / Oracle Linux 8 & 9** hosts without breaking Docker or Kubernetes networking.

---

## 1. Default Setup & Target Prerequisites

- **Out-of-the-box defaults:** `target_os: ubuntu_22.04`, `workload_profile: docker`, `remote_user: irisa`, `become: true`.
- **Target prerequisite:** User `irisa` must exist on the target host with `sudo` privileges (preflight aborts before SSH changes if `irisa` is missing).
- **SSH lockdown policy:** `PermitRootLogin no`, `AllowUsers irisa`, `AllowGroups irisa root`, `MaxSessions 10`, and first-match precedence over cloud-init drop-ins. No SSH keys or credentials are stored in this repository.

---

## 2. Switching OS, Workload Profile & Key-Only SSH

Set these in `inventories/group_vars/all/preparing.yaml` (or per host/group in `inventories/host.yaml`):

- **`target_os`** (validated against host OS family in preflight):
  `ubuntu_22.04` (default) | `ubuntu_24.04` | `ubuntu_26.04` | `rocky_8` | `rocky_9` | `oracle_8` | `oracle_9` | `auto`
- **`workload_profile`**:
  - `docker` *(default)*: `overlay`/`br_netfilter`, `ip_forward=1`, `rp_filter=2`, `inotify`/`vm.max_map_count`, high `nofile`/`nproc`, non-destructive `DOCKER-USER` firewall, optional `/etc/docker/daemon.json` merge (`docker_configure_daemon: true`).
  - `kubernetes`: pre-Kubespray prep (`overlay`, `br_netfilter`, bridge sysctls, `swapoff`), CIDR-scoped control-plane/kubelet/CNI ports, configurable NodePorts.
  - `base`: general-purpose hardened server (`ip_forward=0`, `rp_filter=1`, `/proc` `hidepid=2`, `/tmp` `noexec`).
- **`ssh_key_only_auth`**:
  - `false` *(default)* keeps password authentication enabled for `irisa` on initial runs.
  - Flip to `true` after confirming SSH key login for `irisa` (preflight verifies a non-empty `~irisa/.ssh/authorized_keys` before enforcing `PasswordAuthentication no` and `KbdInteractiveAuthentication no`).

---

## 3. Inventory, Allowed Ports & Trusted IPs/CIDRs

Edit `inventories/host.yaml` for a single host (`docker-01`) or uncomment the grouped batch example (`docker_hosts` / `k8s_cluster`).

Configure firewall exceptions in `inventories/group_vars/all/preparing.yaml` (SSH and loopback are always preserved; `nat`, `FORWARD`, `DOCKER*`, `KUBE-*`, and `CNI-*` chains are never flushed):

```yaml
iptables:
  trusted_ips: ["192.0.2.50"]
  trusted_cidrs: ["10.0.0.0/24"]
  allowed_ports:
    - 80
    - "8000:8010/tcp"                                    # Quote ranges in YAML
    - { port: 8080, proto: tcp, source: "10.0.0.0/24" }  # Per-port source restriction

# Kubernetes profile only:
k8s_nodeport_enabled: true
k8s_nodeport_range: "30000:32767"
k8s_nodeport_ports: []                                   # Optional custom ports/sub-ranges
```

---

## 4. Isolated Control-Node Execution via Docker

Run the playbook from any operator machine without installing Ansible locally. From inside `preparing-ansible/`:

**Start an isolated control container** (choose SSH key mount *or* `ssh-agent` forwarding):

```bash
# Option A: Mount operator SSH keys read-only (zero keys stored in repo)
docker run --rm -it \
  -v "$(pwd)":/work -w /work \
  -v "$HOME/.ssh":/root/.ssh:ro \
  python:3.12-slim bash

# Option B: Forward local ssh-agent instead of mounting key files
docker run --rm -it \
  -v "$(pwd)":/work -w /work \
  -v "$SSH_AUTH_SOCK":/ssh-agent -e SSH_AUTH_SOCK=/ssh-agent \
  python:3.12-slim bash
```

**Prepare minimal dependencies inside the container:**

```bash
apt-get update && apt-get install -y --no-install-recommends openssh-client sshpass \
  && pip install --no-cache-dir ansible-core \
  && ansible-galaxy collection install ansible.posix community.general
```

**Run verification and playbook commands:**

```bash
# Syntax check
ansible-playbook -i inventories/host.yaml --syntax-check preparing.yaml

# Dry-run with diff
ansible-playbook -i inventories/host.yaml --check --diff preparing.yaml

# Execute with SSH key / ssh-agent
ansible-playbook -i inventories/host.yaml preparing.yaml

# Initial execution with 'irisa' password + sudo password (while ssh_key_only_auth: false)
ansible-playbook -i inventories/host.yaml -k -K preparing.yaml
```
