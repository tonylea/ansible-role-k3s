# ansible-role-k3s

Installs a pinned k3s server or agent on Debian trixie and Raspberry Pi OS, with its config and firewall rules.

## What it does

- Loads `overlay` and `br_netfilter`, and turns on forwarding and iptables filtering of bridged traffic.
- On a Raspberry Pi, appends `cgroup_memory=1 cgroup_enable=memory` to `/boot/firmware/cmdline.txt`, since Pi OS's firmware turns the memory cgroup off.
  Reboots only if the memory cgroup is still off.
- Opens the firewall with ufw: the Kubernetes API (servers only) from `k3s_api_sources`; the kubelet, flannel's VXLAN, MetalLB's memberlist, node-exporter's metrics (9100) and MetalLB's speaker metrics (9120) from `k3s_node_sources`; traffic routed to and from the pod and service ranges; and pods reaching the node they run on.
- With `k3s_data_device` set, mounts that ext4 device at `/var/lib/rancher` before k3s is installed, so k3s's data stays off the boot disk.
  `/var/lib/kubelet` and `/var/log/pods` are bind mounts of directories on the device, set `rshared` so mounts made under `/var/lib/kubelet`, such as Longhorn's, reach the kubelet.
  The mounts have `nofail`, so a missing device doesn't stop the node booting, and k3s's unit requires all three paths, so k3s never starts on an empty directory of the boot disk.
  The role doesn't format the device: it must already hold an ext4 filesystem, or the mount fails.
  It refuses a node where k3s is already installed and `/var/lib/rancher` isn't already a mount, so it never hides the node's existing k3s state.
- Installs the pinned k3s version with the install script from that version's tag.
- Writes every setting to `/etc/rancher/k3s/config.yaml`, readable by root only, and restarts k3s when it changes.
  Other roles add drop-ins under `config.yaml.d/`.
- Writes `k3s_node_labels` to a `node-label+` drop-in, `config.yaml.d/node-labels.yaml`, before k3s is installed, since k3s only applies node labels when a node first joins.
  `node-label+` adds to labels set by other drop-ins instead of replacing them.
  - Servers turn off the bundled Traefik, ServiceLB and local-path storage, encrypt secrets, and add the server's name, address and `k3s_tls_san_extra` to the API certificate.
  - Servers are tainted `node-role.kubernetes.io/control-plane:NoSchedule`, so only workloads that tolerate it run there. k3s applies the taint when the server first joins.
  - Agents read the join token from the server over SSH without logging it, and the server labels each agent `node-role.kubernetes.io/worker`, so `kubectl get nodes` shows its role.

## Variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `k3s_version` | `v1.37.2+k3s1` | k3s release to install |
| `k3s_role` | none, required | `server` or `agent` |
| `k3s_server` | none, required for agents | The server's inventory hostname |
| `k3s_api_sources` | none, required for servers | Addresses allowed to reach the Kubernetes API |
| `k3s_node_sources` | none, required | The cluster's node addresses |
| `k3s_node_labels` | `[]` | Labels the node registers with, as `key=value` |
| `k3s_tls_san_extra` | `[]` | Other names for the API certificate, such as a DNS alias |
| `k3s_data_device` | `""` | An ext4 device, such as `/dev/disk/by-partlabel/k3s`, to mount at `/var/lib/rancher`; empty leaves k3s's data on the boot disk |
| `k3s_cluster_cidr` | `10.42.0.0/16` | Pod range |
| `k3s_service_cidr` | `10.43.0.0/16` | Service range |
| `k3s_cluster_dns` | `10.43.0.10` | Cluster DNS address, inside the service range |
| `k3s_kube_reserved` | `cpu=250m,memory=512Mi` | Kept back from pods for Kubernetes |
| `k3s_system_reserved` | `cpu=250m,memory=512Mi` | Kept back from pods for the OS |

## Requirements

ufw installed, and the `ansible.posix` and `community.general` collections from `requirements.yml`.

## Example

```yaml
- name: k3s
  hosts: k3s_cluster
  become: true
  roles:
    - role: tonylea.k3s
```

With `k3s_role`, `k3s_server`, `k3s_api_sources` and `k3s_node_sources` set in the inventory.

## Testing

Before it converges, Molecule dry-runs the role (`--check`) on the fresh containers, a brand-new server and agent, and the dry run must complete.
Every run, dry or real, first refreshes apt's package lists, since a fresh host has none; in a dry run, that refresh is the one change the role makes.
Molecule starts a server and an agent in systemd containers, installs k3s on both, with the agent's data on an ext4 loop device, and checks both nodes go `Ready`, along with the kernel command line, settings, the server's taint, the worker label, the agent's own label, the API certificate's names and the firewall rules.
On the agent it checks the data device is mounted at `/var/lib/rancher`, the bind mounts are on it and `shared` so mounts made under `/var/lib/kubelet` reach the kubelet, the filesystem table entries have `nofail`, and the k3s unit requires all three mounts.
The server has none of these.
A third container holds an existing k3s install and a marker file in `/var/lib/rancher`, and the test runs the data device tasks against it twice: with `/var/lib/rancher` a directory on the boot disk, and, naming the data device by a symlink like the real inventory does, with it mounted from another device.
Both runs must refuse with the role's message, leave the marker visible, leave `/var/lib/rancher` as it was, and add nothing to the filesystem table.
The agent is given its data device by that kind of symlink too, so running the role again on it, with its own device already mounted, passes the same check.

## Licence

MIT
