---
sidebar_position: 1
sidebar_label: "CLI"
title: "CLI Reference"
---

# CLI Reference

All commands support `--context`, `--output` and `--token` (JWT bearer token, or `NIMBUS_TOKEN` env).

`--context` picks which Nimbus installation to talk to: a name resolves to `~/.nimbus/<name>.json`, a path is used as is, and without it the CLI uses `NIMBUS_CONFIG` (same rules) or else `~/.nimbus/config.json`. It used to be called `--config`, renamed because `nimbus config` is now a command (see [nimbus secret / nimbus config](#nimbus-secret--nimbus-config)).

```bash
nimbus --context prod configure --from prod-config.json   # save a context
nimbus --context prod node list                           # use it
export NIMBUS_CONFIG=prod                                 # or for the whole shell
```

The downloaded JSON has the control plane's IP. To reach the API at another address (a DNS name, a VPN), pass `--api-url` when importing it:

```bash
nimbus configure --from nimbus-config.json --api-url https://nimbus.example.com:8443
```

`--output` (`-o`) sets how read commands print: `table` (the default) for people, or `json` for scripts. It applies to every `list` command and to `node events`, `gateway status`, `manifest status` and `container sizes`; `describe` and `task show` print JSON already. The JSON is what the API returns, with its field names, so a script reads a field by name instead of by column position, and keeps working when a column is added to the table. An empty list prints `[]`.

```bash
nimbus service list -o json | jq -r '.[] | select(.name == "web") | .status'
nimbus node list -o json | jq -r '.[] | select(.ip_address == "10.0.0.5") | .id'
```

## nimbus configure

Configure CLI credentials. Import from a JSON config file (downloaded from the GUI or bootstrap) or set individual flags.

```bash
# Import from JSON (recommended)
nimbus configure --from nimbus-config.json

# Override the API URL (e.g. when connecting from outside the WireGuard mesh)
nimbus configure --from nimbus-config.json --api-url https://<PUBLIC_IP>:8443

# Manual configuration
nimbus configure --api-url URL --access-key KEY --secret-key SECRET
```

The manual form downloads the control plane's CA certificate, shows its fingerprint and asks whether to trust it. Compare it with what this prints on the control plane itself (the API also logs it when it starts):

```bash
sudo openssl x509 -in /var/lib/nimbus/ca.crt -noout -fingerprint -sha256
```

In scripts, give it with `--ca-fingerprint AA:BB:...`, or the certificate itself with `--tls-ca "$(cat ca.crt)"`. Without either, and with nobody to ask, the command fails and saves nothing. `--ca-fingerprint accept` trusts whatever answers, for labs. `--from` asks nothing: the file has the certificate.

The manual form keeps the CA of the context it writes to when that context is already for the same `--api-url` (as the one `nimbus wg enroll` writes), instead of downloading it again. `--ca-fingerprint` always downloads it.

## nimbus bootstrap

Initialize the control plane and create the admin user.

```bash
nimbus bootstrap --api-url URL --code SETUP_CODE [--insecure]
```

The setup code is on the server, in `/var/lib/nimbus/setup-code` (root only) and in the API's log. Afterwards, name the install with [`nimbus install rename`](#nimbus-install).

## nimbus version

Show client and server versions, and the install's name when it has one.

## nimbus install

The name of this install, which tells it from others. See [Install name and DNS names](../concepts/networking.md#install-name-and-dns-names).

| Command         | Description                                                                 |
|-----------------|-----------------------------------------------------------------------------|
| `show`          | The name, its DNS zone and, for administrators, the names that conflict in it |
| `rename <name>` | Set the name (administrators only). Refused once a workload uses the zone   |

```bash
nimbus install rename home
nimbus install show
```

## nimbus node

| Subcommand       | Description                   | Key Flags                                                                                                      |
|------------------|-------------------------------|----------------------------------------------------------------------------------------------------------------|
| `add`            | Add a node via SSH or locally | `--ip` (required), `--user`, `--port`, `--key`, `--password`, `--profile`, `--host-key`, `--name`, `--local`, `--gpu-driver` |
| `agent update`   | Update the agent on a node    | `[node-id-or-name]`, `--all`, `--ssh`, `--local`, and with `--ssh`: `--profile`, `--user`, `--port`, `--key`, `--password`, `--host-key` |
| `os update`      | Upgrade OS packages on a node | `[node-id-or-name]`, `--all`                                                                                   |
| `os check`       | Re-check available OS updates | `[node-id-or-name]`, `--all`                                                                                   |
| `stop`           | Stop the agent on a node via its task queue | `[node-id-or-name]`, `--all`                                                                     |
| `start`          | Start the agent on a node over SSH from the control plane | `[node-id-or-name]`, `--profile`, `--user`, `--port`, `--key`, `--password`, `--host-key`, `--all` |
| `list`           | List all nodes                |                                                                                                                |
| `events`         | Show a node's events (deploy steps, join failures, SSH updates) | `[node-id-or-ip]`                                               |
| `describe`       | Show node details             | `[id]`                                                                                                         |
| `cordon`         | Stop scheduling new workloads on a node | `[id]`                                                                               |
| `drain`          | Cordon a node and move its workloads elsewhere | `[id]`                                                                        |
| `uncordon`       | Put a drained node back into service | `[id]`                                                                                  |
| `vm-host enable` | Make a node a VM host: install QEMU and set up the bridge its VMs use ([VMs](../guides/vms)) | `NODE`, `--bridge` |
| `vm-host disable` | Make a VM host an ordinary node again, removing the bridge Nimbus created | `NODE`                                          |
| `wireguard-psk enable` | Use a preshared key on the node's WireGuard tunnels with nodes that have it enabled ([Preshared keys](../concepts/security.md#preshared-keys)) | `NODE` |
| `wireguard-psk disable` | Stop using preshared keys on the node's tunnels | `NODE` |
| `ssh-access`     | Let people log in to the node with `nimbus ssh login`, or stop it and revoke every Nimbus account there (administrators; [SSH to nodes](../guides/ssh.md#enabling-a-node)) | `NODE`, `--enable`, `--disable` |
| `ssh-account list` | The Nimbus accounts on the node as it last reported them: username, UID, state (`active`, `locked`, `refused`), the user who has the name now, home, and whether it can be removed (administrators; [Former users' accounts](../guides/ssh.md#former-users-accounts)) | `NODE` |
| `ssh-account remove` | Delete a former user's account from the node, revoked and no user's any longer; an active account, or one Nimbus did not create, is refused. Waits for the node's answer (administrators) | `NODE`, `USERNAME`, `--home` (also delete its home) |
| `delete`         | Delete a node                 | `[id]`                                                                                                         |
| `set-ip`         | Change a node's IP / pinned interface | `[node-id]`, `--ip`, `--interface`, `--regenerate-cert`                                                |
| `gpu-overcommit` | Set GPU overcommit factor     | `[node-id]` `[factor]` (1, 2, 4, or 8); asks first, `--yes` skips that                                          |

A node argument (`NODE`, `[id]`, `[node-id-or-name]`) is the node's ID, its name, or its hostname, which is how a node without a name is listed. A hostname more than one node has is refused, naming the nodes: use the ID then.

There are two ways to get a new agent onto a node, and they differ only in transport, so they are one command with a flag. `agent update` queues the work on the **agent's own task queue**: no SSH credentials, but the agent has to be reachable and the node `ready`. `agent update --ssh` has the control plane connect over **SSH**, which also works when the agent is down, and reissues the node's client certificate while it is there. Reach for the default first and fall back to `--ssh` when an agent is unreachable. An SSH-only flag passed without `--ssh` is refused rather than ignored.

`os update` and `os check` are the operating system's own packages, which have nothing to do with the agent's version — they sat beside it under similar names (`os-update`, `check-updates`) and were easy to confuse.

Like `add`, `update` runs its SSH connection from the **control plane**, not from your machine. It can use a stored SSH profile (`--profile`), and it reaches nodes your machine cannot. A `--key` file is read on your machine and sent to the control plane. The control plane copies the agent binary and a freshly issued client certificate to a private staging directory on the node, installs them owned by root (the certificate goes to `/var/lib/nimbus`, where the agent reads it), and restarts the agent. A non-root SSH user needs passwordless `sudo`. Progress is recorded as node events (`ssh_update_started`, `ssh_update_completed` or `ssh_update_failed`), which `update` prints as they arrive; it exits non-zero if any node failed. `update --local` updates the agent on the machine you run it on, without SSH.

`os update` runs a full OS package upgrade (`apt-get dist-upgrade` / `dnf upgrade`) on the node through its agent — it does not use SSH. On apt, `dist-upgrade` rather than `upgrade` is what keeps a kernel and its prebuilt driver modules together: a plain or `--with-new-pkgs` upgrade installs the new kernel but keeps back the NVIDIA module that needs the old one removed, leaving the GPU without a driver after the reboot. The update check simulates the same command (`apt-get -s dist-upgrade` / `dnf upgrade --assumeno`), so the node's count is the packages it would upgrade (on dnf a new kernel counts, as it is installed beside the running one), and `node describe` (and the node page in the dashboard) lists separately the new packages it would install and the ones it would **remove**: read those before running `os update`. Phased updates still roll out gradually, and held packages (`apt-mark hold`) stay held. If the upgrade requires a reboot (for example a new kernel), the node transitions to the `needs_reboot` state until an administrator reboots it manually; the agent never reboots on its own. Such a node keeps its workloads and takes tasks as usual (agent and OS updates, logs, reboot, VMs), but gets no newly placed workload and cannot become a VM host, or stop being one, until it restarts. `agent update --all` and `os update --all` act on every `ready` or `needs_reboot` node. A node runs one upgrade at a time: a second request while one is running fails with "an OS update is already running on this node". The upgrade reports its own result when it ends; if it ends without doing so, the next heartbeat marks the task failed and queues an update check, so the node's counts and reboot flag still reflect what was installed.

Because the upgrade can take several minutes, the task reports a `running` status while it is in progress (visible in the node's task list in the UI and via `nimbus task list`, which shows every unfinished task and the 100 that ended last, among those you may read). When it finishes, the package-manager output is stored on the task result — inspect it with `nimbus task show <task-id>`. Tasks are kept for 7 days after they finish (`completed_at`), log fetches and status refreshes for 10 minutes. How an OS update, an agent update or a reboot ended stays in `nimbus node events` after that, as `os_update`, `agent_update` or `reboot`, with `_failed` added when it failed. For an agent update or a reboot, that says it was started: the agent reports before it restarts.

The upgrade does not run inside the agent. The agent writes a short shell script, starts it as a transient systemd unit (`nimbus-os-update`) and goes back to its other work. The script runs the upgrade, captures the log, and calls the agent binary back with `--finish-os-update` to report the result, request a reboot if one is needed, and re-count what is still outstanding.

This matters because the upgrade includes nimbus's own packages: installing them restarts `nimbus-agent`, and an upgrade running inside the agent's control group would be killed with it, leaving `dpkg` half-configured and the node offline. Detached, the upgrade survives the restart, and because it reports for itself the task still completes — the agent that started it does not have to be alive at the end. On a control plane the upgrade also restarts `nimbus-api`, so the callback retries for a few minutes and, failing that, leaves the result in `/var/lib/nimbus/pending-results` for the agent to deliver on its next start.

Before starting, the agent records which nimbus services are running, and the callback restarts any the upgrade stopped — naming them on the task result. Releases up to 0.7.0 stopped **and disabled** these services on every upgrade, so a node upgrading from one of them would otherwise be left offline, and off at the next boot too; the callback and the new package's post-install script both repair that. A service an administrator had already stopped is not started, because it was not in the pre-upgrade snapshot.

`stop` and `start` are a pair. `stop` goes through the node's own task queue: the agent reports the node **offline** and then stops itself, so the control plane shows the stop immediately instead of discovering a stale heartbeat. The machine keeps running and so do its workloads — containers carry on serving, and Nimbus simply stops managing the node. Because the workloads are no longer reported, they show as `unreachable` while the node is stopped.

`start` cannot use the task queue: there is no agent left to take a task. The control plane opens an SSH connection itself, like `node add` and `node update`, so it can use a stored SSH profile (`--profile`) and reach nodes your machine cannot; a non-root SSH user needs passwordless sudo. It runs `systemctl enable --now nimbus-agent`, which also repairs a node whose unit was left disabled and keeps the agent across reboots. Progress is recorded as node events (`ssh_start_started`, `ssh_start_completed`, `ssh_start_failed`), which `start` prints as they arrive; it exits non-zero if any node failed. The node returns to `ready` on its next heartbeat.

`add`, `start` and `agent update --ssh` connect only to a server they recognize by its SSH key: one the node's agent reported, or the one you accept when asked. `--host-key SHA256:...` answers in advance, for scripts; `--host-key accept` takes any server, and is the only value that goes with `--all`. See [Knowing the server](../concepts/security.md#knowing-the-server).

### Taking a node out of service

Four commands sound similar and do different things:

| Command  | What happens to the machine          | What happens to its workloads                                                  | Getting back                                         |
|----------|--------------------------------------|--------------------------------------------------------------------------------|------------------------------------------------------|
| `cordon` | Keeps running, agent keeps reporting | Left alone; nothing new is placed here | `node uncordon` |
| `drain`  | Keeps running, agent keeps reporting | Moved to other nodes by the orchestrator that owns them                        | `node uncordon`                                      |
| `stop`   | Keeps running; only the agent stops  | Keep running, but are reported `unreachable` because nothing is reporting them | `node start` (over SSH)                              |
| `reboot` | Restarts                             | Come back as the runtime restarts them                                         | Automatic — the node reports `ready` when it is back |
| `delete` | Untouched                            | Left as they are                                                               | Re-add the node                                      |

`cordon` is the gentler of the two: the node stops receiving new work and keeps everything it already has. Use it when you want a node to wind down naturally, or ahead of a window where you would rather it did not pick anything up.

`drain` is the one for planned maintenance. It marks the node `cordoned`, so Nimbus places nothing new on it, and asks every orchestrator the node belongs to to drain it: Docker Swarm sets the node's availability to `drain` and Kubernetes evicts its pods, so **the workloads move to other nodes** rather than stopping. The order goes to the swarm manager or the cluster's control node, not to the node being drained.

Cluster membership is untouched — the node stays in the swarm or cluster — which is what makes `node uncordon` enough to undo it. Workloads that moved are not moved back; the orchestrators simply start placing work there again. A node whose workloads belong to no orchestrator keeps running them: there is nowhere for them to move.

Cordoning is independent of a node's status, so a cordoned node still reports `ready` and can be rebooted, updated or stopped like any other.

`stop` is the one to reach for when a machine needs to be left alone for a while (hardware work, a noisy neighbour, a node you want out of the cluster without deleting it). Nimbus lets go of the node entirely, and nothing is scheduled on it because it is offline.

`set-ip` records a node's new address and pins the interface the agent watches for future changes. For the **control-plane** node, a new address also reissues the API's TLS certificate, which lists the addresses it was issued for. It is signed by the existing CA and swapped in without a restart, so agents and already-downloaded connection configs keep trusting it. `--regenerate-cert` does so even when the address did not change. A certificate of your own (`tls_cert`) is never replaced: the command warns that it must cover the new address. See [Handling Dynamic Node IPs](../guides/node-dynamic-ip).

The agent also checks for available OS package updates automatically once per day and reports the counts back to the control plane. `nimbus node list` shows an `UPDATES` column (total, with the security subset in parentheses; `-` means the node has not reported a check yet), and the node detail view shows the same along with when it was last checked. Each check also looks for a pending reboot (`/var/run/reboot-required`, or `dnf needs-restarting -r`), so packages installed outside `os update` — by `unattended-upgrades` or by hand — still put the node in `needs_reboot`. Nothing is installed automatically — use `os update` when you want to apply them.

## nimbus vm

VMs on VM hosts; see [VMs](../guides/vms).

| Subcommand | Description | Key Flags |
|------------|-------------|-----------|
| `create`   | Create a VM on a VM host and start it | `--name`, `--node` (placed on a VM host that fits when omitted), `--image` (default `ubuntu-24.04`; or an https URL to a qcow2 or raw image, plain, `.xz` or `.gz`), `--size` or `--cpu`/`--memory`, `--disk` (default `20G`), `--ssh-key`, `--ssh-profile` (repeatable), `--cloud-init`, or `--profile` for the image, size, disk, keys and cloud-init of a VM profile |
| `list`     | List VMs, with their profile, addresses, how to log in and, while they run, what they use | `-o json` |
| `describe` | Show a VM's details | `VM` |
| `start`    | Start a stopped VM | `VM` |
| `stop`     | Shut a VM down; the guest gets 60 s before it is stopped hard | `VM` |
| `restart`  | Stop and start a VM | `VM` |
| `resize`   | Change a VM's vCPUs and memory, or grow its disk; a running VM restarts, after you confirm, and the VM leaves its profile | `VM`, `--size` or `--cpu`/`--memory`, `--disk`, `--yes` |
| `apply-profile` | Give VMs the vCPUs, memory and disk (only growing) of a VM profile, and link them to it; running VMs that change restart, after you confirm | `PROFILE VM [VM...]`, `--yes` |
| `delete`   | Delete a VM and its disk, after typing its name | `VM`, `--yes` |
| `logs`     | The end of a VM's serial console | `VM`, `-n LINES` |
| `images`   | The images a VM takes by name | |
| `sizes`    | The sizes a VM can take (whole vCPUs) | |

## nimbus vm-profile

What a VM is created with, by name; see [VM profiles](../guides/vms.md#vm-profiles).

| Subcommand | Description | Key Flags |
|------------|-------------|-----------|
| `create`   | Create a VM profile | `--name` (required), `--image` (default `ubuntu-24.04`), `--size` or `--cpu`/`--memory`, `--disk` (default `20G`), `--ssh-key`, `--ssh-profile` (repeatable), `--cloud-init` |
| `list`     | List VM profiles with their VMs | `-o json` |
| `describe` | Show a VM profile's details (never its cloud-init) | `PROFILE` |
| `update`   | Change what a profile gives; its VMs are not touched and show as outdated | `PROFILE`, the flags of `create` but `--name`, `--no-cloud-init` |
| `delete`   | Delete a profile no VM uses | `PROFILE` |

## nimbus swarm

| Subcommand  | Description          | Key Flags                                   |
|-------------|----------------------|---------------------------------------------|
| `create`    | Create a swarm group | `--name` (required), `--lb`, `--cloudflare` |
| `add-node`  | Add node to swarm    | `--swarm` (required), `--node` (required)   |
| `list`      | List swarms          |                                             |
| `delete`    | Delete a swarm       | `[id]`, `--force`                           |

## nimbus docker

```bash
nimbus docker --swarm SWARM [--node NODE] -- [docker arguments]
```

Runs the `docker` installed on this machine on the manager of a swarm (name or ID), or on another of its nodes, through the Nimbus API, and returns its exit code. The node does not have to be reachable from this machine. It needs the `admin` level on the swarm. See [docker through Nimbus](../guides/swarms-and-load-balancing.md#docker-through-nimbus).

## nimbus container

| Subcommand       | Description           | Key Flags                                                                                                                                                   |
|------------------|-----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `create`         | Create a container    | `--name`, `--image` (required), `--swarm` or `--k8s`, `--size` or `--cpu`/`--memory`, `--replicas`, `--port`, `--domain`, `--volume`, `--env`, `--command`, `--platform`, `--gpu` |
| `scale`          | Scale replicas        | `--id` (required), `--replicas` (required)                                                                                                                  |
| `clone`          | Clone a container     | `--id` (required), `--name`, `--target-swarm`, `--target-k8s`                                                                                                |
| `list`           | List containers        |                                                                                                                                                             |
| `describe`       | Show container details | `[id]`                                                                                                                                                      |
| `delete`         | Delete a container    | `[id]`                                                                                                                                                      |
| `stop`           | Stop a container      | `[id]`                                                                                                                                                      |
| `start`          | Start a container     | `[id]`                                                                                                                                                      |
| `logs`           | Fetch container logs   | `[id]`, `-n` (lines), `-w` (follow)                                                                                                                         |
| `sizes`          | List container sizes  |                                                                                                                                                             |

`--swarm` and `--k8s` on `create`, and `--target-swarm` and `--target-k8s` on `clone`, take an ID or a name.

## nimbus k8s

| Subcommand       | Description                | Key Flags                                                        |
|------------------|----------------------------|------------------------------------------------------------------|
| `create`         | Create a K3s cluster       | `--name` (required), `--nodes` (required, comma-separated), `--ha`, `--lb` |
| `kubeconfig`     | Get kubeconfig, for the `--context` in use | `--name` (required)                              |
| `add-node`       | Add worker node            | `--cluster` (required), `--node` (required)                      |
| `remove-node`    | Remove worker node         | `--cluster` (required), `--node` (required)                      |
| `promote`        | Promote a worker to control-plane | `--cluster` (required), `--node` (required)               |
| `demote`         | Demote a control-plane node back to worker | `--cluster` (required), `--node` (required)      |
| `gpu-plugin upgrade` | Move the NVIDIA device plugin to another release | `--cluster` (required), `--version`, `--chart-version` |
| `list`           | List clusters, with the device plugin release (`GPU PLUGIN`) |                                |
| `delete`         | Delete a cluster           | `[id]`                                                           |

The verbs match `nimbus swarm`, so the same operation is spelled the same way whichever orchestrator it is on. A swarm (`--swarm`) or a cluster (`--cluster`, `[id]`) is its ID or its name.

`gpu-plugin upgrade` moves the NVIDIA device plugin of a cluster with GPU nodes to another release of NVIDIA's chart, resolved from `https://nvidia.github.io/k8s-device-plugin` the same way `gateway lb upgrade --cluster` resolves EasyHAProxy (see [Upgrading the load balancer](#upgrading-the-load-balancer)): no flags for the newest, `--version` for the newest chart shipping that plugin version, `--chart-version` for a chart. It is refused on a cluster without GPU nodes, which runs no plugin. See [GPU nodes](../guides/kubernetes.md#gpu-nodes-and-the-nvidia-device-plugin).

```bash
nimbus k8s gpu-plugin upgrade --cluster CLUSTER_ID                    # newest release
nimbus k8s gpu-plugin upgrade --cluster CLUSTER_ID --version 0.17.0   # a given device plugin version
```

`--lb` deploys EasyHAProxy on the cluster, exactly as `swarm create --lb` does for a swarm. Without it the cluster has no ingress controller, and a manifest's Ingress objects are not served by anything — a valid choice when ingress is handled elsewhere. One can be added or removed later with `nimbus gateway lb set --cluster CLUSTER_ID` and `nimbus gateway lb delete --cluster CLUSTER_ID`.

## nimbus kubectl

```bash
nimbus kubectl --cluster CLUSTER -- [kubectl arguments]
```

Runs the `kubectl` installed on this machine on a cluster (name or ID), through the Nimbus API, and returns its exit code. The cluster does not have to be reachable from this machine. See [kubectl through Nimbus](../guides/kubernetes.md#kubectl-through-nimbus).

## nimbus s3

| Subcommand  | Description            | Key Flags                                                                            |
|-------------|------------------------|--------------------------------------------------------------------------------------|
| `create`    | Deploy RustFS instance | `--name` (required), `--swarm` or `--cluster` (one required), `--volume` (required), `--password`, `--oidc-cert` |
| `list`      | List S3 instances, with the swarm or cluster each runs on |                                                   |
| `delete`    | Delete S3 instance     | `[id]`                                                                               |

## nimbus volume

Every volume operation lives here, including attaching. The volume is the noun;
where it goes is a flag.

| Subcommand  | Description                                   | Key Flags                                                                     |
|-------------|-----------------------------------------------|-------------------------------------------------------------------------------|
| `create`    | Create a volume (NFS, or local with `--local`) | `--name` (required), `--node` (required), `--folder` (required), `--local`, `--swarm`, `--cluster`, `--public-access`, `--public-clients` |
| `update`    | Change who may mount an NFS volume            | `[volume-id]`, at least one of `--swarm`, `--cluster`, `--public-access` (`ro`, `rw` or `none`); `--public-clients` |
| `list`      | List volumes, or what a target has            | `--cluster`, `--container`                                                     |
| `attach`    | Attach to a container or a Kubernetes cluster | `[volume-id]`, `--container` **or** `--cluster` (required), `--path`, `--size` |
| `detach`    | Detach from a container or a cluster          | `[volume-id]`, `--container` **or** `--cluster` (required)                     |
| `delete`    | Delete volume                                 | `[id]`                                                                        |

`attach` takes exactly one target. `--path` is the mount path inside a container and applies only to `--container`; `--size` is the claim size and applies only to `--cluster`, where it defaults to `10Gi` — a claim has to carry a figure, and NFS ignores it.

There is no `--swarm`, for either verb. A volume is a Docker volume on every node of the swarms it is open to, so a Compose stack there can reference `nfs-<volume>` as `external` with nothing to attach first. Kubernetes is the exception: the claim is per-cluster and exists only once attached. See [Volumes](../guides/volumes).

`--swarm` and `--cluster` (IDs or names, repeatable or comma-separated) are the swarms and clusters whose nodes may mount an NFS volume. Without them, `create` uses those its node is in. `update` replaces the list given and leaves the other; `--swarm ""` empties it. See [Swarms and clusters](../guides/volumes.md#swarms-and-clusters).

`--public-access ro|rw` also exports an NFS volume to `--public-clients` (comma-separated CIDRs or addresses), root-squashed; `none` takes it away. `update` replaces the clients and waits for the node to apply the export. See [Public access](../guides/volumes.md#public-access).

`list` with no flags shows every volume, with who may mount it under `NODES`. `--cluster` shows what is attached to a cluster and the claim each provides; `--container` shows what is mounted in a container and where. Detaching from a cluster waits for the cluster's answer and reports it: Kubernetes will not complete the deletion while a pod still mounts the claim.

## nimbus secret / nimbus config

Values services read by name instead of carrying them in a compose file or manifest. The two commands are the same; a secret's value is stored encrypted and never shown, a config's can be read back. See [Secrets and Configs](../guides/secrets).

| Subcommand  | Description                                              | Key Flags                                                                                          |
|-------------|----------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| `create`    | Create one on a swarm, or on a cluster in a namespace    | `--name` (required), `--swarm` **or** `--cluster` (required), `--namespace`, `--from-file`, `--from-literal` |
| `list`      | List them, with the services using each                  |                                                                                                    |
| `describe`  | Show one (never a secret's value)                        | `[id-or-name]`, `--value` (config only: print the value)                                           |
| `update`    | Replace the value and redeploy the services using it     | `[id-or-name]`, `--from-file`, `--from-literal`                                                    |
| `delete`    | Delete one no service uses                               | `[id-or-name]`                                                                                     |

Without `--from-file` or `--from-literal`, the value is read from stdin.

## nimbus service

A **service** is a deployed workload bundle: a Docker Compose stack on a swarm, or a Kubernetes manifest on a cluster. Both are managed with the same commands.

| Subcommand  | Description                                       | Key Flags                                                                                |
|-------------|---------------------------------------------------|-------------------------------------------------------------------------------------------|
| `deploy`    | Deploy a compose stack, or apply a k8s manifest    | `--file` (required), `--swarm` **or** `--cluster` (required), `--name`, `--env`, `--volume` |
| `list`      | List services                                     |                                                                                             |
| `describe`  | Show service details (a manifest's Secret values read `<redacted>`; a compose file is shown as stored) | `[id-or-name]`                                       |
| `stop`      | Stop a service                                    | `[id-or-name]`                                                                              |
| `start`     | Start a service                                   | `[id-or-name]`                                                                              |
| `delete`    | Delete a service                                  | `[id-or-name]`                                                                              |
| `logs`      | Fetch logs from a service                         | `[id-or-name]`, `-n` (lines), `-w` (follow), `--workload` (one workload)                     |

Every command that takes a service accepts its ID or its name (`nimbus service logs vintagestory`); the ID is tried first.

### Service logs

A service is many workloads — a stack becomes one Docker service per Compose entry, a manifest becomes whatever it declares — and neither `docker` nor `kubectl` tails all of them at once. `service logs` reads each one and tags every line with the workload it came from:

```bash
$ nimbus service logs svc-1a2b -n 20
[web] 172.17.0.1 - GET / 200
[web] 172.17.0.1 - GET /api 200
[db]  LOG:  database system is ready
```

`--workload` narrows the read to one workload, and its output is passed through untagged, exactly as `docker service logs` or `kubectl logs` would print it:

```bash
nimbus service logs svc-1a2b --workload web
```

The name to pass is the one in the Compose file (`web`, not `mystack_web`) or the workload's name in the manifest; on Kubernetes `namespace/name` and `kind/name` also work when a manifest declares the same name twice. Only objects that can have logs are read — a Service, ConfigMap or Ingress is skipped. A workload that cannot be read reports its error in place, so one crash-looping pod does not hide the rest of the stack.

A swarm service that runs with a TTY (`tty: true`, as game servers with a console often do) is read the only way Docker allows, raw, and the terminal's colour codes and `\r\n` line endings are removed, so its logs read as plain text in the CLI and the UI.

### Compose stacks and Kubernetes manifests

`--swarm` makes the file a Docker Compose file, deployed as a stack on that swarm. `--cluster` makes it a Kubernetes manifest, applied with `kubectl` on the cluster's control node; it may hold several documents separated by `---`. A service targets one or the other, never both.

`nimbus service list` names the difference in the `KIND` column — `compose` or `manifest` — with the swarm or cluster in `TARGET`:

```
ID            NAME       KIND      TARGET          REPLICAS  STATUS
svc-2878de16  vllm-lite  compose   swarm-3f1d5a37  2         running
svc-91a0c4e2  api        manifest  cl-7f2b18d0     3         running
```

In the web UI the same distinction is a badge on each row, and the deploy screen asks which target you mean before it asks for the file.

**What Nimbus records.** A manifest can declare anything — Deployments, Ingresses, CRDs — so there is no label or name to watch it by. Nimbus records the objects `kubectl` reports applying, and that record is what everything else works from:

- **Monitoring** checks those objects by name. Kinds that run pods (Deployment, StatefulSet, DaemonSet, Job) report ready against desired, so a service is `running` only once its workloads are ready and `pending` while they roll out (`api has 1/3 ready`). Anything else counts as present or missing; an object that has gone missing makes the service `error`, because Nimbus applied it and something else removed it.
- **Re-applying** the same service — `deploy` again with the same name, or editing it in the UI — applies the new manifest and deletes the objects it no longer declares. Only objects Nimbus recorded applying are ever deleted, which is the safe form of `kubectl apply --prune`: that one selects by label and is well known for removing more than intended.
- **`stop`** deletes the objects but keeps the manifest, so `start` re-applies it. **`remove`** deletes the objects and the service record.

**Using an NFS volume.** The two backends reference a Nimbus volume differently, and the web UI's deploy screen can insert either snippet at the cursor for any existing volume.

On a swarm, Nimbus creates a Docker volume on the node named `nfs-<volume>`, so a compose file refers to it as external. A compose file is a single YAML document, and Docker ignores top-level `x-` keys, so an anchor can live there and be aliased by every service that wants the mount:

```yaml
volumes:
  nfs-media:
    external: true

x-nfs-media: &nfs-media
  - nfs-media:/data/media

services:
  web:
    image: nginx
    volumes: *nfs-media
```

On a cluster, attaching a volume (`POST /v1/kubernetes/clusters/{id}/volumes`) applies a PersistentVolume and a claim named `nfs-<volume>`. Reuse there is **by claim name**: every workload naming the same claim gets the same share, across documents and across services. YAML anchors cannot help across documents — each document has its own anchor namespace, so an anchor defined before a `---` is not visible after it — but they still save repetition within one document:

```yaml
spec:
  template:
    spec:
      containers:
        - name: app
          volumeMounts:
            - &mnt-media
              name: media
              mountPath: /data/media
        - name: sidecar
          volumeMounts:
            - *mnt-media
      volumes:
        - name: media
          persistentVolumeClaim:
            claimName: nfs-media
```

A volume gains its claim when it is attached to the cluster — `nimbus volume attach <volume-id> --cluster <id>`, or the **NFS Volumes** card on the cluster page. `nimbus volume list --cluster <id>` shows what is attached.

Mounting a claim that was never attached is the quiet failure worth knowing about: `kubectl apply` **succeeds**, and the pods then sit unschedulable waiting for a claim that does not exist. Nimbus reports Kubernetes' own reason on the service (`Deployment/api in default has 0/2 ready: persistentvolumeclaim "nfs-test" not found`), and the web UI offers **Attach and add** so the claim is created before the manifest names it. On a swarm the equivalent failure is loud: the deploy itself fails with Docker's error.

`describe` prints the manifest and the recorded objects, and the UI lists them under **Applied objects** — which is what is really in the cluster, as opposed to what the manifest asks for.

## nimbus manifest

| Subcommand  | Description               | Key Flags                               |
|-------------|---------------------------|-----------------------------------------|
| `apply`     | Provision from manifest   | `--file` (required), `--env`, `--prune`      |
| `remove`    | Remove the resources a manifest declares | `[name]` or `--file`, `--env`, `--purge` |
| `list`      | List saved manifests      |                                              |
| `status`    | Show a saved manifest's status | `[name]`                                |

`remove` keeps the manifest record, so the same manifest can be applied again. `--purge` deletes the record as well, once its resources are gone. There used to be a separate `manifest delete` that did the second thing, which left two verbs for the same act where one was quietly more destructive.

## nimbus ssh

Log in to nodes with your own account, through the Nimbus API. See [SSH to nodes](../guides/ssh.md#logging-in). `nimbus ssh` alone shows the help; anything that is not a subcommand is refused as an unknown command.

```bash
nimbus ssh login worker-1
nimbus ssh login worker-1 -- uptime
nimbus ssh login -i ~/.ssh/work_ed25519 worker-1 -- -L 8080:localhost:80
nimbus --context prod ssh config > ~/.ssh/config.d/nimbus-prod   # then: ssh prod-worker-1
```

| Subcommand | Description | Key Flags |
|------------|-------------|-----------|
| `login`    | Log in: signs a 5-minute certificate for your key and runs your ssh through `nimbus ssh proxy`. Anything after `--` goes to ssh after the host | `NODE`, `-i <private key>` |
| `list`     | The nodes you can log in to: name (`-` when it has none), hostname and ID, with your Linux username and roles | |
| `proxy`    | Relay stdin and stdout to a node's sshd: ssh's `ProxyCommand` | `NODE` |
| `config`   | Print `~/.ssh/config` entries for plain ssh, scp, rsync and VS Code: host `<context>-<node>`, a fresh certificate from `nimbus ssh cert` at every connection. Only prints ([Plain ssh, scp, rsync and VS Code](../guides/ssh.md#plain-ssh-scp-rsync-and-vs-code)) | `[NODE...]`, `-i <key or .pub in ssh-agent>`, `--prefix`, `--nimbus <path>` |
| `cert`     | Sign a 5-minute certificate and write it to `~/.nimbus/ssh/<context>/NODE-cert.pub` (0600), with the node's host keys; quiet on success. What the `config` entries run | `NODE`, `-i <key or .pub in ssh-agent>` |

## nimbus ssh role

SSH roles: what a person's account on a node gets when they log in (administrators only). See [SSH to nodes](../guides/ssh.md#ssh-roles).

| Subcommand | Description                                   | Key Flags                                                  |
|------------|-----------------------------------------------|------------------------------------------------------------|
| `list`     | List roles                                    |                                                            |
| `get`      | Show a role, with its init script             | `<id\|name>`                                               |
| `create`   | Create a role                                 | `<name>`, `--sudo`, `--group` (repeatable), `--shell`, `--port-forwarding`, `--init-script <file>` |
| `update`   | Change what a role gives (not its name)       | `<id\|name>`, `--sudo`, `--group`, `--shell`, `--port-forwarding`, `--init-script <file>`, `--no-init-script` |
| `delete`   | Delete a role (refused while a scope names it) | `<id\|name>`                                               |

`update` changes only what is given; `--group` replaces the groups. The built-in `user` and `admin` cannot be changed or deleted.

## nimbus ssh-profile

Manage SSH profiles — named, reusable SSH credential sets stored encrypted in the database. Sensitive data (private keys, passwords) is encrypted using the control plane's CA key.

| Subcommand  | Description                                                     | Key Flags                                                                  |
|-------------|-----------------------------------------------------------------|----------------------------------------------------------------------------|
| `create`    | Create an SSH profile                                           | `--name` (required), `--user`, `--port`, `--key`, `--password`, `--from`   |
| `update`    | Change the user or port, or replace the key or password         | `<id\|name>`, `--user`, `--port`, `--key`, `--password`                    |
| `list`      | List SSH profiles, with the profile each one inherits from      |                                                                            |
| `delete`    | Delete an SSH profile (refused while others inherit from it)    | `<id\|name>`                                                               |

At least one of `--key` (path to private key file) or `--password` is required, unless `--from` is given. The `--key` flag reads the file and stores its content encrypted — the original file is not needed afterward. Without `--user` and `--port` the profile uses `root` and `22`.

**Inheriting.** Profiles often share a key or password and differ only in the user. `--from <profile>` creates one that uses another profile's key and password instead of storing its own: they are referred to, not copied. Its user and port are the original's unless `--user` and `--port` are given. Only one level: a profile that inherits cannot be inherited from. Creating one needs `use` on the original, since it gives access to the same key; with `use` on the inheriting profile, a user can then use it without a grant on the original. A profile others inherit from cannot be deleted: the error names them.

**Replacing credentials.** `update` changes only what is given. A new key or password replaces the stored one, is never shown, and is used at once by the profiles that inherit from it. A profile that inherits has no key or password of its own (replace them on the original), and what it inherits from cannot be changed: create another profile instead.

```bash
# Create a profile with an SSH key
nimbus ssh-profile create --name prod-servers --user deploy --key ~/.ssh/id_ed25519

# Create a profile with password auth
nimbus ssh-profile create --name staging --user root --password secret123

# A profile with the same key for another user
nimbus ssh-profile create --name prod-ubuntu --from prod-servers --user ubuntu

# Rotate the key: prod-ubuntu uses the new one too
nimbus ssh-profile update prod-servers --key ~/.ssh/id_ed25519_new

# List profiles (sensitive data is never shown)
nimbus ssh-profile list

# Delete a profile
nimbus ssh-profile delete sshp-a1b2c3d4
```

SSH profiles are referenced in manifests via `ssh.profile`:

```yaml
nodes:
  web1:
    ip: 192.168.1.10
    ssh:
      profile: prod-servers
      host_key: SHA256:...     # the server's SSH fingerprint
```

## nimbus certificate

Manage TLS certificates for SNI-based multi-domain serving. Certificates are stored in the
database and served immediately — no restart required. The default WireGuard IP cert
(the control plane's, e.g. `10.120.50.1`) is built-in and cannot be deleted.

The load balancers of the swarms (`--swarm`) and clusters (`--cluster`) a certificate names
serve it too; no other load balancer gets it or its key, and one that names none is served by
none. On a swarm, on 443 for the services routed to their domains; on a cluster, as the TLS
Secret `nimbus-cert-<domain>` in each `--namespace` that exists, for an Ingress to name in
`spec.tls`. Naming a swarm or cluster needs `use` on it. See HTTPS with your own certificates for a
[swarm](../guides/swarms-and-load-balancing.md#https-with-your-own-certificates) and a
[cluster](../guides/kubernetes.md#https-with-your-own-certificates).

| Subcommand | Description              | Key Flags                                                      |
|------------|--------------------------|----------------------------------------------------------------|
| `list`     | List certificates, with the load balancers serving them, their namespaces and Secret name |   |
| `create`   | Create a TLS certificate | `--domain` (required), `--cert` (required), `--key` (required), `--ca`, `--namespace` (repeatable, default `default`), `--swarm`, `--cluster` (repeatable, ID or name) |
| `update`   | Change the swarms and clusters serving it | `[id]`, `--swarm`, `--cluster` (each given replaces its list; `""` empties it) |
| `delete`   | Delete a certificate     | `[id]`                                                         |

```bash
# Add a Let's Encrypt certificate for a public domain
nimbus certificate create \
  --domain nimbus.example.com \
  --cert /etc/letsencrypt/live/nimbus.example.com/fullchain.pem \
  --key  /etc/letsencrypt/live/nimbus.example.com/privkey.pem

# Add a certificate with a custom CA (for internal PKI)
nimbus certificate create \
  --domain internal.example.com \
  --cert /path/to/cert.pem \
  --key  /path/to/key.pem \
  --ca   /path/to/ca.pem

# Serve it on the load balancers of swarm web and cluster prod
nimbus certificate update cert-a1b2c3d4 --swarm web --cluster prod

# List all certificates
nimbus certificate list

# Delete a certificate
nimbus certificate delete cert-a1b2c3d4
```

See [Exposing OIDC/OAuth2 Publicly](../guides/oidc-public-proxy) for a full setup guide.

## nimbus dns

| Subcommand  | Description                    | Key Flags    |
|-------------|--------------------------------|--------------|
| `import`    | Resolve the install's zone on this device, through the control plane's LAN address (Linux with systemd-resolved, or macOS; sudo; before systemd 258 it needs `dnsmasq-base`) | |
| `remove`    | Stop resolving an install's zone on this device; also removes what `nimbus dns create` of older versions set up | `--install` (default: the install the context reaches) |
| `list`      | The installs' zones imported on this device | |

`import` needs the install to have a name. `list`, and `remove --install <name>`, work on this device alone and need no context. A WireGuard tunnel to the install routes the same address, so while it is up the answers are the nodes' WireGuard addresses, and the LAN's once it is down. See [The install's DNS zone](../concepts/networking.md#on-a-persons-device).

## nimbus wg

Reach the API over WireGuard from your own device, as an access peer of the control plane. See [WireGuard access for operators](../guides/wireguard-access).

| Subcommand      | Description | Key Flags |
|-----------------|-------------|-----------|
| `keygen`        | Generate a device's key pair, offline (needs no configured context). Keeps the private key in `~/.nimbus/wg-<name>.key` (mode `0600`, never overwritten) and prints the public key | `--name` |
| `enroll`        | Enroll your device with the key `keygen` kept; writes its complete WireGuard config (default `./<name>.conf`) and a nimbus context `~/.nimbus/wg-<name>.json` (API at the control plane's WireGuard address, CA embedded, no credentials). Needs `nimbus:network:*:enroll` | `--name`, `--file`, `--endpoint` |
| `enroll-others` | Enroll a device for another user from their public key; writes the config with `<paste your private key>` in place of the private key, and the context beside it (`<name>.json`). Needs `nimbus:network:*:enroll-others`; the user must hold `enroll` | `--user`, `--name`, `--public-key`, `--file`, `--endpoint` |
| `list`          | Your devices, or everyone's with `enroll-others` | |
| `revoke`        | Remove a device: `<id>`, or the name of one of your own devices | |

A device name is 1 to 15 lowercase letters, digits and hyphens: it names the config file, and `wg-quick` names the interface after it. No command overwrites a file; `--file` is the config's path (`--output` is the global table/JSON switch). `--endpoint host:port` is the control plane's address as this device reaches it, kept with the device; without it the config takes the API's `wireguard_public_endpoint`, else the node's address, and the command notes when that works on the LAN only.

```bash
nimbus wg keygen --name laptop
nimbus wg enroll --name laptop                  # or --endpoint vpn.example.com:51820
sudo install -m 600 laptop.conf /etc/wireguard/ && sudo wg-quick up laptop
nimbus --context wg-laptop configure --api-url https://<CONTROL_PLANE_WG_IP>:8443 --access-key KEY --secret-key SECRET
nimbus --context wg-laptop node list
```

## nimbus gateway

| Subcommand  | Description                          | Key Flags            |
|-------------|--------------------------------------|----------------------|
| `status`    | Show the routing table               |                      |
| `lb set`    | Deploy the load balancer, or change its variables | `--swarm` **or** `--cluster`, `--env`, `--env-file`, `--unset-env` |
| `lb env`    | Show its variables, the stats password included | `--swarm` **or** `--cluster` |
| `lb delete` | Delete the load balancer             | `--swarm` **or** `--cluster` |
| `lb upgrade`| Move it to another EasyHAProxy release | `--swarm` **or** `--cluster`, `--version`, `--chart-version` |
| `lb list`   | List load balancers                  |                      |

The load balancer (EasyHAProxy) is what the gateway routes through, so it is managed here rather than under `nimbus swarm` — `nimbus swarm create --lb` still deploys one at creation time.

`lb list` shows every load balancer, on swarms and clusters alike, with the one it serves:

```bash
$ nimbus gateway lb list
ID              NAME                 SERVES            NODE      PORT   VERSION              STATUS  REASON
lb-edge-9f2a    easyhaproxy-sw-1     swarm-1a2b        node-1    80     6.4.0                active
lb-k8s-3c71     easyhaproxy-k8s-p1   cls-ccf2d1c4      node-4    31080  6.4.0 (chart 2.0.7)  active
```

`REASON` says why the last deploy or upgrade failed. `VERSION` is the EasyHAProxy release it runs, with the Helm chart on a cluster. A load balancer deployed before Nimbus recorded it shows `-` until its first upgrade.

Both backends work the same way: a load balancer exists when it was asked for — `swarm create --lb`, `k8s create --lb`, or `lb set` later — and `lb delete` takes it away. Removing one leaves the workloads running; what stops is the ingress in front of them.

### Load balancer variables

EasyHAProxy is configured with [environment variables](https://opensource.byjg.com/docs/devops/docker-easy-haproxy/reference/environment-variables), the same on a swarm and on a cluster. Nimbus stores the ones you set, encrypted, and applies them again on every upgrade:

```bash
nimbus gateway lb set --swarm SWARM_ID --env EASYHAPROXY_SSL_MODE=strict
nimbus gateway lb set --cluster CLUSTER_ID --env-file lb.env
nimbus gateway lb set --cluster CLUSTER_ID --unset-env EASYHAPROXY_SSL_MODE
nimbus gateway lb env --cluster CLUSTER_ID
```

On a load balancer that is already there, `lb set` changes the variables named and leaves the others. EasyHAProxy restarts to take them, so expect a few seconds without ingress. `--env-file` is a file of `KEY=VALUE` lines, and keeps a password out of the shell history; `--env` wins over the same variable in it. Deleting the load balancer deletes its variables.

In the dashboard, **Variables** on the swarm's or cluster's page edits them.

**The stats password.** EasyHAProxy serves a stats page on port 1936, with the login `HAPROXY_USERNAME` (`admin` unless set) and `HAPROXY_PASSWORD`. A new load balancer gets a generated password unless you give one; `lb env` shows it. One deployed before this keeps what it had until you set a password:

- **Swarm:** the two ports are published only while `HAPROXY_PASSWORD` is set, on every node of the swarm.
- **Cluster:** the two ports are open on the node EasyHAProxy runs on, and without `HAPROXY_PASSWORD` the chart's own password is `password`. Set one.

Port 11936 serves EasyHAProxy's [dashboard](https://opensource.byjg.com/docs/devops/docker-easy-haproxy/guides/dashboard). The page itself opens without a login; its data comes from port 1936, which asks for it. The browser only lets the page read that data when `HAPROXY_STATS_CORS_ORIGIN` is the address you open the dashboard at, such as `http://10.0.0.5:11936`.

`HAPROXY_STATS_ENABLE=false` turns both ports off. The login travels over plain HTTP, so keep these ports to networks you trust.

`lb set` and `lb env` need `admin` on the swarm or cluster. On a cluster the values are in the Secret `nimbus-lb-env` of the namespace `easyhaproxy`, which Kubernetes also shows to `operate`; on a swarm they are in the service, as Docker shows it to whoever may use the manager's Docker.

What is refused:

- `EASYHAPROXY_DISCOVER`, `EASYHAPROXY_LABEL_PREFIX`, `EASYHAPROXY_BASE_PATH`, `HAPROXY_STATS_PORT` and `POD_NAMESPACE`, which Nimbus or the chart depends on
- an empty `HAPROXY_PASSWORD`, which would serve the stats without a login
- variables on a cluster whose chart is older than 2.0.13, and moving one that has variables to such a chart: upgrade the load balancer first, or remove its variables
- variables where the agent of the swarm manager or control node is older than this feature: update it with `nimbus node agent update`

Host ports, the service type, persistence and resource limits are chart values, not variables, and cannot be set here. On a cluster, variables replace any `valuesContent` you had put in the `HelmChart` yourself.

### Upgrading the load balancer

`lb upgrade` moves a load balancer to another EasyHAProxy release in place:

```bash
nimbus gateway lb upgrade --swarm SWARM_ID                        # newest release
nimbus gateway lb upgrade --cluster CLUSTER_ID --version 6.4.0    # a given EasyHAProxy version
nimbus gateway lb upgrade --cluster CLUSTER_ID --chart-version 2.0.7
```

Releases are resolved from the EasyHAProxy chart index at `https://opensource.byjg.com/helm`, so the control plane needs to reach it:

| Flags | A cluster gets | A swarm gets |
|---|---|---|
| none | the newest chart, running the EasyHAProxy it ships | the newest EasyHAProxy image |
| `--version V` | the newest chart that ships `V` | the image `byjg/easy-haproxy:V` |
| `--chart-version C` | chart `C`, running the EasyHAProxy it ships | refused: a swarm runs the image |
| both | chart `C`, refused unless it ships `V` | refused |

A version no chart ships is refused, so a typo never reaches a node.

- **Swarm:** `docker service update --image` on the `nimbus-easyhaproxy` service, run on the swarm's current manager. Variables, ports, labels, mounts and the DNS service stay as they are. The service restarts, so expect a few seconds without ingress.
  The service is also kept on managers (`node.role==manager`): EasyHAProxy reads the swarm through the Docker of the node it runs on, and on a worker it exits with "This node is not a swarm manager". New load balancers get this placement when they are created; one deployed before it gets it on its next upgrade.
- **Cluster:** the `HelmChart` gets the chart version, and K3s's Helm controller runs the `helm upgrade` with the same variables. Nimbus waits until the cluster runs that chart, so an install Helm could not do ends in `error`, with what Helm said. The image always follows the chart, so the two cannot drift apart.

The load balancer reads `upgrading` while the task runs, then `active` with the new version, or `error` with the version that still runs if the upgrade failed; it can be upgraded again from `error`. New load balancers are pinned to the newest release when they are created; without access to the chart index they deploy unpinned, as before.

Upgrading needs an agent that knows the `upgrade_lb` task: update the swarm manager or the cluster's control node with `nimbus node agent update` first.

## nimbus iam

| Subcommand  | Description               | Key Flags                                     |
|-------------|---------------------------|-----------------------------------------------|
| `get-token` | Get JWT token (HMAC auth) |                                               |
| `login`     | Login with password       | `--email` (required), `--password` |
| `whoami`    | Who you are signed in as, your Linux account, your groups and every scope you hold | |

#### Passwords

The `iam` commands ask for a password they need, without showing it. In a script, where there is nobody to ask, pass it on stdin with the same flag ending in `-stdin`:

```bash
nimbus iam login --email you@example.com --password-stdin < password.txt
nimbus iam user create --email dev@example.com --current-password-stdin < my-password.txt
```

`--password` and `--current-password` also take it directly, but then it stays in your shell history. Stdin holds one password: a script that gives `set-password` both passes the other one as a flag.

`--current-password` is **your own** password, never that of the user you are changing. It is needed only when the CLI signs in with an API key and you have a password, or to change your own password.

`login`, `get-token` and `whoami` act on whoever runs the command rather than on a resource, so they stay at the top. Everything else is grouped by the thing it manages.

Managing users, groups, scopes and clients needs an administrator. A user can manage their own keys, password and list their own groups. See [Who can manage users](../guides/iam.md#who-can-manage-users).

### nimbus iam user

| Subcommand     | Description               | Key Flags                                       |
|----------------|---------------------------|--------------------------------------------------|
| `create`       | Create a user             | `--email` (required), `--name`, `--admin`, `--current-password` |
| `list`         | List users, with their Linux username and UID |                              |
| `update`       | Update email, name or Linux username | `<user-id>` (arg), `--email`, `--name`, `--linux-username` (until the user's first login to a node) |
| `delete`       | Delete a user             | `<user-id>` (arg)                                |
| `set-password` | Set user password and end the user's sessions | `--user-id` (required), `--password` (the new one), `--current-password` |
| `set-scopes`   | Replace a user's direct scopes | `--user` (required), `--scope` (repeatable) **or** `--file` |
| `scopes`       | Print a user's direct scopes as a JSON list | `--user` (required)          |

### nimbus iam key

| Subcommand | Description           | Key Flags                 |
|------------|-----------------------|---------------------------|
| `create`   | Generate API key pair | `--user-id` (required), `--expires` (last day, `YYYY-MM-DD`), `--allowed-ip` (address or network, repeatable), `--current-password` |
| `list`     | List a user's keys, their limits and last use | `--user-id` (required)    |
| `revoke`   | Revoke an API key     | `--user-id` (required), `--key-id` (required) |

### nimbus iam ssh-key

The SSH public keys a user logs in to nodes with. See [SSH to nodes](../guides/ssh.md#your-ssh-keys).

| Subcommand | Description                 | Key Flags                                                   |
|------------|-----------------------------|-------------------------------------------------------------|
| `list`     | List a user's SSH keys      | `--user` (administrators; default: you)                     |
| `add`      | Add an SSH public key       | `--file` (the `.pub` file, required), `--label` (required), `--user` |
| `remove`   | Remove an SSH key           | `<key-id>` (arg), `--user`                                  |

### nimbus iam group

| Subcommand   | Description                   | Key Flags                                              |
|--------------|-------------------------------|--------------------------------------------------------|
| `list`       | List all groups               |                                                        |
| `create`     | Create a group                | `--name` (required), `--description`, `--scope` (repeatable) |
| `delete`     | Delete a custom group         | `<group-id>` (arg)                                     |
| `update`     | Rename a group or change its description | `--group` (required), `--name`, `--description` |
| `members`    | List the users in a group     | `--group` (required)                                   |
| `set-scopes` | Replace a group's scope list  | `--group` (required), `--scope` (repeatable) **or** `--file` |
| `scopes`     | Print a group's scopes as a JSON list | `--group` (required)                           |

`--file` reads a JSON list of scope strings, the same list `scopes` prints (`-` reads standard input); it cannot be combined with `--scope`. See [Scopes as a JSON file](../guides/iam.md#scopes-as-a-json-file).

### nimbus iam scope

| Subcommand   | Description                        | Key Flags                              |
|--------------|------------------------------------|----------------------------------------|
| `list`       | List all registered ARN scopes     |                                        |
| `register`   | Register a new scope               | `--scope` (required), `--description`  |
| `unregister` | Remove a registered scope          | `<scope>` (arg)                        |

### nimbus iam client

Manage OAuth2 clients used by external services (Grafana, ArgoCD, Nextcloud, etc.) to authenticate via Nimbus SSO.

| Subcommand | Description               | Key Flags                                                      |
|------------|---------------------------|----------------------------------------------------------------|
| `list`     | List all OAuth2 clients   |                                                                |
| `create`   | Create an OAuth2 client   | `--name` (required), `--redirect-uri` (required, repeatable)  |
| `delete`   | Delete an OAuth2 client   | `<id>` (arg — use the `ID` column from `list`, not Client ID) |

The `create` command prints the **Client ID** and **Client Secret**. The secret is shown only once — save it immediately.

```bash
# Register a client for Grafana
nimbus iam client create \
  --name grafana \
  --redirect-uri "https://grafana.example.com/login/generic_oauth"

# Register a client with multiple redirect URIs
nimbus iam client create \
  --name argocd \
  --redirect-uri "https://argocd.example.com/auth/callback" \
  --redirect-uri "https://argocd-staging.example.com/auth/callback"

# List all clients
nimbus iam client list

# Delete a client (use the ID column, not the client_id)
nimbus iam client delete oac-abc123
```

### nimbus iam user-group

| Subcommand | Description                   | Key Flags                                |
|------------|-------------------------------|------------------------------------------|
| `list`     | List a user's groups          | `--user` (required)                      |
| `add`      | Add user to a group           | `--user` (required), `--group` (required), `--current-password` (for the `admin` group) |
| `remove`   | Remove user from a group      | `--user` (required), `--group` (required)|

## nimbus audit

| Subcommand | Description                                                                  | Key Flags                         |
|------------|------------------------------------------------------------------------------|-----------------------------------|
| `list`     | What was changed, by whom, and who signed in, newest first (administrators only) | `--user`, `--resource`, `--limit` |

See [Audit log](../concepts/security.md#audit-log) for what is recorded.

## nimbus cleanup

Force-clean a resource stuck in error state.

```bash
nimbus cleanup [resource-type] [resource-id]
```

Valid resource types: `instance`, `cluster`, `s3`, `loadbalancer`, `swarm`, `volume`.
