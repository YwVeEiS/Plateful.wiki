# Apps

The apps show the same web app as the browser, so interface updates arrive without a new app version. A new app
version is only needed when the app itself changes (local mode, slicing on the device, menus). Downloads are on the
[Releases](https://github.com/YwVeEiS/Plateful/releases) page.

## Android app

- arm64, Android 10 or newer. The start page is the same as on the Mac: a server address or "Local on this device".
- Share links and 3MF/STL/OBJ/ZIP files to Plateful, and sign in to MakerWorld inside the app. The file picker offers
  all files, so 3MF and STL can be chosen directly.
- In local mode, Android shows the notification "Plateful is running locally" with "Stop".
- Home screen widget "Print progress" (long-press the home screen → Widgets → Plateful): progress, remaining time
  and preview of the running prints, from 2×1 (one printer) up to 4×2 (up to four). Tap a printer to open its page.
  While a print runs it refreshes every 10 seconds, otherwise about every 15 minutes; an older state shows its time.
  With no print running it says "All printers idle". Sign in in the app first.
- Install: download the APK from the Releases page and open it. To build it yourself, see [[Development]].

### What's special about it

The Android app contains the complete OrcaSlicer engine and the Plateful backend. It slices on the phone or tablet
itself, with no server and no internet connection. Orca and Python are Linux programs; the app brings its own glibc,
starts them through glibc's loader and works around Android's seccomp filter. On a recent tablet, a project with
3 plates and 300 layers slices in about 4 seconds. Details: `apps/android/README.md` in the repository.

## iPhone and iPad app (preview)

- iOS/iPadOS 16.4 or newer. For now it needs a Plateful server: the start page asks for the server address, local
  mode is planned.
- **Slicer buttons** from MakerWorld and Printables open Plateful, and 3MF/STL/OBJ/ZIP files opened with Plateful are
  uploaded to the library.
- **Change server:** in the web app under About Plateful, or swipe back to the start page.
- There is no App Store or TestFlight version: build it yourself with Xcode (see [[Development]]). With a free Apple ID
  the app runs for 7 days and then has to be installed again; with the Apple Developer Program it runs for a year.

## Mac app

- On first start: enter the server address or choose "Local on this computer".
- **Change server:** menu Plateful → Change Server … (⌘⇧K), or in the web app under About Plateful.
- **Slicer buttons** from MakerWorld and Printables open Plateful (see [[Library and Import]]).
- Install it to `/Applications/Plateful.app`. The app is not notarized: on first start, open System Settings →
  Privacy & Security and click "Open Anyway".

## Slicing on the device

In the Mac and Android app: **More → Slicing → On this device**. The library, printers, queue and printing stay on
the server; only Orca runs on the device. This takes load off the server, and a fast computer or phone slices faster.
The browser doesn't have this switch.

The server prepares the job, the app slices it with its built-in backend and uploads the result. If the device
doesn't answer, the server gives up after 15 minutes. The summary then says "Sliced on this device".

## Local mode

No server at all: the app starts its own Plateful on the device (only on 127.0.0.1) with its own library, printers and
statistics. It controls printers on the LAN directly.

- **Mac:** Orca is downloaded from GitHub the first time (Snapmaker Orca 2.4.1, checksum verified) and re-signed
  locally. Data is stored under `~/Library/Application Support/<app ID>/local/`.
- **Android:** Orca is built in (APK about 87 MB).
- Windows/Linux: prepared in the code, but without build scripts and untested.
