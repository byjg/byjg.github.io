---
sidebar_position: 6
sidebar_label: "Services"
title: "Docker Compose Services"
---

# Docker Compose Services

Deploy Docker Compose stacks to a Docker Swarm. Services are deployed as Docker Swarm stacks and can reference NFS volumes from DockNimbus.

## Deploy a service

```bash
nimbus service deploy \
  --name my-stack \
  --swarm SWARM_ID \
  --file docker-compose.yml
```

For images in a private registry, see [Private images](swarms-and-load-balancing.md#private-images).

### With environment variables

```bash
nimbus service deploy \
  --name my-stack \
  --swarm SWARM_ID \
  --file docker-compose.yml \
  --env DB_HOST=postgres \
  --env DB_PASSWORD=secret
```

Values passed with `--env` are stored encrypted with the service, and never returned. For passwords and tokens, use a [secret](secrets) instead: the compose file declares it `external` and never holds the value.

With `--cluster`, the manifest is applied with your own rights on the cluster: see [Services on a cluster](iam.md#services-on-a-cluster).

### Stacks that reach the node

Docker runs a stack as its own administrator, so these take `admin` on the swarm, or the action `swarm:docker`. With `operate` they are refused, and the message names them:

- mounting a folder or a socket of the node (a bind mount), also as a volume with `driver_opts`;
- a volume driver other than `local`, a network driver other than `overlay`, or the network `host`;
- `cap_add`, `credential_spec`, `devices`, `privileged`, `security_opt`, or a namespace set to `host`;
- `env_file`, and secrets or configs with `file:`, which read files of the manager node;
- a variable in the source of a mount, or in the name of a volume or network;
- `--env` for `PATH`, `HOME`, `DOCKER_*` and `LD_*`, which change what the `docker` command does.

Use a [volume](volumes) for data and a [secret or config](secrets) for files. A stack that names a Nimbus volume itself (`name: nfs-mydata`) needs `use` on that volume, as one mapped with `--volume` does.

Whoever operates a stack can start and stop it whatever it holds, but deploying or updating it is checked again. Stacks deployed before this check existed are not affected until then.

### With volume mappings

Map Compose volume names to DockNimbus NFS volumes:

```bash
nimbus service deploy \
  --name my-stack \
  --swarm SWARM_ID \
  --file docker-compose.yml \
  --volume data:VOL_ID
```

Where `data` is the volume name in your `docker-compose.yml` and `VOL_ID` is the DockNimbus volume.

## Stop and start

`SERVICE` in the commands below is the service's ID (`svc-...`) or its name; the ID is tried first.

Stop a service (removes the stack from Docker, preserves config in DockNimbus):

```bash
nimbus service stop SERVICE
```

Start a stopped service (redeploys from the stored compose file):

```bash
nimbus service start SERVICE
```

## List, describe, and remove

```bash
nimbus service list
nimbus service describe SERVICE
nimbus service delete SERVICE
```

`describe` prints the service as the API returns it. For a manifest service, every value of a Kubernetes `Secret` (under `data` and `stringData`) is shown as `<redacted>`; keys, metadata and the other objects are shown as stored, and `applied_objects` lists what the manifest created. A compose file is shown **as stored**, including any value written in its `environment:`: keep those in [Secrets and Configs](secrets) instead.

A manifest read back this way can be edited and sent again (`PUT`, the web UI's editor, or a redeploy under the same name): each `<redacted>` is replaced by the stored value of the same key of the same Secret. To change a value, write the new one in its place. A `<redacted>` under a renamed Secret, a new key, or outside a Secret is refused, and nothing is applied.

## Service status and replicas

`nimbus service list` shows the live state of each stack as observed on the swarm:

```
ID          NAME      SWARM       REPLICAS  STATUS   REASON  CREATED
svc-xxxxxx  my-stack  swarm-xxxx  3         running          2026-07-06T12:00:00Z
```

- **REPLICAS** is the number of tasks actually running across the stack's services (not the desired count from the compose file).
- **STATUS** starts as `pending` when a deploy is queued and only becomes `running` once the agent on the swarm manager confirms the stack's tasks are up. If tasks fail or the stack disappears from the swarm, the status changes to `error` or `not_found` with the reason in **REASON**.

The agent on each swarm manager watches its workloads continuously (Docker events plus a periodic sync) and pushes changes to the API with its heartbeat, so the CLI and the web UI reflect real state within roughly the heartbeat interval (10 seconds by default) — including for services deployed through manifests. A service whose node stops sending heartbeats is marked `error` with reason `node offline`.

### Drift

A service you stopped through DockNimbus, but which is running on the swarm anyway, is reported as `drifted` rather than being quietly changed to `running`. That happens when someone scales the stack back up directly in Docker: what DockNimbus recorded and what the swarm is doing no longer agree, and neither is assumed to be the one you meant.

Resolve it whichever way you intended:

- `nimbus service stop SERVICE` enforces the recorded state and stops it again.
- `nimbus service start SERVICE` adopts what is running, and the status returns to `running`.

Doing nothing is also fine — the status stays `drifted`, and if the stack later stops on its own it goes back to `stopped` by itself.
