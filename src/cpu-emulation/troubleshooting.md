# Troubleshooting

The messages below come mostly from `mldr`, the loader, and are printed on the standard error stream of the program you started. The most likely causes are listed with each.

## Choosing and finding the code to run

**`No supported architecture found in fat binary.`**
A universal file has no slice that the host runs, that an in-process backend of this build runs, or that an external emulator is configured for. Check which architectures the file has (`lipo -info`) against the [table](README.md#which-route-is-used), and the build's `DARLING_EMU_GUESTS`.

**`Unsupported 64-bit Mach-O cputype: 0x...` and `Unsupported 32-bit Mach-O cputype: 0x...`**
A thin file of an architecture this `mldr` cannot run (for example arm64 on an x86_64 host with no external emulator, or ppc64, `0x1000012`). A thin 32-bit ppc file in a build without PowerPC support is reported by the message below instead.

**`mldr: cannot run the PowerPC program <path>: this Darling was built without PowerPC support`**
The build has no `ppc` in `DARLING_EMU_GUESTS`. See [PowerPC, building](powerpc.md#building).

**`mldr: cannot run the i386 program <path>: this build has no i386 backend (DARLING_EMU_GUESTS)`**
`DARLING_EMU_GUESTS` of the build has no `i386`.

**`mldr: cannot run the i386 program <path>: the kernel does not run 32-bit system calls (booted with ia32_emulation=off?)`**
The x86_64 kernel does not execute 32-bit code. Boot with 32-bit support or use an [external emulator](../external-emulators.md) with `DARLING_EMULATOR_I386_REPLACE_NATIVE=1`.

**`Unknown file format: <path>.`**, **`Cannot read the mach header.`**
The file is not Mach-O, or it is damaged or truncated.

**`Cannot mmap segment __TEXT at 0x1000: Operation not permitted`**
`vm.mmap_min_addr` is higher than the program's first segment; see [Common issues](../common-issues.md).

## The FEX backend (aarch64 hosts)

**`[mldr/emu] fatal: no usable libdarling-fexcore.so; cannot execute a Mach-O binary of an emulated architecture.`**
The backend is not installed, or Darling was built without `-DWITH_FEXCORE=ON`. Lines before it tell more: `[mldr/emu] cannot load <path>: ...` for a candidate that is not there, and `[mldr/emu] found but unusable <path>: ...` for one that exists but did not load (a missing `libfmt` is typical) or that lacks entry points. See [How the backend is found](x86-on-arm.md#how-the-backend-is-found).

**`[mldr/emu] fatal: DARLING_EMU_BACKEND=<path> cannot be used; ...`**
The path in `DARLING_EMU_BACKEND` does not load. Fix it or unset the variable.

**`A program for x86_64 needs muvm on this host, and muvm shows a program's output only on a terminal: standard output is not one.`**
(also for i386, and for standard input or error.) The host has pages larger than 4 KiB, so `darling` wants to run the program in muvm, which only shows console output on a terminal. Run it from a terminal without redirecting.

**`Cannot run muvm: <reason>` / `A program for x86_64 cannot be loaded on this host's N-byte pages; install muvm and put it on PATH.`**
`muvm` is not installed or not on `PATH`.

**`[mldr/emu32] i386 syscall N (name) is not translated: returning ENOSYS`**
The i386 program made a Linux system call that Darling does not translate. The program gets `ENOSYS`.

**`[mldr/emu32] guest ... of 0x...-0x... refused: it covers a host mapping`** and **`[mldr/emu32] host mapping below 4 GiB, never given to the guest`**
The program asked for memory that the host has already used below 4 GiB. Such memory is never handed to the guest.

## The PowerPC backend

**`mldr: cannot run PowerPC code: no usable libdarling-ppc.so (set DARLING_EMU_BACKEND_PPC to its path, or build Darling with src/external/dolphin-ppc)`**
The backend library is not installed. It is built when `ppc` is in `DARLING_EMU_GUESTS` and the dolphin-ppc submodule is checked out.

**`mldr: DARLING_EMU_BACKEND_PPC=<path> cannot be used: ...`**, **`mldr: <path> is not a PowerPC backend of this build of mldr (ABI N)`**
The path does not load, or the library is from another version of Darling.

**`DARLING_PPC_CORE="<value>" is not a core: use interpreter, cached or jit`**
Spelling of the variable's value; see [the cores](powerpc.md#the-cores-of-the-backend). The process is aborted.

**`mldr: the PowerPC program made a Darwin system call itself (sc at 0x..., r0 = N), which Darling does not support`**
The program uses the `sc` instruction to call the kernel directly instead of through libSystem. The process ends with `SIGSYS`.

**`mldr: the PowerPC program stopped on an invalid access at 0x... (address 0x...)`** and **`... on a misaligned access ...`**
The program faulted, or made a misaligned access that the system does not carry out. Darling does not run a PowerPC program's signal handlers yet, so the process ends with the signal (`SIGSEGV` or `SIGBUS`). A list of the callers' addresses follows on the next line.

**`Library not loaded: ...`**
A library that the program needs has no ppc slice. See [PowerPC](powerpc.md#building).

## External emulators

**`mldr: cannot run the <arch> program <path> under an external emulator: DARLING_EMULATOR_<ARCH> must start with the absolute path of the emulator`** (and the similar `... must be an absolute path`, `... is too long`, `... is not set: there is no default Darling loader for <arch> guests`)
The configuration is invalid; see [the external emulator page](../external-emulators.md#configuration).

**`mldr: cannot execute the <arch> emulator <path>: <reason>`**
The emulator file is missing or not executable.

## Classic 68k applications

**`LaunchCFMApp: <path>: 68k run loop not built yet (task L5b)`**, exit status 69
Not an error in your setup: the 68k run loop is not there yet. See [Classic Mac OS 68k code](m68k.md#what-a-launch-does-today).

**`CFM-68K fragments are not supported (no 68K emulator)`**
Same cause, for CFM-68K applications.

**`DARLING_M68K_MODEL="..." is not a CPU model: use 68000, 68010, 68020, 68030 or 68040`**
The value of the variable is not one of the five.
