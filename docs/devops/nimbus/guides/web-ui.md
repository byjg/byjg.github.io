---
sidebar_position: 12.5
sidebar_label: "Web UI"
title: "Finding Your Way in the Web UI"
---

# Finding Your Way in the Web UI

The web UI (port `9443` on the control plane) shows the same resources and actions as the CLI. A button you may not use is dimmed, and its tooltip names the scope it needs (see [Users & Access](iam.md#access-control)).

## Every screen has a link

The address bar always names what is on screen, so it can be bookmarked, shared or opened in another tab, and Back closes a form instead of leaving the page:

| Link | Opens |
|---|---|
| `/vms/<id>`, `/nodes/<id>`, `/swarms/<id>`, `/kubernetes/<id>` | a VM's, node's, swarm's or cluster's page |
| `/nodes/<id>/ssh-accounts` | a node's page, at its SSH accounts (administrators) |
| `/volumes/create`, `/secrets/create`… | a page's create form |
| `/volumes/<id>/edit`, `/nodes/<id>/edit-ip`… | an edit form, for that resource |
| `/iam/users/<id>/groups`, `/gateway/lb`… | a tab of a page |
| `/containers?q=web` | a list, filtered by its search box |

An edit link or a VM's link to something that does not exist (or that you cannot read) says so and goes back to the list.

## Jump to anything: Ctrl+K

**Ctrl+K** (or **Jump to** at the top of the sidebar) opens a search over:

- the pages;
- what you may create (**Create VM**, **Create volume**…), each opening its form;
- every resource you can read, by name: nodes, swarms, clusters, VMs, containers, services, manifests, volumes, secrets, configs, certificates, VM and SSH profiles, object storage, and for administrators users, groups and SSH roles. One you may change opens its edit form (**Edit volume**); otherwise its page, or its list filtered to it;
- **My SSH keys** and **Add SSH key**, for the keys you log in to nodes with;
- for administrators, **SSH accounts** of each node that takes SSH logins.

## Logs and consoles

Container logs, node logs and a VM's serial console show the colours the program printed, such as systemd's green `[  OK  ]`. Other terminal codes are left out, and the node logs' search matches the text as you read it.

## After an upgrade

Each page loads its part of the UI when you first open it. A tab left open across an upgrade asks for the old version's files, which are gone: reload it (the page always checks for the new version on load).
