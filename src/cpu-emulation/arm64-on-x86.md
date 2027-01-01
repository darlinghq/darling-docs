# arm64 on x86_64 hosts

On an x86_64 host Darling can run arm64 (Apple silicon) programs. `mldr` loads a backend library, `libdarling-dynarmic.so`, which translates the program's code with [Dynarmic](https://github.com/darlinghq/dynarmic). The program and the Mach-O libraries it loads (Darling's own arm64 builds) run translated; Darling's loader and the bridge to the host's libraries are native.

The backend is not part of a default build.

## Building

1. **Check out the submodules**, including Dynarmic's own:

   ```bash
   git submodule update --init --recursive
   ```

2. **Install what Dynarmic needs**, besides the packages in the [build instructions](../build-instructions.md): the development files of Boost and fmt, and libatomic.

   - Debian 13: `sudo apt install libboost-dev libfmt-dev`
   - Arch Linux: `sudo pacman -S --needed boost fmt libatomic`

3. **Configure** with the backend and with an arm64 slice of Darling's libraries:

   ```bash
   cmake .. -DWITH_DYNARMIC=ON "-DDARLING_ARCHS=i386;x86_64;arm64"
   ```

`WITH_DYNARMIC` adds `arm64` to `DARLING_EMU_GUESTS` by itself. Without `arm64` in `DARLING_ARCHS` the backend is built, but arm64 programs find no dyld and no libraries. To run [PowerPC programs](powerpc.md) as well, add that page's options; they can be combined.

## Running arm64 programs

A program that has only arm64 code needs no special command. For a universal program, `mldr` takes the x86_64 slice, or else the i386 one. To run the arm64 slice instead:

```bash
darling shell arch -arm64 ./program
```

## Translations are kept

- **While a program runs**, code that runs rarely is interpreted, and other code is translated.
- **Between runs**, the translations of a program are stored in the prefix, in `/private/var/db/darling-jit/<uid>`, so that it starts faster the next time.
- **Ahead of time**, the installation of Darling translates Darling's own arm64 libraries with the tool `darling-aot`. This takes a while. Configure with `-DDARLING_ARM64_AOT_INSTALL=OFF` to skip it; the libraries are then translated as programs use them.

The environment variables that turn parts of this off are in the [reference](reference.md#environment-variables-run-time). They help to find out whether a problem comes from the backend: if a program works with one of them, say so in your bug report.
