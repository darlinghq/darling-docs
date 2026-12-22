# Known non-functional software

> **Note:** The main source of application compatibility information (what works and what does not) is the [Application Database (AppDB)](https://appdb.darlinghq.org/). The list below is only a small, manually maintained subset.

The following software has been tested and is known not to work with Darling:

- XQuartz 2.8.1:
  - Hangs, and causes client applications to hang when they try to use it.
- Macports (though Homebrew does work).
- Python 3.10 (From https://www.python.org) (darlingserver regression).

Support for GUI applications is experimental, and many of them don't work. The following were tested in 2022 and didn't work at that time. Darling has changed a lot since then, so check the AppDB for newer results:

- GUI toolkits:
  - Anything using the Python Tk/Tkinter toolkits.
  - Anything using the WxPython and WxWidgets toolkits.
  - Anything using the Xamarin/MAUI toolkits.
  - Mac Catalyst applications.
- GUI applications:
  - The Xcode GUI.
  - Logic.
  - Final Cut Pro.
  - Any Adobe Suite applications.
