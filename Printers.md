# Printers

## Supported printers

| Printer | Connection | Requirement |
|---|---|---|
| Snapmaker U1 | Moonraker (port 7125) | none |
| Bambu Lab P1S | MQTT (8883) + FTPS (990) | LAN mode with developer mode, serial number and access code |
| Bambu Lab X1C | like the P1S, camera via RTSPS (322) | additionally "LAN Mode Liveview" turned on at the printer |

In cloud mode a Bambu printer rejects jobs from Plateful. The P1S only accepts a few MQTT connections at a time (see
[[Troubleshooting]]).

Other Klipper/Moonraker printers and other Bambu LAN printers (P1P, A1) may work but are untested.

## Adding a printer

Admins only: Printers → Add printer. Plateful searches the network (SSDP and a network scan). If a printer is not
found, use "Enter manually" with its IP address.

For Bambu printers, enter:

- the serial number (on the printer under Settings → Device),
- the access code (Settings → Network → LAN mode, 8 characters).

Plateful never shows the access code again.

## Printer page

Tapping a printer card opens the printer page:

- **Camera** live. The U1 sends a still image once per second, the P1S a JPEG stream and the X1C video via RTSPS. You
  can add up to 6 extra cameras (MJPEG or snapshot URL) in the printer settings.
- **Jog** controls are at the top of the right column. They are hidden during a print. Z moves a tenth of the step
  size. Home the axes first.
- Light, temperatures (nozzles, bed, chamber), speed (Silent/Normal/Sport/Ludicrous, only while printing), fans, and
  filament load/unload (only when idle).
- **Expert:** console and macros (Klipper). Bambu printers don't answer G-code, so there the console only sends it.
- **Spool:** assign spools without a chip to a slot, see [[Spools and Statistics]].
- **Failure detection** per printer, see [[Failure Detection and Notifications]].
- **Timelapses:** watch, download and delete the videos on the printer. The server only downloads a video when you
  watch it; Bambu AVI files are converted to MP4. Cached videos are removed after 14 days without being watched.

## Is the plate clear?

Plateful remembers for each printer whether the plate is clear after the last print. A new print only starts after
someone confirms "Yes, plate is clear".

## Queue

"Queue" in the print flow adds a job to the printer's queue. It starts once the printer is free and the plate has
been confirmed as clear. The server deletes old slice results after 48 hours, unless a queued job still needs them.
