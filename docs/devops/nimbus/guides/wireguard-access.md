---
sidebar_position: 8.5
sidebar_label: "WireGuard Access"
title: "WireGuard access for operators"
---

# WireGuard access for operators

Reach the API, and through it `nimbus kubectl` and everything else, over WireGuard from your own device, so the API never has to be published to the internet.

A device enrolled this way is an **access peer**: a peer of the control-plane node only. It is never added to the other nodes, so a person's key does not land on every node. It gets an address from [`client_subnet`](../reference/configuration) (by default the `/24` after `wireguard_subnet`, e.g. `10.106.104.0/24`), and reaches only the control plane's WireGuard address, where the API listens (`https://<CONTROL_PLANE_WG_IP>:8443` by default).

The key pair is made **on the device**: only the public key is ever sent. The API never has the private key; every config it returns has `<paste your private key>` in its place.

## Who may enroll

| Scope | Lets you |
|---|---|
| `nimbus:network:*:enroll` | enroll, list and revoke your own devices |
| `nimbus:network:*:enroll-others` | enroll a device for a user who **already holds `enroll`**, and list and revoke anyone's devices |

Both are at the `operate` level: the built-in `admin` and `operator` groups hold them; `admin-read` does not. A plain user who should connect their own devices gets `enroll` alone. A device gives its user no right in the API: they still need their own scopes and an access key. See [Users & Access](iam.md#access-control).

## Enroll your own device

```bash
nimbus wg keygen --name laptop     # offline: keeps ~/.nimbus/wg-laptop.key (0600), prints the public key
nimbus wg enroll --name laptop     # writes ./laptop.conf and ~/.nimbus/wg-laptop.json
sudo install -m 600 laptop.conf /etc/wireguard/ && sudo wg-quick up laptop
```

`wg-quick` is given the tunnel's name, from `/etc/wireguard`: on Ubuntu 26.04 its AppArmor profile lets it read no other folder, so `wg-quick up ./laptop.conf` fails with `Permission denied`. A WireGuard app (macOS, Windows, Android, iOS) imports `laptop.conf` as it is.

`laptop.conf` is complete: its private key is the one `keygen` kept. `~/.nimbus/wg-laptop.json` is a nimbus context with the API at the control plane's WireGuard address and its CA, but no credentials. Add your access key to it (the CA is kept; `<CONTROL_PLANE_WG_IP>` is the address in the file's `api_url`):

```bash
nimbus --context wg-laptop configure --api-url https://<CONTROL_PLANE_WG_IP>:8443 --access-key KEY --secret-key SECRET
nimbus --context wg-laptop kubectl get pods
```

In the dashboard, **WireGuard Access** › **Enroll** does the same: it either takes a pasted public key, or generates the key pair in the browser and offers the config, with the private key in it, as a download. The browser can make the key, but not raise the tunnel: run the config with a WireGuard client (`wg-quick`, or the WireGuard app).

## Cold start: someone not on the network yet

Someone outside cannot call the API to enroll: reaching it is what WireGuard is for. So:

1. **An administrator grants them `enroll`** (`nimbus:network:*:enroll`, on the user or a group of theirs).
2. **They generate a key pair offline**, with nothing configured, and send only the public key (it is not secret):
   ```bash
   nimbus wg keygen --name dan-laptop
   ```
3. **An enroller already on the overlay enrolls the device for them** (`enroll-others`):
   ```bash
   nimbus wg enroll-others --user dan@example.com --name dan-laptop --public-key 'xTIB...='
   ```
   It writes `dan-laptop.conf`, with the placeholder for the private key, and `dan-laptop.json`, the nimbus context, beside it.
4. **The config goes back out of band.** It holds no private key; its preshared key is the only sensitive value in it. The user puts their private key (`~/.nimbus/wg-dan-laptop.key`) in place of `<paste your private key>`, brings the tunnel up, and configures the context with their own access key.

## Revoke a device

```bash
nimbus wg list
nimbus wg revoke laptop            # one of yours, by name; anyone's by ID with enroll-others
```

Deleting a user revokes their devices. Enrolling and revoking change the control plane's WireGuard config only (an `update_wireguard_peers` task on that node), and are recorded in the [audit log](../reference/api.md#audit-log).

## Behind NAT and port forwards

A device usually sits behind NAT (a home router, a mobile network), and the control plane may be behind a port forward too, e.g. a router forwarding UDP 51820 to the control-plane node:

- **The control plane cannot reach a device first.** Its entry for a device has no `Endpoint`: WireGuard learns the device's address from its first packet, and follows it when the device roams.
- **The device keeps the path open.** Its config has `PersistentKeepalive = 25`, so its NAT mapping stays alive and the control plane's replies get through.
- **The device's `Endpoint` is the control plane's public address**, not the node's LAN address: set [`wireguard_public_endpoint`](../reference/configuration) to the router's public IP or DNS name and the forwarded port (`vpn.example.com:51820`). Unset, the config uses the control-plane node's address and `wireguard_port`, which works on the same network only, and `nimbus wg enroll` and the dashboard say so.
- **A device can have its own endpoint.** `nimbus wg enroll --endpoint <host:port>` (also on `enroll-others`, and the **Endpoint** field of the dashboard's enroll form) keeps an endpoint with that device, written on every download of its config and ahead of `wireguard_public_endpoint`: another public name, or the node's address for a device on a private network that reaches it directly (another site's VPN, a routed network). `nimbus wg list` shows it; `(default)` is the install's.
- **The install's DNS zone follows the tunnel.** Once the install has a name, the config also routes the control plane's LAN address, where `nimbus dns import` sends the zone: while the tunnel is up the answers are the nodes' WireGuard addresses. Not when the endpoint is that LAN address. See [The install's DNS zone](../concepts/networking.md#on-a-persons-device).

For the API nothing changes: NAT rewrites only the outer UDP packet, so the API sees the device's overlay address (e.g. `10.106.104.5`) as the source. Rate limits, an access key's allowed IPs and the audit log work per device.

## When WireGuard access is off

Access needs a `client_subnet`. When none is set and none can be derived (`wireguard_subnet` is the whole `/16` or its last `/24`, or it is missing or invalid), the API still starts, logs `WARNING: WireGuard access is off ...`, and answers `409 WireGuard access is off: set client_subnet in the API config` to enrolling (yours or someone else's) and to downloading a device's config, before anything is stored or queued. Devices enrolled before are still listed and can be revoked, but are left out of the control plane's WireGuard config until `client_subnet` is set again. A `client_subnet` or `wireguard_public_endpoint` that is set but wrong stops the API at startup instead: see [Configuration](../reference/configuration).

## Upgrading

The control plane's agent must be able to write a peer without an endpoint: enrolling is refused (`409`) until it is updated (`nimbus node agent update <control-plane node>`). Until then, no device is added to its config.

Each device is enrolled with a preshared key, derived from the control plane's secrets key like the nodes' ones: nothing is stored, and the control plane and the device's config get the same key.

Out of scope here: binding the nodes' own service ports to the overlay, and reaching other nodes, S3 or NFS through the tunnel.
