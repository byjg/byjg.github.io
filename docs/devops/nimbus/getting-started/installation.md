---
sidebar_position: 1
sidebar_label: "Installation"
title: "Installation"
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Installation

## From packages

### 1. Add the package repository

Follow the instructions at [opensource.byjg.com/docs/packages](https://opensource.byjg.com/docs/packages) to add the APT or DNF repository.

### 2. Install the API server

On the control plane machine:

<Tabs>
  <TabItem value="apt" label="APT (Debian/Ubuntu)" default>
    ```bash
    sudo apt install nimbus-api
    ```
  </TabItem>
  <TabItem value="dnf" label="DNF (Fedora/RHEL)">
    ```bash
    sudo dnf install nimbus-api
    ```
  </TabItem>
</Tabs>

### 3. Choose the nodes' subnet (optional)

The nodes talk to each other over WireGuard, with addresses from a subnet of their own. On its first start, the API server picks a random one that is free on this machine (e.g. `10.137.52.0/24`), so two installs do not normally end up with the same addresses.

To choose it yourself, run this **before the first start**:

```bash
sudo nimbus-api init --wireguard-subnet 10.120.50.0/24
```

Choose it when the nodes or your devices are on networks this machine does not know about: every node routes the whole `/16` around the subnet (`10.120.0.0/16` here) into WireGuard, so no other network they need may be inside it. [Configuration](../reference/configuration.md#the-nodes-subnet) has the rules. It cannot be changed once the control plane is running.

### 4. Start the API server

```bash
sudo systemctl enable --now nimbus-api nimbus-gui
```

The API server listens on `:8443` with auto-generated TLS certificates, and the dashboard on `:9443`.

### 5. Install the CLI

On your workstation (or the same machine):

<Tabs>
  <TabItem value="apt" label="APT (Debian/Ubuntu)" default>
    ```bash
    sudo apt install nimbus
    ```
  </TabItem>
  <TabItem value="dnf" label="DNF (Fedora/RHEL)">
    ```bash
    sudo dnf install nimbus
    ```
  </TabItem>
</Tabs>

## Supported platforms

| Binary         | amd64 | arm64 | armhf (ARMv7) | macOS amd64 | macOS arm64 |
|----------------|-------|-------|---------------|-------------|-------------|
| `nimbus-api`   | ✅     | ✅     | ✅             | —           | —           |
| `nimbus-agent` | ✅     | ✅     | ✅             | —           | —           |
| `nimbus` (CLI) | ✅     | ✅     | ✅             | ✅           | ✅           |
| `nimbus-gui`   | ✅     | ✅     | ✅             | —           | —           |

:::note armhf
`armhf` targets ARMv7 hard-float (e.g. Tinker Board S, Raspberry Pi 2/3 running 32-bit OS).
Building `nimbus-api` for armhf requires `gcc-arm-linux-gnueabihf` for CGO/SQLite.
:::

## From source

```bash
make build        # Build for current platform
make build-cross  # Cross-compile for all platforms (linux/amd64, arm64, armhf, darwin/*)
```

This produces four binaries in `bin/`:
- `nimbus-api` — the control plane server
- `nimbus-agent` — the node agent (also built into `bin/dist/` for all arches)
- `nimbus` — the CLI
- `nimbus-gui` — the GUI server (with embedded UI)

See [Local Development Setup](../development/local-setup) for a complete development walkthrough.
