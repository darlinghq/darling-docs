# Environment variables and build options

Names that start with `__mldr_` are internal plumbing between the launcher and `mldr` and are not listed, with one exception: `__mldr_bprefs` holds the binary preferences (the architecture order) that the launcher passes on. It is set by Darling itself and removed again before a program runs; to choose an architecture use `arch` or `posix_spawnattr_setbinpref_np` (see [PowerPC](powerpc.md#choosing-the-slice-of-a-universal-binary)). Setting it by hand in a shell does not reach the program you start.

## CMake options (configure time)

| Option | Values | Default | Effect |
|---|---|---|---|
| `DARLING_EMU_GUESTS` | list of `x86_64`, `i386`, `ppc` | aarch64 host: `x86_64 i386`; x86_64 host: `i386`; other: empty | The architectures `mldr` runs in process besides the host's own. On x86_64 hosts the list must be `i386`, optionally followed by `ppc` (quote it: `"-DDARLING_EMU_GUESTS=i386;ppc"`). An empty list builds no emulation layer. |
| `WITH_FEXCORE` | `ON`/`OFF` | `OFF` | Builds the FEX backend `libdarling-fexcore.so`. aarch64 hosts only; needs clang, and `FEXCORE_SOURCE_DIR` and `FEXCORE_BUILD_DIR`. |
| `FEXCORE_SOURCE_DIR` | absolute path | none (environment variable of the same name is read too) | A FEX checkout, at the commit in `src/startup/mldr/emu/fex/FEX_VERSION`. |
| `FEXCORE_BUILD_DIR` | absolute path | `<FEXCORE_SOURCE_DIR>/build` if it has a CMake build; the environment variable of the same name is read too | A fully built FEX build tree of that checkout. |
| `DARLING_EMU_BACKEND_LIB` | file name | `libdarling-fexcore.so` | The file name of the emulator backend library `mldr` looks for. |
| `DARLING_EMU_BACKEND_PAGE_SIZE` | bytes | `4096` | The page size the backend's guests need. On hosts with larger pages `darling` relaunches programs in muvm. |
| `DARLING_PPC` | `ON`/`OFF` | `OFF` | Builds a ppc slice of the libraries that support it. Needs `DARLING_PPC_TOOLCHAIN`. |
| `DARLING_PPC_TOOLCHAIN` | path | none, required with `DARLING_PPC` | The extracted `powerpc-apple-darwin8` GCC toolchain (the directory with `bin/powerpc-apple-darwin8-gcc`), built with the r12 patch (see [PowerPC programs](powerpc.md#building)). |
| `DARLING_PPC_TRIPLE` | string | `powerpc-apple-darwin8` | The tool prefix of the toolchain. |
| `DARLING_PPC_DEPLOYMENT_TARGET` | Mac OS X version | `10.5` | The minimum system version the ppc slice declares. |
| `DARLING_PPC_HEADER_VERSION` | Mac OS X version | `10.15` | The system version whose interfaces the ppc slice is compiled against. |
| `DARLING_PPC_LIPO` | file | the toolchain's `lipo` | The `lipo` that adds the ppc slice to the universal files. |
| `DARLING_ARCHS` | list of `i386`, `x86_64`, `arm64` | aarch64 host: `arm64`; x86_64 host: `i386;x86_64` | The slices of Darling's own Mach-O libraries and programs. A guest architecture needs its slice here: i386 programs need `i386`. `TARGET_i386`, `TARGET_x86_64` and `TARGET_ARM64` still work but are deprecated and are turned into changes of this list; see [Disabling 32-bit Libraries](../build-instructions.md#disabling-32-bit-libraries). |

The 68k engine has no option of its own: it is built when `ppc` is in `DARLING_EMU_GUESTS` and the `src/external/moira` submodule is checked out.

## Environment variables (run time)

Set them in the environment `darling` is started with. Programs run from `darling shell` or `darling exec` get them. Programs started by `launchd` (for example with `open`) get the environment the container was started with, so run `darling shutdown` before changing them. With a setuid root install (the usual one) run by an ordinary user, that environment is cut down to a fixed list of variables, such as the display, sound and logging ones. None of the variables below is on it, so programs started by `launchd` do not see them. `darling` forwards every `DARLING_*` variable into muvm when it relaunches a program there.

| Variable | Values | Default | Effect |
|---|---|---|---|
| `DARLING_EMU_BACKEND` | path of a library | unset: search the install locations | The FEX backend library to use (aarch64 hosts). When set, nothing else is tried. See [x86_64 and i386 on aarch64 hosts](x86-on-arm.md#how-the-backend-is-found). |
| `DARLING_EMU_BACKEND_PPC` | path of a library | unset: search next to `mldr`, then `<prefix>/libexec/darling/lib/libdarling-ppc.so`, then the system search path | The PowerPC backend library to use. A path that cannot be used stops the program. |
| `DARLING_PPC_CORE` | `interpreter`, `cached`, `jit` | `jit` (`interpreter` with an older dolphin-ppc) | The core of the PowerPC backend. Any other value stops the program. See [PowerPC](powerpc.md#the-cores-of-the-backend). |
| `DARLING_EMULATOR_<ARCH>` | absolute path, then arguments | unset | The external emulator for a guest architecture (`X86_64`, `I386`, `ARM64`, `ARM`, `PPC`, `PPC64`). See [the external emulator page](../external-emulators.md#configuration). |
| `DARLING_EMULATOR_<ARCH>_LOADER` | absolute path | for `I386`: `mldr32` next to `mldr`; for the host's own architecture `mldr` itself; else none | The Darling loader that runs under that emulator. |
| `DARLING_EMULATOR_<ARCH>_REPLACE_NATIVE` | `1` | unset | Use the external emulator even for an architecture the host runs itself. |
| `DARLING_PPC_TRACE` | a list of `calls`, `syscalls`, `traps`, `pcdump`, `pcdump=<seconds>`, separated by commas or spaces | unset: nothing is traced, at the cost of a test of one flag | Traces the calls of PowerPC code and dumps where its threads are. See [Following a PowerPC program](troubleshooting.md#following-a-powerpc-program-and-finding-where-it-is-stuck). A word that is none of these is reported once and ignored. |
| `DARLING_PPC_TRACE_OUT` | file | unset: standard error | Where the lines of `DARLING_PPC_TRACE` are appended, one write for each, by `mldr` and by the classic launcher alike. A file outside the guest's file system is named `/Volumes/SystemRoot/<path>`, which both sides open as that file. |
| `DARLING_ARM64_INSN_EMU` | `0`, `trap` | unset: on | Native arm64 programs on aarch64 hosts that lack an instruction Darling handles (see [arm64 instructions the host CPU lacks](index.md#arm64-instructions-the-host-cpu-lacks)). `0` turns the handling off, so such instructions end the program with SIGILL; `trap` performs every such instruction in the signal handler each time and never changes code. Read by each program when it starts; other values are ignored. |
| `DARLING_M68K_MODEL` | `68000`, `68010`, `68020`, `68030`, `68040` | `68030` | The CPU model of a classic 68k launch. See [Classic Mac OS 68k code](m68k.md). |
| `DARLING_M68K_TRACE` | `traps` | unset | Counts the traps and low-memory reads of 68k code and prints a report. |
| `DARLING_M68K_TRACE_OUT` | file | unset: standard error | Where the 68k trace report is appended. |
| `FEXCORE_SOURCE_DIR`, `FEXCORE_BUILD_DIR` | absolute path | unset | Build time only: read by CMake when the options are not given. |

Two more variables are used by the external emulator route, but are set by Darling: `__mldr_emulated_arch` and `__mldr_exec_path` (see the external emulator page). Do not set them.
