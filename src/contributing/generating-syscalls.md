# Generating Syscalls

The assembly stubs for the BSD system calls are generated from XNU's `syscalls.master`. You only need to regenerate them when that file changes, usually as part of an update of the XNU sources.

The generated files are checked in to [darling-xnu](https://github.com/darlinghq/darling-xnu) (the `src/external/xnu` submodule), in `gen/bsdsyscalls`. `libsyscall/bsdsyscalls` is a symlink to that directory.

## Running the generator

Darling has a script that calls Apple's `create-syscalls.pl` with the right arguments. It needs Perl, and it has to be run from its own directory:

```bash
cd src/external/xnu/darling/scripts
./generate_bsd_syscalls.sh
```

The script generates stubs for `arm64`, `i386`, `x86_64` and `ppc`, and writes them over the files in `gen/bsdsyscalls`.

## Before you commit

Check the result with `git diff`. The script's output is not ready to commit as it is:

* Some of the checked-in files were changed by hand after they were generated, and the script overwrites those changes. They include the `__ppc__` code in `SYS.h`, `___getpid.S` and others, and Darling's fixes for the other architectures in `___fork.S` and `___vfork.S`. Restore every change that doesn't come from the new `syscalls.master`.
* `stubs.list` contains the absolute paths of your checkout. Darling's build doesn't use this file, so leave it out of the commit.
* If a stub is new, add it to the source list in `libsyscall/CMakeLists.txt`. The stub also needs the call's `SYS_*` number in `sys/syscall.h`, which `darling/scripts/generate-syscall-header.sh` generates.

## `create-syscalls.pl`'s Arguments

The Apple script is in `libsyscall/xcodescripts`. If you need to run it directly, these are its arguments:

```
Usage: create-syscalls.pl syscalls.master custom-directory platforms-directory platform-name out-directory
```

* `syscalls.master` - The list of system calls: `bsd/kern/syscalls.master`
* `custom-directory` - The directory with `SYS.h`, `custom.S` and the handwritten `__*.S` stubs: `libsyscall/custom`
* `platforms-directory` - The directory with the `syscall.map` files: `libsyscall/Platforms`
* `platform-name` - The name of a directory in the platforms directory: `MacOSX`
* `out-directory` - An existing directory for the generated files

The architectures come from the `ARCHS` environment variable, separated by spaces.
