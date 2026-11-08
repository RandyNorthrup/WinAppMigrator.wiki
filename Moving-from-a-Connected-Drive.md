# Moving from a connected drive

If the old PC will not start, you can still build an installer from an app on its drive. Take the drive out, connect it to a working PC, and point the app at it. This page explains how, and what the app does and does not touch on that drive.

## Before you start

- **If the drive is failing, make a copy of it first.** Reading a failing drive can finish it off. Copy the whole drive to a [disk image](Glossary#disk-image) on a healthy drive, connect or mount that image so it has a drive letter, and use the image instead of the drive.
- **Connect it to a PC you can afford to lose,** if you do not know who has had that drive. Windows itself reads the drive's registry files when the app loads them, and a drive made on purpose to attack Windows could do so without any fault in this project.
- **Run the app on the working PC.** It needs administrator rights, which it asks for when it starts.

## Pick the drive

1. Connect the drive. Note the letter Windows gives it, such as `E:`.
2. In the app, under **Scan source**, click **Connected drive…**.
3. A folder picker opens, titled "Select the connected drive's root (e.g. E:\)". Pick the top of the drive, such as `E:\`, not a folder on it.
4. The app checks that the drive has a `Windows` folder and a `Users` folder, which a drive with Windows on it has. If it does not, it says the drive "does not look like a Windows system drive (no \Windows and \Users). Pick the root of the drive from the other PC."
5. The list now shows the apps installed on that drive's Windows. The drive's letter shows beside the buttons, with **Change…** to pick another. **This PC** goes back to the apps on the working PC.

From here, everything works as in [Building an installer](Building-an-Installer).

## Whose data

If you turn on **User data**, the app reads one account's data from the drive. It starts at whoever last signed in to that Windows, or the only account that has data for the app. If more than one account has data, **Whose data** lets you choose.

## What the installer says about where the app was

Paths on the drive are read as the old PC called them. So if an app was in `C:\Program Files\Fabrikam Data Sync` on the old PC, and the drive is `E:` here, the installer still offers `C:\Program Files\Fabrikam Data Sync` as the install location on the new PC, not `E:\...`.

## What the app does not touch

- **It does not write to the drive.** To read the drive's registry, the app copies the registry files, which Windows calls [hives](Glossary#hive), into a folder only administrators can open, `%ProgramData%\WinAppMigrator\hives`, and reads the copies. Loading a hive where it is could write to it, which is why it uses copies. The copies are removed afterward, or, if another program is holding them, the next time the app starts. If the app is stopped part-way, it removes what is left the next time it starts.
- **Windows itself may still write a little.** Like any drive Windows mounts, it can update when files were last opened, and its own records of the drive.
- **It never follows anything off the drive.** A setting on the drive that names another drive letter, a network path, or a path that starts in the wrong place could lead to the working PC's own files, or to the network. None of those are followed. The build lists what it did not follow.
- **It never follows a [link](Glossary#link) on the drive.** A link on another PC's drive would lead to the working PC's files once connected here.

The app runs with administrator rights and reads a drive it has no reason to trust, so these rules matter. The full detail is in [SECURITY.md](https://github.com/RandyNorthrup/WinAppMigrator/blob/main/SECURITY.md#a-drive-from-another-pc).

## What stays behind

- **What was on another drive of the old PC.** Only what is on the connected drive can be read. An app or its data kept on the old PC's `D:` drive, for example, stays behind, and the build says so.
- **What was reached through a link.** It stays behind, for the reason above.
- **The apps' state as the old PC last saw it.** The app cannot ask the old PC's Windows anything, so whether a runtime was installed there, for example, is unknown.
- **Some shortcuts.** A shortcut that an MSI setup made in a special form, with no file path in it, cannot be read without the old Windows' help. It is counted, and left out.
- **Variables only the old PC knew.** A setting that uses a variable, such as `%Fabrikam_Home%`, is read as that PC would read it only for the folders every Windows has. Others match nothing.

## What a build cannot check

A build can read what is on a connected drive, but cannot check that the drive is what it says it is. Build only from a drive you have reason to trust, and read what the screen lists before you build.

## What has been tested

This path is tested on GitHub's machines with a virtual drive ([VHD](Glossary#vhd)) built on the test machine and made to look like another PC's, including some made hostile on purpose. A real drive from another PC has not been tested there. See [Requirements and testing](Requirements-and-Testing).
