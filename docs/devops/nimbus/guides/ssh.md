---
sidebar_position: 8.7
sidebar_label: "SSH to Nodes"
title: "SSH access to nodes for people"
---

# SSH access to nodes for people

People log in to nodes with their own account, granted by IAM like everything else: a scope says which nodes, and an **SSH role** says what the account gets there. Nobody shares a key, and nothing about a person stays on a node once their access is gone.

```bash
nimbus node ssh-access worker-1 --enable      # an administrator, once per node
nimbus ssh worker-1                           # anyone with a scope for it
```

## How it fits together

- **A scope** `nimbus:ssh:<node-id|*>:<role>` lets a user (or a group's members) log in to a node, or to every node, with that role. The permission is always a role name: `*` is refused, and so is a role that does not exist (`no SSH role "devops"`).
- **An SSH role** is what the account gets on the node: passwordless sudo or none, extra groups, a shell and an optional init script.
- **The account** is the user's own, the same name and UID on every node.
- **The key** is one of the user's SSH public keys. At login Nimbus signs a certificate for it, valid for 5 minutes; nodes trust only certificates signed by the control plane.
- **The connection** goes through the Nimbus API and the node's agent tunnel to the node's sshd, so port 22 does not have to be reachable from your machine. SSH stays encrypted end to end: Nimbus relays bytes it cannot read.

Revoking is immediate: see [Revocation](#revocation).

### Administrators need a scope too

Being a Nimbus administrator does not log you in to nodes. An administrator who needs a shell gives themselves a scope, e.g. `nimbus:ssh:*:admin`, so who can reach a root shell is always written down. That scope grants nothing in the API: `admin` here is the SSH role's name, not the admin level. The built-in groups (`admin`, `operator`, `admin-read`) have no ssh scope.

## SSH roles

Only administrators see and manage SSH roles, since a role's init script runs as root on every node it applies to.

Two are built in and cannot be changed or deleted:

| Role    | Sudo         | Groups | Shell       | Port forwarding |
|---------|--------------|--------|-------------|-----------------|
| `user`  | none         | none   | `/bin/bash` | no              |
| `admin` | passwordless | none   | `/bin/bash` | yes             |

For anything else, create your own:

```bash
nimbus ssh role create devops --group adm --group systemd-journal --init-script ./devops.sh
nimbus ssh role list
nimbus ssh role get devops
nimbus ssh role update devops --sudo --shell /bin/zsh
nimbus ssh role update devops --port-forwarding
nimbus ssh role update devops --no-init-script
nimbus ssh role delete devops
```

- **Name:** a lowercase letter, then lowercase letters, digits or `-`, up to 32. Scopes name it, so it cannot change.
- **Sudo:** Nimbus accounts have no password, so sudo is passwordless (`--sudo`) or none.
- **Groups:** Linux group names, each once. `docker`, `lxd` and `disk` are **root-equivalent**: their members can become root, so the CLI and the UI warn about them.
- **Shell:** an absolute path, `/bin/bash` by default.
- **Port forwarding:** whether the role's certificates allow `ssh -L` and `-R` (`--port-forwarding`, `--port-forwarding=false`). Off unless set. Agent forwarding is never allowed: use `ssh -J` to go further.
- **Init script:** up to 64 KiB of bash, run as root when the account is created and when its role changes. Use it for packages, dotfiles and folders. What grants power belongs in sudo and groups, which Nimbus can undo; it cannot undo what a script did.

A user with several roles on a node gets them merged: sudo if any role has it, every role's groups, port forwarding if any role allows it, the first role's shell (by name) and every role's init script. A scope naming the node overrides the `*` ones: `nimbus:ssh:*:admin` with `nimbus:ssh:worker-1:user` is `user` on `worker-1` and `admin` everywhere else.

Changing a role updates the accounts that have it on every node, at once.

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

## Enabling a node

Logging in is off on every node until an administrator turns it on, from the Nodes page (select nodes, **SSH access**) or the CLI:

```bash
nimbus node ssh-access worker-1 --enable
nimbus node ssh-access worker-1 --disable
```

It needs a ready node whose agent can do it: an older agent is refused with `update the agent first (nimbus node agent update worker-1)`. The agent then:

- creates the group `nimbus`, which marks the accounts Nimbus creates;
- writes the CA's public key to `/etc/ssh/nimbus_user_ca.pub`;
- adds `/etc/ssh/sshd_config.d/50-nimbus.conf`, checks it with `sshd -t` and reloads sshd. A drop-in sshd refuses is removed again and the task fails with sshd's message: nothing else changes. `/etc/ssh/sshd_config` itself is never edited; it must `Include /etc/ssh/sshd_config.d/*.conf`, as Ubuntu and Debian do.

Every setting of the drop-in is inside `Match Group nimbus`: only Nimbus accounts trust the CA, log in by certificate alone (`AuthorizedKeysFile none`) with their username as the one principal, and get no agent or X11 forwarding. Every other account, the control plane's own SSH profile included, logs in exactly as before.

Disabling removes the drop-in and the CA key, then revokes every Nimbus account on the node (below). Homes stay. The node's page shows **SSH Access** enabled or disabled, and the progress of either is in the activity dock and in `nimbus node events <node>`.

## Logging in

```bash
nimbus ssh list                          # the nodes you can log in to, and your roles
nimbus ssh worker-1
nimbus ssh worker-1 -- uptime            # a command
nimbus ssh worker-1 -- -L 8080:localhost:80   # ssh options, when your role allows it
nimbus ssh -i ~/.ssh/work_ed25519 worker-1
```

`nimbus ssh` runs your own OpenSSH client. The key is the one `-i` names, else the first of ssh-agent's keys, then of `~/.ssh/id_*`, that is registered with `nimbus iam ssh-key add`. Nimbus signs a 5-minute certificate for it, writes the node's host keys (from its agent's heartbeat) to `~/.nimbus/known_hosts` under `nimbus-node-<node-id>`, and runs ssh with `StrictHostKeyChecking=yes` through `nimbus ssh proxy <node>`, which relays to the node's sshd. The certificate is in a temporary folder under `~/.nimbus` that only you can open, removed when ssh ends.

Your **first login** to a node creates your account there, with your role, and waits for the node to do it, up to 30 seconds. Later logins need nothing from the node. A node page shows the command to copy (`nimbus ssh <node>`) when you can log in to it.

Each login is recorded in the audit log (`nimbus audit`, session `ssh`), from the moment the connection opens until it ends.

## Revocation

Revoking takes effect at once, on the nodes and on open sessions:

- **Remove the scope**, a group's scope, the user from the group, or **delete the user**: the control plane sends the affected nodes their new list of accounts. The node removes the account's principals file and sudo rule, locks and expires it, takes it out of its groups, and ends its processes (`loginctl terminate-user`, then `pkill -KILL`). An open `nimbus ssh` session is closed within 5 seconds.
- **Change a user's roles** on a node, or **change a role**: the accounts are updated in place (groups, sudo, shell; the new role's init script runs). Open sessions on that node are closed, since they were opened with the old role.
- **Disable the node**: every Nimbus account there is revoked as above.
- **Remove a key**: the next login with it is refused. Sessions already open with it stay until their access goes, as above.

A revoked account keeps its home and its UID: if access comes back, the same account is unlocked.

## Refusals

| Message | What to do |
|---|---|
| `SSH access is not enabled on node worker-1` | An administrator runs `nimbus node ssh-access worker-1 --enable`. |
| `you have no SSH access to node worker-1: it takes a scope nimbus:ssh:<id>:<role> or nimbus:ssh:*:<role>` | Ask for a scope; `nimbus ssh list` shows the ones you have. |
| `... is not one of your SSH keys` | Register the key: `nimbus iam ssh-key add`. |
| `none of the keys in ssh-agent or ~/.ssh/id_* is one of your registered SSH keys` | Name one with `-i`, or register yours. |
| `an account named ana that Nimbus did not create is on worker-1: an administrator can change your Linux username` | The node already has a local account with your name. Nimbus never takes it over: an administrator renames your Linux username (`nimbus iam user update <id> --linux-username ...`), and the next login creates the new account. |
| `the local account deploy on worker-1 already uses UID 20004, your account's` | A local account holds your UID: an administrator must free it on that node. |
| `node worker-1 has not created your account within 30s` | The node's agent is busy or offline: try again shortly. |
| `the node's agent (...) cannot set up SSH access: update the agent first` | `nimbus node agent update <node>`. |

An init script that fails does not block the login: its output is a warning in the node's events.
