# Settings and updates

**⌘,** opens Settings.

## Container Tool

Which `container` binary the app uses. **Automatic** checks the standard install location,
then Homebrew (`/opt/homebrew/bin`), then the path reported by the running services. Set a
path only to override — for a development build, say.

## Services

The status of `container`'s background services, and a **Restart** button.

Restarting stops every running container and machine, then starts the services again. It's
what you want after an update, or after changing something the services only read at
startup — the [DNS domain](Networking-and-DNS#local-dns), for instance.

You can also start and stop from the status footer in the main window's sidebar.

**Restore running containers and machines** (off by default) starts things again after
ContainerManager stops the services. Before a Stop, Restart, update or repair, the app notes
which containers, machines and stacks are running. Once the services are back, whether the
app started them or you ran `container system start` in a terminal, it starts machines, then
stacks, then the remaining containers. Stacks go through their own Start, so services come
up in order with their addresses updated.

It only covers stops ContainerManager makes, and it forgets the list if you quit the app in
between. It doesn't start anything after your Mac restarts: machines and stacks still come
back stopped then.

## Diagnostics

Shown while the services are running: what `container system status` would report. That's
the services' version, build and commit; the version of the client libraries
ContainerManager was built with; the host; the data, install and log folders, each with a
button to show it in Finder; and how many containers (and how many running) and images there
are. If the services and the client libraries are on different versions, a warning says so,
since that mismatch is behind most obscure errors. Services that are older than the
libraries but still supported get a note instead, suggesting you update when convenient. **Copy Diagnostics** puts all of it on the
clipboard.

## Local DNS

Reach containers from your Mac by name. See
[Networking and DNS](Networking-and-DNS#local-dns) for what it does, what it doesn't, and
the two caveats.

## Lists

How often the lists refresh — 2, 5, 10 or 30 seconds. Read live, so a change takes effect
on the next tick rather than needing a restart.

## Menu Bar

The menu bar item shows subsystem status and gives quick access to running machines and
stack web UIs. With it enabled, the app keeps running after you close the last window and
the Dock icon hides until you open one again.

## Privileged Helper

A small helper that does the few things needing root: installing, updating and removing the
`container` tool, and writing the `/etc/resolver` entry for [local DNS](Networking-and-DNS#local-dns).
With it enabled, none of those ask for a password each time.

It's on by default: the app registers it when it opens, and macOS asks you to allow it once
in System Settings ▸ General ▸ Login Items & Extensions (**Open Login Items…** goes there if
it's still waiting). Administrator accounts aren't asked again; other accounts are asked for
an administrator's name and password each time. **Disable Helper** removes it and keeps it
off, and everything falls back to asking for your password. **Enable Helper…** turns it back
on.

It can't be pointed at anything else. It only installs a package that is Apple's
notarized `container` installer, and it only removes the files that package's receipt
lists under `/usr/local`. It ships inside the app, so it updates along with it.

With the helper enabled, **Uninstall container…** appears in the Container Tool section. It
stops the services, removes the tool and its local DNS entries, and optionally deletes your
images, containers, volumes and machines. It isn't offered when `container` came from
Homebrew; use `brew` for that.

## Updates

The app updates itself; the `container` tool is checked against its GitHub releases.

| | |
|---|---|
| **ContainerManager** | Shows the installed version, and offers **Update…** when there's a newer one. It downloads the update, checks its signature, replaces the app and relaunches it. |
| **Apple container** | Shows the installed version and any newer one. **Update…** downloads the official installer and installs it: through the privileged helper if it's enabled, otherwise in Installer.app. It takes the newest release that has a signed installer; a newer one published without one is reported but not offered until Apple adds it. |
| **Check automatically** | Never, on launch, daily, or weekly. One automatic check per launch at most. |
| **Check Now** | Reports on both, whether or not there's anything to do. |

A pending container update also appears as a badge in the sidebar footer.

### What updating `container` does

The app stops the services so the installer can replace files cleanly, installs the official
`.pkg` (through the helper, or in Installer.app, which asks for your password), then
**restarts the services only if they were running to begin with**. If you had them stopped,
they stay stopped. A small window shows each step, with a progress bar while the package
downloads. Installing and uninstalling show the same window.

The app is built against **1.7.1**, and the minimum supported version is **1.6.1**. Older
versions fail obscurely over XPC, so you're told to update instead.

## Where the app keeps things

```
~/Library/Application Support/ContainerManager/
    Builds/             # saved Dockerfiles and their build contexts
    StackTemplates/     # imported .containerstack templates
    StackDefinitions/   # what each stack was built from, for Re-create
    StackLogs/          # how each stack was built
```

`StackDefinitions` and `StackLogs` are owner-only (`0700`) and a stack's files are deleted
with it. A definition can hold values you entered on a create form, including passwords —
the same values are already visible in plain text in the containers' own configuration
(`container inspect`), so it exposes nothing new while the stack exists, but it is why
they're cleaned up with it.

Volume labels, and stacks' display names and icons, are stored in the app's preferences.
