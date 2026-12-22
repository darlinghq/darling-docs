# Classic Mac OS software

Darling can run applications written for the classic Mac OS, the system before Mac OS X: 68K applications and PowerPC
(CFM) applications. They run on Darling's own implementation of the classic Toolbox and Operating System, so you do not
need an Apple ROM, a System file or a copy of Mac OS. Darling does not use them even if you have them.

This page is about running such programs. How the launcher and the emulated CPUs work inside is described in
[PowerPC](../cpu-emulation/powerpc.md#pef-cfm-applications) and [Classic Mac OS 68k code](../cpu-emulation/m68k.md).

## What runs

- **68K applications**: a file with `CODE` resources. The 68K code runs on an emulated 68K CPU.
- **PowerPC applications** in the Code Fragment Manager (PEF) format, including "fat" applications that also contain
  68K code. The PowerPC code runs on Darling's PowerPC emulation.
- **CFM-68K applications** (68K code fragments) are only partly supported: the launcher starts them, but only a small
  set of shared-library imports is provided for them, and a program that needs another import is refused. A file whose
  data fork is a CFM-68K (PEF) container is not run.

What does not run:

- the Mac OS itself: there is no Finder of the classic Mac OS and no System Folder;
- system extensions (INITs) and control panels: nothing loads them;
- anything that needs Toolbox or Operating System calls that Darling does not provide yet. The launcher names the
  first such call it meets (see [Troubleshooting](#troubleshooting)).

Darling needs to be built with PowerPC support to run any classic program, because the launcher,
`LaunchCFMApp`, is a PowerPC program. See the [PowerPC build instructions](../build-instructions.md#powerpc-ppc-programs).
68K applications also need the `src/external/moira` submodule (the 68K CPU) to be checked out when Darling is built.

## Getting programs into Darling

### Resource forks

A classic Mac file has two parts: the *data fork* and the *resource fork*. The menus, windows, icons and sounds of a
classic application are in its resource fork, and so is the code of a 68K application, whose data fork is often empty (a
PowerPC application's code is in its data fork). A copy that
loses the resource fork loses the program. Linux file systems have no resource forks, so you have to keep the resource fork
in a form Darling reads. Darling reads the resource fork (and the Finder information: file type and creator code) of a file
from:

- the file's extended attributes `com.apple.ResourceFork` and `com.apple.FinderInfo`. Darling stores them as
  Linux extended attributes, and in an AppleDouble file named `._<name>` next to the file when the Linux file system
  cannot hold them;
- an AppleDouble file `._<name>` next to the file, such as the ones archive tools write;
- a MacBinary file, which contains both forks;
- for a program's launch only, a file `<name>.rsrc` next to the program that holds the resource fork as plain data.

### Unpacking downloads

Classic software usually comes as a StuffIt archive (`.sit`), a BinHex file (`.hqx`), a Compact Pro archive (`.cpt`),
a MacBinary file (`.bin`) or a disk image. Darling comes with `unar` and `lsar` (from The Unarchiver), so unpack archives
inside Darling:

```bash
# Inside Darling (darling shell)
lsar ~/Downloads/SomeProgram.sit          # list what is in the archive
mkdir -p ~/Classic
unar -o ~/Classic ~/Downloads/SomeProgram.sit
```

Darling's `unar` stores each file the way macOS does: the resource fork goes into the `com.apple.ResourceFork` extended
attribute and the file type and creator into `com.apple.FinderInfo`, a file whose data fork is empty is still created
(with size 0), and no `._` files are left behind. It also unpacks archives inside archives, such as a `.sit` archive
inside a `.hqx` file.

#### Unpacking on the Linux host

If you unpack with `unar` on the Linux host instead, tell it to keep resource forks as `._` files, which Darling reads:

```bash
# On the Linux host
unar -forks hidden -o ~/Downloads/classic SomeProgram.sit
```

The default, `-forks visible`, writes the resource fork to a file `<name>.rsrc` in AppleDouble format, which Darling
does not read, and `-forks skip` throws resource forks away. When a program has an empty data fork, the host `unar` may
write only the `._<name>` file and no `<name>`. Running the program by its path or with `open` needs the file to exist,
so create it with `touch` (`LaunchCFMApp` creates it itself).

### Copying into the prefix

Programs unpacked with Darling's `unar` into the prefix are already in place. You can also run a program where it is,
for example from `~/Downloads` inside Darling, which is linked to your Linux `Downloads` folder (see
[Darling shell](../darling-shell.md)). To copy a program into the prefix, copy it from inside Darling, with `ditto`, which
copies resource forks and extended attributes:

```bash
# Inside Darling (darling shell)
mkdir -p ~/Classic
ditto --rsrc --extattr ~/Downloads/classic ~/Classic/SomeProgram
```

Do not copy files into `~/.darling` from the host while the prefix is running. Files written into the prefix
from the host while it runs may not appear inside Darling (the prefix is an overlay, see [Darling prefix](../darling-prefix.md)).
Copy from inside Darling as above, or run `darling shutdown` first.

### Disk images

Inside Darling, `hdiutil attach` mounts disk images that hold a classic HFS (Mac OS Standard) volume, read-only:
raw images of an HFS volume (whatever their extension, for example `.dsk` or `.img`), images of a disk with an Apple
Partition Map, and `.dmg` images. The files on the volume keep their resource forks and Finder information.

```bash
# Inside Darling
hdiutil attach ~/Downloads/SomeDisk.dsk
ditto --rsrc --extattr "/Volumes/Some Disk" ~/Classic/SomeDisk
```

`hdiutil` prints where it mounted the volume. Copy the programs out before you run them: the mounted volume cannot be
written to, and many programs write to their own file or folder. Disk Copy 4.2 images and other formats are not listed as
supported.

## Starting a program

All of the following run the same launcher, `LaunchCFMApp`. Start programs from `darling shell` to see the messages the
launcher prints.

- **By its path.** Darling starts a classic application when you run its file, as with any other program:

  ```bash
  # Inside Darling
  cd ~/Classic/SomeProgram
  ./"Some Program"
  ```

  From the host: `darling shell '~/Classic/SomeProgram/Some\ Program'` (the single quotes keep your Linux shell from
  expanding `~`, so the path is the one inside the prefix). This works for
  a file whose data fork is a PEF container, a MacBinary application, and a file whose resource fork has a `CODE` 0
  or `cfrg` 0 resource. Classic programs take no arguments. Starting a classic program by its path is a Darling extension:
  on macOS the file cannot be executed. See [Starting an application by its path](../cpu-emulation/powerpc.md#starting-an-application-by-its-path).
- **With `LaunchCFMApp`**, giving the path of the program as the one argument:

  ```bash
  # Inside Darling
  /System/Library/Frameworks/Carbon.framework/Versions/A/Support/LaunchCFMApp ~/Classic/SomeProgram/"Some Program"
  ```

- **With `open`**: `open ~/Classic/SomeProgram/"Some Program"`. Launch Services opens a file as a classic application
  when its Finder file type is `APPL` and it contains code. `open` starts the program through `launchd`, so the program
  gets the environment the container was started with, not your shell's. With a setuid root install (the usual one), that
  environment does not have the variables listed under [CPU model and addressing](#cpu-model-and-addressing) (see
  [Environment variables](../cpu-emulation/reference.md#environment-variables-run-time)).

The program's own folder is its default folder, as when the Finder launched a program.

## The screen

### Classic screen or windows of the host

A classic program runs in one of two modes:

- **The classic screen.** The program gets one window of your desktop that is its whole screen: the program's menu bar
  is drawn along its top, its windows and their frames are drawn by Darling's classic Window Manager inside it, and the
  gray desktop pattern fills the rest. The window's title is the program's name, and it cannot be resized.
- **Windows of the host.** Each window of the program is a window of your desktop.

Which one a program gets depends on its `SIZE` resource, the way the Process Manager of the classic Mac OS read it. A
program whose `SIZE` resource says it accepts suspend and resume events was written to share the screen with other
programs (MultiFinder), and gets windows of the host. A program without that flag, or without a `SIZE` resource, was
written for a Mac that it had to itself, and gets the classic screen. This applies to 68K and PowerPC programs alike.

To choose for yourself, set the boolean `ClassicScreen` in the domain `org.darlinghq.classic`, for all programs or for one
program (see [Settings](#settings)):

```bash
# Inside Darling: every classic program gets windows of the host
defaults write org.darlinghq.classic ClassicScreen -bool false
```

### Depth

The depth of the screen (the number of colours) is chosen when the program starts. With the default, *Automatic*:

- a 68K program gets 256 colours (8 bits) when its file has resources that only programs of the Color QuickDraw era have
  (one of the types `cicn`, `clut`, `pltt`, `ppat`, `crsr`, `icl4`, `icl8`, `ics4`, `ics8`, `wctb`, `cctb`, `dctb`,
  `actb`, `mctb`, `ictb`, `fctb`, or a version 2 `PICT`), and black and white (1 bit) otherwise. A `SIZE` resource does
  not count as a sign of colour;
- a PowerPC program keeps the depth of the display (millions of colours).

The depths you can choose are 1 (black and white), 2 (4 colours), 4 (16 colours), 8 (256 colours), 16 (thousands of
colours) and 32 (millions of colours).

### Size

The size of the screen the program sees is, by default:

- 512 × 342, the screen of the first Macs, for a 68K program that gets 1 or 2 bits;
- 640 × 480 for a 68K program that gets 4 bits or more, for a PowerPC program, and for any program that gets windows of the
  host.

Any size of at least 512 × 342 can be set, or `display`, the size of your display. With windows of the host, the program's
windows are placed on a screen of that size centred on your display; a size larger than the display, and `display`, give
the display's size. On the classic screen, a size larger than the display cannot be used, and the program then gets windows
of the host instead.

### The launcher's line

When Automatic chose the depth of a 68K program, the launcher prints one line to standard error that says what the program
got and why, for example:

```
classic: "Some Program" (creator 'ABCD') gets a 512x342 black-and-white screen because it has no colour resources; choose another depth or size for it in System Settings > Darling > Classic.
```

It shows the program's creator code, which the settings for one program use. Nothing is printed when a depth setting
decided.

### Scaling

On the classic screen, each pixel of the program's screen is shown as 2 × 2 pixels of your display by default. When the
scaled screen does not fit your display, the scale is reduced until it fits, down to 1. On a 1920 × 1080 display, a
640 × 480 screen is shown at 2× (1280 × 960), and an 800 × 600 screen at 1×.

The setting `ClassicScreenScale` (1 to 4) changes the scale. There is no keyboard shortcut and no menu item for it, and
the window cannot be resized or zoomed. It has no effect when the program gets windows of the host.

### Settings

All settings are in the user defaults domain `org.darlinghq.classic`. Each setting exists for all programs, and with a
creator code added after a dot, for the program with that creator code. A program's own setting wins over the one for all
programs. Programs read the settings when they start.

| Key | Values | Default |
|---|---|---|
| `ClassicScreen`, `ClassicScreen.<creator>` | boolean: `true` for the classic screen, `false` for windows of the host | decided by the `SIZE` resource |
| `ClassicScreenDepth`, `ClassicScreenDepth.<creator>` | `1`, `2`, `4`, `8`, `16`, `32`, or `auto` | `auto` (Automatic) |
| `ClassicScreenSize`, `ClassicScreenSize.<creator>` | `WIDTHxHEIGHT` (at least `512x342`), `display`, or `auto` | `auto` |
| `ClassicScreenScale`, `ClassicScreenScale.<creator>` | `1` to `4` | `2` |

A value that is not valid is ignored, and the next setting down decides. `auto` for one program means Automatic for that
program, whatever the setting for all programs says.

For example, for the program whose creator code is `ABCD`:

```bash
# Inside Darling
defaults write org.darlinghq.classic ClassicScreenDepth.ABCD -int 8
defaults write org.darlinghq.classic ClassicScreenSize.ABCD -string 640x480
defaults write org.darlinghq.classic ClassicScreenScale -int 1
defaults delete org.darlinghq.classic ClassicScreenDepth.ABCD
```

The launcher records each program it starts, by creator code and file name, in `ClassicKnownPrograms`:

```bash
# Inside Darling
defaults read org.darlinghq.classic ClassicKnownPrograms
```

The depth and size settings can also be changed in **System Preferences**, in the **Darling** pane, section **Classic**
(the launcher's line calls it System Settings > Darling > Classic). It has the depth and size for all programs, and below
them the depth and size of each classic program started so far. A program started while the pane is open is listed when the
pane is opened again. `ClassicScreen` and `ClassicScreenScale` are not in the pane; use `defaults` for them.

## CPU model and addressing

These environment variables are read when the program starts. None of them is needed normally. Set them in the shell you
start the program from, for example `DARLING_M68K_MODEL=68040 ./"Some Program"`.

| Variable | Values | Default |
|---|---|---|
| `DARLING_M68K_MODEL` | `68000`, `68010`, `68020`, `68030`, `68040` | `68030` |
| `DARLING_M68K_ADDRESSING` | `24`, `32` | from the program's `SIZE` resource |
| `DARLING_PPC_CORE` | `interpreter`, `cached`, `jit` | `jit` |

- `DARLING_M68K_MODEL` is the CPU a 68K program runs on, and the CPU of the 68K code inside a PowerPC program (which needs a
  68020 or later).
- A 68K program runs with 24-bit addressing (as on the early Macs, where only the low 24 bits of an address count and a
  program reaches only 16 MB) when its `SIZE` resource does not have the "32-bit compatible" flag or when it has no `SIZE`
  resource, and with 32-bit addressing when it has the flag. A 68000 or 68010 is always 24-bit. On a 68020 or later,
  `DARLING_M68K_ADDRESSING` overrides the rule. PowerPC programs are always 32-bit.
- `DARLING_PPC_CORE` chooses how PowerPC code is run; see [The cores of the backend](../cpu-emulation/powerpc.md#the-cores-of-the-backend).

More variables are listed in [Environment variables and build options](../cpu-emulation/reference.md).

## Using a program

- **Keyboard.** The Command key is the Super key of your keyboard (the one with the Windows or logo symbol), and Option
  is Alt.
- **The Apple menu.** Darling's logo is shown in place of the Apple logo. In a 68K program the Apple menu has the items
  the program puts there, usually its "About" item.
- **Sound.** The Sound Manager and the Sound Driver of the early Macs (square-wave, four-tone and free-form sounds) play
  through Darling's audio output.
- **Quitting.** Quit the program with its own Quit command. Closing the classic screen's window asks the program to quit:
  a program that takes Apple events gets the Quit Application event; for any other program, or one still running 5 seconds
  after the event, Darling asks "Do you want to force this program to quit?". Force Quit ends it and any unsaved work in it is lost.

## Troubleshooting

The launcher prints its messages to standard error, each starting with `LaunchCFMApp:` and the program's path. Start the
program from `darling shell` to see them. The common ones:

- `the trap <name> is not served yet (pc ...)`: the program called a Toolbox or Operating System routine that Darling
  does not provide yet, and the program was stopped there. To list every such routine a 68K program reaches in one run,
  set `DARLING_M68K_UNSERVED=report`. The launcher then does not stop at the first one, and prints a list when the program
  ends. The program may misbehave after the first one.
- `memory fault accessing 0x... (read, 4 bytes) at pc ...` (or `write`): the program read or wrote memory that does not
  exist. A program that sets the "32-bit compatible" flag but still uses the high byte of addresses may run with
  `DARLING_M68K_ADDRESSING=24`.
- `the application took exception vector ... which nothing handles`: the 68K code raised a CPU exception that the
  program did not handle.
- `empty file` or `neither a PEF container nor a MacBinary file`: the launcher did not find a program in the file. Usually the resource fork was lost when the file was unpacked or copied; see
  [Getting programs into Darling](#getting-programs-into-darling).

For problems with PowerPC programs, see also [CPU emulation troubleshooting](../cpu-emulation/troubleshooting.md).

To report how a program runs, add it to the [Application Database (AppDB)](https://appdb.darlinghq.org/). To report a
bug, open an issue at [github.com/darlinghq/darling](https://github.com/darlinghq/darling/issues) with the launcher's
messages, how you started the program and the version of Darling.
