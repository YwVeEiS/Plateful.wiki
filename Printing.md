# Printing

## The print flow

1. **Open a model:** under Print, drop a file (STL, 3MF, OBJ, ZIP), paste a link or type a search term. Or tap a
   model in the [[Library|Library-and-Import]].
2. **Choose a printer.** The preview shows the bed at the size of this printer (U1 270 × 270 mm, P1S/X1C
   256 × 256 mm). The front edge of the plate is marked in the accent color with "Front" in front of it.
3. **Colors:** each filament of the model gets a tool or AMS slot. Tap it to change the choice. There you can also
   choose one of your own [[filament profiles|Profiles]] ("Automatic" uses the profile that matches the spool).
4. **Settings:** quality (Fast/Normal/Fine), supports (Off/Automatic/Everywhere), brim and strength. If you have your
   own process profiles, "Process profile" appears above them. When a profile is selected, the quality choice is
   hidden.
5. **Advanced** (switch): about 30 Orca settings. The fields show what applies without changes. Changed values are
   green and only apply to this print.
6. **Build plate:** choose the plate type (textured, smooth, effect plate …). Plateful remembers it per printer.
7. **Slice:** tap "Slice". The summary shows the time, weight, layers and cost. If you change anything afterwards, the
   result is greyed out and you have to slice again before you can print.
8. **Print**, **Queue** or **Upload only**. "More options" has bed leveling, flow calibration and timelapse (Bambu and U1 only).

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

## Layer preview

After slicing, "Model | Layers" switches to the layer view. The slider (or −/+ and the arrow keys) shows the print
up to the selected layer. It is colored by feature (outer wall, infill, supports …) or by filament.

## Print again

In the library, "Print again" opens the print flow with the settings from last time: printer, plate, build plate,
settings, advanced values, your own profiles and the color assignment (if the spools still match). Edits and paint are
not carried over.
