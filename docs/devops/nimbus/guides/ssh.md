---
sidebar_position: 8.7
sidebar_label: "SSH to Nodes"
title: "SSH access to nodes for people"
---

# SSH access to nodes for people

People log in to nodes with their own account, granted by IAM like everything else: a scope says which nodes, and an **SSH role** says what the account gets there. Nobody shares a key, and nothing about a person stays on a node once their access is gone.

```bash
nimbus node ssh-access worker-1 --enable      # an administrator, once per node
nimbus ssh login worker-1                     # anyone with a scope for it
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

- installs `openssh-server` with the node's package manager (apt or dnf) when the node has no sshd. A freshly installed sshd runs with the distribution's default configuration, which may allow password logins for the node's existing local accounts: review `/etc/ssh/sshd_config` if that matters. Disabling SSH access never uninstalls it;
- creates the group `nimbus`, which marks the accounts Nimbus creates;
- writes the CA's public key to `/etc/ssh/nimbus_user_ca.pub`;
- adds `/etc/ssh/sshd_config.d/50-nimbus.conf`, checks it with `sshd -t` and reloads sshd, or starts it when it is not running (on `ssh.socket` where the distribution starts sshd on the first connection, as Ubuntu 24.04 does). Before the check it generates host keys when there are none (`ssh-keygen -A`) and creates sshd's privilege separation directory `/run/sshd` when it is missing, as systemd does when it starts sshd: a socket-activated sshd that has taken no connection since the boot has none. A drop-in sshd refuses is removed again and the task fails with sshd's message: nothing else changes. `/etc/ssh/sshd_config` itself is never edited; it must `Include /etc/ssh/sshd_config.d/*.conf`, as Ubuntu and Debian do.

Every setting of the drop-in is inside `Match Group nimbus`: only Nimbus accounts trust the CA, log in by certificate alone (`AuthorizedKeysFile none`) with their username as the one principal, and get no agent or X11 forwarding. Every other account, the control plane's own SSH profile included, logs in exactly as before.

The node's events say `SSH access requested` when you enable it, and `SSH access enabled` once the node has set sshd up. When it cannot (the task fails), SSH access is turned off again rather than shown enabled, the event `ssh_access_failed` says why (`SSH access turned off: the node could not set up sshd for it: ...`), and the node is sent a disabled list, which undoes what the attempt left. Fix the cause and enable again. A later sync of an enabled node that fails turns it off the same way: the agent fails a sync only when it cannot set sshd up, as what it refuses about one account is reported per account.

Disabling removes the drop-in and the CA key, then revokes every Nimbus account on the node (below). Homes stay. The node's page shows **SSH Access** enabled or disabled, and the progress of either is in the activity dock and in `nimbus node events <node>`.

## Logging in

```bash
nimbus ssh list                          # the nodes you can log in to, and your roles
nimbus ssh login worker-1
nimbus ssh login worker-1 -- uptime            # a command
nimbus ssh login worker-1 -- -L 8080:localhost:80   # ssh options, when your role allows it
nimbus ssh login -i ~/.ssh/work_ed25519 worker-1
```

`nimbus ssh list` shows each node's name (`-` when it has none), hostname and ID; `NODE` is any of them. A hostname more than one node has is refused (`hostname ubuntu is used by nodes node-1be6a6fd, node-77c0e2a4: use the node's ID`): use the ID or the name then.

`nimbus ssh login` runs your own OpenSSH client. Logging in is a subcommand of its own, so a node can have any name, `list` or `config` included; `nimbus ssh` alone shows the help. The key is the one `-i` names, else the first of ssh-agent's keys, then of `~/.ssh/id_*`, that is registered with `nimbus iam ssh-key add`. Nimbus signs a 5-minute certificate for it, writes the node's host keys (from its agent's heartbeat) to `~/.nimbus/known_hosts` under `nimbus-node-<node-id>`, and runs ssh with `StrictHostKeyChecking=yes` through `nimbus ssh proxy <node>`, which relays to the node's sshd. The certificate is in a temporary folder under `~/.nimbus` that only you can open, removed when ssh ends.

Your **first login** to a node creates your account there, with your role, and waits for the node to do it, up to 30 seconds. Later logins need nothing from the node. A node page shows the command to copy (`nimbus ssh login <node>`) when you can log in to it.

Each login is recorded in the audit log (`nimbus audit`, session `ssh`), from the moment the connection opens until it ends. A refused login or connection is recorded too: who, the node, and why, as the entry's end reason.

## Plain ssh, scp, rsync and VS Code

`nimbus ssh config` prints `~/.ssh/config` entries for the nodes you can log in to (as `nimbus ssh list` shows them), or for the ones you name, so your own tools log in through Nimbus too: `ssh`, `scp`, `rsync`, `git` over SSH, VS Code Remote-SSH. It only prints; put the output where ssh reads it. An Include file is the easiest to regenerate:

```bash
mkdir -p ~/.ssh/config.d
nimbus --context prod ssh config > ~/.ssh/config.d/nimbus-prod
# once, at the top of ~/.ssh/config:
#   Include ~/.ssh/config.d/*
ssh prod-worker-1
scp ./app.tar.gz prod-worker-1:/tmp/
rsync -a ./site/ prod-worker-1:site/
```

or append it: `nimbus --context prod ssh config >> ~/.ssh/config`. Each node's host is `<context>-<node>` (`default-<node>` for the default context, and a name with a short hash for a context file outside `~/.nimbus`); `--prefix lab-` makes it `lab-<node>`. A node whose name is not a plain host name (letters, digits, `.`, `_`, `-`), or that another node shares, goes by its ID in the host name; the commands always name the node by its ID, which a rename does not change. Generate it again when you get access to new nodes. An entry looks like this:

```
Match host prod-worker-1 exec "'/usr/local/bin/nimbus' '--context' 'prod' 'ssh' 'cert' '-i' '/home/ana/.ssh/id_ed25519' 'node-1be6a6fd'"
    HostName worker-1
    User ana
    ProxyCommand '/usr/local/bin/nimbus' '--context' 'prod' 'ssh' 'proxy' 'node-1be6a6fd'
    HostKeyAlias nimbus-node-node-1be6a6fd
    UserKnownHostsFile /home/ana/.nimbus/known_hosts
    StrictHostKeyChecking yes
    UpdateHostKeys no
    CertificateFile /home/ana/.nimbus/ssh/prod/node-1be6a6fd-cert.pub
    IdentityFile /home/ana/.ssh/id_ed25519
    IdentitiesOnly yes
    ForwardAgent no
```

- **A certificate per connection.** ssh runs `nimbus ssh cert` (the `Match exec`) before it connects: it signs a fresh 5-minute certificate for your key and writes it to `~/.nimbus/ssh/<context>/<node-id>-cert.pub`, a file only you can read in a folder only you can open, with the node's host keys in `~/.nimbus/known_hosts`. It is quiet when it works and says why on stderr when it does not; then the entry does not apply and ssh fails to reach the host alias. Revocation works as with `nimbus ssh`: the next connection is refused, and open sessions are closed. A certificate left on disk expires within 5 minutes.
- **The same rules as `nimbus ssh login`:** the node's host keys as Nimbus knows them and nothing else, your Linux username, no agent forwarding; port forwarding (`ssh -L`) when your role allows it. Your first connection to a node may wait for your account, up to 30 seconds.
- **The key** is the one `-i` names, else the first registered key of ssh-agent, then of `~/.ssh/id_*`, as for `nimbus ssh`. The entries name it in `IdentityFile`, and pass it to `nimbus ssh cert -i`, so the certificate is always for that key.
- **A key only ssh-agent holds** (no private key file: a hardware key, a password manager's agent) works the same: `IdentityFile` is its public key, which `nimbus ssh config` writes to `~/.nimbus/ssh/<context>/agent-<hash>.pub` (or the `.pub` you name with `-i`), and ssh signs with the agent's private key, `IdentitiesOnly yes` included. Keep the agent running (`SSH_AUTH_SOCK`) where you run ssh.
- **The nimbus binary** is named by its full path, so the entries work when `nimbus` is not on your `PATH`; `--nimbus <path>` names another (after an upgrade that moves it, generate them again). The context is named too: `--context` in every command. A `--token` is not written: ssh then needs `NIMBUS_TOKEN` in its environment.
- **`ssh -G`, and tab completion** that runs it, evaluate `Match exec`: they sign a certificate too.
- **Paths with a quote or backslash are refused.** The key's path, the nimbus binary's and the context go into the `Match exec` line, which OpenSSH before 9.9 (9.6 on Ubuntu 24.04) splits without undoing escapes ([9.9 release notes](https://www.openssh.org/txt/release-9.9)): a `"`, `'` or `\` there makes ssh refuse the file or run `nimbus ssh cert` with another path. `nimbus ssh config` says so and writes nothing; spaces and `%` are fine.

VS Code Remote-SSH reads `~/.ssh/config` and its Includes: pick the host (`prod-worker-1`) from **Remote-SSH: Connect to Host**.

## Revocation

Revoking takes effect at once, on the nodes and on open sessions:

- **Remove the scope**, a group's scope, the user from the group, or **delete the user**: the control plane sends the affected nodes their new list of accounts. The node removes the account's principals file and sudo rule, locks and expires it, takes it out of its groups, and ends its processes (`loginctl terminate-user`, then `pkill -KILL`). An open `nimbus ssh login` session is closed within 5 seconds.
- **Change a user's roles** on a node, or **change a role**: the accounts are updated in place (groups, sudo, shell; the new role's init script runs). Open sessions on that node are closed, since they were opened with the old role.
- **Disable the node**: every Nimbus account there is revoked as above.
- **Remove a key**: the next login with it is refused, and the open sessions that logged in with it are closed at once. Nimbus relays SSH without reading it, so it goes by the certificates it issued: a session is tied to the keys of the user's certificates still valid when it opened, so with two keys in use within 5 minutes, removing either closes both sessions.

A revoked account keeps its home and its UID: if access comes back, the same account is unlocked.

## Former users' accounts

A revoked account stays on the node, locked, with its home. When a new user is given the same Linux username (the old user was deleted, or renamed while not yet locked), their login to that node is refused: the account there has another UID, and Nimbus never hands a former user's files to someone else. An administrator removes it:

```bash
nimbus node ssh-account list worker-1
nimbus node ssh-account remove worker-1 ana            # the account; its home stays
nimbus node ssh-account remove worker-1 ana --home     # and its home
```

`list` shows the Nimbus accounts the node reported at its last sync, with their state: `active` (a user's), `locked` (revoked) or `refused` (its name is now another user's, whose login it blocks), and `REMOVABLE`. Only a revoked account that no user has on the node any longer can be removed: an active one is refused (`remove their SSH access to the node first`), and so is any account Nimbus did not create, which the node never reports. The node checks again before it runs `userdel`: the account must be in the `nimbus` group, from UID 20000, locked and without its principals file.

In the web UI, the node's page has an **SSH Accounts** section for administrators, at `/nodes/<id>/ssh-accounts` (Ctrl+K: **SSH accounts**): select the accounts, **Remove**, type the node's name to confirm, and tick **Also delete the home directory** to delete it too. Each removal shows in the activity dock and in `nimbus node events <node>`.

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
| `ssh: Could not resolve hostname prod-worker-1` after `nimbus ssh cert worker-1: ...` | Plain ssh: `nimbus ssh cert` failed for the reason it printed, so the entry did not apply. |
| `the node's agent (...) cannot set up SSH access: update the agent first` | `nimbus node agent update <node>`. |

An init script that fails does not block the login: its output is a warning in the node's events.

## Troubleshooting

**A login is refused for an account on the node.** `an account named ana that Nimbus did not create is on worker-1` means the node has an account with the user's Linux username that is not theirs. If it is a local account (not in the `nimbus` group), an administrator gives the user another Linux username (`nimbus iam user update <id> --linux-username ...`), which works until their first successful login. If it is a former user's, `nimbus node ssh-account list worker-1` shows it as `refused` or `locked`: remove it with `nimbus node ssh-account remove worker-1 ana [--home]` (see [Former users' accounts](#former-users-accounts)), and the next login creates the new user's account.

**Enabling fails: sshd refuses the drop-in.** The task fails with sshd's own message (`sshd refuses the configuration with Nimbus's drop-in, so it was removed: ...`), SSH access is turned off again, and nothing else changes. Check on the node that `/etc/ssh/sshd_config` has `Include /etc/ssh/sshd_config.d/*.conf` before any `Match` block of its own, and that `sshd -t` passes without the drop-in: an error elsewhere in the configuration fails the check too. OpenSSH older than 8.2 does not read `sshd_config.d`.

**Enabling fails: sshd is not installed.** The agent installs `openssh-server` with the node's package manager. `the node has no package manager Nimbus knows` means it found neither apt nor dnf: install it by hand and enable again. `installing openssh-server failed` carries the package manager's message (no network, a held dpkg lock, a repository without it). An agent older than this does not install it: update the agent.

**Enabling fails: sshd is not running, and it did not start.** sshd took the configuration but neither `ssh.socket` (where enabled), `ssh` nor `sshd` started: `systemctl status ssh` (or `sshd`) on the node says why.

**Enabling is refused: update the agent first.** The node's agent predates SSH access (it does not report the `ssh_access` capability). Run `nimbus node agent update worker-1`, or `nimbus node agent update worker-1 --ssh --profile <profile>` when the agent is down, then enable again.

**`node worker-1 has not reported its SSH host keys`.** The agent sends the node's host public keys (`/etc/ssh/ssh_host_*_key.pub`) with its heartbeat. Check that sshd is installed and has host keys (`ssh-keygen -A` creates the missing ones), and wait for the next heartbeat; an agent that never reports them is older than SSH access: update it.

**The first login times out** (`has not created your account within 30s`). The node's agent did not take the `sync_ssh_accounts` task in time: it is offline, busy with a long task, or a role's init script is slow (each may run up to 10 minutes, and the account is created before it runs). `nimbus node events worker-1` shows the task and any warning; log in again once it is done, which no longer waits.

**A session closes by itself.** It ends when the user loses the scope or a role changes on that node, when SSH access is disabled, when a key it may have logged in with is removed, after an hour with nothing sent, and after 12 hours in any case. The audit log entry says which (`end_reason`).
