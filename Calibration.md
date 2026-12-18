# Calibration

Plateful guides you through test prints for a new filament: **temperature**, **flow**, **pressure advance**,
**retraction** (length and, optionally, speed) and **max volumetric speed**. You print a test, tap the best-looking field or spot, and Plateful saves the value in a filament profile
of its own for that slot. Nothing is written to the printer or to Spoolman.

## Starting a test

- **More → Calibrate**, or tap a slot on the printer card and choose **Calibrate** (opens with that printer and slot
  selected).
- Pick the printer and the slot. Plateful shows the slot's material, its current filament profile and the current
  values (nozzle temperature, flow ratio, pressure advance).
- The tests are listed in the recommended order: temperature → flow → pressure advance. Each shows a rough time and
  filament use. **More** lets you change the range (for example start, end and step of the tower).
- **Start** creates the test plate. It does not appear in the library.

| Test | What is printed | What you pick |
|---|---|---|
| Temperature | A tower, each block 5 °C colder (PLA 230→190 °C, PETG 260→230 °C, ABS/ASA 270→240 °C, TPU 240→210 °C) | The cleanest block (bridges, strings, surface) |
| Flow | Nine small fields with a little more or less material (−4 % … +4 %) | The smoothest field, without grooves or ridges |
| Pressure advance | A tower with sharp corners, the value rises by one step per millimetre | The height with the cleanest corners (measure with a ruler: 1 mm = 1 step) |
| Retraction length | Orca's retraction tower, one value per mm (direct drive 0–2 mm in 0.1 steps, bowden 1–6 mm in 0.2 steps) | The lowest height without strings |
| Retraction speed (optional) | The same tower with the current length, the speed rises per mm up to the printer's limit | The height with the fewest strings |
| Overhangs and bridges | Fins overhanging 30–70° (5° steps) and bridges of 10–50 mm, printed without supports | The last clean overhang, then the longest clean bridge |
| Fit | Orca's tolerance test: six hexagon holes with 0–0.4 mm clearance per side, the pin printed in the loosest hole | The tightest hole the pin still goes into |
| Shrinkage | A measuring cross 100 × 100 mm, 10 mm high, a notch marks X | Measure X, Y and optionally Z with a caliper and type the sizes in (each within 3 % of 100 mm); PLA and PETG rarely need it |
| Max volumetric speed | A cylinder in spiral vase mode, the speed rises per mm | The first height where the wall turns matt or gets gaps; Plateful takes 15 % less |

Rough times on a 0.4 mm nozzle: temperature about 55 min, flow about 30 min, pressure advance about 20 min.

## Printing and evaluating

1. Plateful slices the test for the chosen slot and shows the layer preview, time and filament.
2. **Print** asks whether the plate is clear, then starts the print. On Bambu printers the printer's own flow
   calibration is off for this print (it would overwrite pressure advance).
3. The page shows the progress and the camera. When the print is done you get a notification.
4. Tap the best field or band. Plateful shows the change as "before → after".
5. **Apply** saves the value. **Discard** throws the test away. "Printed already? Evaluate now" skips straight to
   picking.

## Where the value goes

- The first calibration of a slot creates a filament profile "<profile> · calibrated (<printer> <slot>)" based on
  the slot's current profile and assigns it to the slot. Further tests for the same slot update that profile.
- Flow: new flow ratio = old flow ratio + the field's offset (like Orca's linear mode).
- Pressure advance: switched on with the picked value.
- Temperature: nozzle temperature = picked block, first layer 5 °C higher.
- Retraction: `filament_retraction_length` and `filament_retraction_speed`.
- Max volumetric speed: `filament_max_volumetric_speed` (15 % below the picked height, capped per material and
  nozzle). The time shown for this test is too high: Orca plans it at 50 mm/s before the speeds are raised.
- Overhangs and bridges: no profile value. The limits are kept per printer and material (at most 65°) and used by
  the smart settings on the print page instead of the fixed 55° and 20 mm (see [[Printing]]).
- Fit: no profile value. The clearance is kept per printer and material. On the print page, **Use for this model**
  sets it as hole compensation (`xy_hole_compensation`) for that model only; it is never applied automatically.
- Shrinkage: `filament_shrink` (XY) and `filament_shrinkage_compensation_z` (Z), new value = old × measured / nominal
  (90–110 %), only with **Apply**. Orca's command line does not apply these values itself, so Plateful scales the
  model before slicing (XY by 100 / shrink, Z by 100 / Z compensation), only when all filaments of the print carry
  the same values, as Orca does. Calibration tests are not scaled, and projects sliced with the file's own settings
  are left as they are. Both values can be edited in own filament profiles.
- The profile appears under [[Profiles]] and can be edited or deleted like any other.

## Printer support

- **Snapmaker U1 and other Klipper printers:** `SET_PRESSURE_ADVANCE` for the active tool.
- **Bambu Lab P1S and X1C:** `M900`.
- **X1C (lidar):** the printer can also measure pressure advance itself at the print start ("Let the printer
  measure flow dynamics", a few minutes per print). On the print page this switch is off by default; when
  every slot the print uses has a pressure advance in its profile (e.g. after this test), the hint says it is not needed. The P1S has no lidar:
  no switch there, it is always off. The calibration page points this out at the pressure advance test.
- **Prusa (`M572`) and Marlin (`M900`):** pressure advance is marked experimental there (the command is written but
  not tested on a real printer).
