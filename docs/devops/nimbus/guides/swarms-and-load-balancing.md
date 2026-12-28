---
sidebar_position: 5
sidebar_label: "Swarms & Load Balancing"
title: "Docker Swarms & Load Balancing"
---

# Docker Swarms & Load Balancing

Docker Swarms group nodes into a cluster for running containers and services. EasyHAProxy provides automatic load balancing and ingress routing.

## Create a swarm

```bash
nimbus swarm create --name production --lb
```

The `--lb` flag automatically deploys EasyHAProxy as a load balancer.

### Cloudflare integration

```bash
nimbus swarm create --name production --lb \
  --cloudflare /path/to/cloudflare.env
```

The env file should contain `CLOUDFLARE_TOKEN` and `CLOUDFLARE_DOMAIN`.

## Add and remove nodes

```bash
nimbus swarm add-node --swarm SWARM_ID --node NODE_ID
```

The first node becomes the manager; additional nodes join as workers.

A node belongs to one swarm or one Kubernetes cluster at most, never both and never two: a node that is already in another swarm or in a cluster is refused (`409`, naming the group it is in), and so is a VM host. Remove it from there first. The web UI offers only nodes that are ready and in no group.

The join runs on the node in the background. Once it succeeds, the node's local DNS is pointed at the manager for the swarm's domain. If it fails, the node is taken out of the swarm and the swarm keeps its status. The reason is recorded as a `swarm_join_failed` event:

```bash
nimbus node events NODE_ID
```

The most common reason is a Docker daemon that won't start on the node. The event then includes the state of `docker.service` and dockerd's last log line; `journalctl -u docker` on the node shows the rest.

## List swarms

```bash
nimbus swarm list
```

## docker through Nimbus

Run `docker` on the nodes of a swarm without SSH, and without a direct connection to them:

```bash
nimbus docker --swarm production -- service ls
nimbus docker --swarm production -- service logs -f web
nimbus docker --swarm production --node worker-1 -- ps
nimbus docker --swarm production --node worker-1 -- exec -it 3f2a sh
```

Everything after `--` goes to the `docker` installed on your machine. It talks to the swarm's manager, or to the node given with `--node`, which must be in the swarm. Nimbus gives it a temporary socket that only your user can open, and removes it at the end. While the command runs, any other program of your user can use that socket too.

- You need `admin` on the swarm: Docker gives full control of the node. See [Requests to a node's orchestrator](../concepts/security.md#requests-to-a-nodes-orchestrator).
- The agent of that node must be of v0.12.0 or later (`nimbus node agent update NODE`) and connected.
- Paths in `-v` and ports in `-p` are the node's, not your machine's.
- What you create this way is not managed by Nimbus: see [Unmanaged resources](#unmanaged-resources).
- A session ends after one hour with nothing sent either way, after 12 hours in any case, and within seconds when your access is removed. Each request is in the [audit log](../concepts/security.md#audit-log).

## Private images

Nimbus does not store registry credentials yet. A swarm uses the logins of the manager node: log in there as root, the user the agent runs as.

```bash
sudo docker login reg.example.com
```

From then on, containers and stacks deployed with an image of that registry can be pulled by every node of the swarm, which keeps the credentials with the service. After a new password, log in again and update the container or deploy the stack again.

- Log in on **each manager**, since another one may take over. An update from a manager with no login for any registry in use leaves the credentials the service has.
- A stack with images from several registries needs a login for each private one: deploying it again erases the credentials of a registry the manager is not logged in to, when it is logged in to another. The agent's log names such registries, except Docker Hub.
- Docker keeps the password unencrypted in `/root/.docker/config.json`, unless a [credential helper](https://docs.docker.com/reference/cli/docker/login/#credential-stores) is set up. Use an account or token that can only pull.

## Load balancer management

If you didn't use `--lb` at creation time, you can manage the load balancer separately:

```bash
# Deploy EasyHAProxy
nimbus gateway lb set --swarm SWARM_ID

# Show its variables, with the login of its stats page
nimbus gateway lb env --swarm SWARM_ID

# Change some
nimbus gateway lb set --swarm SWARM_ID --env EASYHAPROXY_SSL_MODE=strict

# List load balancers
nimbus gateway lb list

# Delete the load balancer
nimbus gateway lb delete --swarm SWARM_ID

# Move it to the newest EasyHAProxy release, or to --version
nimbus gateway lb upgrade --swarm SWARM_ID
```

EasyHAProxy's settings are environment variables, which upgrades keep; a new load balancer gets a generated password for its stats page. See [Load balancer variables](../reference/cli.md#load-balancer-variables). In the dashboard, use **Variables** next to the load balancer.

An upgrade replaces the image and keeps EasyHAProxy on managers, which it needs to read the swarm; see [Upgrading the load balancer](../reference/cli.md#upgrading-the-load-balancer).

## HTTPS with your own certificates

A certificate registered with `nimbus certificate create` is also served by the load balancer of each swarm it names with `--swarm`, on 443, for any service routed to its domain: a container created with `--domain`, or a Compose stack with EasyHAProxy labels. No other load balancer gets it or its private key, and one that names no swarm or cluster is served by none. Naming a swarm needs `use` on it.

```bash
nimbus certificate create --domain chat.example.lan \
  --cert chat.example.lan.crt --key chat.example.lan.key --swarm web
```

`nimbus certificate update <id> --swarm web --swarm api` changes the list later; a load balancer left out has the certificate removed.

Each manager of a swarm that serves it gets the certificates, since EasyHAProxy may run on any of them, as files in the volume `nimbus-lb-certs`, mounted at EasyHAProxy's certificates folder. Deleting a certificate removes its file. HAProxy picks the certificate whose name matches the one the browser asks for, so a certificate covering several names (SAN) serves all of them.

EasyHAProxy 6.5.2 and later serve a new or changed certificate within a few seconds, without a restart. An older one serves it at its next reload; `nimbus gateway lb upgrade` moves it to the newest release. Load balancers deployed before this feature get the volume with that upgrade, in the same restart.

A Compose stack only needs the routing labels, with `ssl` on the 443 definition; the certificate comes from Nimbus:

```yaml
services:
  web:
    image: nginx
    deploy:
      labels:
        easyhaproxy.http.host: chat.example.lan
        easyhaproxy.http.port: "80"
        easyhaproxy.http.localport: "80"
        easyhaproxy.http.redirect_ssl: "true"
        easyhaproxy.https.host: chat.example.lan
        easyhaproxy.https.port: "443"
        easyhaproxy.https.localport: "80"
        easyhaproxy.https.ssl: "true"
```

Do not also give the stack an `easyhaproxy.*.sslcert` label for the same name: HAProxy would then have two certificates for it.

The same certificates also serve Ingresses on a Kubernetes cluster, as TLS Secrets: see [HTTPS with your own certificates](kubernetes.md#https-with-your-own-certificates) in the Kubernetes guide.

## Gateway status

View the routing table showing how domains are mapped to services:

```bash
nimbus gateway status
```

## Finding services by name

Once the install has a name, a workload's default domain is in the install's DNS zone (e.g. `web-1.production.home.nimbus.internal`), answered by the control plane: see [The install's DNS zone](../concepts/networking.md#the-installs-dns-zone). Make your machine resolve it with:

```bash
nimbus dns import
```

Inside a swarm, containers keep finding each other by service name through Docker's own DNS.

Versions before the zone ran a CoreDNS service, `nimbus-dns`, beside each swarm's load balancer, and `nimbus dns create` pointed a machine at it. Agents remove that service and what it set up on the nodes when they start; `nimbus dns remove` removes it from a machine where `nimbus dns create` ran.

## Unmanaged resources

DockNimbus manages only the resources it created, so anything you deploy straight to Docker stays outside its control. The swarm's detail page in the web UI has an **Unmanaged Resources** panel that shows those services, so a swarm is not a place where things can hide.

Press **Scan** to run it. The scan is manual rather than automatic because each run queues a task on the swarm manager, and its result is never stored — it is a live look at the swarm, accurate as of the moment you pressed the button.

DockNimbus's own services are excluded: containers, the load balancer, local DNS, and every service belonging to a stack deployed through DockNimbus, including stacks whose services carry no DockNimbus label of their own.

The panel is read-only. It shows you what is there; stopping it is still done through Docker, e.g. with [`nimbus docker`](#docker-through-nimbus).

## Delete a swarm

```bash
nimbus swarm delete SWARM_ID          # load balancer and nodes removed first
nimbus swarm delete SWARM_ID --force  # removes the load balancer, every node leaves
```

A swarm that still has containers or services Nimbus manages (that are not terminated) cannot be
deleted: delete them first. The same holds for removing its last node, or deleting that node.

Every member leaves the Docker swarm, and the swarm shows as `deleting` until they all have. A node
whose agent is offline leaves when it comes back, so the swarm is never removed while a node is still
in it. If a leave fails, the swarm stays in `error` with that node still listed; run the delete again once
the node is fixed, and its leave is retried.
Removing the last node with `nimbus swarm remove-node` deletes the swarm the same way.

The swarm's manager cannot be removed while other nodes are in the swarm, with `nimbus swarm
remove-node` or `nimbus node delete`: forced out, it would leave them with no manager. Promote another
node with `nimbus swarm promote`, which demotes the current manager, then remove it.

While a swarm is `deleting`, its name cannot be reused.
