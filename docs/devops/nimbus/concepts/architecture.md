---
sidebar_position: 1
sidebar_label: "Architecture"
title: "Architecture"
---

# Architecture

```
User --> nimbus CLI (HMAC/JWT) --> nimbus-api (control plane, TLS)
                                    |
                                    +--> nimbus-agent (on each node, mTLS)
                                    |       +-- Docker Swarm
                                    |       +-- K3s clusters
                                    |       +-- RustFS (S3)
                                    |       +-- WireGuard tunnel
                                    |
                                    +--> SQLite (state)
                                    +--> WireGuard (encrypted mesh)
```

## Components

| Component | Description |
|-----------|-------------|
| **nimbus-api** | Control plane REST API server. Listens on `:8443` with TLS (auto-generated or user-provided certs). Stores state in SQLite (WAL mode). Manages node registration, task queuing, certificate issuance, and WireGuard IP allocation. |
| **nimbus-agent** | Node agent installed on every managed machine. Authenticates to the API via mTLS with per-node client certificates. Sends heartbeats every 10 seconds (including CPU, memory, and disk metrics). Polls for and executes tasks: Docker Swarm operations, K3s install/join, NFS exports, WireGuard configuration. |
| **nimbus** | CLI client for operators. Authenticates via HMAC-signed requests (access/secret key pair) or JWT bearer tokens. |

## Communication

### API ↔ Agent (mTLS)

Each agent gets a unique client certificate signed by the API's CA during the node join process. The agent's node ID is embedded in the certificate's CommonName. All agent-to-API traffic uses mutual TLS over WireGuard.

The agent communicates through these endpoints:
- **POST /v1/internal/heartbeat** — periodic health reports with hardware metrics, plus the workload statuses (container and compose-stack state, running replica counts, error reasons) observed by the agent's Docker/Kubernetes watchers. Normally only what changed since the previous heartbeat is sent, so heartbeats stay small; every five minutes the agent sends every status instead. That full report is what corrects a status the API never applied — since the agent otherwise reports only changes, a status that was dropped would never be sent again on its own. In a swarm only a manager reports workload statuses and counts, for the whole swarm: Docker lists services only on managers, so a worker skips that step. The agent asks Docker on each heartbeat, so a node that is promoted or demoted changes without a restart. In a Kubernetes cluster only the control node the API names in its heartbeat answer (`controls_cluster`) reports workload statuses and counts, for the whole cluster, and only while k3s runs there as a server (the `k3s` systemd unit; workers run `k3s-agent` and cannot run kubectl). A second server stays quiet, apart from the cluster's node list that every server reports so the API can move control off a lost control node; when it does, the new control node starts watching and the old one stops, without a restart
- **GET /v1/internal/tasks/`{nodeId}`** — poll for pending tasks to execute
- **POST /v1/internal/tasks/`{taskId}`/result** — report task completion or failure
- **GET /v1/internal/tunnel** — upgraded to a connection that stays open, through which the API reaches the Docker or K3s API of that node. The agent opens it, and opens it again when it drops

### CLI ↔ API (HMAC / JWT)

The CLI signs each request with HMAC using the secret key from `nimbus configure`. Alternatively, users can authenticate with username/password via `nimbus iam login` to get a JWT token.

### Node ↔ Node (WireGuard)

All inter-node traffic (Docker Swarm gossip, K3s API, NFS mounts, S3) flows through a full-mesh WireGuard VPN. The API server assigns overlay IPs from [a subnet of the install's own](../reference/configuration.md#the-nodes-subnet) and distributes peer configurations to all nodes.

See [Networking](networking) for a detailed IP interaction map.

## Task Queue

The API doesn't connect directly to nodes. For what it has to do on them, it queues tasks (e.g., `swarm_init`, `k3s_install_server`, `setup_nfs_export`) which agents poll for and execute asynchronously. Task results are reported back via the API, which updates resource state accordingly. An agent keeps each result on disk (`/var/lib/nimbus/pending-results`, readable by root only) until the API has it, and sends it again if the API was unreachable, also after a restart: a task that has run does not run again because its result was lost.

## State

All state is stored in a single SQLite database (WAL mode) on the API server. There is no external database dependency. The database tracks nodes, swarms, clusters, containers, volumes, certificates, tasks, and resource tags.
