# Calibration

Plateful guides you through three test prints for a new filament: **temperature**, **flow** and **pressure
advance**. You print a test, tap the best-looking field or spot, and Plateful saves the value in a filament profile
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

Rough times on a 0.4 mm nozzle: temperature about 55 min, flow about 30 min, pressure advance about 20 min.

## Printing and evaluating

1. Plateful slices the test for the chosen slot and shows the layer preview, time and filament.
2. **Print** asks whether the plate is clear, then starts the print. On Bambu printers the printer's own flow
   calibration is off for this print (it would overwrite pressure advance).
3. The page shows the progress and the camera. When the print is done you get a notification.
4. Tap the best field or band. Plateful shows the change as "before → after".
5. **Apply** saves the value. **Discard** throws the test away. "Already printed? Evaluate now" skips straight to
   picking.

## Where the value goes

- The first calibration of a slot creates a filament profile "<profile> · calibrated (<printer> <slot>)" based on
  the slot's current profile and assigns it to the slot. Further tests for the same slot update that profile.
- Flow: new flow ratio = old flow ratio + the field's offset (like Orca's linear mode).
- Pressure advance: switched on with the picked value.
- Temperature: nozzle temperature = picked block, first layer 5 °C higher.
- The profile appears under [[Profiles]] and can be edited or deleted like any other.

## Printer support

- **Snapmaker U1 and other Klipper printers:** `SET_PRESSURE_ADVANCE` for the active tool.
- **Bambu Lab P1S and X1C:** `M900`.
- **Prusa (`M572`) and Marlin (`M900`):** pressure advance is marked experimental there (the command is written but
  not tested on a real printer).
