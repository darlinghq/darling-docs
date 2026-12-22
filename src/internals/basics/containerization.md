# Containerization

Darling supports use of multiple prefixes (virtual root directories), very much
like Wine. Unlike Wine, Darling makes use of Linux's support for various
user-controlled namespaces. This makes Darling's prefixes behave a lot more like
Docker/LXC containers.

## Implementation

Two programs share the work. The `darling`
[launcher](https://github.com/darlinghq/darling/blob/master/src/startup/darling.c)
chooses the run mode, creates the user namespace in rootless mode, starts
darlingserver and runs commands in a container that is already running.
[darlingserver](https://github.com/darlinghq/darlingserver) sets the container up:

* Create a new mount namespace. Mounts created inside the namespace are
  automatically destroyed when the container is stopped.
* Set up an overlayfs mount, which overlays Darling's readonly root tree (which
  is installed e.g. in `/usr/local/libexec/darling`) with the prefix's path.
  This means the prefix gets updated prefix contents for free (unlike in Wine),
  but the user can still manipulate prefix contents.
* Activate "vchroot". That is what we call our virtual chroot implementation, which still allows applications to escape into the outside system via a special directory (`/Volumes/SystemRoot`).
* Set up a new PID namespace. [launchd](https://en.wikipedia.org/wiki/Launchd) is then started as the init process for the container.

These steps describe root mode, the one a setuid root install uses. An ordinary
user without a setuid install can set `DARLING_ROOTLESS=1`, which does the same
inside a user namespace, or `DARLING_NONROOT=1`, which creates no namespaces and
runs on a copy of Darling's root tree in the prefix.

In root and rootless modes the prefix is set up with the kernel's overlayfs,
with `fuse-overlayfs` or as a copy. If the current mode cannot be set up, the
launcher offers or tries another one and records it in the file `.darling-fsmode`
in the prefix.

## Caveats

* When you make changes to Darling's installation directory (e.g.
  `/usr/local/libexec/darling`), you must stop running containers (via `darling shutdown`) so that the changes take effect. This is a limitation of overlayfs.

