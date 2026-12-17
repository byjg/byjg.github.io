---
sidebar_position: 2
sidebar_label: "Kubernetes"
title: "Kubernetes Clusters (K3s)"
---

# Kubernetes Clusters (K3s)

DockNimbus deploys lightweight Kubernetes clusters using K3s. The first node becomes the control plane; additional nodes join as agents. Traffic between nodes, pod to pod included, goes over WireGuard: see [Networking](../concepts/networking.md#kubernetes-k3s).

Every node downloads K3s from its GitHub release and installs it only if it has the published checksum. A new cluster gets the version fixed in this version of Nimbus. A node that joins later gets the version its control node runs, so the cluster does not mix versions.

## Create a cluster

```bash
nimbus k8s create --name dev-k8s --nodes NODE1_ID,NODE2_ID
```

For a highly available control plane (embedded etcd, required for promote/demote):

```bash
nimbus k8s create --name dev-k8s --nodes NODE1_ID,NODE2_ID --ha
```

A node belongs to one Kubernetes cluster or one swarm at most, never both and never two: a node that is already in a swarm or in another cluster is refused (`409`, naming the group it is in), and so is a VM host. This holds for `create` and `add-node`; remove the node from its group first. The web UI offers only nodes that are ready and in no group.

`--lb` deploys EasyHAProxy as the cluster's ingress controller — see [load balancing](#load-balancing) for what it does and how to add or remove one later.

## Get kubeconfig

```bash
nimbus k8s kubeconfig --name dev-k8s > ~/.kube/dev-k8s.yaml
export KUBECONFIG=~/.kube/dev-k8s.yaml
kubectl get nodes
```

The kubeconfig endpoint is configurable via `kubeconfig_endpoint` in the API server config:
- `"public"` (default) — uses the node's public IP
- `"overlay"` — uses the WireGuard IP (only reachable from other nodes)
- `"<ip>"` — a specific IP or hostname

The address is worked out at each download, so a change of `kubeconfig_endpoint` or of the control node's IP applies to existing clusters: download the kubeconfig again. For an address the K3s certificate does not carry, the file sets `tls-server-name` to the node's WireGuard IP, which it does. `nimbus k8s list` and the dashboard show the same address.

### Several installations

`kubectl` gets its token by running the `nimbus` CLI, which needs to know the [context](../reference/configuration.md#cli-nimbusconfigjson) of the installation the cluster belongs to. Download the kubeconfig with that context:

```bash
nimbus --context prod k8s kubeconfig --name dev-k8s > ~/.kube/prod-dev-k8s.yaml
```

`kubectl` then runs `nimbus --context prod iam get-token --exec-credential`, and the names in the file start with the context (`prod-dev-k8s`), so files from several installations can be merged:

```bash
export KUBECONFIG=~/.kube/prod-dev-k8s.yaml:~/.kube/staging-dev-k8s.yaml
kubectl config use-context prod-dev-k8s
```

The dashboard asks for the context before the download. Without one, the kubeconfig uses the CLI's default context.

## kubectl through Nimbus

With a kubeconfig, `kubectl` connects straight to port 6443 of the control node. When your machine cannot reach it, go through the Nimbus API instead:

```bash
nimbus kubectl --cluster dev-k8s -- get pods -A
nimbus kubectl --cluster dev-k8s -- logs -f web-0
nimbus kubectl --cluster dev-k8s -- exec -it web-0 -- sh
nimbus kubectl --cluster dev-k8s -- port-forward svc/web 8080:80
```

Everything after `--` goes to the `kubectl` installed on your machine. It needs no kubeconfig of yours: Nimbus gives it a temporary one, with no credentials in it, and removes it at the end.

- You need at least `read` on the cluster. What you can do there is up to the Kubernetes role of your level: see [Access control](#access-control-oidc). A custom permission word works too, next to `read`.
- The agent of the control node must be of v0.12.0 or later (`nimbus node agent update NODE`) and connected.
- `--as` is refused.
- A session ends after one hour with nothing sent either way, after 12 hours in any case, and within seconds when your access is removed or reduced. Each request is in the [audit log](../concepts/security.md#audit-log).

## Add and remove nodes

```bash
nimbus k8s add-node --cluster CLUSTER_ID --node NODE_ID
nimbus k8s remove-node --cluster CLUSTER_ID --node NODE_ID
```

The control plane node cannot be removed.

A new worker installs the k3s agent in the background, which can take a minute or more. If the install fails, the node is taken out of the cluster and the cluster keeps its status. The reason is recorded as a `cluster_join_failed` event (`nimbus node events NODE_ID`).

## Promote and demote nodes

In HA clusters (created with `--ha`), worker nodes can be promoted to control plane and demoted back:

```bash
nimbus k8s promote --cluster CLUSTER_ID --node NODE_ID
nimbus k8s demote --cluster CLUSTER_ID --node NODE_ID
```

The node is first drained and taken out of the cluster, then reinstalled in its new role, with the same K3s version. Its pods move to other nodes. If it cannot be drained within two minutes, for example because of a PodDisruptionBudget, it stays as it was and the cluster shows the error. One node changes at a time: while one does, another is refused (`409`).

## Attach NFS volumes

Attach an NFS volume to a cluster as a PersistentVolume and PersistentVolumeClaim:

```bash
nimbus volume attach VOL_ID --cluster CLUSTER_ID [--size 10Gi]
nimbus volume list   --cluster CLUSTER_ID
nimbus volume detach VOL_ID --cluster CLUSTER_ID
```

This [opens the volume](volumes.md#swarms-and-clusters) to the cluster, installs `nfs-common` on all its nodes and creates the PV/PVC resources. The claim is named `nfs-<volume>`, which is what a manifest mounts. Until a volume is attached that claim does not exist, and a manifest mounting it applies cleanly and then never schedules.

## Deploy containers to K8s

```bash
nimbus container create --name web-app --k8s CLUSTER_ID \
  --image nginx:latest --size small --port 80:80
```

This creates a Deployment, Service, and Ingress (via EasyHAProxy) in the cluster.

## List and delete

```bash
nimbus k8s list
nimbus k8s delete CLUSTER_ID
```

A cluster that still has containers or services Nimbus manages (that are not terminated) cannot be
deleted, nor its last node removed: delete them first.

Every node uninstalls K3s, and the cluster shows as `deleting` until all of them have; a node whose
agent is offline uninstalls when it comes back. If an uninstall fails, the cluster stays in `error`
so the node still running K3s is not forgotten; delete it again once the node is fixed, and only the
nodes that have not uninstalled yet are retried. Removing a worker with `nimbus k8s remove-node`
leaves the cluster as it is.

## Load balancing

A cluster gets EasyHAProxy as its ingress controller when it is asked for, exactly as a swarm does:

```bash
nimbus k8s create --name dev-k8s --nodes NODE1_ID --lb
```

Without it the cluster runs fine and workloads are reachable inside it, but nothing serves Ingress objects — which is what you want when ingress is someone else's job. Containers deployed to a cluster get an Ingress with a domain in the format `<name>.<cluster-name>.nimbus`, and that Ingress needs a controller to answer it.

The decision is not permanent:

```bash
nimbus gateway lb set     --cluster CLUSTER_ID   # deploy it
nimbus gateway lb delete  --cluster CLUSTER_ID   # take it away
nimbus gateway lb upgrade --cluster CLUSTER_ID   # move it to the newest EasyHAProxy release
nimbus gateway lb env     --cluster CLUSTER_ID   # its variables, with the stats login
nimbus gateway lb list                           # every load balancer, swarm and cluster alike
```

EasyHAProxy's settings are environment variables, set with `lb set --env` or `--env-file` and kept by upgrades; see [Load balancer variables](../reference/cli.md#load-balancer-variables). In the dashboard, use **Variables** next to the load balancer.

An upgrade moves the Helm chart and the image together; see [Upgrading the load balancer](../reference/cli.md#upgrading-the-load-balancer).

The web UI has the same on the cluster's detail page, under **Load Balancer**. Removing one leaves every workload running; what stops is the ingress in front of them.

### GPU nodes and the NVIDIA device plugin

A cluster's GPU nodes are served by NVIDIA's device plugin, which advertises their GPUs to Kubernetes as `nvidia.com/gpu`. Nimbus installs it from NVIDIA's chart (`nvidia-device-plugin` from `https://nvidia.github.io/k8s-device-plugin`) through K3s's Helm controller, as it installs EasyHAProxy: the `HelmChart` `nvidia-device-plugin` in the namespace of the same name. It is installed with the cluster's first GPU node, whichever node that is, and pinned to the newest chart of that day; a cluster without GPU nodes never gets it. If NVIDIA's chart index cannot be reached then, the newest chart is installed unpinned and no release is recorded; the next factor change records the newest release of its day, which is not the one running if NVIDIA published another in between. `nimbus k8s gpu-plugin upgrade` puts the cluster on a known release. Each GPU node is labelled `gpu=true` (the plugin and GPU workloads run only there).

The GPU overcommit factor is per node, also on Kubernetes. The chart holds one config per factor, `x1`, `x2`, `x4` and `x8` (time-slicing each GPU in that many `nvidia.com/gpu`; `x1` shares nothing), and each GPU node is labelled `nvidia.com/device-plugin.config=x<factor>`. `nimbus node gpu-overcommit NODE_ID 4` changes that node's label only; the plugin on it picks the new config up without touching the other nodes.

```bash
nimbus k8s list                                    # GPU PLUGIN: the release it runs
nimbus k8s gpu-plugin upgrade --cluster CLUSTER_ID # move it to the newest release
```

An upgrade moves the chart and the plugin's image together, on every GPU node, and each node keeps its factor. The web UI has the same on the cluster's page, under **GPU Device Plugin**. A cluster that ran the device plugin Nimbus deployed before the chart (a `nvidia-device-plugin-daemonset` DaemonSet in `kube-system`, with one factor for all its nodes) has it removed when the chart is installed, at its next factor change or upgrade, so two plugins never serve the same GPUs.

### HTTPS with your own certificates

A certificate registered with `nimbus certificate create` is served, through the Ingresses that name it, by the load balancer of each cluster it names with `--cluster` (changed later with `nimbus certificate update <id> --cluster ...`); no other cluster gets it or its private key. Naming a cluster needs `use` on it. The certificate is created as the `kubernetes.io/tls` Secret `nimbus-cert-<domain>` (a wildcard's `*` written `wildcard`) in the namespaces given with `--namespace`, `default` when none is, like `nimbus secret` and `nimbus config`. A namespace that does not exist on a cluster is skipped, not created; it gets the Secret at the next sync, which follows every `nimbus service deploy` on that cluster and every certificate change. `nimbus certificate list` shows the Secret name.

```bash
nimbus certificate create --domain chat.example.lan \
  --cert chat.example.lan.crt --key chat.example.lan.key \
  --cluster prod --namespace default --namespace apps
```

An Ingress uses it by naming the Secret in `spec.tls`, for the same host; EasyHAProxy then serves that host on 443 with it:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: chat
  namespace: apps
spec:
  ingressClassName: easyhaproxy
  tls:
    - hosts: [chat.example.lan]
      secretName: nimbus-cert-chat.example.lan
  rules:
    - host: chat.example.lan
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: chat
                port:
                  number: 80
```

Deleting the certificate deletes its Secrets. Only the Secrets Nimbus created (labeled `nimbus.certificate=true`) are ever changed or deleted. To change the namespaces of a certificate, delete it and create it again.

The same certificates serve a swarm's services too: see [HTTPS with your own certificates](swarms-and-load-balancing.md#https-with-your-own-certificates) in the Swarm guide.

## Unmanaged resources

DockNimbus manages only the resources it created, so deployments applied straight through `kubectl` stay outside its control. The cluster's detail page in the web UI has an **Unmanaged Resources** panel listing those deployments.

Press **Scan** to run it. The scan is manual because each run queues a task on the control-plane node, and its result is never stored — it is a live look at the cluster rather than an inventory that can go stale.

Excluded from the listing are the cluster's own system namespaces (`kube-system`, `kube-public`, `kube-node-lease` — which is where K3s keeps CoreDNS, Traefik, metrics-server and the local path provisioner), anything carrying a `nimbus` label, and any namespace DockNimbus created. That last rule is what keeps the EasyHAProxy ingress out of the list: it is installed from a Helm chart whose labels are not DockNimbus's to set, so DockNimbus labels the namespace it creates for it instead.

The panel is read-only. It shows you what is there; removing it is still done through `kubectl`.

## Access control (OIDC)

Nimbus acts as an OIDC provider for K3s. Each level on a cluster has its `ClusterRoleBinding`, which Nimbus creates:

| OIDC group                        | Kubernetes role |
|-----------------------------------|-----------------|
| `nimbus:k8s:<cluster-id>:read`    | `view`          |
| `nimbus:k8s:<cluster-id>:operate` | `edit`, which can read Secrets |
| `nimbus:k8s:<cluster-id>:admin`   | `cluster-admin` |

Users and groups in Nimbus IAM are granted access by assigning the corresponding ARN scope. Wildcard scopes (`nimbus:k8s:*:admin`) are expanded at token issuance time to all live clusters.

See [Users & Access Management](./iam.md#kubernetes-access) for how to assign scopes.

### Custom roles

You can use any permission word beyond `read`, `operate` and `admin` — for example `devops`, `ci`, `readonly-ops`. The scope format `nimbus:k8s:<cluster-id>:<permission>` is validated by Nimbus as: type must be `k8s`, cluster ID must exist, permission is free-form. The binding between that permission word and a Kubernetes role is created with `kubectl`:

```bash
# 1. Create a group in Nimbus with the custom scope
nimbus iam group create \
  --name devops \
  --scope "nimbus:k8s:cls-abc123:devops"

# 2. Create the ClusterRoleBinding in K3s
export KUBECONFIG=~/.kube/cls-abc123.yaml

kubectl create clusterrolebinding nimbus-k8s-cls-abc123-devops \
  --clusterrole=edit \
  --group="nimbus:k8s:cls-abc123:devops"

# 3. Add a user to the group
nimbus iam user-group add --user USER_ID --group GROUP_ID
```

The token issued to that user will contain `nimbus:k8s:cls-abc123:devops` in the `groups` claim. K3s matches it to the binding and grants `edit` access.

You can also use a custom `ClusterRole` instead of a built-in one:

```bash
kubectl apply -f - <<EOF
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: deploy-only
rules:
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list", "create", "update", "patch"]
EOF

kubectl create clusterrolebinding nimbus-k8s-cls-abc123-devops \
  --clusterrole=deploy-only \
  --group="nimbus:k8s:cls-abc123:devops"
```

:::note
Nimbus does not manage custom K3s bindings. Create and maintain them with `kubectl`. If the cluster is deleted, the bindings are removed with it automatically by K3s.
:::
