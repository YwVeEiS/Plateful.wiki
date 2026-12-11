# Print Failed Help

When a print didn't turn out, Plateful helps without you knowing which of the hundred settings matters: tap the
pictures that look like your print and get **one concrete change** for the next print, shown as before → after,
plus up to two tips. Nothing is sent to the printer or to Spoolman.

## Where it starts

- **Printer page:** after a failed or cancelled print a card "Something went wrong?" appears; after a finished print
  a small question "How did it turn out? Good / Something went wrong" (for prints of the last 7 days, until rated or
  hidden).
- **More → Statistics and history:** the light bulb next to each print in the history.
- **Library → model → History:** "Something went wrong?" for each print of that model.

## How it works

1. **What happened?** Pick one or more pictures: strings, corners lift, comes off the bed, bad first layer, gaps,
   blobs, overhangs sag, spaghetti, shifted layers, elephant foot, supports hard to remove, zits.
2. **One more question** where it matters: strings *between parts* or *everywhere*, came off *right at the start* or
   *later*.
3. **Suggestion:** one change per problem with a one-sentence reason, e.g. "Nozzle: 220 °C → 210 °C", and tips without
   a setting ("wash the plate with dish soap"). For gaps and blobs there is a button to [[Calibration|calibrate flow]].
   You can untick any change.
4. **Apply:** the changes apply to the **next print of this model**. The print page shows "Suggestion from 'Something
   went wrong' active" with what it changes and **Undo**. Once a print of the model finishes, the suggestion is used up.

Material changes (temperatures, flow, retraction, fan) can also go into the slot's filament profile with **Also save
to the filament profile**. Like a calibration, Plateful creates an own profile "… · adjusted (<printer> <slot>)"
based on the current one and assigns it to the slot; a slot that already uses such a profile (also one from a
calibration) gets it updated. This is only offered while the slot still holds the material of that print.

## The rules

The suggestion depends on the print: its settings and profiles, the material, the printer (closed chamber on P1S/X1C,
direct drive or Bowden) and the limits of the filament profile.

| Problem | Suggestion |
|---|---|
| Strings | Nozzle −10 °C (not below the profile's minimum), otherwise retraction +0.4 mm (max. 2 mm direct drive, 6 mm Bowden); "between parts" tries retraction first |
| Corners lift | Brim (wider if already on); PLA: then bed +5 °C. ABS/ASA/PC/PA: tip enclosure or preheat the chamber |
| Comes off at the start | Bed +5 °C, otherwise first layer 20 % slower |
| Comes off later / spaghetti | Brim, then supports where the model overhangs, then bed +5 °C |
| Bad first layer | First layer 20 % slower, tips Z offset and clean plate |
| Gaps | Quality "Normal" instead of "Fast", otherwise flow +3 % |
| Blobs | Flow −3 % |
| Zits | Seam at the back, otherwise flow −3 % |
| Overhangs sag | Supports "Auto", otherwise fan 100 % (not for ABS/ASA) |
| Elephant foot | Elephant foot compensation 0.15 mm, otherwise bed −5 °C |
| Supports hard to remove | Support top gap +0.05 mm |
| Shifted layers | No setting: tips belts and collisions |

If two problems would change the same value, the first one wins.

## Statistics

A finished print rated "Something went wrong" does not count as a success: success rate = finished prints not rated
"went wrong" ÷ finished and failed prints. The history marks those prints. See [[Spools and Statistics]].
