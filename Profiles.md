# Profiles

**More → Profiles** holds your own filament, process and printer profiles. Each profile is based on a system profile and only
stores the values that differ from it, the same way Orca and Bambu Studio store their user profiles. All accounts can
see all profiles and choose them when printing. Only the owner and admins can change or delete them.

## Importing

"Import file" accepts:

- a single profile JSON from Orca or Bambu Studio,
- bundles: `.orca_filament`, `.bbsflmt`, `.bbscfg`, `.orca_printer`, `.zip`.

Printer profiles become models you can give a printer (see [[Printers]]); the address and API key of the slicer's
printer connection are not kept, and a printer profile that a printer still uses can't be deleted. If you import a profile with the same name again, it is updated instead of
duplicated.

Where the user profiles are on a Mac:

| Slicer | Folder |
|---|---|
| Bambu Studio | `~/Library/Application Support/BambuStudio/user/<number>/filament/` or `process/` |
| Snapmaker Orca | `~/Library/Application Support/Snapmaker_Orca/user/default/filament/` or `process/` |
| OrcaSlicer | `~/Library/Application Support/OrcaSlicer/user/default/…` |

On Windows the same folders are under `%APPDATA%`.

## Creating a profile

"New profile": choose the kind (filament or process), a name and a system profile of your printers as the base. You
can search by words, for example "pla basic u1". The editor opens afterwards.

## Editor

- **Values for:** shows the default values for one of your printers. Changed values are green, and the arrow next to
  them resets them. Every change is saved right away.
- **Filament:** nozzle temperature (also for the first layer), bed temperature per build plate (also applies to the
  first layer), fan min/max, flow ratio, max volumetric speed, pressure advance, retraction, density, price.
- **Process:** the same fields as "Advanced" in the print flow (quality, walls and infill, speed, supports and
  adhesion, other).
- **Other values from the file:** imported profiles can contain more values than the editor shows. They apply when
  slicing, as far as the printer knows them.

## When printing

- **Filament profile:** in the spool picker of a color, under "Filament profile". "Automatic" uses the profile that
  matches the spool. This also works while the printer is offline.
- **Process profile:** under Settings. When one is selected, the quality choice is hidden. Supports, brim, strength
  and advanced values still apply on top.
- "Advanced" shows the values of the selected profile as defaults.
- For 3MF projects sliced with their own settings ("File settings"), your own profiles don't apply.

Profiles created by a [[Calibration]] are named "… · calibrated (<printer> <slot>)", those from the [[Print Failed Help]]
"… · adjusted (<printer> <slot>)". Both are assigned to that slot.

## When the base profile doesn't fit the printer

User profiles are based on the system profiles of one specific printer. When slicing, Plateful resolves them for the
selected printer:

1. If the base profile fits the printer, Plateful uses it. Orca names such as "0.20 Standard @Snapmaker U1" are
   called "0.20mm Standard …" in the slicer; Plateful handles that.
2. Otherwise it uses a matching profile of the printer. For filament that means the same material (for example
   "Generic ASA @BBL P1P" on the U1 → "Generic ASA @U1"). For processes it means the same layer height (from the values
   or the name, for example "0.08 Extra Fine …" → "0.08mm Standard @U1") and the most similar name.
3. Your own values go on top. Unknown values are dropped.
4. G-code from the profile (start/end G-code) is dropped if it was probably written for another printer, for example
   Bambu's `M106 P3` on the U1.
5. Plateful never takes over `post_process` (scripts after slicing).

The editor shows the base and tells you when a substitute is used.
