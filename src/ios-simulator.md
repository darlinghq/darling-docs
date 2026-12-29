# iOS Simulator

Darling can boot an iOS Simulator device with Apple's own CoreSimulator and iOS runtime, taken from your Xcode download.
This is **experimental**. A device can reach the home screen and run apps, but on current released graphics drivers it does
not stay usable.

To build an app for the Simulator, see [Building and uploading iOS apps](ios-apps.md#simulator-build). The license note
there applies to the Simulator and its runtime too.

## Status

As of 26 December 2026. "Works" means it was run successfully under Darling on an x86_64 Linux host with Xcode 26.5 and the
iOS 26.5 runtime. The tests used a specially prepared prefix, in which CoreSimulator and related frameworks had been
copied from a Mac, and Darling's rootless mode. You need a current Darling; several of the pieces are recent.

| Step | Status under Darling |
|------|----------------------|
| Using the CoreSimulator that `xcodebuild -runFirstLaunch` installs under Darling | Not tested |
| Downloading a runtime under Darling | Not tested |
| `simctl runtime add` with a runtime disk image | Works (takes about a quarter of an hour) |
| `simctl runtime dyld_shared_cache update --all` | Works |
| `simctl runtime list` | Works |
| `simctl runtime delete` | Not tested |
| `simctl list`, `list devices`, `list devicetypes` | Works |
| `simctl create`, `boot`, `bootstatus`, `shutdown` | Works |
| `simctl erase`, `delete`, `delete unavailable` | Works |
| `simctl install`, `launch`, `spawn`, `listapps` | Works |
| `simctl io ... screenshot` | Works |
| `xcrun simctl` | Needs the Xcode license accepted, as on a Mac (exit status 69 otherwise); the full path to `simctl` works |
| `Simulator.app` window on X11 and Wayland | Menu, toolbar, live screen and clicks work, with a recent fix (see [The Simulator window](#the-simulator-window)); keyboard, rotation and menu commands not tested |
| A device staying up | See [Stability and graphics](#stability-and-graphics) |
| ARM64-only Simulator on an x86_64 host | Experimental, needs unmerged changes (see [ARM64-only Simulator](#arm64-only-simulator)) |
| arm64 hosts, iPad, physical devices | Not tested |

The `simctl` results for the x86_64 Simulator are from a normally booted device (no background services turned off) with
memory limited to 8 GB, using software rendering with a patched Mesa.

## Requirements

- An x86_64 Linux host with a Vulkan driver, and FUSE (runtimes are disk images that get mounted).
- Xcode set up as described in [Setting up Xcode](ios-apps.md#setting-up-xcode).
- At least 8 GB of free memory, and tens of gigabytes of disk space (the runtime download alone is about 10 GB). 8 GB is
  only just enough: after booting, let the device settle before you start an app, or the machine may start paging heavily.
- An iOS runtime disk image with x86_64 code (Apple calls this the *universal* variant). Get it from Apple's
  [downloads page](https://developer.apple.com/download/all/), or on a Mac with
  `xcodebuild -downloadPlatform iOS -architectureVariant universal -exportPath DIR`. See Apple's page on
  [additional Xcode components](https://developer.apple.com/documentation/xcode/downloading-and-installing-additional-xcode-components).

## Preparing the services

CoreSimulator's services are started by Darling's `launchd`, which does not see the variables of your shell. The test runs
set them like this before the first `simctl` command, inside `darling shell`:

```bash
launchctl setenv DEVELOPER_DIR /Applications/Xcode.app/Contents/Developer
launchctl setenv DISPLAY "$DISPLAY"                    # X11
launchctl setenv WAYLAND_DISPLAY "$WAYLAND_DISPLAY"    # or Wayland

SIMCTL=/Library/Developer/PrivateFrameworks/CoreSimulator.framework/Versions/A/Resources/bin/simctl
```

The tests ran `simctl` by this full path. `xcrun simctl`, the usual way on a Mac, stops with exit status 69 until the Xcode
license has been accepted.

Start the Simulator app once and quit it again:

```bash
open /Applications/Xcode.app/Contents/Developer/Applications/Simulator.app
```

This tells Darling about the file types that belong to the Simulator, and it needs doing only once: it also holds after a
restart of Darling. Without it everything works too, but the first `simctl` command after each start searches the whole
runtime and takes a minute or two instead of about two seconds.

## Adding a runtime

```bash
$SIMCTL runtime add ~/Downloads/iOS_26.5_Simulator_Runtime.dmg
$SIMCTL runtime list
$SIMCTL runtime dyld_shared_cache update --all
```

The last command builds the runtime's shared library cache. **Do not skip it.** Without an up-to-date cache every process
of the device loads all its libraries separately: booting takes very long and uses far more than 8 GB of memory. The
command takes a few minutes. Run it again after updating Darling or the runtime if booting suddenly gets slow.

## Creating and managing devices

```bash
$SIMCTL list devicetypes
$SIMCTL list runtimes
$SIMCTL create "Test phone" com.apple.CoreSimulator.SimDeviceType.iPhone-17 \
    com.apple.CoreSimulator.SimRuntime.iOS-26-5      # prints the new device's UDID
$SIMCTL list devices
```

Below, `$DEVICE` is that UDID.

```bash
$SIMCTL boot $DEVICE
$SIMCTL bootstatus $DEVICE -b     # waits until booting is finished; takes minutes

$SIMCTL shutdown $DEVICE
$SIMCTL erase $DEVICE             # factory reset; the device must be shut down
$SIMCTL delete $DEVICE            # removes the device
$SIMCTL delete unavailable        # removes devices whose runtime is gone
```

## Installing and running an app

The app must be a [Simulator build](ios-apps.md#simulator-build) containing x86_64 code (for the
[ARM64-only Simulator](#arm64-only-simulator), arm64 code). A device build or IPA does not
work.

```bash
$SIMCTL install $DEVICE MyApp.app
$SIMCTL launch $DEVICE com.example.MyApp
$SIMCTL listapps $DEVICE
$SIMCTL io $DEVICE screenshot screen.png
```

`$SIMCTL spawn $DEVICE /bin/launchctl list` runs a program inside the device.

## The Simulator window

Boot the device first with `simctl boot`, then open the window with:

```bash
open /Applications/Xcode.app/Contents/Developer/Applications/Simulator.app
```

Under Darling, on both X11 and Wayland, the window shows the menu, the toolbar and the live screen of the device, and takes
clicks. Keyboard input, rotating the device and the menu commands have not been tested. The tests started it with the command
above on an already booted device; `open -a Simulator` and starting it without a booted device have not been tried.

This needs a fix in AppKit ([darling-cocotron #2349](https://github.com/darlinghq/darling-cocotron/pull/2349)), merged on
26 December 2026. A release or an older build of Darling does not have it, and `Simulator.app` stops at start there.

## Stability and graphics

The device's graphics run on your host's Vulkan driver. With released drivers, the device's rendering processes crash or
lose the GPU a few minutes after booting:

- **Mesa lavapipe** (software rendering): Mesa 26.2.7 as released crashes the device's renderer, because of how llvmpipe
  runs the "helper" pixels next to a shape that is drawn. The tests used it with two fixes:
  - llvmpipe no longer does memory loads for helper pixels that left a loop early. This patch is from Darling's testing
    and is not part of Mesa.
  - llvmpipe runs helper pixels only for shaders that need them. This is Mesa commit
    [`73244ce97`](https://gitlab.freedesktop.org/mesa/mesa/-/commit/73244ce97), which is on Mesa's main branch but not in
    Mesa 26.2.8 or 26.3.3.

  With the first fix alone, a device once showed a complete home screen and stayed up for 28 minutes, but apps could still
  crash the renderer.
- **NVIDIA** proprietary driver: the home screen was reached, but the GPU device was lost after several minutes.
- Other drivers: not tested.

The wallpaper stays black.

To choose a Vulkan driver, set `VK_DRIVER_FILES` in your **Linux** shell to the driver's manifest file before the prefix
starts (run `darling shutdown` first if it is already running). Darling passes it on to the device's processes.

## ARM64-only Simulator

Recent Xcode versions can ship the Simulator and its runtime without Intel (x86_64) code. Running such an ARM64-only
Simulator on an x86_64 host, through Darling's CPU emulation, is **experimental**:

- An iPhone 17 device with iOS 26.5 booted, reached the home screen in about 4 minutes and opened Settings.
- About 275 background services were turned off for that test; with all of them the device needs more than 16 GB of
  memory.
- It needs changes to Darling that are not merged yet, among them
  [darling #5542](https://github.com/darlinghq/darling/pull/5542), a draft.

## Troubleshooting

- **Booting is very slow or runs out of memory:** rebuild the shared cache (see [Adding a runtime](#adding-a-runtime)).
- **The device shuts down a few minutes after booting:** see [Stability and graphics](#stability-and-graphics).
- **`Timeout waiting for screen surfaces` from `screenshot`:** the device's screen is not ready or its rendering process
  has died; retry after `bootstatus` finishes, otherwise reboot the device.
- **Logs:** `~/Library/Logs/CoreSimulator/CoreSimulator.log` inside the prefix.
