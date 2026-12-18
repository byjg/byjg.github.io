---
sidebar_position: 3
sidebar_label: "Configuration"
title: "Configuration"
---

# Configuration

Config files are loaded in the following order:
1. Explicit `--config` flag path
2. Config directory (`/etc/nimbus/` for root, `~/.nimbus/` for non-root)

State files (database, TLS certs, keys) are stored in the data directory:
- `/var/lib/nimbus/` for root
- `~/.nimbus/` for non-root

## API Server (`api.yaml`)

```yaml
listen: ":8443"
db_path: "nimbus.db"                    # resolved to data directory
admin_secret_key: "change-me-in-production"
wireguard_subnet: "10.120.50.0/24"      # picked when the file is created
# client_subnet: "10.120.51.0/24"      # WireGuard access peers (people's devices)
# wireguard_public_endpoint: "vpn.example.com:51820"
local_domain: "nimbus"
# kubeconfig_endpoint: "public"         # "public", "overlay", or a specific IP
# tls_cert: "/path/to/server.crt"      # omit for auto-generated self-signed certs
# tls_key: "/path/to/server.key"
# cors:
#   - "https://192.168.1.100:9443"
```

| Field | Default | Description |
|-------|---------|-------------|
| `listen` | `:8443` | API listen address |
| `db_path` | `nimbus.db` | SQLite database path (resolved to data directory when relative) |
| `admin_secret_key` | | Secret key used for initial bootstrap authentication |
| `wireguard_subnet` | a random free `/24` | Subnet the nodes get their WireGuard addresses from. Set when the file is created: see [The nodes' subnet](#the-nodes-subnet) |
| `client_subnet` | the `/24` after `wireguard_subnet` | Subnet the [WireGuard access peers](../guides/wireguard-access) (people's devices) get their addresses from. It must lie inside the `/16` of `wireguard_subnet` (every WireGuard interface is that `/16`, so nodes route it with no change) and must **not overlap** `wireguard_subnet`: `/v1/internal/*` and NFS exports trust any address in `wireguard_subnet`. A `client_subnet` that is set and wrong (not a CIDR, outside the `/16`, overlapping `wireguard_subnet`, smaller than a `/30`) stops the API at startup. When it is unset and no default fits (`wireguard_subnet` is the whole `/16`, or its last `/24`) or `wireguard_subnet` is missing or invalid, the API starts as before with WireGuard access **off**: it logs a warning, enrolling and downloading a device's config answer `409` until `client_subnet` is set, and devices enrolled before stay listed and can be revoked but are left out of the control plane's WireGuard config |
| `wireguard_public_endpoint` | the control-plane node's address and `wireguard_port` | The control plane's WireGuard `host:port` as a device on the internet reaches it, written as the `Endpoint` of every access peer's config: a router's public address or DNS name and the UDP port it forwards to the control-plane node. A malformed value stops the API at startup |
| `local_domain` | `nimbus` | Domain suffix of default domains (e.g., `web-1.prod.nimbus`) while the install has no name; once it has one, default domains are in its [zone](../concepts/networking.md#the-installs-dns-zone) |
| `kubeconfig_endpoint` | `public` | IP used in kubeconfig: `"public"`, `"overlay"`, or a specific IP/hostname. A change applies to the next download, also for existing clusters |
| `tls_cert` | | Path to TLS certificate (omit for auto-generated self-signed) |
| `tls_key` | | Path to TLS private key |
| `cors` | auto-detect | List of allowed CORS origins. If not set, allows any origin in the same /24 subnet as the server's local IPs |

### The nodes' subnet

`api.yaml` is created on the first start, with a random `wireguard_subnet` that is free on this machine. To choose it, create the file before the first start:

```bash
sudo nimbus-api init --wireguard-subnet 10.120.50.0/24
```

| Flag | Description |
|------|-------------|
| `--wireguard-subnet` | The subnet to use. Without it, `init` picks a random free one, as the first start does |

Every node's WireGuard interface is the whole `/16` around the subnet, so the checks are on that `/16`. `init` refuses a subnet:

- that is not a private IPv4 network between `/17` and `/29`, or leaves no `/24` after it in its `/16` for [people's devices](../guides/wireguard-access)
- whose `/16` overlaps a network this machine is on or has a route to
- whose `/16` is used by Docker Swarm (`10.0.0.0/16`) or K3s (`10.42.0.0/15`)

It only sees the networks of this machine: check the ones of the other nodes and of the devices that will connect. Do not change `wireguard_subnet` once the control plane is running: the nodes keep the addresses they have.

**Installs created before this** have `10.106.103.0/24`, and keep it when upgraded. A machine cannot be connected over WireGuard to two installs with the same subnet.

If `api.yaml` is lost but the database is still there, the next start creates it again with the `/24` the nodes are in.

### OIDC issuer URL

The OIDC provider is always enabled. The issuer URL is derived automatically from the WireGuard `.1` address — the API server's overlay IP, always reachable from all nodes and covered by the auto-generated TLS cert:

| `wireguard_subnet`           | Issuer URL                   |
|------------------------------|------------------------------|
| `10.120.50.0/24`             | `https://10.120.50.1:8443`   |

The issuer URL is **dynamic**: when a request arrives with a `Host` header matching a certificate stored in the database, nimbus automatically uses that domain as the OIDC issuer. This means browser-based SSO works for any domain you register with `nimbus certificate create` — no configuration file changes or restarts required.

For example, after adding a certificate for `nimbus.example.com`:

```bash
nimbus certificate create \
  --domain nimbus.example.com \
  --cert /etc/letsencrypt/live/nimbus.example.com/fullchain.pem \
  --key  /etc/letsencrypt/live/nimbus.example.com/privkey.pem
```

Requests to `https://nimbus.example.com/.well-known/openid-configuration` return an OIDC discovery document with `issuer: https://nimbus.example.com`. K3s and agents continue using the WireGuard IP unaffected.

To enable S3 console SSO via a custom domain, pass the certificate ID at creation time:

```bash
nimbus s3 create --name mystore --swarm my-swarm --volume my-vol \
  --oidc-cert cert-abc123
```

See [Exposing OIDC/OAuth2 Publicly](../guides/oidc-public-proxy) for full setup guides including the hardened proxy approach.
See [OIDC / OAuth2](../concepts/oidc) for the full provider documentation.

## Agent (`agent.yaml`)

```yaml
api_url: "https://control-node:8443"
heartbeat_interval_sec: 10
wireguard_port: 51820
tls_ca: "/var/lib/nimbus/ca.crt"
tls_cert: "/var/lib/nimbus/client.crt"
tls_key: "/var/lib/nimbus/client.key"
```

| Field | Default | Description |
|-------|---------|-------------|
| `api_url` | | API server URL |
| `heartbeat_interval_sec` | `10` | Seconds between heartbeats |
| `wireguard_port` | `51820` | WireGuard UDP listen port |
| `tls_ca` | | Path to CA certificate for API server verification |
| `tls_cert` | | Path to client certificate (mTLS) |
| `tls_key` | | Path to client private key |

## CLI (`~/.nimbus/config.json`)

This file is the same JSON returned by the API during bootstrap or API key creation. Download it from the GUI ("Download Config") or save it from the CLI bootstrap output, then import with `nimbus configure --from nimbus-config.json`.

To work with more than one installation, save each as a **context**: `nimbus --context prod configure --from prod-config.json` writes `~/.nimbus/prod.json`, and `nimbus --context prod ...` (or `NIMBUS_CONFIG=prod`) uses it. Without either, the CLI uses `~/.nimbus/config.json`.

```json
{
  "api_url": "https://192.168.1.100:8443",
  "access_key": "NBUSxxxx",
  "secret_key": "yyyy",
  "tls_ca": "-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----\n"
}
```

| Field | Description |
|-------|-------------|
| `api_url` | API server URL: the control plane's IP, or its WireGuard IP when that one is empty or a loopback address. Change it on import with `nimbus configure --from FILE --api-url URL` |
| `access_key` | HMAC access key (from bootstrap or `iam key create`) |
| `secret_key` | HMAC secret key |
| `tls_ca` | CA certificate PEM (embedded, not a file path) |

## GUI Server (`gui.yaml`)

The GUI must be installed on the same host as the nimbus-api server.

```yaml
listen: ":9443"
# api_url is set automatically after bootstrap (WireGuard .1 IP).
# Override only if needed:
# api_url: "https://10.106.103.1:8443"
# tls_cert: "/path/to/gui.crt"
# tls_key: "/path/to/gui.key"
```

| Field | Default | Description |
|-------|---------|-------------|
| `listen` | `:9443` | GUI listen address (HTTPS) |
| `api_url` | *(auto-set after bootstrap)* | API server URL — set automatically to the WireGuard .1 IP. Override to use a custom address. |
| `tls_cert` | | Path to TLS certificate (omit for auto-generated) |
| `tls_key` | | Path to TLS private key |

The GUI forwards dashboard requests to the API with the browser's address in
`X-Forwarded-For`, so the API log names the real client. The API believes that
header only from the GUI, which proves itself with its own client certificate
(`gui-client.crt`/`gui-client.key` in the data directory, signed by the API CA).
It is created and renewed automatically, and is separate from `tls_cert`, so
using your own dashboard certificate does not affect it. Any other caller's
`X-Forwarded-For` is ignored.

TLS certificate behavior:
- If `tls_cert`/`tls_key` are set, those are used directly
- Otherwise, the GUI cert is auto-generated and signed by the API CA
