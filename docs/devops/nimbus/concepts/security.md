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

Files for the node are copied into a private staging directory created with `mktemp` on the node, then installed with `install -o root -g root`, so the agent binary and its certificate are owned by root whatever the SSH user. A non-root SSH user must have passwordless `sudo`, which is checked before anything is copied. Connection attempts time out after 15 seconds.

## Secrets at rest

The control plane encrypts every secret it keeps in its database with AES-256-GCM, under a 32-byte key in `{DataDir}/secrets.key` (permissions: 0600), beside `ca.key`:

- SSH profile private keys and passwords
- VM profile cloud-init
- swarm and cluster secrets (configs are stored as they are)
- the WireGuard private key of every node, and of every join token, with the token itself

The key is created the first time it is needed. A copy of the database alone reveals none of these values, so **back up `secrets.key` with the database**: without it, nothing above can be read back, and every node would need a new WireGuard key.

Symmetric encryption is used because the control plane is the only one that ever encrypts or decrypts these values. It also holds up against a future quantum computer, which would break the RSA, elliptic-curve and X25519 keys a public-key scheme relies on.

Before v0.12.0, these secrets were encrypted with RSA using the CA key, and kept WireGuard private keys as plain text. On start, `nimbus-api` re-encrypts whatever is still in the old form and logs `Sealed N stored secrets with secrets.key`. A value it cannot read is left as it was and logged as a warning; every other value is still upgraded.

## HMAC Authentication (CLI ↔ API)

CLI requests are signed using HMAC-SHA256. Each request includes:
- An `X-Access-Key` header identifying the key pair
- An `X-Signature` header containing the HMAC signature of the request
- An `X-Timestamp` header for replay protection

API key pairs are generated during `nimbus bootstrap` (for the admin user) or via `nimbus iam key create`.

## JWT Authentication

As an alternative to HMAC, users can authenticate with username and password:

```bash
# Set a password
nimbus iam user set-password --user-id USER_ID --password <password>

# Login to get a JWT token
nimbus iam login --username admin --password <password>

# Use the token (automatically set via NIMBUS_TOKEN env var)
export NIMBUS_TOKEN=<token>
nimbus node list
```

JWT tokens are short-lived (1 hour) and include the user ID, username, and admin flag.

## WireGuard Encryption (Node ↔ Node)

All inter-node traffic is encrypted via a full-mesh WireGuard VPN:

- The API server allocates overlay IPs from a configurable subnet (default: `10.106.103.0/24`)
- The control plane generates each node's Curve25519 key pair when the node is added, and keeps it sealed (see [Secrets at rest](#secrets-at-rest))
- Peer configurations are distributed to all nodes automatically
- Docker Swarm gossip, K3s API, NFS mounts, and S3 traffic all route through the encrypted overlay. A volume given [public access](../guides/volumes.md#public-access) is the opt-in exception: it is also exported, unencrypted and root-squashed, to the CIDRs it lists

Public IPs are only used for WireGuard UDP endpoints, external DNS responses, and Cloudflare records. See [Networking](networking) for the complete IP interaction map.

### Agent endpoints over WireGuard only

The agent endpoints (`/v1/internal/heartbeat` and `/v1/internal/tasks/...`) answer only a caller inside the WireGuard subnet, or the control plane's own host. A node's client certificate is required too, so a certificate copied off a node cannot be used from anywhere else.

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

## TLS (External Access)

The API server listens on `:8443` with TLS. By default, it generates a self-signed certificate and CA. The CA certificate can be downloaded via `GET /v1/ca` or is automatically saved during `nimbus bootstrap`.

A server certificate is only valid for the addresses it was issued for, so on startup the API checks its own certificate against the machine's current hostname and addresses and reissues it from the existing CA when it no longer covers them. `nimbus-gui` does the same for its certificate. The CA itself is created once and never regenerated — it is the root of trust for every node certificate it has issued, so replacing it would lock every agent out of the mesh. If the CA key is missing, the API refuses to start rather than mint a new one.

To reissue the API certificate immediately after moving the control plane, without waiting for a restart, see [`node set-ip --regenerate-cert`](../guides/node-dynamic-ip).

For production, you can provide your own certificates via `tls_cert` and `tls_key` in the API configuration. Operator-supplied certificates are never inspected or replaced — renewing them is up to you.
