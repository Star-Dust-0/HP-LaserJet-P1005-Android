<div align="center">

<img src="app/src/main/res/mipmap-xxxhdpi/ic_launcher.png" alt="HP LaserJet P1005 app icon" width="96" height="96">

# HP LaserJet P1005 for Android

**Print documents and photos straight to an HP LaserJet P1005 over USB OTG.**

![Platform](https://img.shields.io/badge/platform-Android%206.0%2B-green)
![Version](https://img.shields.io/badge/version-1.3-orange)

[Download](https://github.com/Star-Dust-0/HP-LaserJet-P1005-Android/releases/latest) · [Features](#features) · [Install](#download-and-install) · [العربية](README.ar.md)

</div>

An Android app that prints documents and photos straight to an HP LaserJet P1005 over USB OTG, with no computer and no network. The app prepares the printer by itself as soon as it is connected, and it appears in the Android system print dialog, so you can print from any app.

## Features

| Feature | What it does |
| --- | --- |
| **Print documents** | Print PDF files directly on the printer. |
| **Print photos** | Convert photos and print them in black and white. |
| **Receive from other apps** | Accept files from any app through the Share menu. |
| **Print queue** | Follow running and waiting jobs, plus a print history. |
| **Print options** | Copies, page range, paper size, page layout, quality and manual two-sided printing. |
| **Automatic setup** | The app prepares the printer as soon as it is connected, with a clear do-not-unplug message, and loads the printer software when needed. A manual setup wizard and test page stay available. |
| **Print from any app** | The printer appears in the Android system print dialog, and the app prepares the printer automatically first. |
| **Printer maintenance** | Check the firmware version (FWVER) and load it when needed. |
| **Diagnostics log** | A USB and print log for troubleshooting. |
| **Arabic interface** | A full Arabic UI in One UI style, dark and light, for phone and tablet. |

## Download and install

The current version is **1.3** (versionCode 219). Get the APK from the [releases page](https://github.com/Star-Dust-0/HP-LaserJet-P1005-Android/releases/latest):

1. Download the APK.
2. Open it on the device.
3. Allow installing from that source when Android asks.
4. Turn the printer on, connect it over USB OTG, and open the app.

## Requirements

- An Android device with USB OTG support, and an OTG cable or adapter.
- An HP LaserJet P1005 connected directly to the device.
- Android 6.0 or newer.

## How to print

1. Turn the printer on and connect it to the device over USB OTG.
2. Open the app and connect the printer. The app checks and loads the printer software automatically and tells you when the printer is ready.
3. Choose **Print document** or **Print photos**, or share a file to the app from anywhere.
4. Set the print options, then tap **Print**.

The P1005 loses its firmware every time it loses power. The app reloads it automatically when the printer connects, so keep the printer plugged in for a moment after switching it on, and do not reload it by hand without a reason.

## Known limits

- Only the HP LaserJet P1005 is supported, in monochrome only.
- Printing works over wired USB OTG only. There is no network or wireless printing.
- Two-sided printing is manual: flip the paper and feed it again.

## Project structure

```
HP-LaserJet-P1005-Android/
├── app/src/main/            the app code and resources
│   └── res/mipmap-xxxhdpi/  the launcher icon used by this README
├── app/build.gradle         SDK levels and the version
├── build.gradle             root build file
└── settings.gradle          module list
```

## Branches and releases

`main` is the only branch, and every change lands on it. Releases are cut from `main` as signed APKs published on the [releases page](https://github.com/Star-Dust-0/HP-LaserJet-P1005-Android/releases), and the notes for each one live in `RELEASE_NOTES.md`, not in this file.

## Protocol and license

The printer uses the proprietary XQX protocol, so plain text or raw images cannot be sent directly. The app converts pages internally with the `foo2xqx` generator from the OpenPrinting project; check its source licence notices before redistributing any part of it: [OpenPrinting/foo2zjs](https://github.com/OpenPrinting/foo2zjs).

<div align="center">

**brought to you by [Instinct](https://instinct.com)**

</div>
