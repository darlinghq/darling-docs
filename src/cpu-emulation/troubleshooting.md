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
The program faulted, or made a misaligned access that the system does not carry out, and it has no handler for the signal or has the signal blocked, so the process ends with the signal (`SIGSEGV` or `SIGBUS`). A list of the callers' addresses follows on the next line.

**`Library not loaded: ...`**
A library that the program needs has no ppc slice. See [PowerPC](powerpc.md#building).

## Following a PowerPC program and finding where it is stuck

Both tools below are chosen with the environment variable `DARLING_PPC_TRACE`, a list of options separated by commas or spaces, and write to the standard error stream or, with `DARLING_PPC_TRACE_OUT`, to a file that they append to. Nothing is traced, and nothing costs more than a test, when the variable is unset. Several processes and threads can share one file: each line is one write.

```
darling shell env DARLING_PPC_TRACE=calls DARLING_PPC_TRACE_OUT=/Volumes/SystemRoot/tmp/ppc.trace <program>
```

**Tracing calls.** `calls` logs each call that PowerPC code makes across a boundary, with the thread, the name, the parameter registers `r3` to `r10` in hexadecimal, and the result when it returns (calls that make calls are indented):

- a PEF application's calls into the classic Toolbox and the libraries it imports: `call InterfaceLib:TickCount(0x0, ...)`, then `call InterfaceLib:TickCount = 0x...`. The line of a call also shows `f1`, the first floating-point parameter, and the caller's return address. Calls of imports are traced through a small thunk, which passes on the registers `r3` to `r10`, `f1` to `f13` and the first eight words of stack parameters; AltiVec parameters are not kept, and `setjmp` and `longjmp` are not traced.
- Mixed Mode crossings: `mixedmode ppc->68k 0x...(...)` and its result, and `mixedmode 68k->ppc ...` for 68k code calling PowerPC code.
- the calls of a Mach-O program to the host libraries that `mldr` bridges (X11, FreeType, PulseAudio and the others): `host <function>(...)`, then `host <function> = 0x... (r4 ..., f1 ...)`.

`syscalls` logs each system call that a PowerPC program makes: `syscall 3(0x4, ...)`, then `syscall 3 = 0x...`. The numbers are those of the i386 Linux ABI that Darling's libSystem speaks to `mldr`, not Darwin's. `traps` logs each trap that classic 68k code executes and the classic Toolbox serves, with the 68k registers it came with and `D0` and `A0` after it (the counts of `DARLING_M68K_TRACE=traps` are a report at the end instead).

**Where is it stuck?** A program that shows a window and then does nothing, or uses CPU with no progress, can be asked where each of its threads is. Start it with `pcdump`:

```
darling shell env DARLING_PPC_TRACE=pcdump DARLING_PPC_TRACE_OUT=/Volumes/SystemRoot/tmp/ppc.trace <program>
```

and, while it is stuck, send the process the real-time signal `SIGRTMAX` from the host (the number the host reports for `kill -l RTMAX`; find the process of `mldr` for the program with `ps`, the processes of the container are the host's):

```
kill -s RTMAX <pid of mldr>
```

`pcdump=<seconds>` also dumps every that many seconds, which needs no signal. For each thread that runs PowerPC code the dump prints one block:

```
mldr: PowerPC thread 3 (host thread 82) runs guest code
  pc  0x00001aa8  program`spin_leaf+0x28
  lr  0x00001ae8  program`spin_middle+0x10
  ctr 0x00000018  cr 0x40000008  xer 0x00000000  fpscr 0x00000000
  r0  00001ae8  r1  ee8d1e50  r2  00000b70  r3  0015c7c8
  ...
  #0  0x00001b0c  program`spin_top+0x10
  #1  0x00001b34  program`spinner+0x14
```

`pc`, `lr`, `ctr`, the condition and exception registers and `r0` to `r31` are the thread's; `#0`, `#1`, ... are the return addresses saved in the frames of the back chain (the stack pointer is `r1`). An address is named by the Mach-O image that holds it and its nearest symbol (`image`symbol+offset`; an image without symbols gives `image+offset`), or, for a PEF fragment, by its section (`PEF fragment 1 section 0 (code)+0x1a0`, with the offset in the section; use `pefcheck` or the fragment's map to name the routine). The header line says where the thread is: `runs guest code`, or, if it is inside `mldr` for a call that does not return, `is in mldr, in system call 0x<number>` (the i386 Linux number) or `is in the host library function <name>`. A thread that cannot be reached in half a second is reported as `did not reach a safe point`.

The dump works on all three cores (`interpreter`, `cached`, `jit`): a thread that runs guest code gives its registers at its next safe point, the same one at which the program's own signal handlers run, and the dump itself uses a signal that no program can name (a Darwin program has only its own 31 signals) so that `SIGQUIT`, `SIGUSR1` and the rest stay the program's.

With `pcdump` on, a thread that raises `SIGABRT`, `SIGSEGV`, `SIGBUS`, `SIGILL`, `SIGFPE` or `SIGTRAP` (an `abort()`, or a fault that the program's own handler passes on) is dumped at that moment too, with the header `raises signal <n>`. When the dump is made inside a signal handler, a second block follows, headed `was interrupted here by the signal handler above`, with the registers of the code the handler interrupted: that is where a fault happened.

A thread that is inside the 68k engine is in a call of `mldr` that does not return until the 68k code ends or asks for a service, so its block names that call and shows the PowerPC registers of the call; trace what the 68k code asks for with `DARLING_PPC_TRACE=traps`.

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
