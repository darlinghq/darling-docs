# Uninstall

## Nightly builds

If you installed a [nightly build](build-instructions.md#install-a-nightly-build), stop Darling and remove `/opt/darling`:

```bash
darling shutdown
sudo rm -rf /opt/darling
```

Also remove the line that adds `/opt/darling/bin` to your `PATH`.

## Builds from source

If you built and installed Darling from source as described in [Build from source](build-instructions.md#build-from-source), the following commands will completely remove it. Replace the source root with the path to your local copy of the Darling source code.

```bash
cd darling
tools/uninstall
```

## Packages

If you installed Darling through a package manager, remove the related packages using that package manager.

## Your Darling prefix

None of the above removes your [Darling prefix](darling-prefix.md) (`~/.darling` by default). To remove it too, delete that directory.
