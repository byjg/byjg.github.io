---
sidebar_position: 3
sidebar_label: "Security"
title: "Security Model"
---

# Security Model

DockNimbus uses layered security to protect control plane communication, inter-node traffic, and user authentication.

## mTLS (Agent ↔ API)

Every agent authenticates to the API server using mutual TLS with per-node client certificates.

During node join:
1. A join token is generated containing a one-time secret (SHA-256 hashed in the DB), WireGuard keys, and the CA certificate. Tokens expire after 10 minutes and are single-use.
2. The agent configures WireGuard and calls the join API over the encrypted tunnel.
3. The API validates the token, creates the node record, and issues a client certificate signed by the CA. The certificate's CommonName contains the node ID.
4. The CA cert, client cert, and client key are saved to the data directory on the node.
5. The agent uses these credentials for all subsequent API communication over WireGuard.

A token reserves a WireGuard IP and a peer on the control plane until it is used. If a deploy fails, the token is revoked (removing that peer), and if the join had already created the node record, the node is removed too. The node tears down the WireGuard tunnel it configured. Tokens that expire unused have their peer removed within 5 minutes.

If the host used to run a control plane, the join stops and disables `nimbus-api` and `nimbus-gui` and moves their files (including the old CA key and database) into `pre-join-backup-<timestamp>` directories under `/etc/nimbus` and `/var/lib/nimbus`. The join refuses to run while `nimbus-api` is running on the host.

Certificate revocation is supported via `nimbus node delete`, which revokes the node's certificate.

## SSH (Control Plane → Node)

Every SSH connection to a node, for `nimbus node add`, `nimbus node agent update --ssh` and manifest applies, is opened by the control plane, never by the CLI. SSH profiles keep their private keys and passwords encrypted with the control plane's secrets key (see [Secrets at rest](#secrets-at-rest)); a key passed with `--key` is read on your machine and sent to the control plane over the authenticated API.

### Knowing the server

The control plane sends nothing to a server, no password included, until it recognizes the server's SSH key:

- **A node whose agent has reported its keys**: the agent sends the fingerprints of the machine's SSH host keys when it joins, and in every heartbeat over the node's own certificate. `node start`, `node agent update --ssh` and the same actions in the web UI expect one of them, and ask nothing.
- **A new server, or a node whose agent has not reported them yet** (older agents do not): the CLI and the web UI show the server's fingerprint and ask. Compare it with what this prints on the server itself:

  ```bash
  ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
  ```

  In scripts, give it with `--host-key SHA256:...`. Without it, and with nobody to ask, the command fails and shows the fingerprint.
- **A node that answers with another key** is refused with a warning. It is expected when the machine was reinstalled; otherwise another machine is answering in its place.
- **A manifest** has nobody to ask, so a new node needs [`ssh.host_key`](../guides/manifest/reference.md#recognizing-a-new-server). Nodes that exist already do not.

A server that does not answer within 5 seconds is not asked about: the action starts, and fails with the reason in the node's events if the server is not recognized by then.

Where you have no way to know the key, such as a lab that makes its machines on the spot, `accept` in place of the fingerprint connects to whatever answers.

Files for the node are copied into a private staging directory created with `mktemp` on the node, then installed with `install -o root -g root`, so the agent binary and its certificate are owned by root whatever the SSH user. A non-root SSH user must have passwordless `sudo`, which is checked before anything is copied. Connection attempts time out after 15 seconds.

## Secrets at rest

The control plane encrypts these secrets in its database with AES-256-GCM, under a 32-byte key in `{DataDir}/secrets.key` (permissions: 0600), beside `ca.key`:

- SSH profile private keys and passwords (a profile that inherits another's stores none of its own)
- VM profile cloud-init
- swarm and cluster secrets (configs are stored as they are)
- the WireGuard private key of every node, and of every join token, with the token itself
- the hash of every API key's secret: requests are signed with it, so it works as the key
- swarm join tokens, K3s node tokens and the Cloudflare token of a swarm
- the private keys of the TLS certificates you upload
- the variables of every load balancer, which hold its stats password
- the text of stacks and manifests, with their variables (`--env`)
- the contents of the tasks sent to nodes, which can carry any of the above. Once a task ends, the variables, files, keys and tokens in it are deleted

Configs are **not** encrypted.

Encryption protects a copy of the database, not what the API answers. The values of a stack's or a manifest's `--env` are never returned, only the names of a manifest's. But a stack's compose file is returned as stored to whoever has `read` on the service, with any password written in it, or filled into it from a manifest's `${VAR}`. Put passwords in a [secret](../guides/secrets) instead, which a manifest can [declare](../guides/manifest/reference.md#secrets-and-configs) too.

The database file itself (`nimbus.db`) is readable by its owner only. Users' passwords and refresh tokens are kept as hashes that cannot be used to sign in.

The key is created the first time it is needed. A copy of the database alone reveals none of these values, so **back up `secrets.key` with the database**: without it, nothing above can be read back, every node would need a new WireGuard key, and every API key would have to be replaced. Keep the two copies in different places: whoever has both has every secret.

Symmetric encryption is used because the control plane is the only one that ever encrypts or decrypts these values. It also holds up against a future quantum computer, which would break the RSA, elliptic-curve and X25519 keys a public-key scheme relies on.

Before v0.12.0, these secrets were encrypted with RSA using the CA key, and kept WireGuard private keys as plain text. On start, `nimbus-api` re-encrypts whatever is still in the old form and logs `Sealed N stored secrets with secrets.key`. A value it cannot read is left as it was and logged as a warning; every other value is still upgraded. It then rewrites the database file, since SQLite keeps replaced values in it.

The same start encrypts the API key hashes, tokens, certificate keys and tasks that v0.12.0 and earlier kept as plain text. Nothing else changes: existing API keys keep working. Two things to know:

- **Copies of the database made before still have the plain values.** Delete them, or replace the API keys and tokens if someone else may have had one.
- **An older `nimbus-api` cannot read the encrypted values.** To go back to one, restore the database copy made before the update.

### What the API returns

A swarm's join tokens, a cluster's node token and K3s's admin kubeconfig stay on the control plane: the API uses them to add nodes, and returns them to no one, administrators included. Run `docker swarm join-token` or read `/var/lib/rancher/k3s/server/node-token` on a manager or control node if you need one. The agent's log, which `nimbus node logs` reads, has them as `<redacted>`: a task's output and errors are logged with these credentials, and any private key, taken out.

Up to v0.12.0, anyone with `read` on a swarm or cluster could get them, from `/v1/swarms` or from the result of the task that created it. Updating removes the stored copies, but not those already taken. If people you do not trust with them had `read`, rotate them with `docker swarm join-token --rotate worker`, the same for `manager`, and `k3s token rotate`; the admin kubeconfig's client certificate stays valid until it expires or the cluster's client CA is replaced.

## HMAC Authentication (CLI ↔ API)

CLI requests are signed using HMAC-SHA256. Each request includes:
- An `X-Access-Key` header identifying the key pair
- An `X-Signature` header containing the HMAC signature of the request
- An `X-Timestamp` header for replay protection

API key pairs are generated during `nimbus bootstrap` (for the admin user) or via `nimbus iam key create`.

### API key limits

- **Expiry** (`--expires`, optional): the key is refused after that day. Without it, it does not expire.
- **Allowed addresses** (`--allowed-ip`, optional): the key is refused from any other address. It is the address the control plane sees: the browser's through the Nimbus web UI, but that of any other proxy or NAT in between.
- **Last use**: when and from where, shown by `nimbus iam key list` and the web UI, to find the keys nobody uses. It is written at most once a minute.
- **A key cannot create another key** for a user who has a password: that also takes the password, which the CLI asks for, so a stolen key leaves no other behind once deleted. Creating a user, adding one to the `admin` group, and setting another user's password take it too. A user without a password, such as the administrator `nimbus bootstrap` creates, can: set a password to close this.

The limits also apply to the tokens issued to the key, on the Nimbus API. They are set when the key is created; to change them, create another key. K3s checks tokens by itself: connected directly to a cluster, a token works from any address for its hour.

## JWT Authentication

As an alternative to HMAC, users can authenticate with username and password:

```bash
# Set a password
nimbus iam user set-password --user-id USER_ID

# Login to get a JWT token
nimbus iam login --email admin@example.com

# Use the token (automatically set via NIMBUS_TOKEN env var)
export NIMBUS_TOKEN=<token>
nimbus node list
```

JWT tokens are short-lived (1 hour) and include the user ID, username, admin flag, and the ID of the API key they were issued to, if any.

A token stops working on the Nimbus API before that when what it was issued for ends:

- one issued to an API key, when the key is deleted
- one from a login, when the user's password changes. The user's refresh tokens are revoked too, and an open `nimbus kubectl` or `nimbus docker` session ends within seconds

K3s checks tokens by itself, so `kubectl` connected directly to a cluster takes one until it expires. Changing your own password takes the current one; an administrator can set another user's without it.

### Password guessing

Wrong passwords are counted together for the API, the dashboard and the sign-in page of apps. Right ones are not counted.

| Guesses | Taken at once | Then one more every |
|---------|---------------|---------------------|
| From one address, for one account | 5 | 30 seconds |
| From one address, for any account | 30 | 10 seconds |
| From any address, for one account | 20 | 10 seconds |

Beyond that the answer is `429` with `Retry-After`, and the password is not checked. The last limit does not apply to an address the account signed in from in the last 30 days, so guesses from elsewhere do not keep its owner out. The counts are kept in memory, and restarting the API clears them. API keys are not affected.

An IPv6 address counts as its /64 network. The API sees the browser's address through `nimbus-gui`, but behind another proxy it sees the proxy's, and everyone behind it shares the limits for one address.

## The first administrator

A server without users writes a setup code to `/var/lib/nimbus/setup-code`, which only root can read, and to its log. Creating the first administrator takes that code. It is removed once used, and a new one is made each time the API starts without users.

## WireGuard Encryption (Node ↔ Node)

All inter-node traffic is encrypted via a full-mesh WireGuard VPN:

- The API server allocates overlay IPs from [a subnet of the install's own](../reference/configuration.md#the-nodes-subnet)
- The control plane generates each node's Curve25519 key pair when the node is added, and keeps it sealed (see [Secrets at rest](#secrets-at-rest))
- Peer configurations are distributed to all nodes automatically
- Docker Swarm gossip, K3s API, NFS mounts, and S3 traffic all route through the encrypted overlay. A volume is exported only to the nodes of the [swarms and clusters it is open to](../guides/volumes.md#swarms-and-clusters); those from before that could be chosen stay open to every node until you change it. A volume given [public access](../guides/volumes.md#public-access) is the opt-in exception: it is also exported, unencrypted and root-squashed, to the CIDRs it lists

Public IPs are only used for WireGuard UDP endpoints, external DNS responses, and Cloudflare records. See [Networking](networking) for the complete IP interaction map.

### Agent endpoints over WireGuard only

The agent endpoints (`/v1/internal/heartbeat`, `/v1/internal/tasks/...` and `/v1/internal/tunnel`) answer only a caller inside the WireGuard subnet, or the control plane's own host. A node's client certificate is required too, so a certificate copied off a node cannot be used from anywhere else. The certificate reaches its own node's tasks only, which carry that node's keys and secrets: another node's answer `404`, like one that does not exist. What a node reports about itself is checked as well, since its address goes into every other node's WireGuard file: a heartbeat or a join with an invalid address, interface, hostname or architecture is refused with `400`.

The one exception is `GET /v1/internal/wireguard`, which returns the calling node's own WireGuard config and nothing else. A node whose tunnel to the control plane is down cannot fetch tasks, so after about 30 seconds of failed heartbeats (three in a row, at most once a minute) its agent fetches this at the control plane's node address and repairs the tunnel itself: it rewrites `wg-nimbus.conf` when it differs, brings the interface up when it is missing, and moves back to the API address over WireGuard. The control plane sends that node address in every heartbeat response, and the agent keeps it as `recovery_url` in `agent.yaml`; before it has one, it tries its own `api_url`, which moves an agent still on an address outside WireGuard onto the tunnel.

When upgrading from a version before v0.12.0, the rule applies as soon as `nimbus-api` is upgraded. Agents that joined with a token, and the control plane's own, already use the WireGuard address. Then update the agents (`nimbus node agent update --all`): only the new ones can repair a tunnel, or be given preshared keys. An older agent on another address is refused and needs `nimbus node agent update NODE --ssh`.

### Preshared keys

WireGuard's handshake is an X25519 key exchange, which a future quantum computer could break, decrypting traffic recorded today. A preshared key, mixed into the handshake, keeps that traffic secret anyway. Nimbus derives one for each pair of nodes from `secrets.key` (HKDF-SHA256), so none is stored, and a tunnel uses one when both of its nodes have it enabled:

```bash
nimbus node wireguard-psk enable control-plane   # first: alone, it changes nothing
nimbus node wireguard-psk enable node-1           # its tunnel to control-plane gets a key
nimbus node wireguard-psk enable node-2           # its tunnels to both get one
```

In the dashboard, select nodes on the **Nodes** page and use **Enable PSK** or **Disable PSK**; a node with a key shows a `psk` badge. Enable one node, or a few, at a time. A node can be enabled only when it is `ready` and its agent can use a key and repair its tunnel, so update agents first (`nimbus node agent update NODE`). Each step queues the new config on the node and on every peer at once; the end that changes first loses that tunnel until the other catches up, usually within seconds, and an agent cut off from the control plane repairs it as above. `nimbus node wireguard-psk disable NODE` takes a node back, ready or not.

Once the control plane has it enabled, a node that joins is enabled too, on its first heartbeat, when its agent shows it can use a key: its first WireGuard config already has them. A node whose agent cannot is left without, with a node event saying so; update its agent, then enable it. A cluster whose control plane is not enabled is left as it is, and nodes with and without a key work side by side: a tunnel only uses one when both ends have it. Until its first heartbeat, a joining node's tunnel to the control plane has no key.

## Requests to a node's orchestrator

Each agent keeps one connection open to the API, over WireGuard and with the node's client certificate. Through it the API can pass a user's request to the Docker or K3s API of that node, so nobody needs to reach the node itself. [`nimbus kubectl`](../guides/kubernetes.md#kubectl-through-nimbus) and [`nimbus docker`](../guides/swarms-and-load-balancing.md#docker-through-nimbus) work this way.

- **No new way into a node.** The agent opens the connection; nothing new listens on the node. The API can only name `swarm` or `k8s`, never an address, and the agent connects to its own Docker socket or its own K3s API.
- **The caller's credentials stop at the API.** It checks the user's scopes, then removes the Nimbus credentials, cookies and any `Impersonate-*` header before passing the request on.
- **Kubernetes decides by the user's own role.** The request carries a token of the user's own, with the access they have at that moment, never the cluster's credentials. The API checks K3s's certificate itself, so the agent only carries encrypted bytes.
- **Docker decides nothing.** Its API has no users: whoever reaches it is root on that node. So it takes the `admin` level on the swarm (`swarm:docker`), checked before the agent is contacted. If one of the swarm's nodes is the control plane, that includes Nimbus itself.
- **Access is checked while a request is open.** When a user's scopes change, or the user or their API key is deleted, what they have open with access they no longer have ends within about 5 seconds. The connection of a node whose certificate was revoked ends the same way.
- **Limits.** A request ends after one hour with nothing sent either way, and after 12 hours in any case. A user can have 50 open at once.

The agent must be of v0.12.0 or later: update it with `nimbus node agent update NODE`.

### Audit log

The audit log has:

- **every request that changes something**, refused ones included: who, with which API key, from which address, the action, the resource and the status. If it cannot be recorded, it is not done. What the API does on a user's behalf, such as for a manifest, is there too, as coming from `the API, for manifest:apply`
- **every password check**, right (`200`) or wrong (`401`): signing in, or confirming a change. For an account that does not exist, what was typed is not kept, and at most 60 at once and one a minute after that are recorded. Attempts refused for [guessing too much](#password-guessing) are only in the API's own log
- nodes that join, and the creation of the first administrator
- **what users do on clusters and swarms** with `nimbus kubectl` and `nimbus docker`, reading included

Reading in Nimbus itself is not recorded, nor are requests without a valid signature or token, which are in the API's own log.

Every request passed on to a cluster or swarm is recorded before it is sent, and refused if it cannot be: the user, the cluster or swarm, the node, the method and path, the address it came from, when it started and ended, the status it got, and why Nimbus ended it, if it did. Interactive ones are marked, e.g. `exec`.

Request and answer bodies are never recorded, and neither is the query string, which holds the command of an `exec` or the arguments of a build. The API's own log leaves out that query too. Entries are kept for 90 days after they end. Administrators read them with `nimbus audit list`.

## What nodes install

Nodes install Docker and K3s as root, so neither comes from a script run from the internet:

- **Docker**: the packages of Docker's own apt or dnf repository. The key they must be signed with comes with the agent, and is not downloaded. A node where Docker is already installed keeps it.
- **K3s**: a fixed version, whose checksum comes with the agent. For a cluster with another version, the checksum is the one its release published. K3s's install script also comes with the agent.

On Linux distributions Docker has no packages for, install Docker on the node first. Those made from Ubuntu, Debian or Red Hat use the packages of the original.

## TLS (External Access)

The API server listens on `:8443` with TLS. By default, it generates a self-signed certificate and CA. The CA certificate is in the configuration file that `nimbus configure --from` takes, and can be downloaded via `GET /v1/ca`. Anyone could answer that download, so `nimbus configure` without a file shows the fingerprint and asks before trusting it: see [`nimbus configure`](../reference/cli.md#nimbus-configure).

Without signing in, the API says only whether it is up and whether it still has no user. Its version is for signed-in users.

A server certificate is only valid for the addresses it was issued for, so on startup the API checks its own certificate against the machine's current hostname and addresses and reissues it from the existing CA when it no longer covers them. `nimbus-gui` does the same for its certificate. The CA itself is created once and never regenerated — it is the root of trust for every node certificate it has issued, so replacing it would lock every agent out of the mesh. If the CA key is missing, the API refuses to start rather than mint a new one.

The API certificate is also reissued, without a restart, when the control-plane node gets a new IP: see [Handling Dynamic Node IPs](../guides/node-dynamic-ip).

For production, you can provide your own certificates via `tls_cert` and `tls_key` in the API configuration. Operator-supplied certificates are never inspected or replaced — renewing them is up to you.

## Dashboard

The pages of `nimbus-gui` tell the browser to run only their own scripts, to send requests only to the dashboard itself, and to refuse being shown inside another site. Only fonts come from elsewhere (Google Fonts).
