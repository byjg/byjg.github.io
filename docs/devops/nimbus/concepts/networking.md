---
sidebar_position: 2
sidebar_label: "Networking"
title: "Networking & IP Interaction Map"
---

# Networking & IP Interaction Map

This document maps every place in the system where an IP address is chosen for network communication.

## Design Principle

All inter-node traffic flows through the **WireGuard overlay network** ([`wireguard_subnet`](../reference/configuration.md#the-nodes-subnet), `10.106.103.0/24` in the examples here). This means Docker Swarm gossip/Raft, K3s API/kubelet, NFS mounts, and S3 endpoints are all encrypted in transit via WireGuard tunnels — never sent in the clear over public IPs.

Public IPs are only used where traffic **must** originate or terminate outside the WireGuard network: the WireGuard UDP endpoints themselves, the install's DNS zone for devices on the LAN, Cloudflare records, and agent registration.

```
Developer machine (not on WireGuard)
    |
    |  DNS query -> the zone, on the control plane's LAN address
    |  HTTP :80  -> EasyHAProxy (binds 0.0.0.0)
    |
    v
+-------------- Node A (public: 10.108.0.3, overlay: 10.106.103.1) ------------+
|  WireGuard wg-nimbus <---- UDP endpoint = PUBLIC IP                           |
|       |                                                                       |
|       | overlay tunnel                                                        |
|       v                                                                       |
|  Docker Swarm / K3s / NFS ---- all traffic on OVERLAY IPs ------------>       |
+----------------------------------------------------------------------+--------+
                                                                       |
                                                           WireGuard tunnel
                                                           (encrypted UDP)
                                                                       |
+-------------- Node B (public: 10.108.0.4, overlay: 10.106.103.2) ----+--------+
|  WireGuard wg-nimbus <---- UDP endpoint = PUBLIC IP                           |
|       |                                                                       |
|       | overlay tunnel                                                        |
|       v                                                                       |
|  Docker Swarm / K3s / NFS ---- all traffic on OVERLAY IPs                     |
+-------------------------------------------------------------------------------+
```

## Legend

- **PUBLIC** = `node.IPAddress` (e.g., `10.108.0.4`) — the node's real/public IP
- **OVERLAY** = `nodeOverlayIP()` / `node.WireGuardIP` (e.g., `10.106.103.1`) — WireGuard tunnel IP

---

## WireGuard Layer

| Where | IP Used | Who Connects | Notes |
|---|---|---|---|
| WireGuard peer `Endpoint` | **PUBLIC** | Other nodes' WG clients (external UDP) | Must be routable from the internet |
| WireGuard peer `AllowedIP` | **OVERLAY** | Internal tunnel routing | IP range accessible through the tunnel |
| WireGuard config `Address` | **OVERLAY** | Node's own interface | Assigned overlay IP |

People's devices can join as **access peers** of the control-plane node only, with addresses from `client_subnet` (by default the `/24` after `wireguard_subnet`, inside the same `/16`) and no `Endpoint` on the control plane's side: see [WireGuard access for operators](../guides/wireguard-access).

## Docker Swarm

All Docker Swarm communication (gossip protocol, Raft consensus, service mesh, overlay networking) travels over the **WireGuard overlay**. The swarm is initialized with `--advertise-addr` set to the overlay IP, so all inter-node swarm traffic is encrypted via WireGuard.

| Where | IP Used | Who Connects | Notes |
|---|---|---|---|
| `swarm init --advertise-addr` | **OVERLAY** | Swarm nodes (gossip, Raft on :2377) | All swarm mesh traffic uses this address |
| `swarm join` manager IP | **OVERLAY** | Worker nodes joining swarm | `docker swarm join overlay:2377` |
| Services' DNS | **OVERLAY** (the control plane's) | The service's tasks, through Docker's own DNS | See [The install's DNS zone](#the-installs-dns-zone) |
| `deploy_lb` response IP | **PUBLIC** | External host/developer machine | Host is NOT on WireGuard, needs public IP |

### Docker Swarm — Exposed Ports

Published ports (`-p`) bind on `0.0.0.0` (all interfaces), so they are reachable via both public and overlay IPs.

| Where | Port | Who Connects | Notes |
|---|---|---|---|
| EasyHAProxy `-p 80:80` | `0.0.0.0:80` | External clients via public IP | HTTP load balancer |
| EasyHAProxy `-p 443:443` | `0.0.0.0:443` | External clients via public IP | HTTPS load balancer |

## Kubernetes (K3s)

All K3s inter-node communication (kubelet, etcd, agent join, and the traffic between pods of different nodes) travels over the **WireGuard overlay**. `--node-ip` and `--server` are set to overlay IPs, and `/etc/rancher/k3s/config.yaml.d/nimbus.yaml` sets `flannel-iface: wg-nimbus`: without it, flannel sends the pods' VXLAN traffic over the card of the default route, unencrypted. A systemd override (`k3s.service.d/nimbus-wireguard.conf`, `k3s-agent.service.d/nimbus-wireguard.conf`) starts K3s after `wg-quick@wg-nimbus`.

Clusters created by earlier versions sent pod traffic between nodes over the LAN. The first start of an updated agent writes these files and restarts K3s on its node: the node is ready again within about 15 seconds, and running pods keep working.

The **kubeconfig endpoint** (what `kubectl` connects to) is configurable via `kubeconfig_endpoint` in `api.yaml`:
- `"public"` (default) — node's public IP, works from any machine
- `"overlay"` — WireGuard IP, only works from other nodes
- `"<ip>"` — a specific IP or hostname (e.g., a load balancer)

The K3s TLS certificate includes the overlay IP and the kubeconfig endpoint IP the cluster was created with, via `--tls-san`, so the cert is valid for both internal and external access. When the endpoint changes later, the kubeconfig has the new address and checks the certificate against the overlay IP (`tls-server-name`), so K3s needs no restart.

The **API key JSON** (`nimbus configure --from`) also has an address for use outside the overlay: the control plane's node IP, or its overlay IP when the node IP is empty or a loopback address. The API certificate covers both.

| Where | IP Used | Who Connects | Notes |
|---|---|---|---|
| `k3s server --node-ip` | **OVERLAY** | Workers (inter-node) | K3s listens on overlay for cluster traffic |
| `k3s server --tls-san` | **OVERLAY + KUBECONFIG** | Both | Cert valid for both IPs |
| `k3s agent --server` URL | **OVERLAY** | Worker to control plane | `https://overlay:6443` |
| `k3s agent --node-ip` | **OVERLAY** | Control plane to worker | kubelet address |
| flannel VXLAN (`flannel-iface`) | **OVERLAY** (`wg-nimbus`) | Pod to pod, between nodes | UDP 8472 inside WireGuard |
| kubeconfig server address | **KUBECONFIG** | kubectl (external) | Configurable via `kubeconfig_endpoint` |

### K3s — Exposed Ports

| Where | Port | Who Connects | Notes |
|---|---|---|---|
| K3s API server | `:6443` | Workers + kubectl | Listens on all interfaces; cert covers both IPs |
| K3s EasyHAProxy (HelmChart) | `:80`, `:443` | External clients | Deployed via Helm CRD, hostNetwork |

## NFS Volumes

NFS traffic between nodes uses the **WireGuard overlay**, so volume data is encrypted in transit. The export names the overlay address of each node of the [swarms and clusters](../guides/volumes.md#swarms-and-clusters) the volume is open to, or the overlay's whole network for a volume open to all nodes.

The exception is a volume given [public access](../guides/volumes.md#public-access): it is also exported to the CIDRs listed, over the node's public interface, unencrypted and root-squashed. Nimbus does not open `2049/tcp` for them; the firewall in front of the node must.

| Where | IP Used | Who Connects | Notes |
|---|---|---|---|
| NFS server IP stored in DB | **OVERLAY** | Other nodes mounting NFS | Stored as `vol.ServerIP` |
| NFS mount in `create_service` | **OVERLAY** | Docker containers (cross-node) | `addr=overlay,rw,nolock,soft` |
| Public clients (opt-in) | **PUBLIC** | Machines in the volume's `public_clients` | `ro`/`rw`, `root_squash`, not encrypted |

## S3 (RustFS)

| Where | IP Used | Who Connects | Notes |
|---|---|---|---|
| S3 endpoint URL | **OVERLAY** | Internal agents/containers | `http://overlay:9000` |
| Console | **OVERLAY** | EasyHAProxy (`console-<domain>`) | `http://overlay:9001` |

## Cloudflare DNS

| Where | IP Used | Who Connects | Notes |
|---|---|---|---|
| Cloudflare A record | **PUBLIC** | Internet DNS queries | External-facing DNS, must be public |

## Install name and DNS names

An install has a name, such as `home`, that tells it from others. An administrator sets it when creating the first account, in the dashboard (**Install** at the bottom of the sidebar), or with `nimbus install rename home`. An upgrade does not choose one.

The name gives the install a DNS zone of its own, `home.nimbus.internal`, which the control plane answers (see [The install's DNS zone](#the-installs-dns-zone)). Containers and S3 instances created from then on get their default domain in it, `<name>.<swarm or cluster>.home.nimbus.internal`; those created before keep theirs, under `local_domain`. The name cannot be changed once a workload uses a name of the zone, so choose one to keep.

Names in DNS have only lowercase letters, digits and hyphens. A name with anything else keeps it, but is written another way in DNS: `Web_2` is `web-2`. Two names that would be the same there are refused:

- two nodes;
- two swarms or clusters, also a swarm and a cluster. `node` is reserved;
- two containers or S3 instances on one swarm or cluster, unless they have a `--domain` of their own.

Existing names that break these rules keep working. `nimbus install show` and the dashboard list them for administrators.

## The install's DNS zone

Once the install has a name, the control plane's agent answers its zone on port 53 of two addresses, each with the addresses of its own network:

| Asked on | Answers with | For |
|---|---|---|
| The control plane's WireGuard address (`.1` of the nodes' subnet) | The nodes' WireGuard addresses | The nodes, their containers and their pods |
| The control plane's LAN address, from a device's [WireGuard tunnel](../guides/wireguard-access) (`client_subnet`) | The nodes' WireGuard addresses | Devices with a tunnel up |
| The control plane's LAN address, from anywhere else | The nodes' LAN addresses | Devices on the same network as the nodes |

| Name | Answers |
|---|---|
| `<node>.node.<zone>` | That node |
| The domain of a container or S3 instance (and its `console-` name), a host in a stack's `easyhaproxy.*.host` labels, a host of a manifest's Ingress | The nodes its load balancer answers on: every ready node of a swarm, the load balancer's node of a cluster |

Only names in the zone are answered, so a stack's label for `shop.example.com` is not. A name nothing has is answered as missing (`NXDOMAIN`); a name outside the zone is refused, so a device asks this server for the zone only. The one exception is the WireGuard address for the nodes: it forwards other names to the servers the control plane's Docker gave containers before (the first `nameserver` of systemd-resolved's `/run/systemd/resolve/resolv.conf`, or of `/etc/resolv.conf` without it; not resolved's stub, which fails `.local` names), for questions from the nodes' WireGuard addresses (where their containers' and pods' questions come from too) and from the control plane's own Docker bridges (`docker0`, `docker_gwbridge`, `br-*`) and K3s's `cni0`. A device's tunnel and the LAN get the zone only: it is never an open resolver. Nothing under `nimbus.internal` is forwarded. A workload on a swarm or cluster without a load balancer has no name here: nothing would answer it. A name two swarms or clusters claim, or two nodes with the same DNS name, are not answered either. Changes are answered within about 10 seconds; answers are kept 30 seconds.

When something else already uses port 53 on one of the two addresses, the other is answered anyway, and the control plane's node gets a `dns_error` event naming the address. The agent tries again every 10 seconds.

How the nodes and their workloads come to ask it. Each sends `nimbus.internal`, whatever the install's name, so renaming the install changes nothing on them:

| Who | How |
|---|---|
| The node | systemd-resolved sends `nimbus.internal`, and only it, to the control plane's WireGuard address (`resolvectl domain wg-nimbus ~nimbus.internal`). It is lost when `wg-nimbus` is made again, so the agent checks it every 10 seconds. A device's `dns import` of another install is more specific, and still wins. |
| A swarm's containers | The services Nimbus creates or updates, containers, S3 instances and stacks, get the control plane's WireGuard address as their DNS. Docker's own DNS answers the service names, as before, and asks the control plane for the rest, the zone and every other name. A stack service with a `dns:` of its own keeps it. A service deployed before gets it on its next update. |
| A cluster's pods | Each K3s server has `/var/lib/rancher/k3s/server/manifests/nimbus-coredns.yaml`, the `coredns-custom` ConfigMap with a `nimbus.server` block: CoreDNS sends `nimbus.internal` to the control plane, and everything else where it did before. A new cluster's is written before K3s first starts, so CoreDNS starts with it; a cluster made before gets it from the agent, and CoreDNS reads it again on its own within about a minute and a half. |

While the control plane's agent is down (systemd restarts it within 5 seconds), the zone does not resolve, on the nodes or in their workloads, and a swarm container's other names fail too. Service names keep resolving, through Docker's own DNS, and pods' other names through CoreDNS. With the API down, the agent keeps answering the zone as it last had it.

Containers keep finding each other by service name through Docker's own DNS, and pods through the cluster's: this zone does not replace them.

### On a person's device

A device asks the zone at the control plane's LAN address, always: `nimbus dns import` sends the zone there, and only the zone, once per install. Several installs can be imported at once; each has its own entry, so they never affect each other.

```bash
nimbus --context home dns import     # home.nimbus.internal → the control plane's LAN address
nimbus dns list
nimbus --context home dns remove
```

A [WireGuard tunnel](../guides/wireguard-access) to the install, enrolled once it has a name, routes that one LAN address too (in its `AllowedIPs`). So the answers follow the tunnel with nothing to switch on the device:

| The device | The question goes | Answers |
|---|---|---|
| On the LAN, tunnel down | over the LAN | The nodes' LAN addresses |
| Tunnel up, anywhere | through the tunnel | The nodes' WireGuard addresses |
| Away from the LAN, tunnel down | nowhere | Nothing |

A tunnel whose endpoint is the control plane's LAN address (no `wireguard_public_endpoint`, or a device enrolled with `--endpoint` at that address) does not route it: the tunnel would carry its own packets. Such a device is on the LAN, and gets the LAN's answers. An endpoint given as a name that resolves to that LAN address breaks the tunnel the same way; give the address itself then. A device enrolled before the install had a name gets the route once its config is downloaded again (the dashboard's **WireGuard Access** page, or `GET /v1/wireguard/access/{id}/config`) and the tunnel restarted. The tunnel's config has nothing else: no scripts and no `DNS =` line, so every WireGuard app imports it.

| Device | `nimbus dns import` |
|---|---|
| Linux with systemd 258 or later (Ubuntu 26.04) | A systemd-resolved DNS delegate, `/etc/systemd/dns-delegate.d/nimbus-<install>.dns-delegate` (needs sudo) |
| Linux with an older systemd (Ubuntu 24.04 has 255) | A local forwarder, `nimbus-dns-forwarder.service` (dnsmasq on `127.0.0.2`, needs `dnsmasq-base` and sudo), and a `resolved.conf.d` drop-in per install sending its zone there |
| macOS | `/etc/resolver/<install>.nimbus.internal`, naming the control plane's LAN address (needs sudo). `dig` and `nslookup` do not read it: check with `ping` or `dscacheutil -q host -a name <name>` |
| Windows | Not possible yet: there is no Windows CLI |
| Android, iOS | Not possible: they send a domain to a server of its own only for a VPN's whole DNS |

Before systemd 258, a DNS server in resolved's global settings gets every name, not only its domains, so the control plane cannot be set there: it would get every lookup, and away from home whatever answers at its address on another network would too. The forwarder takes that place instead: it sends each imported zone, in `/etc/nimbus/dns-forward.d/<install>.conf`, to its control plane and refuses every other name, which the network's own DNS then answers. Only the zones leave the device. Importing or removing a zone restarts the forwarder and systemd-resolved; removing the last one stops and removes the forwarder. If the forwarder was down, resolved can stay on another global DNS server: `sudo systemctl restart systemd-resolved` brings the zones back. A device whose systemd is upgraded to 258 moves to a delegate the next time the zone is imported.

## Agent Registration

| Where | IP Used | Who Connects | Notes |
|---|---|---|---|
| agent `advertise_ip` config | **PUBLIC** | Agent to API server | How the API knows the node's public IP |

---

## Summary

| Traffic Type | IP Type | Encrypted? | Examples |
|---|---|---|---|
| Node-to-node | **OVERLAY** | Yes (WireGuard) | Swarm gossip/Raft, K3s API/kubelet, NFS mounts, S3, agent-side DNS |
| External-facing | **PUBLIC** | No (plain) | WG endpoints, the zone on the LAN, Cloudflare, agent registration |
| Published ports | **0.0.0.0** | No (plain) | EasyHAProxy :80/:443 |
