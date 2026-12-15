---
sidebar_position: 8.7
sidebar_label: "SSH to Nodes"
title: "SSH access to nodes for people"
---

# SSH access to nodes for people

People log in to nodes with their own account, granted by IAM like everything else: a scope says which nodes, and an **SSH role** says what the account gets there. Nobody shares a key, and nothing about a person stays on a node once their access is gone.

:::note Coming in stages
This release stores what logging in needs: SSH roles, each user's Linux username and the SSH keys they may log in with, and the control plane's SSH certificate authority. Nothing changes on the nodes yet. Logging in arrives later, with `nimbus ssh <node>`.
:::

## How it fits together

- **A scope** `nimbus:ssh:<node-id|*>:<role>` lets a user (or a group's members) log in to a node, or to every node, with that role. The permission is always a role name: `*` is refused, and so is a role that does not exist (`no SSH role "devops"`).
- **An SSH role** is what the account gets on the node: passwordless sudo or none, extra groups, a shell and an optional init script.
- **The account** is the user's own, the same name and UID on every node.
- **The key** is one of the user's SSH public keys. At login Nimbus signs a certificate for it, valid for 5 minutes; nodes trust only certificates signed by the control plane.

Revoking is immediate: remove the scope, the key or the user, and the next login is refused, because the control plane checks at every login and no certificate lives longer than 5 minutes.

### Administrators need a scope too

Being a Nimbus administrator does not log you in to nodes. An administrator who needs a shell gives themselves a scope, e.g. `nimbus:ssh:*:admin`, so who can reach a root shell is always written down. That scope grants nothing in the API: `admin` here is the SSH role's name, not the admin level. The built-in groups (`admin`, `operator`, `admin-read`) have no ssh scope.

## SSH roles

Only administrators see and manage SSH roles, since a role's init script runs as root on every node it applies to.

Two are built in and cannot be changed or deleted:

| Role    | Sudo         | Groups | Shell       |
|---------|--------------|--------|-------------|
| `user`  | none         | none   | `/bin/bash` |
| `admin` | passwordless | none   | `/bin/bash` |

For anything else, create your own:

```bash
nimbus ssh role create devops --group adm --group systemd-journal --init-script ./devops.sh
nimbus ssh role list
nimbus ssh role get devops
nimbus ssh role update devops --sudo --shell /bin/zsh
nimbus ssh role update devops --no-init-script
nimbus ssh role delete devops
```

- **Name:** a lowercase letter, then lowercase letters, digits or `-`, up to 32. Scopes name it, so it cannot change.
- **Sudo:** Nimbus accounts have no password, so sudo is passwordless (`--sudo`) or none.
- **Groups:** Linux group names, each once. `docker`, `lxd` and `disk` are **root-equivalent**: their members can become root, so the CLI and the UI warn about them.
- **Shell:** an absolute path, `/bin/bash` by default.
- **Init script:** up to 64 KiB of bash, run as root when the account is created and when its role changes. Use it for packages, dotfiles and folders. What grants power belongs in sudo and groups, which Nimbus can undo; it cannot undo what a script did.

A role named by a user's or a group's scope cannot be deleted: the error lists them. Remove those scopes first.

In the web UI, **SSH Roles** is under Configuration (`/ssh-roles`, `/ssh-roles/create`, `/ssh-roles/<id>/edit`). Not to be confused with **SSH Profiles**, which are the control plane's own credentials to deploy and update nodes.

## Linux usernames

Every user has a Linux username and a UID, the same on every node. The username comes from their email: `Ana.Silva@example.com` is `ana-silva`. A taken name gets `-2`, `-3`…, and a name the system uses (`root`, `ubuntu`, `nimbus`, `sshd`, `systemd-…` and others) gets a `u-` prefix. UIDs start at 20000, well above those of the accounts a node is set up with, and are never given twice: a deleted user's UID is not given to a new user, who would otherwise own their files on shared volumes. Users that existed before the upgrade get theirs when the API starts.

An administrator can change a username until the user first logs in to a node; after that it is locked, since renaming would leave the old account behind. The UID never changes.

```bash
nimbus iam user list                                   # LINUX USER and UID columns
nimbus iam user update <user-id> --linux-username ana
nimbus iam whoami                                      # your own
```

**An existing account is never taken over.** If a node already has an account with that name that Nimbus did not create, logging in to that node is refused rather than handing someone else's home folder over.

## Your SSH keys

Each user adds the public keys they log in with, and so can an administrator for them. A key needs a label (up to 64 characters, e.g. the machine it is on), and the same key or label cannot be added twice for a user.

```bash
nimbus iam ssh-key add --file ~/.ssh/id_ed25519.pub --label laptop
nimbus iam ssh-key list
nimbus iam ssh-key remove <key-id>
nimbus iam ssh-key list --user <user-id>    # administrators, for another user
```

In the web UI they are on the user's **SSH Keys** tab, `/iam/users/<id>/ssh-keys`, with **Add key** at `/iam/users/<id>/add-ssh-key`; Ctrl+K has **My SSH keys**. Deleting a user deletes their keys.

## The certificate authority

The control plane creates an ed25519 SSH certificate authority the first time it starts, and stores its private key sealed with the [secrets key](../concepts/security.md#secrets-at-rest). Its certificates carry the Nimbus user ID and the Linux username, and are valid for 5 minutes.
