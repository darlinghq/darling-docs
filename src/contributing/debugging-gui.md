# Debugging GUI applications

`darling-uidebug` is an opt-in inspector for AppKit applications running in Darling. It helps
with problems like "the window opens with the right title but its content is blank", "I cannot
find the button", "what ran when I clicked it" and "why did the application freeze or crash".

It uses only public AppKit, Foundation, QuartzCore and CoreGraphics APIs, works for any
application and does nothing unless it is switched on. It is built with the `gui` component.
The complete command and variable reference is the
[README of the tool](https://github.com/darlinghq/darling/blob/master/src/tools/darling-uidebug/README.md).

## Starting an application with the inspector

From a [Darling shell](../darling-shell.md):

```bash
darling shell darling-uidebug run /Applications/Some.app/Contents/MacOS/Some
```

`run` sets `DARLING_UIDEBUG=1`, adds `libdarlinguidebug.dylib` to `DYLD_INSERT_LIBRARIES` and
starts the program. It prints the path of the control socket the commands talk to. Commands are
sent from another terminal:

```bash
darling shell darling-uidebug list                  # instrumented processes
darling shell darling-uidebug tree Some             # <command> <pid|name-prefix> [arguments]
```

Coordinates are screen coordinates with the origin at the bottom left of the primary screen.

## What to use for what

| Question | Command |
|----------|---------|
| Which windows and views exist, and where are they? | `tree [--json]`, `layers` (`tree` also prints the value and range of sliders, steppers and progress indicators, row and column counts of tables, tab labels, split panes, stack spacing and the title of an NSBox) |
| Which controls and boxes are hidden, transparent, empty or covered, and why? | `buttons --hidden` |
| What would a click at this point reach? | `hit <x> <y>` |
| Can I try the click from the command line? | `click <x> <y>`, `click <viewid>`, `perform <viewid>`, `sendaction <viewid>` |
| Where are the hidden buttons, text fields, text and images? | `highlight on [kind...]` (tints and outlines views by kind: button, text, label, image, scroll, box, popup, segmented, slider, stepper, progress, table, container; `highlight off` removes it) |
| How do I pick one view like the element picker of a browser's developer tools? | `highlight at <x> <y>` (the view under a screen point, with its enclosing views outlined faintly), `highlight class <ClassName> [--subclasses]`, `highlight view <viewid>` |
| Is a blank window blank because nothing is drawn, or because the picture does not reach the screen? | `snap <window> <file.png>` renders the views and asks the compositor for the same window, then compares them |
| What ran when I pressed the button? | `trace on 2`, `trace follow`, `trace objc <Class>` |
| Does a window ever get drawn? | `trace counts`, `trace watchdraw <Class>` |
| What happened when it crashed or froze? | `crashlog on`, `crashlog watchdog <seconds>`; logs are written to `/tmp/darling-uidebug-logs` |

Crash, exception and freeze logging, and tracing, are off by default. Enable them with
`darling-uidebug run --trace 2 --crashlog --watchdog 10 <program>` or the matching
`DARLING_UIDEBUG_*` environment variables.

## A blank window

1. `darling-uidebug tree <app>` and `darling-uidebug buttons <app> --hidden` show whether the
   controls exist and are visible.
2. `darling-uidebug highlight <app> on` shows where the views are on the screen.
3. `darling-uidebug snap <app> 0 /tmp/w0.png` tells which half of the pipeline is empty. If the
   views draw but the compositor image is blank, the content is lost between drawing and the
   screen. If both are blank, nothing is drawn: use `trace counts` to see whether the window is
   ever asked to display.

## Trying it

A small test program with visible, hidden and transparent controls is built with
`ninja darling-uidebug-testapp`:

```bash
darling shell darling-uidebug run /path/to/darling-uidebug-testapp &
darling shell darling-uidebug buttons testapp --hidden
```

For lower-level debugging of native code, see [Debugging](debugging.md).
