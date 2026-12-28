# Installing Darling

There are two ways to install Darling:

* **Install a nightly build** (recommended). Nightly builds are prebuilt from the latest source every day. You don't need a compiler, the source code or any `-dev` packages, only the libraries Darling uses at run time.
* **[Build from source](#build-from-source)**, if you want to work on Darling itself, or if the nightly builds don't work on your distribution.

## Install a nightly build

> **Note:** Nightly builds are untested snapshots of the latest source, and any of them may be broken. If today's build doesn't work, try an older one.

### Requirements

* A 64-bit x86 (x86-64) or arm64 (AArch64) machine. Run `uname -m` if you're not sure: `x86_64` means x86-64 and `aarch64` means arm64.
* Linux 5.0 or newer.
* A recent distribution. The nightly builds are built against the libraries of **Ubuntu 26.04**, and that is the distribution where everything works. Darling itself starts on any distribution with glibc 2.36 or newer. However, it loads many libraries of your system while it runs, and it expects exactly the versions Ubuntu 26.04 has. When a distribution has a different version of a library, whatever needs that library doesn't work. The list for each distribution below says what is missing.

### Install the dependencies

These are ordinary library packages, and most desktop systems have nearly all of them already.

**Ubuntu 26.04**

Everything Darling uses is available.

```bash
sudo apt install xz-utils libegl1 libgl1 libopengl0 libgles1 libgles2 libglu1-mesa \
ocl-icd-libopencl1 libvulkan1 libgbm1 libx11-6 libxcursor1 libxext6 libxi6 libxrandr2 \
libxkbfile1 libxkbcommon0 libwayland-client0 libwayland-cursor0 libwayland-egl1 \
libcairo2 libfontconfig1 libfreetype6 libpng16-16t64 libjpeg-turbo8 libgif7 libtiff6 \
libdbus-1-3 libpulse0 libfuse2t64 libllvm21 libavcodec62 libavformat62 libavutil60 \
libswresample6 libswscale9
```

**Arch Linux**

```bash
sudo pacman -S --needed xz libglvnd glu ocl-icd vulkan-icd-loader mesa libx11 libxcursor \
libxext libxi libxrandr libxkbfile libxkbcommon wayland cairo fontconfig freetype2 libpng \
libjpeg-turbo giflib libtiff dbus libpulse fuse2 llvm21-libs
```

Missing on Arch Linux:

* **FFmpeg 8.** Arch has FFmpeg 9, so audio and video decoding, which Darling does through FFmpeg, is not available.
* **OpenGL ES 1**, which only iOS apps use.

**Fedora 45**

```bash
sudo dnf install xz libglvnd-egl libglvnd-glx libglvnd-opengl libglvnd-gles mesa-libGLU \
ocl-icd vulkan-loader mesa-libgbm libX11 libXcursor libXext libXi libXrandr libxkbfile \
libxkbcommon libwayland-client libwayland-cursor libwayland-egl cairo fontconfig freetype \
libpng giflib libtiff dbus-libs pulseaudio-libs fuse-libs llvm21-libs
```

Missing on Fedora 45:

* **FFmpeg 8.** Fedora and RPM Fusion have FFmpeg 9, so audio and video decoding, which Darling does through FFmpeg, is not available.
* **libjpeg 8** (`libjpeg.so.8`). Fedora's libjpeg-turbo provides `libjpeg.so.62` instead, so Darling can't read or write JPEG images through libjpeg.

**Debian testing**

```bash
sudo apt install xz-utils libegl1 libgl1 libopengl0 libgles1 libgles2 libglu1-mesa \
ocl-icd-libopencl1 libvulkan1 libgbm1 libx11-6 libxcursor1 libxext6 libxi6 libxrandr2 \
libxkbfile1 libxkbcommon0 libwayland-client0 libwayland-cursor0 libwayland-egl1 \
libcairo2 libfontconfig1 libfreetype6 libpng16-16t64 libgif7 libtiff6 libdbus-1-3 \
libpulse0 libllvm21
```

Missing on Debian testing:

* **FFmpeg 8.** Debian testing has FFmpeg 9, so audio and video decoding, which Darling does through FFmpeg, is not available.
* **libjpeg 8** (`libjpeg.so.8`). Debian's libjpeg62-turbo provides `libjpeg.so.62` instead, so Darling can't read or write JPEG images through libjpeg.
* **FUSE 2** (`libfuse.so.2`), which Debian testing no longer packages. Disk images can't be mounted, so `hdiutil attach` doesn't work.

Other distributions with glibc 2.36 or newer, such as Debian 12 and 13 or Ubuntu 24.04, can run the nightly builds too, but they have older versions of more of these libraries, so more is missing. If you need everything to work there, [build from source](#build-from-source).

### General MIDI sound font (optional)

Darling's software synthesizer (the Mac OS X `DLSSynth` music device, which programs use to play MIDI music) needs a General MIDI sound font from your system. Without one, such programs still run but their music is silent. The same applies to Darling built from source.

| Distribution | Install |
|---|---|
| Ubuntu, Debian | `sudo apt install fluid-soundfont-gm` |
| Arch Linux | `sudo pacman -S --needed soundfont-fluid` |
| Fedora | `sudo dnf install fluid-soundfont-gm` |

Darling uses the first of these files that exists on your system: `FluidR3_GM.sf2` or `default.sf2` in `/usr/share/soundfonts`, `FluidR3_GM.sf2` or `default-GM.sf2` in `/usr/share/sounds/sf2`, `/usr/share/soundfonts/freepats-general-midi.sf2` (Arch Linux package `freepats-general-midi`) and `/usr/share/sounds/sf2/TimGM6mb.sf2`. A program can also load a SoundFont 2 or DLS file of its own.

### Scanners (optional)

Programs that scan through TWAIN or Image Capture reach your scanner through your system's SANE library. Without it they still run but find no scanner. The same applies to Darling built from source; no development package is needed to build it.

| Distribution | Install |
|---|---|
| Ubuntu, Debian | `sudo apt install libsane1` |
| Arch Linux | `sudo pacman -S --needed sane` |
| Fedora | `sudo dnf install sane-backends-libs` |

Which scanners work is up to SANE: if `scanimage -L` (from the `sane-utils`, `sane` or `sane-backends` package) does not list yours on the host, Darling does not see it either. Many network scanners and multifunction devices need the `sane-airscan` backend, which is a separate package of that name on all three (optional).

### Input to other programs (optional)

Programs that control the mouse and keyboard of other programs, such as remote desktop and automation tools, do it on an X11 session through your system's XTEST library. Without it they still run, but their input reaches only their own windows and Darling answers that they lack the accessibility permission. It does not work on Wayland, including X11 programs under Xwayland. The same applies to Darling built from source; no development package is needed to build it.

| Distribution | Install |
|---|---|
| Ubuntu, Debian | `sudo apt install libxtst6` |
| Arch Linux | `sudo pacman -S --needed libxtst` |
| Fedora | `sudo dnf install libXtst` |

### Download

Nightly builds are listed at [downloads.darlinghq.org](https://downloads.darlinghq.org/#/nightly/), in one folder per day (`YYYYMMDD`). Builds are kept for 7 days. Open a folder and download two archives:

* `darling-<date>-<commit>-macho.tar.xz`, which you always need. It is the same for every machine.
* One host archive that matches your machine: `darling-<date>-<commit>-host-x86_64.tar.xz` for x86-64, or `darling-<date>-<commit>-host-arm64.tar.xz` for arm64.

Both archives must come from the same folder. Don't combine archives from different days. To verify the downloads, also download `darling-<date>-<commit>-SHA256SUMS`.

### Install

If you have built and installed Darling from source before, [uninstall](uninstall.md) it first, so that there is only one Darling on your system.

Both archives unpack into `/opt/darling`. Extract them as root, so that file ownership and permissions are kept: the `darling` launcher needs its setuid bit.

```bash
# The file prefix of the build you downloaded, and your machine's architecture
BUILD=darling-20261212-6776afab16
ARCH=x86_64      # or: arm64

# Optional: verify the downloads
sha256sum -c --ignore-missing $BUILD-SHA256SUMS

# Extract both archives into /
sudo tar -xJf $BUILD-macho.tar.xz -C /
sudo tar -xJf $BUILD-host-$ARCH.tar.xz -C /
```

Darling is installed in `/opt/darling` and cannot be moved elsewhere, because that path is built into it. Add Darling to your `PATH`, for example in `~/.bashrc`:

```bash
export PATH="/opt/darling/bin:$PATH"
```

Then open a new terminal and start a [Darling shell](darling-shell.md):

```bash
darling shell
```

The first start sets up your [Darling prefix](darling-prefix.md) in `~/.darling`, which takes a moment.

### Update to a newer build

Stop Darling first, then remove the old installation before you extract the new archives, so that no stale files are left behind:

```bash
darling shutdown
sudo rm -rf /opt/darling
```

Then [install](#install) the new build as before. Your Darling prefix (`~/.darling`) is kept.

### Uninstall a nightly build

```bash
darling shutdown
sudo rm -rf /opt/darling
```

Also remove the `PATH` line you added. This keeps your Darling prefix. To remove that too, see [Uninstall](uninstall.md#your-darling-prefix).

## Build from source

If you have installed a nightly build, [uninstall it](#uninstall-a-nightly-build) first.

You must be running a 64-bit Linux distribution, on x86 (x86-64) or arm64 (AArch64). Darling cannot be used on a 32-bit x86 system, not even to run 32-bit applications.

### Dependencies

Clang is required to compile Darling; at least Clang 11 is required. If you have several versions installed, you can [choose one](#manually-setting-cmake_c_compiler-and-cmake_cxx_compiler).

A minimum of 4 GB of RAM is also required for building. Using swap space may help reduce the memory usage, but is likely to slow the build down significantly.

Linux 5.0 or higher is required. While the Darling team has accepted contributions for WSL1 support, we do not provide any support for running Darling on WSL1 - use it at your own risk.

On x86-64, a CPU with the SSE3 instruction set is required. All modern CPUs support SSE3.

The commands below are for x86-64. On arm64, leave out the 32-bit x86 packages: `libc6-dev-i386` and `gcc-multilib` on Debian and Ubuntu, the `lib32-*` ones on Arch Linux, and on Fedora the `i686` ones and the `x86_64` suffixes. On Arch Linux also leave out `gcc-multilib`, and on Fedora install `glibc-devel` instead of `glibc-devel.i686`.

Darling's own CI builds on Ubuntu 26.04, with the build dependencies in [`debian/control`](https://github.com/darlinghq/darling/blob/master/debian/control). The build skips some parts when their packages are missing, instead of failing. Examples are the Wayland backend (the Wayland and xkbcommon packages), SVG rendering (librsvg) and the Helvetica Neue replacement font (fontTools). The lists for Fedora, RHEL and its derivatives, openSUSE and Alpine don't include the last two.

The [`jsc`, `webkit` and `all` components](#building-only-certain-components) also need Perl, Ruby with ERB, gperf and unifdef. On Debian and Ubuntu, install them with `sudo apt install perl ruby gperf unifdef`. On Arch Linux, ERB and `getoptlong`, which WebKit's code generators use, are packaged apart from Ruby: `sudo pacman -S --needed perl ruby ruby-erb ruby-getoptlong gperf unifdef`. The default build doesn't include these components.

**Debian 12**

```bash
sudo apt install cmake clang bison flex xz-utils libfuse-dev libudev-dev pkg-config \
libc6-dev-i386 libcap2-bin git git-lfs libglu1-mesa-dev libcairo2-dev \
libgl1-mesa-dev libtiff5-dev libfreetype6-dev libxml2-dev libegl1-mesa-dev libfontconfig1-dev \
libbsd-dev libxrandr-dev libxcursor-dev libgif-dev libpulse-dev libavformat-dev libavcodec-dev \
libswresample-dev libswscale-dev libdbus-1-dev libxkbfile-dev libssl-dev llvm-dev libvulkan-dev \
libxi-dev libwayland-dev libwayland-bin wayland-protocols libxkbcommon-dev \
librsvg2-dev python3-fonttools
```

**Debian 13**

```bash
sudo apt install cmake clang bison flex xz-utils libfuse-dev libudev-dev pkg-config \
libc6-dev-i386 libcap2-bin git git-lfs libglu1-mesa-dev libcairo2-dev \
libgl1-mesa-dev libtiff5-dev libfreetype6-dev libxml2-dev libegl1-mesa-dev libfontconfig1-dev \
libbsd-dev libxrandr-dev libxcursor-dev libgif-dev libpulse-dev libpipewire-0.3-dev libavformat-dev libavcodec-dev \
libswresample-dev libswscale-dev libdbus-1-dev libxkbfile-dev libssl-dev llvm-dev libvulkan-dev \
libcurl4-openssl-dev libedit-dev libxi-dev libwayland-dev libwayland-bin \
wayland-protocols libxkbcommon-dev librsvg2-dev python3-fonttools libfmt-dev
```

**Debian testing**

Building from source doesn't work on Debian testing at the moment. Darling needs the FUSE 2 development files (`libfuse-dev`), and Debian testing only has FUSE 3.

**Ubuntu 24.04:**

```bash
sudo apt install cmake automake clang-15 bison flex libfuse-dev libudev-dev pkg-config libc6-dev-i386 \
libcap2-bin gcc-multilib libcairo2-dev libgl1-mesa-dev curl libglu1-mesa-dev libtiff5-dev \
libfreetype6-dev git git-lfs libelf-dev libxml2-dev libegl1-mesa-dev libfontconfig1-dev \
libbsd-dev libxrandr-dev libxcursor-dev libgif-dev libavutil-dev libpulse-dev libpipewire-0.3-dev \
libavformat-dev libavcodec-dev libswresample-dev libswscale-dev libdbus-1-dev libxkbfile-dev \
libssl-dev libstdc++-12-dev libvulkan-dev llvm-dev libxi-dev libwayland-dev \
libwayland-bin wayland-protocols libxkbcommon-dev librsvg2-dev python3-fonttools
```
**Ubuntu 26.04:**

```bash
sudo apt install cmake automake clang bison flex libfuse-dev libudev-dev pkg-config libc6-dev-i386 \
libcap2-bin gcc-multilib libcairo2-dev libgl1-mesa-dev curl libglu1-mesa-dev libtiff-dev \
libfreetype6-dev git git-lfs libelf-dev libxml2-dev libegl1-mesa-dev libfontconfig1-dev \
libbsd-dev libxrandr-dev libxcursor-dev libgif-dev libavutil-dev libpulse-dev libpipewire-0.3-dev \
libavformat-dev libavcodec-dev libswresample-dev libswscale-dev libdbus-1-dev libxkbfile-dev \
libssl-dev libstdc++-15-dev libvulkan-dev llvm-dev libxi-dev libwayland-dev \
libwayland-bin wayland-protocols libxkbcommon-dev librsvg2-dev python3-fonttools \
libcap-dev libcurl4-openssl-dev libedit-dev python3
```

**Arch Linux & Manjaro:**

The `lib32-` packages come from the [multilib](https://wiki.archlinux.org/title/Official_repositories#multilib) repository; enable it in `/etc/pacman.conf` first. Then install the dependencies:

```bash
sudo pacman -S --needed make cmake clang flex bison icu fuse gcc-multilib \
lib32-gcc-libs pkg-config fontconfig cairo libtiff mesa glu llvm libbsd libxkbfile \
libxcursor libxext libxkbcommon libxrandr ffmpeg libpipewire git git-lfs \
vulkan-headers vulkan-icd-loader lib32-vulkan-icd-loader \
python python-yaml libxi wayland wayland-protocols fmt librsvg python-fonttools
```

Without `wayland-protocols` the Wayland backend is silently left out of the build. `fmt` is needed when building with PowerPC support (`DARLING_PPC`).
`python-fonttools` is optional: without it the HelveticaNeue font is not built.

The following are optional:

* For the `jsc`, `webkit` and `all` [components](#building-only-certain-components): `sudo pacman -S --needed perl ruby ruby-erb ruby-getoptlong gperf unifdef`. Arch Linux packages ERB and `getoptlong` separately from `ruby`, and WebKit's configure step fails without them.
* With PowerPC support (`DARLING_PPC`): `lib32-dbus`, for the 32-bit D-Bus headers. Without it CMake warns and the PowerPC build uses the 64-bit ones.
* For the [Swift overlays](#swift-overlays): the toolchain from swift.org loads `libncurses.so.6`, but Arch Linux has only `libncursesw.so.6`. Add a link inside the unpacked toolchain: `ln -s /usr/lib/libncursesw.so.6 /path/to/toolchain/usr/lib/swift/linux/libncurses.so.6`.

**RHEL 10**

If not done already, make sure to follow the [official guide for setting up RPM Fusion](https://rpmfusion.org/Configuration)

```bash
sudo dnf install python3 make cmake clang bison dbus-devel flex glibc-devel fuse-devel systemd-devel \
elfutils-libelf-devel cairo-devel freetype-devel libjpeg-turbo-devel fontconfig-devel libglvnd-devel \
mesa-libGL-devel mesa-libEGL-devel mesa-libGLU-devel libtiff-devel libxml2-devel git git-lfs \
libXcursor-devel libXrandr-devel giflib-devel pulseaudio-libs-devel libxkbfile-devel openssl-devel \
llvm llvm-devel libcap-devel libbsd-devel ffmpeg-devel vulkan-loader-devel \
libxkbcommon-devel wayland-devel wayland-protocols-devel libXi-devel
```

Please note that the 32-bit libraries are no longer available in RHEL 10, and as such you must disable the 32-bit libraries on that platform. See [Disabling 32-bit Libraries](#disabling-32-bit-libraries) for more details.

**Fedora 45, RHEL 9, CentOS Stream 9, and AlmaLinux 9**

On RHEL 9, CentOS Stream 9 and AlmaLinux 9, first enable the CRB and EPEL repositories as in the [EPEL guide](https://docs.fedoraproject.org/en-US/epel/getting-started/).

```bash
sudo dnf install python3 make cmake clang bison dbus-devel flex glibc-devel.i686 fuse-devel \
systemd-devel elfutils-libelf-devel cairo-devel freetype-devel.{x86_64,i686} \
libjpeg-turbo-devel.{x86_64,i686} fontconfig-devel.{x86_64,i686} libglvnd-devel.{x86_64,i686} \
mesa-libGL-devel.{x86_64,i686} mesa-libEGL-devel.{x86_64,i686} mesa-libGLU-devel.{x86_64,i686} \
libtiff-devel.{x86_64,i686} libxml2-devel libbsd-devel git git-lfs libXcursor-devel \
libXrandr-devel giflib-devel pulseaudio-libs-devel libxkbfile-devel \
openssl-devel llvm llvm-devel libcap-devel libavcodec-free-devel libavformat-free-devel libswscale-free-devel \
vulkan-loader-devel.{x86_64,i686} gawk xz libXi-devel libxkbcommon-devel wayland-devel \
wayland-protocols-devel
```

**Rocky Linux 9**

Enable the required repositories:
1. Enable RPM Fusion repositories following the [official guide](https://rpmfusion.org/Configuration)
2. Enable the CRB (CodeReady Builder) repository, as shown below

```bash
# Enable PowerTools (CRB) repository
sudo dnf config-manager --set-enabled crb

# Update package list again
sudo dnf update
```

Install dependencies:


```bash
sudo dnf install python3 make cmake clang bison dbus-devel flex glibc-devel.i686 fuse-devel \
systemd-devel elfutils-libelf-devel cairo-devel freetype-devel.{x86_64,i686} \
libjpeg-turbo-devel.{x86_64,i686} fontconfig-devel.{x86_64,i686} libglvnd-devel.{x86_64,i686} \
mesa-libGL-devel.{x86_64,i686} mesa-libEGL-devel.{x86_64,i686} mesa-libGLU-devel.{x86_64,i686} \
libtiff-devel.{x86_64,i686} libxml2-devel libbsd-devel git git-lfs libXcursor-devel \
libXrandr-devel giflib-devel pulseaudio-libs-devel libxkbfile-devel \
openssl-devel llvm llvm-devel libcap-devel libavcodec-free-devel libavformat-free-devel libswscale-free-devel \
vulkan-loader-devel.{x86_64,i686} libxkbcommon-devel wayland-devel wayland-protocols-devel \
libXi-devel
```


**OpenSUSE Tumbleweed**

You will need to build Darling with only the 64bit components. See **Build Options** for instructions.

```bash
sudo zypper install python3 make cmake-full clang bison flex glibc fuse-devel \
libsystemd0 libelf1 cairo-devel libfreetype6 libjpeg-turbo libfontconfig1 libglvnd \
Mesa-libGL-devel Mesa-libEGL-devel libGLU1 libxml2-tools libbsd-devel git git-lfs \
libXcursor-devel giflib-devel ffmpeg-8 ffmpeg-8-libavcodec-devel \
ffmpeg-8-libavformat-devel libpulse-devel pulseaudio-utils libxkbfile-devel openssl \
llvm llvm-devel libcap-progs libtiff-devel libjpeg8-devel libXrandr-devel dbus-1-devel glu-devel \
ffmpeg-8-libswresample-devel ffmpeg-8-libswscale-devel libopenssl-devel libxml2-devel vulkan-devel libXi-devel libxkbcommon-devel \
wayland-devel wayland-protocols-devel
```

**Alpine Linux**

Make sure to [enable the community repository](https://wiki.alpinelinux.org/wiki/Enable_Community_Repository).
Alpine also doesn't support 32-bit builds, so make sure to [disable that](#disabling-32-bit-libraries).

```bash
sudo apk add bash cmake clang bison flex xz fuse-dev pkgconfig libcap git git-lfs \
python3 glu-dev cairo-dev mesa-dev tiff-dev freetype-dev libxml2-dev fontconfig-dev \
libbsd-dev libxrandr-dev libxcursor-dev giflib-dev pulseaudio-dev ffmpeg-dev dbus-dev \
libxkbfile-dev openssl-dev build-base xdg-user-dirs vulkan-loader-dev llvm-dev \
libxi-dev wayland-dev wayland-protocols libxkbcommon-dev
```

These are the minimum requirements for building and running Darling on Alpine.
Of course, if you want to run GUI applications, you'll also need a desktop environment.

### PipeWire (optional)

Darling plays and records audio through PipeWire directly when the build finds the development files of PipeWire 1.0.5 or newer and a PipeWire server with audio devices runs. Otherwise it uses PulseAudio, which PipeWire systems also offer through `pipewire-pulse`. Without the development files the build has PulseAudio audio only; the CMake output has a line `PipeWire audio:` that says which it is. At run time, setting `PULSE_SERVER` makes Darling use that PulseAudio server instead of PipeWire.

| Distribution | Package |
|---|---|
| Arch Linux & Manjaro | `libpipewire` |
| Debian 13, Ubuntu 24.04 and 26.04 | `libpipewire-0.3-dev` |
| Fedora 44 and 45 | `pipewire-devel` |

The PipeWire of Debian 12 is too old. Other distributions have not been checked.

| CMake option | Default | What it builds |
|---|---|---|
| `ENABLE_PIPEWIRE` | `ON` | the CoreAudio backend |
| `ENABLE_PIPEWIRE_CAPTURE` | `OFF` | the camera (AVFoundation) and screen capture backends, which are experimental and ask for the user's permission through the desktop portal |

Both settings are kept in the build directory's CMake cache. A build directory made before `ENABLE_PIPEWIRE` was on by default keeps `OFF`: run `cmake -DENABLE_PIPEWIRE=ON .` there to turn it on. `-DENABLE_PIPEWIRE=ON` used to include the camera and screen capture backends; add `-DENABLE_PIPEWIRE_CAPTURE=ON` to keep them.

### Fetch the Sources

Darling uses git-lfs. Set this up if needed with [official instructions](https://github.com/git-lfs/git-lfs/wiki/Installation).

Newer versions of git will fail to clone Darling unless `GIT_CLONE_PROTECTION_ACTIVE` is set to false. This is due to how git-lfs relies on the post-checkout hook.

Darling makes extensive use of Git submodules, therefore you cannot use a plain `git clone`. Make a clone like this:

```bash
GIT_CLONE_PROTECTION_ACTIVE=false git clone --recursive https://github.com/darlinghq/darling.git
```

**Attention:** The source tree requires up to 5 GB of disk space!

### Updating sources

If you have already cloned Darling and would like to get the latest changes, do this in the source root:

```bash
git lfs install
git pull
git submodule update --init --recursive
```

### Build

The build system of Darling is CMake. Makefiles are generated by CMake by default.

To build Darling for a different architecture than the build machine, see
[Cross compilation](cross-compilation.md).

**Attention:** The build may require up to 16 GB of disk space! The Darling installation itself then takes up to 1 GB.

#### Building and Installing

Now let's build Darling:

```bash
# Move into the cloned sources
cd darling

# Remove prior install of Darling
tools/uninstall

# Make a build directory
mkdir build && cd build

# Configure the build
cmake ..

# Build and install Darling
make
sudo make install
```



#### Build Options

##### Disabling 32-bit Libraries

On x86-64, Darling normally builds both 32-bit and 64-bit versions of all libraries, to enable 32-bit programs to run under Darling.
However, this means Darling also requires 32-bit version of certain native libraries. If you can't setup a multilib environment or you just
want to build only the 64-bit components, append `-DDARLING_ARCHS=x86_64` when you run `cmake` to disable building the 32-bit components.
That is, run `cmake -DDARLING_ARCHS=x86_64 ..` instead of `cmake ..`.

##### Swift Overlays

`Combine.framework` and the other Swift overlays are built with a Linux Swift toolchain, version 6.3 or newer. Without one, CMake prints a warning and leaves them out, and applications that link to Combine don't start: they fail with `Library not loaded: /System/Library/Frameworks/Combine.framework/Versions/A/Combine`.

Install the release that `src/external/swift/version.txt` names from [swift.org](https://www.swift.org/install/linux/), and pass the unpacked directory to `cmake` with `-DSWIFT_TOOLCHAIN=/path/to/toolchain`. Without this option, CMake looks in `PATH` first, and then in `/opt/swift-*` and `/usr/local/swift*`. Add `-DSWIFT_TOOLCHAIN_REQUIRED=ON` to get an error instead of a warning when no usable toolchain is found.

##### Metal

Metal support needs Vulkan and LLVM. By default, CMake builds Darling without it when it can't find them, and only prints `Did not find required libraries (Vulkan and LLVM); building without Metal support`. Use `-DENABLE_METAL=ON` to get an error instead, or `-DENABLE_METAL=OFF` to leave it out.

##### PowerPC (ppc) Programs

On x86_64 hosts, Darling can also run 32-bit PowerPC Mac OS X programs (the ppc slice of applications from the Mac OS X 10.4 and 10.5 era). This is off by default and needs two configure options together:

* `-DDARLING_PPC=ON` builds a ppc slice of the system libraries that support it. Clang cannot compile for Darwin/PowerPC, so this slice is compiled from the same sources with a GCC cross compiler, which you point to with `-DDARLING_PPC_TOOLCHAIN`.
* `-DDARLING_EMU_GUESTS="i386;ppc"` builds the PowerPC interpreter (from the `src/external/dolphin-ppc` submodule) into the loader. Keep `i386` in the list: on x86_64 hosts the list is `i386`, optionally followed by `ppc`.

Download the prebuilt GCC 16.2 `powerpc-apple-darwin8` cross toolchain for x86_64 Linux from [here](https://drive.google.com/file/d/1ZdFJiaKQojiN4alG930mXuwp7lJQrL31/view?usp=drivesdk) and extract it. It is a vanilla GCC build with no extra patches. Then configure with:

```bash
cmake .. -DDARLING_PPC=ON \
  -DDARLING_PPC_TOOLCHAIN=/path/to/gcc-16.2.0-powerpc-apple-darwin8 \
  "-DDARLING_EMU_GUESTS=i386;ppc"
```

`DARLING_PPC_TOOLCHAIN` is the extracted directory, the one that contains `bin/powerpc-apple-darwin8-gcc`. The linker is Darling's own ld64, which the build makes anyway. Quote the `DARLING_EMU_GUESTS` value because of the semicolon.

If only one of the two options is set, ppc programs do not run: without the interpreter the loader refuses them ("Unsupported 32-bit Mach-O cputype: 0x12"), and without the libraries' ppc slice they find nothing to link against. To switch back, configure with `-DDARLING_PPC=OFF -UDARLING_EMU_GUESTS`.

The ppc slice makes the build of the libraries that have one take roughly twice as long. PowerPC support is still a work in progress. See [PowerPC programs](cpu-emulation/powerpc.md) for the libraries that have a ppc slice and for what is missing.

##### Parallel Builds

Another way to speed up the build is to run `make` with multiple jobs. For this, run `make -j8` instead, where 8 is a number of current jobs to run of your choosing. In general, avoid running more jobs than twice the amount CPU cores of your machine.

##### Ninja build system

As an alternative to `make`, `ninja` comes with parallelism on by default and a nicer progress indicator.

Follow the normal build instructions until you get to the `cmake ..` step. Replace that with `cmake .. -GNinja`. Now you can build with `ninja` instead of `make`.

###### Ninja fails to link libcsu

If you are using Ninja, the library "libcsu" might fail to link. The solution is to remove the library located at "./src/external/csu/libcsu.a" and try again. See [this issue](https://github.com/darlinghq/darling/issues/915) for more information.

##### Debug Builds

The default build type is `RelWithDebInfo`, which is optimized and has debug symbols. If the optimized code is hard to follow in LLDB, use `-DCMAKE_BUILD_TYPE=Debug` with `cmake` to build without optimizations.

WebKit and JavaScriptCore (the `jsc` and `webkit` components) are the exception: a `RelWithDebInfo` build leaves their debug information out, because with it the object files of one 64-bit architecture take more than 20 GB. To debug them, add `-DDARLING_WEBKIT_DEBUG_INFO=ON`; this recompiles all of WebKit.

##### Unit tests

Darling has a limited number of unit tests. These are not currently built by default, but this can be enabled with '-DENABLE_TESTS=1' (given as a flag to `cmake`). This also needs Python's `cryptography` module, which generates test data for corecrypto. On Arch Linux, install it with `sudo pacman -S --needed python-cryptography`.
These tests are then installed to /usr/libexec within your Darling container.

##### Additional, Non-standard Binaries

Darling tries to stick to a standard macOS installation as much as possible. However, if you would like to build and install some additional packages (such as GNU tar), add the `cli_extra` component, for example with `-DCOMPONENTS=stock,cli_extra`. See [Building Only Certain Components](#building-only-certain-components).

##### Custom Installation Prefix

To install Darling in a custom directory, use the ``CMAKE_INSTALL_PREFIX`` CMake option. The installation can't be moved to another directory afterwards, because the prefix is hardcoded into the ``darling`` executable. This is intentional: the launcher is installed setuid root, so it doesn't trust the location it's started from. To move Darling, uninstall it and build it again with a different installation prefix.

This doesn't apply to the [modes that run without root](launchers-and-scripts.md), where the launcher finds the installation from its own location.

##### Manually Setting CMAKE_C_COMPILER and CMAKE_CXX_COMPILER.

If `CMAKE_C_COMPILER` and `CMAKE_CXX_COMPILER` are not already set, the configuration script will try to locate `clang`/`clang++`.

Normally, you don't need to worry about setting these variables. With that being said, you can add `-DCMAKE_C_COMPILER="/absolute/path/to/clang"` and `-DCMAKE_CXX_COMPILER="/absolute/path/to/clang++"` when configuring the build to force the configuration script to use a specific clang compiler.

##### Building Only Certain Components

By default, almost all of Darling is built, similar to what would be a full macOS installation. However, you can also choose to only build certain components of Darling with the `COMPONENTS` configuration option in CMake. This is a comma-separated list of components to build. So, for example, you might specify `-DCOMPONENTS=cli,python` as a flag to `cmake`. By default, `COMPONENTS` is set to `stock` (which includes various other components). The following components are currently recognized:

  * Basic components
    * `core` - Builds darlingserver, mldr, launchd, and libSystem (in addition to a couple of host-side executables). This is the minimal set of targets necessary to run an executable under Darling. Note that most executables depend on various other programs and system services which are not provided by this component; this will only support extremely bare-bones executables (e.g. a "Hello world" executable).
    * `system` - Includes `core` and everything necessary to enter a shell (including a shell: bash and zsh) and perform basic system functions (i.e. essential system daemons).
  * Script runtimes - Note that you'll likely also want to include `system` with these, but it's not strictly required
    * `python` - Includes `core` and the Python 2.7 runtime and standard library, along with additional programs that require Python.
    * `ruby` - Includes `core` and the Ruby 2.6 runtime and standard library, along with additional programs that require Ruby.
    * `perl` - Includes `core` and the Perl 5.18 and 5.28 runtimes and standard libraries, along with additional programs that require Perl.
  * CLI components
    * `cli` - Includes `system` and most standalone command-line programs (i.e. those that don't require additional runtimes or complex frameworks/libraries).
      * Note that this does *not* include Vim; this is because Vim depends on AppKit and CoreServices (which are considered GUI components). The `cli_dev` component, however, does include those frameworks, so it also includes Vim.
    * `cli_dev` - Includes `cli`, `python`, `ruby`, and `perl`, along with some additional targets normally regarded as GUI targets. These additional targets are necessary for certain parts of the Xcode CLI tools. This is the component you want if you want to build and develop software with Xcode on the command line and don't need/want the full GUI installation.
    * `cli_extra` - Includes `cli` and some additional programs not installed on a standard macOS installation (e.g. GNU tar).
  * GUI components - Note that none of these components include `cli` or any other CLI-related components. Some apps may rely on certain CLI programs or script runtimes being available, so you may also need to include `cli`, `python`, `ruby`, and more yourself.
    * `gui` - Includes `system` and everything necessary to run basic Cocoa, Metal, and OpenGL apps. Note that only includes the minimum required for GUI applications; most applications will also require additional frameworks (e.g. audio, video, location, etc.).
    * `gui_frameworks` - Includes `gui` and many GUI-related frameworks depended upon by Cocoa apps (e.g. audio frameworks). Note that this component only includes non-stub frameworks.
    * `gui_stubs` - Includes `gui_frameworks` and many stubbed GUI-related frameworks.
  * Heavy frameworks - These are frameworks that can significantly slow down the build and/or take up a lot of space after installation but are unnecessary for the vast majority of programs.
    * `jsc` - JavaScriptCore - This is a large framework used for executing JavaScript code, primarily in web browsers. This typically delays the build by an extra 30 minutes to 1 hour.
    * `webkit` - WebKit - This is another large framework that is only used for web browsers (embedded or otherwise).
  * Umbrella components - These are components that only include other components, intended to make it easy to select a large swath of components for common builds.
    * `stock` - Includes `cli`, `python`, `ruby`, `perl`, and `gui_stubs` (these implicitly include `core`, `system`, `gui`, and `gui_frameworks`). This is the default component selected for standard builds and is intended to match the software included by default with a standard macOS installation.
    * `all` - Includes every single other component. In other words, this includes `stock`, `jsc`, `webkit`, and `cli_extra`.

#### Known Issues

See [Common Issues](common-issues.md) for runtime issues with Darling.

##### Compiler Optimizations

The default build type already compiles with `-O2`, and that's what Darling's CI builds. Setting your own optimization flags isn't tested and [may cause the build to fail](https://github.com/darlinghq/darling/issues/1745). The `Release` build type, which uses `-O3`, currently fails to link.

##### Broken Symbolic Link

Darling relies heavily on symbolic links. It is important to build Darling on a filesystem that supports this feature.

If you are still running into issues, despite downloading and building Darling on a filesystem that supports symbolic links, check your git configuration to make sure that you have not intentionally disabled it (ex: `core.symlinks=false`).
