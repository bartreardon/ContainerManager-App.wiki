# ContainerManager

A native macOS app for [Apple's `container`](https://github.com/apple/container) — Linux
containers, container machines, images, networks and volumes — without dropping to a
terminal.

It isn't a wrapper around the CLI. The app links `container`'s own Swift client libraries
and talks to its background services over XPC, so lists, lifecycle actions, pulls,
networks and volumes go through the same APIs the `container` command uses. The CLI is
shelled out to for four things only: `system start`, `system stop`, `build`, and opening a
shell in Terminal.app.

**[Download the latest release](https://github.com/bartreardon/ContainerManager-App/releases/latest/download/ContainerManager.dmg)**

## Start here

- **[Quick start](Quick-Start)** — install, first container, first stack, in about five minutes.
- **[Examples](Examples)** — worked setups: WordPress, Gitea with a runner, a static site, a compose import.
- **[Fleet GitOps lab](Fleet-GitOps-Lab)** — the long one: a Fleet server, a Git server and CI that
  configures Fleet on every push, all on one Mac.

## What it does

| Section | What you get |
|---|---|
| **[Stacks](Stacks)** | Several containers stood up as one unit — a network, volumes and services, wired together. Templates, custom stacks, or an imported `docker-compose.yml`. |
| **Containers** | Create, start, stop, kill, delete. Logs, an integrated terminal, export a filesystem, reclaim unused disk space. Containers that back a machine or a `container cluster` node aren't listed, as with `container ls`. |
| **[Machines](Machines)** | Persistent Linux VMs with your home directory shared in — a place to work, not a place to run apps. |
| **[Images](Images-and-Builds)** | Pull with progress, build from a Dockerfile, save and load OCI archives, find and delete unused ones. |
| **[Networks](Networking-and-DNS)** | NAT or host-only, custom CIDR, grouped by the stack that made them. |
| **Volumes** | Named storage that outlives containers, with sizes, labels and grouping. |
| **[Settings](Settings-and-Updates)** | Updates for both the app and `container`, service restart, local DNS setup, diagnostics. |

Every list groups related items — by stack, by label, by what uses an image — and group
headers collapse and stay collapsed. There's a menu bar item for status and quick access
to running machines and stack web UIs when no window is open.

## Requirements

- A Mac with **Apple silicon**.
- **macOS 26** or later.
- **`container` 1.6.1** or later installed. The app is built against 1.7.1, which is the
  version to be on. If your installed version is older than 1.6.1, the app says so and
  offers to update it.

You don't need to start `container`'s services yourself — if they aren't running, the app
shows a gate screen with a **Start** button. The first start downloads a Linux kernel and
can take a few minutes.

## The one thing worth knowing up front

Out of the box, **containers reach each other by IP address, not by name**. Nothing
resolves container names until a DNS domain is configured, so a stack's services are wired
together by substituting real addresses when each container is created — see
[how services find each other](Stacks#how-services-find-each-other). It's handled for you,
including after a restart when addresses change, but it explains a lot of the app's design
if you're coming from docker-compose.

You can turn names on. **[Settings ▸ Local DNS](Networking-and-DNS#local-dns)** configures
`container`'s local domain, after which containers resolve each other by name — `db` or
`db.test` — as well as being reachable that way from your Mac. It needs your administrator
password once, so the app doesn't assume it and stacks keep working either way.
