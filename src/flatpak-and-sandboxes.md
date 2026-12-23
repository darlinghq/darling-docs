# Flatpak and other sandboxes

Darling can run inside a sandbox — a Flatpak application, or a container that does not give it root's
power. This page says what each kind of sandbox takes away, which of Darling's three modes is left,
and what a Flatpak package has to declare. The launcher's own side of the same ground (the commands,
their JSON, the builds) is [Launchers and scripts](launchers-and-scripts.md).

## What a sandbox takes away

A Flatpak application runs under bubblewrap with a seccomp filter, and what it loses is not a matter
of privileges but of syscalls:

| The sandbox does | What it means for Darling |
|---|---|
| answers `unshare()`, `setns()`, `mount()`, `umount()`, `pivot_root()` and `chroot()` with `EPERM` | the root mode cannot mount the prefix's overlay, and the rootless mode cannot make its user and mount namespaces |
| passes `--unshare-user --disable-userns` to bubblewrap (flatpak's "disable recursive userns") | a user namespace inside one cannot be made either |
| runs the program with no capabilities, and no setuid bit in the sandbox | `darling` cannot be installed the way a system-wide installation is |
| mounts the runtime read-only | the installation cannot be written to; only the prefix can |
| gives every run a **PID namespace of its own** | a container started by one `flatpak run` is not visible to the next one |
| gives it a `/dev` of its own, without `/dev/fuse` | the `fuse-overlayfs` filesystem mode cannot work either |

`/proc` and `/sys`, on the other hand, are the host's: `/proc/sys/kernel/unprivileged_userns_clone`
and the AppArmor control inside a sandbox report what the *host* allows, not what this process may
do. What the sandbox itself takes away is in its own description, `/.flatpak-info`.

## Which mode works where

| Where Darling runs | Mode |
|---|---|
| an ordinary host | any of the three, see the [modes table](launchers-and-scripts.md#environment) |
| a Flatpak application | **nonroot only**, with `DARLING_NONROOT=1` |
| a container started with `--cap-add SYS_ADMIN` | root, if the launcher is installed setuid inside it, or an unprivileged mode for a non-root user |
| a container with no capabilities at all | nonroot |

The nonroot mode is the only one that asks nothing of the host: it makes no namespace and no mount,
and the prefix is a plain copy of the system image. That copy is what it costs, and why the prefix is
worth keeping between runs.

## Darling as a Flatpak runtime, and an application on top

The shape that fits Flatpak best has two parts. A **runtime** carries Darling in its `/usr`, and an
**application** carries the macOS program and declares what the sandbox grants it:

* the runtime's manifest installs the launcher, `darlingserver`, `mldr` and the system image into
  the prefix `/usr`, exactly as a nightly archive lays them out under `/opt/darling` (`bin/darling`,
  `libexec/darling/**`). The launcher finds its installation from its own path, so nothing has to be
  told where it is;
* a runtime's metadata cannot declare permissions — only an application's can — but it *can* set
  environment variables, which is where `DARLING_NONROOT=1` belongs, since it is the only mode that
  works in a sandbox;
* the guest's system image is about 1.7 GB unpacked, so it is worth shipping as an extension of the
  runtime (`add-extensions`, `directory: libexec/darling`) rather than inside the runtime itself: for
  a runtime that directory is under `/usr`, which is where the launcher looks for the image anyway.

An application then declares, in its `finish-args`:

```yaml
finish-args:
  - --allow=multiarch                # 32-bit macOS programs: see below
  - --share=ipc                      # X11 clients pass SysV shared-memory ids to the X server
  - --socket=x11                     # (or --socket=wayland)
  - --socket=pulseaudio
  - --device=dri
  - --filesystem=xdg-documents
  - --env=DPREFIX=/var/data/darling  # a prefix the sandbox keeps: see below
  - --env=DARLING_NONROOT=1          # the only mode that works in a sandbox
```

### The prefix inside a sandbox

A sandbox's `$HOME` is not the real home: it is a view of its own, and what is written outside the
directories the sandbox keeps is gone when the sandbox exits. The directories it keeps are the
application's own: `/var/data` is `~/.var/app/<application-id>/data`, and `$XDG_DATA_HOME`,
`$XDG_CONFIG_HOME`, `$XDG_CACHE_HOME` and `$XDG_STATE_HOME` are below it as well. Set `DPREFIX` to
one of them (`/var/data/darling`, say) instead of leaving it at the default `~/.darling`.

The first start in such a prefix copies the system image into it: about 1.7 GB, once per application,
because every application has a private `/var/data`.

### 32-bit programs need `--allow=multiarch`

The i386 slice of the guest runs natively, in the processor's compatibility mode, inside the 64-bit
`mldr`, and the guest's Linux system calls are real 32-bit `int $0x80` calls. Flatpak's seccomp
filter is per architecture and answers a call from an architecture it was not told about by killing
the process, so without the multiarch feature a 32-bit program dies with `SIGSYS`:

```bash
$ flatpak run --allow=multiarch <application-id>
```

`--allow=multiarch` adds i386 to the filter. It is what the Flatpak builds of Wine ask for as well.

### One container per sandbox

A Darling container outlives the command that started it, as it does on the host. Inside Flatpak the
*next* `flatpak run` gets a PID namespace of its own and cannot see that container, so it starts a
second one for the same prefix, and the first is left running where nothing can reach it. Either let
the container die with the sandbox:

```bash
$ flatpak run -p <application-id>          # -p is --die-with-parent
```

or stop it before the command returns, from inside the application's own command (`darling
shutdown`), which is what a wrapper script around the macOS program does.

The container also keeps the sandbox it was started in: the guest's `/Volumes/SystemRoot` is that
sandbox's root, with the files that run's `--filesystem=` grants exposed and no others.

## What does not work in a sandbox

* the root mode (no setuid, no capabilities, no `mount()`);
* the rootless mode (no `unshare()`, and no nested user namespaces);
* `fuse-overlayfs` (`/dev/fuse` is not there, and mounting is refused);
* `binfmt_misc` registration (a host-wide, root-only step — the binfmt files are useless in a
  sandbox and can be left out of the package);
* reaching the host's file system beyond what the sandbox grants: the guest's `/Volumes/SystemRoot`
  is the sandbox's root, not the machine's;
* `darling open`-style desktop integration, which needs the desktop's document portals instead of the
  guest's own LaunchServices.

## Letting a sandboxed program use the host's Darling

An application that must run macOS programs *with* the host's own Darling — a launcher, say, whose
sandbox is not the place to copy a 1.7 GB image per prefix — can ask the host to do it:

```bash
$ flatpak-spawn --host /opt/darling/bin/darling shell echo "Hello from the host"
```

That needs `--talk-name=org.freedesktop.Flatpak` in the application's permissions, and it means the
program runs outside the sandbox, with the host's display, prefix and installation. It is the honest
way around a sandbox for something that is a system-wide runtime.

## Containers

For Docker or Podman the same three modes apply, and the choice is what the container gives the
launcher:

* `--cap-add SYS_ADMIN` (or `--privileged`) with a setuid `darling` inside gives the root mode, which
  is what the image in [ci/DOCKERHUB.md](https://github.com/darlinghq/darling/blob/master/ci/DOCKERHUB.md)
  uses;
* with no added capability at all, run the container as a non-root user (`--user`) and set
  `DARLING_NONROOT=1`: no namespaces, no mounts, nothing needed from the container.

No kernel module is involved in either case: the old `darling-mach` module was removed in 2023, and
the system image is joined to the prefix by `darlingserver` in user space.
