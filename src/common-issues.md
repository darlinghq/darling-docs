# Common Issues

This page provides help for common issues you may run into when running programs under Darling.

## Cannot mmap segment __TEXT at 0x1000: Operation not permitted

Example:

```
Darling [/Volumes/NetSurf-2.9/NetSurf.app/Contents/MacOS]$ ./NetSurf 
Cannot mmap segment __TEXT at 0x1000: Operation not permitted
```

This occurs when the program is trying to mmap memory at too low of a memory address than allowed by the Linux kernel.

You will need to adjust the `mmap_min_addr` kernel tunable, Debian provides a good overview [here](https://wiki.debian.org/mmap_min_addr).

You can temporarily set the mmap min address to zero with:

```
sudo sysctl -w vm.mmap_min_addr="0"
```

See the Debian link above for more details.

## SELinux

On SELinux you may see the following error when starting Darling:

```
Cannot open mnt namespace file: No such file or directory
```

To work around this try this command: 

```
setsebool -P mmap_low_allowed 1
```

## File System Support

Darling uses overlayfs for implementing prefixes on top of the macOS-like root filesystem. While overlayfs is not very picky about the lower (read-only) filesystem (where your `/usr` lives), it has stricter requirements for the upper filesystem (your home directory, unless you override the `DPREFIX` environment variable).

To quote the [kernel documentation](https://www.kernel.org/doc/Documentation/filesystems/overlayfs.txt):

> The lower filesystem can be any filesystem supported by Linux and does not need to be writable. The lower filesystem can even be another overlayfs. The upper filesystem will normally be writable and if it is it must support the creation of trusted.* extended attributes, and must provide valid d_type in readdir responses, so NFS is not suitable.

In addition to NFS not being supported, ZFS and eCryptfs encrypted storage are also known not to work. However, fscrypt encrypted storage has been tested to work.

If you try to use an unsupported file system, this error will be printed:

```
Cannot mount overlay: Invalid argument
```

## Cannot load libXXX.so.N (ELF)

Example:

```
Cannot load libjpeg.so.8 (ELF): libjpeg.so.8: cannot open shared object file: No such file or directory
```

Some macOS libraries in Darling, such as those for image decoding, fonts and graphics, call into libraries on your Linux system (libjpeg, libpng, libtiff, FreeType, X11 and others). Darling looks up each of these libraries by the exact versioned name it had on the system Darling was built on. The library is loaded the first time a program uses it, so the program may run for a while and then abort when it first opens, for example, a JPEG image.

To check which versions your system has:

```
/sbin/ldconfig -p | grep libjpeg
```

If the name from the error is missing, install the package that provides it. Your package manager can tell you which one (on Debian and Ubuntu, install `apt-file` and run `sudo apt-file update` first):

```
apt-file search libjpeg.so.8          # Debian and Ubuntu
dnf provides '*/libjpeg.so.8'         # Fedora
```

If you installed Darling's `.deb` packages with `dpkg -i`, run `sudo apt -f install` to install the missing dependencies.

Distributions do not always ship the same version of a library. For example, Ubuntu provides `libjpeg.so.8`, while Debian and Fedora provide `libjpeg.so.62`. Packages built on one distribution may then not run on another. In that case, [build Darling from source](build-instructions.md) on the system where you use it.

Some optional or dynamically loaded host libraries fail without printing `Cannot load ... (ELF)` when their expected version is missing:

- **LLVM (`libLLVM-N.so`, `libLLVM-N.so.1`, or `libLLVM.so.N.1`):** Darling's Metal shader compiler (`libiridium.dylib`) loads the build host's LLVM shared library. If it is missing, Metal reports zero GPU devices (`MTLCopyAllDevices()` returns an empty list), which can cause Metal apps to crash when indexing the device list.
- **FFmpeg (`libavcodec.so.N`, `libavformat.so.N`, `libavutil.so.N`, `libswresample.so.N`, `libswscale.so.N`):** Darling's media wrappers are optional. When their expected versions are missing, video and audio assets open with no tracks, compressed audio/video codecs fail, or video frame conversion falls back to a slower built-in software loop.

To see which versions your installed Darling expects:

```
grep -a -o -h -E 'libLLVM[A-Za-z0-9._-]*\.so(\.[0-9]+)*' /usr/libexec/darling/usr/lib/darling/libiridium.dylib /usr/local/libexec/darling/usr/lib/darling/libiridium.dylib 2>/dev/null | sort -u
grep -a -o -h -r --include='*.dylib' -E 'lib(av|sw)[a-z]+\.so\.[0-9]+' /usr/libexec/darling/usr/lib/native /usr/local/libexec/darling/usr/lib/native 2>/dev/null | sort -u
```
