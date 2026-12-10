# Getting Started

## Opening Plateful

- **Browser:** open the address of your installation, for example `http://<your-server>:8320` or
  `https://plateful.example.com` behind a reverse proxy.
- **Mac app / Android app:** on first start, the app asks for the server. Enter the same address there. You can also
  use the local mode without any server, see [[Apps]].
- **iPhone/iPad:** open Plateful in Safari and add it to the home screen (Share → Add to Home Screen). Push
  notifications only work this way.

On the very first visit, the setup assistant asks for your language and creates the first account, which becomes the
admin. It also lets you name your instance and choose an accent color.

## Setting up the first printer

At the end of the setup assistant, "Set up printer" starts a guided walkthrough (later: More → Printer setup, or
"Start setup" on the empty Printers page). It takes you from an empty Plateful to the first test print:

1. **Search:** finds printers on the network (Bambu via SSDP, Klipper/Moonraker and PrusaLink via mDNS and a
   network scan). Not found? A help list explains the usual causes, or enter the IP address manually.
2. **Connect:** for Bambu printers it shows step by step where LAN mode and the access code are on the printer and
   tells you exactly what went wrong (wrong code, connection refused, printer busy with another client).
   PrusaLink asks for the password.
3. **Check:** status, camera and filament slots. Unknown filaments can be set right away.
4. **Plate:** pick the build plate that is on the printer.
5. **Test print:** choose a test model (calibration cube, Voron cube or a boat). Plateful slices it first and shows
   time and grams; it only starts after you confirm the plate is clear. Progress is shown live.
6. **Done:** turn on notifications, a tip for the apps and a link to failure detection.

"Continue later" keeps your place; the walkthrough resumes at the same step. Admins only.

## Accounts

- The first account is created by the setup assistant and is an admin.
- More accounts are created with **invite links** only: More → Users & invites. Each link is for the user or admin
  role, is valid for 1, 7 or 30 days and works once.
- Forgotten password: an admin creates a reset link under More → Users & invites. It is valid for 24 hours.
- Logins stay valid for 90 days (`SESSION_DAYS`).

## Layout

| Section | Contents |
|---|---|
| **Printers** | All printers as cards with camera image, status and progress |
| **Print** | Drop a model, paste a link or search, then slice and print |
| **Library** | All uploaded models, "Print again" |
| **More** | Account, appearance, notifications, access keys, accounts (MakerWorld), spools, statistics, profiles, administration |

On a phone the tab bar is at the bottom. From tablet width on, it is on the left.

## Appearance

Under More → Appearance you can choose light, dark or automatic mode, one of ten accent colors per account, and the
language (English, German or the device language).
