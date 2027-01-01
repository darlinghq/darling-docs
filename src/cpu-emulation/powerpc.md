# PowerPC (32-bit)

Darling can run 32-bit PowerPC Mac OS X programs (the `ppc` slice of applications of the Mac OS X 10.4 and 10.5 era) on x86_64 and aarch64 hosts. The PowerPC code is run by a JIT compiler or an interpreter, taken from the [Dolphin](https://dolphin-emu.org/) emulator (the `src/external/dolphin-ppc` submodule, from `darlinghq/darling-dolphin-ppc`), which `mldr` loads as the library `libdarling-ppc.so`. PowerPC support is still a work in progress, and it is off by default.

What is supported:

- 32-bit PowerPC (`ppc`, Mach-O cputype `0x12`) on x86_64 and aarch64 hosts. 64-bit PowerPC (`ppc64`) is not supported.
- The emulated CPU has 32-byte cache lines and one big-endian 32-bit address space. On x86_64 hosts it is a G4, which has AltiVec. On aarch64 hosts it is a G3 by default, because the JIT compiles the vector instructions on x86_64 hosts only; programs that test for AltiVec at run time then take their other path. The environment variable `DARLING_PPC_CPU` (`G3` or `G4`) chooses the CPU.

## Building

PowerPC needs two things in one build, both off by default. The [build instructions](../build-instructions.md#powerpc-ppc-programs) have the steps and the download of the compiler toolchain; they are not repeated here.

- `-DDARLING_PPC=ON -DDARLING_PPC_TOOLCHAIN=<directory>` builds a ppc slice of the system libraries. Clang cannot compile for Darwin/PowerPC, so the slice is built from the same sources with a GCC 16.2 `powerpc-apple-darwin8` cross compiler (a vanilla GCC), linked with Darling's own ld64.
- `"-DDARLING_EMU_GUESTS=i386;ppc"` builds the PowerPC backend into the loader. The `src/external/dolphin-ppc` submodule must be checked out. On x86_64 hosts the list is `i386` optionally followed by `ppc`.

Keep `i386` in `DARLING_ARCHS` (it is there by default on x86_64 hosts): the libc build adds the legacy Mac OS X 10.4 and 10.5 symbol variants to the ppc slice only when the i386 slice is built, and the link of the ppc slice fails without them. On aarch64 hosts the default `DARLING_ARCHS` is `arm64` alone, so add `i386` there: `"-DDARLING_ARCHS=i386;arm64"`.

On an aarch64 host, name the other guests of the build in `DARLING_EMU_GUESTS` too, for example `"-DDARLING_EMU_GUESTS=x86_64;i386;ppc"`. The toolchain offered for download runs on x86_64 Linux; on another host build it from source, as described below.

With only one of the two options, PowerPC programs do not run. Without `ppc` in `DARLING_EMU_GUESTS`, `mldr` says `cannot run the PowerPC program <path>: this Darling was built without PowerPC support`; without `DARLING_PPC` the program starts but finds no ppc slice of the libraries it needs.

Other options of the ppc slice, with their defaults, are in the [reference](reference.md): `DARLING_PPC_TRIPLE` (`powerpc-apple-darwin8`), `DARLING_PPC_DEPLOYMENT_TARGET` (`10.5`, the minimum system version the slice declares), `DARLING_PPC_HEADER_VERSION` (`10.15`, whose interfaces the slice is compiled against) and `DARLING_PPC_LIPO`.

The ppc slice is built only for a list of libraries that each opt in with `darling_ppc_library` in their `CMakeLists.txt`, and is added to the library's universal file. The libraries include, among others, parts of CoreServices (CarbonCore, LaunchServices, AE, OSServices), ApplicationServices (QD, ATS, HIServices and others), Carbon's lower layers (HIToolbox and others), OpenGL and AGL, ColorSync, ImageIO, QuickTime, CoreAudio and AudioToolbox, and from the `cocotron` submodule AppKit, Cocoa, CoreGraphics, CoreText, QuartzCore, CoreData, CoreAutoLayout and CollectionViewCore, together with CoreFoundation and Foundation. Cocoa and Carbon applications can therefore run, on X11 and on Wayland. For the exact list, search the sources and submodules for `darling_ppc_library`.

The toolchain can also be built from source: `tools/ppc-toolchain` in the Darling sources has a README and the build script.

## The cores of the backend

The PowerPC backend has three ways of running code, chosen with the environment variable `DARLING_PPC_CORE` (read by each thread when it first runs guest code):

| Value | What it is |
|---|---|
| `interpreter` | the plain interpreter |
| `cached` | the cached interpreter: instructions are decoded into blocks once and the blocks are run |
| `jit` | the JIT compiler: blocks are translated to host code. There is a JIT for x86_64 hosts (`Jit64`) and one for arm64 (`JitArm64`). This is the default. |

Any other value makes the program stop with `DARLING_PPC_CORE="..." is not a core: use interpreter, cached or jit`.

For example:

```
DARLING_PPC_CORE=cached darling shell ./ppc-program
```

### State at the time of writing

- In dolphin-ppc master the default core on x86_64 and arm64 hosts is `jit` ([dolphin-ppc #60](https://github.com/darlinghq/darling-dolphin-ppc/pull/60)); a Darling whose `dolphin-ppc` submodule is older than that uses the interpreter by default. If the JIT cannot start (for example when no executable memory can be mapped), the backend falls back to the interpreter and says so on standard error.
- The JIT does not compile the whole instruction set. An instruction it has no translation for is run by the interpreter from inside the JIT.
  - `Jit64` (x86_64 hosts) compiles branches (`b`, `bc`, `bclr`, `bcctr`, with block linking), the integer arithmetic, logical, shift, compare and condition-register instructions, the integer, byte, halfword and multiple-word loads and stores, `mfspr`, `mtspr`, `mftb`, the trap instructions, and the floating-point loads, stores, moves and logical operations. Floating-point arithmetic runs in the interpreter, so that results and the FPSCR are always exact.
  - `JitArm64` (arm64) covers a similar set.

Set `DARLING_PPC_CORE=interpreter` to compare against the interpreter when a program misbehaves; a difference between the two is a bug worth reporting.

## Running PowerPC programs

A PowerPC program needs no special command. `darling` runs a thin ppc Mach-O file as any other program:

```
darling shell ./hello
```

and a universal file that has a ppc slice, but no slice the host can run natively, runs its ppc slice. The libraries and frameworks it loads are Darling's ppc slices.

### Choosing the slice of a universal binary

A universal file that has a ppc slice and also i386 or x86_64 slices runs its native slice by default, because an x86_64 host prefers x86_64, then i386, then ppc. As on an Intel Mac with Rosetta, you can ask for the PowerPC half. This was added in Darling pull request 3345, `darling-xnu` pull request 282 and `darling-system_cmds` pull request 4.

- **`arch`**: `arch -ppc program` and `arch -arch ppc program`. Several names are tried in order: `arch -ppc -i386 program` prefers ppc, then i386. On a file without a ppc half, `arch -ppc` says `Bad CPU type in executable`.
- **`posix_spawnattr_setbinpref_np`**: a program that starts others can list `CPU_TYPE_POWERPC` first in the binary preferences it passes to `posix_spawn`. If the file is universal and has none of the listed architectures, the spawn fails with `EBADARCH`; ending the list with `CPU_TYPE_ANY` keeps the regular choice. A file that is not universal is started whatever the list says. (Using the `__mldr_bprefs` variable directly does not work from a shell: it is internal and is removed before the program starts.)
- **`sysctl.proc_exec_affinity`** (with `sysctlbyname`): sets the architecture that the programs a process starts prefer. It applies to `posix_spawn` and `execv`, and children made with `fork` keep it. A PowerPC process starts with the affinity PowerPC, so a universal program started from a PowerPC program runs its PowerPC half.
- **Launch Services**, for applications opened with `open` or through Launch Services, apply these keys and settings in the order given:
  1. The user's per-application setting "Open using Rosetta". Darling stores it in the preferences domain `com.apple.LaunchServices`, key `LSOpenUsingRosetta`, a dictionary whose keys are bundle identifiers (or the application's path, if it has no identifier) and whose values are booleans. When set, it overrides `LSPrefersPPC`, either way.
  2. The Info.plist key `LSPrefersPPC` (boolean): PowerPC first.
  3. The Info.plist array `LSArchitecturePriority`, whose entries are `i386`, `x86_64`, `ppc` and `ppc64`, in order of priority. Names the system cannot run (`ppc64`, `ppc` when there is no PowerPC support) are skipped.
  4. The Info.plist key `LSRequiresNativeExecution` (boolean): the PowerPC architectures are left out of the list whatever asks for them. An application that has only PowerPC code is then not launched (error `kLSNoExecutableErr`).

  An unusable list is not an error: it gives the regular choice. Where the "Open using Rosetta" setting is stored is Darling's own choice, as the macOS documentation does not say. There is no window for it, so it has to be written to the preferences by hand.

Launch Services passes the order to launchd as the job's `BinaryOrderPreference`, which becomes the binary preferences of `posix_spawn`.

`arch` and Launch Services only offer the PowerPC half when the system says it can run PowerPC programs. `mldr` says so in the commpage; a build without PowerPC support does not, and then the keys above leave ppc out.

## Which APIs a PowerPC program can use

- **System interfaces of Mac OS X 10.4 and 10.5.** The ppc slice is built from the same sources as the other slices (headers of 10.15 and a minimum of 10.5), so what a ppc program finds is Darling's own libSystem, CoreFoundation, Foundation, CoreGraphics, CoreText, OpenGL, LaunchServices and Carbon lower layers, as far as they have a ppc slice. See the list above. A program that needs a library that has no ppc slice fails at load time with a `Library not loaded` message.
- **Window system: X11 and Wayland.** PowerPC programs reach the screen through the host's X11 or Wayland libraries (Xlib, XRandR, XInput, Xcursor, libwayland-client, libxkbcommon, EGL and others), called through a bridge in `mldr` that converts byte order. AppKit and CoreGraphics have ppc builds of both their X11 and Wayland backends, and the backend is chosen as for other programs. PipeWire is not bridged for ppc code yet, and on-screen OpenGL surfaces are not part of the ppc slice.
- **Host libraries and byte order.** A PowerPC program is big-endian and the host libraries are little-endian. The bridge converts calls, structures and callbacks between the two: for each library, a generated description of its functions and types in the host's, i386 and ppc32 layouts. Functions that are variadic, that take more than 32 arguments, or that take or return a structure by value (apart from small structures that are laid out the same in both ABIs) are not bridged.
- **Darwin system calls** are made through Darling's libsystem_kernel, as for other architectures. A PowerPC program that makes a Darwin system call itself, with the `sc` instruction, is stopped with `the PowerPC program made a Darwin system call itself ... which Darling does not support`.

## Known limits

- **Signals.** The program's signal handlers run as on Mac OS X: for `kill`, `raise`, `pthread_kill`, timers (`alarm`, `setitimer`) and `SIGCHLD`, and for the faults of the program itself (`SIGSEGV` or `SIGBUS` for an access of memory that is not there or does not allow it, `SIGILL`, `SIGTRAP` for a trap instruction). The handler gets the `siginfo` and the `ucontext` with the PowerPC registers, can change them (move `srr0` past the faulting instruction, or leave with `siglongjmp`), and runs with the signal masks, `SA_NODEFER`, `SA_RESETHAND`, `SA_RESTART` and the alternate stack (`sigaltstack`, `SA_ONSTACK`) the program asked for, on all three cores. A signal for the program is taken between two instructions of the interpreter or at the next block boundary of the other cores, so it can take effect up to about a thousand instructions late; while the thread is in a call into a host library it waits for the call to return. A fault with no handler, or with its signal blocked, ends the process with the signal. Floating-point exceptions never trap (the program cannot enable them: the PowerPC MSR bits that do are not available to it), so `SIGFPE` only comes from `kill` and `raise`.
- **Misaligned accesses.** Misaligned floating-point loads and stores and `lmw`/`stmw` are carried out for the program. Other misaligned accesses that Mac OS X would not carry out end the process with `SIGBUS` (`the PowerPC program stopped on a misaligned access`).
- **Speed.** Floating-point arithmetic is not compiled by the JIT, and AltiVec instructions are compiled on x86_64 hosts only; see above.

## PEF (CFM) applications

Classic-era Carbon applications in Code Fragment Manager (PEF) format run through `LaunchCFMApp`, a ppc Mach-O program installed in `System/Library/Frameworks/Carbon.framework/Versions/A/Support`. Run it with the path of the application file:

```
darling shell /System/Library/Frameworks/Carbon.framework/Versions/A/Support/LaunchCFMApp ./MyApp
```

The file is the PEF container itself or a MacBinary-wrapped one. How Launch Services picks `LaunchCFMApp` for a double-clicked classic application is not part of what this page confirms. A file whose data fork is a CFM-68K (PEF) container is refused. CFM-68K applications that keep their code in resources go through the classic launch: see [Classic Mac OS 68k code](m68k.md#how-a-68k-application-is-started).

### Starting an application by its path

You do not have to type the path of `LaunchCFMApp`. In Darling, `execve`, `posix_spawn` and so a shell, a script or `system()` start a classic application by the path of its file:

```
darling shell ./MyApp
```

This is a Darling extension, not macOS behaviour. On macOS the kernel does not execute a PEF file (the exec fails) and Launch Services runs a double-clicked classic application through `LaunchCFMApp` instead. Because Darling is mostly used from a shell, Darling's `execve` does the same hand-over: the program that runs is `LaunchCFMApp`, with the application's path as its one argument, so the process, its exit status, its signals and its standard input, output and error are the launcher's, and `DARLING_PPC_CORE`, `DARLING_PPC_TRACE` and the other variables of the environment reach it as they do when you run the launcher yourself. The `argv[0]` you gave stays `argv[0]`. The other arguments are not passed on: `LaunchCFMApp` takes the application as its only argument and a classic application has no command line.

A file is started this way when it is not a Mach-O or universal binary and not a `#!` script, and one of these holds:

- its data fork is a PEF container (it starts with `Joy!peff`);
- it is a MacBinary file whose file type is `APPL` and whose data fork is a PEF container, or whose resource fork has a `cfrg` or a `CODE` resource with ID 0;
- its data fork is empty or is not a PEF container, and its resource fork has a `cfrg` or `CODE` resource with ID 0. The resource fork is read the way the launcher does: the `com.apple.ResourceFork` extended attribute (the AppleDouble `._` file next to the file, where the file system cannot keep the attribute, is part of it), or else the data fork of `<name>.rsrc`. If the file has Finder info whose file type is not `APPL`, it is left alone.

Nothing else changes. A Mach-O, universal or `#!` file is run as before, and so is a text file (as a shell script); any other file, including a file whose resource fork has no `cfrg` 0 or `CODE` 0, still fails with `ENOEXEC`. The check reads the resource fork only for a file that would otherwise fail. A directory is not started, so the application bundle `MyApp.app` is not: exec its executable, `MyApp.app/Contents/MacOS/MyApp`, which is a PEF container in the first case above.

This needs the PowerPC emulation (`-DDARLING_PPC=ON` at build time), which is what installs `LaunchCFMApp`. Without it nothing in this section applies: a PEF file fails as it did before.
