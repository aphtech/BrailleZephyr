# BrailleZephyr User Guide

BrailleZephyr is a braille editor developed by the American Printing House
for the Blind.  It shows a braille view and an ASCII view of your document
side by side and keeps them in sync as you type.

## Getting the program

Pre-built distributions are produced by the CI workflow for every run and
are attached to the workflow run as artifacts:

| Distribution | Where | Launch with |
|---|---|---|
| Linux installer (deb/rpm) | `BrailleZephyr-linux` artifact or `./gradlew jpackage` | `braillezephyr`, or the GNOME application menu |
| Linux AppImage | `BrailleZephyr-appimage` artifact or `./gradlew appImage` | `./BrailleZephyr-x86_64.AppImage` |
| Windows installer | `BrailleZephyr-windows` artifact or `./gradlew jpackage` | Start menu shortcut |
| macOS app image | `BrailleZephyr-macosx` artifact or `./gradlew jpackage` | `BrailleZephyr.app` |
| Self-contained jars (all platforms) | `BrailleZephyr-jars` artifact or `./gradlew allJars` | `java -jar BrailleZephyr-1.0-<platform>.jar` |

The self-contained jar for your platform can be built locally, for example:

```sh
./gradlew linux64Jar      # or linuxArm64Jar, win64Jar, winArm64Jar, macxJar, macArmJar
java -jar build/libs/BrailleZephyr-1.0-linux-x86_64.jar
```

Running from a jar requires a Java 25 (or newer) runtime on your machine;
the installers and AppImage bundle their own runtime and do not.

### Building the Windows installer locally

`./gradlew jpackage` on Windows requires the WiX Toolset.  With **WiX 7**
(and v6), wix.exe refuses to run until its Open Source Maintenance Fee
(OSMF) EULA is accepted, which otherwise fails jpackage with
`error WIX7015`.  Accept it once per user (free for individuals and
organizations under US$10,000 annual revenue):

```powershell
wix.exe eula accept wix7
.\gradlew.bat jpackage
```

Alternatively install [WiX 3.14](https://github.com/wixtoolset/wix3/releases),
which has no EULA gate.

### Building the AppImage locally

The `appImage` Gradle task requires `appimagetool` (from the AppImageKit
project) to be installed:

- Debian/Ubuntu: `sudo apt install appimagetool`
- Fedora: `sudo dnf install appimagetool`
- RHEL: from EPEL, or install it directly from the AppImageKit release
  (this also works without libfuse):

  ```sh
  curl -LO https://github.com/AppImage/AppImageKit/releases/download/continuous/appimagetool-x86_64.AppImage
  chmod +x appimagetool-x86_64.AppImage
  ./appimagetool-x86_64.AppImage --appimage-extract
  sudo mv squashfs-root /opt/appimagetool
  sudo ln -s /opt/appimagetool/AppRun /usr/local/bin/appimagetool
  ```

Then run `./gradlew appImage`.  If appimagetool is installed somewhere
else, pass its location with `-Dappimagetool=/path/to/AppRun`.

## Files

- **Braille Ready Format (`.brf`)** — plain braille text, opens and saves
- **BrailleZephyr (`.bzy`)** — the native format, preserves editor settings

Open with *File → Open* (or pass a file on the command line), save with
*File → Save*, and *File → Save As* to change the name or format.
Recently opened files are listed under *File → Open Recent*.

## Menus and shortcuts

On macOS the modifier key is ⌘ (Command) instead of Ctrl.

### File
- **New**
- **Open** — `Ctrl+O`
- **Open Recent**
- **Save** — `Ctrl+S`
- **Save As** — `Ctrl+Shift+O`
- **Quit** — `Ctrl+Q`
- **Load Line Margin Bell / Load Page Margin Bell / Load Line End Bell** —
  load custom bell sounds

### Edit
- **Cut** — `Ctrl+X`, **Copy** — `Ctrl+C`, **Paste** — `Ctrl+V`
- **Undo** — `Ctrl+Z`, **Redo** — `Ctrl+Shift+Z`

### View
- **Show/Hide Braille** — toggle the braille view
- **Show/Hide ASCII** — toggle the ASCII view
- **Braille Font / ASCII Font** — choose the font used for each view

### Format
- **Lines Per Page** — number of braille lines per page
- **Chars Per Line** — characters per braille line
- **Line Margin Bell / Page Margin Bell** — audible bell when the cursor
  crosses the line or page margin
- **Rewrap From Cursor** — `Ctrl+F` — rewrap the text from the cursor
  position

### Help
- **About** — version information
- **View Log** — open the application log

## Building from source

See the [README](../README.md) for build instructions (Gradle 9.9.4, Java 25).
