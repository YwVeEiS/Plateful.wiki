# Printing

## The print flow

1. **Open a model:** under Print, drop a file (STL, 3MF, OBJ, ZIP), paste a link or type a search term. Or tap a
   model in the [[Library|Library-and-Import]].
2. **Print job:** one card with three rows.
   - **Printer:** tap it to pick another one. The preview shows the bed at the size of this printer (U1
     270 × 270 mm, P1S/X1C 256 × 256 mm). The front edge of the plate is marked in the accent color with "Front" in
     front of it.
   - **Color:** each filament of the model gets a tool or AMS slot. Tap it to change the choice. There you can also
     choose one of your own [[filament profiles|Profiles]] ("Automatic" uses the profile that matches the spool).
   - **Build plate:** the plate type (textured, smooth, effect plate …). Plateful remembers it per printer.
3. **Settings:** quality (Fast/Normal/Fine) and supports (Off/Automatic/Everywhere). Plateful suggests supports and
   brim from the model (see [Smart settings](#smart-settings)) and explains its choice under Supports.
4. **More settings** (folded, shows a short summary): brim, strength, process profile (if you have your own or want
   one of Orca's), mixed colors, print options (bed leveling, on by default; timelapse; Bambu and U1 only; on the X1C also "Let the printer measure flow dynamics", see [[Calibration]]) and
   **Advanced** with about 30 Orca settings. The advanced fields show what applies without changes. Changed values are
   green and only apply to this print. When a process profile is selected, the quality choice is hidden.
5. **Print or preview** with the bar at the bottom:
   - **Print** slices and starts the print right away. The server starts it after slicing, so you can leave the page
     or lock the phone. When the app slices on the device, keep it open until slicing is done. While slicing,
     "Cancel" stops it.
   - **Preview** slices first and shows the layers, with time, weight, layers and cost. After that, "Print" sends
     without slicing again. If you change anything, "Print" slices again.
   - **⋯** has **Queue** (waits in the printer's queue until you start it) and **Upload only** (start it at the
     printer). When the printer is busy, the main button is "Queue".
   - If the printer still holds the last print, Plateful asks whether the plate is clear before slicing.
   - Plateful doesn't start on its own if the nozzle is too soft for the filament or the printer can't start. The
     bar shows the reason, and a notification goes out
     ([[Notifications|Failure-Detection-and-Notifications]]). Then check and tap "Print" yourself.
   - If Spoolman says a spool may run out, that is only a warning: "Spoolman says about X g is missing in slot Y".
     After a preview, "Print" or "Queue" asks first ("Print anyway"); with Print in one step the print starts and the
     warning comes afterwards, also as a notification. The printer pauses when a spool runs out, so you can load
     more.

## Smart settings

Plateful looks at the model in the browser and suggests the settings a beginner would otherwise have to guess.

- **Supports:** bottoms that have nothing below them and are steeper than 55° from vertical count as overhangs.
  Short bridges (up to 20 mm) and small ledges (up to 2.5 mm, at most 3 mm high) print without supports. Plateful
  then suggests Off, Automatic (supports from the bed) or Everywhere (when overhangs sit above other parts of the
  model). The overhangs are marked red in the 3D view.
- **Brim:** suggested when the model stands on a small area for its height, and always for ABS, ASA, PC and nylon.
- If you pick supports or brim yourself, Plateful keeps your choice for this model. "Use the suggestion" goes back.
  Quality and strength are remembered between models, supports and brim are not.
- **Best orientation (STL/OBJ):** if another face is clearly better (fewer overhangs, or the model would tip over),
  Plateful lies the model down that way when the file opens and shows it in the 3D view. With several objects, each
  one is checked on its own. "As in the file" undoes it. 3MF projects stay as they are; use **Orient
  automatically** in the editor (see [[Editing and Painting]]).
- STL and OBJ files are sliced exactly as the 3D view shows them. Orca doesn't turn them on its own.
- Limits: bridges are only found along the X and Y axes, so a diagonal bridge can count as an overhang. There is no
  suggestion for infill or strength yet.

## 3MF projects

- Projects with their own settings (for example from Bambu Studio or MakerWorld) can be sliced with those settings.
- If a project was made for a different printer, Plateful only takes the shape-related settings (walls, infill,
  supports …) and uses the profile of the selected printer for the rest.
- Orca shifts projects made for a different bed size (for example an X1C project on the U1) by half the size
  difference. The preview shows them exactly as Orca will print them. "Center" under Edit → Arrange moves them to the
  middle.

## Multiple plates

In 3MF projects with several plates, the check mark on a plate adds it to the selection. All selected plates are
sliced in one run. "Print" starts the plate that is shown, and the others go into the queue of the same printer.

## Check before printing

Before you print, a card lists typical beginner traps and how to fix them: a build plate that doesn't suit the
material, TPU in the AMS, a material that needs an enclosure, damp filament (AMS humidity), Orca's own warnings, a
small contact area or overhangs without supports. Where possible a button fixes it. The warnings never block the
print. Settings have an ⓘ with a short explanation in plain words.

"Don't show again" on a note hides it for your account. More → Help & notes has a switch "Show notes before printing"
and "Show hidden notes again". Real problems (for example a nozzle too soft for the material, or a spool that may run
out) always show. Experienced mode (see [[First Steps]]) hides all tips at once.

For the chips Decor, Functional part, Quick test and Outdoors above the basic settings, see [[First Steps]].

## Layer preview

"Preview" opens the layer view, and "Model | Layers" switches between the model and the layers. The slider (or −/+ and the arrow keys) shows the print
up to the selected layer. The switch at the top left of the view colors it by feature (outer wall, infill,
supports …) or by filament, in the colors of the assigned slots or spools. Multi-color prints start with filament
colors and show a legend (color, material, slot), single-color prints start with features; your choice is
remembered. Below weight and print time the preview shows how long slicing took ("Sliced in 4.2 s", including the
wait for a free slicer; "Sliced on this device in …" in the apps).

## Print again

In the library, "Print again" opens the print flow with the settings from last time: printer, plate, build plate,
settings, advanced values, your own profiles and the color assignment (if the spools still match). Edits and paint are
not carried over.
