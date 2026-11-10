# Glossary

The technical words used in this wiki, in plain words, in alphabetical order.

### Activation and dongle

**Activation** is a check an app makes, often online, that it is licensed on this PC. A **dongle** is a small piece of hardware some apps need plugged in instead. WinAppMigrator never gets around either, and never imitates a dongle.

### Administrator rights

Permission to change the whole PC, not just your own files. Both WinAppMigrator and the installers it builds always run with these rights. Running with them is also called running **elevated**.

### App Paths

A list in the registry that tells Windows where a program is, so it can be started by name, for example from the Run box.

### AppData

A hidden folder in each person's profile, `C:\Users\You\AppData`, where apps keep their settings and data. It has three parts: Roaming, Local, and LocalLow.

### Architecture

The kind of processor a program is built for. **x64** is the usual 64-bit kind on most PCs, **x86** is the older 32-bit kind, and **Arm64** is the kind in Arm PCs. See also [emulation](#emulation).

### Attestation

A signed record, kept by GitHub, that says a file was built by a particular repository's workflow. `gh attestation verify` checks it.

### Authenticode

Microsoft's way of [signing](#signature) program files. PowerShell's `Get-AuthenticodeSignature` reads such a signature.

### Azure Artifact Signing

Microsoft's signing service in its Azure cloud. The release workflow uses it to sign the app with a certificate tied to the maintainer's verified identity. A **certificate profile** is the set of certificate details it signs with.

### Base64

A way of writing any data as plain letters, digits, and the signs `+`, `/`, and `=`. The [last look](#last-look) does not decode it.

### BitLocker

Windows' way of encrypting a whole drive. A drive or [disk image](#disk-image) locked with it cannot be read until it is unlocked.

### Cargo

Rust's build tool. `cargo build` builds the code, and `cargo test` runs the tests.

### Certificate

A digital document that lets Windows trust something, such as a website or a signature. Windows keeps trusted certificates in **trust stores**. WinAppMigrator names the ones an app relies on, and never installs one.

### Certificate profile

See [Azure Artifact Signing](#azure-artifact-signing).

### Certificate table

The part at the end of a signed program file where its [signature](#signature) is kept. Windows does not count it in what the signature covers, which is why the [installer stub](#installer-stub) is never signed.

### Checksum

Another word for a [hash](#hash) used to check a download. A program's headers also have a **checksum** field, a simpler number worked out from the file.

### CI

Continuous integration: tests that run by themselves on every change to the code. Here, they run on GitHub's own machines. See [CI jobs](CI-Jobs).

### Clippy

Rust's tool that checks code for common mistakes and style problems.

### COM class

A piece of a program that other programs can ask Windows to start, by an id. For example, a shell extension is a COM class that File Explorer starts. COM stands for Component Object Model.

### Connected drive

A drive taken out of another PC and connected to this one, for example with a USB adapter. From the next release, a [disk image](#disk-image) of one can be read the same way. See [Moving from a connected drive or a disk image](Moving-from-a-Connected-Drive).

### Crate

A Rust package: a library or a program. This project has four, and six from the next release.

### crates.io

The public site Rust packages are downloaded from.

### Credential

Something that proves who you are, such as a password, a token, or a private key. What looks like one, by its name or a few shapes of text, is never put in an installer. One kept under a name that does not say so, or inside an app's own files, is not recognised.

### CVE

A public id for a known security weakness, such as CVE-2013-3900.

### Data file

The second file of an installer for a very big app, ending in `.wamdata`. It holds the app's package, and must stay beside the installer's `.exe`. See [Big apps](Big-Apps).

### Default apps

The part of Windows Settings where you choose which app opens each kind of file or link.

### Direct3D 12

The part of Windows that draws graphics. WinAppMigrator's windows need it. Windows 10 and 11 normally have it, but an old graphics driver or a virtual machine may not.

### DirectX End-User Runtime

A Microsoft [runtime](#runtime) from June 2010, with files such as `d3dx9_43.dll` and `xinput1_3.dll`, that many games and other apps of the Windows XP and Windows 7 era need. No Windows comes with it. From the next release, an installer installs it for an app that needs it, which takes internet. See [Runtimes](Runtimes#the-directx-end-user-runtime).

### Disk image

A copy of a whole drive, saved as a file. Windows can open, or **attach**, a [VHD](#vhd) or VHDX as if it were a drive. It cannot attach a VMware `.vmdk` or a VirtualBox `.vdi`. Sysinternals Disk2vhd makes one of a PC that still runs. From the next release, the app reads a `.vhd` or `.vhdx` with **Disk image…**. See [Pick a disk image](Moving-from-a-Connected-Drive#pick-a-disk-image).

### DISM

A Windows tool that turns [Windows features](#windows-feature) on and off, among other things.

### DLL

A library file, ending in `.dll`, that programs load to use the code in it. Many apps ship their own, and rely on Windows' and runtimes' DLLs too.

### DPAPI

Windows' own way of locking a person's secrets so only they, on that PC, can read them. A registry value locked this way is left out of an installer. Data locked this way inside an app's own files is not recognised.

### Driver

A small program that runs inside Windows itself, usually to work a piece of hardware.

### egui

The library the windows are drawn with. `egui_kittest` drives its screens in tests, with no window.

### Elevated

Running with [administrator rights](#administrator-rights).

### Emulation

Running a program built for one kind of processor on another. Windows on Arm runs x64 programs this way. Most work, some do not.

### Environment variable

A named setting that Windows passes to every program, such as `TEMP`, the folder for temporary files. See also [Path variable](#path-variable).

### Event log source

A name an app writes messages to Windows' event logs under, so they can be read in Event Viewer.

### Exit code

A number a program hands back when it ends, so that a script can tell whether it worked. 0 means it did.

### FAT32 and exFAT

Two ways of formatting a drive, common on USB sticks. Neither keeps file permissions. FAT32 cannot hold a file of 4 GiB or more.

### File type

What Windows knows about files with a certain ending, such as `.txt`: which app opens them, and with what icon.

### Firewall rule

A rule in Windows Firewall that lets a program's network connections in or out, or blocks them.

### Footer

A short block at the very end of an installer's file that holds its package's size and hash, so the [installer stub](#installer-stub) can find the package and check it. A [loader](#loader)'s footer holds the [data file](#data-file)'s hash instead.

### GiB and MiB

Units of size. A MiB is 1,024 × 1,024 bytes. A GiB is 1,024 MiB. Windows Explorer calls them MB and GB, and so do WinAppMigrator's screens.

### GUID

A long id, written in braces like `{0A1B2C3D-…}`, that Windows and apps use to name things such as COM classes and installed products. Each is meant to be unique.

### Hash

A short fingerprint of a file, worked out from every byte in it. If even one byte changes, the hash changes. WinAppMigrator uses the SHA-256 kind to check that files arrive unchanged.

### Headless

Running with no window. The project's UI tests drive the real screens headless, and an installer run from a command line installs headless.

### Hidden entry

An entry in Windows' list of installed apps that Settings does not show, because it is part of another app. WinAppMigrator can offer one as a [near match](#near-match).

### Hive

One of the files the [registry](#registry) is stored in. Each account has two of its own, `NTUSER.DAT` and `UsrClass.dat`, and the PC has others, such as `SOFTWARE` and `SYSTEM`.

### HKLM and HKCU

The two main parts of the [registry](#registry). `HKLM`, short for HKEY_LOCAL_MACHINE, holds settings for the whole PC. `HKCU`, short for HKEY_CURRENT_USER, holds the settings of the account a program runs as. When another administrator approves the UAC prompt, that is not the person signed in, so WinAppMigrator reads the signed-in person's own part of the registry instead.

### Inno Setup

A free tool many apps use to make their setup. It keeps a log of what it installed, `unins000.dat`, which WinAppMigrator reads.

### Install location

The folder an app is installed into, such as `C:\Program Files\Fabrikam Data Sync`.

### Install record

What an app's setup leaves behind that says what it installed, such as [MSI](#msi)'s database or [Inno Setup](#inno-setup)'s log.

### Installer stub

The program at the front of every installer WinAppMigrator builds. It reads the package that follows it, and installs it. It is never signed. See [Privacy and security](Privacy-and-Security#why-the-installer-stub-is-never-signed).

### Journal

The record an install keeps, in a folder only administrators can open, of each change it makes and what that change replaced. Undoing an install works from it.

### Last look

The search a build makes, with the **User data** option off, through what the installer says about the app, for the builder's account name, profile folder, PC name, and [SID](#sid). It warns, and changes nothing. See [Building an installer](Building-an-Installer#the-last-look).

### License data

What an app keeps to show it is licensed, such as a license file, a key in the registry, or a store a licensing system keeps.

### Link

A folder or file that only points to another place. Windows has several kinds, such as junctions and symbolic links. WinAppMigrator does not follow a link inside an app's folders, or any link on a connected drive, and will not install through one.

### Link protocol

What Windows knows about links that start with a certain name, such as `mailto:` or `http:`: which app opens them. The installer calls them **Link type**.

### Link-time optimization

A way of building in which the linker optimizes the whole program at once. The project's release builds use it, which makes them slower to build and faster to run.

### Lint

A check for code that is probably a mistake or hard to read. [Clippy](#clippy) is Rust's linter.

### Loader

The small `.exe` of a two-file installer. It is the [installer stub](#installer-stub), with a short note at its end that holds the [data file](#data-file)'s hash.

### LocalService and LocalSystem

Built-in Windows accounts a [service](#service) can run as. LocalService has few rights. LocalSystem has full control of the PC, which is why a service running as it is marked amber in the installer.

### Log

A text file a program writes about what it did, for when something goes wrong. WinAppMigrator's are in `%ProgramData%\WinAppMigrator\logs`.

### Main program

The program file that is the app itself, such as `Fabrikam.exe`, as opposed to its helpers, updaters, and uninstallers.

### Manifest

The list inside an installer's package that says what the package holds: every file with its hash, every setting, and what the app needs. Separately, an **elevation manifest** is a note built into a program that tells Windows to ask for administrator rights when it starts. Both of this project's programs carry one that demands them.

### MSI

Windows Installer, Microsoft's own way of installing apps. It keeps a database of what each app installed, which WinAppMigrator reads.

### MSVC

Microsoft's C and C++ compiler and linker, from the Visual Studio build tools. Rust uses its linker on Windows.

### Near match

A folder, or a hidden part of an app, that is probably the app's but is not named exactly for it. It is offered under **Might also be part of it**, and goes in only if you tick it.

### .NET and .NET Framework

Two families of Microsoft [runtimes](#runtime) that many apps are written for. .NET Framework 3.5 and 4 are the older family. .NET, numbered 5 and up, is the newer one. See [Runtimes](Runtimes).

### Network share

A folder on another computer, reached over the network, with a path such as `\\server\folder`. WinAppMigrator does not read from or install to one. From the next release, it can save [WinAppMigrator Client](#winappmigrator-client) to one, for the old PC to run it from there.

### NSIS

A free tool some apps use to make their setup. It only sometimes keeps a list of what it installed.

### NTFS

The usual way Windows formats its drives. Unlike [FAT32 and exFAT](#fat32-and-exfat), it keeps file permissions.

### ODBC

A standard way for programs to reach databases. An **ODBC driver** knows how to talk to one kind of database. An **ODBC data source** is a saved connection to one database.

### OIDC

A way for one service to prove to another who it is with a short-lived token, instead of a stored password. The release workflow uses it to sign in to Azure.

### OneDrive

Microsoft's cloud storage, built into Windows. It can keep a file online only, with just a placeholder on the PC. WinAppMigrator lists such a file, and does not copy it.

### Package

What an installer carries: the app's files, settings, and runtimes, with a [manifest](#manifest), in one compressed file.

### Pairing code

The six digits [WinAppMigrator Client](#winappmigrator-client) shows on the old PC, which you type into the app to pair the two PCs. The code itself is never sent over the network. After five wrong codes, the client makes a new one. See [Moving from a PC over the network](Moving-over-the-Network).

### Path variable

The [environment variable](#environment-variable) that lists the folders Windows looks in for a program you name by itself. An installer only ever adds the app's own folders to it.

### Per-user and per-machine

A **per-user** app was installed for one Windows account, usually in that account's folders. A **per-machine** app was installed for everyone on the PC, usually in `C:\Program Files`.

### Port

A numbered door a program listens at for other PCs on the network. A [firewall rule](#firewall-rule) can let a port through, or block it. [WinAppMigrator Client](#winappmigrator-client) uses two: TCP 47732, where the app connects to it, and UDP 47731, where the app asks who is there.

### PowerShell

Windows' command line and scripting language.

### Preview

Working out exactly what an install would do, without doing any of it. **Preview changes** in the installer, or the installer without `--apply`.

### Profile

A Windows account's own folder, such as `C:\Users\You`, holding its Documents, Desktop, AppData, and settings.

### Program Files

The folders, usually `C:\Program Files` and, for 32-bit programs, `C:\Program Files (x86)`, where apps are installed for everyone. Only administrators can change them.

### ProgramData

A folder, usually `C:\ProgramData`, where apps keep data shared by everyone on the PC.

### Public Documents

A Documents folder shared by everyone on the PC, usually `C:\Users\Public\Documents`.

### Registry

Windows' central store of settings, for Windows itself and for apps. It is organized like folders, called **keys**, holding named **values**.

### Rollback

Putting back what an install changed, when it fails or is cancelled. It goes through the [journal](#journal) in reverse.

### Run value

A registry value that tells Windows to start a program when someone signs in. One kind of [startup item](#startup-item).

### Runner

One of GitHub's machines that runs a [CI](#ci) job. It is thrown away afterward.

### Runtime

Shared software that apps rely on, installed separately from them, such as Microsoft's [Visual C++ runtime](#visual-c-runtime) or [.NET](#net-and-net-framework). WinAppMigrator can install Microsoft's. Others it finds, such as Java or Python, it only names. See [Runtimes](Runtimes).

### rustfmt

Rust's tool that formats code the same way everywhere.

### Saved Games

A folder in each profile, such as `C:\Users\You\Saved Games`, where some games keep their saves.

### Scan

WinAppMigrator looking at one app to find everything that belongs to it. The screen calls it "looking at" the app.

### Scheduled task

A job Windows' Task Scheduler runs by itself, at a set time or when something happens, such as signing in.

### Self-extracting installer

A program that carries its own package inside it, and unpacks and installs it when run. Every installer WinAppMigrator builds is one, except one past 4 GiB, whose package is in a [data file](#data-file) beside it.

### Service

A program Windows runs in the background, often from the moment the PC starts, whether or not anyone is signed in.

### Settings entry

An app's line in Settings, under Installed apps, from which it can be uninstalled.

### Shell extension

Code an app adds to File Explorer, for example to put its own items on the right-click menu or icons on files.

### Shortcut

A small file that opens a program, such as an icon on the Desktop or in the Start menu.

### SID

A security identifier: the id Windows gives each account, such as `S-1-5-21-…`. It is unique to that account on that PC.

### Signature

A digital seal on a program file that says who made it, and that it has not changed since. Windows shows the signer as the publisher at the [UAC prompt](#uac-prompt). A file with no signature shows "Unknown publisher".

### SmartScreen

A Windows safety check that can warn about a downloaded program it has not seen often.

### Snapshot

A copy of a whole drive as it was at one moment, which Windows keeps, and calls a **shadow copy**. Reading from it, nothing is locked or changing. From the next release, [WinAppMigrator Client](#winappmigrator-client) takes one of the old PC's Windows drive when it starts, and removes it when it stops.

### Software renderer

Drawing a window's graphics with the processor instead of a graphics card. GitHub's test machines have no graphics card, so their windows are drawn this way.

### Staging folder

A private, temporary folder where a build keeps its working files, or where an installer unpacks its package. It is removed when done.

### Startup item

Something set to run by itself when someone signs in, such as a Run value in the registry or a shortcut in the Startup folder. The screens call these **Starts automatically**.

### Static C runtime

Building a program with the C runtime's code inside it, rather than loading `VCRUNTIME140.dll`. Both of this project's programs are built this way, so they start on a PC without the Visual C++ runtime, and no copy of that DLL planted beside them is ever loaded.

### Tag

A name given to one version of the code in git, such as `v0.5.0`. Pushing a `v` tag starts a release.

### Test harness

The small program Rust's test tool builds around a crate's tests to run them.

### Timestamp

A countersignature from a trusted time server, added when a file is signed. It shows the [signature](#signature) was made while its certificate was valid, so the signature still holds after the certificate expires.

### Trust store

See [certificate](#certificate).

### TTK condition

A kind of condition a Windows Firewall rule can carry. WinAppMigrator never moves a rule that has one, because on another PC it could let in more than intended.

### UAC prompt

The window Windows shows when a program asks for [administrator rights](#administrator-rights), asking whether to allow it. UAC stands for User Account Control.

### Uninstall string

The command an [entry in Settings](#settings-entry) runs to uninstall an app. `UninstallString` opens a window, and `QuietUninstallString` runs with none. For an app installed by WinAppMigrator, both run its [uninstaller](#uninstaller).

### Uninstaller

The program that takes an app back off a PC. For an app installed by WinAppMigrator, it is a copy of the [installer stub](#installer-stub), kept in a folder only administrators can change.

### User data

What an app keeps for one person: its settings and history in the registry, and its folders in AppData, Documents, and Saved Games. With the **User data** option, the app's folders in ProgramData and Public Documents come too, and, from the next release, what Windows kept for the app in that person's [VirtualStore](#virtualstore).

### VHD

Virtual hard disk: a file that Windows can open as if it were a drive. It ends in `.vhd`, or `.vhdx` for the newer kind, VHDX. Hyper-V keeps its virtual machines' disks as these. See [disk image](#disk-image).

### VirtualStore

Where Windows Vista and later keep, in an account's own profile, what an older 32-bit app believed it wrote to its folder under `Program Files`, or to the PC's part of the registry, where only administrators may write. Files go in the account's `AppData\Local\VirtualStore`, and registry values in its own part of the registry, under `Software\Classes\VirtualStore`. Windows gives them back when the app reads, so the app never knows. Apps made for Windows XP often keep their settings there. From the next release, **User data** brings them, and puts them in the app's own folder and registry key. See [Apps from Windows 7, Vista, 8, or 8.1](Moving-from-a-Connected-Drive#apps-from-windows-7-vista-8-or-81).

### Visual C++ runtime

A Microsoft [runtime](#runtime) that apps written in C or C++ need. There are several versions, from 2005 to the 2015 and later family, which shares one runtime.

### WCAG

The Web Content Accessibility Guidelines. Their AA level sets how much contrast text needs to be easy to read.

### WinAppMigrator Client

A small program, `WinAppMigrator Client.exe`, coming in the next release, that you run on an old PC with Windows 7 or later, so the app on another PC can read it over the network. It captures nothing and builds nothing: it takes a [snapshot](#snapshot) of the Windows drive, and lets the PC that typed its [pairing code](#pairing-code) read from it, encrypted. The app carries it, and saves it for you. It is not [signed](#signature). See [Moving from a PC over the network](Moving-over-the-Network).

### Windows feature

A part of Windows that is there but turned off until needed, such as .NET Framework 3.5. Turning it on can need internet.

### winget

Windows' own tool for installing apps from the internet, also called the Windows Package Manager.

### Workflow

A set of automated jobs that GitHub runs, described in a file under `.github/workflows`.

### Workspace

A set of Rust [crates](#crate) built together, sharing one `Cargo.lock` and one set of settings. This project's workspace has four crates.

### WOW6432Node

The part of the registry where 64-bit Windows keeps 32-bit programs' machine-wide settings, `HKLM\Software\WOW6432Node`. Their files go in `Program Files (x86)`. A 32-bit Windows has neither: a 32-bit app's settings are in `HKLM\Software` itself. From the next release, an app from 32-bit Windows is laid out the 64-bit way for the new PC.

### x64, x86, Arm64

See [architecture](#architecture).

### Zip

A common format for compressed files. An installer's package is a zip, and each release is also offered as a zip.
