# Running software

Darling runs several kinds of Apple software. This section is about running them as a user; how each kind is built and
how it works inside is described on the pages linked below.

- **macOS programs for your host's CPU** (x86_64 on x86_64 hosts, arm64 on aarch64 hosts) run directly. See
  [Installing software](../installing-software.md) for getting them into the prefix, and [Darling shell](../darling-shell.md)
  for starting them.
- **macOS programs for another CPU** run through emulation: x86_64 and i386 programs on aarch64 hosts, i386 programs on
  x86_64 hosts, and 32-bit PowerPC Mac OS X programs on x86_64 hosts. See [CPU emulation](../cpu-emulation/index.md) and,
  for architectures Darling does not emulate itself, [Other architectures with an external emulator](../external-emulators.md).
- **Classic Mac OS programs**, 68K applications and PowerPC (CFM) applications from before Mac OS X, run on Darling's own
  classic Toolbox. See [Classic Mac OS software](classic.md).
- **Apple IIgs programs** for GS/OS: some of them run, on Darling's own implementation of the Apple IIgs Toolbox. See
  [Apple IIgs software](apple-iigs.md).

If another program starts Darling for you (a launcher, a game manager or a script), see
[Launchers and scripts](../launchers-and-scripts.md).

Whether a particular application is known to work is recorded in the
[Application Database (AppDB)](https://appdb.darlinghq.org/); the lists of
[known working](../known-working-software.md), [partially working](../known-partial-software.md) and
[non-functional](../known-nonfunctional-software.md) software in this book are a small subset of it.
