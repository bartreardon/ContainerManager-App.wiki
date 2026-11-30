# Networking and DNS

## Networks

**Networks ▸ +** creates a NAT or host-only network, optionally with a CIDR you choose.
Each stack gets its own, named `<stack>-net` and labelled with the stack, which is how the
list groups them. The built-in `default` network can't be deleted.

Containers on the same network reach each other directly by address. A container's address
is shown in its detail pane and in the lists.

## Published ports

A published port maps a port on your Mac to one in the container:

```
8080:80            host 8080 → container 80
8443:443/tcp       with an explicit protocol
127.0.0.1:8080:80  bound to a specific host address
```

Published ports are how you reach a container from your browser, and — unlike container
addresses — `localhost:8080` doesn't change when things restart. That makes it the right
thing to put in any configuration a service records about itself.

> **On macOS 27 beta** published ports currently accept a connection and then reset it, so
> `localhost:<port>` doesn't reach the container while its own address still works. This is
> apple/container issue #2029, upstream, and not worked around here. See
> [Troubleshooting](Troubleshooting#published-ports-dont-work-on-macos-27).

## Reaching containers by name

A container's resolver is its **network gateway**. Whether that gateway answers for
container names depends entirely on whether a **DNS domain is configured**:

- **No domain (the default).** Nothing resolves. `getent hosts my-database` from inside a
  container fails, and a compose file whose services talk to each other by name won't work
  as written.
- **A domain configured** ([below](#local-dns)). Containers resolve each other by name,
  both as `my-database.test` and — thanks to the search domain — as bare `my-database`.

Because the app can't assume you've set a domain up, stacks are wired by substituting real
addresses when each container is created, and re-substituting them when a stack starts and
addresses have changed. That works either way. See
[how services find each other](Stacks#how-services-find-each-other).

**Resolving a name is not the same as reaching it.** Names resolve globally — a container
on one network can look up a container on another — but routing is still per-network, so
you'll get an address you can't connect to unless you share a network.

## Local DNS

`container` can make containers reachable **from your Mac** by name — `my-app.test` in a
browser instead of an address that changes. **Settings ▸ Local DNS** sets it up. A domain
is lowercase letters, digits and hyphens, each label up to 63 characters; what you type is
lowercased.

It isn't only for your Mac: **containers get the names too**, so once a domain is
configured a stack's services can address each other by name instead of by IP. Names
survive restarts where addresses don't, which makes them the better thing to configure a
service with — the catch being that it only works on a Mac where this has been set up.

### What it does

Two separate things have to line up, which is why it's easy to end up half configured:

1. A **resolver entry** at `/etc/resolver/<domain>`, so macOS routes those queries to the
   container service. Written by the [privileged helper](Settings-and-Updates#privileged-helper)
   when it's enabled; otherwise with `sudo container system dns create <domain>`, which asks
   for your administrator password.
2. A **default domain** in `~/.config/container/config.toml`, which is what makes the
   service give each new container a name to register. No password needed, but the service
   only reads that file **at startup**.

Settings reports which halves are in place and completes whichever is missing, then
restarts the services. Following Apple's tutorial gets you the first half only — a domain
exists but nothing resolves — and that state is called out by name rather than shown as
"off".

### Two caveats

- **Existing containers don't get a name.** The name is assigned when a container is
  created, so anything already running has to be re-created before `its-name.test` resolves.
- **Restarting stops everything.** Setting up restarts the services, which stops every
  running container and machine. With
  [Restore running containers and machines](Settings-and-Updates#services) on, they start
  again afterwards.

### Turning it off

**Turn Off** clears the default domain and restarts. With the privileged helper enabled it
also removes the `/etc/resolver` entry. Without it the entry is left in place: it's inert
without a default domain, and removing it would ask for your password again for no visible
gain. To remove it anyway:

```bash
sudo container system dns delete test
```

## Reaching your Mac from a container

The reverse direction — a container calling a service running on your Mac — needs a
different mechanism, and isn't set up by this app:

```bash
sudo container system dns create host.container.internal --localhost 203.0.113.113
```

Note the upstream warnings: a localhost domain disables Private Relay, and the packet
filter rule doesn't survive a restart. See Apple's
[how-to](https://github.com/apple/container/blob/main/docs/how-to.md).
