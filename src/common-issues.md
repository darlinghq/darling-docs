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

The limit must not be higher than the address in the message. For example, `0x1000` is 4096, so for this program you can temporarily change the limit with:

```
sudo sysctl -w vm.mmap_min_addr=4096
```

On systems with SELinux enabled, such as Fedora, also allow it in the SELinux policy:

```
sudo setsebool -P mmap_low_allowed 1
```

A lower limit makes some kernel bugs easier to exploit, so don't go lower than you need.

See the Debian link above for more details.

## Darling doesn't start

First check what the launcher itself reports. This only reads, so it's safe to run at any time:

```
darling status
```

It prints the installation, the prefix, whether the container is running, and warnings about what would stop it.

These are the most common messages:

- **`Sorry, the ... binary is not setuid root, which is mandatory.`** The `darling` launcher lost its setuid bit, for example because a nightly build was extracted without `sudo`. Install it again as root, or use one of the [modes that don't need root](launchers-and-scripts.md#environment).
- **`Prefix ... is non-empty but is not an initialized Darling prefix; refusing to overwrite it.`** The directory that `DPREFIX` names has other files in it. Use a new or an empty directory.
- **`The prefix path must be absolute`** Set `DPREFIX` to a full path, such as `$HOME/my-prefix`.
- **`launchd ... is still running for ... but its darlingserver has exited.`** Parts of a previous container are left over. Run `darling shutdown` and try again.
- **`darlingserver ... is still running for ... but its .init.pid is missing or invalid`** Another `darling` command may be starting the same prefix, so wait a bit and try again. If it doesn't help, stop the `darlingserver` process with the number from the message.
- **`The Darling container of ... was started in another mode`** The container was started in a different mode (as root, rootless or non-root) than the one this command uses. Run `darling shutdown` in the way you started it, then try again.

## Logs and bug reports

darlingserver writes its log to `private/var/log/dserver.log` in the prefix, which is `~/.darling/private/var/log/dserver.log` by default. To get more detail, choose a log level when the container starts:

```
darling shutdown
DSERVER_LOG_LEVEL=debug darling shell
```

The levels are `error`, `warn`, `info` and `debug`.

When you [report a bug](https://github.com/darlinghq/darling/issues), include:

- the output of `darling status --json`
- how you installed Darling: the name of the nightly build, or the commit you built
- the command you ran and everything it printed
- the end of `dserver.log`

Remove anything private from them first, for example your user name in the paths.

If a program crashes, see [Debugging](contributing/debugging.md) for how to get a backtrace or a core dump.

## File System Support

Darling uses overlayfs for implementing prefixes on top of the macOS-like root filesystem. While overlayfs is not very picky about the lower (read-only) filesystem (where your `/usr` lives), it has stricter requirements for the upper filesystem (your home directory, unless you override the `DPREFIX` environment variable).

To quote the [kernel documentation](https://www.kernel.org/doc/Documentation/filesystems/overlayfs.txt):

> The lower filesystem can be any filesystem supported by Linux and does not need to be writable. The lower filesystem can even be another overlayfs. The upper filesystem will normally be writable and if it is it must support the creation of trusted.* extended attributes, and must provide valid d_type in readdir responses, so NFS is not suitable.

In addition to NFS not being supported, ZFS and eCryptfs encrypted storage are also known not to work with overlayfs. However, fscrypt encrypted storage has been tested to work.

If overlayfs can't be used, Darling prints an error such as `Cannot mount overlay: Invalid argument`, and asks you which mode to use instead:

- `overlayfs`: the default. The prefix has to be on a supported local file system.
- `fuse-overlayfs`: works with more file systems, but needs the `fuse-overlayfs` program.
- `copy`: copies the whole system into the prefix. It works on any file system, but it needs more disk space.

When there's no terminal to ask in, Darling tries the next mode by itself. The choice is saved in the `.darling-fsmode` file in the prefix, and you can change the mode by writing one of these three names to that file while the container is stopped.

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
grep -a -o -h -E 'libLLVM[A-Za-z0-9._-]*\.so(\.[0-9]+)*' /opt/darling/libexec/darling/usr/lib/darling/libiridium.dylib /usr/libexec/darling/usr/lib/darling/libiridium.dylib /usr/local/libexec/darling/usr/lib/darling/libiridium.dylib 2>/dev/null | sort -u
grep -a -o -h -r --include='*.dylib' -E 'lib(av|sw)[a-z]+\.so\.[0-9]+' /opt/darling/libexec/darling/usr/lib/native /usr/libexec/darling/usr/lib/native /usr/local/libexec/darling/usr/lib/native 2>/dev/null | sort -u
```
