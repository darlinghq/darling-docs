# Uninstall

## Nightly builds

If you installed a [nightly build](build-instructions.md#install-a-nightly-build), stop Darling and remove `/opt/darling`:

```bash
darling shutdown
sudo rm -rf /opt/darling
```

Also remove the line that adds `/opt/darling/bin` to your `PATH`.

## Builds from source

If you built and installed Darling from source as described in [Build from source](build-instructions.md#build-from-source), use the following commands to remove it. Replace the source root with the path to your local copy of the Darling source code. The script runs as root and finds the installation through root's `PATH`, so check first that `sudo sh -c 'command -v darling'` prints its location.

```bash
cd darling
tools/uninstall
```

## Packages

If you installed Darling through a package manager, remove the related packages using that package manager.

## Your Darling prefix

None of the above removes your [Darling prefix](darling-prefix.md) (`~/.darling` by default). If you want to remove it too, do it before you uninstall Darling:

```bash
darling shutdown
darling prefix delete --force
```

This deletes everything that's installed in the prefix. If Darling is already gone, delete the `~/.darling` and `~/.darling.workdir` directories. The second one can contain directories that only root can delete, so you may need `sudo` for it.
