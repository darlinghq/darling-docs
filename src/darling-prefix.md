# Darling prefix

A Darling prefix is a [container](internals/basics/containerization.md) overlaid on top of a base macOS-like root file system located in `$installation_prefix/libexec/darling`. The default prefix location is `~/.darling` and this can be controlled with the `DPREFIX` environment variable, very much like `WINEPREFIX` under Wine.

`DPREFIX` must be an absolute path, so `DPREFIX=foo darling shell` doesn't work, but `DPREFIX=~/foo darling shell` does. Every `darling` command that should use this prefix needs the variable, including `darling shutdown`, so it's easier to `export` it in the current shell.

The container uses overlayfs in a mount namespace of its own to provide a different idea of `/` for macOS applications. If overlayfs doesn't work with the file system the prefix is on, Darling can use [other methods](common-issues.md#file-system-support).

When you run an executable inside the prefix for the first time (after boot), `launchd`, the Darwin init process representing the container is started. This init process keeps the root file system mounted.

## Managing prefixes

A prefix is created automatically when you first use it. You can also manage prefixes with `darling prefix`, which doesn't start a container:

```bash
darling prefix create ~/my-prefix           # create a prefix
darling prefix detect ~/my-prefix           # check whether a directory is a Darling prefix
darling prefix update ~/my-prefix           # run the setup steps again
darling prefix delete --force ~/my-prefix   # delete it, with everything installed in it
```

Without a directory, these commands use the prefix that `DPREFIX` names, or the default one. `delete` refuses to remove a prefix that is in use, so stop its container with `darling shutdown` first. It also removes the prefix's work directory, `<prefix>.workdir`, which overlayfs needs and which can contain directories that only root can delete.

To see which prefix Darling would use, and whether it's running, use `darling status`.

## Updating the prefix

Unlike Wine, Darling doesn't need to update the prefix whenever the Darling installation is updated. There is one caveat, though: since overlayfs caches the contents of underlying file system(s), you may need to terminate the container to see Darling's updated files:

```bash
darling shutdown
```

Note that this will terminate all processes running in the container.

## Multiple simultaneously running prefixes

Darling supports having multiple prefixes running simultaneously. All `darling` commands will use either the default prefix or the prefix specified by `DPREFIX`, if this environment variable is set. This means, for example, that in order to shutdown a particular prefix, you must set `DPREFIX` to the desired prefix (or unset it, for the default prefix) before running `darling shutdown`.
