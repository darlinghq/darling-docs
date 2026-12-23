# Launchers and scripts

Darling is often driven by another program: a launcher such as Bottles or Lutris, a game manager, a
CI job, or a small script of your own. This page is the interface those programs use — the commands,
their JSON, the environment, where a prefix's files come from, and what each way of running Darling
needs from the host.

If you are looking for how to *use* Darling by hand, start with [Darling shell](darling-shell.md) and
[Darling prefix](darling-prefix.md) instead; this page is the same ground seen from a program's side.

## What a launcher needs, and what provides it

| What the launcher needs | Command |
|---|---|
| install a build | the [nightly archives](#builds-for-launchers) and the packages in [Packages](community/packages.md) |
| make, update, remove, recognise a prefix | `darling prefix create`, `update`, `delete`, `detect` |
| know which mode it will get, and what would stop it | `darling status --json` |
| find an app's executable, icon, identifier and architectures | `darling-appinfo --json` |
| give the guest a host directory under a name of its own | `darpath --map` |
| translate a path between the two sides | `darpath` |
| run an app, stop the container | `darling` (or `darling open -a`), `darling shutdown` |
| put the guest's apps in the desktop menu | `darling-desktop sync` |

Everything that reports state reads only: it never starts a container, mounts anything or changes an
id, and `darling prefix detect` answers for a prefix that is not running (or not a prefix at all).
Nothing below needs root; a prefix belongs to the user who made it.

## The commands

### `darling status`

What this installation is, where it is, which mode it would run in, and what would stop it. Plain,
it is a handful of lines:

```bash
$ darling status
darling master @ c3c9276 installed in /opt/darling
mode: root (setuid-install), started privileged, installed setuid
prefix: /home/user/.darling - initialized, owned by you, writable; filesystem mode: overlayfs (recorded)
image: /opt/darling/libexec/darling - present, not owned by you
container: not running
host: user namespaces allowed, binfmt_misc not registered, muvm absent, fuse-overlayfs usable
warning: the system image is not yours to write, so a guest cannot modify a file that came with it; …
```

`--json` prints it as one object, which is what a launcher reads (trimmed here):

```json
{
  "schema": 1,
  "darling": {"branch": "master", "commit": "c3c9276", "install_prefix": "/opt/darling", "setuid": true},
  "mode": {"selected": "root", "reason": "setuid-install", "privilege": "privileged"},
  "host": {"userns_allowed": true, "apparmor_restricts_userns": false, "muvm": false},
  "prefix": {"path": "/home/user/.darling", "state": "initialized", "owned_by_user": true,
             "fs_mode": {"selected": "overlayfs", "source": "recorded", "recorded": "overlayfs"}},
  "image": {"path": "/opt/darling/libexec/darling", "exists": true, "owned_by_user": false,
            "slices": ["i386", "x86_64", "ppc", "arm64"], "emulators": ["ppc", "m68k"]},
  "container": {"running": false, "pid": null},
  "warnings": ["the system image is not yours to write, so a guest cannot modify a file that came with it; …"]
}
```

`darling --version --json` prints the same document. It answers in the situations where starting a
container would be refused (no setuid launcher, no unprivileged mode asked for), which is exactly when
a launcher needs to know why.

### `darling prefix`

```bash
$ darling prefix create ~/my-prefix     # the prefix part of a normal start, then stop
$ darling prefix detect ~/my-prefix
/home/user/my-prefix: a Darling prefix (initialized), made by master @ abc1234
$ darling prefix update                 # the setup steps again (Darling's `wineboot -u`)
$ darling prefix delete --force         # the prefix and its work directory
```

`create` does what a normal start does to the prefix and stops there; `update` runs those idempotent
steps again and gives a prefix made before the marker file existed one; `delete` needs `--force`,
refuses while the prefix has a running container, and only ever removes a directory that is a Darling
prefix. `detect` says what a directory is — a Darling prefix, an empty directory, or neither — and
exits 0 only for the first, so it can be used in a test:

```bash
if darling prefix detect ~/my-prefix; then echo ready; else darling prefix create ~/my-prefix; fi
```

The directory can be given on its own or as `--prefix DIRECTORY`; without either, the prefix is the
one `DPREFIX` or `DARLING_PROFILE` names.

A prefix made by an older Darling carries no marker file and is still recognized as one (by the
directories and files every prefix has); `darling prefix update` adopts the marker for it.

### `darling-appinfo`

What a bundle says about itself:

```bash
$ darling-appinfo /Applications/Chess.app
/Applications/Chess.app
  name: Chess
  identifier: com.apple.Chess
  version: 3.18
  needs macOS: 10.9.0 or later
  executable: Contents/MacOS/Chess (CFBundleExecutable)
  architectures: x86_64, arm64
  icon: /Applications/Chess.app/Contents/Resources/AppIcon.icns (16x16, 32x32, … 1024x1024)

$ darling-appinfo --icon-out chess.png /Applications/Chess.app   # the largest embedded PNG
```

It reads the bundle's `Info.plist` (XML or binary) and follows the same rules the loader does:
`CFBundleExecutable`, then `NSExecutable`, then the bundle's own name for the executable;
`CFBundleIconFile` (with or without its `.icns` extension), then `CFBundleIconName`, then the only
`.icns` in `Contents/Resources` for the icon; and the architectures of the executable from its Mach-O
header. It needs no prefix and no container, so a launcher can use it on any bundle on the host.

### `darpath`

Paths, and the guest's names for host directories:

```bash
$ darpath -d ~/games/Chess.app/Contents/MacOS/Chess      # host path -> guest path
/Volumes/SystemRoot/home/user/games/Chess.app/Contents/MacOS/Chess
$ darpath -l /Volumes/Games/Chess.app                     # guest path -> host path
/home/user/games/Chess.app

$ darpath --map Games ~/games                             # /Volumes/Games -> ~/games
Games -> /Volumes/SystemRoot/home/user/games
$ darpath --maps --json
[{"name": "Games", "host_path": "/home/user/games", "target": "/Volumes/SystemRoot/home/user/games"}]
$ darpath --unmap Games
```

A mapping is a symbolic link in the prefix (`<prefix>/Volumes/<name>`), so a running container sees it
at once and nothing is mounted. The names the system image owns (`SystemRoot`, `DarlingEmulatedDrive`)
cannot be used, and a *mapping of your own* may not name the host's root: the guest already reaches it as
`/Volumes/SystemRoot`. Any other host directory can be mapped, system directories such as `/dev` or `/etc`
included, since the guest reaches every host path through `/Volumes/SystemRoot` anyway. Once a directory is mapped, `darpath -d` names paths under it by the mapping.

## JSON

Every command that takes `--json` prints one document with `"schema": 1`, and the keys are the
interface: a field that is unknown is `null`, and every value a program switches on is one of a fixed
set of strings (`status`'s `mode.selected`, `prefix.state`, `prefix.fs_mode.selected`; the prefix
commands' `kind` and `state`; `appinfo`'s `executable_source`). Adding a field does not change the
schema; removing or renaming one does.

## Environment

| Variable | Meaning |
|---|---|
| `DPREFIX` | the prefix, as an absolute path (default `~/.darling`) |
| `DARLING_PROFILE` | a named prefix at `~/.darling.<name>`, for keeping applications apart |
| `DARLING_ROOTLESS` | run in a user namespace of your own (no setuid needed) |
| `DARLING_NONROOT` | run without namespaces at all; the prefix is a copy of the system image |
| `DARLING_NOOVERLAYFS` | `1` copies the image instead of overlaying it, `0` forces the overlay |
| `DSERVER_LOG_LEVEL` | how much darlingserver writes to its log in the prefix |

A program started with `darling <path>`, `darling shell` or `darling exec` gets the launcher's
environment. The exceptions are `PATH`, `HOME` and `TMPDIR`, which are set to the guest's own values,
and `LD_LIBRARY_PATH` and `LD_PRELOAD`, which are not passed on because they name the host's own ELF
libraries. Remove anything the guest shouldn't see, such as access tokens, before starting it.

The container itself is different when the launcher is installed setuid root. `launchd` and the programs
it starts, which include the applications started with `darling open`, only get a fixed list of variables:
the host's display (`DISPLAY`, `WAYLAND_DISPLAY`, `XAUTHORITY`), its `XDG_RUNTIME_DIR`, its D-Bus session
bus (`DBUS_SESSION_BUS_ADDRESS`), its PulseAudio server (`PULSE_SERVER`, `PULSE_RUNTIME_PATH`,
`PULSE_COOKIE`), its Kerberos configuration (`KRB5_CONFIG`), the choice of Vulkan
drivers (`VK_DRIVER_FILES` and similar) and a few of Darling's own settings.

The mode is decided from what the launcher has, not from what it wants:

| Mode | Made by | Needs |
|---|---|---|
| root | the launcher installed setuid root, or run by root | the capability to mount: `CAP_SYS_ADMIN` in a container |
| rootless | `DARLING_ROOTLESS=1` with an unprivileged launcher | unprivileged user namespaces (Linux 5.11 or later for the overlay inside one) |
| nonroot | `DARLING_NONROOT=1`, or a build for a host without user namespaces | nothing: no namespaces and no mounts, but the prefix holds a copy of the image |

On a host that restricts unprivileged user namespaces — Ubuntu 23.10 and later do, through AppArmor —
the rootless mode is refused with a message that says so; an AppArmor profile for the `darling`
launcher allows it. A *privileged* launcher always takes the root mode, whatever the environment says,
so an unprivileged mode inside a container needs the container to run the launcher as a non-root user.

## Where the guest's files come from

`/` inside the guest is the prefix. Three names are special:

| Guest path | What it is |
|---|---|
| `/Volumes/SystemRoot` | the host's root file system |
| `/Users/<name>/LinuxHome` | the host's home directory |
| `/Volumes/<name>` | a host directory a mapping gave that name (`darpath --map`) |

Everything else is the prefix's own: the writable layer on top of the installation's system image
(`<installation>/libexec/darling`), assembled with overlayfs, with fuse-overlayfs or with a copy, in
that order of preference.

## Builds for launchers

The nightly builds at <https://downloads.darlinghq.org/#/nightly/> come as two archives:

* `darling-<date>-<commit>-macho.tar.xz` — the macOS side: the system image the guest runs on
  (`opt/darling/libexec/darling`), with its libraries and frameworks as fat Mach-O (i386, x86_64, ppc
  and arm64 in the core libraries);
* `darling-<date>-<commit>-host-<arch>.tar.xz` — the Linux side for `x86_64` or `arm64`: the launcher,
  `darlingserver`, `mldr`, `darpath`, `darling-desktop`, the ppc and m68k emulator backends, the
  binfmt configurations and the desktop/MIME files.

Both extract into `/opt/darling`; the launcher needs its setuid bit, so both archives are extracted as
root. The `macho` archive is the same for every machine, so a launcher downloads it once and keeps it
with the build. `darling-<date>-<commit>-SHA256SUMS` has the checksums. An update is
`darling shutdown`, `rm -rf /opt/darling`, extract the new pair — the prefixes stay where they are.

A build installed in a directory of the user's own (not `/opt/darling`) needs no setuid bit and runs in
the rootless mode, which is what a launcher that cannot install files as root should use.

## A recipe

```bash
# Exported, so that every command below uses this prefix.
export DPREFIX=$HOME/Games/darling

if ! darling prefix detect "$DPREFIX" > /dev/null; then
    darling prefix create || exit 1
fi

darpath --map Games "$HOME/Games" || exit 1        # /Volumes/Games inside the guest

app=$HOME/Games/Chess.app
identifier=$(darling-appinfo --json "$app" |
    python3 -c 'import json, sys; print(json.load(sys.stdin)["apps"][0]["identifier"])')
darling-appinfo --icon-out "$HOME/.local/share/icons/$identifier.png" "$app"

darling exec "$app/Contents/MacOS/Chess"               # a host path, like for "darling <path>"

# When the launcher is done with the prefix:
darling shutdown
unset DPREFIX
```

The `appinfo` calls are the launcher's bookkeeping: what to list, what to start, and the icon to show.

## Coming from Wine

| Wine | Darling |
|---|---|
| `WINEPREFIX` | `DPREFIX` (or `DARLING_PROFILE` for a named prefix) |
| `wineboot -i` / `-u` | `darling prefix create` / `darling prefix update` |
| `wineserver -k` | `darling shutdown` |
| `wine <exe>` | `darling exec <path>` (`darling <path>` does the same through a shell) |
| `wine start /unix <file>` | `darling open <file>` |
| a drive letter from `dosdevices/` | a mapping from `darpath --map` (`/Volumes/<name>`) |
| `system.reg`, `drive_c` mark a prefix | `.darling-prefix`, or the directories every prefix has |
| `WINEARCH` picks 32/64-bit | the Mach-O binary's own slices; ppc and m68k run through emulator backends |
| `WINEDEBUG` | `DSERVER_LOG_LEVEL` |

## Limitations worth knowing

* The overlay needs its upper layer (the prefix) on a local file system: not on NFS or eCryptfs, and
  not inside another overlay such as a container's root file system. `DARLING_NOOVERLAYFS=1` (the copy
  mode) works anywhere.
* GUI applications need a display and, for sound, a running PulseAudio; both are passed through from
  the session the launcher runs in.
* 32-bit and PowerPC programs need the host to be able to run them: i386 on an x86_64 host, ppc and m68k
  through the emulator backends in the host archive, and on hosts with larger pages the x86_64 slice
  goes through `muvm` when the emulator backend needs 4 KiB pages.
* Running Darling inside a Flatpak needs a mode that asks nothing of the host (no setuid, no mounts):
  the `nonroot` mode does, at the price of a copy of the image per prefix. What a sandbox takes away
  and what a package has to declare is [Flatpak and other sandboxes](flatpak-and-sandboxes.md).
