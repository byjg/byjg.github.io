---
sidebar_position: 2
sidebar_label: "Reference"
title: "Manifest Reference"
---

# Manifest Reference

The manifest system lets you declare your entire infrastructure in a single YAML file. DockNimbus provisions resources in dependency order, handles idempotent re-applies, detects configuration drift, and can prune orphaned resources.

## CLI Usage

```bash
# Apply a manifest
nimbus manifest apply --file infra.yaml

# Apply with variable substitution
nimbus manifest apply --file infra.yaml --env S3_PASSWORD=secret --env NODE_IP=10.0.0.1

# Apply and prune resources that were removed from the manifest
nimbus manifest apply --file infra.yaml --prune

# Tear down all resources declared in the manifest
nimbus manifest remove --file infra.yaml
```

### Flags

| Flag | Description |
|------|-------------|
| `--file` | Path to the manifest YAML file (required) |
| `--env` | Variable substitution in `KEY=VALUE` format (repeatable) |
| `--prune` | Delete resources owned by this manifest that are no longer declared (requires `name`) |

## Manifest Structure

A manifest has the following top-level sections, each optional. Resources are provisioned in this order and removed in reverse:

```
nodes -> volumes -> swarms -> secrets and configs -> kubernetes -> s3 -> compute -> services
```

### `name`

An optional identifier for the manifest. Required when using `--prune` to track resource ownership.

- Must be 63 characters or less
- Only alphanumeric characters and hyphens allowed

```yaml
name: my-infrastructure
```

### `nodes`

Bare metal machines to register as DockNimbus nodes. Each node is provisioned via SSH — the agent binary is installed, an mTLS certificate is issued, and WireGuard is configured automatically.

```yaml
nodes:
  web1:
    ip: 192.168.1.10
    name: web-server-1        # Optional display name
    ssh:
      profile: prod-servers   # Use a stored SSH profile (recommended)
      host_key: ${WEB1_HOST_KEY}  # The server's SSH fingerprint (see below)
      # user: root            # SSH user (default: root)
      # key: ~/.ssh/id_rsa    # SSH private key path (default: auto-detect)
      # password: ${PASS}     # Password auth (alternative to key)
      # port: 22              # SSH port (default: 22)

  web2:
    ip: 192.168.1.11
    ssh:
      profile: prod-servers
      host_key: ${WEB2_HOST_KEY}
```

The alias (e.g. `web1`, `web2`) is used to reference this node in other sections. On re-apply, existing nodes matching the IP are skipped.

#### Recognizing a new server

An apply runs with nobody to ask, so it must be told which server it is about to send credentials to. `ssh.host_key` is the fingerprint this prints on the server:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
# 256 SHA256:... root@web1 (ED25519)
```

The fingerprint is not a secret: write it in the manifest, or pass it with `--env`. When a new server has no `host_key`, or answers with another key, the apply stops before deploying any node and names every such server with its fingerprint. `host_key: accept` connects to whatever answers; use it only where the key cannot be known in advance. Nodes that exist already are not connected to, and need no `host_key`.

#### SSH Profiles

SSH profiles are named credential sets stored encrypted in the database. They solve the problem of the API server not having access to your local SSH keys when processing manifests server-side.

Create a profile once:

```bash
nimbus ssh-profile create --name prod-servers --user deploy --key ~/.ssh/id_ed25519
```

Then reference it in any manifest:

```yaml
ssh:
  profile: prod-servers
```

Inline SSH fields (`user`, `port`, `key`, `password`) override profile values when both are set. If only `profile` is specified, all credentials come from the stored profile. A profile created with `--from` uses the key and password of the profile it inherits from, so a manifest names it like any other.

See the [CLI Reference](../../reference/cli) for full details.

### `volumes`

NFS volumes hosted on a node. A directory is created and exported via NFS so it can be mounted by containers or Kubernetes clusters.

```yaml
volumes:
  data-vol:
    node: web1                 # Node alias from the nodes section
    folder: /srv/nimbus/data   # Path on the node
  pg-data:
    node: web1
    folder: /srv/nimbus/pg
    local: true                # Not exported: workloads using it run on web1
  media:
    node: web1
    folder: /srv/nimbus/media
    swarms: [web]              # Only their nodes may mount it (aliases)
    kubernetes: [prod]
    public_access: ro          # Also export to these networks (ro or rw), root-squashed
    public_clients:
      - 203.0.113.0/24
      - 198.51.100.7
```

Volumes are immutable after creation — changing the `node`, `folder` or `local` of an existing volume will produce an error to prevent accidental data loss. See [Local volumes](../volumes.md#local-volumes).

`swarms` and `kubernetes` are the swarms and clusters whose nodes may mount an NFS volume, and `apply` makes them exactly that. They must cover every resource of the manifest that uses the volume. Without them, a new volume is open to the swarms and clusters its node is in and to those whose resources in the manifest use it; on later applies these are only added, and a volume open to all nodes stays so. See [Swarms and clusters](../volumes.md#swarms-and-clusters).

`public_access` and `public_clients` can change too: changing them on an existing volume re-exports it, and `apply` waits for the node to take the new export. Removing them takes the public export away. See [Public access](../volumes.md#public-access).

### `swarms`

Docker Swarm clusters. The first node becomes the manager; additional nodes join as workers.

```yaml
swarms:
  prod:
    nodes: [web1, web2]
    lb: true                   # Deploy EasyHAProxy load balancer
    # cloudflare:              # Optional external DNS
    #   token: ${CF_TOKEN}
    #   domain: example.com
```

On re-apply, node membership is reconciled — nodes added to the list are joined and nodes removed from the list are evicted.

### `s3`

RustFS S3-compatible object storage instances deployed to a swarm. See [S3 Storage](../s3-storage).

```yaml
s3:
  store1:
    swarm: prod                # Swarm alias, or instead:
    # k8s: cluster1            # Kubernetes cluster alias; the volume must be in its volumes
    volume: data-vol           # Volume alias for persistent storage
    password: ${S3_PASSWORD}   # Root secret key, at least 8 characters (generated if omitted)
    # oidc_cert: public-cert   # Optional certificate alias: enables console SSO through Nimbus
```

### `certificates`

TLS certificates, by alias, as with `nimbus certificate create`. The load balancers of the swarms and clusters listed serve them, and no other: on a swarm for any service routed to the domain, on a cluster as the TLS Secret `nimbus-cert-<domain>` in each namespace listed that exists. See HTTPS with your own certificates for a [swarm](../swarms-and-load-balancing.md#https-with-your-own-certificates) and a [cluster](../kubernetes.md#https-with-your-own-certificates).

```yaml
certificates:
  public-cert:
    domain: chat.example.lan
    cert: ./chat.example.lan.crt   # Path to the certificate PEM
    key: ./chat.example.lan.key    # Path to the private key PEM
    # ca: ./ca.pem                 # Optional CA certificate PEM
    # namespaces: [default, apps]  # Namespaces on the clusters (default: default)
    # swarms: [web]                # Swarm aliases whose load balancers serve it
    # kubernetes: [dev-k8s]        # Cluster aliases whose load balancers serve it
```

A certificate that lists no swarm or cluster is served by no load balancer. The swarms and clusters are added once they exist; a certificate already registered keeps where else it was served. A domain already registered is otherwise reused as it is: changing `namespaces` later needs the certificate deleted and applied again.

### `secrets` and `configs`

[Secrets and configs](../secrets) that services read by name. Both sections have the same fields:

```yaml
secrets:
  db_password:                 # the name services use
    swarm: prod
    value: ${DB_PASSWORD}      # nimbus manifest apply --env DB_PASSWORD=...
  api-key:
    k8s: cluster1
    namespace: web
    file: ./api-key.txt        # read by the CLI

configs:
  nginx-conf:
    swarm: prod
    file: ./nginx.conf

services:
  app:
    swarm: prod
    compose:
      services:
        web:
          image: nginx:latest
          secrets: [db_password]
      secrets:
        db_password:
          external: true
```

| Field | Description |
|-------|-------------|
| `swarm` or `k8s` | Swarm or cluster alias it is created on |
| `namespace` | Namespace on the cluster. Default: `default` |
| `value` | The value. A secret's must come from a variable: written in the file, it would be stored with the manifest. Quotes, `#` and line breaks in the variable are kept |
| `file` | A file on the machine running the CLI, up to 500 KB, binary or not |
| `external` | `true` to use one the manifest did not create |

- **Applying again** updates only the values that changed, and redeploys the services using them.
- **A file is sent by the CLI only.** Applying from the dashboard keeps the value the secret has.
- **A name already in use** by a secret the manifest did not create stops the apply before anything changes. Mark it `external: true` to use it as it is.
- The manifest owns what it creates: `--prune` and `nimbus manifest remove` delete it, after the services that use it.

### `kubernetes`

K3s Kubernetes clusters. The first node becomes the control plane; additional nodes join as agents.

```yaml
kubernetes:
  dev-k8s:
    nodes: [web1, web2]
    lb: true                   # Deploy EasyHAProxy, which serves the cluster's Ingress objects
    ha: true                   # Enable HA with embedded etcd (required for promote/demote)
    volumes:                   # NFS volumes to attach as PV + PVC
      data-vol: 1Gi
    manifests:                 # Inline K8s resources applied after the cluster is ready
      - apiVersion: apps/v1
        kind: Deployment
        metadata:
          name: web-app
        spec:
          replicas: 1
          selector:
            matchLabels:
              app: web-app
          template:
            metadata:
              labels:
                app: web-app
            spec:
              containers:
                - name: app
                  image: nginx:latest
                  ports:
                    - containerPort: 80
```

`lb` is asked for, as with `nimbus k8s create --lb`. Without it the cluster has no ingress controller, and nothing serves its Ingress objects, including the ones containers on the cluster generate (`ingressClassName: easyhaproxy`). That is the right shape when ingress is handled elsewhere.

Adding `lb: true` to an existing cluster and applying again deploys the load balancer. Removing it, or setting it to `false`, never takes one away: that is done on purpose, with `nimbus gateway lb delete --cluster <id>`.

| Field | Description |
|-------|-------------|
| `nodes` | Node aliases — first is control plane, rest are workers |
| `lb` | Deploy EasyHAProxy, which serves the cluster's Ingress objects (default: `false`). See above |
| `ha` | Enable HA mode with embedded etcd (default: `false`). Required for promoting workers to control-plane. Uses more resources than single-server (SQLite) mode |
| `volumes` | Map of volume alias to PVC size — creates NFS-backed PersistentVolume and PersistentVolumeClaim |
| `manifests` | Inline Kubernetes resources, applied once the cluster is ready as the service `<cluster>-manifests` (see below) |

On re-apply, cluster node membership is reconciled (the control plane node cannot be removed).

The inline `manifests` become one service, named `<cluster>-manifests`, the same as `nimbus service deploy --cluster` would create: the agent on the cluster's control node applies them with the kubectl K3s ships, so the machine running the API needs no kubectl. The service shows in `nimbus service list` with its status. Nimbus records the objects it applied, so applying again deletes the ones no longer in the list, and `nimbus manifest remove` removes them before the cluster, external clusters included. Applying waits for the service to run, so the compute and services that follow can rely on what it created.

### `containers`

Containers deployed to either a Docker Swarm or a Kubernetes cluster. Specify exactly one of `swarm` or `k8s`.

```yaml
containers:
  web-app:
    swarm: prod                # Deploy to Docker Swarm
    image: byjg/static-httpserver
    size: small
    replicas: 1
    domain: app.example.com
    ports:
      - "80:8080"              # host:container
    volumes:
      - data-vol:/data         # volume-alias:mount-path
    env:
      - TITLE=soon
      - "MESSAGE=Keep In Touch"
    command: ["nginx", "-g", "daemon off;"]

  k8s-app:
    k8s: dev-k8s               # Deploy to Kubernetes cluster
    image: nginx:latest
    size: medium
    ports:
      - "80:80"
```

| Field | Description |
|-------|-------------|
| `swarm` | Swarm alias to deploy to (mutually exclusive with `k8s`) |
| `k8s` | Kubernetes cluster alias to deploy to (mutually exclusive with `swarm`) |
| `image` | Container image |
| `size` | A [size](../../reference/sizes), shorthand for `cpu` and `memory` (default: `small`) |
| `cpu` | CPU limit in cores, e.g. `0.5` (instead of `size`) |
| `memory` | Memory limit, e.g. `512M`, `2G` (instead of `size`) |
| `replicas` | Number of replicas (default: 1) |
| `domain` | Custom domain for the container (routed via load balancer) |
| `ports` | Port mappings in `"host:container"` format |
| `volumes` | Volume mounts in `"volume-alias:/mount/path"` format |
| `env` | Environment variables in `KEY=VALUE` format |
| `command` | Container command as an array (e.g. `["sh", "-c", "echo hello"]`) |
| `platform` | Target platform constraint (e.g. `arm64`) |
| `gpu` | Number of NVIDIA GPUs to request (default: 0) |

On re-apply, changes to `image`, the CPU or memory limits, `domain`, `ports`, `env`, `command`, or `volumes` are detected and the container is recreated. Replica count changes are applied in-place via scaling.

### `services`

Docker Compose stacks deployed to a swarm. Services are always re-deployed on apply (idempotent).

```yaml
services:
  my-stack:
    swarm: prod
    compose:
      services:
        web:
          image: nginx:latest
          ports:
            - "80:80"
        redis:
          image: redis:alpine
    env:
      - KEY=value
    volume-mappings:
      - compose-name: data     # Volume name inside compose definition
        volume: data-vol       # Manifest volume alias
```

| Field | Description |
|-------|-------------|
| `swarm` | Swarm alias to deploy to |
| `compose` | Inline Docker Compose content (services, networks, volumes, etc.) |
| `env` | Environment variables passed to the compose stack |
| `volume-mappings` | Maps compose volume names to manifest volume aliases for NFS-backed storage |

## External Resources

Any node, volume, swarm, Kubernetes cluster, secret, or config can be marked as `external: true` to reference an existing resource by name instead of creating it. External resources:

- Must already exist in the API (looked up by the manifest alias as the resource name; a node also by its hostname, how a node without a name is listed)
- Are never created, modified, or deleted by `apply` or `remove`
- Are never pruned by `--prune`
- Can be referenced by other sections (e.g. containers can target an external swarm)

```yaml
nodes:
  web1:
    external: true

volumes:
  shared-data:
    external: true

swarms:
  prod:
    external: true

kubernetes:
  cluster1:
    external: true
    volumes:                   # Volumes and manifests can still be applied
      shared-data: 1Gi
    manifests:
      - apiVersion: apps/v1
        kind: Deployment
        ...

containers:
  web-app:
    swarm: prod                # Uses the external swarm
    image: nginx:latest
    size: small
```

This is useful when:
- Infrastructure is shared across multiple manifests (e.g. nodes managed by one manifest, apps by another)
- You want to deploy workloads to existing swarms or clusters without managing their lifecycle
- Teams are separated — infra team manages nodes/swarms, app team manages containers/services

`external: true` is mutually exclusive with resource-specific fields. For example, an external node cannot have `ip` or `ssh` fields, and an external swarm cannot have `nodes` or `lb` fields.

## Variable Substitution

Any `${VAR}` in the manifest is replaced before parsing. Variables are resolved in order:

1. `--env` flags passed to the CLI
2. OS environment variables

```yaml
nodes:
  web1:
    ip: ${NODE1_IP}
    ssh:
      profile: prod-servers   # SSH credentials from stored profile
      host_key: ${NODE1_HOST_KEY}
```

```bash
nimbus manifest apply --file infra.yaml --env NODE1_IP=10.0.0.1 --env NODE1_HOST_KEY=SHA256:...
```

Variables can also be used with inline SSH credentials (without profiles):

```yaml
nodes:
  web1:
    ip: ${NODE1_IP}
    ssh:
      user: ${SSH_USER}
      password: ${NODE1_PASS}
      host_key: ${NODE1_HOST_KEY}
```

Unresolved variables become empty (not treated as an error), so optional fields can reference variables that may not be set.

## Idempotent Apply

Running `nimbus manifest apply` multiple times is safe:

- **Nodes**: Skipped if the IP already exists and the node is ready
- **Volumes**: Skipped if already active; errors if `node` or `folder` changed
- **Swarms/Kubernetes**: Skipped if they exist; node membership is reconciled (adds missing, removes extra)
- **Secrets and configs**: Updated only if the value changed, redeploying the services that use them
- **S3**: Skipped if already exists
- **Compute**: Skipped if unchanged; recreated if configuration drifted; scaled if only replicas changed
- **Services**: Always re-deployed (compose stacks are inherently idempotent)

## Pruning

When using `--prune`, DockNimbus tracks which resources belong to a manifest by tagging them with the manifest `name`. Resources that are tagged with the manifest name but no longer declared in the YAML are deleted in reverse dependency order:

```
services -> secrets and configs -> compute -> kubernetes -> s3 -> swarms -> volumes -> nodes
```

This is useful when you remove a section from your manifest and want the corresponding resources cleaned up automatically.

```bash
# First apply creates web-app and api-server
nimbus manifest apply --file infra.yaml --prune

# Later, remove api-server from the YAML and re-apply
# --prune will delete the orphaned api-server container
nimbus manifest apply --file infra.yaml --prune
```

## Removal

`nimbus manifest remove` tears down all resources declared in the manifest in reverse dependency order. Unlike `--prune`, it removes everything in the manifest, not just orphans.

The manifest record is kept, so it can be applied again. Add `--purge` to delete the record too, once its resources are gone.

```bash
nimbus manifest remove --file infra.yaml --env S3_PASSWORD=secret
```

Variable substitution flags are still needed on removal if the manifest contains variables (the file must parse successfully).

## Full Example

See [manifest-example.yaml](manifest-example.yaml) for a complete working example.
