---
sidebar_position: 7
sidebar_label: "Users & Access"
title: "Users & Access Management"
---

# Users & Access Management

DockNimbus supports multiple users with API key and JWT authentication, IAM groups, and ARN-style scopes for fine-grained access control.

## Users

### Who can manage users

Users, groups, scopes and OIDC clients are an administrator's to manage and to list. What belongs to one user is that user's or an administrator's only:

| Endpoint | Who |
|---|---|
| Create, update, delete users; set their scopes; list all users | Administrator |
| Create, delete, list groups and their scopes; add or remove members | Administrator |
| Register, unregister, list scopes | Administrator |
| Create, delete, list OIDC clients | Administrator |
| A user's API keys, refresh tokens, groups and password | That user, or an administrator |

A key or refresh token is deleted only through the user it belongs to: `DELETE /v1/iam/users/{id}/keys/{keyId}` answers `404` when the key is not that user's.

Every other endpoint is checked against the caller's scopes; see [Access control](#access-control).

### Create a user

```bash
nimbus iam user create --email developer@example.com --name "Developer"
```

Add `--admin` for administrator privileges. Admin users are automatically added to the built-in `admin` group.

### Generate API keys

```bash
nimbus iam key create --user-id USER_ID
```

Returns an access key and secret key for HMAC authentication.

A key works until it is revoked, from any address, unless you limit it:

```bash
nimbus iam key create --user-id USER_ID --expires 2027-12-31 --allowed-ip 203.0.113.7 --allowed-ip 10.0.0.0/24
```

`nimbus iam key list` shows the limits, and when and from where each key was last used. See [API keys](../concepts/security.md#api-key-limits) for the details.

### Password and JWT login

```bash
# Set a password
nimbus iam user set-password --user-id USER_ID

# Login and get a JWT token
nimbus iam login --email developer@example.com
```

Both ask for the password without showing it; scripts pass it with `--password-stdin` ([details](../reference/cli.md#passwords)).

JWT tokens are valid for 1 hour. Setting a password ends the user's sessions, also those of apps they signed in to once the app renews them. Changing your own takes the current one.

While the CLI signs in with an API key, it also asks for **your** password, if you have one, to create a user or an API key, to set another user's password, or to add someone to the `admin` group. Scripts pass it with `--current-password-stdin`.

### Get a token via HMAC

```bash
nimbus iam get-token
```

---

## Scopes and ARN format

Permissions in Nimbus use an ARN (Amazon Resource Name-style) format:

```
nimbus:<resource-type>:<resource-id>:<permission>
```

| Example                       | Meaning                                 |
|-------------------------------|-----------------------------------------|
| `nimbus:k8s:*:admin`          | Admin on **all** Kubernetes clusters    |
| `nimbus:k8s:cls-abc123:admin` | Admin on cluster `cls-abc123` only      |
| `nimbus:k8s:cls-abc123:read`  | Read-only on cluster `cls-abc123` only  |
| `nimbus:s3:*:admin`           | Admin on **all** S3 instances           |
| `nimbus:s3:s3-xyz789:read`    | Read-only on S3 instance `s3-xyz789`    |
| `nimbus:container:*:admin`      | Admin on all containers          |
| `nimbus:ssh:*:user`           | Log in to every node with the SSH role `user` |

For external services (OAuth2 clients):
```
external:<client-name>:<permission>
```

**What goes into a token:** a token's `groups` claim carries only the scopes other systems read: `k8s` (K3s), `s3` (RustFS) and `external:` (OIDC clients). Nimbus itself checks every request against the scopes stored in its database, not against the token, so scopes on nodes, VMs, swarms and the rest stay out of tokens, and a change to them applies at once.

**Wildcard expansion:** At token issuance time, wildcard scopes like `nimbus:k8s:*:admin` are expanded to all concrete registered cluster IDs. Kubernetes and other services only ever see exact scope strings in the token — they have no concept of wildcards.

### What scopes can be made of

`nimbus:` scopes need no registration: any type, resource ID (or `*`) and level or action the catalog has is accepted. `GET /v1/iam/catalog` lists them: every type, its actions with their level, the swarm or cluster it lives in, and whether K3s or RustFS read its scopes. The IAM page builds scopes from it (type, then resource, then level or action). S3 instances also take `readwrite`; the console receives `admin`, `readwrite` and `read` as RustFS policies (see [S3 Storage](s3-storage.md#console-sso-via-oidc-recommended)).

### Register external scopes

`external:<client>:<permission>` scopes, for OIDC clients, must be registered before they are granted:

```bash
nimbus iam scope list

nimbus iam scope register --scope "external:grafana:admin" --description "Grafana admin"
nimbus iam scope unregister "external:grafana:admin"
```

## Access control

**Everything is denied unless a scope grants it.** Each API endpoint is an *action* on a resource type: `POST /v1/nodes/{id}/reboot` is `node:reboot`, `POST /v1/services/{id}/stop` is `service:stop`. A request goes through only when one of the caller's scopes (their own or their groups') grants that action on that resource. Administrators (`is_admin`) are not checked.

A scope's permission is one of:

| Permission | Grants |
|---|---|
| an action, e.g. `reboot` | that action only (and reading the resource) |
| `read` | reading: get, list, logs |
| `operate` | `read`, plus day-to-day actions: start, stop, scale, deploy, drain, use… |
| `admin` or `*` | every action of the type: create, delete, configure |

```
nimbus:node:node-1:reboot      reboot node-1, and read it
nimbus:node:*:operate          operate every node
nimbus:swarm:sw-1:operate      run services, containers, secrets and configs on sw-1
nimbus:service:svc-1:stop      stop svc-1 only
nimbus:volume:vol-1:use        mount vol-1 in what you create, and attach it to a cluster you operate
nimbus:vm:*:create             create VMs
```

**What comes with a grant.** An action needs no other grant for what it does: deleting a swarm removes its load balancer and its members' membership; every action except create also lets you read the resource, as the CLI and UI read before they act; a logs action covers both the request and the reading of its result.

**Manifests and node deploys** call the API back while they run, on the caller's behalf, with a token that lives only as long as the work. Those calls need no grant of the caller's own: `manifest:apply`, `manifest:remove` and deleting a manifest may do everything to nodes, volumes, swarms, certificates, S3, Kubernetes clusters, containers, services, secrets and configs, so they are as strong as `admin` on those types; grant them only to whom you would grant that. Deploying a node (`node:create`) may take join tokens, issue the agent's certificate, record events and remove the node if the deploy fails.

**Swarms and clusters.** A level on a swarm or Kubernetes cluster (`read`, `operate`, `admin`) applies to the services, containers, secrets, configs and load balancers on it. A single action on the swarm (`join`, `delete`…) grants nothing inside it.

**Docker.** `admin` on a swarm, or the `swarm:docker` action alone, allows [`nimbus docker`](swarms-and-load-balancing.md#docker-through-nimbus), which is root on the nodes of that swarm. Grant it only to whom you would give SSH access to them. The same permission is needed to [deploy a stack that reaches the nodes](services.md#stacks-that-reach-the-node).

**Creating.** `create` is granted on the type (`nimbus:vm:*:create`), or, for what runs on a swarm or cluster, by `operate` on the one named in the request. Deploying a service under the name of one that runs replaces it, so it also needs `update` on that service.

**What you create is yours.** Whoever creates a swarm, cluster, container, service, secret, config, volume, S3 instance, VM, VM profile, certificate, SSH profile or manifest is given `admin` on it, as a scope of their own (`nimbus:swarm:swarm-1a2b:admin`). What a manifest creates is given to the user who applied it. Administrators are given nothing; they need nothing. Nodes are not given to anyone: a node is created when it joins, not by a request. When a resource is deleted, every user's and group's scopes on it are removed.

**Using what you reference.** Naming a resource in a request (a volume in a container, a node in a swarm or cluster, a VM or SSH profile, a certificate or volume for S3, the swarm or cluster a clone goes to, the swarms and clusters whose load balancers serve a certificate, the SSH profile another one inherits from) needs `use` on it, which `operate` includes. An SSH profile that inherits another's key needs `use` on the original only when it is created: from then on, `use` on the inheriting profile is enough to use it. `ssh-profile:update` (an `admin` action) replaces a profile's key or password, for the profiles inheriting from it too.

**The WireGuard overlay** is the type `network`, one resource with id `*`. Its two actions, both at the `operate` level, let people reach the API over WireGuard ([WireGuard access for operators](wireguard-access)):

| Scope | Grants |
|---|---|
| `nimbus:network:*:enroll` | enroll, list, download the config of and revoke your own devices |
| `nimbus:network:*:enroll-others` | enroll a device for another user, who must hold `enroll` already (their own scopes or a group's), and, with `enroll`, list, download and revoke anyone's devices |

`enroll-others` gives the user a way onto the overlay, never a right in the API: they still need their own scopes. The built-in `admin` and `operator` groups hold both; `admin-read` neither. Grant `enroll-others` together with `enroll`. Who is allowed on the overlay stays an administrator's decision: only they grant `enroll`.

**Lists** show only what the caller can read. **Tasks** are shown when the caller can read the task's resource or its node; **node events**, when the caller can read the node.

**Refusals.** A resource the caller cannot read answers `404`, as if it did not exist. One they can read but not act on answers `403` naming the scope it needs, e.g. `forbidden: requires nimbus:node:node-1:reboot`.

In Go, the SDK returns these as `*sdk.APIError`: `errors.Is(err, sdk.ErrForbidden)` (or `sdk.ErrNotFound`, `sdk.ErrUnauthorized`) tells them apart, and `RequiredScope()` gives the scope a `403` names.

**What can I do?** `nimbus iam whoami` shows who you are signed in as, your groups and every scope you hold (your own and your groups'):

```bash
$ nimbus iam whoami
User:   dev@example.com (user-1a2b3c4d)
Groups: operator
Scopes:
  nimbus:container:*:operate
  ...
```

The API gives the same as `GET /v1/iam/me`. `POST /v1/iam/me/can` answers whether you may take given actions, by the rules above, so a client can show only what will work:

```json
{"checks": [
  {"action": "node:reboot", "id": "node-1"},
  {"action": "container:create", "parent": "swarm:swarm-1"}
]}
```

answers `[true, false]`, one per check, in order. An action on the type, such as `create` or `manifest:apply`, takes no `id` (one given is ignored); for a create, `parent` is the swarm or cluster it would go into. A resource that does not exist answers `false`; an unknown action is a `400`. Up to 500 checks per request.

**Open to any signed-in user:** container sizes, VM images, VM profiles (list and get), tasks and node events (filtered as above), and your own API keys, refresh tokens, password and groups.

### Which scopes are accepted

Saving a user's or a group's scopes checks each `nimbus:<type>:<id>:<permission>`:

- `<type>` is a type with actions: `node`, `vm`, `vm-profile`, `swarm`, `k8s`, `container`, `service`, `secret`, `config`, `volume`, `s3`, `loadbalancer`, `certificate`, `ssh-profile`, `manifest`, `network`;
- `<id>` is `*` or the ID of a resource that exists (not its name: `nimbus:node:mgr:reboot` is refused and names the ID to use);
- `<permission>` is an action of that type, a level (`read`, `operate`, `admin`) or `*`; an action of another type (`nimbus:node:x:attach-volume`) is refused. For `k8s` and `s3`, whose scopes K3s and RustFS read, any word is accepted.

`ssh` is different: `nimbus:ssh:<node-id|*>:<role>` names a node and an [SSH role](ssh.md#ssh-roles), and lets the holder log in to that node with that role. The role must exist (`no SSH role "devops"`), `*` is not a role, and registering such a scope is checked the same way. An ssh scope grants nothing in the API, whatever the role is called (`nimbus:ssh:*:admin` is not the admin level), is never put in a token, and no built-in group has one. `GET /v1/iam/catalog` lists it under `role_types`. See [SSH to nodes](ssh).

Every endpoint's action and level is declared in [`internal/iam/catalog.go`](https://github.com/docknimbus/nimbus/blob/master/internal/iam/catalog.go); a test fails when an endpoint has none.

:::warning Upgrading
Before this check, every signed-in user could call every endpoint. After it, a user who is not an administrator can do only what their scopes grant. Give them groups with the scopes they need before upgrading.
:::

---

## Groups

Groups are named collections of scopes. Assign a group to a user instead of managing individual scopes.

### Built-in groups

Each built-in group holds one level on every resource type (`nimbus:<type>:*:<level>`, for `node`, `vm`, `swarm`, `k8s`, `container`... — the types listed in [Which scopes are accepted](#which-scopes-are-accepted)):

| Group        | Level     | Grants                                                                 |
|--------------|-----------|------------------------------------------------------------------------|
| `admin`      | `admin`   | Everything on every resource                                           |
| `operator`   | `operate` | Every action up to `operate`: start, stop, reboot, deploy, enrolling WireGuard devices (their own and others'); not `admin` actions such as deleting a node |
| `admin-read` | `read`    | Read-only access to every resource (no WireGuard enrollment)           |

Nimbus writes their scopes when the API starts, so a resource type added in a new version joins them on upgrade. They cannot be renamed, deleted or have their scopes changed; to give a different set, create your own group.

Admin users need no group: they can do everything, and their tokens carry the `admin` group's `k8s` and `s3` scopes.

### Create a group

```bash
nimbus iam group create \
  --name developers \
  --description "Dev team" \
  --scope "nimbus:k8s:cls-abc123:admin" \
  --scope "nimbus:s3:s3-xyz789:read"
```

### List, rename and delete groups

```bash
nimbus iam group list
nimbus iam group members --group <group-id>                       # users in the group
nimbus iam group update --group <group-id> --name ops --description "Operations"
nimbus iam group delete <group-id>                                # custom groups only
```

### Update group scopes

Replaces the group's scope list entirely. Each scope is checked (see [Which scopes are accepted](#which-scopes-are-accepted)); `external:` scopes must be registered first.

```bash
nimbus iam group set-scopes \
  --group <group-id> \
  --scope "nimbus:k8s:cls-abc123:admin" \
  --scope "nimbus:k8s:cls-xyz999:read"
```

### A user's own scopes

A user can also hold scopes directly, besides their groups'. `set-scopes` replaces them, checked as a group's are:

```bash
nimbus iam user set-scopes --user USER_ID --scope "nimbus:vm:*:read"
nimbus iam user scopes --user USER_ID          # print them
```

### Scopes as a JSON file

A list of scopes can be kept in a file: a JSON list of scope strings, as Nimbus stores them.

```json
[
  "nimbus:ssh-profile:*:create",
  "nimbus:vm:*:read",
  "nimbus:vm:vm-172cf5de:operate"
]
```

`scopes` prints a group's or a user's list in that form, and `set-scopes --file` sets it (`--file -` reads standard input), so a list can be saved, edited or kept in a repository, and applied again:

```bash
nimbus iam group scopes --group GROUP_ID > developers.json
# edit developers.json
nimbus iam group set-scopes --group GROUP_ID --file developers.json

nimbus iam user set-scopes --user USER_ID --file - < scopes.json
```

Duplicates are dropped and the list is sorted. A file that is not a list of strings is refused before anything is sent; each scope is then checked as in [Which scopes are accepted](#which-scopes-are-accepted), and one that is refused leaves the scopes as they were. `--file` and `--scope` cannot be combined. `[]` clears the scopes. Group and user IDs differ between installations, so the file holds only the scopes, not whose they are.

---

## User group membership

```bash
# Add user to a group
nimbus iam user-group add --user USER_ID --group GROUP_ID

# Remove user from a group
nimbus iam user-group remove --user USER_ID --group GROUP_ID

# List a user's groups
nimbus iam user-group list --user USER_ID
```

---

## Kubernetes access

Nimbus gives each level on a K3s cluster the role Kubernetes already defines for it, through three RBAC bindings:

| Binding | OIDC group | Kubernetes role |
|---------|------------|-----------------|
| `nimbus-k8s-<cluster-id>-read`    | `nimbus:k8s:<cluster-id>:read`    | `view`: see most resources, but not Secrets; change nothing |
| `nimbus-k8s-<cluster-id>-operate` | `nimbus:k8s:<cluster-id>:operate` | `edit`: create, change and delete workloads; **read and change Secrets** |
| `nimbus-k8s-<cluster-id>-admin`   | `nimbus:k8s:<cluster-id>:admin`   | `cluster-admin`: everything |

The agent on the control node creates the bindings that are missing: when the cluster is created, and on a cluster that already exists, after the agent is updated or restarted. A binding that exists under one of these names is left as it is. If they cannot be created, the node gets a `cluster_access_error` event and the agent keeps trying.

Upgrading what Nimbus installs on a cluster, its load balancer (`k8s:lb-upgrade`) or its NVIDIA device plugin (`k8s:gpu-plugin-upgrade`), is an `operate` action.

Every level can download the kubeconfig (`k8s:kubeconfig` is a `read` action). It holds no credentials: `kubectl` asks Nimbus for a token of the user's own. The same goes for `nimbus kubectl` (`k8s:kubectl`), which needs no direct connection to the cluster.

Kubernetes reads the scopes from that token, which lasts up to one hour. A scope you remove stops working in the Nimbus API at once, but in `kubectl` only when the user's current token expires.

A user whose token contains `nimbus:k8s:cls-abc123:admin` (from a direct scope, group scope, or wildcard expansion) gets `cluster-admin` on that cluster. No other clusters are affected. The permission `*` reaches the token as `admin`.

#### Services on a cluster

`nimbus service deploy --cluster` has the same limits: Kubernetes applies the manifest with the rights of the user who deployed it. With `operate`, a manifest that declares a `Namespace`, a `ClusterRoleBinding` or a custom resource is refused, and the service shows the reason. It takes `admin` on the cluster. Access to services only, such as `nimbus:service:*:operate`, includes no rights in the cluster: deploying or changing a manifest needs `operate` on the cluster too.

- The service keeps the rights of who last wrote its manifest. Starting, stopping or deleting it uses those, whoever does it and even if that user lost them since. Deploying or updating it again replaces them.
- A Nimbus manifest (`manifest:apply`) applies what it declares as an administrator of the cluster.
- Services deployed before this limit existed keep working as they did, as an administrator of the cluster, until their manifest is written again.
- The agent on the cluster's control node must be up to date. With an older one, only administrators of the cluster can deploy manifests on it.

`operate` is not a barrier between users of the same cluster. The role `edit` covers every namespace, and unless Pod Security is configured its pods can mount folders of the node they run on.

### Custom Kubernetes roles

Beyond `read`, `operate` and `admin`, you can define any permission word in Nimbus and map it to any Kubernetes `ClusterRole` or `Role` via `kubectl`. Nimbus emits the scope string as-is into the token's `groups` claim — K3s enforces whatever binding you create.

**Example: give a team `devops` access with a restricted role**

**Step 1 — Create the group and scope in Nimbus**

```bash
# Create a group for the devops team
nimbus iam group create \
  --name devops \
  --description "DevOps team — deploy access on cls-abc123" \
  --scope "nimbus:k8s:cls-abc123:devops"
```

The scope format is validated as `nimbus:<type>:<resource-id>:<permission>` (see [Which scopes are accepted](#which-scopes-are-accepted)); for `k8s` the permission is any word — `devops`, `ci`, `readonly-ops`, anything you choose. In the Nimbus API itself such a word grants nothing; only Kubernetes reads it.

**Step 2 — Create the Kubernetes binding**

Get the kubeconfig for the cluster and create the binding:

```bash
export KUBECONFIG=~/.kube/cls-abc123.yaml

# Bind the OIDC group to a Kubernetes ClusterRole of your choice
kubectl create clusterrolebinding nimbus-k8s-cls-abc123-devops \
  --clusterrole=edit \
  --group="nimbus:k8s:cls-abc123:devops"
```

You can use any built-in role (`edit`, `view`, `cluster-admin`) or a custom `ClusterRole` you define.

**Step 3 — Assign the group to a user**

```bash
nimbus iam user-group add --user USER_ID --group GROUP_ID
```

The user's next token will contain `nimbus:k8s:cls-abc123:devops` in the `groups` claim. K3s matches it to the binding and grants `edit` access on that cluster only.

:::note
Nimbus does not manage custom K3s bindings — you create and maintain them with `kubectl`. If the cluster is deleted, remove the binding manually or it becomes orphaned (harmless, but untidy).
:::

---

## UI

The IAM page (`/iam`) has four tabs, each with its own link: **Users**, **Groups**, **Clients** (OIDC clients) and **Scopes** (registered `external:` scopes).

- **A user** (`/iam/users/<id>`) has tabs for their direct **Scopes**, **Groups**, **API Keys**, **SSH Keys** and **Refresh Tokens**, each with a link (`/iam/users/<id>/groups`…). The users list shows how many direct scopes each has and their Linux username; **Edit** changes it until it is locked (see [Linux usernames](ssh.md#linux-usernames)).
- **A group** (`/iam/groups/<id>`) shows its scopes and its members.

Scopes are shown as a table: one row per type and resource, with the permissions granted on it; the raw scope shows on hover. **Copy as JSON** copies them as a JSON list, the form `set-scopes --file` reads.

Editing scopes (creating a user or group, or **Edit Scopes**) builds them from the catalog: type, then resource (all, or one by name), then level or action. A registered `external:` scope is added the same way: **External (OIDC client)**, then the client, then its permission. The **JSON** switch shows the same list as JSON to edit or paste; while it is not a list of strings it says what is wrong and **Save** waits. Built-in groups cannot be edited.

Every form has a link too: `/iam/users/create`, `/iam/groups/<id>/edit`, `/iam/users/<id>/edit-scopes`, `/iam/users/<id>/add-ssh-key`… and Ctrl+K finds users and groups by name.
