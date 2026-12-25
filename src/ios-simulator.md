# iOS Simulator

Darling can boot an iOS Simulator device with Apple's own CoreSimulator and iOS runtime, taken from your Xcode download.
This is **experimental**. A device can reach the home screen, but on current released graphics drivers it does not stay
usable.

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
| `simctl runtime list`, `simctl runtime delete` | Not tested |
| `simctl create`, `boot`, `bootstatus` | Works |
| `simctl install`, `launch`, `spawn`, `listapps` | Works with a small x86_64 test app (it reached its first scene) |
| `simctl io ... screenshot` | Works, but can time out waiting for the screen |
| `simctl shutdown` | Used in test scripts; result not checked |
| `simctl erase`, `simctl delete` | Not tested |
| `Simulator.app` window | Showed the home screen once on Wayland; black on X11 at that time; not tested since |
| A device staying up | See [Stability and graphics](#stability-and-graphics) |
| arm64 hosts, iPad and other device types, physical devices | Not tested |

## Requirements

- An x86_64 Linux host with a Vulkan driver, and FUSE (runtimes are disk images that get mounted).
- Xcode set up as described in [Setting up Xcode](ios-apps.md#setting-up-xcode).
- At least 8 GB of free memory, and tens of gigabytes of disk space (the runtime download alone is about 10 GB).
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

The tests ran `simctl` by this full path; `xcrun simctl`, the usual way on a Mac, has not been tested.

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
$SIMCTL erase $DEVICE             # factory reset; the device must be shut down (not tested)
$SIMCTL delete $DEVICE            # removes the device (not tested)
$SIMCTL delete unavailable        # removes devices whose runtime is gone (not tested)
```

## Installing and running an app

The app must be a [Simulator build](ios-apps.md#simulator-build) containing x86_64 code. A device build or IPA does not
work.

```bash
$SIMCTL install $DEVICE MyApp.app
$SIMCTL launch $DEVICE com.example.MyApp
$SIMCTL listapps $DEVICE
$SIMCTL io $DEVICE screenshot screen.png
```

`$SIMCTL spawn $DEVICE /bin/launchctl list` runs a program inside the device.

## The Simulator window

On a Mac you would open the window with:

```bash
open /Applications/Xcode.app/Contents/Developer/Applications/Simulator.app
```

Under Darling the window has had little testing (see the table), and this command in particular has not been tested.
Screenshots with `simctl io` are the tested way to see the screen.

## Stability and graphics

The device's graphics run on your host's Vulkan driver. With released drivers, the device's rendering processes crash or
lose the GPU a few minutes after booting:

- **Mesa lavapipe** (software rendering): crashes because of a bug in Mesa's llvmpipe. The test runs used a Mesa built with
  a fix that is not part of any Mesa release. With it, and with most of the device's background services disabled (using
  the `--disabledJob` option of `simctl boot`), a device showed a complete home screen and stayed up for 28 minutes.
- **NVIDIA** proprietary driver: the home screen was reached, but the GPU device was lost after several minutes.
- Other drivers: not tested.

The wallpaper stays black.

To choose a Vulkan driver, set `VK_DRIVER_FILES` in your **Linux** shell to the driver's manifest file before the prefix
starts (run `darling shutdown` first if it is already running). Darling passes it on to the device's processes.

## Troubleshooting

- **Booting is very slow or runs out of memory:** rebuild the shared cache (see [Adding a runtime](#adding-a-runtime)).
- **The device shuts down a few minutes after booting:** see [Stability and graphics](#stability-and-graphics).
- **`Timeout waiting for screen surfaces` from `screenshot`:** the device's screen is not ready or its rendering process
  has died; retry after `bootstatus` finishes, otherwise reboot the device.
- **Logs:** `~/Library/Logs/CoreSimulator/CoreSimulator.log` inside the prefix.
