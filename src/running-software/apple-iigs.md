# Apple IIgs software

Darling can run some applications written for the Apple IIgs under GS/OS, the ones with windows, menus and the
Super Hi-Res screen. As for the [classic Mac OS](classic.md), Darling brings its own implementation of the system: you
do not need an Apple ROM, a GS/OS disk or a copy of the Toolbox, and Darling does not use them even if you have them.

This support is new and incomplete. Expect that a program stops because it asks for something that is missing.

## What runs

- **GS/OS and ProDOS 16 applications** (file type `S16`, `$B3`) that use the Apple IIgs Toolbox. Their 65C816 code runs on
  an emulated processor. Most Toolbox calls are answered by the same parts of Darling that serve classic Mac OS
  programs.
- Programs that draw straight into Super Hi-Res memory, in 320 and 640 mode.
- Sound, including the notes and samples of the Ensoniq chip when a program plays them through the Toolbox.

What does not run:

- **ProDOS 8 and DOS 3.3 programs**, the 8-bit software of the Apple II;
- **disks that start by themselves**, and programs that take over the machine instead of running under GS/OS;
- programs that call routines in the ROM which Apple did not document;
- system software: GS/OS, the Finder, desk accessories, control panels and drivers;
- copy-protected disks whose protection looks at the disk itself.

Darling has to be built with i386 support, because the launcher, `LaunchIIgsApp`, is an i386 program. On x86_64 hosts that is the
default, and there is no separate option for IIgs software. If you build Darling yourself, `DARLING_ARCHS` must have `i386`, and
the `src/external/moira` submodule must be checked out (`git submodule update --init --recursive` does that). Without one of
them CMake prints `The Apple IIgs support is not built for the guest` and goes on.

## Getting programs into Darling

Apple IIgs software usually comes as a disk image (`.2mg` or `.po`). Attach it inside Darling and copy the files to a
folder:

```bash
# Inside Darling (darling shell)
hdiutil attach ~/Downloads/SomeDisk.2mg
mkdir -p ~/IIgs
ditto --rsrc --extattr /Volumes/SOME.DISK ~/IIgs/SomeDisk
```

`hdiutil` prints where it mounted the volume. Images are attached read-only, and many programs write to their own disk,
so run the copy. A file that is locked on the disk stays read-only in the copy.

**Keep the whole disk together.** A program finds its files by their place on the disk. The folder you copied the disk to
stands for that disk, so do not move single files out of it.

A file's type decides what it is. Darling reads the ProDOS file type and auxiliary type from the first of these that has
them:

1. an AppleDouble file `._<name>` next to it, if it has a ProDOS entry;
2. the end of the name, as some Linux tools write it: `PROGRAM,B30000` is a file `PROGRAM` of type `$B3`
   and auxiliary type `$0000`;
3. the Finder information of the file (creator `pdos`), which is what `hdiutil` and `ditto` keep.

A copy made with a tool that drops extended attributes loses the type, and the program is no longer recognised.

## Starting a program

- **With `open`**, or with a double-click in the Finder:

  ```bash
  open ~/IIgs/SomeDisk/PROGRAM
  ```

- **By its path**, as any other program. Documents to open can follow:

  ```bash
  cd ~/IIgs/SomeDisk
  ./PROGRAM
  ```

  Some shells ask for execute permission. A copy from a disk image has it; another file may need `chmod +x PROGRAM`. As
  for classic Mac OS programs, starting one by its path is a Darling extension.
- **With `LaunchIIgsApp`**, which takes options and prints messages to your terminal:

  ```bash
  /System/Library/Frameworks/Carbon.framework/Versions/A/Support/LaunchIIgsApp \
      --volume ~/IIgs/SomeDisk ~/IIgs/SomeDisk/PROGRAM
  ```

| Option | Meaning |
|---|---|
| `--volume <folder>` | The folder that is the program's disk. Without it, the folder the program is in. Give it when the program is in a subfolder of its disk. |
| `--disk <folder>` | Another disk of the machine, for software that came on several disks. Can be given more than once. |
| `--scale <1-4>` | How large the screen is shown. `1` shows the 640 × 400 picture at its own size. |
| `--print` | Ask the program to print the documents that follow instead of opening them. |

Documents to open follow the program's path. A program gets them only when it starts: if it runs already, `open` gives it
no more. Not every program looks at them; if yours doesn't, use its Open command. `--` ends the options, for a path that
begins with `--`.

## Using a program

- **The screen.** A program has one window of your desktop that is its whole screen, with the program's menu bar along the
  top.
- **Keyboard.** The Apple (Command) key is the Super key of your keyboard, and Option is Alt.
- **Joystick.** A game controller or joystick connected to your computer is the joystick of the IIgs: the left stick or the
  directional pad and two buttons, and on a game pad the right stick and a third button as paddles 2 and 3. The keys work
  too, with or without one: the arrow keys move the joystick, and Command and Option are its buttons. A controller that is
  held to a side wins over the arrow keys. While a program reads the joystick, the space bar is the first button as well,
  because many desktops take Super with an arrow key for themselves.
- **Opening and saving files.** A program that asks for a file shows Darling's own file dialog. The prompt of the
  program isn't shown in it yet. When you choose a file outside of the program's disks, its folder becomes another disk of
  the program, and the program can write there.
- **Clipboard.** Text that you copy in a program can be pasted in other programs of Darling, and the other way round.
- **Quitting.** Use the program's own Quit command. When you close the window, Darling asks whether to end the program.
  Unsaved work is lost then.

## Troubleshooting

When a program cannot go on, an alert says why, with details you can copy into a report. The usual reasons:

- *It made a call that Darling doesn't have*: the call is named. This is a gap in Darling and worth reporting.
- *It called a routine in the Apple IIgs ROM*, *it tried to leave GS/OS*, or *it was made for an older Apple II system*:
  the program is of a kind that Darling does not run (see [What runs](#what-runs)).
- *It gave no reason*: the program ended by itself. If Darling had to refuse a request before that, the alert names it.

A picture or level that is broken in one place only can also be a damaged disk image; try another copy.

To report how a program runs, add it to the [Application Database (AppDB)](https://appdb.darlinghq.org/). To report a
bug, open an issue at [github.com/darlinghq/darling](https://github.com/darlinghq/darling/issues) with the text of the
alert and the version of Darling.
