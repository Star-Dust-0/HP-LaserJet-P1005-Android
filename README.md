<div align="center">

<img src="app/src/main/res/mipmap-xxxhdpi/ic_launcher.png" alt="HP LaserJet P1005 app icon" width="192"/>

# HP LaserJet P1005 for Android

<p align="center"><a href="README.ar.md">العربية</a></p>

An Android app that prints documents and photos straight to an HP LaserJet P1005 over USB OTG. No computer and no network needed.

</div>

---

## Features

| Feature | Description |
| --- | --- |
| Print documents | Print PDF files directly on the printer |
| Print photos | Convert photos and print them in black and white |
| Receive from other apps | Accept files from any app through the Share menu |
| Print queue | Follow running and waiting jobs, plus a print history |
| Print options | Copies, page range, paper size, page layout, quality, and manual two-sided printing |
| Automatic setup | The app prepares the printer by itself as soon as it is connected, with a clear do-not-unplug message, and loads the printer software when needed. A manual setup wizard and test page stay available |
| Print from any app | The printer appears in the Android system print dialog; printing from any app prepares the printer automatically first when needed |
| Printer maintenance | Check the firmware version (FWVER) and load it when needed |
| Diagnostics log | USB and print log for troubleshooting |
| Arabic interface | Full Arabic UI in a One UI style, dark and light, for phone and tablet |

## Requirements

- An Android device with USB OTG support, and an OTG cable or adapter.
- An HP LaserJet P1005 connected directly to the device.

## How to use

1. Turn the printer on and connect it to the device over USB OTG.
2. Open the app and connect the printer. The app checks and loads the printer software automatically and tells you when the printer is ready. **Printer setup** is still there if you want a test page.
3. Choose **Print document** or **Print photos**, or share a file to the app from anywhere.
4. Set the print options, then tap **Print**.

> **Important:** the P1005 loses its firmware every time it loses power. The app reloads it automatically when the printer connects, so just keep the printer plugged in for a moment after switching it on. Do not reload it by hand without a reason.

## Known limits

- Only the HP LaserJet P1005 is supported, in monochrome only.
- Printing works over wired USB OTG only. There is no network or wireless printing.
- Two-sided printing is manual (flip the paper and feed it again).

## Protocol and licence

The printer uses the proprietary XQX protocol, so plain text or raw images cannot be sent directly. The app converts pages internally with the `foo2xqx` generator from the OpenPrinting project. Check its source licence notices before redistributing any part of it: https://github.com/OpenPrinting/foo2zjs

---

<div align="center">

brought to you by <b>Instinct</b>

</div>
