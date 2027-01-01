# CPU emulation

A Mach-O program contains machine code for one or more CPU architectures. Darling can run code of an architecture that the host CPU does not execute. This section says what is supported, how to build it and how to use it.

The facts here come from Darling's source at its master branch of 2027-01-01. Emulation is still being worked on, so check the pages against your build if something behaves differently.

- [x86_64 and i386 on aarch64 hosts, i386 on x86_64 hosts](x86-on-arm.md)
- [arm64 on x86_64 hosts](arm64-on-x86.md)
- [PowerPC (32-bit)](powerpc.md)
- [Classic Mac OS 68k code](m68k.md)
- [Apple IIgs software](../running-software/apple-iigs.md) (65C816 code)
- [Environment variables and build options](reference.md)
- [Troubleshooting](troubleshooting.md)

For running other architectures with an emulator you install yourself, see [Other architectures with an external emulator](../external-emulators.md).

## Building with every emulator

A default build runs the host's own programs, and on x86_64 hosts also i386 programs and [Apple IIgs software](../running-software/apple-iigs.md). The other emulators are options. All of them need their submodules, so first check out everything:

```bash
git submodule update --init --recursive
```

| To run | On an x86_64 host | On an aarch64 host |
|---|---|---|
| i386 programs | nothing to do | `-DWITH_FEXCORE=ON` and `i386` in `DARLING_ARCHS`, see [x86 on ARM](x86-on-arm.md#building) |
| x86_64 programs | native | `-DWITH_FEXCORE=ON` and `x86_64` in `DARLING_ARCHS`, see [x86 on ARM](x86-on-arm.md#building) |
| arm64 programs | `-DWITH_DYNARMIC=ON` and `arm64` in `DARLING_ARCHS`, see [arm64 on x86_64 hosts](arm64-on-x86.md) | native |
| PowerPC programs | `-DDARLING_PPC=ON`, `-DDARLING_PPC_TOOLCHAIN=<directory>` and `ppc` in `DARLING_EMU_GUESTS`, see [PowerPC](powerpc.md#building) | the same, with `i386` in `DARLING_ARCHS` |
| classic Mac OS 68k applications | the same as PowerPC programs | the same as PowerPC programs |
| Apple IIgs software | nothing to do: it needs `i386` in `DARLING_ARCHS`, which is the default | the same as i386 programs |

Everything together on an x86_64 host:

```bash
cmake .. "-DDARLING_ARCHS=i386;x86_64;arm64" \
  -DWITH_DYNARMIC=ON \
  -DDARLING_PPC=ON \
  -DDARLING_PPC_TOOLCHAIN=/path/to/gcc-16.2.0-powerpc-apple-darwin8 \
  "-DDARLING_EMU_GUESTS=i386;ppc"
```

`WITH_DYNARMIC` adds `arm64` to `DARLING_EMU_GUESTS` itself. Quote the lists because of the semicolons. Each further slice of the libraries makes the build longer.

On an aarch64 host the lists are `"-DDARLING_ARCHS=i386;x86_64;arm64"` and `"-DDARLING_EMU_GUESTS=x86_64;i386;ppc"`, with the `WITH_FEXCORE` options in place of `WITH_DYNARMIC`.

The 68k engine and the Apple IIgs support have no option of their own. If the `src/external/moira` submodule is missing, CMake leaves them out and only prints a message (`the 68k engine is not built`, `The Apple IIgs support is not built for the guest`).

## How Darling runs a program's CPU code

`mldr`, Darling's loader, looks at the architecture of the Mach-O slice it is about to run and picks one of three routes.

1. **Natively.** The host CPU runs the code. An x86_64 host runs x86_64 code, and also i386 code (see below), an aarch64 host runs arm64 code.
2. **In-process emulator backend.** `mldr` itself runs the code of another architecture, inside the same process, by calling into an emulator. Darling then handles the program's system calls in the usual way. Which architectures a build runs this way is fixed when Darling is built, with the CMake option `DARLING_EMU_GUESTS`. These are the backends:
   - **FEX**, a library `mldr` loads at run time, runs x86_64 and i386 programs on aarch64 hosts.
   - **Compatibility mode** runs i386 programs on x86_64 hosts. This is not an emulator: the CPU runs the code itself, in the 32-bit mode of the 64-bit processor, inside the `mldr` process.
   - **Dynarmic**, a library `mldr` loads at run time, runs arm64 programs on x86_64 hosts.
   - **The PowerPC backend** (dolphin-ppc, a library `mldr` loads at run time) runs 32-bit PowerPC programs on x86_64 and aarch64 hosts.
3. **External emulator.** `mldr` replaces itself with an emulator process you configure, which runs a Darling loader built for the program's architecture. This is described in [Other architectures with an external emulator](../external-emulators.md).

If a build runs an architecture in process, the external emulator is not used for it. The exact rules, including `DARLING_EMULATOR_<ARCH>_REPLACE_NATIVE` for an architecture the host runs itself, are on the external emulator page.

### Which route is used

| Host | Program | Route |
|---|---|---|
| x86_64 | x86_64 | native |
| x86_64 | i386 | compatibility mode, in process (the default `DARLING_EMU_GUESTS` is `i386`). It needs a kernel that runs 32-bit programs. |
| x86_64 | ppc (32-bit) | PowerPC backend, in process, when built with `DARLING_EMU_GUESTS` containing `ppc` |
| x86_64 | arm64 | Dynarmic backend, in process, when built with `-DWITH_DYNARMIC=ON`; otherwise external emulator only |
| x86_64 | others | external emulator only |
| aarch64 | arm64 | native |
| aarch64 | x86_64, i386 | FEX backend, in process, when built with `-DWITH_FEXCORE=ON` (the default `DARLING_EMU_GUESTS` is `x86_64 i386`) |
| aarch64 | ppc (32-bit) | PowerPC backend, in process, when built with `DARLING_EMU_GUESTS` containing `ppc` |
| other | anything | not supported (`DARLING_EMU_GUESTS` is empty by default and the in-process layer exists for aarch64 and x86_64 hosts only) |

The 68k code of classic Mac OS applications is not a Mach-O architecture and is handled inside a PowerPC process; see [Classic Mac OS 68k code](m68k.md). The 65C816 code of Apple IIgs programs is handled inside an i386 process, the launcher `LaunchIIgsApp`; see [Apple IIgs software](../running-software/apple-iigs.md).

### arm64 instructions the host CPU lacks

Programs built for Apple silicon may use instructions of Arm architecture extensions that older aarch64 CPUs do not have, such as an Armv8.0 Cortex-A53. On such a host the instruction raises SIGILL. For the instructions Darling knows, its signal handler makes the program go on as if the CPU had executed them, before the program's own signal handlers or a debugger see the signal:

- it replaces the instruction with an equivalent one where that takes one instruction (for example a load-acquire `LDAR` for an `LDAPR`), or else with a branch to a short sequence that it places near the code;
- where it cannot change the code, it performs the instruction in the handler, each time it faults.

Code is changed only where an instruction has faulted. Instructions it does not know end the program with SIGILL, as before (a debugger sees an `EXC_BAD_INSTRUCTION` exception first).

| Arm feature | Instructions |
|---|---|
| FEAT_LRCPC | `LDAPR`, `LDAPRB`, `LDAPRH` |
| FEAT_LRCPC2 | `LDAPUR`, `LDAPURB`, `LDAPURH`, `LDAPURSB`, `LDAPURSH`, `LDAPURSW`, `STLUR`, `STLURB`, `STLURH` |

LSE atomics (FEAT_LSE: `CAS`, `SWP`, `LDADD` and the rest) are not handled yet. The variable `DARLING_ARM64_INSN_EMU` turns this off or changes it (see [the reference](reference.md#environment-variables-run-time)).

### Which slice of a universal binary runs

For a universal (fat) file `mldr` takes, in this order:

1. a slice forced with `arch` or with binary preferences (`posix_spawnattr_setbinpref_np`);
2. the host's own slice;
3. the slices of the architectures the build runs in process, in this order: on x86_64 hosts i386, arm64, then ppc; on aarch64 hosts x86_64, i386, then ppc.

If none of these exists and an external emulator is configured for one of the slices, that one is used. Otherwise the program stops with `No supported architecture found in fat binary.`

### Forcing a specific slice

To run a particular slice of a universal file instead of the one `mldr` would pick, use one of these. They work for every architecture the build can run (`x86_64`, `i386`, `ppc` and `arm64`).

- **From the shell, with `arch`:**

  ```
  darling shell arch -i386 ./program arguments...
  darling shell arch -x86_64 ./program
  darling shell arch -arch ppc ./program
  ```

  `arch -<name>` and `arch -arch <name>` are equivalent. `-32` and `-64` mean `i386` and `x86_64`. With several names, they are tried in order: `arch -ppc -i386 ./program` runs the ppc slice if there is one, else the i386 slice. If the file is universal and has none of the listed slices, `arch` says `Bad CPU type in executable`. Without options, `arch` reads its order from the `ARCHPREFERENCE` environment variable, as described in `man arch`.

  A file that has only one architecture is started whatever you ask for, as on current macOS (Mojave refused it).

- **From a program, with binary preferences:** a program that starts another one can pass the preferred architectures to `posix_spawn`:

  ```c
  posix_spawnattr_t attr;
  cpu_type_t prefs[] = { CPU_TYPE_I386, CPU_TYPE_ANY };
  size_t count;

  posix_spawnattr_init(&attr);
  posix_spawnattr_setbinpref_np(&attr, 2, prefs, &count);
  posix_spawn(&pid, path, NULL, &attr, argv, environ);
  ```

  The first listed architecture that the file has is run. If the file is universal and has none of them, `posix_spawn` fails with `EBADARCH`; ending the list with `CPU_TYPE_ANY`, as above, falls back to the regular choice instead. `sysctlbyname("sysctl.proc_exec_affinity", ...)` sets a preferred architecture for everything a process starts with `posix_spawn` or `execv` (see [PowerPC](powerpc.md#choosing-the-slice-of-a-universal-binary)).

- **For applications, with Launch Services:** an application bundle opened with `open` or through Launch Services runs the slices in the order of its Info.plist array `LSArchitecturePriority` (entries `x86_64`, `i386`, `ppc`, `ppc64`). Unknown names and architectures this build cannot run are skipped, and a list that matches nothing gives the regular choice. The PowerPC-specific keys (`LSPrefersPPC`, `LSRequiresNativeExecution` and the per-application "Open using Rosetta" setting) are described on the [PowerPC](powerpc.md#choosing-the-slice-of-a-universal-binary) page.

Setting `__mldr_bprefs` yourself does not work: it is an internal variable that `mldr` removes before the program's shell or launcher passes it on. Use one of the ways above.
