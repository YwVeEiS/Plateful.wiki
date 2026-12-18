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
- More accounts are created with **invite links** only: More → Users & invites. Each link is for the wish account,
  user or admin role, is valid for 1, 7 or 30 days and works once. An admin can change the role of an account later.

| Role | May |
|---|---|
| **Admin** | everything, including accounts and settings |
| **User** | print and control printers |
| **Wish account** | only wish for prints (family mode, see below) |
- Forgotten password: an admin creates a reset link under More → Users & invites. It is valid for 24 hours.
- Logins stay valid for 90 days (`SESSION_DAYS`).

## Family mode (wish accounts)

Children or flatmates get a **wish account**. They can't start anything by accident or touch a printer: they see no
printers, cameras, statistics or profiles and can't slice.

- **Wish account:** the tab bar shows Wishes, Find, Library and More. Find a model (upload, link, Printables search,
  test models), then **Wish** instead of printing: 3D preview, colors from the filaments loaded right now (only color
  and material, no printer names) or "any color", number of pieces, a note → "Send wish". Under Wishes it follows the
  status: Waiting · Approved · In the queue · Printing (percent, no picture) · Done · Declined (with the admin's
  message). An open wish can be taken back. Every change is a notification.
- **Admin:** a notification "New print wish from …" and a **Wishes** tab with a badge for open wishes (it appears
  once there is a wish account). **Approve** tells the wisher and opens the print page with the model; the wish is
  shown at the top. The print you start or queue there is linked to the wish, which then follows it (queued,
  printing, done; if the print fails it goes back to approved). With **Next free printer** the wish follows the
  order of the queue across printers instead (see [[Printers]]). Keep the page open until the print has started when
  you use "Print" directly after slicing. **Decline** with a short message.

## Layout

| Section | Contents |
|---|---|
| **Printers** | All printers as cards with camera image, status and progress |
| **Print** | Drop a model, paste a link or search, then slice and print |
| **Library** | All uploaded models, "Print again" |
| **More** | Account, then groups: Printing (printers, queue, profiles, stats & history, timelapses), Material (spools, materials), Learn & calibrate (first steps, calibrate), Settings (appearance, help & notes, notifications, slicing mode in the app), Connections (linked accounts, access keys), Admin (admins only), About |

On a phone the tab bar is at the bottom. From tablet width on, it is on the left.

## Appearance

Under More → Appearance you can choose light, dark or automatic mode, one of ten accent colors per account, and the
language (English, German or the device language). Switches for notes and help are under More → Help & notes.
