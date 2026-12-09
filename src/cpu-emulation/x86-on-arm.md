# x86_64 and i386 on aarch64 hosts, i386 on x86_64 hosts

## x86_64 and i386 programs on aarch64 hosts (FEX)

On an aarch64 host Darling runs x86_64 and i386 programs with [FEX](https://github.com/FEX-Emu/FEX)'s emulation core, FEXCore. `mldr` loads a small backend library, `libdarling-fexcore.so`, which wraps FEXCore. The program's code, and the Mach-O libraries it loads (Darling's own x86_64 or i386 builds), run emulated; Darling's loader and the bridge to the host's libraries are native.

The backend is not part of a default build. FEXCore is not included in Darling's sources and no installed FEX package can be used (FEX installs no headers or static libraries), so you build FEX yourself and point Darling's build at it.

### Building

1. **Get FEX at the commit Darling is tested with.** The commit is in `src/startup/mldr/emu/fex/FEX_VERSION` of the Darling sources. Clone <https://github.com/FEX-Emu/FEX> and check out that commit with its submodules (`External/fmt`, `External/range-v3`, `External/unordered_dense` and `Source/Common/cpp-optparse` are the ones that are needed).
2. **Build FEXCore with clang.** Darling's script `tests/mldr/build-fex-for-shim.sh FEX_SOURCE_DIR FEX_BUILD_DIR` does exactly what is needed (it builds only the four static archives the backend links, and a shared `libfmt` matching FEX's headers). By hand, the build is a plain FEX configure with clang, `-DBUILD_TESTING=OFF -DBUILD_THUNKS=OFF`, built fully. The script needs `clang`, `cmake`, `ninja`, `python3` and `libxxhash-dev`, and a recent clang that accepts the `preserve_all` attribute on aarch64.
3. **Configure Darling with the FEX trees.** Darling itself must be configured with clang as its C++ compiler. It also needs the `fmt` and `xxhash` shared libraries (Debian: `libfmt-dev libxxhash-dev`).

```bash
cmake .. -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ \
  -DWITH_FEXCORE=ON \
  -DFEXCORE_SOURCE_DIR=/path/to/FEX \
  -DFEXCORE_BUILD_DIR=/path/to/FEX/build
```

Both paths must be absolute. `FEXCORE_SOURCE_DIR` and `FEXCORE_BUILD_DIR` can also be set as environment variables, and `FEXCORE_BUILD_DIR` defaults to `<source>/build` if that holds a CMake build. CMake refuses a build tree that was configured from another source directory, and one that is not fully built.

The build installs `libdarling-fexcore.so` into `libexec/darling/lib` under the install prefix, with FEX's licence files.

On aarch64 hosts the default `DARLING_EMU_GUESTS` is `x86_64 i386`, so the guests need no further option for the loader. The default `DARLING_ARCHS` there is `arm64` alone, though, and Darling's libraries for the emulated architectures are slices of the same libraries: add them, for example `-DDARLING_ARCHS="i386;x86_64;arm64"`. Set `DARLING_EMU_GUESTS` to `x86_64` or `i386` alone to leave the other architecture out (for example to run i386 programs with an [external emulator](../external-emulators.md) instead). `WITH_FEXCORE=ON` with an empty `DARLING_EMU_GUESTS` is an error, as is `WITH_FEXCORE=ON` on any other host than aarch64.

### How the backend is found

When a program needs the backend, `mldr` tries these in order and uses the first that loads:

1. If `DARLING_EMU_BACKEND` is set to a non-empty value, only that path. Nothing else is tried, so a wrong path is an error rather than a silent fallback.
2. `lib/libdarling-fexcore.so` next to `mldr`'s directory, then three directories up (`mldr` is installed in two places, `libexec/darling/bin` and `libexec/darling/usr/libexec/darling`).
3. `<install prefix>/libexec/darling/lib/libdarling-fexcore.so`.
4. The name `libdarling-fexcore.so`, left to the system's dynamic loader search path.

FEX's own `libFEXCore.so` cannot stand in for it: the backend exports entry points that the stock library lacks.

### Hosts with large pages (Apple Silicon and others with 16K or 64K pages)

FEX needs a kernel with 4 KiB pages. On a host with larger pages, `darling` runs the program inside a 4 KiB virtual machine with [muvm](https://github.com/AsahiLinux/muvm) instead. This is automatic:

- It happens when the host page size is larger than 4096 (`DARLING_EMU_BACKEND_PAGE_SIZE`) and the slice `mldr` would run is one the build emulates.
- It happens only when you start a program, `darling <program>` or `darling exec <program>`. `shell`, `shutdown` and `remove-workdir` do not relaunch.
- `muvm` has to be installed and on `PATH`.
- Standard input, output and error must all be terminals. muvm only shows a program's console output on a terminal, so with redirected output `darling` stops with a message instead of losing the output.
- The relaunch passes on the usual session variables (`HOME`, `USER`, `PATH`, `TERM`, `XDG_RUNTIME_DIR`, `WAYLAND_DISPLAY`, `DPREFIX`, locale variables and a few more), every `DARLING_*` variable you set, and the binary preference variable. Run through muvm, a program sees the host's X11 display; a muvm that serves the host's Wayland compositor (it has `muvm-guest`) also makes the Wayland backend usable.

An external emulator is not relaunched under muvm (see the external emulator page).

### Environment variables

`DARLING_EMU_BACKEND` is the only run-time variable of Darling's own for this backend. The backend also calls FEXCore's configuration loader at start, so FEX's own configuration may have an effect. Which of its settings do is not documented here.

### Limits

- Only x86_64 and i386 programs are run by this backend. Other architectures need an external emulator.
- Linux system calls that the i386 guest's runtime makes and that Darling does not translate (for example `ptrace`, `mount`, `vfork`, `modify_ldt`) return `ENOSYS`, and `mldr` prints `[mldr/emu32] i386 syscall N (name) is not translated: returning ENOSYS` once for each.
- Host libraries that the program's frameworks use (X11, FreeType, and so on) are the host's own aarch64 libraries, called through a bridge in `mldr`.
- Speed is that of a JIT translator, not of native code.

## i386 programs on x86_64 hosts

An x86_64 host does not emulate i386: the processor runs it. `mldr`, a 64-bit process, switches the thread to the processor's 32-bit compatibility mode to run the program's code, and switches back when the code calls into Darling. The program's own Linux system calls are answered by the kernel's 32-bit compatibility layer. This is what the "in-process" route means on x86_64, and it is the default: `DARLING_EMU_GUESTS` is `i386` on x86_64 hosts. There is no separate backend library and no run-time variable.

What it needs:

- **A kernel that runs 32-bit programs.** A kernel booted with `ia32_emulation=off`, or built without `CONFIG_IA32_EMULATION`, cannot. `mldr` then stops with `mldr: cannot run the i386 program <path>: the kernel does not run 32-bit system calls (booted with ia32_emulation=off?)`. For such a kernel use an [external emulator](../external-emulators.md) with `DARLING_EMULATOR_I386_REPLACE_NATIVE=1`.
- **Darling's i386 libraries**, which are built by default on x86_64 hosts (`DARLING_ARCHS` is `i386;x86_64`). Leaving `i386` out of `DARLING_ARCHS`, or `-DTARGET_i386=OFF` (see [Disabling 32-bit Libraries](../build-instructions.md#disabling-32-bit-libraries)), leaves them out.
- **`vm.mmap_min_addr`** at 4096 or lower for programs whose first segment is at `0x1000` (see [Common issues](../common-issues.md)).

A build with an empty `DARLING_EMU_GUESTS` has no i386 support at all; the loader says `mldr: cannot run the i386 program <path>: this build has no i386 backend (DARLING_EMU_GUESTS)`.

When both i386 and x86_64 are in a universal file, x86_64 is the one that runs unless you ask for i386 (`arch -i386 program`).
