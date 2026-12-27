# Cortland

An Apple IIgs emulator for Windows, named after Apple's own code name for the IIgs. It was built from scratch, from hardware documentation and tests, and uses no code from existing emulators.

It was primarily made to help isolate sound issues while converting the Roland MT-32 music of Sierra games for the IIgs.

**It is very much a work in progress.** Things will be missing, wrong or change from one version to the next.

![The Cortland window with its menus and toolbar, and the GS/OS Finder](images/gsos.png)

## Download

Get the newest `cortland.exe` from the [Releases page](https://github.com/virtualwebber/Cortland-Emulator/releases). There is nothing to install: it is one file, for 64-bit Windows 10 or 11
on an Intel or AMD PC. Put it in a folder of its own, as it keeps its settings beside it.

**Updates:** Cortland looks for a new version when it starts, and offers to put it in and restart. It only takes a file that is signed by Andrew Webber and matches the
release's `manifest.json`. You can switch the check off, or do it by hand, in the Help menu.

To check a download yourself, compare the SHA-256 on the Releases page (`cortland.exe.sha256`) with what PowerShell says: `Get-FileHash cortland.exe`

## Starting it

1. Start `cortland.exe`. It is signed by Andrew Webber. If Windows still warns that it doesn't know the program, check that name under "More info", then choose "Run anyway".
2. Choose a disk in the File menu.

**Use a copy of your disk images:** what the IIgs saves is written into the image file.

## What works

- ProDOS 16 and GS/OS, from a hard-disk image or floppy disks; DOS 3.3 from a floppy disk
- Hard disks: `.po`, `.2mg`, `.hdv`, up to two
- Floppy disks: `.po`, `.2mg`, `.dsk`, `.do`, and `.woz` for reading only; two 3.5-inch and two 5.25-inch drives
- A folder of the PC as a disk of the IIgs ("PC folder" in the File menu). What the IIgs saves there is saved in the folder too
- The IIgs's super hi-res picture and the Apple II's text and graphics modes
- Sound that tries to accurately copy a real IIgs, with the clicks a real one makes, if you like; in mono or stereo
- Keyboard and mouse
- Accelerators: a perfect one at a speed you choose, a ZipGS or a TransWarp GS
- Up to 8 MB of memory
- A toolbar that shows the memory, speed, sound and floppy drives; the menus change them, and Cortland remembers what you chose
- Full screen, or a window of several sizes

**Not there yet:** the serial ports (printers, modems, networks) and joysticks.

## Screenshots

| | |
| --- | --- |
| ![The GS/OS Finder with a window of files and folders](images/finder.png)<br>The GS/OS Finder, with a folder of the PC open as a disk | ![The list of settings: Display, Sound, System Speed and more](images/control-panel.png)<br>The IIgs's own Control Panel |
| ![The title screen of Space Quest III in the Cortland window](images/window.png)<br>Space Quest III | ![A robot at the controls of a spaceship](images/space-quest-3.png)<br>Space Quest III |
| ![A king and his family in the throne room](images/kings-quest-4.png)<br>King's Quest IV | ![A curved surface drawn in white lines, with text under it](images/hi-res.png)<br>Hi-res graphics from a BASIC program |

## Keys

| Key | |
| --- | --- |
| Click in the window / F12 | Use the mouse in the IIgs / let it go |
| Left Alt, right Alt | Command (Open-Apple), Option |
| F10 | The Control Panel menu |
| F11 | Full screen |
| Menu key | Opens the menus |
| Ctrl + F12 | Control-Reset |

Apple and Apple IIgs are trademarks of Apple Inc. Cortland has no connection with Apple.
