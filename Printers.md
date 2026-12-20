# Printers

## Supported printers

| Printer | Connection | Requirement |
|---|---|---|
| Snapmaker U1 | Moonraker (port 7125) | none |
| Other Klipper printers | Moonraker (port 7125) | pick the model and nozzle size |
| Bambu Lab P1S | MQTT (8883) + FTPS (990) | LAN mode with developer mode, serial number and access code |
| Bambu Lab X1C | like the P1S, camera via RTSPS (322) | additionally "LAN Mode Liveview" turned on at the printer |
| QIDI Plus4 / Q2 / Max4 with QIDI Box (experimental) | Moonraker (port 7125) | none; Max4: import the printer profile |
| Anycubic Kobra S1 / S1 Max (experimental) | LAN Mode: MQTT over TLS (9883), camera HTTP-FLV (18088) | LAN Mode turned on at the printer (Settings → Network → LAN Mode) |

In cloud mode a Bambu printer rejects jobs from Plateful. The P1S only accepts a few MQTT connections at a time (see
[[Troubleshooting]]).

Tested with the Snapmaker U1, Bambu Lab P1S and X1C. Other Klipper printers and other Bambu LAN printers (A1, A1 mini,
P1P, X1E) work with the same connection but are untested so far; reports are welcome.

Anycubic support is new and experimental (test build 0.1.7-beta.1): built from the community-documented LAN Mode
protocol, not yet tested on a real printer. It covers status, temperatures, camera, light, pause/resume/cancel,
print start and the ACE Pro / ACE 2 slots. While LAN Mode is on, the printer disappears from the Anycubic cloud and
app. Plateful brings its own Kobra S1 Max profile. Printers running Rinkhals can use Moonraker instead. Test guide:
[anycubic-testing.md](https://github.com/YwVeEiS/Plateful/blob/develop/docs/anycubic-testing.md).

## Printer model and nozzle

The model decides which slicer profile Plateful uses. Every printer the slicer has a profile for can be picked, one
entry per nozzle size: search for brand, model or nozzle ("voron 350 0.6", "ender-3", "a1 mini"). Process and
filament profiles are matched to it the way Orca does it. Fast/Normal/Fine pick layer heights that suit the nozzle
(0.6 mm: about 0.42/0.30/0.18 mm).

After a nozzle swap, change the model under the printer's settings (gear icon). If your printer isn't listed, or you
have tuned its profile, export the printer profile from Orca and import it under [[Profiles]]. It then shows up as a
model at the top of the list.

## Probing only the print area

On Klipper printers whose start G-code runs `BED_MESH_CALIBRATE` (such as the Snapmaker U1), Plateful limits the bed
mesh to the first layer's area: its bounding box (skirt, brim and prime tower included) plus 5 mm, at least 30 mm per
axis, kept 10 mm inside the bed, with about one probe point per 25 mm (3 to 11). A small part probes in seconds
instead of the full 11 × 11 grid. Turn it off with **Only probe the print area** in the printer's settings; it applies
to prints sliced afterwards. Bambu printers already probe only the first layer's area on their own.

## Other Klipper printers

Plateful uploads the G-code into the folder `plateful` and starts it with Moonraker's normal print start, so your
`PRINT_START` macro runs as usual. Each extruder becomes one tool, and filament n goes to extruder n. Live view,
temperatures, camera (from Moonraker's webcam list), jog controls, console, macros and timelapses work like on the U1.
Tool mapping, RFID filament and the bed leveling and timelapse switches when printing are U1 features.

**Filament lanes set by hand:** if your printer has a filament changer that Klipper doesn't report, an admin can set
the number of lanes (0–16, empty = automatic) in the printer settings. Plateful then shows that many tools. Such a
printer can't switch lanes, so filament n must sit in lane n: Plateful preselects it that way, the check before
printing warns if it doesn't match (with a button that fixes it), and the start is refused otherwise.

**QIDI Box (experimental):** on a QIDI Plus4, Q2 or Max4 with a QIDI Box, Plateful reads the box slots from
Klipper's saved variables and shows them as tools 1A–1D, 2A–2D like on the printer's screen (material, color and
vendor from the printer's filament list). Before the print starts, Plateful sets the slot of every filament with
`SAVE_VARIABLE`; the printer keeps that mapping after the print. Print again can map the filaments anew. The box is
only used when the printer reports it; lanes set by hand are ignored then. The Plus4 and Q2 have slicer profiles,
for the Max4 import the printer profile from QIDI Studio or Orca under [[Profiles]]. Not yet tested on a real
printer; test guide: [qidi-testing.md](https://github.com/YwVeEiS/Plateful/blob/develop/docs/qidi-testing.md).

## Adding a printer

Admins only: Printers → Add printer. Plateful searches the network (SSDP, mDNS and a network scan). For the first printer the guided walkthrough is easier, see [Getting Started](Getting-Started#setting-up-the-first-printer). If a printer is not
found, use "Enter manually" with its IP address. If Plateful can't tell the model (any Klipper printer other than
the U1), it asks for it first.

For Bambu printers, enter:

- the serial number (on the printer under Settings → Device),
- the access code (Settings → Network → LAN mode, 8 characters).

Plateful never shows the access code again.

## Printer page

Tapping a printer card opens the printer page:

- **Camera** live, up to 8 frames per second (3 on mobile data or with data saver on). The U1 and other Klipper
  printers use their MJPEG stream (still images if there is none), the X1C and Anycubic send video, the P1S itself
  only about one frame per second. If the picture stalls, a small badge shows and the app reconnects. You can add up
  to 6 extra cameras (MJPEG or snapshot URL) in the printer settings.
- **Toolchanger (U1):** the temperature row next to the camera shows only the nozzle of the active tool (number and
  spool colour); the temperatures further down list every nozzle.
- **Jog** controls are at the top of the right column. They are hidden during a print. Z moves a tenth of the step
  size. Home the axes first.
- Light, temperatures (nozzles, bed, chamber), speed (Silent/Normal/Sport/Ludicrous, only while printing), fans, and
  filament load/unload (only when idle).
- **Expert:** console and macros (Klipper). Bambu printers don't answer G-code, so there the console only sends it.
- **Filament per slot:** tap a spool circle on the printer card (the one with the pencil) to set its material, color
  and filament profile, see
  [Filament the printer doesn't recognise](#filament-the-printer-doesnt-recognise).
- **Spool:** assign spools without a chip to a slot, see [[Spools and Statistics]].
- **Failure detection** per printer, see [[Failure Detection and Notifications]].
- **Timelapses ("On the printer"):** watch, download and delete the videos on the printer. The server only downloads a
  video when you watch it; Bambu AVI files are converted to MP4. Cached videos are removed after 14 days without being
  watched. "To gallery" copies a video into the [timelapse gallery](#timelapse-gallery).

## Maintenance

The maintenance card on the printer page reminds you to clean the build plate (every 10 prints, or right after a
print rated bad for adhesion, first layer or warping), check nozzle and wiper (200 h), rods and belts (300 h), and
shows when the hotend was swapped (on the U1 with a hint to calibrate the tool offset at the printer). **Done** resets
the counter. Admins change the intervals per printer (0 = off). The counters come from Plateful's print history only;
nothing is read from the printer. When a print ends and a task is due, you get one notification (kind "Maintenance").

## A look at the first layer

When switched on, Plateful takes a camera frame once the printer starts layer 2 and sends "First layer done" to the
account that started the print. The printer page shows a banner and a sheet with the frame next to three comparison
pictures (too high / good / too low). "Looks bad" offers to cancel the print and lists what helps (clean the bed,
slower first layer, Z offset as a tip at the printer). Without a camera you get a hint to look at the printer.

It is off by default: switch it on for your own prints under More → Help & notes, or per print with the switch on the
printer page while the first layer is printing (this wins over the account setting). It only works for prints
started through Plateful; on Klipper printers the G-code must report the layer number (Orca does).

## Timelapse gallery

More → Timelapses shows the timelapses of all printers in one place, with preview, print name, printer, date and
length. Filter by printer or favorites; tap a video to play it, then star, download, share or delete it.

- **Automatic copy:** about two minutes after a print ends, Plateful fetches its timelapse from the printer and links
  it to the print. On the U1 the video is found by the G-code name, on Bambu printers by its time (between start and
  end + 15 minutes, otherwise the newest of the last day). Bambu printers only record when "Timelapse" was on for the
  print. Prusa printers don't record timelapses.
- **Older videos:** open the printer's timelapse list and tap "To gallery".
- **Keeping:** starred videos stay forever. The others are deleted after 90 days, or oldest first once all copies
  together exceed 20 GB (app settings `timelapse_keep_days`, `timelapse_max_gb`).
- **Deleting** removes the copy on the server. Switch on "Also delete on the printer" to remove it from the printer
  too. A deleted video is not copied again by itself.
- **Sharing** uses the browser's share sheet with the video file; where that isn't available, use Download.
- Bambu P1/A1 videos (AVI) need ffmpeg on the server (included in the Docker image). In the apps' local mode without
  ffmpeg only MP4 videos (U1, X1) are copied, and only while the app is running.

## Filament the printer doesn't recognise

A spool without a chip that was never set on the printer shows a "?" under its circle. Tap the circle on the printer
card (printer list or printer page) and pick:

- **Material** (PLA, PETG, ABS, ASA, TPU, PC, PA, CF blends …) and **color**.
- **Filament profile:** Generic PLA and Generic PETG are at the top, and a slot without a profile starts with
  Generic PLA (Generic PETG for PETG). Printers without a plain generic profile, like the Snapmaker U1, get the
  closest one ("Generic PLA High Speed", "Generic PETG HF"). Below them are "Automatic", your own [[Profiles]] and
  Orca's profiles for the material, in alphabetical order. Picking a profile also sets its material. The profile is
  used whenever this slot prints, unless you pick another one for a color when preparing a print.
- **Also save on the printer** (on by default): Bambu printers get the filament like from Bambu Studio, so the printer
  screen and Bambu's apps show it too. The Snapmaker U1 takes it if it runs the extended firmware (with
  `filament_detect/set`). Otherwise, and on other Klipper printers, Plateful keeps it for itself and says so.

The setting applies until the printer reports another spool in that slot: a chip, another material or color, or an
empty slot. Then the printer's own information applies again. "Reset" goes back to it right away.

**Calibrate** in the same sheet starts a guided [[Calibration]] for the slot.

On the print page, slots the printer doesn't recognise are listed under "Not recognised" in the spool picker and lead
to the same settings.

## A spool runs out

If a spool runs out and the printer has the same filament in another slot, it carries on by itself: the
**Snapmaker U1** with "auto replenish filament" switched on at the printer (same vendor, type and color, or any color
if the printer allows that), Bambu printers with an AMS backup spool. Plateful then shows "Printing · Refilling
filament" with an info such as "Slot 4 ran out. The printer takes the same filament from slot 3 …", no "Resume"
button, and sends an info notification instead of "paused". Until the print ends the card says which slot took over.

If there is no matching spool, the printer pauses and waits for you: that stays a normal pause with "Resume". The U1
pauses briefly for a refill too; if it hasn't started refilling after 45 seconds, Plateful shows it as a pause.

## Is the plate clear?

Plateful remembers for each printer whether the plate is clear after the last print. A new print only starts after
someone confirms "Yes, plate is clear".

## Queue

"Queue" in the print flow adds a job to the printer's queue. It starts once the printer is free and the plate has
been confirmed as clear. The server deletes old slice results after 48 hours, unless a queued job still needs them or the print ended less than 7 days ago (for "Print again").

## Queue across printers

"Print this wherever red PLA is loaded": on the print page, choose **Next free printer** at the top of the printer
list. The preview stays on the printer shown; instead of the slots you choose the **wished colours** (material and
colour per filament, taken from that printer, tap one to pick any colour loaded in some printer), **Colour**
similar · any · exact (default similar: same material, similar colour) and optionally **Only on** some printers.
**Queue** adds the order; several plates or copies become one order each.

More → **Queue** lists the orders (the printers page shows "3 orders waiting"): order (up/down), status (waiting,
slicing, ready, printing), which printers fit or what is missing ("No printer has PETG loaded"), remove.

A printer takes an order when it is online and idle or finished, has no Plateful job waiting or running, isn't
reserved for another order, is allowed, its bed is big enough (the arrangement is moved to the middle of its bed),
its nozzle fits (carbon or glass fibre needs a hardened nozzle) and it has every wished filament loaded. Among
those, the closest colours win, then the printer that has been free the longest. Plateful then slices the order for
that printer (10 to 60 seconds) and keeps the printer reserved:

- Normally a notification "'Holder' is ready for P1S – plate clear? Start". Tap it, confirm the plate, it starts.
  **Another printer** gives the printer back; the order then waits for a different one.
- Printers with **Use the next free plate automatically** (printer settings, off by default, admins only) start
  a fitting order without asking, as soon as the plate has been confirmed clear ("Plate is clear" on the printer
  card).

Nothing starts without the plate confirmed clear, and a reason to look first (nozzle too soft) always waits for you.
Other Klipper printers usually don't report their filament: they only take orders with colour "any". The queue per
printer stays as it is. In local mode (Android, Mac) orders are only handed out while the local server runs.

## Skipping objects

With two or more objects on a plate, the printer card shows **Objects** while printing (Bambu and Klipper). It shows
the plate from above: tap the objects to leave out and confirm. The rest keeps printing; this can't be undone. Skipped
objects are dashed, the one printing right now has a thicker outline.

A job waiting in the queue has the same button: the choice is saved and sent to the printer once it starts the job.
At least one object has to stay; to leave out everything, cancel the print. Klipper needs "label objects" in the
slicer profile (the U1 profile has it), Bambu printers need firmware with object skipping.

## Print again

"Print again" on the printer card (when the printer reports finished, or for a day after a print was cancelled at the printer or in the app or failed) and the ↻ button in the printer's history
print the same thing once more. For each colour of the print you can pick another slot. With the same material in the
new slot, Plateful sends the old file again without slicing: Bambu printers and the U1 take the new assignment at the
start. Another material, another Klipper or Prusa printer, or a result older than 7 days: "Slice again" opens the
print setup with the old settings and the new slots. If the printer is busy, the print goes into the queue.
