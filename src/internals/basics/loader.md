# Loader

Whereas Linux uses the
[ELF](https://en.wikipedia.org/wiki/Executable_and_Linkable_Format) as the format for applications, dynamic libraries and so on, macOS uses [Mach-O](https://en.wikipedia.org/wiki/Mach-O).

[mldr](https://github.com/darlinghq/darling/tree/master/src/startup/mldr) is responsible for loading Mach-O binaries by loading the application's binary and then loading `dyld` and handing over control to it.

`mldr` also chooses which slice of a universal file to load, and runs code of
other architectures: with an in-process emulator backend (such
as FEX on aarch64 hosts or the PowerPC backend on x86_64 hosts), in the
processor's 32-bit compatibility mode (i386 on x86_64 hosts), or with an external
emulator. See [CPU emulation](../../cpu-emulation/index.md).

An additional trick is then needed to [load ELF libraries](../calling-host-system-apis.md) into such processes.

## dyld

Dyld is Apple's dynamic linker. It examines what libraries are needed by the
macOS application, loads them and performs other necessary tasks. After it is
done, it jumps to application's entry point.

Dyld is special: it is the program that loads dynamic libraries, so it cannot
link to any dynamically itself. It is therefore statically linked to a subset of
libSystem (counterpart of glibc on Linux).
