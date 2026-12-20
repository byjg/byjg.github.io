---
sidebar_position: 2
sidebar_label: "API"
title: "API Endpoints"
---

# API Endpoints

The API server listens on `:8443` with TLS. Authenticated endpoints require either HMAC-signed requests or a JWT bearer token.

**Access.** Every endpoint below, except the public, agent and IAM ones (see their **Who** column), is an action that the caller's scopes must grant; administrators are not checked. A resource the caller cannot read answers `404`; one they can read but not act on answers `403` with the scope it needs. Lists show only what the caller can read. See [Access control](../guides/iam.md#access-control).

## Unauthenticated

| Method  | Path               | Description                                         |
|---------|--------------------|-----------------------------------------------------|
| `GET`   | `/healthz`         | Health check: `status`, and `newserver` while there is no user |
| `POST`  | `/v1/bootstrap`    | Create initial admin user. Needs `setup_code`, or answers `403` |
| `POST`  | `/v1/iam/login`    | Login with username/password (returns JWT). `429` with `Retry-After` after too many wrong passwords |
| `GET`   | `/v1/ca`           | Download CA certificate (auto-generated certs only) |
| `GET`   | `/v1/agent/binary` | Download agent binary                               |
| `POST`  | `/v1/nodes/join`   | Node self-registration with a join token            |

The API's version needs a signed-in user, with any scopes: `GET /v1/version`. So does the install's name:

| Method | Path          | Description |
|--------|---------------|-------------|
| `GET`  | `/v1/install` | `name` (empty until it is set), `zone` and, for administrators, `conflicts`: existing names that are the same in DNS |
| `PUT`  | `/v1/install` | Set the `name`. Administrators only; `409` once a workload uses the zone |

`POST /v1/bootstrap` takes it too, as the optional `install_name`.

## Internal (mTLS only)

Used by agents. Requires mutual TLS with a valid client certificate. All but `/v1/internal/wireguard` answer only a caller in the WireGuard subnet or on the control plane's host (`403` otherwise); see [Agent endpoints over WireGuard only](../concepts/security.md#agent-endpoints-over-wireguard-only).

| Method  | Path                                 | Description        |
|---------|--------------------------------------|--------------------|
| `POST`  | `/v1/internal/heartbeat`             | Agent heartbeat    |
| `GET`   | `/v1/internal/tasks/{nodeId}`        | Poll pending tasks |
| `POST`  | `/v1/internal/tasks/{taskId}/result` | Report task result |
| `GET`   | `/v1/internal/wireguard`             | The calling node's own WireGuard config and the API URL over WireGuard, from any address: how an agent repairs a tunnel that is down |
| `GET`   | `/v1/internal/tunnel`                | Upgraded to the connection the API reaches the node's own Docker or K3s through: see [Requests to a node's orchestrator](../concepts/security.md#requests-to-a-nodes-orchestrator) |

## Nodes

| Method   | Path                            | Description                                                               |
|----------|---------------------------------|---------------------------------------------------------------------------|
| `POST`   | `/v1/nodes/deploy`              | Deploy node server-side (via SSH profile or inline credentials)           |
| `POST`   | `/v1/nodes/token`               | Generate a join token for a node to self-register with (returns `id`, `token`, `expires_at`) |
| `DELETE` | `/v1/nodes/token/{id}`          | Revoke an unused join token and drop the WireGuard peer it reserved; `404` if already used |
| `POST`   | `/v1/nodes/events`              | Record a node event                                                       |
| `GET`    | `/v1/nodes/events`              | List node events (deploy steps, join failures, SSH updates). Optional `?node_id=` or `?identifier=` (IP or hostname); without either, every node's events — see note below |
| `POST`   | `/v1/nodes`                     | Create node; `409` when another node has the `name`                       |
| `GET`    | `/v1/nodes`                     | List nodes                                                                |
| `GET`    | `/v1/nodes/{id}`                | Get node                                                                  |
| `PATCH`  | `/v1/nodes/{id}`                | Update the node's display name (`{"name": "..."}`) — see note below       |
| `POST`   | `/v1/nodes/{id}/ip`             | Change IP and/or pinned interface (`{"ip_address", "interface", "regenerate_cert"}`) |
| `POST`   | `/v1/nodes/{id}/drain`          | Cordon a node and have its orchestrators move the workloads off           |
| `POST`   | `/v1/nodes/{id}/cordon`         | Mark a node unschedulable, leaving its workloads alone                    |
| `POST`   | `/v1/nodes/{id}/wireguard-psk`  | `{"enabled": true\|false}`: use a preshared key on the node's WireGuard tunnels with nodes that have it enabled ([Preshared keys](../concepts/security.md#preshared-keys)). `409` with the reason when the node's agent cannot, or the node is not ready |
| `POST`   | `/v1/nodes/{id}/uncordon`       | Put a cordoned or drained node back into service                          |
| `POST`   | `/v1/nodes/{id}/vm-host`        | Make a node a VM host (`{"bridge"}`: a bridge on the node; empty, Nimbus creates `nimbus-br0`). `202`; `409` with the reason when the node cannot be one |
| `DELETE` | `/v1/nodes/{id}/vm-host`        | Make a VM host an ordinary node again, removing the bridge Nimbus created (`202`) |
| `POST`   | `/v1/nodes/{id}/gpu-overcommit` | Set GPU overcommit factor (`{"gpu_overcommit_factor": N}`, N ∈ {1,2,4,8}). On a cluster only that node's device plugin config changes |
| `POST`   | `/v1/nodes/{id}/update-agent`   | Queue an agent binary update on the node (no SSH; node must be `ready`)   |
| `POST`   | `/v1/nodes/{id}/update-ssh`     | Update the agent binary and client certificate over SSH from the control plane, in the background (`202`); for an agent that is down. Takes the SSH credential fields below |
| `POST`   | `/v1/nodes/{id}/os-update`      | Queue a full OS package upgrade; node enters `needs_reboot` if a reboot is required |
| `POST`   | `/v1/nodes/{id}/check-updates`  | Re-check for OS package updates now, instead of waiting for the daily check |
| `POST`   | `/v1/nodes/{id}/reboot`         | Queue a reboot                                                            |
| `POST`   | `/v1/nodes/{id}/stop`           | Stop the agent on a node; it reports offline and stops. The machine and its workloads keep running |
| `POST`   | `/v1/nodes/{id}/start`          | Start the agent on a node over SSH from the control plane, in the background (`202`); a stopped node has no agent to take a task. Takes the SSH credential fields below |
| `POST`   | `/v1/nodes/{id}/logs`           | Queue an agent log fetch (`?since=TIMESTAMP`, else `?lines=N` — default 100, max 10000); returns a task ID |
| `GET`    | `/v1/nodes/{id}/logs/{taskId}`  | Poll the log fetch result                                                 |
| `DELETE` | `/v1/nodes/{id}`                | Delete node                                                               |
| `POST`   | `/v1/nodes/{id}/cert`           | Issue client certificate                                                  |
| `POST`   | `/v1/nodes/{id}/cert/revoke`    | Revoke certificates                                                       |
| `POST`   | `/v1/nodes/{id}/unmanaged`      | Scan for workloads DockNimbus did not create (`?backend=swarm\|k8s`); returns a `task_id`. A `k8s` scan runs on the node's cluster control node; `409` when the node is in no cluster |
| `GET`    | `/v1/nodes/{id}/unmanaged/{taskId}` | Result of that scan — see note below                                  |

### Listing node events

`GET /v1/nodes/events` takes optional filters, so the UI's activity dock can read every node at once and then poll for what is new:

| Parameter | Meaning |
|-----------|---------|
| `node_id` | One node. Its events recorded against its address before it had an ID are included |
| `identifier` | One address or hostname, for events from before a node existed |
| `since` | RFC3339 timestamp; only events after it |
| `limit` | Keep the newest N (max 1000). Applied by default (200) only when no node is named |

Events come back oldest first. A request naming no node and no identifier reads across every node, which is why it is capped.

### SSH credentials

`POST /v1/nodes/deploy`, `POST /v1/nodes/{id}/update-ssh` and `POST /v1/nodes/{id}/start` have the control plane open the SSH connection to the node, and take the same credential fields:

| Field          | Meaning |
|----------------|---------|
| `ssh_profile`  | Name of a stored SSH profile |
| `ssh_user`     | SSH user (default `root`); a non-root user needs passwordless `sudo` |
| `ssh_port`     | SSH port (default `22`) |
| `ssh_key`      | Private key **content**, not a path |
| `ssh_password` | SSH password |
| `host_key`     | Fingerprint the server must have (`SHA256:...`), or `accept` for any. Default: the keys the node's agent reported |

A server that does not have the expected key, or that no key is known for, is refused before any credential is sent, with `409` and its fingerprint. Once you recognize it, repeat the request with it as `host_key`. `changed` is `true` when another key was expected:

```json
{
  "error": "the server at 192.168.1.10 is not known: its SSH fingerprint is SHA256:...; ...",
  "data": {"host": "192.168.1.10", "host_key": "SHA256:...", "changed": false}
}
```

Values given inline override the profile's. With none, the control plane's own ssh-agent and `~/.ssh/id_*` keys are tried.

`update-ssh` answers `202` and runs in the background. It records `ssh_update_started`, then `ssh_update_completed` or `ssh_update_failed` (with the reason) as node events. It refuses up front with `409` a node that is being removed or has not reported its architecture yet, and with `400` an unknown profile.

### Unmanaged resource scans

`POST /v1/nodes/{id}/unmanaged` queues a scan on the node and returns a task ID. Poll `GET /v1/nodes/{id}/unmanaged/{taskId}` until `status` is `completed`, then read `resources`; a `failed` scan returns `error` instead.

The result is **never stored**. The task row is only the transport, and the API deletes it as soon as it hands the result over, so a scan is a live look at the runtime rather than an inventory that can go stale. Poll again for a fresh answer — the same task ID cannot be read twice.

The scan reports only what DockNimbus did not create. Its own workloads are excluded, which is not simply a matter of one label: containers, the load balancer and DNS carry different `nimbus` label values, services belonging to a DockNimbus compose stack carry no `nimbus` label at all, and on Kubernetes the cluster's system namespaces and DockNimbus's own ingress namespace are excluded too.

### Node name vs. hostname

A node carries two separate labels, and only one of them is yours to set:

| Field      | Set by | Meaning |
|------------|--------|---------|
| `name`     | You, via `PATCH /v1/nodes/{id}` | A display label used to identify the node in the CLI and dashboard. |
| `hostname` | Discovered | The machine's own OS hostname. Docker Swarm and Kubernetes address nodes by this, so nimbus keeps it in step with what the node actually reports. |

`PATCH /v1/nodes/{id}` changes **only** `name`. It does not rename the machine, and it does not touch Docker Swarm or Kubernetes — a node renamed this way keeps the same `hostname` everywhere else.

A node is shown by its `name`, else by its `hostname`, and a node in a path (`{id}`) or a request body (`node_id`, `node_ids`) is found the same way: by its ID, else its `name`, else its `hostname`. A name always wins over another node's hostname. Names are unique, hostnames are not: a hostname more than one node has names none of them, and the request is refused with `409` (`hostname ubuntu is used by nodes node-1be6a6fd, node-77c0e2a4: use the node's ID`), naming only the nodes you can read. A node nothing matches is `404` `node not found: <what was given>`. A new name is checked against names only.

To rename the machine itself, change its OS hostname on the node (`hostnamectl set-hostname ...`) and restart Docker so the swarm picks it up. Nimbus notices on the next heartbeat from the swarm manager and updates its own record; swarm membership is tracked by the Docker node ID, which survives the rename.

What a swarm manager or a cluster's control node reports about its machines is matched to nodes by Docker's node ID when Nimbus has it, else by hostname, among the nodes Nimbus knows are in that swarm or cluster first; a machine it does not know yet only by a hostname no other node has. A hostname several nodes have is never guessed: that machine is left out, and an event `hostname_clash` on the reporting node says so (`2 nodes are called ubuntu (node-1be6a6fd, node-77c0e2a4): swarm prod's member ubuntu was not matched; give them different hostnames`), once until it changes. Nor is a node that is a member of another swarm (for a swarm's report) or of another cluster (for a cluster's report) taken, by hostname or by Docker's node ID: an event `member_elsewhere` on the reporting node says so (`swarm prod's member raspberry-01 is node-1be6a6fd, a member of swarm lab, not of swarm prod: not matched`), once until it changes. The node stays in the other swarm or cluster until that one's own report no longer has it; the next report then takes it. A container's node is matched the same way, among the nodes of its swarm or cluster.

### Changing a node's IP

`POST /v1/nodes/{id}/ip` takes at least one of `ip_address` or `interface`. A new `ip_address` for the **control-plane node** also reissues the API server certificate to cover it, hot-swapping it without a restart. `regenerate_cert` does so even when the address is not new; it is accepted for that node only (`400` otherwise).

The response is the updated node, plus a `certificate` object when the API certificate was reissued (or an `error` in it when that failed). When the API uses your own certificate (`tls_cert`), a `warning` says that it must cover the new address:

```json
{
  "data": {
    "id": "node-abc123",
    "ip_address": "192.168.1.50",
    "certificate": { "reissued": true, "added_sans": ["192.168.1.50"] }
  }
}
```

The IP change and the reissue are reported independently: if the certificate fails, the response is still `200` with `certificate.error` set, because the address change has already been committed. See [Handling Dynamic Node IPs](../guides/node-dynamic-ip).

## Swarm Groups

`{id}` is a swarm's ID or name (names are unique).

| Method   | Path                      | Description            |
|----------|---------------------------|------------------------|
| `POST`   | `/v1/swarms`              | Create swarm group     |
| `GET`    | `/v1/swarms`              | List swarms            |
| `GET`    | `/v1/swarms/{id}`         | Get swarm              |
| `POST`   | `/v1/swarms/{id}/join`    | Add node to swarm. `409` when the node is in another swarm or a cluster, or is a VM host |
| `POST`   | `/v1/swarms/{id}/leave`   | Remove node from swarm |
| `DELETE` | `/v1/swarms/{id}`         | Delete swarm (`202` while its nodes leave, `200` when already gone) |
| `GET`    | `/v1/swarms/{id}/members` | List swarm members     |
| `GET`, `HEAD`, `POST`, `PUT`, `DELETE` | `/v1/swarms/{id}/proxy/*` | Pass the request on to the Docker daemon of the swarm's manager (`admin` level). `409` when the node's agent is too old or the swarm has no manager, `503` when the agent is not connected |
| `GET`, `HEAD`, `POST`, `PUT`, `DELETE` | `/v1/swarms/{id}/nodes/{nodeId}/proxy/*` | The same on another node of the swarm, by name or ID; `404` when it is not in it |
| `POST`   | `/v1/swarms/{id}/lb`      | Deploy load balancer, or change the variables of the one there; optional body `{"env": {"KEY": "VALUE"}, "unset_env": ["KEY"]}` |
| `GET`    | `/v1/swarms/{id}/lb/env`  | Its variables, stats password included: `{"env"}` (`admin`) |
| `DELETE` | `/v1/swarms/{id}/lb`      | Remove load balancer   |
| `POST`   | `/v1/swarms/{id}/lb/upgrade` | Move it to another EasyHAProxy image; body `{"version"}`, empty for the newest |

## Compute

| Method   | Path                                            | Description                                        |
|----------|-------------------------------------------------|----------------------------------------------------|
| `POST`   | `/v1/containers`                         | Create container                                    |
| `GET`    | `/v1/containers`                         | List containers                                     |
| `GET`    | `/v1/containers/{id}`                    | Get container                                       |
| `DELETE` | `/v1/containers/{id}`                    | Terminate container                                 |
| `POST`   | `/v1/containers/{id}/stop`               | Stop container                                      |
| `POST`   | `/v1/containers/{id}/start`              | Start container                                     |
| `POST`   | `/v1/containers/{id}/scale`              | Scale replicas                                     |
| `POST`   | `/v1/containers/{id}/logs`               | Queue log fetch (`?lines=N` or `?since=TIMESTAMP`) |
| `GET`    | `/v1/containers/{id}/logs/{taskId}`      | Poll log fetch result                              |
| `POST`   | `/v1/containers/{id}/volumes`            | Attach volume                                      |
| `DELETE` | `/v1/containers/{id}/volumes/{volumeId}` | Detach volume                                      |
| `GET`    | `/v1/containers/sizes`                   | List container sizes                               |

A container's limits are given on create and update either as `size` (a name
from `/v1/containers/sizes`) or as `cpu_limit` (millicores) and `mem_limit`
(bytes), never both. On create, a limit not given comes from the `small` size;
on update, from the container's current limits. Create and clone take
`swarm_id` or `cluster_id` as an ID or a name. Containers report `cpu_limit`
and `mem_limit`; the size they were created with is not kept. Container log
reads take `?replica=` to read one replica.

## VMs

VMs on VM hosts ([VMs](../guides/vms)). `{id}` is a VM's ID or name.

| Method   | Path                          | Description |
|----------|-------------------------------|-------------|
| `GET`    | `/v1/vms`                     | List VMs |
| `POST`   | `/v1/vms`                     | Create a VM (`{"name", "node_id"` (optional: without it the VM is placed on a VM host the caller may use that fits it, see [Placement](../guides/vms.md#placement)), `"image", "size"` or `"cpu"` (millicores, whole vCPUs) and `"memory"` (bytes), `"disk"` (bytes, default 20 GiB), `"ssh_keys": [...]`, `"ssh_profiles": [...]` (profile names; their public keys are added), `"cloud_init"` (`#cloud-config` or `#!` script, up to 64 KiB, merged with Nimbus's; not kept after the node has it), `"profile"` (a VM profile giving the image, size, disk, keys and cloud-init: `"image"`, `"size"`, `"cpu"`, `"memory"` and `"disk"` are refused with it, keys add to the profile's and `"cloud_init"` replaces its)}); `202`. `400`/`409` with the reason when it cannot be created |
| `GET`    | `/v1/vms/images`              | The images a VM takes by name, with their URL per architecture |
| `GET`    | `/v1/vms/{id}`                | Get a VM |
| `DELETE` | `/v1/vms/{id}`                | Delete a VM and its disk (`202`) |
| `POST`   | `/v1/vms/{id}/start`          | Start a stopped VM (`202`) |
| `POST`   | `/v1/vms/{id}/stop`           | Shut a VM down: power button, forced after 60 s (`202`) |
| `POST`   | `/v1/vms/{id}/restart`        | Stop and start a VM (`202`) |
| `POST`   | `/v1/vms/{id}/resize`         | Resize a running or stopped VM (`{"size"` or `"cpu"`/`"memory"`, `"disk"}`; a limit not given stays, the disk can only grow); `202`. A running VM restarts, and the VM leaves its profile. `400`/`409` with the reason |
| `POST`   | `/v1/vms/{id}/profile`        | Apply a VM profile (`{"profile"}`): the VM gets its vCPUs, memory and disk (only growing) as on resize, `202`, and is linked to it once done; `200` when it already has them, only linking it |
| `POST`   | `/v1/vms/{id}/logs`           | Queue reading the serial console (`?lines=N`, default 100); returns a task ID |
| `GET`    | `/v1/vms/{id}/logs/{taskId}`  | Poll the console read |

A VM has `profile`, the VM profile it was created with or last had applied, and
`profile_outdated` when the profile was edited since and applying it again would
change the VM.

A running VM has `usage` (`{"cpu"` millicores, averaged since the previous
heartbeat, `"memory"` bytes QEMU holds, `"disk"` bytes written over its image`}`),
absent while it is not running and until its host has measured it twice. A VM
host's node has `vm_capacity` (`{"vms", "cpu", "cpu_given"` millicores,
`"memory", "memory_given"` bytes, `"disk_given", "disk_free"` bytes`}`): what its
VMs, stopped ones included, were given and what they can have.

## VM profiles

What a VM is created with, by name ([VM profiles](../guides/vms.md#vm-profiles)).
`{id}` is a profile's ID or name.

| Method   | Path                      | Description |
|----------|---------------------------|-------------|
| `GET`    | `/v1/vm-profiles`         | List VM profiles |
| `POST`   | `/v1/vm-profiles`         | Create a VM profile (`{"name", "image", "size"` or `"cpu"`/`"memory"`, `"disk"`, `"ssh_keys"`, `"ssh_profiles"`, `"cloud_init"}`, checked as for a VM); `201` |
| `GET`    | `/v1/vm-profiles/{id}`    | Get a VM profile |
| `PUT`    | `/v1/vm-profiles/{id}`    | Replace what a profile gives (the fields of create but `"name"`; `"cloud_init"` left out keeps it, `""` removes it). Its VMs are not touched |
| `DELETE` | `/v1/vm-profiles/{id}`    | Delete a profile; `409` while VMs use it |

A profile has `"vms"`, the names of the VMs linked to it, and `"has_cloud_init"`:
its cloud-init is stored encrypted and never returned.

## Kubernetes (K3s)

`{id}` is a cluster's ID or name (names are unique); `{nodeId}` is a node's ID, name or hostname.

| Method   | Path                                              | Description                |
|----------|---------------------------------------------------|----------------------------|
| `POST`   | `/v1/kubernetes/clusters`                         | Create cluster. `409` when a node is in a swarm or another cluster, or is a VM host: a node belongs to one group at most |
| `GET`    | `/v1/kubernetes/clusters`                         | List clusters              |
| `GET`    | `/v1/kubernetes/clusters/{id}`                    | Get cluster. `gpu_plugin` (`{"version", "chart_version"}`) is the NVIDIA device plugin release it runs; absent when it runs none or Nimbus did not record it |
| `DELETE` | `/v1/kubernetes/clusters/{id}`                    | Delete cluster             |
| `GET`    | `/v1/kubernetes/clusters/{id}/kubeconfig`         | Get kubeconfig (`read` level). `?context=NAME`: the CLI context `kubectl` gets its tokens from |
| `GET`, `POST`, `PUT`, `PATCH`, `DELETE` | `/v1/kubernetes/clusters/{id}/proxy/*` | Pass the request on to the cluster's own API, as the caller (`read` level; Kubernetes decides the rest). `409` when the node's agent is too old, `503` when it is not connected, `400` for `Impersonate-*` headers |
| `POST`   | `/v1/kubernetes/clusters/{id}/nodes`              | Add worker node. It gets the K3s version the cluster runs; `409` while that is not known, because the control node's agent is too old, and when the node is in a swarm or another cluster, or is a VM host |
| `GET`    | `/v1/kubernetes/clusters/{id}/nodes`              | List cluster nodes         |
| `DELETE` | `/v1/kubernetes/clusters/{id}/nodes/{nodeId}`     | Remove worker node         |
| `POST`   | `/v1/kubernetes/clusters/{id}/nodes/{nodeId}/promote` | Make a worker a control-plane node (HA clusters). `409` while a node of the cluster is being removed, promoted or demoted |
| `POST`   | `/v1/kubernetes/clusters/{id}/nodes/{nodeId}/demote` | Make it a worker again; `409` as above |
| `POST`   | `/v1/kubernetes/clusters/{id}/lb`                 | Deploy EasyHAProxy on the cluster, or change the variables of the one there; optional body `{"env": {"KEY": "VALUE"}, "unset_env": ["KEY"]}` |
| `GET`    | `/v1/kubernetes/clusters/{id}/lb/env`             | Its variables, stats password included: `{"env"}` (`admin`) |
| `DELETE` | `/v1/kubernetes/clusters/{id}/lb`                 | Remove it                  |
| `POST`   | `/v1/kubernetes/clusters/{id}/lb/upgrade`         | Move it to another release; body `{"version", "chart_version"}`, empty for the newest |
| `POST`   | `/v1/kubernetes/clusters/{id}/gpu-plugin/upgrade` | Move the NVIDIA device plugin to another release (`k8s:gpu-plugin-upgrade`, `operate`); body `{"version", "chart_version"}`, empty for the newest. Runs on the control node; the release is recorded once it went through. `400` for a version not published, `409` without a GPU node, `502` when the chart index cannot be read |
| `POST`   | `/v1/kubernetes/clusters/{id}/volumes`            | Attach NFS volume (PV+PVC) |
| `DELETE` | `/v1/kubernetes/clusters/{id}/volumes/{volumeId}` | Detach volume. `409` while a container or S3 instance on the cluster still uses it, naming them |

## Volumes

| Method   | Path               | Description   |
|----------|--------------------|---------------|
| `POST`   | `/v1/volumes`      | Create volume |
| `GET`    | `/v1/volumes`      | List volumes  |
| `GET`    | `/v1/volumes/{id}` | Get volume    |
| `PATCH`  | `/v1/volumes/{id}` | Change who may mount it; `202` with `volume` and the re-export `task_id` |
| `DELETE` | `/v1/volumes/{id}` | Delete volume |

## Secrets and configs

The same endpoints under `/v1/secrets` and `/v1/configs`. Values are base64 in `data`. A secret's is never returned, a config's is returned by `GET /v1/configs/{id}`. `{id}` may also be a name, as long as only one has it.

| Method   | Path                  | Description                                                                          |
|----------|-----------------------|--------------------------------------------------------------------------------------|
| `POST`   | `/v1/secrets`         | Create: `name`, `swarm_id` **or** `cluster_id` (+ `namespace`), `data`                |
| `GET`    | `/v1/secrets`         | List, each with `services` (the services using it)                                   |
| `GET`    | `/v1/secrets/{id}`    | Get one                                                                              |
| `PUT`    | `/v1/secrets/{id}`    | Replace the value (`data`); the services using it are redeployed. With `"if_changed": true`, sending the stored value changes nothing |
| `DELETE` | `/v1/secrets/{id}`    | Delete; `409` naming the services while any uses it                                  |

Create body: `name`, `node_id`, `folder`, and `type`: `"nfs"` (default) or `"local"`. The type is
fixed once created; volumes report it as `type`. A local volume has no `server_ip`.

An NFS volume is open to the nodes of its `swarm_ids` and `cluster_ids` (IDs or names; both optional).
With neither, it is open to the swarm and cluster its node is in. Naming one takes `use` on it.
Volumes report both, and `all_nodes`: `true` for one from before they could be chosen, or created on
a node whose agent cannot limit it. See [Swarms and clusters](../guides/volumes.md#swarms-and-clusters).

It can also take `public_access` (`"ro"` or `"rw"`) and `public_clients` (CIDRs or
addresses), exporting it beyond the overlay with `root_squash`. A client list covering every address
is refused.

`PATCH /v1/volumes/{id}` takes these four fields. `public_access` and `public_clients` are replaced
together; `"none"` (or empty) takes the public export away. `swarm_ids` and `cluster_ids` are each
replaced when given, and then an empty `public_access` leaves the public export as it is. It answers
`409` while the volume is not `active` or `error`, when a swarm or cluster left out still uses the
volume (naming what does), and when the agent on the volume's node is too old to limit it.
 See [Public access](../guides/volumes.md#public-access).

## S3 (RustFS)

| Method   | Path                    | Description            |
|----------|-------------------------|------------------------|
| `POST`   | `/v1/s3/instances`      | Deploy RustFS instance |
| `GET`    | `/v1/s3/instances`      | List instances         |
| `DELETE` | `/v1/s3/instances/{id}` | Delete instance        |

Deploy body: `name` and `volume_id` are required, and exactly one of `swarm_id` or `cluster_id`
(each an ID or a name); `password` (at least 8 characters, generated when omitted) and `cert_id`
(enables console SSO) are optional. On a cluster the volume must be attached to it
(`POST /v1/kubernetes/clusters/{id}/volumes`), or the deploy answers `400`. Instances report
`swarm_id` or `cluster_id`, `domain` (the S3 API) and `console_domain` (the web console).

## Services

A service is a deployed workload bundle: a Compose stack on a swarm, or a Kubernetes manifest on a cluster.

| Method   | Path                      | Description                                        |
|----------|---------------------------|----------------------------------------------------|
| `POST`   | `/v1/services`            | Deploy a compose stack, or apply a k8s manifest    |
| `GET`    | `/v1/services`            | List services                                      |
| `GET`    | `/v1/services/{id}`       | Get service, with its applied objects              |
| `PUT`    | `/v1/services/{id}`       | Replace the spec and redeploy (a manifest re-applies and prunes) |
| `POST`   | `/v1/services/{id}/stop`  | Stop service (a manifest's objects are deleted)    |
| `POST`   | `/v1/services/{id}/start` | Start service (a manifest is re-applied)           |
| `DELETE` | `/v1/services/{id}`       | Remove service                                     |
| `POST`   | `/v1/services/{id}/logs`  | Queue a log read; answers with a `task_id`         |
| `GET`    | `/v1/services/{id}/logs/{taskId}` | Result of a queued log read                |

`{id}` is a service ID or a service name: the ID is tried first, then the name. A terminated record left over from an earlier service of the same name never wins over the live one.

Specs are **base64-encoded on the way in**, on `POST` and `PUT` alike, and returned as readable YAML on the way out. A deploy body carries exactly one backend. Compose:

```json
{ "name": "web", "swarm_id": "swarm-3f1d5a37", "compose_file": "<base64 YAML>" }
```

Kubernetes:

```json
{ "name": "api", "cluster_id": "cl-7f2b18d0", "manifest": "<base64 YAML>" }
```

A stack that reaches the nodes is answered with `403` unless the caller has `swarm:docker` ([Stacks that reach the node](../guides/services.md#stacks-that-reach-the-node)). A name used on another swarm or cluster is answered with `409`. An update cannot change a service's name or swarm, and keeps the variables it does not name.

A service stores one spec; the target says how to read it. On the wire it is named for what it is, so a service carries `swarm_id` with `compose_file`, or `cluster_id` with `manifest`, and — for a manifest — `applied_objects`: the objects `kubectl` reported applying (`kind`, `name`, `namespace`, `api_version`). That list is what Nimbus monitors, prunes against on a re-apply, and deletes on removal.

**Secret values are never returned.** In a returned `manifest`, every value under `data` and `stringData` of each `kind: Secret` (a `List`'s items included) reads `<redacted>`; the keys, the metadata and every other document are as stored. A document of a stored manifest that is not valid YAML is replaced by a `# <redacted>: ...` comment line. A `compose_file` is returned as stored: values in its `environment:` are not detected. Keep secrets in [Secrets and Configs](../guides/secrets).

A manifest sent back with `<redacted>` values, on `PUT` or on a `POST` that redeploys a service of that name, gets the stored value of the same key of the same Secret (same `metadata.name` and `metadata.namespace`, same field). A value given in full is used as given. A `<redacted>` with no stored value to take — a renamed Secret, a new key, a new service, or the text anywhere else in the manifest — is answered with `400` naming the Secret and the key, and nothing is stored or applied.

A manifest is applied with the Kubernetes rights of the caller ([Services on a cluster](../guides/iam.md#services-on-a-cluster)). The answer is `409` when the control node's agent is too old for that, or when the name belongs to a service on another cluster.

## Gateway / Load Balancer

| Method  | Path                     | Description                    |
|---------|--------------------------|--------------------------------|
| `GET`   | `/v1/gateway`            | Routing table + every load balancer |
| `GET`   | `/v1/loadbalancers`      | List load balancers            |
| `GET`   | `/v1/loadbalancers/{id}` | Get load balancer              |

`GET /v1/gateway` answers with `{"routes": [...], "load_balancers": [...]}`. Both lists are always present, empty when there is nothing to report. A load balancer names the swarm or the cluster it serves in `swarm_id` or `cluster_id` — exactly one of the two is set.

## WireGuard access

Access peers: people's devices on the WireGuard overlay, peers of the control-plane node only. See [WireGuard access for operators](../guides/wireguard-access).

| Method   | Path                                 | Needs | Description |
|----------|--------------------------------------|-------|-------------|
| `POST`   | `/v1/wireguard/access`               | `nimbus:network:*:enroll` | Enroll one of your devices: `{"name", "public_key", "endpoint"?}`; `201` |
| `POST`   | `/v1/wireguard/access/others`        | `nimbus:network:*:enroll-others` | Enroll a device for `{"user"}` (email or ID), who must hold `enroll` (their own scopes or a group's; `403` otherwise): `{"name", "public_key", "user", "endpoint"?}`; `201` |
| `GET`    | `/v1/wireguard/access`               | `enroll` | Your devices; everyone's with `enroll-others` too |
| `GET`    | `/v1/wireguard/access/{id}/config`   | `enroll` | A device's config again |
| `DELETE` | `/v1/wireguard/access/{id}`          | `enroll` | Revoke a device; `{"message", "node_id"}` |

`{id}` is a device's ID, or the name of one of the caller's own devices. Another user's device is found with `enroll-others` only (`404` otherwise).

`name` is 1 to 15 lowercase letters, digits and hyphens, unique per user; `public_key` is a WireGuard public key (32 bytes in base64). `endpoint`, optional, is the control plane's `host:port` as this device reaches it, kept with the device. All three are checked before anything is stored (`400`). A key already enrolled, or a node's, is `409`, as is a control plane whose agent cannot take access peers yet (update it first).

Enrolling and getting a config answer with `{"peer", "wireguard_config", "api_url", "tls_ca", "endpoint_is_lan"}`, and enrolling also with `node_id`, the control-plane node whose `update_wireguard_peers` task was queued. `wireguard_config` has `<paste your private key>` where the device's private key goes: the API never has it. Its peer is the control plane, at the device's own `endpoint`, else `wireguard_public_endpoint`, else the node's address and `wireguard_port`; `endpoint_is_lan` is `true` in that last case, or when the device's own endpoint is that address: the tunnel then works only where it is reached directly. The peer has a preshared key derived like the nodes' ones, `AllowedIPs` the control plane's WireGuard address (and, once the install has a name and the endpoint is not the node's address, its LAN address, for the DNS zone) and `PersistentKeepalive = 25`. `peer.endpoint` is the device's own endpoint, absent when it has none. `api_url` is the API at that address.

Enrolling and revoking queue the new WireGuard config on the control-plane node only, and are recorded in the audit log (`network:enroll`, `network:enroll-others`). Deleting a user revokes their devices.

## SSH Profiles

Manage encrypted SSH credential profiles for manifest-based node provisioning.

| Method   | Path                    | Description        |
|----------|-------------------------|--------------------|
| `POST`   | `/v1/ssh-profiles`      | Create SSH profile (`{"name", "user", "port", "private_key", "password"}`, or `"from"` instead of a key and password); `201` |
| `GET`    | `/v1/ssh-profiles`      | List profiles      |
| `GET`    | `/v1/ssh-profiles/{id}` | Get profile        |
| `PUT`    | `/v1/ssh-profiles/{id}` | Update profile (`{"user", "port", "private_key", "password"}`, each optional: only what is given changes); `200` |
| `DELETE` | `/v1/ssh-profiles/{id}` | Delete profile; `409` naming the profiles that inherit from it |

Sensitive fields (private key, password) are encrypted with the control plane's secrets key (AES-256-GCM, see [Secrets at rest](../concepts/security.md#secrets-at-rest)) and never returned in API responses. List and get responses include `has_key` and `has_password` booleans. `PUT` and `DELETE` take the ID or the name.

`"from"` (an ID or name) creates a profile that inherits from another: it uses that profile's key and password, which it does not store, and its user and port unless `"user"` and `"port"` are given. It needs `use` on the original. A profile that inherits cannot be inherited from (`400`), takes no `"private_key"` or `"password"` (`400`), and its `"from"` cannot change on `PUT` (`400`); a new key or password on the original applies to it at once. Responses name the original in `inherits_from`, and give the user, port, `has_key` and `has_password` the profile ends up with.

## SSH Roles

What a person's account on a node gets when they log in. Administrators only. See [SSH to nodes](../guides/ssh.md#ssh-roles).

| Method   | Path                   | Description |
|----------|------------------------|-------------|
| `GET`    | `/v1/ssh/roles`        | List roles, built-in ones first |
| `POST`   | `/v1/ssh/roles`        | Create a role (`{"name", "sudo", "groups", "shell", "port_forwarding", "init_script"}`; `sudo` is `none` or `passwordless`); `201` |
| `GET`    | `/v1/ssh/roles/{id}`   | Get a role |
| `PUT`    | `/v1/ssh/roles/{id}`   | Replace what a role gives (the same body; `name`, if given, must be its own) |
| `DELETE` | `/v1/ssh/roles/{id}`   | Delete a role; `409` naming the users and groups whose scopes name it |

`{id}` is the ID or the name. The built-in `user` and `admin` answer `409` to `PUT` and `DELETE`. A user's and a group's scopes, and `POST /v1/iam/scopes`, refuse an `ssh` scope naming a role that does not exist (`400`).

## SSH login

Logging in to nodes with `nimbus ssh login`. See [SSH to nodes](../guides/ssh.md#logging-in).

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/nodes/{id}/ssh-access` | Administrators: `{"enabled": true\|false}` turns logging in on or off for the node; answers `{"message", "task_id"}`, the node's `sync_ssh_accounts` task. `409` when the node is being removed or its agent cannot (update it first) |
| `GET`  | `/v1/ssh/access` | The nodes the caller can log in to: `[{"node_id", "node_name", "name", "hostname", "status", "username", "roles"}]`. `node_name` is how the node is shown (its name, else its hostname); `name` is empty when it has none |
| `POST` | `/v1/nodes/{id}/ssh/login` | `{"public_key"}`: a 5-minute certificate for one of the caller's registered keys, `{"node_id", "node_name", "username", "roles", "certificate", "valid_before", "port_forwarding", "host_keys"}`. Checked in this order: `409` SSH access not enabled on the node; `403` no `nimbus:ssh` scope for it; `400` not a public key; `403` not one of the caller's keys; `409` the node has reported no host keys yet. The first login to a node waits up to 30 s for the account: `409` when the node refuses it (an account Nimbus did not create, or a UID taken), `502` when the task failed, `504` when the node did not answer |
| `GET`  | `/v1/nodes/{id}/ssh` | `Upgrade: nimbus-ssh`: the connection is relayed to the node's sshd through its agent tunnel (`101`). `426` without the upgrade; the same `409`/`403` as login. The session is audited and ends within 5 s when the caller's access to the node or the node's SSH access goes, or when a key it may have logged in with is removed |
| `GET`  | `/v1/nodes/{id}/ssh-accounts` | Administrators: the Nimbus accounts on the node, as its agent last reported them, `[{"username", "uid", "state", "home", "user", "removable", "reported_at"}]`. `state` is `active`, `locked` (revoked) or `refused` (its name is now another user's); `user` is the email of the user who has the Linux username now; `removable` says whether `DELETE` takes it |
| `DELETE` | `/v1/nodes/{id}/ssh-accounts/{username}?home=true` | Administrators: delete a former user's account from the node, with its home when `home=true`; answers `{"message", "task_id"}`, the node's `remove_ssh_account` task. `404` when the node reported no Nimbus account with that name (one Nimbus did not create is never removed), `409` when it is active or still listed for a user, `400` for an invalid name or `home`. The node checks again before `userdel`: a Nimbus account that is locked and without principals |

A refused login or connection is recorded in the [audit log](#audit-log) with the node and why (`end_reason`): a login on its own entry, a connection as `node:ssh`.

The certificate's principal is the user's Linux username; it allows a terminal, port forwarding only when one of the user's roles does, and never agent forwarding.

## Tags

| Method   | Path       | Description              |
|----------|------------|--------------------------|
| `PUT`    | `/v1/tags` | Set a tag on a resource  |
| `GET`    | `/v1/tags` | List resource IDs by tag |
| `DELETE` | `/v1/tags` | Delete a tag             |

## IAM

**Who** is `admin` (an administrator), `self or admin` (the user in `{id}`, or an administrator) or `any` (any authenticated user). A refused call answers `403`.

| Method   | Path                                             | Description                         | Who           |
|----------|--------------------------------------------------|-------------------------------------|---------------|
| `GET`    | `/v1/iam/users`                                  | List users                          | admin         |
| `POST`   | `/v1/iam/users`                                  | Create user. `current_password` as for an API key below | admin         |
| `PATCH`  | `/v1/iam/users/{id}`                             | Update email, name or `linux_username`. A locked username answers `409`, as does one another user has | admin         |
| `DELETE` | `/v1/iam/users/{id}`                             | Delete user                         | admin         |
| `PATCH`  | `/v1/iam/users/{id}/scopes`                      | Replace a user's scopes             | admin         |
| `GET`    | `/v1/iam/users/{id}/keys`                        | List API keys, with `expires_at`, `allowed_ips`, `last_used_at` and `last_used_ip` where they apply | self or admin |
| `POST`   | `/v1/iam/users/{id}/keys`                        | Generate API key pair. Optional: `expires_at`, `allowed_ips` (IP addresses and networks), and `current_password`, the caller's, needed when the request is made with an API key and the caller has a password. Without it: `403` with `data.current_password_needed: true`, which does not count as a wrong password | self or admin |
| `DELETE` | `/v1/iam/users/{id}/keys/{keyId}`                | Delete API key (`404` if not the user's) | self or admin |
| `GET`    | `/v1/iam/users/{id}/ssh-keys`                    | List SSH public keys (`id`, `label`, `public_key`, `fingerprint`, `created_at`) | self or admin |
| `POST`   | `/v1/iam/users/{id}/ssh-keys`                    | Add an SSH public key (`{"label", "public_key"}`); `201`. `409` if the user has the key or the label already | self or admin |
| `DELETE` | `/v1/iam/users/{id}/ssh-keys/{keyId}`            | Remove an SSH key (`404` if not the user's) | self or admin |
| `GET`    | `/v1/iam/users/{id}/refresh-tokens`              | List active refresh tokens          | self or admin |
| `DELETE` | `/v1/iam/users/{id}/refresh-tokens/{tokenId}`    | Revoke a refresh token (`404` if not the user's) | self or admin |
| `POST`   | `/v1/iam/users/{id}/password`                    | Set password and end the user's sessions. Your own needs `current_password`, and answers with a new token. Another user's takes it as for an API key above | self or admin |
| `GET`    | `/v1/iam/users/{id}/groups`                      | List a user's groups                | self or admin |
| `POST`   | `/v1/iam/users/{id}/groups`                      | Add a user to a group (`group_id`). The `admin` group takes `current_password` as for an API key above | admin         |
| `DELETE` | `/v1/iam/users/{id}/groups/{groupId}`            | Remove a user from a group          | admin         |
| `GET`    | `/v1/iam/groups`                                 | List groups                         | admin         |
| `POST`   | `/v1/iam/groups`                                 | Create group                        | admin         |
| `DELETE` | `/v1/iam/groups/{id}`                            | Delete group                        | admin         |
| `PATCH`  | `/v1/iam/groups/{id}/scopes`                     | Replace a group's scopes            | admin         |
| `PATCH`  | `/v1/iam/groups/{id}`                            | Rename a group, change its description | admin      |
| `GET`    | `/v1/iam/groups/{id}/members`                    | List a group's users                | admin         |
| `GET`    | `/v1/iam/scopes`                                 | List registered (external) scopes   | admin         |
| `GET`    | `/v1/iam/catalog`                                | Types, actions and levels of scopes, and `role_types` (`ssh`, on nodes) | any           |
| `POST`   | `/v1/iam/scopes`                                 | Register a scope                    | admin         |
| `DELETE` | `/v1/iam/scopes/{scope}`                         | Unregister a scope                  | admin         |
| `GET`    | `/v1/oidc/clients`                               | List OAuth2 clients                 | admin         |
| `POST`   | `/v1/oidc/clients`                               | Create OAuth2 client                | admin         |
| `DELETE` | `/v1/oidc/clients/{id}`                          | Delete OAuth2 client                | admin         |
| `POST`   | `/v1/iam/token`                                  | Get token (HMAC-authenticated)      | any           |
| `GET`    | `/v1/iam/me`                                     | The caller, their groups and scopes | any           |
| `POST`   | `/v1/iam/me/can`                                 | May the caller take these actions?  | any           |

## Audit log

| Method | Path        | Description                                                     | Scope         |
|--------|-------------|-----------------------------------------------------------------|---------------|
| `GET`  | `/v1/audit` | What was changed, by whom, and who signed in, newest first | administrator |

Query parameters: `user` (ID or email), `resource` (ID or name) and `limit` (default 100, at most 1000). An entry without `ended_at` is still open. See [Audit log](../concepts/security.md#audit-log).

## Cleanup

| Method | Path                                      | Description                 |
|--------|-------------------------------------------|-----------------------------|
| `POST` | `/v1/cleanup/{resourceType}/{resourceId}` | Force-clean stuck resources |
